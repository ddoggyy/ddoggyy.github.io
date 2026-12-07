---
title: "Spring 스케줄러와 WebSocket으로 알람 만들기"
excerpt: "1분마다 DB를 확인해서 STOMP로 알림을 보내는 구조와 놓치기 쉬운 것들"
categories: [Backend]
tags: [Spring, WebSocket, JPA]
date: 2026-12-07 00:01:00 +0900
---

{% raw %}
팀 캘린더 프로젝트에서 일정 알람을 맡았다. 시간이 되면 같은 워크스페이스 사람들 화면에 알람이 떠야 하고, 매일/매주 반복도 된다.

## 방법 고르기

정해진 시간에 뭔가 실행하는 방법은 몇 가지가 있다.

| 방법 | 장점 | 단점 |
|---|---|---|
| 알람마다 `TaskScheduler`에 예약 | 시간이 정확하다 | 서버를 껐다 켜면 예약이 전부 사라진다 |
| 주기적으로 DB 확인 | 구현이 쉽고 재시작해도 안 없어진다 | 주기만큼 늦을 수 있다 |
| Quartz | 저장, 클러스터 지원 | 테이블 11개, 설정이 많다 |
| Redis나 메시지 큐 지연 발송 | 많아도 잘 버틴다 | 서버가 하나 더 필요하다 |

캘린더 알람은 몇십 초 늦어도 크게 문제가 없어서 1분마다 DB를 확인하는 방법으로 했다.

```
@Scheduled (1분마다)
   ↓
지금 시각이 지난 알람 조회 (락)
   ↓
STOMP로 /topic/workspaces/{id}/alarms 에 전송
   ↓
한 번짜리면 끄기, 반복이면 다음 시간으로
```

## 엔티티

```java
@Entity
public class Alarm {
    @Id @GeneratedValue(strategy = IDENTITY)
    private Long id;

    private LocalDateTime alarmTime;
    private boolean enabled = true;

    @Enumerated(EnumType.STRING)
    private RepeatType repeatType = RepeatType.NONE;

    private LocalDateTime triggeredAt;

    public void afterTriggered(LocalDateTime now) {
        this.triggeredAt = now;
        if (repeatType == RepeatType.NONE) {
            this.enabled = false;
        } else {
            this.alarmTime = repeatType.nextTime(alarmTime);
        }
    }
}
```

반복 규칙은 enum 안에 넣었다. 종류가 늘어나도 서비스 코드에 `if`가 안 생긴다.

```java
public enum RepeatType {
    NONE   { public LocalDateTime nextTime(LocalDateTime t) { return null; } },
    DAILY  { public LocalDateTime nextTime(LocalDateTime t) { return t.plusDays(1); } },
    WEEKLY { public LocalDateTime nextTime(LocalDateTime t) { return t.plusWeeks(1); } };

    public abstract LocalDateTime nextTime(LocalDateTime time);
}
```

다음 시간을 `now.plusDays(1)`로 계산하면 안 된다. 스케줄러가 9시 0분 40초에 돌았으면 내일은 9시 0분 40초가 되고 매일 조금씩 밀린다. 원래 알람 시각에 더해야 한다.

