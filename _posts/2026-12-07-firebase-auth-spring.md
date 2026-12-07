---
title: "Firebase 로그인을 Spring Security에 연결하기"
excerpt: "ID 토큰 검증 필터, 서비스 계정 키 관리, 가입이 반만 되는 문제"
categories: [Backend]
tags: [Firebase, Spring Security]
date: 2026-12-07 00:02:00 +0900
---

{% raw %}
강의실 예약 서비스와 일기 공유 서비스, 두 프로젝트에서 Firebase로 로그인을 만들었다. 구글 로그인이나 비밀번호 재설정 메일을 직접 안 만들어도 돼서 편한데, 서버 DB랑 같이 쓰면 신경 쓸 게 생긴다.

## 흐름

```
브라우저                     Firebase              Spring
   │── 이메일/비밀번호 ─────────▶│                     │
   │◀──────── ID 토큰(JWT) ──────│                     │
   │── Authorization: Bearer 토큰 ───────────────────▶│
   │                             │      서명 확인      │
   │                             │   DB에서 회원 찾기  │
   │◀──────────────── 응답 ───────────────────────────│
```

비밀번호는 우리 서버를 지나가지 않는다. 서버는 토큰이 진짜인지만 확인한다.

ID 토큰은 1시간짜리 JWT다. Admin SDK가 구글 공개키를 받아서 캐시해 두고 서명, 만료, 프로젝트 ID를 검사한다. 요청마다 구글에 물어보는 게 아니라서 느리지 않다.

## 필터

```java
@Component
@RequiredArgsConstructor
public class FirebaseAuthFilter extends OncePerRequestFilter {
    private final FirebaseAuth firebaseAuth;
    private final UserService userService;

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
                                    FilterChain chain) throws ServletException, IOException {
        String header = request.getHeader(HttpHeaders.AUTHORIZATION);
        if (header != null && header.startsWith("Bearer ")) {
            try {
                FirebaseToken token = firebaseAuth.verifyIdToken(header.substring(7));
                User user = userService.findOrCreateByFirebaseToken(token);
                SecurityContextHolder.getContext()
                        .setAuthentication(new FirebaseAuthentication(user));
            } catch (FirebaseAuthException e) {
                response.sendError(HttpServletResponse.SC_UNAUTHORIZED);
                return;
            }
        }
        chain.doFilter(request, response);
    }
}
```

처음에는 `catch (FirebaseAuthException | RuntimeException e)`로 다 잡았다. 이러면 DB가 죽어도 401이 나간다. 프론트는 로그인이 풀린 줄 알고 로그인 화면으로 보낸다. 토큰 문제만 401로 하고 나머지는 500이 나가게 두는 게 맞다.

```java
http
    .csrf(AbstractHttpConfigurer::disable)
    .sessionManagement(s -> s.sessionCreationPolicy(STATELESS))
    .authorizeHttpRequests(auth -> auth.anyRequest().authenticated())
    .addFilterBefore(firebaseAuthFilter, UsernamePasswordAuthenticationFilter.class);
```

쿠키를 안 쓰고 헤더로 토큰을 보내니까 CSRF는 꺼도 된다. 필터에 `@Component`를 붙이면 Spring Boot가 일반 서블릿 필터로도 등록한다. `OncePerRequestFilter`라서 두 번 실행되지는 않는데, 확실히 하려면 `FilterRegistrationBean`으로 등록을 꺼 둔다.

컨트롤러에서는 바로 꺼내 쓴다.

```java
@GetMapping("/me")
public UserResponse me(@AuthenticationPrincipal User user) { ... }
```

여기서 꺼낸 `user`는 JPA 입장에서 준영속 상태다. 이것 때문에 생긴 버그는 [다른 글](/jpa-entity-equals/)에 적었다.

## 회원이 두 군데에 생기는 문제

계정은 Firebase에 있고 닉네임, 학번 같은 건 우리 DB에 있다. 가입이 두 단계가 된다.

```
1. Firebase에 계정 만들기      성공
2. 우리 DB에 회원 저장          실패 (학번 중복, 서버 오류)
```

