---
title: "Spring Boot를 Render 무료 플랜에 배포하기"
excerpt: "Dockerfile, 512MB 메모리, 포트, CORS, 잠드는 서버까지"
categories: [Infra]
tags: [Render, Docker, Spring Boot]
date: 2026-12-07 00:05:00 +0900
---

{% raw %}
팀 프로젝트 두 개의 백엔드를 Render 무료 플랜에 올렸다. 로컬에서는 멀쩡한데 올리면 안 되는 게 계속 나와서, 걸린 순서대로 적는다.

## 완성된 Dockerfile

```dockerfile
FROM eclipse-temurin:21-jdk AS build
WORKDIR /app
COPY gradlew settings.gradle build.gradle ./
COPY gradle gradle
RUN chmod +x gradlew && ./gradlew --no-daemon dependencies > /dev/null
COPY src src
RUN ./gradlew --no-daemon bootJar

FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/build/libs/*-SNAPSHOT.jar app.jar
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=70 -XX:+UseSerialGC -XX:TieredStopAtLevel=1 -Duser.timezone=Asia/Seoul"
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

Render는 Java를 바로 지원하지 않아서 Docker로 올려야 한다.

**빌드와 실행을 나눈 이유.** 실행할 때는 Gradle도 소스도 JDK도 필요 없다. JRE 이미지에 jar 하나만 넣으면 이미지가 훨씬 작다.

**`dependencies`를 먼저 하는 이유.** Docker는 줄마다 결과를 캐시하고, 바뀐 줄부터 다시 실행한다. 소스를 먼저 복사하면 코드 한 줄만 고쳐도 라이브러리를 전부 다시 받는다.

**`*-SNAPSHOT.jar`로 적은 이유.** Spring Boot는 `app-SNAPSHOT.jar`와 `app-SNAPSHOT-plain.jar` 두 개를 만들 수 있다. `*.jar`로 적었는데 둘 다 있으면 파일 하나로 복사할 수 없어서 실패한다. `bootJar`만 실행하면 plain은 안 생긴다.

## 1. Dockerfile을 못 찾는다

```
failed to read dockerfile: open Dockerfile: no such file or directory
```

파일이 분명히 있는데 없다고 한다. 이름이 `DockerFile`이었다. 윈도우와 맥은 대소문자를 구분하지 않아서 로컬에서는 빌드가 된다. Render는 리눅스라 다른 파일이다.

윈도우에서 이름만 바꾸면 Git이 바뀐 걸 모를 수 있다.

```bash
git mv DockerFile Dockerfile
```

이래도 안 되면 다른 이름으로 한 번 바꿨다가 다시 바꾼다. Java 파일이나 이미지 경로도 같은 문제가 생긴다.

## 2. gradlew: Permission denied

윈도우에서 커밋하면 실행 권한이 안 들어간다. Dockerfile에서 `chmod +x`를 하거나 Git에 권한을 저장한다.

```bash
git update-index --chmod=+x gradlew
```

`/bin/sh^M: bad interpreter`나 `not found`가 나오면 줄바꿈 문제다. `gradlew`가 CRLF로 저장된 거라 `.gitattributes`에 적어 둔다.

```
gradlew text eol=lf
```

## 3. 포트를 못 찾는다

```
No open ports detected
```

Render가 `PORT` 환경 변수로 포트를 정해 준다. 앱이 그 포트로 떠야 한다.

```properties
server.port=${PORT:8080}
```

`PORT`가 없으면 8080이라 로컬에서도 그대로 쓸 수 있다.

## 4. 메모리가 모자라서 죽는다

무료 플랜은 512MB다. Spring Boot에 JPA, Security를 넣으면 아슬아슬하다. 넘으면 로그도 없이 재시작된다.

JVM은 힙만 쓰는 게 아니다.

```
512MB = 힙 + 메타스페이스(클래스 정보) + 스레드 스택 + JIT 코드 + 기타
```

| 옵션 | 하는 일 |
|---|---|
| `MaxRAMPercentage=70` | 힙을 컨테이너 메모리의 70%까지 |
| `UseSerialGC` | GC를 스레드 하나로. 추가 메모리가 가장 적다 |
| `TieredStopAtLevel=1` | 최적화를 가볍게만 해서 코드 메모리와 시작 시간을 줄인다 |

기본값은 힙이 25%(128MB)라 `OutOfMemoryError`가 나기 쉽고, 너무 올리면 컨테이너가 통째로 죽는다. 그래도 죽으면 톰캣 스레드(기본 200개)와 DB 커넥션 수를 줄인다.

```properties
server.tomcat.threads.max=20
spring.datasource.hikari.maximum-pool-size=5
```

`TieredStopAtLevel=1`은 오래 돌았을 때 최고 속도가 떨어진다. 트래픽이 거의 없는 서버라서 쓴 거고 실제 서비스면 빼는 게 낫다.

## 5. CORS

배포한 프론트(Vercel)에서 부르니까 막혔다.

```
Access to fetch at 'https://...onrender.com' from origin 'https://...vercel.app'
has been blocked by CORS policy
```

허용 목록에 localhost만 있었다. 코드에 하나씩 추가하면 주소가 바뀔 때마다 다시 배포해야 해서 환경 변수로 빼는 게 편하다.

```java
@Value("${cors.allowed-origins:http://localhost:5173}")
private List<String> allowedOrigins;
```

- 주소 끝에 `/`를 붙이면 안 된다. `https://a.com/`과 `https://a.com`은 다르다.
- `allowCredentials(true)`면 `*`를 못 쓴다.
- Security를 쓰면 `http.cors(...)`도 켜야 한다. 안 켜면 OPTIONS 요청이 인증에서 401로 막힌다.

