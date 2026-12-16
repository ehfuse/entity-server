# 설정 가이드

## 파일 목록

| 파일                                                        | 목적                                |
| ----------------------------------------------------------- | ----------------------------------- |
| [`database.json`](#database-json)                           | DB 연결/기본 그룹 (SQL + DataStore) |
| [`server.json`](#server-json)                               | 서버 실행 정책(환경/포트/스키마)    |
| [`logging.json`](#logging-json)                             | 로그 레벨/채널/파일/로테이션        |
| [`cache.json`](#cache-json)                                 | 전역 캐시 정책/드라이버 설정        |
| [`storage.json`](../extensions/storage-guide.md)            | 파일 스토리지 백엔드 · 이미지/PDF 워커 설정 |
| [`backup.json`](../extensions/backup-guide.md)              | 데이터/파일 백업 정책               |
| **auth/**                                                   |                                     |
| [`auth/jwt.json`](../security/jwt-auth-guide.md)            | JWT 발급/검증 정책                  |
| [`auth/security.json`](#security-json)                      | 보안 정책(timestamp/nonce TTL)      |
| [`auth/cors.json`](../security/security.md)                 | CORS 허용 정책                      |
| [`smtp.json`](../notification/smtp-guide.md)                | 이메일 발송 설정                    |
| [`entities/**/*.json`](../data/entity-config-guide.md)      | 엔티티 메타/스키마/기본 데이터      |

- 위 파일은 모두 `configs/` 바로 아래(인증 관련은 `configs/auth/`)에서 읽습니다. `storage.json` · `backup.json` · `smtp.json` 은 `configs/storage.json` · `configs/backup.json` · `configs/smtp.json` 입니다(`smtp.json` 은 옛 위치 `configs/notification/smtp.json` 도 읽습니다).
- 엔티티 서버가 읽는 설정은 이 표가 전부입니다. 문자 · 알림톡 · 친구톡 · 푸시 · 2FA · 본인 인증 · PG · LLM · 세금계산서 설정은 엔티티 서버가 읽지 않습니다 — 앱 서버(entity-app-server)의 몫입니다.

<a id="database-json"></a>

## database.json

> 비SQL 드라이버(`mongodb`, `dynamodb`, `firestore`, `scylladb`, `couchdb`)는 **아직 지원하지 않습니다** — 어댑터만 들어 있고, SQL 그룹과 함께일 때만 올라옵니다(SQL 그룹 없이 NoSQL 만 적으면 기동하지 않습니다). [데이터스토어 가이드](datastore-guide.md) 참고.

### 핵심 필드

| 필드                               | 설명                                                                                                                                                    |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `default`                          | 사용할 기본 DB 그룹명                                                                                                                                   |
| `groups.<name>.driver`             | `mysql` / `mariadb` / `tidb` / `postgres` / `sqlite` / `sqlserver` (SQL). NoSQL 드라이버는 `groups` 안에서는 읽히지 않습니다([데이터스토어 가이드](datastore-guide.md)) |
| `groups.<name>.password`           | DB 비밀번호 (직접 입력 또는 `${ENV_VAR}` 형식)                                                                                                          |
| `groups.<name>.maxOpenConns`       | 최대 오픈 커넥션 수 (기본: `20`, 0 이하면 20)                                                                                                           |
| `groups.<name>.maxIdleConns`       | 최대 idle 커넥션 수 (기본: `maxOpenConns / 2`, 최소 1)                                                                                                  |
| `groups.<name>.connMaxLifetimeSec` | 커넥션 최대 수명(초) (기본: `3600` = 1시간, 0 이하면 3600)                                                                                              |

### 주의사항

- `driver` 미지정 시 기본 `mysql`로 처리됩니다.
- SQLite는 `database` 필드가 파일 경로로 사용됩니다(상대 경로는 프로젝트 폴더 기준, 비우면 `data/entity.sqlite`). 알맞은 규모와 다른 점은 [시작하기 — SQLite](getting-started.md#sqlite-기본) 참고.
- PostgreSQL은 `postgres` 또는 `postgresql`로 지정합니다.
- TiDB는 MySQL 프로토콜 호환이므로 `tidb`로 지정합니다 (MySQL 드라이버 사용).
- 엔티티 설정에 `db_group`이 있으면 해당 그룹으로 라우팅됩니다.
- 위 조건이 없으면 `default` 그룹으로 라우팅됩니다.
- **DataStore 드라이버** (`mongodb`, `dynamodb`, `firestore`, `scylladb`, `couchdb`)는 아직 지원하지 않습니다. `database.json` 최상위(`groups` 밖)에 `driver` 를 적었을 때만 DataStore 설정으로 읽고, SQL 그룹이 하나도 없으면 서버가 기동하지 않습니다. 자세한 것은 [데이터스토어 가이드](datastore-guide.md)를 참조하세요.
- `default` 는 환경 변수 `DB_GROUP`(없으면 `DATABASE_GROUP`)으로 덮어쓸 수 있습니다.

### MSSQL (SQL Server) 설정 예시

```json
{
    "default": "mssql_group",
    "groups": {
        "mssql_group": {
            "driver": "sqlserver",
            "host": "localhost",
            "port": 1433,
            "user": "sa",
            "password": "${MSSQL_PASSWORD}",
            "database": "entity_db",
            "maxOpenConns": 20,
            "maxIdleConns": 5,
            "connMaxLifetimeSec": 300
        }
    }
}
```

내부적으로 아래 형식의 DSN이 생성됩니다:

```
sqlserver://sa:password@localhost:1433?database=entity_db
```

| 필드       | 설명                                 |
| ---------- | ------------------------------------ |
| `driver`   | `sqlserver` (필수)                   |
| `host`     | SQL Server 호스트 (기본 `localhost`) |
| `port`     | SQL Server 포트 (기본 `1433`)        |
| `user`     | SQL Server 로그인 계정               |
| `password` | 비밀번호 (`${ENV_VAR}` 형식 지원)    |
| `database` | 대상 데이터베이스 이름               |

> **참고**: MSSQL Dialect는 MERGE 구문(인덱스 upsert), `@pN` 플레이스홀더 변환, `IDENTITY` PK를 지원합니다.

### 비밀번호 환경변수 치환

- `password` 필드에 `${ENV_VAR}` 형식을 사용하면 해당 환경변수 값으로 자동 치환됩니다.
- 예: `"password": "${DB_PASSWORD_DEVELOPMENT}"` → `DB_PASSWORD_DEVELOPMENT` 환경변수 값을 사용합니다.
- 운영 환경에서는 `.env` 또는 시스템 환경변수에 실제 값을 설정하는 것을 권장합니다.

<a id="cache-json"></a>

## cache.json

### 기본 구조

```json
{
    "defaults": {
        "enabled": true,
        "driver": "redis",
        "ttl_seconds": 300,
        "max_bytes": 1073741824
    },
    "drivers": {
        "file": {
            "dir": ".cache/entity"
        },
        "memcached": {
            "servers": ["127.0.0.1:11211"]
        },
        "redis": {
            "addr": "127.0.0.1:6379",
            "password": "",
            "db": 0,
            "op_timeout_seconds": 0
        }
    }
}
```

> `drivers` 그룹 포맷에서 실제로 파싱되는 필드는 위 예시의 키들(`file.dir`, `memcached.servers`, `redis.addr/password/db/op_timeout_seconds`)뿐입니다. `sqlite` 드라이버 경로는 그룹 포맷이 아닌 평면(flat) 포맷(`{"sqlite_path": "..."}`)에서만 지정합니다.

### defaults 섹션

| 필드          | 타입    | 설명                                                             |
| ------------- | ------- | ---------------------------------------------------------------- |
| `enabled`     | boolean | 전역 캐시 활성화 여부                                            |
| `driver`      | string  | 캐시 드라이버 (`memory`, `file`, `memcached`, `redis`, `sqlite`) |
| `ttl_seconds` | number  | 캐시 기본 TTL (초, 기본 `60`)                                    |
| `max_bytes`   | number  | `memory` 드라이버 캐시의 총 바이트 상한 (기본 1GB = `1073741824`, `0` 이면 무제한). 넘으면 오래 안 쓴 항목부터 지움 |

- `cache.json` 이 없으면 캐시는 꺼진 채(`enabled: false`) 동작합니다.

- 캐시 키 네임스페이스는 `server.json`의 `namespace`를 공통으로 사용합니다.

### 드라이버별 설정

### 드라이버 비교 (장단점/속도/권장 상황)

> 속도 순위는 단일 서버 기준 일반적인 경향입니다. 실제 성능은 데이터 크기, 네트워크, 디스크 성능에 따라 달라집니다.

| 드라이버    | 상대 속도       | 장점                                                | 단점                                               | 권장 상황                                    |
| ----------- | --------------- | --------------------------------------------------- | -------------------------------------------------- | -------------------------------------------- |
| `memory`    | **가장 빠름**   | 네트워크/디스크 I/O 없음, 설정 단순                 | 프로세스 재시작 시 소멸, 다중 서버 공유 불가       | 개발/테스트, 단일 서버 임시 캐시             |
| `memcached` | 매우 빠름       | 분산 메모리 캐시, 단순 프로토콜, 낮은 지연          | 영속성 없음, 재시작 시 소멸, 운영시 별도 서버 필요 | 읽기 부하가 높은 서비스, 캐시 손실 허용 가능 |
| `redis`     | 빠름            | 분산 캐시, TTL/운영 기능 풍부, 영속성 선택 가능     | memcached 대비 약간 무거움, 운영 복잡도 증가       | 프로덕션 기본 선택, 다중 서버 환경           |
| `sqlite`    | 보통            | 외부 서비스 불필요, 파일 영속성, WAL 읽기 성능 양호 | 로컬 디스크 I/O 의존, 다중 노드 공유 어려움        | 단일 서버 프로덕션, 소규모/중간 규모         |
| `file`      | 상대적으로 느림 | 구현 단순, 외부 의존성 없음, 영속성                 | 파일 I/O 오버헤드 큼, 동시성/대규모 트래픽에 불리  | 로컬 개발, 디버깅 용도                       |

### 어떤 드라이버를 언제 쓰면 좋은가

| 상황                               | 추천 드라이버 | 이유                                   |
| ---------------------------------- | ------------- | -------------------------------------- |
| 로컬 개발/기능 테스트              | `memory`      | 가장 빠르고 준비가 간단함              |
| 단일 서버 운영 + 외부 캐시 미사용  | `sqlite`      | 외부 인프라 없이 영속 캐시 가능        |
| 다중 서버 운영(일반적)             | `redis`       | 공유 캐시/운영 기능/안정성 균형이 좋음 |
| 초저지연 읽기 위주, 캐시 유실 허용 | `memcached`   | 메모리 기반 분산 캐시로 매우 낮은 지연 |
| 임시/검증 목적, 트래픽 낮음        | `file`        | 구성 단순, 문제 재현에 유리            |

### 속도 기준 요약

- 절대 속도 1순위: `memory`
- 분산 캐시 기준 체감 속도: `memcached` ≥ `redis`
- 운영 기본 권장: `redis` (성능/기능/운영성 균형)
- 외부 캐시 없이 영속성이 필요하면: `sqlite`

#### Memory

- 별도 설정 불필요
- 프로세스 메모리에 저장
- 서버 재시작 시 소멸
- 개발 환경 또는 단일 서버에 적합

#### File

| 필드  | 설명                                        |
| ----- | ------------------------------------------- |
| `dir` | 캐시 파일 저장 경로 (기본: `.cache/entity`) |

- 로컬 파일 시스템에 JSON 파일로 저장
- 서버 재시작 후에도 유지
- 디스크 I/O 오버헤드 있음

#### Memcached

| 필드             | 설명                           |
| ---------------- | ------------------------------ |
| `servers`        | Memcache 서버 목록 (host:port, 기본 `127.0.0.1:11211`) |

> 유휴 커넥션 수는 그룹 포맷(`drivers.memcached`)에서는 읽지 않습니다. 평면 포맷의 `memcache_max_idle` 로만 지정합니다.

- 분산 메모리 캐시
- 재시작 시 소멸
- Redis보다 단순하지만 영속성 없음
- TCP 커넥션 풀로 연결 재사용 (풀 크기/idle 정책은 운영 환경 부하에 맞춰 조정)

#### SQLite

| 필드          | 설명                                          |
| ------------- | --------------------------------------------- |
| `sqlite_path` | DB 파일 경로 (기본: `.cache/entity/cache.db`) |

- 내장 DB 캐시 — 외부 서비스 불필요
- 서버 재시작 후에도 유지 (영속성)
- WAL 모드로 읽기 성능 우수
- 만료 항목 백그라운드 자동 정리 (60초 주기)
- 단일 서버 프로덕션에 적합

#### Redis

| 필드       | 설명                        |
| ---------- | --------------------------- |
| `addr`     | Redis 서버 주소 (host:port) |
| `password` | Redis 비밀번호 (선택)       |
| `db`       | Redis DB 번호 (0-15)        |
| `op_timeout_seconds` | 연산 하나(GET/SET/DEL)의 최대 대기 시간(초). `0` 이면 2초 |

> 키 접두사 설정(`prefix`)은 없습니다 — `server.json` 의 `namespace` 가 접두사로 쓰입니다.

- 분산 캐시 + 영속성 지원
- 프로덕션 환경 권장
- TTL 자동 관리

### 엔티티별 캐시 재정의

엔티티 설정에서 `cache` 블록을 사용하면 전역 설정을 재정의할 수 있습니다:

```json
{
    "name": "user",
    "cache": {
        "enabled": true,
        "ttl_seconds": 600
    }
}
```

우선순위: **엔티티 설정 > 전역 설정**

### 캐시 동작

| 작업          | 동작                            |
| ------------- | ------------------------------- |
| Entity GET    | 캐시 조회 → DB 조회 → 캐시 저장 |
| Entity UPDATE | 해당 엔티티 캐시 무효화         |
| Entity DELETE | 해당 엔티티 캐시 무효화         |
| List/Query    | 캐시 미사용 (복잡도 높음)       |

### 권장 설정

| 환경        | 드라이버 | TTL       | 용도             |
| ----------- | -------- | --------- | ---------------- |
| Development | `memory` | 60초      | 빠른 개발/테스트 |
| Staging     | `redis`  | 300초     | 운영 환경 검증   |
| Production  | `redis`  | 300-600초 | 읽기 부하 분산   |

### 주의사항

- 캐시 비활성화: `defaults.enabled=false` 또는 엔티티별 `cache.enabled=false`
- TTL이 너무 길면 데이터 정합성 문제 발생 가능
- 수정/삭제가 빈번한 엔티티는 캐시 TTL을 짧게 설정

<a id="security-json"></a>

## auth/security.json

| 필드                      | 설명                                                |
| ------------------------- | --------------------------------------------------- |
| `enable_hmac`             | HMAC 검증 사용 여부 (`true`면 검증, `false`면 우회) |
| `timestamp_skew_sec`      | 요청 timestamp 허용 오차                            |
| `nonce_ttl_sec`           | nonce 재사용 방지 TTL                               |
| `auth_fail_limit_per_min` | 인증 실패 허용 횟수(분당, IP 단위)                  |
| `auth_block_sec`          | 임계 초과 시 차단 시간(초)                          |

기본값: `enable_hmac=true`, `timestamp_skew_sec=300`, `nonce_ttl_sec=300`, `auth_fail_limit_per_min=120`, `auth_block_sec=60`. 그 밖의 키(`enable_rbac`, `enable_data_encryption`, `enable_packet_encryption`, `nonce_store`, `environments`)는 [보안](../security/security.md)를 참고하세요.

> **로그인 실패 제한은 설정이 아니라 고정값입니다.** 같은 이메일로 1분에 10번 틀리면 5분 동안 그 이메일의 로그인을 429 로 받지 않습니다(막힌 동안은 맞는 비밀번호도 429). IP 가 아니라 이메일로 셉니다 — 로그인이 앱 서버를 거쳐 오면 IP 가 모두 같기 때문입니다.

개발 환경에서도 `enable_hmac=true`로 설정하면 동일한 HMAC 검증을 적용해 테스트할 수 있습니다.

`security.json`은 정책값(토글/임계값)만 다루며, `API_KEY`, `API_HMAC_SECRET`, `ENCRYPTION_KEY` 같은 비밀키는 `.env` 또는 시스템 환경변수로 관리합니다.

> **`JWT_SECRET` 이 비어 있으면 JWT 는 꺼진 채 기동합니다**(`jwt.enabled=true` 여도). `jwt.json` 의 `"secret": "${JWT_SECRET}"` 이 치환되지 않은 채 남은 값도 서명 키로 받지 않습니다. 32바이트보다 짧은 키는 경고만 남깁니다. 올리기 전에 `.env` 를 확인하세요.

JWT 인증을 사용할 경우(`configs/auth/jwt.json` + `jwt.enabled=true` + `JWT_SECRET`):

- `entities/System/Auth/account.json`이 필수입니다.
- `account` 엔티티의 인덱스에 `email`, `rbac_role` 필드가 반드시 포함되어야 합니다.

<a id="server-json"></a>

## server.json

| 필드                      | 설명                                                                                           |
| ------------------------- | ---------------------------------------------------------------------------------------------- |
| `namespace`               | 캐시/nonce 키 충돌 방지용 공통 네임스페이스 (기본 `default`)                                   |
| `public_url`              | 서버 외부 공개 URL (예: `https://api.example.com`) — 지금은 시작 배너 표시에만 쓰입니다        |
| `language`                | 서버 메시지 언어. 설정 로더는 `ko` · `en` 만 받아들이고 그 밖의 값은 `ko` 로 바꿉니다 (기본 `ko`) |
| `environment`             | `development` / `production` (기본 `development`)                                              |
| `timezone`                | 응답 시간 필드(`*_time`) 변환에 사용할 타임존                                                  |
| `port`                    | 서버 포트 (설정이 없으면 `3400`)                                                               |
| `host`                    | 요청을 받을 주소. 비우면 모든 주소(`0.0.0.0`), `127.0.0.1` 이면 이 컴퓨터에서만 (환경 변수 `SERVER_HOST`) |
| `prefork`                 | Fiber prefork 모드 활성화 여부                                                                 |
| `prefork_processes`       | prefork 프로세스 수(0이면 런타임 기본값)                                                       |
| `default_email_domain`    | reset-all 기본 이메일 도메인. 스토리지 쿼터 알림 메일의 받는 주소(`admin@<도메인>`)에도 쓰입니다 — **반드시 자기 도메인으로 지정하세요** |
| `global_license_scope`    | 엔티티 `license_scope` 기본값                                                                  |
| `global_optimistic_lock`  | 엔티티 `optimistic_lock` 기본값                                                                |
| `min_search_token_length` | `search: true` 필드의 n-gram 최소 길이 (기본 `2`)                                              |
| `enable_audit_log`        | `true` 면 변경 요청을 `system_audit_log` 엔티티에 기록                                         |
| `audit_log_payload`       | `true` 면 감사 로그에 요청 본문도 저장(비밀번호 · 토큰 등 민감 필드는 가림)                    |
| `history_worker_interval` | 이력 대기열 워커의 확인 주기(초, 기본 `1`)                                                     |
| `history_max_attempts`    | 이력 대기열 항목의 최대 재시도 횟수. 넘으면 `dead` 로 남김 (기본 `8`)                          |
| `webhook_allow_hosts`     | 내부 대역(127.0.0.1 · 사설 IP)이어도 웹훅을 보낼 수 있는 `"호스트:포트"` 목록 (기본 빈 배열)   |

- `namespace`는 같은 Redis/Memcache를 여러 서버가 공유할 때 인스턴스 간 키 충돌을 방지합니다.
- `port` · `environment` · `namespace` · `default_email_domain` 은 환경 변수로 덮어쓸 수 있습니다([시작하기 — 환경변수 오버라이드](getting-started.md)).
- `prefork=true`이고 `prefork_processes>0`이면 해당 값으로 프로세스 수를 제한합니다.
- Prefork 적용 전 성능 검증은 [Prefork Benchmark Guide](../operations/prefork-benchmark-guide.md)를 참고하세요.
- `enable_data_encryption`, `enable_packet_encryption` 등 암호화 설정은 `security.json`에서 관리합니다. [보안](../security/security.md)를 참고하세요.
- CORS 설정은 `auth/cors.json`에서 관리합니다.

### webhook_allow_hosts

`type: webhook` 훅은 기본으로 내부 대역(루프백 · 사설 IP) 주소로는 보내지 않습니다(SSRF 방지). 같은 기계의 앱 서버로 웹훅을 보내려면 그 주소를 여기에 적습니다.

```json
{
    "webhook_allow_hosts": ["127.0.0.1:56200"]
}
```

after_* 웹훅은 DB 대기열(`entity_webhook_outbox`)에 쌓였다가 워커가 보냅니다. 재시도 · `dead` 행 점검은 [운영 플레이북 — 웹훅 대기열](../operations/operations-playbook.md#웹훅-대기열)을 참고하세요.

### timezone

`server.json`의 `timezone`은 응답 JSON의 시간 필드(`*_time`)를 `YYYY-MM-DD HH:MM:SS` 형식으로 변환할 때 사용됩니다.

지원 형식:

- IANA 타임존 (예: `Asia/Seoul`, `UTC`, `America/New_York`)
- UTC 오프셋 직접 지정 (예: `+0900`, `+09:00`, `-0530`, `-05:30`)

참고:

- IANA 예시 목록: [타임존 목록](timezone-list.md)
- `timezone` 미설정 또는 잘못된 값이면 서버 OS의 시스템 로컬 타임존을 사용합니다.
- DST(서머타임) 자동 반영이 필요하면 오프셋 대신 IANA 타임존을 사용하세요.

예시:

```json
{
    "timezone": "Asia/Seoul"
}
```

```json
{
    "timezone": "+0900"
}
```

### Graceful Shutdown

- 서버는 `SIGINT`/`SIGTERM` 수신 시 graceful shutdown을 수행합니다.
- 기본 종료 유예 시간은 10초입니다(`environment=development` 에서는 3초).
- `child` 방식의 이미지 · PDF 워커는 서버가 내려갈 때 함께 내려갑니다.

<a id="storage-worker"></a>

## storage.json — `worker` (이미지 · PDF 워커)

이미지 처리(방향 보정 · 썸네일)와 PDF 변환(`/v1/utils/pdf2png` · `pdf2jpg`)을 서버 프로세스 밖의 워커에 맡기는 설정입니다. 스토리지의 나머지 키는 [스토리지 가이드](../extensions/storage-guide.md)를 참고하세요.

```json
{
    "worker": {
        "mode": "child",
        "socket": "",
        "memory_limit_mb": 768
    }
}
```

| 필드              | 설명                                                                                                   |
| ----------------- | ------------------------------------------------------------------------------------------------------ |
| `mode`            | `child`(기본 — 서버가 자기 자신을 `worker` 모드 자식 프로세스로 띄움) / `shared`(`socket` 의 공용 워커) / `inline`(서버 안에서 처리) |
| `socket`          | `shared` 방식에서 공용 워커의 유닉스 소켓 경로. 비어 있으면 서버 안에서 처리합니다                      |
| `memory_limit_mb` | `child` 방식에서 자식 워커에 주는 메모리 목표치(`GOMEMLIMIT`, MiB). `0` 이면 `768`                      |

- `worker` 블록이 없으면 `child` 입니다. 환경 변수 `ENTITY_MEDIA_WORKER`(`child` / `shared` / `inline`)가 있으면 `mode` 보다 우선합니다.
- **어느 방식이든 워커에 닿지 못하면 그 요청은 서버 안에서 처리합니다** — 워커가 없어도 기능은 그대로입니다.
- 공용 워커를 띄우는 법(systemd 유닛 예시)은 [운영 플레이북 — 이미지 · PDF 워커](../operations/operations-playbook.md#이미지--pdf-워커)에 있습니다.

<a id="smtp-rate-limit"></a>

## smtp.json — 읽는 키

자세한 것은 [SMTP 가이드](../notification/smtp-guide.md)에 있습니다. 코드가 읽는 키만 추리면 다음과 같습니다.

| 필드                                   | 설명                                                                 |
| -------------------------------------- | -------------------------------------------------------------------- |
| `enabled`                              | `false` 면 SMTP 를 띄우지 않음 (생략 시 `true`)                      |
| `default`                              | 기본 프로바이더 이름                                                 |
| `workers` / `dispatch_interval_sec` / `max_retries` | 발송 워커 수(기본 2) / 대기열 확인 주기(기본 5초) / 재시도(기본 3) |
| `providers.<이름>`                     | `host` · `port` · `username` · `password` · `from` · `encryption`(`starttls` 기본 / `ssl` / `none`) · `auth` · `timeout_sec`(기본 30) |
| `templates.dir` / `templates.default_layout` | 메일 템플릿 폴더 / 기본 레이아웃 파일                          |
| `rate_limit.per_minute` / `per_hour`   | 분 · 시간당 발송 상한. `0` 이면 제한 없음. 넘으면 발송 API 는 429     |

- `queue_size`, `providers.<이름>.from_name`, `providers.<이름>.max_connections` 는 적어도 읽히지 않습니다.
- 메일 한 통의 수신자(to + cc + bcc)는 50명까지입니다(설정으로 바꿀 수 없습니다).
- SMTP 를 켜면 `smtp_msg` · `smtp_log` 엔티티가 있어야 합니다.

<a id="logging-json"></a>

## logging.json

| 필드           | 설명                               |
| -------------- | ---------------------------------- |
| `level`        | 로그 레벨(`DEBUG/INFO/WARN/ERROR`) |
| `directory`    | 로그 디렉토리                      |
| `access`       | 접근 로그 채널 설정                |
| `error`        | 에러/시스템 로그 채널 설정         |
| `cli`          | CLI 실행 로그 채널 설정            |
| `slow`         | 슬로우 요청 로그 채널 설정         |
| `environments` | 환경별 오버라이드(변경값만)        |

각 채널은 `enabled`, `filename`, `max_size_mb`, `max_backups`, `max_age_days`, `compress`를 지원합니다.
`slow` 채널은 추가로 `threshold_ms`를 사용합니다.

### environments 오버라이드 규칙

| 규칙            | 설명                                                                        |
| --------------- | --------------------------------------------------------------------------- |
| 기본값 우선     | 루트(`level`, `access`, `error`, `cli`, `slow`)를 기본값으로 사용           |
| 환경별 덮어쓰기 | `environments.<env>`에 있는 키만 해당 환경에서 덮어씀                       |
| 최소 정의 권장  | `development` 등에서 바뀌는 값만 작성 (`production`은 기본값과 같으면 생략) |

예: `environments.development.level=DEBUG`, `environments.development.slow.threshold_ms=300`

### 채널 공통 옵션 상세

| 옵션           | 타입    | 의미                                       |
| -------------- | ------- | ------------------------------------------ |
| `enabled`      | boolean | 채널 사용 여부                             |
| `filename`     | string  | 로그 파일명 (`directory` 하위 생성)        |
| `max_size_mb`  | number  | 단일 로그 파일 최대 크기(MB), 초과 시 회전 |
| `max_backups`  | number  | 남길 날짜 파일 수(0 = 개수로 자르지 않음) |
| `max_age_days` | number  | 날짜 파일 보관 기간(일)                    |
| `compress`     | boolean | 지난 날짜 파일 · 크기 회전 파일 gzip 압축  |

### slow 채널 추가 옵션

| 옵션           | 타입   | 의미                                                 |
| -------------- | ------ | ---------------------------------------------------- |
| `threshold_ms` | number | 요청 처리 시간이 이 값(ms) 이상이면 `slow` 로그 기록 |

### 로그 레벨 동작 상세

| 레벨    | 기록 범위                                                                               |
| ------- | --------------------------------------------------------------------------------------- |
| `DEBUG` | 기본 access 로그 + 요청 상세 로그(헤더/쿼리/경로 파라미터, 민감값 마스킹) + 시스템 로그 |
| `INFO`  | 기본 access 로그 + 시스템 정보 로그                                                     |
| `WARN`  | 경고/오류 중심 로그                                                                     |
| `ERROR` | 오류 로그만 출력                                                                        |

### 채널별 실제 기록 예

| 채널     | 기록 예                                        |
| -------- | ---------------------------------------------- |
| `access` | 시각, 메서드, 상태코드, 경로, latency, `acc=`계정 `lic=`라이선스 `ip=`접속 IP |
| `error`  | 서버 에러, 실행 실패, 치명적 오류 메시지       |
| `cli`    | CLI 명령 시작/완료, CLI 실행 중 경고/오류      |
| `slow`   | 임계치 초과 요청의 메서드/경로/상태/latency/IP |

### 로테이션/보관 동작 주의사항

| 항목           | 설명                                                          |
| -------------- | ------------------------------------------------------------- |
| 회전 트리거    | 쓰기 시점에 파일 크기 확인 후 회전                            |
| 보관 개수/기간 | `max_backups`, `max_age_days` 기준으로 오래된 백업 정리       |
| 압축           | `compress=true`일 때 지난 날짜 파일(`YYYY-MM-DD.access.log` → `.gz`)과 크기 회전 파일을 압축. 최근 10분 안에 바뀐 파일은 다음 날로 미룸 |
| 적용 위치      | 웹 서버(`access/error/slow`)와 CLI(`cli`) 모두 동일 옵션 사용 |

### 예시 (운영 기본)

| 채널                 | 권장값 |
| -------------------- | ------ |
| `level`              | `INFO` |
| `access.max_size_mb` | `100`  |
| `access.max_backups` | `0`    |
| `access.max_age_days`| `760` (접속 기록 2년 + 여유) |
| `error.max_age_days` | `30`   |
| `slow.threshold_ms`  | `1000` |

로그 레벨 동작 요약:

| 레벨  | 동작                                                                      |
| ----- | ------------------------------------------------------------------------- |
| DEBUG | 기본 access 로그 + 요청 상세 로그(헤더/쿼리/경로 파라미터, 민감값 마스킹) |
| INFO  | 기본 access 로그 + 시스템 정보 로그                                       |
| WARN  | 경고/오류 중심 로그                                                       |
| ERROR | 오류 로그만 출력                                                          |

---

## 관련 문서

- [데이터스토어 가이드 (비SQL 스토어)](datastore-guide.md)
- [시작하기](getting-started.md)
- [타임존 목록 (IANA)](timezone-list.md)

## 다음 문서

- [엔티티 설정](../data/entity-config-guide.md)
- [인증](../security/auth-guide.md)
- [API 라우트](../api-routes/api-routes.md)
- [목록으로 돌아가기](../README.md)
