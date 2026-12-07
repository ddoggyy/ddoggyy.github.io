---
title: "SSH 없이 EC2 자동 배포하기 (GHCR + systemd timer)"
excerpt: "GitHub Actions가 서버에 접속하는 대신 서버가 이미지를 가져가는 방식"
categories: [Infra]
tags: [GitHub Actions, Docker, systemd]
date: 2026-12-07 00:06:00 +0900
---

{% raw %}
EC2 자동 배포를 검색하면 대부분 GitHub Actions에서 SSH로 접속해 명령을 실행하는 방법이 나온다. 캡스톤 프로젝트에서는 반대로 서버가 새 이미지를 가져가게 했다.

## push 방식과 pull 방식

| | push (SSH) | pull |
|---|---|---|
| 배포 시작 | GitHub Actions | 서버 |
| GitHub에 저장할 것 | 서버 SSH 키 | 없음 |
| 열어야 할 포트 | 22 | 없음 |
| 반영 시점 | 바로 | 확인 주기만큼 늦음 |
| 배포 로그 | Actions 화면 | 서버 안 |

SSH 방식은 Actions 러너의 IP가 계속 바뀌어서 22번 포트를 전체에 열거나 실행할 때마다 보안 그룹을 바꿔야 한다. GitHub에 저장한 키가 새면 서버가 통째로 넘어가는 것도 문제다.

요즘은 OIDC로 AWS 권한을 잠깐 받는 방법을 권장하는데, 우리가 쓰는 AWS 계정 유형에서는 막혀 있었다. 그래서 pull 방식으로 갔다. 쿠버네티스의 ArgoCD도 클러스터가 Git을 보고 당겨 가는 거라 생각은 비슷하다.

## 흐름

```
main에 머지
   ↓
GitHub Actions: 테스트 ── 실패하면 여기서 끝
   ↓
Docker 이미지 빌드 → GHCR에 push
   ↓
서버 타이머(2분마다): 새 이미지 있나? ── 없으면 끝
   ↓
컨테이너 교체
```

## 이미지 만들기

```yaml
image:
  needs: build
  if: github.event_name == 'push' && github.ref == 'refs/heads/main'
  runs-on: ubuntu-24.04-arm
  permissions:
    contents: read
    packages: write
  steps:
    - uses: actions/checkout@v7
    - uses: docker/setup-buildx-action@v3
    - uses: docker/login-action@v3
      with:
        registry: ghcr.io
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}
    - uses: docker/build-push-action@v6
      with:
        context: .
        platforms: linux/arm64
        push: true
        tags: |
          ghcr.io/example/backend:${{ github.ref_name }}
          ghcr.io/example/backend:${{ github.sha }}
        labels: |
          org.opencontainers.image.revision=${{ github.sha }}
        cache-from: type=gha
        cache-to: type=gha,mode=max
```

- `needs: build`라서 테스트를 통과해야 이미지가 만들어진다. 깨진 코드는 서버까지 갈 수가 없다.
- 서버가 ARM(t4g)이라 러너도 ARM을 썼다. x86 러너에서 에뮬레이션으로 만들면 Gradle 빌드가 많이 느리다.
- 태그는 두 개다. `main`은 서버가 따라가는 용, SHA는 되돌릴 때 쓰는 용.
- `GITHUB_TOKEN`은 실행할 때 자동으로 생기는 토큰이라 따로 만들 게 없다.

## 서버에서 확인하기

```bash
docker pull -q "$IMAGE" > /dev/null

latest="$(docker image inspect -f '{{.Id}}' "$IMAGE")"
running="$(docker inspect -f '{{.Image}}' "$(docker compose ps -q app)")"

[ "$latest" = "$running" ] && exit 0

docker compose up -d --force-recreate --no-deps app
docker image prune -f > /dev/null
```

방금 받은 이미지 ID와 실행 중인 컨테이너의 이미지 ID를 비교한다. 바뀐 게 없으면 `docker pull`은 목록만 확인하고 끝나서 2분마다 돌려도 부담이 없다.

