---
title: "WebRTC TURN 서버 만들기 (coturn, Docker, EC2)"
excerpt: "STUN/TURN 차이부터 임시 비밀번호, 공인 IP, 내부망 차단, 포트 계산까지"
categories: [Infra]
tags: [WebRTC, coturn, Docker]
date: 2026-12-07 00:07:00 +0900
---

{% raw %}
캡스톤 프로젝트에 실시간 영상 기능이 있다. 같은 와이파이에서는 되는데 이동통신망에서는 직접 연결이 막힐 수 있어서 TURN 서버를 붙였다.

## STUN이랑 TURN

WebRTC는 되도록 브라우저끼리 직접 연결한다. 문제는 대부분의 기기가 공유기나 통신사 NAT 뒤에 있다는 것.

- **STUN**: "밖에서 보면 네 주소는 이거야"를 알려 준다. 주소만 알려 주고 빠지니까 서버 부담이 거의 없다.
- **TURN**: 직접 연결이 안 될 때 영상 데이터를 대신 전달한다. 트래픽이 전부 서버를 지나간다.

symmetric NAT는 상대가 바뀔 때마다 포트를 다르게 준다. STUN으로 알아낸 포트가 실제 상대에게는 안 맞아서 이럴 때 TURN이 필요하다.

브라우저는 아래 순서로 우선순위를 두고 되는 걸 고른다.

```
host   같은 네트워크에서 직접
srflx  STUN으로 알아낸 주소로 직접
relay  TURN을 거쳐서
```

## 비밀번호를 코드에 넣으면 안 된다

예제를 보면 아이디, 비밀번호를 프론트에 적어 놓은 게 많다.

```js
{ urls: 'turn:example.com:3478', username: 'user', credential: 'pass' }
```

개발자 도구만 열어도 보이니까 아무나 우리 서버로 트래픽을 흘려보낼 수 있다. coturn의 `use-auth-secret`을 쓰면 잠깐만 쓸 수 있는 비밀번호를 만들 수 있다. 백엔드와 coturn이 비밀값 하나를 같이 알고 있으면 된다.

```
username   = 만료 시각(초) : 사용자 id
credential = base64( HMAC-SHA1( 비밀값, username ) )
```

```java
public IceServer issue(Long userId) throws GeneralSecurityException {
    Instant expiresAt = Instant.now().plus(Duration.ofHours(6));
    String username = expiresAt.getEpochSecond() + ":" + userId;

    Mac mac = Mac.getInstance("HmacSHA1");
    mac.init(new SecretKeySpec(secret.getBytes(UTF_8), "HmacSHA1"));
    String credential = Base64.getEncoder()
            .encodeToString(mac.doFinal(username.getBytes(UTF_8)));

    return new IceServer(turnUrls, username, credential);
}
```

coturn도 같은 계산을 해서 맞는지 보고, username의 시각이 지났으면 거절한다. DB도 필요 없고 사용자를 등록할 필요도 없다. 로그인한 사람에게만 API로 내려준다.

## docker-compose

```yaml
coturn:
  image: coturn/coturn:4.19.0
  restart: unless-stopped
  network_mode: host
  command:
    - -n
    - --log-file=stdout
    - --listening-port=3478
    - --min-port=49160
    - --max-port=49359
    - --use-auth-secret
    - --static-auth-secret=${TURN_SECRET}
    - --realm=${DOMAIN}
    - --external-ip=${TURN_PUBLIC_IP}/${TURN_PRIVATE_IP}
    - --listening-ip=${TURN_PRIVATE_IP}
    - --relay-ip=${TURN_PRIVATE_IP}
    - --fingerprint
    - --no-tls
    - --no-multicast-peers
```

**network_mode: host.** 중계용 포트가 200개다. `ports`에 적으면 Docker가 포트마다 프록시 프로세스를 만들어서 메모리를 많이 먹는다.

**external-ip.** EC2 안에서 `ip addr`를 쳐 보면 `172.31.x.x` 같은 사설 IP만 나온다. 공인 IP는 AWS가 밖에서 바꿔 주는 거라 서버는 모른다. 이 설정이 없으면 coturn이 사설 IP를 알려 주고 휴대폰은 그 주소로 연결할 수가 없다.