2번이 실패하면 Firebase에만 계정이 남는다. 다시 가입하려고 하면 "이미 사용 중인 이메일", 로그인하면 "회원 정보 없음". 둘 다 안 된다. DB 두 개를 한 트랜잭션으로 묶을 수 없어서 생기는 문제다.

### 실패하면 되돌리기

강의실 예약 서비스에서는 2번이 실패하면 방금 만든 Firebase 계정을 지웠다.

```js
const { user } = await createUserWithEmailAndPassword(auth, email, password);
try {
  await api.post('/auth/signup', { studentId, name });
} catch (error) {
  await deleteUser(user);
  throw error;
}
```

로그인한 지 얼마 안 된 상태라 본인 계정은 바로 지울 수 있다. 다만 이 사이에 브라우저를 닫으면 삭제도 안 된다.

### 첫 요청 때 만들기

일기 공유 서비스는 추가로 받을 정보가 없어서 가입 API를 없앴다. 토큰이 유효한데 DB에 없으면 그때 만든다.

```java
@Transactional
public User findOrCreateByFirebaseToken(FirebaseToken token) {
    return userRepository.findByFirebaseUid(token.getUid())
            .orElseGet(() -> userRepository.save(User.builder()
                    .firebaseUid(token.getUid())
                    .email(token.getEmail())
                    .nickname(defaultNickname(token))
                    .build()));
}
```

반만 가입되는 상태가 없어진다. 대신 첫 화면에서 API를 여러 개 동시에 부르면 둘 다 "없네" 하고 저장하려고 한다. `firebase_uid`에 unique를 걸어 두면 한쪽은 실패하니까, 그때 다시 조회하면 된다.

| | 되돌리기 | 첫 요청 때 만들기 |
|---|---|---|
| 추가 정보(학번 등) | 가입할 때 받음 | 나중에 따로 받아야 함 |
| 반만 가입된 계정 | 드물게 생김 | 없음 |
| 코드 | 가입 API 필요 | 필터에서 끝 |

추가 정보가 필요하면 먼저 만들어 놓고 `프로필 미완성` 상태로 두는 방법도 있다.

## 서비스 계정 키

Admin SDK를 쓰려면 서비스 계정 JSON 파일이 필요하다. 이 파일이 있으면 모든 계정을 만들고 지울 수 있어서 절대 커밋하면 안 된다.

로컬은 파일 경로로 읽으면 되는데 Render 같은 곳은 파일을 올리기가 애매하다. JSON을 그대로 환경 변수에 넣으면 `private_key` 안의 줄바꿈(`\n`)이 깨지는 경우가 많다. Base64로 한 줄로 만들어서 넣었다.

```bash
base64 -w0 service-account.json
```

```java
private InputStream resolveInputStream() throws IOException {
    if (!json.isBlank()) {
        return new ByteArrayInputStream(Base64.getDecoder().decode(json.trim()));
    }
    return new FileInputStream(path);
}
```

Base64는 암호화가 아니다. 줄바꿈을 없애려고 쓴 거라 환경 변수는 똑같이 숨겨야 한다.

프론트에 들어가는 `apiKey`는 성격이 다르다. 어떤 프로젝트인지 구분하는 값이라 공개돼도 괜찮다. 대신 Firebase 콘솔에서 허용 도메인을 정해 둔다.

## 쓸 만한가

빨리 만들어야 하는 프로젝트에는 좋았다. 대신 강제 로그아웃은 바로 안 된다. 계정을 막아도 이미 받은 토큰은 최대 1시간 살아 있다. 바로 막으려면 `verifyIdToken(token, true)`로 확인해야 하는데, 이러면 요청마다 Firebase에 물어본다.

## 참고

- [Firebase: ID 토큰 확인](https://firebase.google.com/docs/auth/admin/verify-id-tokens)
- [Firebase: 사용자 세션 관리](https://firebase.google.com/docs/auth/admin/manage-sessions)
- [Spring Security: Architecture](https://docs.spring.io/spring-security/reference/servlet/architecture.html)
{% endraw %}
