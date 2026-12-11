# 백업 및 복원 가이드

Entity Server는 데이터, 파일, 스키마를 통합 관리하는 내장 백업 시스템을 제공합니다.

## 개요

`backup.json` 하나로 **DB 백업(엔티티 스키마 + 데이터) + 파일 백업**을 일괄 관리합니다. 외부 도구(mysqldump, rsync 등)가 필요 없으며, 이미 구현된 Storage Backend(Local/S3/Azure/GCS/SFTP/Swift)를 백업 대상으로 재사용합니다.

백업은 크게 두 축입니다:

- **`database`** — DB 백업. 엔티티 정의(스키마 JSON)와 행 데이터(JSONL)를 **한 세션으로 함께** 백업합니다. `database.enabled` 하나로 둘 다 제어합니다.
- **`files`** — 업로드된 스토리지 파일 백업(백업 저장소로 복제).

> **행 데이터는 `raw-v2` 형식입니다.** 엔티티의 물리 표(`entity_data_*` · `entity_idx_*` · `entity_search_*`, 설정하면 `entity_history_*`)를 **저장된 모양 그대로**(암호문은 암호문으로, 소프트 삭제 행 포함) 내보내고, 복원은 표에 그대로 넣습니다. 그래서 **백업을 뜬 서버와 같은 `ENCRYPTION_KEY`** 가 있어야 복원한 데이터를 읽을 수 있습니다. 자세한 것은 [백업 파일 구조](#백업-파일-구조)와 [복원](#복원-restore) 절을 보세요.

```
┌────────────────────────────────────────────────────────┐
│  backup.json                                           │
│                                                        │
│  ┌──────────────────────────┐  ┌──────────┐           │
│  │ database                 │  │ files    │           │
│  │ 스키마(JSON)+데이터(JSONL) │  │ (실시간) │           │
│  └────────────┬─────────────┘  └────┬─────┘           │
│               └──────────┬──────────┘                  │
│                          ▼                             │
│              storage.json의 Backend                    │
│           (Local / S3 / Azure / GCS / SFTP)            │
└────────────────────────────────────────────────────────┘
```

### 왜 내장 백업인가?

| 항목               | 외부 백업 (mysqldump 등)         | 엔티티 서버 내장 백업                   |
| ------------------ | -------------------------------- | --------------------------------------- |
| 설정               | 외부 도구 + cron + 스크립트 별도 | `backup.json` 하나                      |
| DB 드라이버 호환   | 드라이버별 도구 필요             | SQL 드라이버 공통 (NoSQL 은 아직 지원하지 않음) |
| 암호화 데이터      | 덤프 파일 보호를 따로 해야 함    | 암호화 상태 그대로 백업 + 파일 암호화(선택) |
| 선택적 백업        | 테이블 단위 매핑 필요            | 엔티티 단위 include/exclude             |
| 파일 + 데이터 통합 | 별도 관리 필요                   | 단일 설정으로 통합                      |
| 대기 서버          | 스크립트로 분기                  | `SERVER_ROLE=standby` 는 백업을 돌리지 않음 |

---

## 설정

### 1. backup.json 생성

`configs/backup.json`:

```json
{
    "enabled": true,
    "storage": "local-backup",
    "prefix": "backups",

    "database": {
        "enabled": true,
        "schedule": "0 2 * * *",
        "db_group": ["default"],
        "keep_days": 7,
        "keep_count": 3,
        "records": {
            "entities": {
                "include": [],
                "exclude": [],
                "exclude_patterns": ["*_log"]
            },
            "include_history": false,
            "format": "jsonl",
            "compress": true,
            "encrypt_passphrase": "${BACKUP_ENCRYPT_KEY}",
            "batch_size": 500,
            "max_concurrent_entities": 3
        }
    },

    "files": {
        "enabled": true,
        "mode": "realtime",
        "max_retries": 3,
        "retry_interval_sec": 60
    },

    "notification": {
        "on_success": false,
        "on_failure": true,
        "channels": ["log"]
    }
}
```

> `configs/backup.json`이 없거나 `enabled: false`이면 백업 기능이 비활성화됩니다. 예시 파일은 `configs-example/backup.json`을 참고하세요.
>
> 별도의 `schema` 블록은 없습니다. 스키마(엔티티 JSON 정의) 백업은 `database.enabled: true`이면 매 세션마다 자동으로 함께 수행됩니다.

### 2. 설정 필드 상세

#### 최상위

| 필드      | 타입   | 기본값  | 설명                                            |
| --------- | ------ | ------- | ----------------------------------------------- |
| `enabled` | bool   | `false` | 전체 백업 활성화                                |
| `storage` | string | — (필수) | 백업 저장 대상 (`storage.json`의 storages 키)   |
| `prefix`  | string | `""`    | 백업 파일 저장 경로 접두어 (빈 값 허용)         |

> `storage`는 `storage.json`에 이미 구현된 Backend를 참조하므로 별도 클라우드 설정이 필요 없습니다. storage root 자체를 백업 전용 경로(예: `/mnt/backup`)로 지정한 경우 `prefix`를 비워 중복 디렉터리를 피할 수 있습니다.

#### database (DB 백업: 스키마 + 데이터)

| 필드                              | 타입     | 기본값        | 설명                                                        |
| --------------------------------- | -------- | ------------- | ----------------------------------------------------------- |
| `enabled`                         | bool     | `false`       | DB 백업 활성화 (스키마 + 데이터 함께)                       |
| `schedule`                        | string   | `"0 2 * * *"` | cron 식 (기본: 매일 02:00)                                  |
| `db_group`                        | string[] | `["default"]` | 백업 대상 DB 그룹 (`database.json` 키)                      |
| `keep_days`                       | int      | `7`           | 보존 일수 — 이보다 오래된 세션은 자동 삭제                  |
| `keep_count`                      | int      | `3`           | 나이와 무관하게 항상 보존할 최신 세션 수 (하한)             |
| `records.entities.include`        | string[] | `[]` (=전체)  | 포함할 엔티티 (빈 배열 = 전체)                              |
| `records.entities.exclude`        | string[] | `[]`          | 제외할 엔티티                                               |
| `records.entities.exclude_patterns` | string[] | `["*_log"]` | 와일드카드 제외 패턴. 비활성화하려면 `[]`로 명시            |
| `records.include_history`         | bool     | `false`       | 이력 표(`entity_history_*`)의 행도 함께 내보냅니다. `false` 로 뜬 백업에는 이력이 없습니다 |
| `records.format`                  | string   | `"jsonl"`     | 파일 꼴 (`jsonl`만 받음 — 다른 값이면 기동 오류). 줄 안의 내용은 `raw-v2` 입니다 |
| `records.compress`                | bool     | `false`       | gzip 압축                                                   |
| `records.encrypt_passphrase`      | string   | `""`          | 값이 있으면 데이터 파일을 이 암호로 암호화합니다(AES-256-GCM, 키는 PBKDF2-HMAC-SHA256). 비어 있으면 암호화하지 않고 서버가 WARN 로그를 남깁니다 |
| `records.batch_size`              | int      | `500`         | 레코드 조회 배치 크기                                       |
| `records.max_concurrent_entities` | int      | `3`           | 동시 백업 엔티티 수 (CPU 수를 넘지 않게 줄어듭니다)          |

> **백업 파일 암호화**: `encrypt_passphrase` 가 있으면 엔티티 데이터 파일(`*.jsonl` / `*.jsonl.gz`)을 (압축한 뒤) 암호화해 씁니다. 파일 이름은 그대로입니다. `manifest.json` 과 `schema/` 의 엔티티 정의 파일은 암호화하지 않습니다. 복원할 때는 같은 `encrypt_passphrase` 가 `backup.json` 에 있어야 하며, 암호화하지 않은 예전 백업 파일은 그대로 읽힙니다.
>
> 파일 암호화와 별개로, `raw-v2` 는 DB 에 저장된 모양 그대로라 data blob 과 encrypt 칸은 원래 암호문입니다. 다만 평문 인덱스 칸은 그대로 들어가므로 파일 암호화를 켜 두는 것을 권장합니다.

#### files (파일 백업)

| 필드                 | 타입   | 기본값       | 설명                                       |
| -------------------- | ------ | ------------ | ------------------------------------------ |
| `enabled`            | bool   | `false`      | 파일 백업 활성화                           |
| `mode`               | string | `"realtime"` | `realtime` 만 받습니다(다른 값이면 기동 오류). 생략 가능 |
| `max_retries`        | int    | `3`          | 최대 재시도 — **현재 워커는 이 값을 읽지 않고 3 으로 고정** |
| `retry_interval_sec` | int    | `60`         | 워커 주기(초) — **현재 워커는 이 값을 읽지 않고 60 으로 고정** |

> **파일 백업은 `backup.json`에서만 관리합니다.** 이전 `storage.json`의 `backup` 섹션은 사용하지 않습니다.

#### 스키마 백업 (별도 블록 없음)

별도의 `schema` 설정 블록은 **없습니다**. `database.enabled: true`이면 매 백업 세션마다 `entities/` 디렉터리의 엔티티 JSON 정의 파일이 자동으로 함께 저장되어, 복원 시 스키마까지 복구할 수 있습니다.

#### notification (알림)

| 필드         | 타입     | 기본값    | 설명                                              |
| ------------ | -------- | --------- | ------------------------------------------------- |
| `on_success` | bool     | `false`   | 백업 성공 시 알림                                 |
| `on_failure` | bool     | `false`   | 백업 실패 시 알림                                 |
| `channels`   | string[] | `["log"]` | `log`, `smtp`, `webhook`(**미구현** — 로그만 남김) |

### 3. 환경 변수

`storage`, `records.encrypt_passphrase` 값은 `${ENV_VAR}` 형식으로 환경 변수를 참조할 수 있습니다:

```dotenv
BACKUP_ENCRYPT_KEY=my-secret-passphrase-256bit
```

> `encrypt_passphrase` 를 잃으면 암호화한 백업 파일은 열 수 없습니다. `ENCRYPTION_KEY` 와 마찬가지로 서버 밖에 사본을 보관하세요.

---

## 백업 대상 설정 예시

최상위 `storage`는 `storage.json`의 storages를 참조합니다. 이미 구현된 6종의 Backend를 모두 사용할 수 있습니다.

### 로컬 → 로컬 백업

```json
// storage.json
{
    "storages": {
        "local-main": { "driver": "local", "root": "./uploads" },
        "local-backup": { "driver": "local", "root": "/mnt/backup/files" }
    }
}

// backup.json
{
    "storage": "local-backup",
    "prefix": "data-backups"
}
```

백업 결과:

- 파일 복제: `./uploads/...` → `/mnt/backup/files/...`
- 데이터 백업: `/mnt/backup/files/data-backups/2026-02-28T020000Z/...`

### 로컬 → S3 백업

```json
// storage.json
{
    "storages": {
        "local-main": { "driver": "local", "root": "./uploads" },
        "s3-backup": {
            "driver": "s3",
            "bucket": "my-backups",
            "region": "ap-northeast-2",
            "access_key": "${AWS_ACCESS_KEY}",
            "secret_key": "${AWS_SECRET_KEY}"
        }
    }
}

// backup.json
{
    "storage": "s3-backup",
    "prefix": "entity-server/backups"
}
```

백업 결과:

- 데이터: `s3://my-backups/entity-server/backups/2026-02-28T020000Z/...`
- 파일: `s3://my-backups/...` (원본 경로 구조 유지)

### 로컬 → Azure Blob 백업

```json
// storage.json
{
    "storages": {
        "azure-backup": {
            "driver": "azure",
            "container": "backups",
            "account_name": "${AZURE_ACCOUNT}",
            "account_key": "${AZURE_KEY}"
        }
    }
}

// backup.json
{
    "storage": "azure-backup",
    "prefix": "entity-server"
}
```

---

## 백업 파일 구조

각 백업 세션은 UTC 시작 시각으로 디렉터리가 생성됩니다:

```
{prefix}/
├── 2026-02-28T020000Z/                    ← 백업 세션 (최신)
│   ├── manifest.json                      ← 백업 메타데이터
│   ├── schema/                            ← 엔티티 JSON 정의 (entities/ 아래 경로 그대로)
│   │   ├── Employee.json
│   │   ├── Department.json
│   │   └── System/
│   │       └── backup_log.json
│   ├── default/                           ← DB 그룹명
│   │   ├── Employee.jsonl.gz              ← 엔티티별 백업 파일 (data · idx · search · history 행이 한 파일)
│   │   ├── Department.jsonl.gz
│   │   └── file_meta.jsonl.gz
│   └── analytics/                         ← 추가 DB 그룹 (있는 경우)
│       └── EventLog.jsonl.gz
└── 2026-02-27T020000Z/                    ← 이전 세션
    └── ...
```

### manifest.json

각 백업 세션에는 메타데이터 파일이 포함됩니다:

```json
{
    "version": "1.0",
    "server_version": "7.2.0",
    "started_at": "2026-02-28T02:00:00Z",
    "completed_at": "2026-02-28T02:03:45Z",
    "status": "completed",
    "db_groups": {
        "default": {
            "driver": "mysql",
            "entities": [
                {
                    "name": "Employee",
                    "record_count": 1523,
                    "history_count": 4210,
                    "format": "raw-v2",
                    "size_bytes": 2458624,
                    "checksum": "sha256:abc123..."
                }
            ],
            "total_records": 1568,
            "total_bytes": 2471424
        }
    },
    "settings": {
        "format": "raw-v2",
        "compressed": true,
        "encrypted": true,
        "include_history": true,
        "batch_size": 500
    },
    "session_id": "2026-02-28T020000Z",
    "total_records": 1568,
    "total_bytes": 2471424,
    "finished_at": "2026-02-28T02:03:45Z"
}
```

- `db_groups.<그룹>.entities[].format` — 그 엔티티 파일의 형식입니다. `raw-v2` 면 행 그대로, 없으면 예전 목록 형식입니다. 복원은 엔티티마다 이 값을 보고 방식을 고릅니다.
- `record_count` 는 원본 행 수입니다(data 표의 행 수, data 표가 없는 index-only 엔티티는 idx 표의 행 수). `history_count` 는 이력 행 수입니다(`include_history: true` 일 때).
- `settings.format` 은 세션의 모든 엔티티가 `raw-v2` 면 `raw-v2`, 아니면 설정의 형식 이름(`jsonl`)입니다.
- `settings.encrypted` 는 `encrypt_passphrase` 가 설정돼 있었는지입니다.
- 백업 때 실패한 엔티티는 `error` 가 붙고 세션 `status` 가 `partial` 이 됩니다. 그런 엔티티는 복원하지 않습니다(오류로 표시).

### JSONL 레코드 형식 (`raw-v2`)

한 줄이 표의 한 행입니다. `t` 는 표 종류, `r` 은 그 행의 칼럼 값입니다. 파일 안에서는 `data` → `idx` → `search` → `history` 순서로 나옵니다.

```jsonl
{"t":"data","r":{"seq":1,"license_seq":1,"data":{"$bin":"q83v..."},"created_time":"2026-01-15 09:00:00","updated_time":"2026-02-20 14:30:00","deleted_time":null}}
{"t":"idx","r":{"data_seq":1,"name":"홍길동","email_hash":"5e88...","deleted_time":null}}
{"t":"search","r":{"seq":10,"data_seq":1,"token_hash":"..."}}
{"t":"history","r":{"seq":7,"data_seq":1,"action":"UPDATE","data_snapshot":{"$bin":"..."}}}
```

(칼럼은 예시입니다 — 실제로는 그 표의 모든 칼럼이 들어갑니다.)

| `t`       | 표                      | 비고                                                 |
| --------- | ----------------------- | ---------------------------------------------------- |
| `data`    | `entity_data_<엔티티>`    | index-only 엔티티에는 없습니다                        |
| `idx`     | `entity_idx_<엔티티>`     |                                                      |
| `search`  | `entity_search_<엔티티>`  | 검색 칸이 없는 엔티티에는 없습니다                    |
| `history` | `entity_history_<엔티티>` | `include_history: true` 일 때만                       |

- 값은 **DB 에 저장된 그대로**입니다. data blob · encrypt 칸은 암호문, hash 칸은 해시값입니다. 그래서 복원하면 백업 시점의 DB 와 같아지고, **같은 `ENCRYPTION_KEY` 가 있어야** 읽을 수 있습니다.
- 소프트 삭제된 행도 `deleted_time` 이 찬 채로 그대로 들어갑니다.
- 바이너리 값(BLOB 등)과 UTF-8 이 아닌 바이트는 `{"$bin": "<base64>"}` 로 적습니다.
- 시각 칸은 **DB 연결 시간대의 벽시계 값**(`2006-01-02 15:04:05.999999`)으로 적습니다. 시간대 설정이 다른 서버로 복원하면 시각이 어긋납니다.
- 엔티티 하나의 표들은 **한 읽기 트랜잭션**(같은 스냅숏)에서 읽습니다 — 백업 중에 쓰기가 있어도 data 와 idx 가 어긋나지 않습니다. 엔티티끼리는 서로 다른 트랜잭션입니다.

#### 백업에 들어가지 않는 표

엔티티의 네 표만 내보냅니다. 아래는 백업에 **들어가지 않습니다**:

| 표                         | 내용                                   | 복원 뒤                                              |
| -------------------------- | -------------------------------------- | ---------------------------------------------------- |
| `entities`                 | 엔티티 이름 등록 표                     | 스키마 동기화가 다시 만듭니다                        |
| `entity_history_outbox`    | 아직 이력 표로 옮겨지지 않은 대기 이력  | 백업 시점에 대기 중이던 이력은 빠집니다              |
| `entity_maintenance_state` | 이력 정리 등의 상태                     | 다시 만들어집니다                                    |
| `entity_trash`             | 하드 삭제 보존 표                       | 보존 중이던 삭제 행은 되살릴 수 없습니다             |
| `entity_webhook_outbox`    | 보내기를 기다리는 웹훅                  | 대기 중이던 웹훅은 빠집니다                          |

`include`/`exclude`/`exclude_patterns` 로 뺀 엔티티(기본으로 `*_log`)와 `include_history: false` 일 때의 이력도 당연히 들어가지 않습니다.

#### 예전 형식의 백업

`raw-v2` 이전 백업(엔티티의 `format` 이 비어 있는 것)은 목록 API 의 결과를 한 줄에 한 레코드로 적은 것입니다. 인덱스 칸만 들어 있고 소프트 삭제 행 · 이력이 없으며 hash 칸은 해시값으로 들어 있어 **완전하게 되살릴 수 없습니다.** 복원 명령은 이런 백업도 계속 받지만(서비스 계층으로 한 건씩 저장), 새로 뜬 `raw-v2` 백업을 쓰세요. SQL 풀이 없는 설치에서만 지금도 이 형식으로 떨어집니다.

---

## 데이터 백업

### 자동 스케줄 백업

`schedule` 필드에 cron 식을 설정하면 자동으로 실행됩니다:

```json
{
    "database": {
        "schedule": "0 2 * * *"
    }
}
```

| cron 식        | 설명        |
| -------------- | ----------- |
| `0 2 * * *`    | 매일 02:00  |
| `0 */12 * * *` | 12시간마다  |
| `0 3 * * 0`    | 매주 일요일 |
| `0 2 1 * *`    | 매월 1일    |

### 엔티티 필터

특정 엔티티만 백업하거나 제외할 수 있습니다:

```json
// 특정 엔티티만 백업
{
    "database": {
        "records": {
            "entities": {
                "include": ["Employee", "Department", "Order"]
            }
        }
    }
}
```

```json
// 대용량 로그 엔티티 제외
{
    "database": {
        "records": {
            "entities": {
                "exclude": ["system_audit_log", "smtp_log"]
            }
        }
    }
}
```

> `include`가 빈 배열이면 **전체 엔티티**가 백업 대상입니다.
>
> `exclude_patterns`를 지정하지 않으면(null) 기본값 `["*_log"]`가 적용되어 `*_log` 엔티티가 자동 제외됩니다. 로그 엔티티도 백업하려면 `"exclude_patterns": []`로 명시하세요.

### 수동 백업 (Admin API)

```bash
# 즉시 백업 실행 (인증 헤더는 생략 — 관리 API 인증이 필요합니다)
curl -X POST http://localhost:47200/v1/admin/backup/run \
  -H "Content-Type: application/json"

# 응답 — 백업이 끝난 뒤에 돌아옵니다(요청이 백업이 끝날 때까지 기다립니다)
{
    "ok": true,
    "data": {
        "session_id": "2026-02-28T143000Z",
        "status": "completed"
    }
}
```

> 이미 백업이 돌고 있으면 새로 시작하지 않고 직전에 끝난 세션의 `session_id` · `status` 를 돌려줍니다.

### 백업 상태 확인

```bash
# 마지막으로 데이터 백업을 마친 세션 — 이 서버가 뜬 뒤 백업이 한 번도 없었으면 {"status": "idle"}
curl -X POST http://localhost:47200/v1/admin/backup/status
```

세션 목록은 `backup_log` 엔티티를 조회하거나 `entity-cli backup-list` 로 봅니다. `POST /v1/admin/backup/list` 는 목록을 주지 않고 `backup_log` 를 쓰라는 안내 메시지만 돌려줍니다.

### 정합성 보장

엔티티 하나의 표들(data · idx · search · history)을 **한 읽기 전용 트랜잭션**(`REPEATABLE READ`)에서 읽습니다. 그 엔티티 안에서는 백업 중 쓰기가 있어도 data 와 idx 가 같은 시점입니다. 격리 수준 · 읽기 전용을 받지 않는 드라이버(SQLite 등)는 기본 트랜잭션으로 읽습니다.

- **엔티티끼리는 같은 시점이 아닙니다.** 엔티티마다 트랜잭션을 따로 열므로, 백업 중에 바뀐 다른 엔티티 참조는 시점이 조금 다를 수 있습니다.
- 한 행이라도 적지 못하면 그 엔티티는 건너뛰지 않고 **실패**로 남습니다(세션 `partial`). 저장소 쓰기가 실패해도 백업이 멈춰 서지 않고 그 엔티티만 실패합니다.
- NoSQL 저장소는 아직 지원하지 않습니다.

---

## 파일 백업

`files.enabled: true` 이면 업로드된 파일의 `file_meta.backup_status` 가 `pending` 으로 기록되고, 백업 워커가 주기적으로(60초, 한 번에 50건) `pending` 파일을 기본 저장소에서 백업 저장소(최상위 `storage`)로 같은 경로에 복사한 뒤 존재를 확인하고 `synced` 로 바꿉니다.

```json
{
    "files": {
        "enabled": true,
        "mode": "realtime",
        "max_retries": 3,
        "retry_interval_sec": 60
    }
}
```

### 파일 백업 상태 추적

`file_meta` 엔티티의 `backup_status` 필드로 개별 파일의 백업 상태를 추적합니다:

| backup_status | 설명                    |
| ------------- | ----------------------- |
| `none`        | 파일 백업이 꺼져 있을 때 올린 파일 |
| `pending`     | 업로드 직후, 백업 대기  |
| `synced`      | 백업 대상으로 복제 완료 |
| `failed`      | 복제 실패               |
| `skipped`     | 등록 저장소(외부 저장소)에 올린 파일, 또는 실패가 최대 횟수(3)에 이른 파일 |

> **알려진 제한 (코드 확인 2026-11-11)**
>
> - 워커는 `pending` 만 찾습니다. 한 번 `failed` 가 된 파일은 다시 시도되지 않습니다 — `backup_status` 를 `pending` 으로 되돌려야 다시 복제합니다.
> - 서버 기동 순서상 파일 백업 워커가 백업 저장소가 지정되기 전에 시작 여부를 판단합니다(`cmd/setup_web.go` 에서 `startStorageWorkers` 가 `setupBackupScheduler` 보다 먼저). 이 경우 파일은 `pending` 으로 기록되지만 복제가 돌지 않습니다. `file_meta` 에 `pending` 이 계속 쌓이는지 확인하세요.
> - 대기 서버(`SERVER_ROLE=standby`)에서는 파일 백업 워커와 DB 백업이 모두 꺼집니다.

```bash
# 백업 실패한 파일 조회
curl http://localhost:47200/v1/entity/file_meta/list?backup_status=failed
```

---

## 스키마 백업

스키마 백업은 별도 설정 없이 **`database.enabled: true`이면 매 백업 세션마다 자동으로** `entities/` 디렉터리의 JSON 정의 파일을 함께 저장합니다.

- 세션 폴더의 `schema/` 아래에 `entities/` 의 경로 그대로 저장됩니다(암호화 · 압축하지 않음)
- `examples/` 하위 디렉터리는 제외
- 데이터 백업과 항상 한 세션으로 묶여 수행됩니다 (스키마만 따로 백업하는 옵션은 없음)
- 되돌리는 명령은 `entity-cli restore-schema --session=<ID> [--target-dir=./entities]` 입니다.

> **알려진 제한 (코드 확인 2026-11-11)**: `manifest.json` 은 스키마 백업보다 먼저 쓰여 `schema` 항목(파일 목록)이 들어가지 않습니다. `restore-schema` 는 manifest 의 파일 목록을 읽으므로 `no schema files in backup session` 으로 끝나고, 보존 정책이 세션을 지울 때도 `schema/` 파일이 남습니다. 그때까지는 백업 저장소의 `<prefix>/<세션>/schema/` 폴더를 `entities/` 로 직접 복사해 되돌리세요.

---

## 보존 정책 (Retention)

오래된 백업 세션은 매 백업 후 자동으로 정리됩니다:

```json
{
    "database": {
        "keep_days": 7,
        "keep_count": 3
    }
}
```

기본 정책은 **시간 기준**이고, 여기에 **개수 하한**이 추가로 적용됩니다:

- `keep_days` (기본: 7): 이보다 **오래된** 세션만 삭제 대상입니다. `keep_days` 이내 세션은 모두 보존됩니다. 방금 만든 세션은 나이가 0에 가까워 항상 보존됩니다.
- `keep_count` (기본: 3): **나이와 무관하게 항상 보존할 최신 세션 개수(하한)**입니다. 시계 오류나 설정 실수로 전체 세션이 삭제 대상이 되더라도 최신 N개는 절대 삭제하지 않습니다.
- 즉, `keep_days`를 초과한 세션이라도 최신 `keep_count` 개 안에 들면 보존됩니다. `keep_count`는 "이 개수만 남기고 지운다"가 아니라 안전 하한입니다.
- 세션 ID(타임스탬프)를 파싱할 수 없는 세션은 안전을 위해 삭제하지 않습니다.
- 세션 삭제 시 manifest 에 적힌 데이터 파일(JSONL)과 manifest 를 지웁니다. manifest 를 읽지 못하는 세션은 지우지 않습니다.
- 정리 대상은 `backup_log` 의 최근 100개 세션 가운데 백업 저장소에 `manifest.json` 이 있는 것입니다.

```bash
# 특정 세션 수동 삭제 (보존 정책과 무관하게 즉시 삭제됨 — 주의)
curl -X POST http://localhost:47200/v1/admin/backup/delete \
  -H "Content-Type: application/json" \
  -d '{"session_id": "2026-02-20T020000Z"}'
```

---

## 복원 (Restore)

### Admin API 복원 — 미구현

`POST /v1/admin/backup/restore` 엔드포인트는 존재하지만 **아직 구현되지 않은 스텁**입니다. 호출하면 `restore is not yet implemented via admin API — use entity-cli restore` 메시지를 반환할 뿐 실제 복원은 수행하지 않습니다. 복원은 아래 **entity-cli**를 사용하세요.

### 복원 모드

`raw-v2` 백업은 표에 행을 그대로 넣습니다(서비스 계층 · 훅 · 검증을 거치지 않습니다). "이미 있는 행" 은 원본 행의 번호(`seq`)로 판단합니다.

| 모드              | 동작                                                                                   | 사용 시나리오             |
| ----------------- | -------------------------------------------------------------------------------------- | ------------------------- |
| `merge` (기본)    | 같은 번호의 행이 이미 있으면 그 행과 딸린 행(idx · 검색 · 이력)을 건너뛰고, 없는 행만 넣음 | 지워진 데이터만 보충      |
| `overwrite`       | 같은 번호의 행이 있으면 그 행과 딸린 행을 지우고 백업의 것으로 바꿈. 없으면 넣음. 백업에 없는 행은 그대로 | 특정 행을 백업 시점 값으로 되돌림 |
| `clean`           | 엔티티의 표를 비운 뒤 백업의 행을 넣음. 번호까지 백업과 같아짐                          | 완전한 시점 복원          |

- **엔티티 하나가 한 트랜잭션입니다.** 한 줄이라도 넣지 못하면 그 엔티티는 통째로 되돌려지고(반만 복원된 상태로 남지 않음) 다음 엔티티로 넘어갑니다.
- **실패한 엔티티가 하나라도 있으면 종료 코드가 1** 입니다(`❌ N entities had errors — the restore is incomplete.`). 스크립트에서 종료 코드를 확인하세요.
- `merge` · `overwrite` 로 넣는 **검색 토큰 · 이력 행은 제 번호(`seq`)를 새로 받습니다**(살아 있는 DB 에서 그 번호를 다른 행이 쓰고 있을 수 있기 때문). `clean` 은 번호까지 같습니다.
- `clean` 은 **백업에 이력이 들어 있을 때만**(`include_history: true` 로 뜬 백업) 이력 표를 비웁니다. 이력 없는 백업으로 되돌리면서 지금의 이력까지 지우지 않습니다. `overwrite` 도 같은 조건에서만 그 행의 이력을 바꿉니다.
- MySQL/MariaDB 에서는 **복원 연결에서만** 외래 키 검사를 끕니다(다른 엔티티를 가리키는 행이 그 엔티티보다 먼저 들어올 수 있어서). PostgreSQL 은 복원 뒤 시퀀스를 넣은 번호에 맞춥니다.
- **표가 먼저 있어야 합니다.** 복원은 표를 만들지 않습니다. 완전히 빈 DB 라면 먼저 엔티티 정의(`entities/`)를 두고 서버를 한 번 띄우는 등 스키마 동기화로 표를 만든 뒤 복원하세요. 백업에 행이 있는데 표가 없으면 그 엔티티는 오류입니다(행이 0인 엔티티는 그냥 지나갑니다).
- 백업에는 있는데 지금 표에는 없는 칼럼의 값은 버리고 경고를 남깁니다. 지금 설정에서 이력 · 검색을 쓰지 않는 엔티티의 이력 · 검색 행은 건너뜁니다.
- `--dry-run` 은 아무것도 바꾸지 않고 엔티티별 원본 행 수만 셉니다.

> **주의**: `clean` 모드는 기존 데이터를 삭제합니다. `--dry-run`으로 먼저 확인하세요. (clean 모드 실제 실행 시 `RESTORE` 타이핑 확인 프롬프트가 표시됩니다)

### 복원 전에 확인할 것

1. **같은 `ENCRYPTION_KEY`** — `raw-v2` 는 암호문을 그대로 옮깁니다. 백업을 뜬 서버와 키가 다르면 복원은 되지만 데이터를 읽을 수 없습니다. 마스터 키를 교체(`entity-cli rotate-key`)했다면 **교체 전에 뜬 백업은 옛 키로만 읽힙니다** — 교체 직후 새 백업을 뜨고, 옛 백업을 두는 동안은 옛 키도 보관하세요.
2. **같은 `encrypt_passphrase`** — 파일 암호화를 켜고 뜬 백업은 `backup.json` 에 같은 암호가 있어야 열립니다.
3. **같은 시간대 설정** — 시각 칸은 DB 연결 시간대의 벽시계 값으로 들어 있습니다.
4. **서버를 내린 상태** — CLI 가 DB 에 직접 씁니다. 캐시를 쓰는 설치는 복원 뒤 캐시를 비우세요.
5. **백업에 없는 것** — [백업에 들어가지 않는 표](#백업에-들어가지-않는-표) 참고. 업로드 파일 자체는 DB 백업이 아니라 파일 백업(또는 스토리지) 쪽입니다.

### CLI 복원 (entity-cli)

서버가 중단된 상태에서 CLI로 직접 복원합니다. CLI는 별도 `--config` 플래그 없이 실행 파일 위치 기준 `../configs`를 자동으로 사용하므로 **`bin/` 디렉터리의 바이너리를 실행**해야 합니다. `configs/backup.json` 이 `enabled: true` 여야 CLI 가 백업 저장소를 찾습니다.

```bash
# 백업 세션 목록 조회 (backup_log 엔티티에서 읽음)
entity-cli backup-list
entity-cli backup-list --limit=5

# 특정 세션 정보 확인 (manifest)
entity-cli backup-info --session=2026-02-28T020000Z

# dry-run (실제 변경 없이 건수 확인)
entity-cli restore --session=2026-02-28T020000Z --dry-run

# 전체 복원 (clean 모드 — 'RESTORE' 입력 확인 프롬프트가 뜸)
entity-cli restore --session=2026-02-28T020000Z --mode=clean

# 특정 엔티티만 복원
entity-cli restore --session=2026-02-28T020000Z \
    --entities=Employee,Department --mode=merge

# DB 그룹 지정 (기본: default)
entity-cli restore --session=2026-02-28T020000Z --db-group=analytics

# 스키마만 복원 (엔티티 JSON 정의 파일)
entity-cli restore-schema --session=2026-02-28T020000Z
```

| 플래그       | 기본값    | 설명                                         |
| ------------ | --------- | -------------------------------------------- |
| `--session`  | — (필수)  | 복원할 세션 ID                               |
| `--mode`     | `merge`   | `merge` · `overwrite` · `clean`              |
| `--entities` | (전체)    | 쉼표로 구분한 엔티티 이름                    |
| `--db-group` | `default` | 복원할 DB 그룹(세션의 manifest 에 있어야 함) |
| `--dry-run`  | `false`   | 바꾸지 않고 건수만 확인                      |

복원 한 번의 제한 시간은 30분입니다.

### 다른 DB 로 복원

`raw-v2` 는 표의 행을 칼럼 이름 그대로 넣으므로, **복원 대상의 표 구조가 백업한 쪽과 같아야** 합니다(같은 엔티티 정의로 스키마 동기화한 DB). 같은 엔진 · 같은 `ENCRYPTION_KEY` · 같은 시간대의 다른 서버로 옮기는 용도에 맞습니다. 다른 DB 엔진으로 옮기는 것은 확인되지 않았습니다.

---

## 멀티 인스턴스 운영

**인스턴스 사이의 백업 잠금은 없습니다.** 같은 `backup.json` 을 켠 인스턴스가 여럿이면 저마다 같은 시각에 백업을 돌려, 같은 세션 폴더(세션 ID 는 초 단위 UTC 시각)에 겹쳐 쓸 수 있습니다. 한 인스턴스 안에서만 "이미 돌고 있으면 새로 시작하지 않는다" 가 지켜집니다.

| 구성                 | 방법                                                                 |
| -------------------- | -------------------------------------------------------------------- |
| 여러 인스턴스        | **한 인스턴스에서만** `backup.json` 의 `enabled` 를 `true` 로 둡니다 |
| primary + standby    | 대기 서버는 `SERVER_ROLE=standby` 로 띄웁니다 — 백업 스케줄러 · 파일 백업 워커가 켜지지 않고 관리 백업 API 도 등록되지 않습니다 |

`backup_log` 는 백업이 끝난 뒤에 한 줄 기록됩니다(`exec_instance` 에 호스트 이름).

---

## 성능 가이드라인

| 데이터 규모   | 예상 소요 시간  | 권장 설정                                   |
| ------------- | --------------- | ------------------------------------------- |
| < 10만 레코드 | 수 초 ~ 수십 초 | 기본값 (`batch=500`, `concurrent=3`)        |
| 10만 ~ 100만  | 수 분           | `batch=1000`, `concurrent=5`                |
| 100만+        | 수십 분         | `batch=2000`, `concurrent=1`, 저부하 시간대 |

### 운영 권장 사항

1. **스케줄 시간대**: 서비스 부하가 낮은 새벽 시간대 권장 (기본: 02:00)
2. **대용량 엔티티 제외**: 로그성 엔티티는 기본으로 `*_log` 패턴이 빠집니다. 그 밖의 큰 엔티티는 `exclude`에 추가
3. **압축 활성화**: `compress: true` 설정으로 저장 공간 절약 (암호문 칸은 잘 줄지 않습니다)
4. **암호화**: `encrypt_passphrase` 를 설정해 데이터 파일을 암호화하세요. data blob · encrypt 칸은 원래 암호문이지만 인덱스 칸은 평문으로 들어갑니다
5. **알림**: `on_failure: true`로 실패 시 즉시 인지
6. **키 교체 뒤**: `entity-cli rotate-key` 로 마스터 키를 바꿨으면 바로 새 백업을 뜹니다(교체 전 백업은 옛 키로만 읽힘)
7. **복원 연습**: 빈 DB 에 스키마 동기화 → `restore --mode=clean` 을 한 번 해 보고 종료 코드가 0 인지 확인

---

## Admin API 요약

| 엔드포인트                      | 설명           |
| ------------------------------- | -------------- |
| `POST /v1/admin/backup/run`     | 즉시 백업 실행 (끝날 때까지 기다린 뒤 응답) |
| `POST /v1/admin/backup/status`  | 마지막으로 마친 세션. 없으면 `idle` |
| `POST /v1/admin/backup/list`    | 목록을 주지 않음 — `backup_log` 엔티티를 쓰라는 안내만 |
| `POST /v1/admin/backup/restore` | **미구현 (스텁)** — `entity-cli restore` 사용 |
| `POST /v1/admin/backup/delete`  | 백업 세션 삭제 (보존 정책 무관, 즉시 삭제) |

RBAC 권한: `admin:backup`

이 라우트들은 `backup.json` 이 `enabled: true` 이고 대기 서버가 아닐 때만 등록됩니다(아니면 404).

---

## 시스템 엔티티

| 엔티티       | 위치                      | 역할                |
| ------------ | ------------------------- | ------------------- |
| `backup_log` | `entities/System/`        | 백업 작업 이력 기록 |

### backup_log 주요 필드

| 필드            | 타입     | 설명                                   |
| --------------- | -------- | -------------------------------------- |
| `status`        | enum     | running / completed / partial / failed |
| `backup_type`   | enum     | data / file / full (DB 백업 세션은 `data` 로 기록) |
| `session_id`    | string   | 백업 세션 ID (타임스탬프)              |
| `started_time`  | datetime | 시작 시각                              |
| `finished_time` | datetime | 완료 시각                              |
| `entity_count`  | int      | 백업된 엔티티 수                       |
| `total_records` | int      | 총 레코드 수                           |
| `total_bytes`   | int      | 총 바이트                              |
| `error_count`   | int      | 에러 수                                |
| `error_message` | text     | 에러 상세                              |
| `db_groups`     | string   | 백업된 DB 그룹 목록 (JSON)             |
| `exec_instance` | string   | 실행 서버 호스트 이름                  |
| `manifest_path` | string   | manifest.json 경로                     |

---

## 빠른 시작 예시

### 최소 설정 (로컬 백업)

```json
// configs/backup.json
{
    "enabled": true,
    "storage": "local-backup",
    "prefix": "backups",
    "database": {
        "enabled": true,
        "schedule": "0 2 * * *"
    }
}
```

```json
// storage.json에 local-backup 추가
{
    "storages": {
        "local-main": { "driver": "local", "root": "./uploads" },
        "local-backup": { "driver": "local", "root": "/mnt/backup" }
    }
}
```

이것만으로 매일 02:00에 전체 엔티티 데이터 + 스키마가 `/mnt/backup/backups/`에 JSONL로 백업됩니다. (`*_log` 엔티티는 기본 제외, 이력은 기본 제외, 보존 기본값: `keep_days: 7`, `keep_count: 3`. `encrypt_passphrase` 가 없으면 암호화하지 않는다는 경고가 로그에 남습니다)

### S3 백업 + 이력 + 압축 + 암호화 + 알림

```json
// configs/backup.json
{
    "enabled": true,
    "storage": "s3-backup",
    "prefix": "prod/backups",
    "database": {
        "enabled": true,
        "schedule": "0 2 * * *",
        "keep_days": 60,
        "keep_count": 14,
        "records": {
            "entities": {
                "exclude": ["smtp_log"]
            },
            "include_history": true,
            "compress": true,
            "encrypt_passphrase": "${BACKUP_ENCRYPT_KEY}"
        }
    },
    "files": {
        "enabled": true
    },
    "notification": {
        "on_failure": true,
        "channels": ["log", "smtp"]
    }
}
```

---

## 알림 (Notification)

### 알림 채널

| 채널      | 설명                      | 필요 조건                  |
| --------- | ------------------------- | -------------------------- |
| `log`     | 서버 로그 출력            | 없음 (항상 사용 가능)      |
| `smtp`    | 이메일 알림 발송          | `configs/smtp.json` 활성화 |
| `webhook` | **미구현** — 지정해도 실제 알림 없이 로그만 남습니다 (향후 Hook 시스템 연동 예정) | — |

### SMTP 알림 설정

`smtp.json`이 활성화되어 있으면 백업 성공/실패 시 이메일 알림을 받을 수 있습니다.

```json
// configs/backup.json
{
    "notification": {
        "on_success": false,
        "on_failure": true,
        "channels": ["log", "smtp"]
    }
}
```

- `on_failure: true` + `smtp` 채널: 백업 실패 시 관리자 이메일로 알림
- `on_success: true` + `smtp` 채널: 백업 성공 시에도 이메일 알림 (선택)
- 수신자: `server.json`의 `default_email_domain`(또는 `DEFAULT_EMAIL_DOMAIN` 환경변수) 기반 `admin@{domain}` 주소. 비어 있으면 보내지 않고 오류 로그를 남깁니다
- 템플릿: 메일 템플릿 폴더의 `backup/backup_completed` · `backup/backup_partial` · `backup/backup_failed`
- `on_success` 는 세션이 `completed` 일 때, `on_failure` 는 `partial` · `failed` 일 때 적용됩니다
- SMTP 서비스가 비활성화 상태면 `smtp` 채널은 자동 스킵됩니다

---

## 로그

| 이벤트         | 레벨    | 메시지 예시                                                                  |
| -------------- | ------- | ---------------------------------------------------------------------------- |
| 백업 시작      | `INFO`  | `[backup] data backup started: session=2026-02-28T020000Z, db_groups=[default]` |
| 엔티티 완료    | `INFO`  | `[backup] entity exported: Employee (1523 records, 4210 history, 2.3MB)`     |
| 스키마 백업    | `INFO`  | `[backup] schema exported: 12 entity definitions`                            |
| 세션 완료      | `INFO`  | `[backup] data backup completed: session=..., records=4523, bytes=13107200, elapsed=3.2s` |
| retention 정리 | `INFO`  | `[backup] retention cleanup: removed 2 sessions (older than 7 days)`         |
| 암호 없음      | `WARN`  | `[backup] encrypt_passphrase is empty — backup data files are written WITHOUT encryption` |
| 백업 실패      | `ERROR` | `[backup] entity export failed: Employee: context deadline exceeded`         |
| 복원 (CLI)     | `INFO`  | `[backup] restored Employee (raw): inserted=1523 updated=0 skipped=0`        |

---

## 관련 문서

- [파일 스토리지 가이드](storage-guide.md)
- [SMTP 이메일 발송 가이드](../notification/smtp-guide.md)

## 다음 문서

- [스크립트](../operations/scripts-guide.md)
- [상업 정책](../operations/commercial-policy.md)
- [API 라우트](../api-routes/api-routes.md)
- [목록으로 돌아가기](../README.md)
