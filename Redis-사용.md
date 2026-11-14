# Redis 사용 안내
Redis를 사용할 때는 아래 중 하나를 사용하여 조회/삽입/수정/삭제 할 수 있습니다.
- `StringRedisTemplate`: 평문으로 저장하고 평문으로 조회하여 JSON 형식으로 저장된 데이터의 경우 직접 역직렬화 해야합니다.
- `RedisTemplate`: 프로젝트에서는 Jackson 라이브러리를 사용하도록 설정하여 조회할 때 `LinkedHashMap`으로 변환되어 가져옵니다.

성능을 우선시하면 `StringRedisTemplate`을 사용하여 직접 역직렬화해서 사용하면 됩니다.

그외 편한 개발을 위한 경우 `RedisHandler`를 사용합니다.
`RedisHandler`는 `RedisTemplate`을 이용하여 사용하기 쉽도록 아래의 메서드를 정의하였습니다.
⚠️ 카운트는 반드시 increment 관련 메서드를 사용해주세요.(초기 값이 없으면 0부터 알아서 시작합니다!)
- `set`: 값 설정(key, value)
- `setTtl`: 유효 기간 + 값 설정(key, value, ttl)
- `setHash`: 해시 자료구조 값 설정(key, hashKey, value)
- `setHashFieldTtl`: 필드 유효시간 + 해시 자료구조 값 설정(key, <Map>hashKeyValue, ttl)
- `get`: 값 조회(key, type)
- `getHash`: 해시 값 조회(key, hashKey, type)
- `increment(String key)`: 카운트 증가
- `incrementWithTtl(String key, Duration ttl)`: 카운트 증가 + 유효 기간
- `incrementHash(String key, String hashKey, long delta)`: 해시 자료구조 카운트 증가
- `setIfAbsent(String key, Object value, Duration ttl)`: 값이 없으면 추가 (NX)
- `delete(String key)`: 삭제
- `expire(String key, Duration ttl)`: 유효 기한 설정
- `addRank(String key, long member, double score)`: 점수 설정
- `incrementRankScore(String key, long member, double delta)`: 점수 증가
- `getRankScore(String key, long member)`: 점수 조회
- `getRankPosition(String key, long member)`: 순위 조회
- `getTopRank(String key, long count)`: 상위 count개 조회
- `addDirty(String key, long member)`: 변경된 ID 추가
- `getDirtyMembers(String key)`: 변경된 ID 조회
- `removeDirty(String key, long member)`: 변경된 ID 삭제

## `RedisHandler` 사용 이유
`RedisTemplate`을 이용하여 오브젝트를 조회할 경우 아래의 직렬화된 데이터를 `LinkedHashMap` 자료구조로 조회합니다.
`{ "temp": "value", "temp2": "value2" }`

이 경우 ObjectMapper를 이용하여 원하는 타입으로 매핑해주어야 합니다.
`RedisHandler`는 파라미터로 클래스 타입을 전달해주면 해당 오브젝트로 매핑되어 가져옵니다.

## 회원 상태 캐시 (`user:{id}:status`)
클릭은 요청마다 DB를 읽지 않으려고 회원 상태를 Redis에서 확인합니다. 원본은 DB `users.status`입니다. (#47)

| 항목 | 내용 |
|---|---|
| 키·값 | `user:{id}:status` (STRING) = `ACTIVE` / `SUSPENDED` / `BANNED` / `WITHDRAWN` |
| 담당 클래스 | `UserStatusCache` (`domain/user/repository`). 이 키는 직접 `get`/`set`하지 말고 이 클래스만 사용 |
| 채우기 | 클릭: 캐시가 없으면 DB 값을 읽어 `fillIfAbsent` (`SET NX`, 이미 있으면 덮지 않음) |
| 덮어쓰기 | 상태를 바꾼 쪽: 커밋 뒤 `put` (`SET`). 탈퇴는 `UserStatusChangedEvent` → `UserStatusCacheSyncListener` |
| TTL | `application.yaml`의 `jwt.access-token-ttl` (현재 60분, 환경 변수 아님). access 토큰 유효 시간과 같아서 함께 바뀜 |
| 상태가 `ACTIVE`가 아닐 때 클릭 응답 | `403 USER_SUSPENDED` (탈퇴 포함) |

⚠️ **회원 상태를 바꾸는 기능(관리자 정지·차단 등)을 만들 때**
1. 상태를 바꾸는 트랜잭션 안에서 `UserStatusChangedEvent(userId, 새 상태)`를 발행합니다. 커밋 뒤 리스너가 캐시를 덮어쓰고, `ACTIVE`가 아니면 로그인 세션(아래 절)도 지웁니다 (롤백되면 둘 다 그대로).
2. 트랜잭션 밖에서 발행하면 리스너가 실행되지 않습니다.
3. 빠뜨리면 최대 TTL(60분) 동안 이전 상태로 클릭이 통과합니다.

## 로그인 세션 (`auth:session:{userId}`)
한 계정은 **마지막으로 로그인한 기기 하나만** 씁니다. 이 키가 그 기기의 세션 ID(`sid`)입니다. (#49)

| 항목 | 내용 |
|---|---|
| 키·값 | `auth:session:{userId}` (STRING) = 세션 ID (UUID 문자열) |
| 담당 클래스 | `LoginSessionStore` (`global/security`). 이 키는 직접 `get`/`set`하지 말고 이 클래스만 사용 |
| 같은 값이 있는 곳 | access 토큰 claim `sid`, DB `refresh_token.session_id` |
| 쓰기 | 로그인: 새 세션으로 덮어씀 (DB 커밋 뒤). 재발급: 같은 세션으로 다시 씀 (키 유실 복구, TTL 연장) |
| 지우기 | 로그아웃: 지운 refresh 토큰의 세션이 현재 세션일 때만 (Lua로 비교·삭제). 탈퇴 등 `ACTIVE`가 아니게 됨: `UserStatusChangedEvent` → `LoginSessionCleanupListener` |
| TTL | `application.yaml`의 `jwt.refresh-token-ttl` (현재 30일, 환경 변수 아님). refresh 토큰 유효 시간과 같음 |

요청마다 `JwtAuthenticationFilter`가 access 토큰의 `sid`와 이 값을 비교합니다.

| 상황 | 응답 (인증 필요 API) | 프론트 |
|---|---|---|
| `sid` = 이 값 | 통과 | — |
| `sid` ≠ 이 값 (다른 기기에서 로그인) | `401 AUTH_SESSION_REPLACED` | 재발급하지 말고 로그인 화면 |
| 키 없음 (로그아웃·탈퇴·Redis 유실) | `401 COMMON_EXPIRED_TOKEN` | 재발급 시도 (유실이면 복구, 로그아웃·탈퇴면 재발급도 401) |
| `sid` 없는 토큰 (기능 배포 전 발급) | 통과 (비교 안 함, 최대 60분 뒤 사라짐) | — |

인증 선택 API(학교 상세·랭킹 등)는 위 401 대신 익명으로 처리합니다.

⚠️ **테스트**: `SecurityConfig`를 import하는 `@WebMvcTest`에는 Redis 빈이 없으므로 `@MockitoBean LoginSessionStore`를 함께 둡니다. 없으면 컨텍스트 로딩이 실패합니다.
