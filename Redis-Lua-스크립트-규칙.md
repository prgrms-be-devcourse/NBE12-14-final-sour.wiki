# Redis Lua 스크립트 규칙

## 규칙

- 여러 Redis 명령을 **하나의 동작으로** 처리해야 하면 Lua 스크립트로 쓴다.
  - 예: "잔액을 확인하고, 충분하면 차감하고, 변경 표시를 남긴다"
- 스크립트는 Java 문자열이 아니라 `src/main/resources/redis/<이름>.lua` 파일로 분리한다.
- 명령 하나로 끝나는 작업(`GET`, `INCR`, `SET NX` + TTL 등)은 그 자체로 원자적이라 Lua로 감싸지 않는다.

## 왜 Lua인가

### 1. Java에서 명령을 나눠 보내면 사이에 다른 요청이 끼어든다

```java
Double score = ZSCORE rank:univ:1:user 12;   // ① 잔액 확인 (왕복 1)
if (score >= 300) {                          // ② Java에서 판단
    ZINCRBY rank:univ:1:user -300 12;        // ③ 차감 (왕복 2)
    SADD dirty:user 12;                      // ④ 변경 표시 (왕복 3)
}
```

①과 ③ 사이에 같은 유저의 다른 요청이 먼저 차감하면, ①에서 확인한 잔액은 이미 틀린 값이다. 두 요청이 모두 통과해서 잔액이 마이너스가 될 수 있다 (check-then-act 경쟁 조건).

### 2. 중간에 끊기면 반만 바뀐 상태가 남는다

③ 차감 뒤 ④ 전에 서버가 죽거나 네트워크가 끊기면, 기여도는 빠졌는데 배치가 DB에 반영할 명단에는 안 들어간 상태가 남는다.

### 3. Lua는 Redis 서버 안에서 한 번에 실행된다

Lua 스크립트는 Java가 요청 한 번으로 Redis에 보내고, **Redis 서버 안에서** 실행된다.

- Redis는 스크립트가 끝날 때까지 **다른 클라이언트의 명령을 실행하지 않는다.** 그래서 확인과 변경 사이에 끼어들 틈이 없다.
- 스크립트 단위로 실행되므로 Java 쪽이 중간에 죽어도 "반만 실행된" 상태가 생기지 않는다.
- 네트워크 왕복이 1번이라 명령을 여러 번 보내는 것보다 빠르다.

Redis 서버 안에서 스크립트를 실행할 수 있는 언어는 Lua뿐이다. Redis 공식 문서: "Presently, Redis supports a single scripting engine, the Lua 5.1 interpreter." ([Redis programmability](https://redis.io/docs/latest/develop/programmability/))

### 4. 다른 방법과 비교

| 방법 | 안 쓰는 이유 |
|---|---|
| Java에서 명령을 하나씩 | 위 1·2번 문제 |
| `MULTI`/`EXEC` (Redis 트랜잭션) | 명령을 묶어 실행할 수는 있지만, 안에서 읽은 값으로 `if` 판단을 할 수 없다 |
| `WATCH` + `MULTI`/`EXEC` | 조건 판단을 흉내 낼 수 있지만, 충돌하면 처음부터 다시 하는 재시도 루프를 Java에 짜야 한다 |
| 분산 락 (Redisson 등) | 락 획득·해제·만료를 관리해야 하고 왕복이 늘어난다 |

조건 판단이 들어간 짧은 원자 처리에는 Lua가 가장 단순하다.

## 왜 파일로 분리하나

- 줄바꿈·주석을 그대로 쓸 수 있고, IDE가 Lua 문법을 표시해 준다.
- PR에서 Lua 변경이 Java와 섞이지 않고 파일 단위로 보인다.
- Java에서는 `RedisScript.of(new ClassPathResource("redis/<이름>.lua"), Long.class)`로 한 번 읽어 `static final` 상수로 둔다.

## 작성 규칙

1. **파일 맨 위에 KEYS·ARGV·반환값을 주석으로 적는다.**
   ```lua
   -- 기여도 잔액 확인과 차감을 원자적으로 처리한다.
   -- KEYS[1]: rank:univ:{universityId}:user (교내 개인 순위 ZSet, score = 기여도)
   -- KEYS[2]: dirty:user (1분 배치가 DB에 반영할 유저 ID 모음)
   -- ARGV[1]: userId
   -- ARGV[2]: 차감액
   -- 반환: 차감 후 잔액, 잔액이 부족하거나 ZSet에 없으면 -1
   ```
2. **검사는 모든 변경 명령보다 먼저 한다.** 실패 조건이면 아무것도 바꾸기 전에 `return`한다. 중간에 실패를 반환하면 앞에서 바꾼 것은 되돌아가지 않는다.
3. **실패는 음수 코드로 반환하고, 의미를 주석에 적는다** (예: `-1` 잔액 부족, `-2` 충돌). 예외 변환은 Java 서비스에서 한다.
4. **키는 Java에서 `RedisKey`로 만들어 `KEYS`로 넘긴다.** 스크립트 안에서 키 문자열을 조립하지 않는다.
5. **`StringRedisTemplate`로 실행한다.** `INCR`·`ZINCRBY` 대상 값은 평문 숫자 문자열이어야 한다. JSON 직렬화를 쓰는 `RedisTemplate<String, Object>`(`RedisHandler`)로 넣은 값은 `INCR`이 실패한다.
6. **없는 키·멤버를 먼저 처리한다.** `GET`·`ZSCORE`가 없을 때 Lua에서는 `false`가 온다. `tonumber(false)`는 `nil`이고 `nil < 숫자` 비교는 Lua 에러(500)가 된다. `if not score or ...`처럼 먼저 거른다.
7. **스크립트는 짧게 쓴다.** 실행 중에는 Redis 전체가 다른 명령을 처리하지 못하므로, 반복문으로 많은 키를 도는 작업은 넣지 않는다.
8. **통합 테스트로 검증한다.** Lua는 목으로 검증할 수 없다. 성공 경로와 실패 코드마다 "아무것도 바뀌지 않았는지"(값, 키 존재, 공용 집합 멤버)까지 확인한다.

## 주의

- 여러 키를 한 스크립트에서 바꾸는 것은 **단일 Redis 전제**다. Redis Cluster로 바꾸면 키가 다른 노드에 흩어져 `CROSSSLOT` 오류가 나므로, 해시 태그 등 키 설계를 다시 봐야 한다.
- Lua가 실행된 뒤 응답만 유실되면 Redis는 바뀌었는데 Java는 실패로 안다. 같은 요청이 다시 와도 안전해야 하는 작업은 멱등 키를 따로 둔다.

## 현재 스크립트

`src/main/resources/redis/`: `apply-attack.lua`, `apply-click.lua`, `clicker-upgrade.lua`, `contribution-deduct.lua`, `contribution-restore.lua`, `incr-with-ttl.lua`, `incrby-with-ttl.lua`, `release-lock.lua`, `user-effect-apply.lua` 등