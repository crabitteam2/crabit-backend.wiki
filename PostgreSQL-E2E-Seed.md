# PostgreSQL 마이그레이션과 E2E Seed

> 문서 탐색: 전체 문서와 권위 경계는 [백엔드 Wiki 홈](Home)에서 확인한다. 이 페이지는 Flyway, 실행 프로필, 결정적 Seed fixture, PostgreSQL 검증 절차를 설명하는 독자용 게시본이다.

PostgreSQL schema 생성은 Flyway가 담당한다. `V1__wish_schema.sql`은 위시 데이터 모델의 14개 table,
portable check와 foreign key, PostgreSQL 현재 행 unique index를 생성한다. `prod`와 `e2e` 모두
`spring.jpa.hibernate.ddl-auto=validate`를 사용한다. 기본 test 프로필은 Flyway를 비활성화하여 기존 H2
단위·slice 테스트를 PostgreSQL 증거와 분리한다.

## 프로필

- `prod`: `CRABIT_DATABASE_URL`, `CRABIT_DATABASE_USERNAME`, `CRABIT_DATABASE_PASSWORD`를 설정한다. Flyway가 실행되고 Hibernate가 검증하며 Seed bean은 활성화되지 않는다.
- `e2e`: PostgreSQL datasource를 제공한다. Flyway와 Hibernate 검증이 실행되고 결정적 Seed fixture와 Bearer 인증이 활성화된다.
- 시작 시 Seed가 소유한 행을 지우고 canonical fixture를 복원해야 할 때만 격리된 E2E 데이터베이스에서 `crabit.e2e.seed.reset-on-startup=true`를 사용한다. 기본값은 기존 행을 보존하는 멱등 insert 방식이다.

## 결정적 persona와 token

| Persona | Token | Principal | 학원 관계 |
|---|---|---|---|
| owner | `seed-owner-token` | student `...0201` | primary academy, active account |
| same-academy friend | `seed-friend-token` | student `...0202` | owner와 현재 친구 관계 |
| same-academy nonfriend | `seed-nonfriend-token` | student `...0203` | 현재 membership, 친구 관계 없음 |
| blocked student | `seed-blocked-token` | student `...0204` | owner가 현재 차단 중 |
| other-academy student | `seed-other-academy-token` | student `...0205` | 다른 학원에만 소속 |
| same-academy staff | `seed-staff-token` | staff `...0206` | 메모리 내 E2E principal, student 행 없음 |

Owner 계정은 `00000000-0000-0000-0000-000000000301`이다. 초기 Wish는 `...0401`(노트북, 진행 중,
친구 공개)과 `...0402`(여름 캠프, 목표 금액 도달, 학원 공개)다. ID, timestamp, 관계, 금액, token은 초기화와
reset을 반복해도 고정된다.

Token이 없거나 알려지지 않은 token이면 `WWW-Authenticate: Bearer`와 함께 `401 AUTH_REQUIRED`를 반환한다.
알려진 staff token은 인증되지만 학생 전용 `/v1/**` 표면에서는 `403 FORBIDDEN`을 받는다. 기본 principal로
대체하는 fallback은 없다.

## 검증

PostgreSQL 검사는 실행 중인 Docker daemon이 필요하며 H2로 대체하지 않는다.

```shell
./gradlew test --tests '*PostgresMigrationIT' --tests '*DatabaseConstraintIT' --tests '*SeedFixtureIT' --tests '*SeedAuthenticationIT' --console=plain
./gradlew test --console=plain
```
