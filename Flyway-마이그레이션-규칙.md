# Flyway 마이그레이션 규칙

**머지된 마이그레이션 파일은 고치지 않습니다. 스키마·데이터 변경은 새 버전 파일(`V{다음번호}__설명.sql`)로 추가합니다.** 주석 수정·자동 정렬도 기존 파일에 적용하지 않습니다.

상태: [이슈 #24](https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/issues/24)의 **권고**이며, 팀 합의 결과에 따라 갱신합니다. 코드 기준: dev `e788104` (PR #23 머지 직후).

## 왜 지켜야 하나요?

- 이미 적용한 SQL을 수정하면 체크섬이 달라져 기존 DB에서 앱 시작이 실패합니다. #24에서 이전 V1로 만든 DB에 새 V1을 적용해 확인한 오류입니다.
  ```text
  Migration checksum mismatch for migration version 1
  ```
- PR #23은 V1의 들여쓰기뿐 아니라 `users.credit_balance`, `credit_history` 등 실제 스키마도 바꿨습니다.
- 테스트·CI는 새 PostgreSQL 컨테이너의 빈 DB에 현재 V1부터 적용하므로 **이전 V1이 적용된 DB의 불일치를 잡지 못합니다**. 근거는 [`TestcontainersConfiguration.java`][testcontainers]의 새 컨테이너·`@ServiceConnection`, 이를 가져오는 [`@IntegrationTest`][integration], CI의 `integrationTest` 실행입니다. 테스트 메서드마다 새 DB라는 뜻은 아닙니다.

## ⚠️ `repair`는 스키마 복구가 아닙니다

- 이 체크섬 오류에 `flyway repair`를 쓰면 **이력의 체크섬을 현재 파일에 맞출 뿐**, 바뀐 열·테이블을 생성하지 않습니다. 누락된 `credit_balance`·`credit_history`를 사용하는 기능은 여전히 SQL 오류가 납니다. 일반적인 `repair`의 대상도 실제 스키마가 아니라 [스키마 이력][repair]입니다.
- **배포 DB가 생긴 뒤에는 아래 초기화 방식으로 데이터를 지우지 않고 되돌릴 수 없습니다.** 배포·공유 DB에 적용하지 마세요. 데이터 보존이 필요한 경우 기존 이력과 실제 스키마를 확인하고, 별도의 보정 마이그레이션·복구 절차를 합의해야 합니다.

## 새 마이그레이션 추가 순서

1. 최신 dev와 진행 중 PR의 번호를 확인합니다. 기준 커밋에는 **V1~V3**가 있고, **회원 PR은 V4 예정**입니다(#24 기준). V4를 빈 번호로 보고 사용하지 않습니다.
2. **PR을 올리기 전에 팀 채널에 번호·변경 내용·예상 머지 순서를 공유**합니다. 예: `V5 / 새 열 추가 / 회원 V4 머지 후` — V5도 먼저 사용 중인지 확인합니다.
3. `src/main/resources/db/migration/`에 `V{다음번호}__설명.sql`을 추가합니다. 구분자는 밑줄 **두 개**, 확장자는 `.sql`입니다. 기존 파일은 그대로 두고 새 SQL에 변경을 작성합니다. [V2 머리말][v2]에도 같은 금지 규칙이 있습니다.
4. **번호 순서대로 머지·적용**되도록 조율합니다. V5가 적용된 DB에 나중에 V4가 들어오면 기본 `outOfOrder=false`에서는 낮은 버전이 자동으로 뒤늦게 적용되지 않습니다([공식 설정][outoforder]). **(추론)** 빈 DB와 기존 DB의 적용 결과가 달라지거나 검증 오류가 날 수 있습니다. 아직 머지·적용하지 않은 PR의 번호와 의존성을 조정하고, 이미 머지된 파일을 재번호화하거나 `outOfOrder`로 우회하지 않습니다.
5. PR에서 기존 SQL이 바뀌지 않았는지 확인하고, 새 DB 적용뿐 아니라 **변경 전 버전까지 적용된 로컬 DB에 새 파일을 적용하는 경로도 점검**합니다.

## 이미 체크섬 오류가 난 로컬 DB 복구

**로컬 전용입니다. 아래 초기화는 해당 스키마의 데이터와 Flyway 이력을 모두 삭제합니다. 배포·공유 DB, 보존할 데이터가 있는 DB에서는 실행하지 않습니다.**

1. 앱을 중지하고 최신 dev를 받습니다. 버릴 수 있는 본인 로컬 DB인지 먼저 확인합니다.
2. **실제 연결 대상을 확인합니다.** [`application.yaml`][application]과 `application-prod.yaml`은 `.env`를 읽지만, 기준 코드의 YAML과 [`.env.example`][env]에는 DB 접속 URL이 없습니다. [`build.gradle.kts`][build]에는 Docker Compose 지원과 Flyway/PostgreSQL 의존성이 있고, [`compose.yaml`][compose]의 `postgres` 서비스에 DB 설정이 있습니다. 호스트 포트는 `5432`로 고정되어 있지 않습니다. **(추론)** 기본 로컬 실행은 Compose 서비스 연결을 사용하는 구성입니다. 별도 실행 환경·IDE 설정이 있으면 실제 앱의 연결을 우선 확인합니다.
3. Compose를 사용 중이면 프로젝트 루트에서 `docker compose port postgres 5432`로 매핑된 포트를 조회하고, IDE DB 연결의 호스트·포트·DB명·대상 스키마가 앱의 로컬 DB와 같은지 대조합니다. 인증값은 직접 설정 파일에서 확인하고 공유하지 않습니다. **실제 실행 환경의 접속 URL·스키마는 확인 필요**이며, 여기서 특정 값으로 단정하지 않습니다.
4. IDE의 SQL 콘솔을 그 로컬 DB에 연결합니다. **초기화 대상이 `public`임을 확인했고 그 안의 데이터를 전부 버려도 될 때만**, #24의 다음 SQL을 실행합니다. 다른 스키마이거나 대상이 불명확하면 멈추고 팀에 확인합니다.
   ```sql
   DROP SCHEMA public CASCADE;
   CREATE SCHEMA public;
   ```
5. 앱을 다시 시작해 현재 V1부터 마이그레이션이 적용되는지, 체크섬 오류가 사라지는지 로그를 확인합니다. 이 안내 작성 과정에서 팀원의 DB를 초기화하거나 복구를 실행한 것은 아닙니다.

## 팁: SQL 자동 정렬 제외

IDE의 저장 시·커밋 시 자동 정렬 대상에서 `src/main/resources/db/migration/*.sql`을 제외합니다. PR #23은 들여쓰기가 광범위하게 바뀌었습니다. 실제 SQL 변경 검토에는 다음을 쓰되, **공백만 바뀐 기존 파일도 최종 PR에서는 원복**합니다.

```bash
git diff -w 1e62dd0 e788104 -- src/main/resources/db/migration/V1__init.sql
```

[testcontainers]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/e78810400677e094876f178fb4dfa7db5cd5e238/src/test/java/com/back/nbe1214finalsour/TestcontainersConfiguration.java#L13-L17
[integration]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/e78810400677e094876f178fb4dfa7db5cd5e238/src/test/java/com/back/nbe1214finalsour/IntegrationTest.java#L14-L16
[v2]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/e78810400677e094876f178fb4dfa7db5cd5e238/src/main/resources/db/migration/V2__seed_universities.sql#L9-L10
[application]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/e78810400677e094876f178fb4dfa7db5cd5e238/src/main/resources/application.yaml#L1-L5
[env]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/e78810400677e094876f178fb4dfa7db5cd5e238/.env.example
[build]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/e78810400677e094876f178fb4dfa7db5cd5e238/build.gradle.kts#L26-L35
[compose]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/e78810400677e094876f178fb4dfa7db5cd5e238/compose.yaml
[repair]: https://documentation.red-gate.com/flyway/reference/commands/repair
[outoforder]: https://documentation.red-gate.com/fd/flyway-out-of-order-setting-277579015.html
