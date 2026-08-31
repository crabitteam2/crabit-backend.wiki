# 위시 생명주기 구현

> 문서 탐색: 전체 문서와 권위 경계는 [백엔드 Wiki 홈](Home)에서 확인한다. 이 페이지는 구현된 생명주기를 설명하는 독자용 게시본이며, 목표 HTTP 계약은 저장소의 [api/openapi.yaml](https://github.com/crabitteam2/crabit-backend/blob/main/api/openapi.yaml)에 있다.

## 지원 작업

백엔드는 `api/openapi.yaml`에 정의된 위시 생명주기 작업을 구현한다. 현재 owner용 모든 `Wish` 응답은 포기 시점의 역사 금액을 위한 required-nullable `abandonmentAmount`를 포함한다. 기존 `amount`는 현재 할당액이며 포기 뒤에는 0으로 유지된다.

- 생성, 목록 조회, 상세 조회
- 원자적인 JSON Merge Patch
- 명시적인 완료와 포기
- tombstone 삭제

모든 작업은 인증된 학생의 활성 Card Balance Account와 학원 범위 안에서 수행된다. 다른 학생이나 학원이
소유한 계정은 찾을 수 없는 것으로 처리한다. 삭제된 Wish는 목록과 상세 조회에서 제외한다.

## 상태와 동시성

새 Wish는 카드 잔액을 알고 있는지와 무관하게 금액 0, `IN_PROGRESS`, `PRIVATE` 상태로 시작한다. 목표 금액을
바꾸면 현재 금액을 기준으로 `IN_PROGRESS`와 `AMOUNT_REACHED`를 다시 계산한다. 목표 날짜만으로 상태가
자동 전이되지는 않는다.

Patch, 완료, 포기는 Wish를 잠근 상태에서 `expectedVersion`을 비교한다. 삭제는 정수 `If-Match` 값을
비교한다. 오래된 version은 `VERSION_CONFLICT`, decode된 음수 version은 `INVALID_VERSION`을 반환한다.

Merge Patch는 필드 생략과 명시적인 `targetDate: null`을 구분한다. 전달된 모든 필드는 한 트랜잭션에서
적용되고 JPA version은 한 번 증가한다. 어느 한 필드라도 Wish 불변 조건을 위반하면 전달된 변경 전체를
rollback한다.

## 시간과 최종 효과

Application command는 주입된 UTC `Clock`에서 한 instant를 사용한다. 생성 시 `createdAt`과 `updatedAt`을
같은 instant로 설정한다. 변경 시 `updatedAt`을 갱신하고, 명시적 완료는 `completedAt`도 설정한다.
`actualDurationSeconds`는 영속화된 생성·완료 instant에서 계산한다.

완료는 `AMOUNT_REACHED`에서만 허용된다. 포기는 두 활성 상태에서 모두 가능하며 Wish를 영구적으로
비공개로 만든다. Tombstone 삭제는 생명주기 상태와 원래 목적 snapshot을 보존하면서 이후 조회에서 숨긴다.

포기 command는 잠긴 Wish의 현재 금액을 `abandonmentAmount`에 먼저 복사한 뒤 같은 금액을 계정으로 반환하고
현재 `amount`를 0으로 바꾼다. 0원이 모인 Wish도 유효한 포기 이력이므로 `abandonmentAmount: 0`을 보존한다.
포기한 Wish를 tombstone 삭제해도 이 역사 금액은 유지하며, 활성·완료 Wish에는 역사 금액을 만들지 않는다.

완료, 포기, 삭제는 한 트랜잭션에서 계정과 Wish를 잠근다. 남은 Wish 금액은 전액 반환하고 이유별로 정확히
하나의 Ledger Event를 기록한다. 반환액이 0인 포기나 삭제는 합성 event를 만들지 않는다. 기존 잔액 mismatch와
Shared Card 동기화 hook도 같은 트랜잭션 안에서 실행한다.

## 포기 역사 금액 계약

- `ABANDONED` Wish의 `abandonmentAmount`는 `0` 이상 `targetAmount` 이하의 정수다.
- `IN_PROGRESS`, `AMOUNT_REACHED`, `COMPLETED`에서는 `abandonmentAmount`가 명시적인 `null`이다.
- owner 목록·상세·대표 Wish·금액 이동·mutation 응답은 같은 계약을 사용한다. 멱등 재생도 최초 성공 시점의 역사 금액을 그대로 반환한다.
- 추천 snapshot은 `viewer_wishes[].wish.abandonment_amount`에만 역사 금액을 싣는다. recommendation candidate와 Shared Card에는 노출하지 않는다.
- 프론트엔드 목록과 상세는 포기한 Wish에 `포기 당시 모은 금액`을 표시하고, 당시 금액으로 진행률을 계산한다. 현재 `amount`나 추정값으로 fallback하지 않는다.

V10 migration은 기존 포기 Wish를 정확한 과거 증거로만 backfill한다. 자금이 있던 포기는 같은 Wish·계정·시각의
유일한 음수 `WISH_ABANDONMENT_RETURN` 효과를 사용하고, 0원 포기는 같은 학생 namespace의 성공한 `ABANDON`
멱등 기록이 정확히 하나일 때만 0으로 복원한다. 중복·누락·다른 학생·잘못된 계정/시각·범위 초과처럼 provenance가
모호하면 값을 추정하지 않고 전체 migration을 rollback한다.

## 멱등성

생성, 완료, 포기, 삭제에는 `Idempotency-Key`가 필요하다. Namespace는 학생별이며 영구적이다. 잠긴 student
행은 전달된 key를 기준으로 immutable 응답 record를 JSONB object에 저장한다. 각 record에는 작업, 대상,
canonical request fingerprint, 최초 status, `abandonmentAmount`를 포함한 응답 Wish, Ledger Event ID가 들어간다.

같은 요청을 재실행하면 최초 status와 body를 `Idempotency-Replayed: true`와 함께 반환한다. 포기 재생은 금액을
두 번 반환하거나 역사 값을 덮어쓰거나 원장 event를 추가하지 않는다. 다른 작업, 대상, canonical request에 같은
key를 재사용하면 `IDEMPOTENCY_KEY_REUSED`를 반환한다. 조회와 쓰기 전에 student namespace를 잠그므로 동시에
들어온 같은 command도 mutation을 한 번만 수행한다.

## 검증

주요 검증 명령은 다음과 같다.

```text
./gradlew test --tests '*PostgresMigrationIT' --console=plain --rerun-tasks
./gradlew test --tests '*OpenApiContractTest' --tests '*OpenApiExamplesTest' --tests '*WishOpenApiDocumentationTest' --console=plain
./gradlew test --console=plain
```

회귀 검증은 funded·zero-funded 포기의 역사 금액, 멱등 재생, tombstone 보존, 상태별 null 규칙, OpenAPI 예제,
V10 exact-provenance backfill과 cross-owner/모호한 provenance rollback을 포함한다. 전체 backend suite는
84개 suite, 408개 테스트가 실패·오류·skip 없이 통과했다.

