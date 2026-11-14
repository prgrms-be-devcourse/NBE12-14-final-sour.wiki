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
1. 상태를 바꾸는 트랜잭션 안에서 `UserStatusChangedEvent(userId, 새 상태)`를 발행합니다. 커밋 뒤 리스너가 캐시를 덮어씁니다 (롤백되면 캐시는 그대로).
2. 트랜잭션 밖에서 발행하면 리스너가 실행되지 않습니다.
3. 빠뜨리면 최대 TTL(60분) 동안 이전 상태로 클릭이 통과합니다.