서버가 500이나 502를 내도 브라우저에는 CORS 에러로 나올 때가 있다. 에러 응답에 CORS 헤더가 안 붙어서 그렇다. 설정이 맞는데도 나오면 서버 로그부터 본다.

## 6. 15분 지나면 잠든다

무료 서버는 15분 동안 요청이 없으면 꺼진다. 다음 요청이 오면 다시 켜는데 Spring은 켜지는 데도 시간이 걸려서 첫 화면이 1분 가까이 안 나올 때도 있다.

발표 때 곤란해서 UptimeRobot으로 주기적으로 요청을 보내게 했다. 어떤 주소로 보낼지가 중요하다.

```properties
management.endpoint.health.probes.enabled=true
```

| 주소 | 확인하는 것 |
|---|---|
| `/actuator/health` | DB 연결까지 |
| `/actuator/health/liveness` | 앱이 살아 있는지만 |

`/actuator/health`로 하면 5분마다 DB에 쿼리가 나간다. DB로 쓴 Neon도 무료 플랜은 사용 시간이 정해져 있고 안 쓰면 잠드는데, 계속 깨워서 한도를 다 쓴다. 그래서 `liveness`로 했다. Security에서 이 주소를 열어 줘야 한다.

```java
.requestMatchers("/actuator/health", "/actuator/health/liveness").permitAll()
```

무료 시간은 계정 전체에 한 달 750시간이라 서버 하나를 계속 켜 두는 정도다. 두 개를 깨워 두면 모자란다.

## 7. 올린 파일이 사라진다

무료 플랜의 디스크는 임시다. 재시작하거나 잠들었다 깨면 업로드한 이미지가 없어진다. 이미지는 Cloudinary 같은 외부 저장소로 옮기고 DB에는 주소만 저장했다.

## 정리

| 증상 | 확인할 것 |
|---|---|
| Dockerfile을 못 찾음 | 대소문자, Root Directory 설정 |
| Permission denied | `chmod +x gradlew` |
| No open ports | `server.port=${PORT:8080}` |
| 로그 없이 재시작 | 메모리 |
| CORS 에러 | 허용 주소, 그다음 서버 로그 |
| 첫 요청이 느림 | 잠든 서버 |

발표용이나 과제용으로는 충분했다. 계속 쓸 서비스면 잠드는 것 때문에 유료로 가거나 서버를 빌리는 게 낫다.

## 참고

- [Render: Deploy for Free](https://render.com/docs/free)
- [Render: Docker](https://render.com/docs/docker)
- [Spring Boot: Kubernetes Probes](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html#actuator.endpoints.kubernetes-probes)
{% endraw %}
