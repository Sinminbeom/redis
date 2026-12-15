# Redis

Docker Compose 기반 Redis 인프라 구성. 서비스 간 메시지 버스(Redis Streams)로 쓰는 것을 전제로 설정한다.

개발용 구성이다. 운영에 쓰려면 접근할 서버 제한, TLS, 복제본과 Sentinel 이중화가 더 필요하다.

## 디렉토리 구조

```
redis/
├── docker-compose.yml
├── .env.example          # 환경 변수 예시 (.env로 복사해 채운다)
├── conf/
│   └── redis.conf        # Redis 설정 파일
└── data/
    ├── dump.rdb          # RDB 영속성 파일 (자동 생성, Git 제외)
    └── appendonlydir/    # AOF 영속성 파일 (자동 생성, Git 제외)
```

## 사전 요구사항

- Docker
- Docker Compose
- 외부 Docker 네트워크 `infra-network` 생성 필요

```bash
docker network create infra-network
```

## 설정

### 환경 변수

`.env.example`을 `.env`로 복사해 값을 채운다. `.env`는 Git에 올리지 않는다. 호스트 셸에 같은 이름의 변수(`REDIS_PASSWORD` 등)가 export되어 있으면 compose는 `.env`보다 셸 값을 먼저 쓰므로, `.env`를 비웠는데도 인증이 켜질 수 있다.

```bash
cp .env.example .env
```

| 변수 | 필수 | 기본값 | 설명 |
|------|------|--------|------|
| `REDIS_PASSWORD` | 아니요 | 비어 있음 | 접속 비밀번호(`requirepass`). 영문자와 숫자만 쓰고, 비워 두면 인증 없이 뜬다(아래 참고). |
| `REDIS_MAXMEMORY` | 아니요 | `0`(한도 없음) | 메모리 한도(`maxmemory`). 버스를 쓰는 쪽이 스트림을 자르게 되면 켠다(아래 참고). 켤 때는 디스크에 기록할 때 메모리를 최대 두 배까지 쓰므로 물리 메모리의 절반 이하로 잡는다. |

비밀번호를 비워 두는 것은 아직 비밀번호를 지원하지 않는 기존 서비스(sensor-data-replayer, normalization, extractor는 host와 port만으로 접속한다)를 그대로 돌리기 위해서다. 이때는 6379 포트에 접근할 수 있는 누구나 인증 없이 접속할 수 있다. 서비스들이 비밀번호를 지원하게 되면 `.env`에 값을 넣어 켠다.

`redis.conf`는 환경 변수를 읽지 못하므로, 이 두 값은 `docker-compose.yml`에서 `redis-server`의 명령 인자로 넘긴다. 아래 `rcli` 함수가 컨테이너 안에서 비밀번호를 읽을 수 있도록 같은 값을 컨테이너의 환경 변수(`REDIS_PASSWORD`)로도 넘긴다. 그래서 다음 출력에는 비밀번호가 평문으로 들어 있으니 이슈나 채팅에 붙여 넣지 않는다: `docker inspect redis`, `docker compose config`, `docker ps --no-trunc`, `docker compose ps --no-trunc`, 그리고 인증한 뒤의 `CONFIG GET requirepass`.

비밀번호는 compose의 `.env` 해석(`$`를 변수로 펼침)과 명령 인자 분리(공백, 따옴표, 백슬래시)를 거친다. 그래서 영문자와 숫자 외의 문자를 쓰면 비밀번호가 조용히 바뀌거나 시작이 실패할 수 있다. 다음처럼 만든다.

```bash
openssl rand -hex 32
```

### redis.conf

Redis는 컨테이너 안에서 redis 사용자(uid 999)로 돌고, 이미지의 시작 스크립트는 `redis.conf`의 소유자를 바꾸지 않는다. 그래서 이 파일은 다른 사용자도 읽을 수 있어야 한다. 권한을 좁게 clone했다면(`umask 077` 등) `chmod 644 conf/redis.conf`로 고친다. 읽을 수 없으면 Redis가 `can't open config file`로 시작하지 못한다.

