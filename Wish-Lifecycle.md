# 위시 생명주기 구현

> 문서 탐색: 전체 문서와 권위 경계는 [백엔드 Wiki 홈](Home)에서 확인한다. 이 페이지는 `wish-start-date` Feature Run의 승인된 백엔드 구현 SHA [`6604559`](https://github.com/crabitteam2/crabit-backend/tree/6604559f5c20c472967037f95c22be59b1d7111a)를 기준으로 한 독자용 한국어 게시본이다. 해당 구현은 [Draft PR #38](https://github.com/crabitteam2/crabit-backend/pull/38)에 있으며, 이 문서 게시 자체가 병합이나 배포를 뜻하지 않는다. 목표 HTTP 계약은 같은 SHA의 [api/openapi.yaml](https://github.com/crabitteam2/crabit-backend/blob/6604559f5c20c472967037f95c22be59b1d7111a/api/openapi.yaml)에 있다.

## 지원 작업

백엔드는 현재 `api/openapi.yaml` 계약의 일곱 가지 위시 생명주기 작업을 구현한다.

- 생성, 목록 조회, 상세 조회
- 원자적인 JSON Merge Patch
- 명시적인 완료와 포기
- tombstone 삭제

모든 작업은 인증된 학생의 활성 Card Balance Account와 학원 범위 안에서 수행된다. 다른 학생이나 학원이 소유한 계정은 찾을 수 없는 것으로 처리한다. 삭제된 위시는 목록과 상세 조회에서 제외한다.

## 상태와 동시성

새 위시는 카드 잔액을 알고 있는지와 무관하게 금액 0, `IN_PROGRESS`, `PRIVATE` 상태로 시작한다. 목표 금액을 바꾸면 현재 금액을 기준으로 `IN_PROGRESS`와 `AMOUNT_REACHED`를 다시 계산한다. 목표 날짜만으로 상태가 자동 전이되지는 않는다.

Patch, 완료, 포기는 위시를 잠근 상태에서 `expectedVersion`을 비교한다. 삭제는 정수 `If-Match` 값을 비교한다. 오래된 version은 `VERSION_CONFLICT`, decode된 음수 version은 `INVALID_VERSION`을 반환한다.

Merge Patch는 날짜 필드 생략과 명시적인 `startDate: null`, `targetDate: null`을 구분한다. `startDate`는 소유자가 입력하는 선택 계획 시작일이며, 시스템이 자동 기록하는 불변 `createdAt`과 별개다. 두 날짜가 모두 있고 `startDate > targetDate`인 경우만 유효하지 않다. 생성과 patch는 이 경우 `422 INVALID_DATE_RANGE`와 순서가 고정된 `startDate`·`targetDate` field error를 반환한다. Patch는 전달된 값과 유지할 기존 값을 먼저 합친 뒤 날짜 쌍을 원자적으로 교체한다. 전달된 모든 필드는 한 트랜잭션에서 적용되고 JPA version은 한 번 증가하며, 어느 불변 조건이든 실패하면 전달된 변경 전체를 rollback한다.

## 시간과 최종 효과

Application command는 주입된 UTC `Clock`에서 한 instant를 사용한다. 생성 시 `createdAt`과 `updatedAt`을 같은 instant로 설정한다. 변경 시 `updatedAt`을 갱신하고, 명시적 완료는 `completedAt`도 설정한다. `actualDurationSeconds`는 영속화된 생성·완료 instant에서 계산한다.

포기에 성공하면 같은 command instant를 내부 `abandonedAt`으로 저장한다. 모든 공개 위시에는 required nullable `closedAt`이 포함된다. `COMPLETED`이면 `completedAt`, `ABANDONED`이면 내부 포기 시각, 활성 상태면 null이다. 삭제 시각과 목표일은 생명주기 종료 시각이 아니다.

완료는 `AMOUNT_REACHED`에서만 허용된다. 포기는 두 활성 상태에서 모두 가능하며 위시를 영구적으로 비공개로 만든다. Tombstone 삭제는 생명주기 상태와 원래 목적 snapshot을 보존하면서 이후 일반 조회에서 숨긴다.

완료, 포기, 삭제는 한 트랜잭션에서 계정과 위시를 잠근다. 남은 위시 금액은 전액 반환하고 이유별로 정확히 하나의 Ledger Event를 기록한다. 반환액이 0인 포기나 삭제는 합성 event를 만들지 않는다. 기존 잔액 mismatch와 Shared Card 동기화 hook도 같은 트랜잭션 안에서 실행한다.

## 멱등성

생성, 완료, 포기, 삭제에는 `Idempotency-Key`가 필요하다. Namespace는 학생별이며 영구적이다. 잠긴 student 행은 전달된 key를 기준으로 immutable 응답 record를 JSONB object에 저장한다. 각 record에는 작업, 대상, canonical request fingerprint, 최초 status, 응답 위시, Ledger Event ID가 들어간다.

저장·재실행 응답 snapshot에는 `closedAt`과 nullable `startDate`가 포함된다. `startDate` 도입 전 snapshot은 이 필드를 null로 역직렬화한다. 생성 fingerprint는 `startDate`를 포함하는 v2로 버전 관리하며, 새 요청의 `startDate`도 null일 때만 legacy fingerprint fallback을 허용한다. 따라서 계획 시작일을 새로 넣은 요청이 과거 응답을 잘못 재실행하지 않는다.

같은 요청을 재실행하면 최초 status와 body를 `Idempotency-Replayed: true`와 함께 반환한다. 다른 작업, 대상, canonical request에 같은 key를 재사용하면 `IDEMPOTENCY_KEY_REUSED`를 반환한다. 조회와 쓰기 전에 student namespace를 잠그므로 동시에 들어온 같은 command도 mutation을 한 번만 수행한다.

## 추천 데이터 전달

추천 snapshot schema version 2는 viewer 위시와 모든 candidate 위시에 required nullable `start_date`를 포함한다. 값은 `wish.start_date`를 그대로 사용하며 `created_at`에서 추정하지 않는다. 저장 데이터에 두 non-null 계획일이 역전되어 있으면 snapshot 생성을 fail-closed한다. 공개 Shared Card 응답 계약은 바뀌지 않는다.

## 검증

집중 검증 명령은 다음과 같다.

```text
./gradlew test --tests '*WishLifecycleTest' --tests '*WishCommandApiIT' --tests '*WishOwnershipIT' --tests '*WishTerminalTransitionIT' --console=plain
```

이 PostgreSQL 기반 suite는 생명주기 생성과 patch rollback, API pagination과 validation, 소유자·학원 격리, 주입된 시간, 낙관적 동시성, 멱등 재실행, 명시적 최종 전이, tombstone 숨김, Ledger Event 효과를 검증한다. Feature Run의 최종 전체 회귀 결과는 413 tests 통과이며, 일반 전체 회귀 명령은 `./gradlew test --console=plain`이다.
