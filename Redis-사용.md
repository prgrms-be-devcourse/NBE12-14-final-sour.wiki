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