### systemd timer

```ini
# backend-deploy.service
[Unit]
After=network-online.target docker.service

[Service]
Type=oneshot
User=ubuntu
ExecStart=/usr/bin/bash /home/ubuntu/app/deploy.sh --auto
TimeoutStartSec=10min
```

```ini
# backend-deploy.timer
[Timer]
OnBootSec=1min
OnUnitActiveSec=2min

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now backend-deploy.timer
```

cron으로도 되는데 timer가 편한 점이 있다. 이전 실행이 안 끝났으면 겹쳐서 실행하지 않고 로그가 `journalctl -u backend-deploy`에 모인다. 발표할 때는 `systemctl stop backend-deploy.timer`로 잠깐 꺼 둔다.

## 하면서 겪은 문제

### 배포했는데 옛날 코드가 돈다

처음에는 서버에서 `docker compose up -d --build`로 했다. 빌드는 됐는데 컨테이너가 안 바뀌는 경우가 있었다. 실행 중인 이미지 ID를 비교해 보고 알았다. 그 뒤로 `--force-recreate`를 붙였다.

이미지 라벨에 커밋 SHA를 넣은 것도 이것 때문이다. 지금 어떤 커밋이 떠 있는지 바로 볼 수 있다.

```bash
docker inspect -f '{{index .Config.Labels "org.opencontainers.image.revision"}}' app-1
```

### 실행 중인 스크립트를 git pull이 바꾼다

배포 스크립트도 저장소에 있어서 스크립트 안에서 `git pull`을 한다. bash는 파일을 통째로 읽지 않고 조금씩 읽으면서 실행하기 때문에, 도중에 파일이 바뀌면 이상한 위치부터 읽을 수 있다.

```bash
main() {
  git pull --ff-only
  # ...
}
main "$@"
exit
```

함수로 감싸면 함수 전체를 먼저 읽고 나서 실행한다. 마지막 `exit`도 있어야 한다. 없으면 `main`이 끝난 뒤 바뀐 파일의 뒷부분을 이어서 읽는다.

### 동시에 두 번 실행

타이머가 도는 중에 사람이 직접 실행할 수도 있다.

```bash
exec 9>"$HOME/.deploy.lock"
flock -n 9 || { echo "배포 중"; exit 0; }
```

프로세스가 죽으면 락도 같이 풀려서, 파일을 만들고 지우는 방식보다 안전하다.

### 설정 파일을 바꿔도 반영이 안 된다

compose는 이미지나 설정이 바뀌었는지만 본다. 마운트한 파일(Caddyfile)의 내용이 바뀐 건 모른다. `sha256sum`을 저장해 두고 달라졌을 때만 다시 띄운다.

이때 문법이 틀리면 프록시가 안 떠서 사이트 전체가 내려간다. 쉼표 뒤에 공백을 안 넣어서 4분 동안 접속이 안 된 적이 있다. 배포 전에 `caddy adapt --config Caddyfile`로 확인하면 잡을 수 있다.

## 되돌리기

SHA 태그로 예전 이미지를 띄우면 된다. 다만 DB 구조가 바뀐 배포는 이미지만 되돌리면 안 맞을 수 있다. 컬럼을 지울 때는 먼저 코드에서 안 쓰게 배포하고, 다음 배포에서 지우는 식으로 나누는 게 안전하다.

## 아쉬운 점

- 컨테이너를 바꾸는 15~20초 동안 API가 멈춘다. 새 컨테이너를 먼저 띄우고 확인되면 넘기는 blue-green이 필요한데, 서버 메모리가 2GB라 JVM 두 개를 띄우기가 빠듯하다.
- 배포가 실패해도 GitHub에서는 안 보인다. 서버 로그를 봐야 안다.

## 참고

- [GitHub: Working with the Container registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
- [systemd.timer](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html)
{% endraw %}
