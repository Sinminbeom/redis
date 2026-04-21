# Redis

Docker Compose 기반 Redis 인프라 구성.

## 디렉토리 구조

```
redis/
├── docker-compose.yml
├── conf/
│   └── redis.conf        # Redis 설정 파일 (직접 작성 필요)
└── data/
    └── dump.rdb          # RDB 영속성 파일 (자동 생성, Git 제외)
```

## 사전 요구사항

- Docker
- Docker Compose
- 외부 Docker 네트워크 `infra-network` 생성 필요

```bash
docker network create infra-network
```

## 설정

`conf/redis.conf` 파일을 직접 작성한다.

기본 예시:

```conf
bind 0.0.0.0
port 6379
save 900 1
save 300 10
save 60 10000
appendonly yes
```

## 실행

```bash
# 시작
docker compose up -d

# 중지
docker compose down

# 로그 확인
docker compose logs -f redis
```

## 네트워크

| 항목 | 값 |
|------|-----|
| 네트워크명 | `infra-network` |
| 드라이버 | bridge |
| 외부 네트워크 | external: true |

`internal: true`로 설정되어 있어 컨테이너 간 통신만 허용되며 외부 인터넷 접근은 차단된다.

## 포트

| 포트 | 설명 |
|------|------|
| 6379 | Redis 기본 포트 |
