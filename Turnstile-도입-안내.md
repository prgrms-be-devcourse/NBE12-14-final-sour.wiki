# Turnstile 도입 안내 — 현재 상태와 동작 흐름

Last updated: 2026-11-17 12:18 +0900

> **백엔드 구현과 프론트 목업은 `dev`에 머지되었습니다. 실제 API 연동·운영 적용까지 끝난 것은 아닙니다.**
> 기준: 2026-11-17, `dev` [`051f5e3`](https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/commit/051f5e3fbf9b62214678c2bddef0818177ecd5fa). 코드·공식 문서로 확인한 내용은 사실로, 해석은 **추론**, 제안은 **권고**, 확인하지 못한 운영 상태는 **미확인**으로 표시합니다.

**읽는 순서:** 이 문서 → [기술 선택과 트레이드오프](Turnstile-도입-트레이드오프) → [설정·시연·API 사용법](Turnstile-설정과-사용법)

## 1. 무엇을 위한 기능인가요?

**기존 어뷰징 한도에 걸린 클릭과, 같은 IP에서 몰리는 비회원 문의에만 추가로 봇 확인을 요구하는 기능입니다.** 로그인·이메일 인증 코드·회원 문의·WebSocket 채팅은 이번 적용 범위가 아닙니다.

Turnstile은 Cloudflare의 CAPTCHA 대체 서비스입니다. 브라우저의 위젯이 토큰을 발급하고, 우리 백엔드가 Cloudflare의 **Siteverify API**에 토큰이 유효한지 확인합니다. 위젯만 보이는 것으로는 요청을 보호할 수 없습니다.

실제 위젯을 만들 때는 **Managed 모드**를 사용하는 계획입니다. 이 모드는 위험도에 따라 자동으로 진행하거나 체크박스를 요구하며, 이미지 맞히기 방식은 아닙니다. 운영 위젯이 실제로 이 설정으로 만들어졌는지는 **미확인**입니다.

## 2. 지금 어디까지 되었나요?

