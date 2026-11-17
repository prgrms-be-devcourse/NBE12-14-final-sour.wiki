# Turnstile 도입 트레이드오프 — 왜 이 방식을 선택했나

Last updated: 2026-11-17 12:18 +0900

> 현재 구현 상태는 [도입 안내](Turnstile-도입-안내), 실행 방법은 [설정과 사용법](Turnstile-설정과-사용법)을 봅니다.
> 기준: 2026-11-17, `dev` `051f5e3`와 아래 공식 문서. 해석은 **추론**, 제안은 **권고**, 확인하지 못한 운영 상태는 **미확인**입니다.

## 1. 선택의 핵심

**기존 한도는 유지하되, 의심 구간에만 Turnstile을 추가하고 외부 검증 장애 때는 서비스를 계속 이용하게 합니다.**

기존 한도만으로도 과도한 요청을 거절할 수 있습니다. 다만 한도가 끝나면 자동화 도구도 다시 요청할 수 있습니다. 클릭에 "확인 필요" 표시를 남기면, 한도 창이 끝나도 확인을 요구할 수 있습니다(TTL 내). 사람에게는 확인 후 다시 이용할 경로를 제공합니다.

**추론:** 이 구조는 단순 차단보다 자동화 공격의 비용을 높일 수 있습니다. 반면 사람이 직접 풀거나 대행 서비스를 쓰는 공격까지 막는다고 보장할 수는 없습니다.

## 2. 왜 Turnstile인가요?

| 선택 근거 | 얻는 것 | 제한·주의점 |
| --- | --- | --- |
| 무료 플랜 | 현재 공식 기준 위젯 20개, 위젯당 hostname 10개, 검증 횟수 무제한 | Turnstile 사용료가 무료라는 뜻. 우리 서버·Redis·개발 운영 비용까지 0이라는 뜻은 아님 |
| 기존 인프라와 독립적으로 사용 | AWS 호스팅과 기존 DNS·API 경로를 유지하면서 도입 가능 | 브라우저와 서버에서 Cloudflare 외부 서비스에 연결해야 함 |
| Managed 모드 선택 가능 | 위험도에 따라 비대화형 처리 또는 체크박스. 이미지 퍼즐 없음 | 모든 사용자에게 무상호작용·무오탐을 보장하지 않음. 운영 위젯 설정은 아직 **미확인** |
| 서버 검증 + action·hostname 검사 | 다른 용도나 다른 사이트에서 발급된 토큰을 거절 | 프론트 UI만 붙여서는 보호되지 않음. 키·도메인 설정이 맞아야 함 |