| 설정 | 값 | 이유 |
|------|-----|------|
| `appendonly`, `appendfsync` | `yes`, `everysec` | 프로세스가 죽으면 대개 쓰기를 잃지 않는다. 전원이 나가거나 디스크가 느리면(백그라운드 fsync가 밀리면) 약 1~2초 분량을 잃을 수 있다. |
| `maxmemory-policy` | `noeviction` | 한도에 닿으면 키를 지우지 않고 새 쓰기를 거부한다(`OOM command not allowed`). 버스에서 키를 지우면 처리를 기다리는 메시지와 컨슈머 그룹 상태가 조용히 사라지기 때문이다. 한도가 없으면(`REDIS_MAXMEMORY=0`) 이 정책은 동작하지 않지만, 한도를 켜는 순간부터 키가 지워지는 일을 막는다. |

`XACK`는 대기 목록에서만 빼고 스트림 항목은 메모리에 남긴다. 그래서 소비자가 모두 처리해도 스트림 길이를 자르지 않으면 메모리가 줄지 않고, 한도에 닿으면 `XADD`와 `XGROUP CREATE`까지 거부된다. 처음 뜨는 소비자가 그룹을 만들지 못하고, 그룹이 없는 스트림은 어디까지 처리됐는지 알 수 없어 아래 정리 절차도 쓸 수 없으므로, 컨슈머 그룹은 한도에 닿기 전에 만들어 둔다. 스트림 길이 관리(처리가 끝난 항목 지우기)는 이 저장소가 아니라 버스를 쓰는 쪽의 전송 구현이 맡는다. 이 전송 구현(python-library `RedisStreamTransport`)은 아직 만들기 전이고, 지금 이 Redis를 쓰는 서비스들도 스트림을 자르지 않는다. 그래서 메모리 한도는 기본으로 꺼 두고(`REDIS_MAXMEMORY=0`), 스트림을 자르는 쪽이 준비되면 켠다. 그 전에는 아래 1번의 `--memkeys`로 크기를 지켜보고, 필요하면 아래 절차로 직접 자른다.

