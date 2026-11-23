# Turnstile 설정과 사용법

Last updated: 2026-11-23 10:15 +0900

> **UI 시연과 실제 서버 검증은 다른 작업입니다.** 현재 프론트는 실제 위젯 + 목업 요청이며, 키만 바꿔도 실제 서버에 연결되지는 않습니다.
> 기준: 2026-11-17, `dev` `051f5e3`. 운영 키·배포 설정·실제 토큰 E2E는 **미확인**입니다. 현재 상태는 [도입 안내](Turnstile-도입-안내), 선택 근거는 [트레이드오프](Turnstile-도입-트레이드오프)를 봅니다.

## 1. 내가 하려는 작업부터 고르기

| 목적 | 필요한 준비 | 검증할 수 있는 것 |
| --- | --- | --- |
| 기존 백엔드 개발만 계속 | Turnstile 설정 불필요. 기본값은 꺼짐 | 기존 API·한도 동작 |
| 프론트에서 확인 창 시연 | 프론트 실행. 키를 안 넣으면 테스트 sitekey 사용 | 위젯 표시·시연 성공/실패·폼 상태 변화 |
| 로컬 실제 서버 검증 | dev 위젯의 실제 sitekey/secret + 백엔드 설정 + API 호출 경로 | Siteverify의 토큰·action·hostname 판정 |
| 운영 적용 | 실제 API 연동 + prod 키·hostname·CORS·프록시 확인 + E2E | 배포 환경 전체 흐름 |

## 2. 프론트 목업을 시연하려면

프로젝트 루트에서 실행합니다.

```bash
cd frontend
npm ci
npm run dev:mock
```