**listening-ip, relay-ip.** host 네트워크라서 안 정해 주면 Docker 내부 주소(172.17.0.1 같은)까지 다 잡는다. 사설 IP 하나로 고정했다.

**버전 고정.** 처음에는 태그 없이 썼는데 예제에서 복사한 `--no-dtls`가 4.19.0에서는 없어진 옵션이었다. 버전을 안 정하면 이미지가 바뀔 때 갑자기 안 뜰 수 있다.

## 내부망 막기

TURN은 "이 주소로 보내 줘" 하면 보내 주는 서버다. 그 주소가 서버 내부망이면 밖에서는 못 들어가는 곳에 TURN을 거쳐서 들어갈 수 있게 된다.

제일 신경 써야 하는 게 `169.254.169.254`다. EC2 안에서만 열리는 주소인데 여기서 IAM 역할의 임시 키를 받을 수 있다.

```yaml
    - --denied-peer-ip=0.0.0.0-0.255.255.255
    - --denied-peer-ip=10.0.0.0-10.255.255.255
    - --denied-peer-ip=100.64.0.0-100.127.255.255
    - --denied-peer-ip=127.0.0.0-127.255.255.255
    - --denied-peer-ip=169.254.0.0-169.254.255.255
    - --denied-peer-ip=172.16.0.0-172.31.255.255
    - --denied-peer-ip=192.168.0.0-192.168.255.255
    - --allowed-peer-ip=${TURN_PRIVATE_IP}
```

마지막 줄은 예외다. 두 사람이 모두 TURN을 쓰면 서버가 자기 자신에게 보내야 해서 자기 IP는 열어 둬야 한다.

EC2 설정에서 IMDSv2를 필수로 켜 두는 것도 같이 하는 게 좋다.

## 포트 개수

최대 6명이 들어오고 서로 전부 연결된다(mesh).

```
연결 수 = 6 × 5 ÷ 2 = 15
```

전부 TURN을 타면 연결마다 양쪽이 포트를 하나씩, 30개쯤 쓴다. 재연결하면 예전 포트가 바로 안 풀리고 방이 여러 개일 수도 있어서 200개로 잡았다.

보안 그룹도 똑같이 열어야 한다.

| 포트 | 프로토콜 | 용도 |
|---|---|---|
| 3478 | UDP, TCP | TURN 접속 |
| 49160-49359 | UDP | 중계 |

coturn 범위만 넓히고 보안 그룹을 안 바꾸면 어떤 때는 되고 어떤 때는 안 된다. 열려 있는 포트를 받으면 되고 아니면 안 되는 거라 찾기 힘들다.

## 확인하는 방법

[Trickle ICE](https://webrtc.github.io/samples/src/content/peerconnection/trickle-ice/) 페이지에 주소와 발급받은 username, credential을 넣고 Gather candidates를 누른다. `relay`가 나오면 성공이다.

실제 화면에서 TURN만 타게 하려면 이렇게 한다.

```js
new RTCPeerConnection({ iceServers, iceTransportPolicy: 'relay' });
```

연결된 뒤에는 `chrome://webrtc-internals`에서 선택된 candidate pair가 relay인지 볼 수 있다.

## 비용

TURN을 타면 영상이 서버를 지나가고 EC2는 나가는 트래픽에 돈을 받는다. 2Mbps 영상이면 한 명에게 1시간 보내는 데 약 0.9GB다. 그래서 되도록 직접 연결하고 안 될 때만 TURN을 쓰게 둔다. 사람이 많아지면 mesh 대신 SFU를 생각해야 한다.

## 참고

- [coturn](https://github.com/coturn/coturn)
- [A REST API For Access To TURN Services (draft)](https://datatracker.ietf.org/doc/html/draft-uberti-behave-turn-rest-00)
- [MDN: WebRTC 프로토콜 소개](https://developer.mozilla.org/ko/docs/Web/API/WebRTC_API/Protocols)
{% endraw %}