| 구분 | 확인된 상태 | 팀원이 알아둘 점 |
| --- | --- | --- |
| 백엔드 | [PR #84](https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/pull/84)로 머지 | 토큰 검증, 클릭 의심 표시·확인 API, 비회원 문의 조건부 검증 구현 |
| 프론트 | [PR #85](https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/pull/85)로 머지 | 실제 Cloudflare 위젯을 사용하지만, 앱 요청과 응답 판정은 **목업** |
| 기능 기본값 | `turnstile.enabled: false` | 서버에서 명시적으로 켜야 동작. 배포 환경의 실제 값은 **미확인** |
| 키·도메인 | 작업 기록상 dev/prod 위젯 준비가 남아 있음 | 예정 프론트 도메인은 `www.devcproject.cloud`. 실제 발급·등록·배포 상태는 **미확인** |
| 운영 검증 | 실제 키와 실제 API를 함께 사용한 E2E는 완료 근거 없음 | 테스트 위젯이 통과했다고 운영 봇 방어가 검증된 것은 아님 |

근거: [서버 기본 설정][config], [클릭 목업의 요청 처리][click-ui], [문의 목업의 요청 처리][support-ui].

### 다음에 해야 할 일

- 실제 프론트 요청을 백엔드 API에 연결하고, 응답의 `code`로 분기합니다.
- dev/prod 위젯과 키를 분리하고, hostname·CORS·실제 사용자 IP 전달을 확인합니다.
- 운영에서 켜기 전에 정상 토큰·잘못된 토큰·재사용·연결 장애를 포함한 E2E를 확인합니다.
- 기존 작업 기록상 위젯 준비는 SCRUM-120, 운영 E2E는 SCRUM-123입니다. 이 문서는 Jira 상태를 실시간 조회한 결과가 아닙니다.

## 3. 클릭은 어떻게 동작하나요?

아래는 **서버에서 Turnstile을 켰을 때**의 동작입니다. 한도는 화면을 누른 횟수와 API 요청 횟수를 구분해서 봐야 합니다.

| 기존 한도 | 기준 | 초과 응답 |
| --- | --- | --- |
| 행동 한도 | 회원당 **10초에 12번의 API 요청** | 429 `CLICK_TOO_FREQUENT` |
| 클릭 수 한도 | 회원당 **1분에 900클릭** | 429 `CLICK_COUNT_EXCEEDED` |

```text
일반 클릭 → 기존 한도 검사 → 점수 반영
    ↓ 한도 초과
그 요청은 기존대로 429 + 회원별 "확인 필요" 표시 저장
    ↓ 다음 클릭 요청
403 ABUSE_VERIFICATION_REQUIRED
    ↓ 프론트가 클릭 전송을 멈추고 위젯 표시
토큰 발급 → POST /api/v1/abuse/verification
    ├─ 통과 / Cloudflare 연결 불가 → 204 → 클릭 재개
    └─ 거절 → 403 ABUSE_VERIFICATION_FAILED → 새 토큰으로 다시 확인
```

- 의심 표시는 Redis의 `abuse:verify:user:{userId}`에 저장되며 기본 TTL은 **24시간**입니다.
- 표시가 있는 요청은 중복 제출 검사보다 먼저 막습니다. 이 요청은 점수를 올리지 않고 `submissionId`도 소비하지 않습니다.
- **표시가 있던 회원이 확인을 통과하면, 표시와 행동·클릭 한도 카운터를 함께 삭제합니다.** 확인 직후 같은 한도 창 때문에 다시 막히지 않게 하는 동작입니다. 부정행위 순위 기록은 삭제하지 않습니다.
- 별도의 유예 시간은 없습니다. 다시 한도를 넘으면 다시 표시됩니다. 다만 표시를 지우지 않아도 TTL이 끝나면 해제됩니다.
- 확인 API는 로그인 필요, 회원당 **10분에 10번**입니다. 표시가 없더라도 기능이 켜져 있으면 검증과 시도 한도는 적용하며, 클릭 한도 카운터는 지우지 않습니다.

근거: [클릭 처리 순서][click-service], [의심 표시·확인 서비스][abuse-service], [클릭 통합 테스트][click-test].

## 4. 비회원 문의는 어떻게 동작하나요?

**같은 IP의 고정 1시간 창**을 기준으로 봅니다. 자정이나 매 정각 초기화가 아니라, 첫 한도 카운트부터 1시간입니다.

| 이번 창의 문의 순서 | 토큰 | 결과 |
| --- | --- | --- |
| 1~2건째 | 불필요 | 기존 절차대로 접수, 정상 시 201 |
| 3~5건째 | 필요 | 없으면 403 `ABUSE_VERIFICATION_REQUIRED`, 거절되면 403 `ABUSE_VERIFICATION_FAILED` |
| 3~5건째, 검증 통과 또는 Cloudflare 연결 불가 | 있음. 스크립트 로드 실패 때는 빈 문자열 | 기존 한도 검사 후 접수, 정상 시 201 |
| 6건째부터 | 확인하지 않음 | 429 `COMMON_TOO_MANY_REQUESTS` |

- 첫 403 이후 폼 아래에 위젯을 띄우고, 보관해 둔 같은 문의에 토큰을 붙여 재전송합니다.
- 봇 확인 단계에서 403이 된 요청은 저장되지 않고 문의 한도도 소비하지 않습니다. 반면 **한도 카운트 후 DB 저장에서 실패한 요청은 카운트를 되돌리지 않습니다.**
- 문의에서는 토큰 **필드 생략/`null`**과 **빈 문자열 `""`**의 의미가 다릅니다. 자세한 예시는 [사용법](Turnstile-설정과-사용법)을 봅니다.
- 회원 문의에는 Turnstile 검증을 적용하지 않지만, 기존 회원별 문의 한도는 유지됩니다.
- IP를 공유하는 학교 와이파이에서는 비회원끼리 같은 한도를 공유합니다. 동시 요청에서는 토큰 요구 시작 경계가 어긋날 수 있지만, 최종 5건 한도는 Redis의 원자적 증가로 검사합니다.

근거: [비회원 봇 확인][support-check], [문의 등록 순서][support-service], [문의 한도][support-limit].

## 5. Cloudflare 장애 때는 왜 통과시키나요?

팀 결정은 **가용성을 우선하는 fail-open**입니다. 단, "위젯이 안 보이면 통과"가 아니라 **백엔드의 검증 결과**로 결정합니다.

| 백엔드가 관찰한 상황 | 처리 |
| --- | --- |
| 정상 토큰 + 기대한 action + 허용 hostname | 통과 |
| 잘못된·만료된 토큰, 재사용 감지, action·hostname 불일치 | 거절, 403 |
| secret 오류, 429를 제외한 Cloudflare 4xx | 거절, 403. secret 오류는 ERROR 로그 |
| 연결 실패·시간 초과·5xx·429·`internal-error`·해석 불가능한 응답 | 같은 `idempotency_key`로 1번 재시도. 계속 실패하면 `UNAVAILABLE` → 통과 + WARN 로그 |

연결·읽기 시간 제한의 기본값은 각각 **3초**이고 최대 2회 시도합니다. **전체 요청이 반드시 3초 안에 끝난다는 뜻은 아닙니다.** Redis 장애나 우리 서버 장애까지 통과시키는 정책도 아닙니다.

브라우저에서 스크립트를 못 불러오면 빈 토큰을 보내 백엔드에 판단을 맡깁니다. 이때 Siteverify가 정상 응답하면 빈 토큰은 거절됩니다. 브라우저 차단만으로 우회되는 구조는 아닙니다. **현재 목업 화면의 성공/실패는 이 서버 판단을 재현한 것이 아닙니다.**

근거: [Siteverify 호출·재시도·판정][verifier], [연결·읽기 시간 제한][turnstile-config].

## 6. 이것만은 오해하지 않기

- Turnstile은 봇을 완전히 구분한다는 보장이 아니라 **자동화 공격의 비용을 높이는 추가 방어선**입니다(**추론**).
- 기존 한도는 없어지지 않습니다. 클릭은 확인 성공 시 해당 회원의 한도 창을 새로 시작하며, 문의는 한도를 초기화하지 않습니다.
- 현재 프론트는 토큰을 백엔드에 검증받지 않습니다. 실제 키를 넣는 것만으로 API 연동이 완성되지는 않습니다.
- 토큰은 300초 유효하고 1회 사용을 전제로 합니다. 재사용 감지는 전파 지연이 있어 거의 동시에 보낸 요청이 모두 성공할 수 있으므로, 업무 중복 방지는 별도로 유지해야 합니다([공식 서버 검증 문서][cf-server]).

## 참고와 코드 위치

- 기술 선택: [Turnstile 도입 트레이드오프](Turnstile-도입-트레이드오프)
- 개발·운영 절차: [Turnstile 설정과 사용법](Turnstile-설정과-사용법)
- 논의 배경: [GitHub Issue #83](https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/issues/83). 이슈 종료 여부와 운영 검증 완료 여부는 별개입니다.
- 공식 문서: [개요](https://developers.cloudflare.com/turnstile/), [위젯 모드](https://developers.cloudflare.com/turnstile/concepts/widget/), [서버 검증][cf-server] (2026-11-17 열람)

[config]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/051f5e3fbf9b62214678c2bddef0818177ecd5fa/src/main/resources/application.yaml#L68-L95
[click-ui]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/051f5e3fbf9b62214678c2bddef0818177ecd5fa/frontend/src/components/BotCheckDialog.tsx#L24-L37
[support-ui]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/051f5e3fbf9b62214678c2bddef0818177ecd5fa/frontend/src/components/SupportGuestScreenPhone.tsx#L43-L73
[click-service]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/051f5e3fbf9b62214678c2bddef0818177ecd5fa/src/main/java/com/back/nbe1214finalsour/domain/click/service/ClickService.java#L61-L81
[abuse-service]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/051f5e3fbf9b62214678c2bddef0818177ecd5fa/src/main/java/com/back/nbe1214finalsour/domain/abuse/service/AbuseVerificationService.java#L46-L101
[click-test]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/051f5e3fbf9b62214678c2bddef0818177ecd5fa/src/test/java/com/back/nbe1214finalsour/domain/abuse/AbuseVerificationIntegrationTest.java#L130-L246
[support-check]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/051f5e3fbf9b62214678c2bddef0818177ecd5fa/src/main/java/com/back/nbe1214finalsour/domain/support/service/SupportBotCheck.java#L46-L66
[support-service]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/051f5e3fbf9b62214678c2bddef0818177ecd5fa/src/main/java/com/back/nbe1214finalsour/domain/support/service/SupportService.java#L40-L59
[support-limit]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/051f5e3fbf9b62214678c2bddef0818177ecd5fa/src/main/java/com/back/nbe1214finalsour/domain/support/service/SupportRateLimiter.java#L50-L64
[verifier]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/051f5e3fbf9b62214678c2bddef0818177ecd5fa/src/main/java/com/back/nbe1214finalsour/global/turnstile/CloudflareTurnstileVerifier.java#L55-L132
[turnstile-config]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/051f5e3fbf9b62214678c2bddef0818177ecd5fa/src/main/java/com/back/nbe1214finalsour/global/turnstile/TurnstileConfig.java#L31-L56
[cf-server]: https://developers.cloudflare.com/turnstile/get-started/server-side-validation/