## 같은 알람이 두 번 가지 않게

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("""
    select a from Alarm a
    where a.enabled = true and a.alarmTime <= :now
""")
List<Alarm> findTriggerTargets(LocalDateTime now);
```

`PESSIMISTIC_WRITE`는 SQL로 `SELECT ... FOR UPDATE`다. 서버가 두 대면 두 스케줄러가 동시에 같은 알람을 읽을 수 있는데, 락이 있으면 뒤에 온 쪽은 기다린다. 앞쪽이 커밋하면 PostgreSQL은 조건을 다시 확인하고, 이미 `enabled = false`나 내일 시간으로 바뀐 행은 결과에서 뺀다.

기다리지 않고 넘어가게 하려면 `SKIP LOCKED`를 쓴다.

```java
@QueryHints(@QueryHint(name = "jakarta.persistence.lock.timeout", value = "-2"))
```

Hibernate에서 -2가 `SKIP LOCKED`다.

조건은 `alarmTime = :now`가 아니라 `<=`여야 한다. 딱 그 시각에 스케줄러가 돈다는 보장이 없고, 서버가 잠깐 꺼져 있던 동안 지난 알람도 켜진 뒤에 보내야 한다.

## 보내기

```java
@Configuration
@EnableWebSocketMessageBroker
public class WebSocketConfig implements WebSocketMessageBrokerConfigurer {
    @Override
    public void configureMessageBroker(MessageBrokerRegistry registry) {
        registry.enableSimpleBroker("/topic");
        registry.setApplicationDestinationPrefixes("/app");
    }

    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws").setAllowedOrigins("https://example.com");
    }
}
```

```java
@Transactional
public void trigger(LocalDateTime now) {
    for (Alarm alarm : alarmRepository.findTriggerTargets(now)) {
        messagingTemplate.convertAndSend(
                "/topic/workspaces/" + alarm.getWorkspaceId() + "/alarms",
                alarm.getId());
        alarm.afterTriggered(now);
    }
}
```

STOMP를 쓰면 누가 어떤 방에 있는지 직접 관리하지 않아도 된다. 구독한 사람에게 알아서 간다.

메시지에는 알람 ID만 넣었다. 받은 쪽이 API로 내용을 다시 가져간다. 그러면 권한 확인을 API 한 곳에서만 하면 된다.

## 구현하고 나서 고친 것

**지난 시각으로 알람을 만들 수 있었다.** 어제 날짜로 만들면 다음 1분 안에 바로 울린다. 만들 때와 수정할 때 막았다. 수정은 꺼 두는 경우(`enabled = false`)에는 지난 시각이어도 허용했다. 안 그러면 이미 울린 알람의 이름도 못 바꾼다.

**수정한 알람의 발송 기록이 남아 있었다.** 이미 울린 알람의 시간을 바꿔서 다시 켜면 새 알람이나 마찬가지라서 `triggeredAt`을 null로 초기화했다.

## 지금 다시 만든다면

**커밋하고 나서 보내기.** 위 코드는 트랜잭션 안에서 메시지를 먼저 보낸다. 중간에 예외가 나서 롤백되면 이미 보낸 알람이 다음 1분에 또 간다. 보낼 목록을 모았다가 커밋된 뒤에 보내는 게 맞다.

```java
@TransactionalEventListener(phase = AFTER_COMMIT)
public void send(AlarmTriggered event) { ... }
```

대신 커밋 직후에 서버가 죽으면 알람이 안 간다. 두 번 갈지, 안 갈지 중에 고르는 거라 알람이면 두 번 가고 화면에서 ID로 거르는 쪽도 괜찮다.

**밀린 반복 알람 건너뛰기.** 서버가 3일 꺼져 있었으면 매일 알람의 시각은 3일 전이다. 켜지면 1분마다 하루씩 따라오면서 여러 번 울린다.

```java
do {
    alarmTime = repeatType.nextTime(alarmTime);
} while (!alarmTime.isAfter(now));
```

**시간대.** `LocalDateTime.now()`는 서버 시간대를 따른다. 내 PC는 한국 시간인데 클라우드 서버는 보통 UTC라 배포하면 9시간 차이가 난다. `Instant`로 저장하거나 `-Duser.timezone=Asia/Seoul`을 준다.

**구독 권한.** 주소의 워크스페이스 번호만 바꾸면 다른 방도 구독할 수 있다. `ChannelInterceptor`에서 `SUBSCRIBE` 명령이 올 때 멤버인지 확인해야 한다.

**서버가 두 대일 때.** `enableSimpleBroker`는 메모리 브로커라 A 서버가 보낸 메시지는 A에 연결된 사람만 받는다. 늘리려면 Redis나 RabbitMQ로 이어 줘야 한다.

## 참고

- [Spring: Task Execution and Scheduling](https://docs.spring.io/spring-framework/reference/integration/scheduling.html)
- [Spring: STOMP](https://docs.spring.io/spring-framework/reference/web/websocket/stomp.html)
- [PostgreSQL: SELECT ... FOR UPDATE](https://www.postgresql.org/docs/current/sql-select.html#SQL-FOR-UPDATE-SHARE)
{% endraw %}