메모리가 커지거나 한도에 닿아 쓰기가 거부되면, 처리가 끝난 항목을 직접 잘라 메모리를 확보한다. 아래 명령은 [실행](#실행) 절의 `rcli` 함수를 먼저 정의해 두고 쓴다.

```bash
# 1. 메모리를 많이 쓰는 키 찾기
rcli --memkeys
# 2. 그 스트림의 컨슈머 그룹마다 pending(받고 ack하지 않은 수), last-delivered-id(마지막으로 전달한 ID)를 본다.
#    빈 목록이면 그룹이 없어 어디까지 처리됐는지 알 수 없으므로 3, 4번을 하지 않는다.
rcli XINFO GROUPS <스트림>
# 3. pending이 0보다 큰 그룹은 ack하지 않은 가장 오래된 ID를 본다(결과의 두 번째 줄).
rcli XPENDING <스트림> <그룹>
# 4. 그룹마다 기준 ID를 정한다. pending이 있으면 3번의 가장 오래된 ID, 없으면 last-delivered-id다.
#    모든 그룹의 기준 ID 중 가장 작은 값을 넣으면, 그보다 앞의(모든 그룹이 처리한) 항목만 지운다. 그 ID 자체는 남는다.
rcli XTRIM <스트림> MINID <가장 작은 기준 ID>
```

이 절차는 Redis 6.2부터 쓸 수 있는 명령만 쓴다(`XTRIM ... MINID`). Redis 8.2 이상의 `XTRIM ... ACKED`는 같은 일을 한 번에 하지만, 이 구성은 호환성을 위해 7.2를 쓰므로(아래 이미지 버전 참고) 쓰지 않는다.

4번이 아무것도 지우지 못하면(지운 개수 0), 먼저 기준 ID를 `rcli XINFO STREAM <스트림>`의 first-entry(남아 있는 첫 항목) ID와 비교한다. 기준 ID가 첫 항목 ID 이하라면 이미 정리할 만큼 정리된 상태다. 기준 ID가 스트림의 마지막 ID(last-generated-id)보다 한참 뒤처져 있다면 어떤 그룹이 항목을 붙잡고 있는 것이므로, 2번에서 pending이나 lag(아직 받지 않은 수)가 줄지 않는 그룹을 찾는다. `lag`는 Redis 7.0부터 있으므로, 6.2에서는 그룹의 last-delivered-id를 스트림의 마지막 ID(`XINFO STREAM <스트림>`의 last-generated-id)와 비교해 뒤처진 그룹을 찾는다.

```bash
# 더 이상 쓰지 않는 서비스의 그룹이면 지운다. 그 그룹의 진행 상태는 사라진다.
rcli XGROUP DESTROY <스트림> <그룹>
# 그룹이 없는 스트림이거나 위 방법으로도 메모리가 부족하면, 마지막 수단으로 처리 여부와 상관없이 자른다.
# 처리하지 않은 메시지까지 지우므로 손실을 감수할 때만 쓴다.
rcli XTRIM <스트림> MAXLEN <남길 개수>
```

### 이미지 버전

다른 환경과의 호환성을 위해 `redis:7.2`를 쓴다. 7.2는 Redis가 BSD 라이선스로 낸 마지막 버전이고, 오픈소스 포크인 Valkey가 갈라져 나온 버전이라 회사들의 운영 환경과 가장 많이 겹친다. 이 Redis를 쓰는 코드(python-library `RedisStreamTransport`)는 Redis 6.2와 Valkey 7.2 이상을 지원 범위로 잡고, 그보다 새 버전에만 있는 기능(`XTRIM ... ACKED`, `XREADGROUP ... CLAIM` 등)은 쓰지 않는다. 개발용 Redis도 7.2로 두어야 새 기능에 기대는 실수를 개발 중에 바로 알 수 있다.

`latest` 대신 마이너 버전 태그를 쓰는 것은 받을 때마다 메이저나 마이너 버전이 바뀌지 않게 하기 위해서다. `7.2` 태그는 7.2 지원이 이어지는 동안 받을 때마다 패치 버전(예: 7.2.x)이 갱신되는데, 보안 수정이 들어오므로 열어 둔다. 오픈소스 Redis 7.2의 보안 지원은 2029-12-01까지다([endoflife.date](https://endoflife.date/redis), 2026-12 확인). 그 뒤에는 새 패치가 나오지 않으므로 다음 버전으로 올릴지 다시 정한다. 버전을 바꿀 때는 `docker-compose.yml`의 태그를 바꾼다.

## 실행

```bash
# 시작
docker compose up -d

# redis-cli 함수. 컨테이너 안에서 compose가 넘긴 비밀번호를 읽고, 비밀번호가 있을 때만 인증한다.
# 호스트 셸이 .env를 직접 읽지 않으므로 compose와 값이 어긋나지 않고, 비밀번호가 호스트의 ps에 보이지 않는다.
rcli() { docker exec -i redis sh -c '[ -n "$REDIS_PASSWORD" ] && export REDISCLI_AUTH="$REDIS_PASSWORD"; redis-cli "$@"' sh "$@"; }

# 접속 확인. 시작 직후에는 데이터를 읽는 중이라 LOADING이 나올 수 있으니, 잠시 뒤 다시 실행한다.
rcli PING

# 로그 확인
docker compose logs -f redis

# 중지
docker compose down
```

### 데이터 초기화

이미지의 시작 스크립트가 `./data`의 소유자를 컨테이너의 redis 사용자(uid 999)로 바꾸고 파일을 0600으로 만들므로, 호스트 사용자는 이 폴더를 그냥 지울 수 없다. 그래서 compose 서비스와 같은 이미지·볼륨으로 컨테이너를 하나 더 띄워 지운다. 저장소 루트에서 실행한다.

> 다음 명령은 모든 스트림과 컨슈머 그룹을 지운다.

```bash
docker compose down
docker compose run --rm --no-deps --entrypoint sh redis -c 'find /data -mindepth 1 -delete'
docker compose up -d
```

### 클라이언트 접속

비밀번호를 켰다면, 이 Redis에 붙는 서비스는 접속 주소에 비밀번호를 넣는다. 비워 두었다면 `:<비밀번호>@` 부분을 뺀다.

```
redis://:<비밀번호>@redis:6379        # 같은 infra-network의 컨테이너
redis://:<비밀번호>@<호스트>:6379     # 다른 서버
```

## 네트워크

| 항목 | 값 |
|------|-----|
| 네트워크명 | `infra-network` |
| 드라이버 | bridge |
| 외부 네트워크 | external: true |

같은 네트워크의 컨테이너는 `redis:6379`로 접속한다. 6379 포트는 호스트에도 공개되므로, 비밀번호를 비워 두면 호스트에 접근할 수 있는 누구나 인증 없이 접속할 수 있다.

## 포트

| 포트 | 설명 |
|------|------|
| 6379 | Redis 기본 포트 |
