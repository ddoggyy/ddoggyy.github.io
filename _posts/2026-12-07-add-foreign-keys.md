---
title: "운영 중인 DB에 외래 키 추가하기 (Flyway)"
excerpt: "ON DELETE 고르기, 배포 전 확인, null이 된 컬럼 때문에 생긴 버그"
categories: [Database]
tags: [PostgreSQL, Flyway, JPA]
date: 2026-12-07 00:08:00 +0900
---

{% raw %}
캡스톤 프로젝트 ERD를 뽑아 봤더니 선이 없는 테이블이 있었다. 분명 관계가 있는데 DB에는 외래 키가 없었다.

```java
// 외래 키가 생긴다
@ManyToOne(fetch = LAZY)
private Workspace workspace;

// 안 생긴다
private Long userId;
```

다른 도메인은 객체로 참조하지 않고 ID만 들고 있게 짜서 그렇다. 도메인끼리 덜 엮이는 건 좋은데 DB 입장에서는 그냥 숫자 컬럼이다. 세어 보니 이런 게 24개였다.

## 외래 키가 꼭 필요한가

일부러 안 거는 곳도 많다고 한다.

| 걸면 좋은 점 | 불편한 점 |
|---|---|
| 없는 회원을 가리키는 데이터가 안 생긴다 | INSERT, DELETE마다 확인 비용이 든다 |
| 삭제를 빠뜨리면 바로 에러가 난다 | 삭제 순서를 지켜야 한다 |
| ERD에 관계가 보인다 | 부모 행에 락이 걸려 deadlock이 날 수 있다 |
| | DB를 나누기(샤딩) 어렵다 |

트래픽이 적고 DB도 하나라 불편한 점이 거의 해당되지 않아서 걸기로 했다.

## ON DELETE 고르기

외래 키를 그냥 걸면 활동 기록이 있는 회원은 탈퇴를 못 한다. 관계마다 부모가 지워질 때 어떻게 할지 정해야 한다.

| 옵션 | 부모를 지우면 | 쓴 곳 |
|---|---|---|
| NO ACTION (기본) | 에러 | 알림, 푸시 구독, 녹화 |
| CASCADE | 같이 삭제 | 녹화 조각, 녹화 동의 |
| SET NULL | 컬럼을 NULL로 | 참여 기록, 마지막 수정자 |

**SET NULL**은 "누가 했는지" 적어 둔 기록에 썼다. 회원이 탈퇴해도 다른 사람들의 기록은 남아야 한다. 그때의 닉네임을 컬럼에 따로 저장해 둬서 ID가 비어도 이름은 보여 줄 수 있다.

**CASCADE**는 편한데 조심해서 썼다. 부모 하나를 지웠을 때 어디까지 지워지는지 코드에서 안 보이고 JPA 엔티티 이벤트도 안 탄다. 파일처럼 DB 밖에 있는 걸 같이 지워야 하면 쓰면 안 된다.

나머지는 **기본값**으로 뒀다. 앱이 먼저 지우는 게 맞는 데이터라 빠뜨렸을 때 에러가 나는 게 낫다.

```sql
ALTER TABLE tour_participant ALTER COLUMN user_id DROP NOT NULL;

ALTER TABLE tour_participant
  ADD CONSTRAINT fk_tour_participant_user
  FOREIGN KEY (user_id) REFERENCES users (id) ON DELETE SET NULL;
```

SET NULL을 쓰려면 NOT NULL부터 풀어야 한다. 안 풀어도 외래 키는 만들어지는데 나중에 회원을 지울 때 에러가 난다.

방문 기록의 후보지 ID는 걸었다가 뺐다. 후보지를 지워도 "그날 이 집을 봤다"는 기록은 남아야 해서 ID와 이름을 복사해 둔 컬럼이었다. 관계가 아니라 스냅샷이다.

## 이미 있는 DB에 Flyway 넣기

원래 `ddl-auto=update`를 쓰고 있었다. 이건 컬럼 추가는 해 줘도 NOT NULL 해제나 타입 변경은 안 해 준다. 외래 키 규칙까지 관리하려면 SQL이 필요해서 Flyway부터 넣었다.

운영 DB 구조를 떠서 V1로 만든다.

```bash
pg_dump --schema-only --no-owner --no-privileges "$PROD" > V1__baseline.sql
```

```properties
spring.jpa.hibernate.ddl-auto=validate
spring.flyway.baseline-on-migrate=true
spring.flyway.baseline-version=1
```

| DB 상태 | 동작 |
|---|---|
| 비어 있음 (CI, 새 로컬) | V1부터 실행 |
| 테이블은 있고 Flyway 기록이 없음 (운영) | V1은 실행한 걸로 표시하고 V2부터 |
| Flyway 기록이 있음 | 안 한 것만 실행 |

외래 키는 `V2__foreign_keys.sql`로 넣었다.

