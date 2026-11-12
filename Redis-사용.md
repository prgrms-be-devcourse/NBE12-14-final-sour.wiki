# Redis 사용 안내
Redis를 사용할 때는 아래 중 하나를 사용하여 조회/삽입/수정/삭제 할 수 있습니다.
- `StringRedisTemplate`: 레디스 자료구조 String인 경우에 사용합니다.
- `RedisTemplate`: 프로젝트에서는 Json 형식으로 데이터를 저장하는 경우 사용합니다.

**저희 프로젝트는 대부분의 경우 `StringRedisTemplate`을 사용할 예정입니다.**

그외 저희 프로젝트에서는 클래스 타입으로 감싸져 있으면 `RedisHandler`를 사용합니다.
`RedisHandler`는 `RedisTemplate`을 이용하여 사용하기 쉽도록 아래의 메서드를 정의하였습니다.
- `set`: 값 설정(key, value)
- `setTtl`: 유효 기간 + 값 설정(key, value, ttl)
- `setHash`: 해시 자료구조 값 설정(key, hashKey, value)
- `setHashFieldTtl`: 필드 유효시간 + 해시 자료구조 값 설정(key, <Map>hashKeyValue, ttl)
- `get`: 값 조회(key, type)
- `getHash`: 해시 값 조회(key, hashKey, type)

## `RedisHandler` 사용 이유
RedisTemplate을 이용하여 오브젝트를 조회할 경우 직렬화되어 가져와집니다.
`{ "temp": "value", "temp2": "value2" }`

이 경우 ObjectMapper를 이용하여 역직렬화 해주어야 합니다.
`RedisHandler`는 파라미터로 클래스 타입을 전달해주면 해당 오브젝트로 매핑되어 가져옵니다.
