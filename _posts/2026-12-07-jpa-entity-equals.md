---
title: "내가 쓴 일기인데 \"친구의 일기만 볼 수 있습니다\""
excerpt: "JPA 엔티티를 equals로 비교하면 안 되는 이유"
categories: [Troubleshooting]
tags: [JPA, Hibernate, Java]
date: 2026-12-07 00:03:00 +0900
---

{% raw %}
친구끼리 일기를 공유하는 서비스를 만들 때 친구 일기는 잘 열리는데 내 일기를 누르면 이런 에러가 났다.

```
친구의 일기만 볼 수 있습니다.
```

권한 확인 코드는 이랬다. 내 글이 아니고 친구도 아니면 막는다.

```java
if (!diary.getUser().equals(user) && !friendshipRepository.areFriends(user, diary.getUser())) {
    throw new IllegalArgumentException("친구의 일기만 볼 수 있습니다.");
}
```

로그를 찍어 보면 `diary.getUser().getId()`와 `user.getId()`는 똑같다. 그런데 `equals`는 false다.

## equals가 뭘 비교하나

`User`에는 `equals`를 만들지 않았다. Lombok도 `@Getter`만 있고 `@EqualsAndHashCode`는 없다. 그러면 `Object`의 `equals`가 쓰이고 이건 `==`랑 같다. 값이 아니라 **같은 객체인지**를 본다.

그래도 JPA에는 1차 캐시가 있어서 보통은 문제가 없다. 같은 영속성 컨텍스트에서 같은 id를 조회하면 같은 객체를 준다.

```java
User a = userRepository.findById(id).get();
User b = userRepository.findById(id).get();
a == b   // 같은 트랜잭션 안이면 true
```

## 컨텍스트가 두 개였다

`user`는 로그인 필터에서 조회해서 `SecurityContext`에 넣어 둔 객체다.

```
요청
 ├─ FirebaseAuthFilter
 │    userService.findOrCreate(...)   ← 컨텍스트 1에서 조회
 │    (트랜잭션 끝, user는 준영속 상태)
 │
 └─ DispatcherServlet
      └─ DiaryService
           diaryRepository.findById()  ← 컨텍스트 2에서 조회
           diary.getUser()             ← 새로 만든 다른 객체(프록시)
```

Spring Boot는 기본으로 OSIV(`spring.jpa.open-in-view=true`)가 켜져 있어서 요청 하나에 컨텍스트 하나라고 생각하기 쉽다. 그런데 OSIV는 **인터셉터**라 `DispatcherServlet` 안에서 시작된다. 시큐리티 필터는 그 전에 실행되니까 포함이 안 된다.

그래서 id는 같은데 객체는 다르다. 거기다 `diary.getUser()`는 LAZY라 진짜 `User`가 아니라 프록시일 수도 있다.

## 고치기

id로 비교한다.

```java
if (!diary.getUser().getId().equals(user.getId())
        && !friendshipRepository.areFriends(user, diary.getUser())) {
```

`getId()`는 프록시에서 불러도 DB를 조회하지 않는다. 프록시가 id는 이미 알고 있어서 추가 쿼리가 안 나간다.

id가 `Long`일 때 `==`로 비교하면 안 된다. -128부터 127까지는 캐시된 같은 객체라 true가 나오고 128부터 false가 된다. 테스트 데이터가 적을 때는 멀쩡하다가 회원이 늘면 깨진다.

## 같은 코드가 더 있었다

`equals(user)`로 검색해 보니 일기 상세, 댓글 목록, 댓글 삭제, 공감까지 다 같은 방식이었다. 댓글 삭제는 본인도 못 지우는 상태였다.

```java
if (!comment.getUser().equals(user)) {
    throw new IllegalArgumentException("본인 댓글만 삭제할 수 있습니다.");
}
```

이 글을 쓰면서 다시 보니까 하나가 더 남아 있었다. 친구 목록을 만드는 부분이다.

```java
.map(f -> f.getRequester().equals(user) ? f.getReceiver() : f.getRequester())
```

친구 관계에는 신청한 사람과 받은 사람이 있고, 둘 중 내가 아닌 쪽이 친구다. 그런데 `equals`가 항상 false면 무조건 신청한 사람이 나온다.

| 상황 | 나와야 하는 값 | 실제 |
|---|---|---|
| 상대가 나에게 신청 | 상대 | 상대 (우연히 맞음) |
| 내가 상대에게 신청 | 상대 | **나** |

내가 신청해서 맺은 친구는 피드에 안 나오고 그 자리에 내 글이 나온다. 에러가 안 나서 이게 더 찾기 어렵다. 이것도 id로 비교해야 한다.

## equals를 직접 만드는 건

엔티티에 `equals`를 만들면 이런 실수를 막을 수 있는데 조심할 게 많다.

`@Data`나 `@EqualsAndHashCode`를 그냥 붙이면 모든 필드를 비교한다. 연관 관계까지 들어가서 LAZY 필드를 전부 불러오고, 양방향이면 서로 부르다가 `StackOverflowError`가 난다. 닉네임만 바꿔도 다른 객체가 된다.

id로만 만들면 저장하기 전에는 id가 null이라는 문제가 있다. `hashCode`를 id로 만들면 `HashSet`에 넣은 뒤 저장했을 때 해시값이 바뀌어서 못 찾는다. 많이 쓰는 형태는 이렇다.

```java
@Override
public boolean equals(Object o) {
    if (this == o) return true;
    if (!(o instanceof User other)) return false;
    return id != null && id.equals(other.getId());
}

@Override
public int hashCode() {
    return User.class.hashCode();
}
```

- `getClass() != o.getClass()`로 비교하면 프록시는 클래스가 달라서 false가 된다. `instanceof`를 쓴다.
- `other.id`가 아니라 `other.getId()`여야 한다. 프록시의 필드는 비어 있다.
- `hashCode`는 고정값이라 저장 전후로 안 바뀐다.

우리는 비교하는 곳이 몇 군데뿐이라 id 비교로 통일했다.

## 왜 테스트에서 안 걸렸나

서비스 테스트에 `@Transactional`을 붙이면 테스트 전체가 영속성 컨텍스트 하나를 쓴다. 그래서 `equals`가 true로 나오고 통과한다. 실제 요청처럼 필터를 거치는 테스트(`MockMvc`나 `TestRestTemplate`)를 해야 나온다. 아니면 조회한 다음 `entityManager.clear()`로 비우면 비슷한 상황이 된다.

필터에서 엔티티를 통째로 넣지 않고 id만 넣는 방법도 있다. 준영속 객체를 들고 다니지 않으니까 이런 실수를 할 일이 없다.

## 참고

- [Hibernate: Implementing equals() and hashCode()](https://docs.jboss.org/hibernate/orm/6.6/userguide/html_single/Hibernate_User_Guide.html#mapping-model-pojo-equalshashcode)
- [Spring Boot: Open EntityManager in View](https://docs.spring.io/spring-boot/reference/data/sql.html#data.sql.jpa-and-spring-data.open-entity-manager-in-view)
{% endraw %}