## 배포 전에 확인한 것

Flyway가 실패하면 서버가 안 뜬다. 두 가지를 확인했다.

### 짝이 없는 데이터

이미 없는 회원을 가리키는 행이 있으면 외래 키 추가가 실패한다.

```sql
select count(*)
from tour_participant c
where c.user_id is not null
  and not exists (select 1 from users p where p.id = c.user_id);
```

24개 전부 0이었다. 0이 아니었으면 지우거나 NULL로 바꾸는 SQL을 먼저 넣어야 한다.

### 임시 DB에서 실행

운영 구조를 복사한 PostgreSQL을 띄우고 새 버전 앱을 실행해 본다.

```bash
docker run -d --name pg --network test \
  -e POSTGRES_PASSWORD=test -e POSTGRES_DB=app postgres:18

pg_dump --schema-only --no-owner "$PROD" | docker exec -i pg psql -q -U postgres -d app
pg_dump --data-only -t flyway_schema_history "$PROD" | docker exec -i pg psql -q -U postgres -d app
```

Flyway 기록 테이블의 데이터도 복사해야 한다. 구조만 복사하면 기록이 비어 있어서 V1부터 실행하려다 실패한다.

```
Current version of schema "public": 1
Migrating schema "public" to version "2 - foreign keys"
Migrating schema "public" to version "3 - withdrawn user"
Successfully applied 2 migrations to schema "public", now at version v3
Started Application in 15.702 seconds
```

여기까지 나오고 배포했다.

### 테이블이 크면

외래 키를 추가하면 기존 행을 전부 검사하는 동안 양쪽 테이블의 쓰기가 막힌다. 데이터가 적으면 금방 끝나지만 큰 테이블이면 나눠서 한다.

```sql
-- 새로 들어오는 데이터만 검사. 금방 끝난다
ALTER TABLE orders ADD CONSTRAINT fk_orders_user
  FOREIGN KEY (user_id) REFERENCES users (id) NOT VALID;

-- 기존 데이터 검사. 이때는 쓰기가 안 막힌다
ALTER TABLE orders VALIDATE CONSTRAINT fk_orders_user;
```

두 문장은 다른 트랜잭션에서 실행해야 의미가 있다. Flyway면 파일을 나눈다.

PostgreSQL은 외래 키를 걸어도 자식 컬럼에 인덱스를 안 만들어 준다. MySQL(InnoDB)은 만들어 준다. 인덱스가 없으면 회원 한 명을 지울 때마다 자식 테이블을 처음부터 끝까지 읽는다.

## NULL이 되면서 생긴 버그

배포 전에 `user_id`를 쓰는 코드를 다시 보다가 문제를 찾았다. 참가자를 회원 ID로 묶는 코드다.

```java
participants.stream().collect(Collectors.toMap(
        Participant::getUserId,
        Function.identity(),
        (a, b) -> a,          // 키가 겹치면 앞의 것
        LinkedHashMap::new));
```

원래는 회원 ID가 겹칠 일이 없었다. 그런데 이제 탈퇴한 사람은 ID가 전부 `null`이다. 두 명이 탈퇴하면 키가 같아서 한 명이 사라진다. 에러도 안 난다.

| 탈퇴한 사람 | 결과 |
|---|---|
| 0명 | 정상 |
| 1명 | 정상 (키가 null인 항목 하나) |
| 2명 | 한 명이 목록에서 사라짐 |

처음에 만든 테스트는 한 명만 탈퇴시켜서 통과했다. 세 번째 인자가 없는 `toMap`도 있었는데 이건 키가 겹치면 `IllegalStateException: Duplicate key`가 난다. 차라리 이쪽이 낫다. 적어도 터지니까.

프론트에도 같은 문제가 있었다.

```ts
game.visitor?.userId === participant.userId
```

둘 다 탈퇴했으면 `null === null`이라 true다. 다른 사람인데 같은 사람으로 나온다.

```ts
export function isSameUser(a?: number | null, b?: number | null) {
  return a != null && a === b;
}
```

SQL은 `null = null`이 true가 아닌데 Java의 `Objects.equals`나 JS의 `===`는 true다.

컬럼을 nullable로 바꿀 때는 이런 코드를 찾아보면 된다.

- 그 값을 Map 키나 Set에 넣는 곳
- `a.getUserId().equals(b)`처럼 바로 메서드를 부르는 곳
- `==`, `===`로 비교하는 곳
- React `key`로 쓰는 곳

프론트 타입을 `number | null`로 바꾸면 TypeScript가 고쳐야 할 곳을 꽤 찾아 준다.

## 참고

- [PostgreSQL: Foreign Keys](https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-FK)
- [PostgreSQL: ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html)
- [Flyway: Baseline On Migrate](https://documentation.red-gate.com/fd/flyway-baseline-on-migrate-setting-277578974.html)
{% endraw %}