무료 플랜과 독립 사용 가능 여부는 [공식 요금제 문서](https://developers.cloudflare.com/turnstile/plans/) (2026-08-14 갱신), Managed 모드는 [공식 위젯 문서](https://developers.cloudflare.com/turnstile/concepts/widget/) (2026-04-16 갱신), 토큰 검증은 [서버 검증 문서](https://developers.cloudflare.com/turnstile/get-started/server-side-validation/)를 2026-11-17에 확인했습니다.

## 3. 가장 단순한 대안과 비교

가장 단순한 대안은 **Turnstile 없이 기존 요청 한도만 유지**하는 것입니다. 외부 의존성과 프론트 상태 관리가 없다는 장점이 있지만, 한도 초과 후 추가 확인 없이 재시도할 수 있습니다.

| 기준 | 기존 한도만 | 의심 시 Turnstile — 현재 선택 | 매번 Turnstile |
| --- | --- | --- | --- |
| 확인 시점 | 없음 | 클릭 한도 초과 후, 비회원 문의 3건째부터 | 보호 대상 요청마다 |
| 일반 사용자 동선 | 추가 단계 없음 | 의심 구간 전에는 추가 단계 없음 | 매 요청에 위젯·토큰 처리 필요 |
| 한도 아래 자동화 | 한도만 적용 | 추가 확인이 발동하지 않음 | 첫 요청부터 토큰 요구 가능 |
| 구현 복잡도 | 가장 낮음 | 클릭 표시·확인 API·폼 재전송 필요 | 요청마다 토큰 발급·초기화 필요 |
| 외부 검증 장애 | 영향 없음 | 현재 정책은 통과, 기존 한도 유지 | 장애 정책을 별도로 결정해야 함 |
| 적합성 판단 | 간단한 총량 통제 | 평소 흐름을 유지하며 의심 구간에 추가 확인 | 첫 요청부터 확인이 중요한 저빈도 동작 |

**권고:** 현재의 "클릭·문의 조건부 확인" 범위는 유지하고, 우선 실제 API 연동과 운영 E2E를 마칩니다. 효과가 부족하다는 운영 근거가 생기면 의심 기준과 한도를 조정합니다. 로그인·회원가입까지 확장하는 것은 별도 결정입니다.

## 4. 왜 클릭과 문의의 방식이 다른가요?

| 대상 | 구현 방식 | 이유와 대가 |
| --- | --- | --- |
| 클릭 | Redis 의심 표시 + 별도 확인 API | 클릭마다 토큰을 붙이지 않고, 확인이 필요한 상태에서만 중단·재개 가능. 대신 회원별 상태와 TTL을 관리해야 함 |
| 비회원 문의 | 문의 본문에 토큰 첨부 | 폼 요청을 보관했다가 토큰과 함께 재전송하기 쉬움. 대신 재전송 중 폼 수정·중복 요청·토큰 수명을 관리해야 함 |

클릭 확인을 통과하면 **의심 표시가 있었을 때만** 행동·클릭 한도 카운터도 지웁니다. 부정행위 순위는 유지합니다. **추론:** 즉시 같은 한도에 재차 막히는 것을 피하지만, 반복해서 확인을 통과하는 공격자도 한도 창을 새로 시작할 수 있다는 대가가 있습니다.

근거: [클릭 확인 서비스][abuse], [비회원 문의 확인][support], [위젯 수명 관리][widget].

## 5. fail-open을 선택한 대가

팀은 외부 검증 서비스 장애로 게임과 문의까지 막히지 않게 하는 쪽을 택했습니다. 이는 Cloudflare가 강제하는 규칙이 아니라 **우리 애플리케이션의 정책**입니다.

| 정책 | 장점 | 단점 |
| --- | --- | --- |
| fail-open — 현재 선택 | 검증 외부 의존성의 장애가 사용자 차단으로 직결되지 않음 | 장애 구간에는 추가 봇 확인이 사실상 없어짐 |
| fail-closed — 대안 | 외부 판정이 없으면 보호 동작을 허용하지 않음 | Cloudflare 연결 문제로 정상 사용자까지 중단 |

현재 코드는 연결 실패·시간 초과뿐 아니라 5xx·429·`internal-error`·해석할 수 없는 응답도 연결 불가로 분류합니다. 1회 재시도 후 계속 실패하면 통과시키고 WARN 로그를 남깁니다. 반면 secret 오류나 토큰 거절은 통과시키지 않습니다([구현][verifier]).

**권고:** 운영에서는 `fail-open` 경고의 발생량과 시간을 관찰하고, 오설정·장애가 장기간 정상 동작처럼 묻히지 않게 합니다. 현재 코드는 경고 로그까지 확인되었고, 대시보드·알림 구축 상태는 **미확인**입니다.

## 6. 남는 한계와 운영 검토 사항

| 한계 | 영향 | 대응 방향 |
| --- | --- | --- |
| 의심 기준 아래로 보내는 자동화 | Turnstile이 발동하지 않음 | 기존 한도·부정행위 기록 유지. 추가 탐지는 별도 개선 |
| 사람이 푸는 공격 | 확인을 통과할 수 있음(**추론**) | Turnstile만으로 차단을 보장하지 않기 |
| 비회원 IP 공유 | 같은 학교 네트워크 사용자들이 함께 한도에 걸릴 수 있음 | 문의 한도·확인 시작점을 실제 이용 패턴과 비교 |
| 토큰 재사용 감지의 전파 지연 | 짧은 간격의 중복 검증이 성공할 수 있음 | 업무 중복 방지는 `submissionId` 등 기존 로직 유지 |
| 토큰 1회 사용·300초 수명 | 실패 후 같은 토큰을 보내면 거절될 수 있음 | 재시도 때 새 토큰 사용. 현재 UI는 성공 시 제거, 수동 재시도 때 reset |
| 개인 계정으로 위젯 관리하는 계획 | 관리자 부재 때 키 교체·인수인계가 어려울 수 있음(**추론**) | **권고:** 관리자·교체 절차를 팀 내부에서 공유. 계정 이메일·secret은 공개 Wiki에 적지 않기 |
| 브라우저의 제3자 서비스 접속 | 사용자 브라우저가 Cloudflare와 직접 통신 | **권고:** 개인정보 처리와 외부 서비스 고지를 출시 전에 검토 |

토큰 특성과 전파 지연 근거: [공식 서버 검증 문서](https://developers.cloudflare.com/turnstile/get-started/server-side-validation/). 운영 E2E에서 재사용 거절을 볼 때도 즉시 재검증 결과 하나만으로 결론 내리지 않습니다.

## 관련 문서

- [현재 상태와 동작 흐름](Turnstile-도입-안내)
- [설정·시연·API 사용법](Turnstile-설정과-사용법)
- [Cloudflare 테스트 키의 제약](https://developers.cloudflare.com/turnstile/troubleshooting/testing/) — 실제 action·hostname 검증을 대신하지 못함

[abuse]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/051f5e3fbf9b62214678c2bddef0818177ecd5fa/src/main/java/com/back/nbe1214finalsour/domain/abuse/service/AbuseVerificationService.java#L64-L95
[support]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/051f5e3fbf9b62214678c2bddef0818177ecd5fa/src/main/java/com/back/nbe1214finalsour/domain/support/service/SupportBotCheck.java#L46-L66
[widget]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/051f5e3fbf9b62214678c2bddef0818177ecd5fa/frontend/src/hooks/useTurnstileWidget.ts#L13-L60
[verifier]: https://github.com/prgrms-be-devcourse/NBE12-14-final-sour/blob/051f5e3fbf9b62214678c2bddef0818177ecd5fa/src/main/java/com/back/nbe1214finalsour/global/turnstile/CloudflareTurnstileVerifier.java#L55-L132