`npm run dev`는 백엔드에 연결하는 API 모드입니다([로컬 실행 가이드](로컬-실행-가이드)). [PR #141](https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/pull/141) 병합 전 브랜치에는 `dev:mock`이 없으니 `npm run dev`로 목업을 띄웁니다.

기본 주소는 `http://localhost:3000`입니다. `VITE_TURNSTILE_SITEKEY`가 비어 있으면 공개 테스트 sitekey `1x00000000000000000000AA`(항상 통과)를 사용합니다. **secret은 필요하지 않습니다.** 위젯 스크립트를 불러오려면 인터넷 연결이 필요합니다.

### 클릭 확인 창

1. 내 캠퍼스 클릭 화면으로 이동합니다.
2. `[시연] 도구`의 **`[시연] 어뷰징 의심 표시 (봇 확인 요구)`**를 켭니다.
3. 캠퍼스를 클릭하면 클릭 처리가 멈추고 확인 창이 열립니다.
4. 테스트 위젯의 콜백 이후 목업 확인 요청이 성공하면 표시가 해제됩니다.
5. `[시연] 요청` 모드를 실패로 바꾸면 오류 안내와 **다시 시도**를 확인할 수 있습니다. 창만 닫으면 의심 표시는 남습니다.

### 비회원 문의

1. `서비스 흐름` 메뉴에서 **`📮 비회원 문의`**를 엽니다.
2. 이메일·제목·본문을 입력해 두 번 접수합니다.
3. 세 번째부터 폼 아래에 위젯이 나타나고, 토큰을 받으면 보관한 문의를 재전송합니다.
4. 다섯 건까지 접수되고 여섯 번째부터 한도 안내가 나옵니다.
5. **`[시연] 보낸 문의 수 초기화`**로 처음부터 다시 확인합니다.

**목업의 한계:** 문의 수는 실제 IP나 1시간 창이 아니라 해당 화면의 메모리에서 셉니다. 목업은 토큰을 검증하지 않으며, `ABUSE_VERIFICATION_FAILED`도 실제 서버 응답으로 재현하지 않습니다. 위젯 로드 실패 후 빈 토큰으로 시연이 성공해도 서버의 fail-open이 검증된 것은 아닙니다.

근거: [프론트 실행 명령][package], [sitekey 선택][frontend-config], [클릭 UI][click-ui], [문의 UI][support-ui].

## 3. 실제 검증을 위한 환경 설정

### 키의 역할

| 설정 | 위치 | 용도 |
| --- | --- | --- |
| `VITE_TURNSTILE_SITEKEY` | 프론트 빌드/개발 서버 환경 | 공개 sitekey. 브라우저 위젯 생성 |
| `TURNSTILE_ENABLED` | 백엔드 환경 | 기본 `false`. `true`일 때 표시·검증 활성화 |
| `TURNSTILE_SECRET` | 백엔드 환경에만 | 해당 위젯의 비밀 키. 프론트·저장소·Wiki·로그에 넣지 않기 |
| `TURNSTILE_HOSTNAMES` | 백엔드 환경 | Siteverify 응답에 허용할 **프론트 hostname**. 쉼표로 구분 |

설정 예시의 `<...>`는 실제 값으로 바꿉니다. 비밀 값은 팀의 비공개 전달 경로로 받고, 아래 예시를 실제 키와 함께 공개 채널에 붙이지 않습니다.

```dotenv
# 백엔드 로컬 설정: 기존 필수 설정에 추가
TURNSTILE_ENABLED=true
TURNSTILE_SECRET=<dev 위젯의 secret>
TURNSTILE_HOSTNAMES=localhost,127.0.0.1
```

```dotenv
# frontend/.env.local 등 프론트 개발 환경에만
VITE_TURNSTILE_SITEKEY=<같은 dev 위젯의 sitekey>
```

- 백엔드는 기존 `spring.config.import`로 루트 `.env`를 읽습니다. 그 외 DB·Redis·JWT 등의 기존 설정도 필요합니다. 프론트 설정과 백엔드 설정은 서로 다른 환경입니다.
- sitekey를 바꾸면 개발 서버를 다시 시작합니다. 운영 프론트는 해당 환경 변수로 **다시 빌드**합니다.
- 기능을 켰는데 secret 또는 hostname 목록이 없으면 백엔드가 시작하지 않습니다.
- `TURNSTILE_HOSTNAMES`에는 `https://`·포트·경로가 아닌 `localhost`, `www.devcproject.cloud` 같은 hostname을 넣습니다. 서버는 응답 hostname과 일치하는지 검사합니다.
- `prod` 프로필에서 허용 목록에 `localhost` 또는 `127.0.0.1`이 있으면 시작하지 않습니다.
- 실제 백엔드가 켜져 있어도 **현재 UI는 여전히 목업**입니다. 아래 API를 별도 클라이언트로 호출하거나 프론트 API 연동을 구현해야 합니다.

근거: [서버 설정][server-config], [시작 시 검증][turnstile-config], [프론트 환경 변수 예시][frontend-env].

### Cloudflare 테스트 키를 실제 서버 검증에 그대로 쓰면 안 되는 이유

공식 테스트 secret의 성공 응답은 hostname이 `example.com`으로 고정되고 **action이 없습니다**. 우리 서버는 hostname과 action을 모두 검사하므로, "항상 통과" 테스트 키 쌍으로도 애플리케이션 검증이 실패합니다.

자동 테스트는 가짜 `TurnstileVerifier` 또는 `MockRestServiceServer`를 사용합니다. 실제 연결 검증에는 dev 위젯 키를 사용하고, 테스트를 위해 운영 hostname/action 검사를 느슨하게 바꾸지 않습니다([공식 테스트 문서](https://developers.cloudflare.com/turnstile/troubleshooting/testing/), 2026-11-05 갱신).

## 4. 프론트·API를 연결할 때의 계약

### API와 action

| API | 토큰 전달 | 기대 action | 주요 응답 |
| --- | --- | --- | --- |
| `POST /api/v1/clicks` | 기존 요청 형식 유지 | 해당 없음 | 한도 초과 429 → 이후 표시가 있으면 403 REQUIRED |
| `POST /api/v1/abuse/verification` | JSON `turnstileToken`. **로그인 필요** | `abuse_click` | 통과 204, 거절 403 FAILED, 확인 시도 초과 429 |
| `POST /api/v1/supports` | 기존 문의 JSON에 선택 필드 `turnstileToken` 추가 | `support_guest` | 접수 201, 확인 필요/거절 403, 한도 초과 429 |

`REQUIRED`와 `FAILED`는 각각 아래의 전체 에러 코드를 줄여 쓴 것입니다. 메시지 문자열이 아니라 **HTTP 상태 + 응답 `code`**로 분기합니다. 모든 403을 봇 확인 창으로 처리하면 안 됩니다.

```json
{
  "code": "ABUSE_VERIFICATION_REQUIRED",
  "message": "자동 입력 방지 확인이 필요합니다.",
  "data": null
}
```

| 상태·코드 | 프론트 처리 |
| --- | --- |
| 403 `ABUSE_VERIFICATION_REQUIRED` | 요청 중단, 위젯 표시 |
| 403 `ABUSE_VERIFICATION_FAILED` | 실패 안내 후 사용자 재시도 때 새 토큰 사용 |
| 클릭 확인 204 | 본문 없음. JSON 파싱 없이 표시 해제·클릭 재개 |
| 문의 201 | 접수 완료 처리. 성공 응답은 공통 응답 본문 사용 |
| 429 `COMMON_TOO_MANY_REQUESTS` | 한도 안내. 확인을 무한 재시도하지 않기 |
| 400 `COMMON_INVALID_INPUT` | 입력 검증 실패. 토큰 2048자 초과도 여기에 해당 |
| 401 | 인증 처리. 비회원 문의도 잘못된 Authorization 토큰을 보내면 익명으로 우회하지 않고 401 |

### 클릭 확인 요청

```http
POST /api/v1/abuse/verification
Authorization: Bearer <accessToken>
Content-Type: application/json

{"turnstileToken":"<위젯에서 받은 새 토큰>"}
```

스크립트 로드에 실패했다면 `{"turnstileToken":""}` 또는 `{}`를 보낼 수 있습니다. **HTTP 요청 본문 자체를 없애는 것과 빈 JSON 객체는 다릅니다.** 본문 없는 요청을 예시로 삼지 않습니다.

### 비회원 문의 요청

처음 제출할 때는 `turnstileToken`을 생략해도 됩니다. 403 REQUIRED를 받은 뒤 같은 문의에 새 토큰을 붙입니다.

```json
{
  "recipientEmail": "guest@example.com",
  "title": "서비스 이용 문의",
  "content": "문의 내용입니다.",
  "turnstileToken": "<위젯에서 받은 새 토큰>"
}
```

| 문의 토큰 값 | 확인 구간(3~5건째)의 의미 |
| --- | --- |
| 필드 생략 또는 `null` | 아직 확인하지 않음 → 403 REQUIRED. Siteverify 호출 없음 |
| 빈 문자열 `""` | 스크립트 로드 실패 경로 → 서버가 Siteverify 호출. 거절이면 403 FAILED, 연결 불가면 fail-open |
| 비어 있지 않은 문자열 | 실제 검증. 정상 토큰·기대 action·허용 hostname이 모두 맞아야 통과 |

비회원은 첨부를 보낼 수 없으므로 `attachFileUrl`을 생략하거나 `null`로 보냅니다. 비회원 호출에는 잘못되거나 만료된 회원 토큰을 붙이지 않습니다.

### 현재 목업에서 바꿀 지점

1. 클릭의 실제 403 REQUIRED를 받으면 클릭 전송을 멈추고 `setAbuseFlagged(true)`에 해당하는 상태를 켭니다. 최초 한도 초과 응답은 429임을 함께 처리합니다.
2. `BotCheckDialog`의 `submit`을 목업 요청에서 실제 확인 API 호출로 교체하고 204·403·429를 구분합니다.
3. `SupportGuestScreenPhone`의 `send`에서 목업 요청·`judgeGuestSupport` 대신 실제 문의 API를 호출하고 201·403 REQUIRED·403 FAILED·429를 처리합니다. **현재 문의 UI의 실패 판정은 목업 네트워크 오류뿐이므로, 서버의 FAILED도 안내·reset 경로에 연결해야 합니다.**
4. 공통 `useTurnstileWidget`과 action 상수는 재사용합니다. 성공하면 창/확인 영역이 사라지며 위젯을 `remove`하고, 실패 후 **다시 시도**를 누를 때 `reset`해 새 토큰을 받습니다. 실패 직후 무조건 자동 reset하면 토큰 콜백과 요청이 반복될 수 있습니다(**추론**).

근거: [확인 컨트롤러][controller], [문의 DTO][support-dto], [비회원 확인][support-check], [문의 컨트롤러][support-controller], [위젯 훅][widget].

## 5. 운영 담당자가 준비할 것

다음은 **적용 절차**이며 현재 발급·배포가 끝났다는 의미가 아닙니다.

1. Cloudflare 대시보드 → **Turnstile → Add widget**에서 dev/prod 위젯을 분리합니다. 이 구현의 `challenges.cloudflare.com` 엔드포인트에 맞는 **Rest of World**를 선택하고, 모드는 **Managed**로 설정합니다([공식 생성 절차](https://developers.cloudflare.com/turnstile/get-started/widget-management/dashboard/)).
2. dev 위젯에 로컬 프론트 hostname(`localhost`, `127.0.0.1`)을, prod에는 운영 프론트 hostname을 등록합니다. 예정값은 `www.devcproject.cloud`입니다.
3. 각 환경에 **같은 위젯에서 발급된** sitekey/secret을 짝지어 배포합니다. prod secret을 개발자 로컬용으로 공유하지 않습니다.
4. 서버 `TURNSTILE_HOSTNAMES=www.devcproject.cloud`, 프론트 `VITE_TURNSTILE_SITEKEY=<prod sitekey>`를 설정합니다. 위젯은 프론트에서 실행되므로 백엔드 `api.devcproject.cloud`를 프론트 hostname 대신 넣지 않습니다.
5. `CORS_ALLOWED_ORIGINS`에는 hostname만이 아닌 `https://www.devcproject.cloud` 같은 **origin**을 설정합니다. `getRemoteAddr()`가 프록시 뒤에서 실제 사용자 IP인지 [Issue #66](https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/issues/66) 설정도 확인합니다.
6. 실제 API 연결과 아래 E2E가 준비된 뒤 `TURNSTILE_ENABLED=true`로 켜고 서버를 재시작/재배포합니다.

## 6. 검증과 문제 해결

### 자동 검사

```bash
# 프로젝트 루트. 백엔드는 build.gradle.kts의 Java 25 toolchain 필요
./gradlew test --tests '*CloudflareTurnstileVerifierTest' --tests '*TurnstileConfigTest' --tests '*AbuseVerificationServiceTest' --tests '*SupportBotCheckTest'

# Docker가 필요한 실제 DB·Redis 통합 테스트. TurnstileVerifier는 가짜 빈 사용
./gradlew integrationTest --tests '*AbuseVerificationIntegrationTest' --tests '*SupportGuestBotCheckIntegrationTest'

# 프론트 타입 검사와 전체 테스트
cd frontend
npm run lint
npm test
```

2026-11-17 이 문서 작성 시 **프론트 타입 검사와 434개 테스트는 통과**했습니다. 백엔드 재실행은 샌드박스의 Gradle 캐시 쓰기 제한으로 시작하지 못했습니다. 기존 구현 결과에는 백엔드 단위·통합 테스트 통과 기록이 있지만, 이번 실행 결과로 대체하지 않습니다.

### 실제 키 E2E에서 확인할 것

- 클릭: 한도 초과 429 → 다음 클릭 403 REQUIRED → 정상 확인 204 → 클릭 재개. 점수·중복 제출 부작용 없는지 확인.
- 문의: 1~2건 토큰 없이 접수 → 3~5건 토큰 요구 → 6건째 429. 확인 단계 403은 문의 수를 늘리지 않는지 확인.
- 가짜 토큰·다른 action·허용 밖 hostname은 403 FAILED인지 확인.
- 같은 토큰은 새 idempotency 요청으로 재사용을 검사합니다. [공식 문서](https://developers.cloudflare.com/turnstile/get-started/server-side-validation/)는 전파 지연이 있으며 **첫 성공 후 5초 이상 지난 재검증의 99% 이상 거절**을 SLO로 설명합니다. 즉시 재사용이 성공할 수 있으므로 시간을 두고 관찰하고, 절대적인 즉시 거절 보장으로 문서화하지 않습니다.
- 허가된 테스트 환경에서 브라우저 로드 실패와 백엔드 연결 불가를 각각 재현합니다. 빈 토큰이라도 Siteverify가 응답하면 거절, 연결 불가 판정일 때만 통과·WARN인지 확인.

### 자주 만나는 문제

| 증상 | 먼저 확인할 것 |
| --- | --- |
| 켰더니 서버 시작 실패 | secret·hostname 누락, prod에 로컬 hostname 포함 여부 |
| 위젯은 성공했는데 서버가 403 | 테스트 키 사용 여부, sitekey/secret 짝, action(`abuse_click`/`support_guest`), 응답 hostname |
| 로컬 스크립트만 차단했는데 403 | 정상일 수 있음. 백엔드가 Cloudflare에 닿으면 빈 토큰은 거절됨 |
| 확인 직후 429 | 확인 API 10분 10회 한도인지 확인. 클릭 확인 성공 시 표시가 있었는지·한도 카운터 삭제가 됐는지도 확인 |
| 반복해서 FAILED | 이미 소비·만료된 토큰 재전송 여부. 새 토큰으로 시도 |
| 화면에서 성공했는데 DB에 문의가 없음 | 현재 프론트는 목업. 실제 API 요청이 나갔는지부터 확인 |
| `fail-open` 경고가 계속 발생 | 네트워크·시간 초과·5xx·429·응답 형식 확인. secret 오류는 별도 ERROR이며 fail-open 대상 아님 |

## 관련 문서

- [도입 안내](Turnstile-도입-안내) · [기술 선택과 트레이드오프](Turnstile-도입-트레이드오프)
- [환경 변수 추가 시 가이드](환경-변수-추가-시-가이드) · [공통 응답과 예외 처리 가이드](공통-응답과-예외-처리-가이드)

[package]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/051f5e3fbf9b62214678c2bddef0818177ecd5fa/frontend/package.json#L6-L14
[frontend-config]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/051f5e3fbf9b62214678c2bddef0818177ecd5fa/frontend/src/utils/turnstile.ts#L6-L40
[click-ui]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/051f5e3fbf9b62214678c2bddef0818177ecd5fa/frontend/src/components/BotCheckDialog.tsx#L16-L69
[support-ui]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/051f5e3fbf9b62214678c2bddef0818177ecd5fa/frontend/src/components/SupportGuestScreenPhone.tsx#L25-L102
[server-config]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/051f5e3fbf9b62214678c2bddef0818177ecd5fa/src/main/resources/application.yaml#L1-L12
[turnstile-config]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/051f5e3fbf9b62214678c2bddef0818177ecd5fa/src/main/java/com/back/nbe1214finalsour/global/turnstile/TurnstileConfig.java#L31-L56
[frontend-env]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/051f5e3fbf9b62214678c2bddef0818177ecd5fa/frontend/.env.example#L11-L13
[controller]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/051f5e3fbf9b62214678c2bddef0818177ecd5fa/src/main/java/com/back/nbe1214finalsour/domain/abuse/controller/AbuseVerificationController.java#L23-L35
[support-dto]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/051f5e3fbf9b62214678c2bddef0818177ecd5fa/src/main/java/com/back/nbe1214finalsour/domain/support/dto/SupportCreateRequest.java#L18-L28
[support-check]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/051f5e3fbf9b62214678c2bddef0818177ecd5fa/src/main/java/com/back/nbe1214finalsour/domain/support/service/SupportBotCheck.java#L46-L66
[support-controller]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/051f5e3fbf9b62214678c2bddef0818177ecd5fa/src/main/java/com/back/nbe1214finalsour/domain/support/controller/SupportController.java#L38-L51
[widget]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/051f5e3fbf9b62214678c2bddef0818177ecd5fa/frontend/src/hooks/useTurnstileWidget.ts#L13-L60
