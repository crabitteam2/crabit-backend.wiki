# 결정적 카드 잔액 동기화

> 문서 탐색: 전체 문서와 권위 경계는 [백엔드 Wiki 홈](Home)에서 확인한다. 이 페이지는 잔액 조회와 영속화 동작을 설명하는 독자용 게시본이며, 목표 HTTP 계약은 저장소의 [api/openapi.yaml](https://github.com/crabitteam2/crabit-backend/blob/main/api/openapi.yaml)에 있다.

`CardBalanceProvider`는 외부 카드 잔액을 가져오는 유일한 경계다. 동기화는 주입된 `Clock`에서 한 시각을
확정하고, 데이터베이스 계정 잠금 없이 provider를 호출한 뒤 기존 트랜잭션 관측 서비스를 통해 성공 또는
`BALANCE_SYNC_FAILED`를 기록한다. 따라서 0이 아닌 변화는 기존의 정확한 delta 원장 근거를 유지하고,
변화가 0이거나 조회가 실패하면 잔액 변경 event를 만들지 않는다.

`observedAt`은 설정된 clock으로 측정한 실제 조회 시도 시각이며 순서를 인위적으로 맞추기 위해 다시 쓰지
않는다. Provider 호출은 계정 잠금 밖에서 실행된다. 결과가 완료되면 데이터베이스 계정 잠금이
`accountLookupVersion`을 배정하고, 성공 관측의 계보와 최신 잔액 조회는 이 version을 따른다. 따라서
고정 clock에서 여러 provider 호출의 완료 순서가 뒤바뀌어도, 재시작하거나 여러 애플리케이션 instance를
사용해도 영속화된 이력은 선형으로 유지된다. 잔액 동기화로 만든 mismatch adjustment 연결도 같은
데이터베이스 영속화 순서를 따른다. 원장과 관측 timestamp에는 실제 시도 시각을 보존하되, 해결된 episode의
경계는 마지막 event 시각보다 앞서지 않도록 제한하여 역순 완료가 유효한 관측을 되돌리지 못하게 한다.

`e2e` 프로필은 `DeterministicCardBalanceAdapter`와 `CardBalanceScriptControl`을 제공한다. 테스트는 계정별로
성공 또는 실패 응답을 queue에 넣고 각 계정은 자기 queue를 삽입 순서대로 소비한다. 비어 있거나 모두 소비한
queue는 명시적인 실패다. E2E clock은 `crabit.e2e.clock.instant`로 고정하므로 같은 Seed 데이터, clock 값,
script를 사용하면 같은 의미의 관측과 원장 순서를 재현한다.

`e2e` 밖에서는 scripted adapter와 mutation control이 모두 존재하지 않는다. 실제 provider adapter가 설정될
때까지 production-safe provider는 실패를 반환하며 잔액을 임의로 만들지 않는다.

본문이 없는 공개 refresh endpoint는 항상 `USER_REQUESTED`를 사용한다. `PRE_DEPOSIT`은 조회 트랜잭션이
commit된 뒤 `DepositBalanceProof`를 반환하는 내부 application seam으로만 노출된다. 입금 전 조회가 실패하면
실패 관측을 먼저 commit한 뒤 예외를 던지므로 호출자는 Wish 입금 트랜잭션에 진입하지 않는다.
`AUTO_DAILY`는 활성 계정 UUID를 안정적인 순서로 방문하며 계정별 실패를 격리하므로 이후 계정도 계속
시도한다. Cron expression과 zone은 운영 설정이며 사용자에게 보장되는 정확한 실행 시각이 아니다.
