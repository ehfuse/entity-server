# 관리자 라우트

`/v1/admin` 엔드포인트 상세 가이드입니다.

> ⚠️ **경고**: 관리자 API는 데이터 삭제, 시스템 초기화 등 위험한 작업을 수행합니다. 최소 권한 원칙과 RBAC 정책으로 보호하세요.

- 공통 인증 헤더 및 에러 응답 형식은 [API 라우트](api-routes.md)를 참조하세요.
- `/v1/admin/*` 는 서명 요구 경로입니다 — API Key 로 부를 때는 항상 HMAC 서명이 있어야 하고, 사용자 토큰(JWT)으로 부를 때는 그 역할에 아래 [권한](#admin-permissions)이 있어야 합니다.
- 사용자 토큰으로 부르면 일부 API 는 그 토큰의 라이선스로 범위가 묶이거나 거부됩니다(설정 관리 · 계정 · 라이선스 · 삭제 보존함 — 각 절 참고). 서명된 API Key 는 설치 전체를 다룹니다.
- 경로는 대소문자를 구분합니다. 관리자 라우트 응답은 패킷 암호화를 거치지 않는 plain JSON 입니다.

<a id="summary"></a>

## 목록

### 엔티티 관리

| No. | 항목                                        | 메서드     | 경로                            |
| --- | ------------------------------------------- | ---------- | ------------------------------- |
| 1   | [엔티티 목록 조회](#admin-entities)         | `POST/GET` | `/v1/admin/entities`            |
| 1-1 | [ERD 스키마 조회](#admin-erd-schema)        | `GET`      | `/v1/admin/erd/schema`          |
| 2   | [통계 조회](#admin-stats)                   | `POST/GET` | `/v1/admin/:entity/stats`       |
| 3   | [인덱스 재구축](#admin-rebuild-index)       | `POST`     | `/v1/admin/:entity/reindex`     |
| 3-1 | [스키마 동기화](#admin-sync-schema)         | `POST`     | `/v1/admin/:entity/sync-schema` |
| 4   | [엔티티 초기화 (Reset)](#admin-reset)       | `POST`     | `/v1/admin/:entity/reset`       |
| 5   | [엔티티 비우기 (Truncate)](#admin-truncate) | `POST`     | `/v1/admin/:entity/truncate`    |
| 6   | [엔티티 삭제 (Drop)](#admin-drop)           | `POST`     | `/v1/admin/:entity/drop`        |
| 7   | [시스템 전체 초기화](#admin-reset-all)      | `POST`     | `/v1/admin/reset-all`           |

### 엔티티 설정

| No. | 항목                                                 | 메서드 | 경로                                                            |
| --- | ---------------------------------------------------- | ------ | --------------------------------------------------------------- |
| 8   | [엔티티 설정 조회](#admin-get-entity-config)         | `GET`  | `/v1/admin/:entity/config`                                      |
| 9   | [엔티티 설정 저장](#admin-update-entity-config)      | `PUT`  | `/v1/admin/:entity/config`                                      |
| 9-1 | [엔티티 설정 검증](#admin-validate-entity-config)    | `POST` | `/v1/admin/entity/validate`<br>`/v1/admin/:entity/validate`     |
| 9-2 | [엔티티 설정 정규화](#admin-normalize-entity-config) | `POST` | `/v1/admin/entity/normalize`<br>`/v1/admin/:entity/normalize`   |
| 9-3 | [엔티티 추가](#admin-create-entity-config)           | `POST` | `/v1/admin/:entity/create`                                      |
| 9-4 | [엔티티 배치 ensure](#admin-batch-ensure)            | `POST` | `/v1/admin/entities/batch-ensure`                               |

### 설정 관리

| No. | 항목                                        | 메서드  | 경로                        |
| --- | ------------------------------------------- | ------- | --------------------------- |
| 10  | [전체 설정 조회](#admin-configs-list)       | `GET`   | `/v1/admin/configs`         |
| 11  | [도메인별 설정 조회](#admin-configs-get)    | `GET`   | `/v1/admin/configs/:domain` |
| 12  | [도메인별 설정 수정](#admin-configs-update) | `PATCH` | `/v1/admin/configs/:domain` |

### 역할 관리

| No. | 항목                                | 메서드   | 경로                   |
| --- | ----------------------------------- | -------- | ---------------------- |
| 13  | [역할 목록 조회](#admin-roles-list) | `GET`    | `/v1/admin/roles`      |
| 14  | [역할 단건 조회](#admin-roles-get)  | `GET`    | `/v1/admin/roles/:seq` |
| 15  | [역할 생성](#admin-roles-create)    | `POST`   | `/v1/admin/roles`      |
| 16  | [역할 수정](#admin-roles-update)    | `PATCH`  | `/v1/admin/roles/:seq` |
| 17  | [역할 삭제](#admin-roles-delete)    | `DELETE` | `/v1/admin/roles/:seq` |

### API 키 관리

| No. | 항목                                              | 메서드   | 경로                                        |
| --- | ------------------------------------------------- | -------- | ------------------------------------------- |
| 18  | [API 키 목록 조회](#admin-apikeys-list)           | `GET`    | `/v1/admin/api-keys`                        |
| 19  | [API 키 단건 조회](#admin-apikeys-get)            | `GET`    | `/v1/admin/api-keys/:seq`                   |
| 20  | [API 키 생성](#admin-apikeys-create)              | `POST`   | `/v1/admin/api-keys`                        |
| 21  | [API 키 수정](#admin-apikeys-update)              | `PATCH`  | `/v1/admin/api-keys/:seq`                   |
| 22  | [API 키 삭제](#admin-apikeys-delete)              | `DELETE` | `/v1/admin/api-keys/:seq`                   |
| 23  | [API 키 시크릿 재생성](#admin-apikeys-regenerate) | `POST`   | `/v1/admin/api-keys/:seq/regenerate-secret` |

### 계정 관리

| No. | 항목                                   | 메서드   | 경로                      |
| --- | -------------------------------------- | -------- | ------------------------- |
| 24  | [계정 목록 조회](#admin-accounts-list) | `GET`    | `/v1/admin/accounts`      |
| 25  | [계정 단건 조회](#admin-accounts-get)  | `GET`    | `/v1/admin/accounts/:seq` |
| 26  | [계정 생성](#admin-accounts-create)    | `POST`   | `/v1/admin/accounts`      |
| 27  | [계정 수정](#admin-accounts-update)    | `PATCH`  | `/v1/admin/accounts/:seq` |
| 28  | [계정 삭제](#admin-accounts-delete)    | `DELETE` | `/v1/admin/accounts/:seq` |

### 라이선스 관리

| No. | 항목                                       | 메서드   | 경로                      |
| --- | ------------------------------------------ | -------- | ------------------------- |
| 29  | [라이선스 목록 조회](#admin-licenses-list) | `GET`    | `/v1/admin/licenses`      |
| 30  | [라이선스 단건 조회](#admin-licenses-get)  | `GET`    | `/v1/admin/licenses/:seq` |
| 31  | [라이선스 생성](#admin-licenses-create)    | `POST`   | `/v1/admin/licenses`      |
| 32  | [라이선스 수정](#admin-licenses-update)    | `PATCH`  | `/v1/admin/licenses/:seq` |
| 33  | [라이선스 삭제](#admin-licenses-delete)    | `DELETE` | `/v1/admin/licenses/:seq` |

### 삭제 보존함 (하드 삭제 보존 표)

| No. | 항목                                        | 메서드 | 경로                           |
| --- | ------------------------------------------- | ------ | ------------------------------ |
| 39  | [보존 행 목록 조회](#admin-trash-list)      | `GET`  | `/v1/admin/trash`              |
| 40  | [보존 행 복구](#admin-trash-restore)        | `POST` | `/v1/admin/trash/:seq/restore` |
| 41  | [기간 지난 보존 행 파기](#admin-trash-purge) | `POST` | `/v1/admin/trash/purge`        |

### 백업 관리 (backup.json 활성화 시)

| No. | 항목                                   | 메서드 | 경로                       |
| --- | -------------------------------------- | ------ | -------------------------- |
| 34  | [백업 즉시 실행](#admin-backup-run)    | `POST` | `/v1/admin/backup/run`     |
| 35  | [백업 상태 조회](#admin-backup-status) | `POST` | `/v1/admin/backup/status`  |
| 36  | [백업 목록 조회](#admin-backup-list)   | `POST` | `/v1/admin/backup/list`    |
| 37  | [백업 복원](#admin-backup-restore)     | `POST` | `/v1/admin/backup/restore` |
| 38  | [백업 세션 삭제](#admin-backup-delete) | `POST` | `/v1/admin/backup/delete`  |

---

<a id="admin-permissions"></a>

## 권한

RBAC(`enable_rbac`)가 켜져 있으면 경로마다 아래 권한이 필요합니다.

| 경로                                                              | 필요한 권한                         |
| ----------------------------------------------------------------- | ----------------------------------- |
| `/v1/admin/entities`                                              | `admin:entities`                    |
| `/v1/admin/entities/batch-ensure`                                 | `admin:ensure`                      |
| `/v1/admin/erd/schema`                                            | `admin:erd`                         |
| `/v1/admin/:entity/<동작>` (`stats` · `reindex` · `sync-schema` · `reset` · `truncate` · `drop` · `config` · `create` · `validate` · `normalize`) | `admin:<동작>` (예: `admin:reindex`, `admin:config`) |
| `/v1/admin/entity/validate` · `/v1/admin/entity/normalize`        | `admin:validate` · `admin:normalize` |
| `/v1/admin/reset-all`                                             | `admin:reset-all`                   |
| `/v1/admin/configs[/:domain]`                                     | `admin:configs` (+ 서명된 API Key 만) |
| `/v1/admin/roles[/:seq]`                                          | `admin:roles`                       |
| `/v1/admin/api-keys[/:seq[/regenerate-secret]]`                   | `admin:api-keys`                    |
| `/v1/admin/accounts[/:seq]`                                       | `admin:accounts`                    |
| `/v1/admin/licenses[/:seq]`                                       | `admin:licenses`                    |
| `/v1/admin/trash[/...]`                                           | `admin:trash`                       |
| `/v1/admin/backup/*`                                              | `admin:backup`                      |

- `batch-ensure` 는 엔티티 설정(훅 포함)을 등록하므로 조회 권한 `admin:entities` 와 따로입니다. `/v1/admin/entities/<그 밖의 것>` 은 어떤 역할에도 허용하지 않습니다.
- **이름이 관리 경로와 같은 엔티티**(`entities` · `roles` · `api-keys` · `accounts` · `licenses` · `configs` · `backup` · `erd` · `trash` · `reset-all`)는 `/v1/admin/:entity/<동작>` 으로 다룰 수 없습니다(403) — 그런 이름의 엔티티는 관리 API 로 만들 수 없습니다.
- API Key 는 키의 엔티티 허용 목록(`entities`)도 함께 봅니다(`/v1/admin/:entity/...` 의 `:entity`).

---

## 엔티티 관리 (`/v1/admin`)

<a id="admin-entities"></a>

### 1. 엔티티 목록 조회

등록된 엔티티 설정 목록을 페이지네이션으로 조회합니다.

**엔드포인트**: `POST/GET /v1/admin/entities`

**쿼리 파라미터**:

- `page` (int, default: 1) - 페이지 번호
- `page_size` (int, default: 20) - 페이지당 항목 수

**설명**:

- 각 엔티티 항목에 `table_summary`를 포함해 레코드 수/테이블 크기를 함께 반환합니다.
- 응답의 `data.summary`는 현재 페이지 범위(`scope: page`)의 합계를 제공합니다.

**응답**:

```json
{
    "ok": true,
    "data": {
        "items": [
            {
                "id": "user",
                "name": "user",
                "description": "사용자 엔티티",
                "fields": [{ "name": "email", "type": "string" }],
                "hooks": {},
                "table_summary": {
                    "data_table": "entity_data_account",
                    "index_table": "entity_idx_account",
                    "history_table": "entity_history_account",
                    "total_records": 120,
                    "deleted_records": 3,
                    "data_size_bytes": 1048576,
                    "index_size_bytes": 262144,
                    "history_size_bytes": 131072,
                    "total_size_bytes": 1441792
                },
                "created_at": "",
                "updated_at": ""
            }
        ],
        "total": 1,
        "page": 1,
        "page_size": 20,
        "summary": {
            "scope": "page",
            "entity_count": 1,
            "total_records": 120,
            "deleted_records": 3,
            "total_size_bytes": 1441792
        }
    }
}
```

> `*_size_bytes` 값은 DB 드라이버/스토리지 엔진 특성에 따라 0 또는 근사치로 반환될 수 있습니다.

> 엔티티 단건 메타 정보가 필요하면 `POST/GET /v1/entity/:entity/meta`를 사용하세요.

---

<a id="admin-erd-schema"></a>

### 1-1. ERD 스키마 조회

전체 엔티티의 ERD(Entity-Relationship Diagram) 메타데이터를 엔티티명 순으로 정렬하여 반환합니다. Admin UI의 ERD 뷰에서 사용합니다.

**엔드포인트**: `GET /v1/admin/erd/schema`

**응답**:

```json
{
    "ok": true,
    "data": {
        "entities": [
            {
                "name": "user",
                "description": "사용자",
                "db_group": "default",
                "fields": ["email", "status"],
                "unique_fields": ["email"],
                "tables": {
                    "data": { "name": "entity_data_user" },
                    "index": {
                        "name": "entity_idx_user",
                        "columns": [
                            { "name": "email", "type": "varchar(255)", "nullable": true },
                            { "name": "status", "type": "varchar(255)", "nullable": true }
                        ]
                    },
                    "history": { "name": "entity_history_user" }
                }
            }
        ]
    }
}
```

- `fields` 는 인덱스 필드 이름 목록, `unique_fields` 는 단일 · 복합 유니크에 쓰인 필드 이름(없으면 생략)입니다. `description` · `db_group` 은 설정에 있을 때만 실립니다.
- `tables.index.columns` 의 `type` 은 DB 를 조회하지 않고 엔티티 설정(`type` · 필드명 규칙)으로 추론한 값입니다. 관계(FK) 정보는 이 응답에 없습니다.

> 메타 구성에 실패한 엔티티는 응답에서 조용히 제외됩니다(`entities` 배열에 포함되지 않음).

---

<a id="admin-stats"></a>

### 2. 통계 조회

엔티티의 레코드 통계를 조회합니다.

**엔드포인트**: `POST/GET /v1/admin/:entity/stats`

**응답**:

```json
{
    "ok": true,
    "data": {
        "entity": "user",
        "total": 80,
        "deleted": 20,
        "data_size_bytes": 16384
    }
}
```

- `total` 은 삭제되지 않은 행 수(`deleted_time IS NULL`), `deleted` 는 소프트 삭제된 행 수입니다. `hard_delete: true` 엔티티는 `total` 이 전체 행 수이고 `deleted` 는 0 입니다.
- 집계는 data 표(`entity_data_<name>`) 기준입니다. 집계 쿼리가 실패하면(data 표가 없는 `index_table_only` 엔티티 등) 오류 대신 0 으로 채웁니다.

---

<a id="admin-rebuild-index"></a>

### 3. 인덱스 재구축

인덱스 스키마를 동기화한 뒤 인덱스 데이터를 재구성합니다.

**엔드포인트**: `POST /v1/admin/:entity/reindex`

**동작 · 제한**:

- 서버 환경변수 `ENCRYPTION_KEY` 가 있어야 합니다(없으면 스키마를 건드리기 전에 500).
- **index-only(`index_table_only`) 엔티티는 재색인할 수 없습니다** — idx 표가 유일한 사본이라 다시 채울 원본이 없습니다. 400 으로 거부하고 데이터는 그대로 둡니다.
- data 표가 비어 있는데 idx 표에 행이 있으면(index-only 였던 엔티티의 설정을 되돌린 직후) 재색인을 거부합니다.
- 재색인은 다음을 보존합니다: 소프트 삭제된 행의 idx 행, encrypt 인덱스 칸의 암호문, 설정에서 빠졌지만 값이 있어 남겨 둔 칼럼의 값.
- 다시 넣지 못한 행이 있으면 오류로 응답합니다.
- 큰 표에서는 오래 걸릴 수 있습니다.

**응답**:

```json
{
    "ok": true,
    "message": "Index schema synced and data rebuilt successfully",
    "schema": {
        "added": [],
        "dropped": [],
        "unchanged": []
    },
    "indexed": 100
}
```

---

<a id="admin-sync-schema"></a>

### 3-1. 스키마 동기화 (sync-schema)

인덱스 데이터 재구성 없이 스키마(컬럼 추가 · 삭제 · comment 등)만 동기화합니다. data · history 표와 `entities` 메타 row 가 없으면 먼저 만듭니다.

- comment 변경처럼 데이터가 아닌 스키마 메타만 바뀐 경우에 사용합니다.
- 설정 저장(`PUT /config`) 시 comment만 변경된 경우에는 추가 전용 동기화가 자동으로 수행됩니다.
- **값이 있는 칼럼 · 표는 지우지 않습니다.** 설정에서 빠진 idx 칼럼은 값이 없을 때만 지우고, 값이 있으면 NULL 허용으로 바꿔 남깁니다. 엔티티를 index-only 로 바꿀 때 data · history 표는 DROP 하지 않고 `<표>_legacy_<날짜>` 로 이름만 바꿉니다.

**엔드포인트**: `POST /v1/admin/:entity/sync-schema`

**응답**:

```json
{
    "ok": true,
    "message": "Index schema synced successfully",
    "schema": {
        "added": [],
        "dropped": [],
        "unchanged": ["name", "email"]
    }
}
```

---

<a id="admin-reset"></a>

### 4. 엔티티 초기화 (Reset)

엔티티 관련 테이블(data/index/history)을 삭제 후 재생성합니다.

**엔드포인트**: `POST /v1/admin/:entity/reset`

**쿼리 파라미터**:

- `confirm` (string, required) - `RESET_엔티티명` 확인 (`confirm=RESET_account`)

> `reset` · `truncate` · `drop` · `reset-all` 로 지워지는 행은 [삭제 보존함](#admin-trash-list)을 거치지 않습니다 — 되살릴 수 없습니다.

**응답**:

```json
{
    "ok": true,
    "message": "Entity reset successfully (tables dropped and recreated)"
}
```

---

<a id="admin-truncate"></a>

### 5. 엔티티 비우기 (Truncate)

엔티티 관련 테이블(data/index/history)의 데이터를 비웁니다 (auto increment 초기화).

**엔드포인트**: `POST /v1/admin/:entity/truncate`

**쿼리 파라미터**:

- `confirm` (string, required) - `TRUNCATE_엔티티명` 확인 (`confirm=TRUNCATE_account`)

**응답**:

```json
{
    "ok": true,
    "message": "Entity truncated successfully (data deleted, auto increment reset)"
}
```

---

<a id="admin-drop"></a>

### 6. 엔티티 삭제 (Drop)

엔티티 관련 테이블(data/index/history)과 `entities` 메타 row를 삭제합니다.

**엔드포인트**: `POST /v1/admin/:entity/drop`

**쿼리 파라미터**:

- `confirm` (string, required) - `DROP_엔티티명` 확인 (`confirm=DROP_account`)

**응답**:

```json
{
    "ok": true,
    "message": "Entity dropped successfully (tables + entities row removed)"
}
```

---

<a id="admin-reset-all"></a>

### 7. 시스템 전체 초기화

모든 엔티티를 초기화합니다.

**엔드포인트**: `POST /v1/admin/reset-all`

**쿼리 파라미터**:

- `confirm` (string, required) - `RESET_ALL_ENTITIES`

**사전 조건**:

- 서버 환경변수 `ENCRYPTION_KEY`가 설정되어 있어야 합니다.

**응답**:

```json
{
    "ok": true,
    "message": "All entity tables reset successfully",
    "result": {
        "dropped": ["entity_data_account", "entity_idx_account"],
        "created": ["entity_data_account", "entity_idx_account"]
    }
}
```

↑ [목록으로 이동](#summary)

---

## 엔티티 설정 (`/v1/admin/:entity/config`, `/v1/admin/entity/validate`, `/v1/admin/entity/normalize`)

<a id="admin-get-entity-config"></a>

### 8. 엔티티 설정 조회

엔티티의 설정 파일 내용을 raw JSON 텍스트로 반환합니다.

**엔드포인트**: `GET /v1/admin/:entity/config`

**응답**:

```json
{
    "ok": true,
    "data": "{\n    \"name\": \"user\",\n    \"index\": { ... }\n}\n"
}
```

---

<a id="admin-update-entity-config"></a>

### 9. 엔티티 설정 저장

이미 있는 엔티티의 설정 파일을 저장(수정)합니다. 엔티티가 없으면 404 입니다 — 새 엔티티는 [`POST /v1/admin/:entity/create`](#admin-create-entity-config) 로 만듭니다.  
저장 후 변경 내용을 자동으로 분석하여 필요한 후처리를 **그 요청 안에서** 수행합니다(인덱스 구조가 바뀌었으면 그 자리에서 재색인 — 큰 표에서는 오래 걸릴 수 있습니다).

**엔드포인트**: `PUT /v1/admin/:entity/config`

**요청 헤더**: `Content-Type: application/json`

**요청 본문**: 엔티티 설정 JSON 전체 (아래 필드 참조)

> `:entity` (URL 경로)와 본문의 `name` 필드가 일치해야 합니다.

---

#### 신규 생성 흐름 (Admin UI 기준)

1. Admin UI에서 "추가" 버튼 클릭 → 기본 템플릿이 Monaco 에디터에 로드됨
2. `name` 필드를 포함한 설정 JSON 작성
3. "만들기" 버튼 클릭 시:
    - 프론트엔드에서 기존 엔티티 목록과 비교하여 **이름 중복을 사전 차단**
    - `POST /v1/admin/entity/validate`로 서버 검증 수행
    - `POST /v1/admin/entity/normalize`로 서버 정규화 수행
    - 정규화된 결과로 `POST /v1/admin/{name}/create` 호출
4. 서버가 설정 파일 생성 후 스키마(테이블) 자동 생성

#### 기본 템플릿

서버 검증(`validate`)을 통과하는 최소 꼴입니다 — 필드는 `fields` 블록에 선언하고, 인덱스 필드는 `"index": true` 를 붙입니다.

```json
{
    "name": "",
    "description": "",
    "db_group": "",
    "fields": {
        "field_name": {
            "index": true,
            "comment": "",
            "type": "varchar(255)"
        }
    },
    "unique": [],
    "fk": {},
    "hooks": {
        "before_insert": [],
        "after_insert": [],
        "before_update": [],
        "after_update": [],
        "before_delete": [],
        "after_delete": [],
        "after_get": [],
        "after_list": []
    }
}
```

> top-level `index` 객체맵과 top-level `hash` · `required` · `nullable` · `types` · `comments` · `defaults` 는 더 이상 받지 않습니다 — `fields` 가 없으면 `index 또는 fields 필드 중 하나는 필수입니다`, top-level 옛 키가 있으면 `top-level <키>는 더 이상 지원하지 않습니다` 로 400 입니다. (admin-web 엔티티 만들기 창의 에디터 초기값은 아직 옛 꼴이라 그대로는 검증을 통과하지 못합니다.)

> `history_ttl` 의 단위는 **일**입니다. 기본값은 `1095`(3년)이고, 적지 않거나 0 이하로 적어도 1095일로 처리됩니다(0 은 "무제한" 이 아닙니다).
>
> 하드 삭제한 행을 [삭제 보존함](#admin-trash-list)에 남겨 두는 일수는 `trash_days` 로 정합니다. 적지 않으면 `hard_delete: true` 엔티티는 0(보존 안 함), 그 밖은 30일입니다. 자세한 옵션은 [엔티티 설정](../data/entity-config-guide.md) 참고.

---

#### 후처리 자동 수행 규칙 (수정 시)

| 변경 유형                                                             | action        | 자동 처리                   |
| --------------------------------------------------------------------- | ------------- | --------------------------- |
| index 필드 추가/삭제, type/required/nullable/unique/hash/default 변경 | `reindex`     | 스키마 동기화 + 전체 재색인 |
| comment만 변경                                                        | `sync-schema` | 추가 전용 스키마 동기화(칼럼을 지우지 않음) |
| index 외 변경 (description 등)                                        | `none`        | 없음                        |

- 변경 감지는 방금 쓴 파일과 직전 파일을 견줍니다(설정 캐시를 비우고 읽음) — 같은 본문을 다시 PUT 하면 `none` 입니다.
- `reindex` 가 필요한 변경인데 서버에 `ENCRYPTION_KEY` 가 없으면 파일을 저장하지 않고 500 으로 끝냅니다.
- 후처리가 실패하면 200 응답에 `sync_error` · `reindex_error` · `fk_graph_error` 필드가 붙습니다(설정 파일은 이미 저장된 상태).
- 인덱스 필드를 설정에서 빼도 값이 있는 칼럼은 남고, 재색인 뒤에도 그 값이 유지됩니다.

**응답 (reindex)**:

```json
{
    "ok": true,
    "action": "reindex",
    "message": "설정 저장 완료. index 구조 변경이 감지되어 스키마 동기화 및 재색인을 수행했습니다.",
    "schema": { "added": ["phone"], "dropped": [], "unchanged": ["name"] },
    "indexed": 500
}
```

**응답 (sync-schema)**:

```json
{
    "ok": true,
    "action": "sync-schema",
    "message": "설정 저장 완료. comment 변경이 감지되어 스키마를 동기화했습니다.",
    "schema": { "added": [], "dropped": [], "unchanged": ["name", "email"] }
}
```

**응답 (변경 없음)**:

```json
{
    "ok": true,
    "action": "none",
    "message": "설정 저장 완료. index 변경 없음."
}
```

**에러 케이스**:

```json
{ "ok": false, "message": "JSON 문법 오류: ..." }
{ "ok": false, "message": "JSON의 name 필드(user2)가 경로의 엔티티명(user)과 일치하지 않습니다." }
```

- 없는 엔티티에 PUT → 404. 저장한 새 설정을 다시 읽지 못하면 `{ "ok": true, "action": "saved" }` 만 돌려줍니다.

---

<a id="admin-validate-entity-config"></a>

### 9-1. 엔티티 설정 검증

저장 전에 서버 규칙으로 엔티티 설정을 검증합니다.

**엔드포인트**: `POST /v1/admin/entity/validate` (또는 `POST /v1/admin/:entity/validate` — 본문의 `name` 이 `:entity` 와 같은지도 봅니다)

**요청 헤더**: `Content-Type: application/json`

**응답**:

```json
{
    "ok": true,
    "message": "valid"
}
```

---

<a id="admin-normalize-entity-config"></a>

### 9-2. 엔티티 설정 정규화

저장 전에 서버 규칙으로 엔티티 설정을 정규화하고 완성된 JSON을 반환합니다.

**엔드포인트**: `POST /v1/admin/entity/normalize` (또는 `POST /v1/admin/:entity/normalize`)

**요청 헤더**: `Content-Type: application/json`

**응답**:

```json
{
    "ok": true,
    "data": {
        "json": "{\n    \"name\": \"account\", ... }\n",
        "rules": [
            "removed enabled:true (default)",
            "reordered index field keys"
        ]
    }
}
```

---

<a id="admin-create-entity-config"></a>

### 9-3. 엔티티 추가

정규화된 설정 JSON으로 새 엔티티를 생성합니다.

**엔드포인트**: `POST /v1/admin/:entity/create`

#### 저장 위치

새 설정 파일은 `entities/.app-server/` 아래에 만들어집니다(`configs/` 가 아닙니다). 요청 헤더 `X-Entity-Source` 로 하위 폴더를 지정할 수 있습니다.

| 요청 헤더                              | 저장 경로                                         |
| -------------------------------------- | ------------------------------------------------- |
| (없음)                                 | `entities/.app-server/:entity.json`               |
| `X-Entity-Source: plugins/crm`         | `entities/.app-server/plugins/crm/:entity.json`   |

- 폴더가 없으면 서버가 자동 생성합니다.
- 헤더 값의 각 마디는 영문 · 숫자 · `.` · `_` · `-` 만 남기고(그 밖의 글자는 `_` 로 바뀜) `.` · `..` 마디는 버립니다.
- 이름이 관리 경로(`entities` · `roles` · `api-keys` · `accounts` · `licenses` · `configs` · `backup` · `erd` · `trash` · `reset-all`)와 같은 엔티티는 만들 수 없습니다(403).

#### 경로 파라미터

| 파라미터  | 타입   | 필수 | 설명                                                 |
| --------- | ------ | ---- | ---------------------------------------------------- |
| `:entity` | string | ✅   | 엔티티명. 요청 본문의 `name` 필드와 일치해야 합니다. |

#### 요청

**헤더**: `Content-Type: application/json`

**요청 본문**: `POST /v1/admin/entity/normalize` 응답의 `data.json`을 그대로 사용합니다.

```json
{
    "name": "product",
    "description": "상품 엔티티",
    "fields": {
        "title": {
            "index": true,
            "comment": "상품명",
            "type": "varchar(255)",
            "required": true
        },
        "memo": {
            "comment": "메모",
            "type": "text"
        }
    }
}
```

#### 처리 흐름

1. `:entity`와 본문 `name` 필드가 일치하는지 검증합니다.
2. 그 이름의 엔티티 설정이 이미 있는지 확인합니다.
    - **존재하지 않으면** → 신규 생성 (3번으로 진행)
    - **이미 존재하면** → **additive-only 스키마 동기화** 수행 (아래 설명 참고)
3. `entities/.app-server/`(`X-Entity-Source` 가 있으면 그 하위 폴더)에 설정 파일을 저장합니다.
4. 저장된 설정을 기반으로 DB 테이블(`entity_data_*`, `entity_idx_*`, `entity_history_*`)을 **그 요청 안에서** 생성합니다 — 응답 직후 바로 `submit` 할 수 있습니다.
5. 엔티티를 서버 런타임에 등록합니다 (재시작 불필요).

#### 이미 존재하는 엔티티에 대한 additive sync

`POST /create`는 **멱등(idempotent)** 하게 동작합니다. 엔티티 설정 파일이 이미 존재할 때 덮어쓰지 않고, 다음 규칙으로 **안전한 추가 변경만 적용**합니다:

| 변경 종류                          | 처리                       |
| ---------------------------------- | -------------------------- |
| 신규 필드 추가                     | ✅ 적용                    |
| 기존 필드에 index/unique 신규 추가 | ✅ 적용                    |
| 신규 복합 unique 그룹 추가         | ✅ 적용                    |
| 기존 필드 타입 변경                | ❌ 무시 (데이터 호환성)    |
| 기존 필드 삭제                     | ❌ 무시 (데이터 손실 방지) |

추가 변경이 없으면 `action: "already_exists"`를 반환합니다.
추가 변경이 있으면 스키마를 동기화하고 `action: "synced"`, `changes` 목록을 반환합니다.

> **자동 등록 활용**: 외부 초기화 도구가 `entities/*.json`을 기준으로 서버 시작 시 `POST /create`를 호출하면, 멱등하게 엔티티를 자동 등록할 수 있습니다.

#### 응답

**신규 생성 (200)**:

```json
{
    "ok": true,
    "action": "created"
}
```

> 표 생성이 실패하면 `init_error`, FK 그래프 갱신이 실패하면 `fk_graph_error` 필드가 붙습니다. 저장한 설정을 다시 읽지 못한 경우에만 `"saved"` 를 반환합니다.

**이미 존재 + 변경 없음 (200)**:

```json
{
    "ok": true,
    "action": "already_exists"
}
```

**이미 존재 + additive 변경 적용 (200)**:

```json
{
    "ok": true,
    "action": "synced",
    "changes": ["add field: phone", "add index field: phone_idx"],
    "schema": { "created": [], "altered": ["entity_idx_product"] }
}
```

#### 에러 케이스

```json
{ "ok": false, "message": "JSON의 name 필드(product2)가 경로의 엔티티명(product)과 일치하지 않습니다." }
{ "ok": false, "message": "JSON 문법 오류: ..." }
```

#### 호출 예시 (Admin UI 전체 흐름)

```bash
# 1. 검증
curl -X POST http://localhost:47200/v1/admin/entity/validate \
  -H "Content-Type: application/json" \
  -d '{"name":"product", ...}'

# 2. 정규화
curl -X POST http://localhost:47200/v1/admin/entity/normalize \
  -H "Content-Type: application/json" \
  -d '{"name":"product", ...}'

# 3. 생성 (entities/.app-server/product.json)
curl -X POST http://localhost:47200/v1/admin/product/create \
  -H "Content-Type: application/json" \
  -d '<normalize 응답의 data.json>'

# 또는 하위 폴더 지정 (entities/.app-server/plugins/crm/product.json)
curl -X POST http://localhost:47200/v1/admin/product/create \
  -H "Content-Type: application/json" \
  -H "X-Entity-Source: plugins/crm" \
  -d '<normalize 응답의 data.json>'
```

↑ [목록으로 이동](#summary)

---

<a id="admin-batch-ensure"></a>

### 9-4. 엔티티 배치 ensure

여러 엔티티 설정을 한 번에 생성/동기화합니다. 앱 서버가 기동할 때 자기 엔티티 정의를 등록하는 데 씁니다. (`/:entity` 패턴보다 먼저 등록되어 경로 충돌이 없습니다.)

> 권한은 `admin:ensure` 입니다(`admin:entities` 가 아닙니다) — 엔티티 설정에는 훅이 들어 있어 조회 권한과 가릅니다.

**엔드포인트**: `POST /v1/admin/entities/batch-ensure`

**요청 본문** — 두 가지 형식을 모두 허용합니다.

1. flat 배열 (legacy):

```json
[
    { "name": "user", "source": "...", "config": { ... } },
    { "name": "product", "source": "...", "config": { ... } }
]
```

2. grouped 트리 (`plugins`/`routes`/`schedules` 폴더 트리 + 옵션):

```json
{
    "items": [{ "name": "user", "config": { ... } }],
    "plugins": [{ "name": "crm", "entities": [{ "name": "lead", "config": { ... } }] }],
    "routes": [],
    "schedules": [],
    "prune_mode": "all"
}
```

- `prune_mode` (string, default: `all`) — `all` 또는 `sent_files`. 그 외 값은 400 에러.
  - `all`: 보내지 않은 기존 엔티티 설정까지 정리(prune) 대상.
  - `sent_files`: 이번 요청에 포함된 파일 범위 내에서만 정리.

**응답**:

```json
{
    "ok": true,
    "results": [
        { "name": "user", "action": "created", "schema": { ... } },
        { "name": "product", "action": "synced" },
        { "name": "bad", "error": "..." }
    ]
}
```

- `action`: `created` | `synced` | `already_exists` | `saved` | `seeded`(기본 데이터를 넣음). 항목별 실패는 `error` 필드로 표시됩니다(전체 요청은 200).
- `items`가 비어 있고 `prune_mode`가 `all`이면 prune만 수행하고 빈 `results`를 반환합니다.
- 같은 본문을 짧은 시간 안에 다시 보내면 건너뛰고 `{ "ok": true, "skipped": "unchanged", "results": [] }` 를, 대기(standby) 서버에서는 `{ "ok": true, "skipped": "standby", "results": [] }` 를 돌려줍니다.
- 등록된 설정은 `entities/.app-server/` 아래에 저장됩니다.

---

## 설정 관리 (`/v1/admin/configs`)

> **주의**: 설정 변경은 서버 동작에 직접 영향을 줍니다. 수정 전 백업이 자동으로 생성됩니다 (설정 파일과 같은 폴더의 `.backup/` — 예: `configs/.backup/`, `configs/auth/.backup/`).
>
> **서명된 API Key 로만 부를 수 있습니다.** 서버 설정은 설치 전체의 것이라, 사용자 토큰(JWT)으로는 어느 라이선스의 admin 역할이든 조회 · 수정 모두 403(`server configuration requires a signed API key`)입니다.
>
> **비밀 값 가리기**: 키 이름 규칙으로 모든 도메인 · 중첩 객체 · 배열에 적용합니다. 이름이 `key` · `keys` · `api_keys` · `hmac_keys` · `dsn` · `encrypt_passphrase` 이거나 `password` · `passwd` · `secret` · `token` · `api_key` · `apikey` · `private_key` · `access_key` · `credential` 을 포함하면 값이 `"********"` 으로 나옵니다(객체 · 배열 · 숫자 값은 통째로 가림). 빈 문자열, 불리언, `${ENV}` 자리표시는 그대로 보입니다.

<a id="admin-configs-list"></a>

### 10. 전체 설정 조회

서버의 모든 설정 도메인(아래 도메인 목록)을 일괄 조회합니다.

**엔드포인트**: `GET /v1/admin/configs`

**요청 예시**:

```bash
curl -H "X-API-Key: <api-key>" \
  -H "X-Timestamp: <unix-seconds>" \
  -H "X-Nonce: <unique-nonce>" \
  -H "X-Signature: <hmac-sha256-hex>" \
  http://localhost:47200/v1/admin/configs
```

**응답**:

```json
{
    "ok": true,
    "data": {
        "items": [
            {
                "domain": "server",
                "label": "서버",
                "config": {
                    "port": 47200,
                    "prefork": false
                },
                "exists": true
            },
            {
                "domain": "database",
                "label": "데이터베이스",
                "config": {
                    "driver": "mysql",
                    "host": "localhost",
                    "port": 3306,
                    "database": "entity_db",
                    "user": "root",
                    "password": "********"
                },
                "exists": true
            }
        ],
        "total": 10
    }
}
```

> `items` 의 순서는 정해져 있지 않습니다. 파일이 없는 도메인은 `config: {}`, `exists: false` 로 나옵니다.

**도메인 목록**:

| domain     | label        | 파일 (`configs/` 기준) |
| ---------- | ------------ | ---------------------- |
| `server`   | 서버         | `server.json`          |
| `cors`     | CORS         | `auth/cors.json`       |
| `database` | 데이터베이스 | `database.json`        |
| `security` | 보안         | `auth/security.json`   |
| `csrf`     | CSRF         | `auth/csrf.json`       |
| `jwt`      | JWT 인증     | `auth/jwt.json`        |
| `cache`    | 캐시         | `cache.json`           |
| `logging`  | 로깅         | `logging.json`         |
| `store`    | DataStore    | `store.json`           |
| `smtp`     | 이메일(SMTP) | `smtp.json`            |

> 앱 서버 플러그인의 설정(문자 · 푸시 · 알림톡 · 친구톡 · LLM · PG · 2FA · 본인인증 · 세금계산서 · 공휴일)은 이 API 로 다루지 않습니다 — 앱 서버 쪽에서 관리합니다.

---

<a id="admin-configs-get"></a>

### 11. 도메인별 설정 조회

특정 도메인의 설정을 단건 조회합니다.

**엔드포인트**: `GET /v1/admin/configs/:domain`

**경로 파라미터**:

- `domain` (string, 필수) — `server` | `cors` | `database` | `security` | `csrf` | `jwt` | `cache` | `logging` | `store` | `smtp`

**요청 예시**:

```bash
curl -H "X-API-Key: <api-key>" \
  -H "X-Timestamp: <unix-seconds>" \
  -H "X-Nonce: <unique-nonce>" \
  -H "X-Signature: <hmac-sha256-hex>" \
  http://localhost:47200/v1/admin/configs/jwt
```

**응답**:

```json
{
    "ok": true,
    "data": {
        "domain": "jwt",
        "label": "JWT 인증",
        "config": {
            "enabled": true,
            "secret": "${JWT_SECRET}",
            "access_ttl_sec": 3600,
            "refresh_ttl_sec": 1209600
        },
        "exists": true
    }
}
```

**에러 케이스**:

```json
{ "ok": false, "message": "허용되지 않는 설정 도메인: unknown" }
{ "ok": false, "message": "server configuration requires a signed API key" }
```

---

<a id="admin-configs-update"></a>

### 12. 도메인별 설정 수정

특정 도메인의 설정을 PATCH 방식으로 병합 업데이트합니다. 제출한 필드만 덮어쓰고 나머지는 기존 값을 유지합니다.

**엔드포인트**: `PATCH /v1/admin/configs/:domain`

**경로 파라미터**:

- `domain` (string, 필수) — `server` | `cors` | `database` | `security` | `csrf` | `jwt` | `cache` | `logging` | `store` | `smtp`

**요청 본문** (변경할 필드만 포함):

```json
{
    "port": 47201,
    "prefork": true
}
```

**동작**:

- 기존 설정 파일을 읽어 요청 본문과 병합합니다(중첩 객체는 키 단위로 병합, 배열은 통째로 교체).
- 가려진 값(`"********"`)을 그대로 되보내면 그 자리는 기존 값을 지킵니다(중첩 객체 · 배열 안도 같음). 되살릴 기존 값이 없으면 그 키를 뺍니다.
- `server` · `database` · `jwt` · `csrf` · `security` · `cache` · `logging` 도메인은 허용된 최상위 키만 받습니다 — 모르는 키가 있으면 400(`허용되지 않는 설정 키: ...`).
- 저장 전 설정 파일과 같은 폴더의 `.backup/<파일 이름>_<timestamp>.json`에 자동 백업합니다.
- 원자적 쓰기(tmp 파일 생성 후 rename)로 파일 손상을 방지합니다.

**응답**:

```json
{
    "ok": true,
    "message": "서버 설정이 업데이트되었습니다",
    "data": {
        "domain": "server",
        "label": "서버",
        "config": {
            "port": 47201,
            "prefork": true
        }
    }
}
```

**에러 케이스**:

```json
{ "ok": false, "message": "잘못된 요청 형식" }
{ "ok": false, "message": "업데이트할 설정 데이터가 비어있습니다" }
{ "ok": false, "message": "허용되지 않는 설정 도메인: unknown" }
{ "ok": false, "message": "허용되지 않는 설정 키: foo" }
{ "ok": false, "message": "server configuration requires a signed API key" }
```

> ⚠️ **주의**: 변경된 설정은 서버 재시작 후 완전히 적용됩니다. 일부 항목(예: 포트)은 재시작 없이는 반영되지 않습니다.

↑ [목록으로 이동](#summary)

---

## 역할 관리 (`/v1/admin/roles`)

> RBAC 역할을 관리합니다. 역할은 권한(permissions) 목록과 설명으로 구성됩니다. 변경 사항은 서버 보안 설정에 즉시 반영됩니다.
>
> 역할(`rbac_roles`) · API 키(`api_keys`) · 라이선스(`license`)는 시스템 엔티티입니다 — 사용자 토큰으로는 일반 엔티티 API(`/v1/entity/rbac_roles/...`)에서 다룰 수 없고(관리자 역할도 403), 이 관리 API 나 서명된 API Key 로만 다룹니다.
>
> 권한 문자열: `entity:meta` · `validate` · `list` · `count` · `query` · `create` · `read` · `history` · `rollback` · `delete` · `purge`(보존 없이 즉시 파기 — `?purge=true`), `files:upload` · `list` · `download` · `delete`, `admin:*`([권한](#admin-permissions) 표), `smtp:send` · `status` · `templates`, `utils:qrcode` · `barcode`. `"*"` 는 전체, `"entity:*"` 는 범주 전체입니다.

<a id="admin-roles-list"></a>

### 13. 역할 목록 조회

**엔드포인트**: `GET /v1/admin/roles`

**쿼리 파라미터**: `page` (default: 1), `page_size` (default: 100)

**응답**:

```json
{
    "ok": true,
    "data": {
        "items": [
            {
                "seq": 1,
                "name": "admin",
                "permissions": ["*"],
                "description": "전체 권한"
            }
        ],
        "total": 1,
        "page": 1,
        "limit": 100
    }
}
```

---

<a id="admin-roles-get"></a>

### 14. 역할 단건 조회

**엔드포인트**: `GET /v1/admin/roles/:seq`

**응답**: `{ "ok": true, "data": { "seq": 1, "name": "admin", "permissions": ["*"] } }`

---

<a id="admin-roles-create"></a>

### 15. 역할 생성

**엔드포인트**: `POST /v1/admin/roles`

**요청 본문**:

```json
{
    "name": "editor",
    "permissions": ["entity:read", "entity:list", "entity:create"],
    "description": "편집자"
}
```

**응답**: `{ "ok": true, "seq": 2 }` (HTTP 201)

---

<a id="admin-roles-update"></a>

### 16. 역할 수정

**엔드포인트**: `PATCH /v1/admin/roles/:seq`

**요청 본문** (변경할 필드만 포함): `{ "permissions": ["entity:*"] }`

**응답**: `{ "ok": true }`

---

<a id="admin-roles-delete"></a>

### 17. 역할 삭제

**엔드포인트**: `DELETE /v1/admin/roles/:seq`

**응답**: `{ "ok": true, "deleted": 2 }`

↑ [목록으로 이동](#summary)

---

## API 키 관리 (`/v1/admin/api-keys`)

> API 키를 생성·관리하고 역할을 바인딩합니다. 조회 응답에서 시크릿(`hmac_secret`)은 `"***"` 로, 키 값(`key_value`)은 앞 8자 + `...` 로 가려집니다. 키 원문과 시크릿은 생성 · 재생성 응답에서 한 번만 볼 수 있습니다.

<a id="admin-apikeys-list"></a>

### 18. API 키 목록 조회

**엔드포인트**: `GET /v1/admin/api-keys`

**쿼리 파라미터**: `page` (default: 1), `page_size` (default: 50)

**응답**:

```json
{
    "ok": true,
    "data": {
        "items": [
            {
                "seq": 1,
                "key_value": "abc12345...",
                "enabled": true,
                "account_seq": null,
                "created_time": "2026-06-05 10:00:00",
                "updated_time": "2026-06-05 10:00:00"
            }
        ],
        "total": 1,
        "page": 1,
        "limit": 50
    }
}
```

> 목록은 인덱스 필드(`key_value` · `enabled` · `account_seq`)만 돌려줍니다 — `role` · `entities` · `description` · `hmac_secret`(가려진 값) 같은 data 필드는 단건 조회에서 봅니다. `key_value` 는 저장된 해시의 앞 8자이며 `seq` 오름차순입니다. 응답의 쪽 크기 키는 `limit` 입니다(요청 파라미터는 `page_size`).

---

<a id="admin-apikeys-get"></a>

### 19. API 키 단건 조회

**엔드포인트**: `GET /v1/admin/api-keys/:seq`

**응답**: `{ "ok": true, "data": { ... } }`

---

<a id="admin-apikeys-create"></a>

### 20. API 키 생성

**엔드포인트**: `POST /v1/admin/api-keys`

**요청 본문**:

```json
{
    "role": "editor",
    "entities": ["user", "product"],
    "description": "서비스용 키"
}
```

- `key_value` · `hmac_secret` 을 본문에 넣지 않으면 서버가 무작위로 만듭니다. `enabled` 를 넣지 않으면 `true` 입니다.

**응답** (HTTP 201) — 키 원문과 시크릿은 이 응답에서만 볼 수 있습니다:

```json
{
    "ok": true,
    "seq": 2,
    "key_value": "생성된 API 키",
    "hmac_secret": "생성된 HMAC 시크릿"
}
```

---

<a id="admin-apikeys-update"></a>

### 21. API 키 수정

**엔드포인트**: `PATCH /v1/admin/api-keys/:seq`

**요청 본문** (변경할 필드만 포함): `{ "role": "viewer", "description": "읽기 전용" }`

**응답**: `{ "ok": true }`

---

<a id="admin-apikeys-delete"></a>

### 22. API 키 삭제

**엔드포인트**: `DELETE /v1/admin/api-keys/:seq`

**응답**: `{ "ok": true, "deleted": 2 }`

---

<a id="admin-apikeys-regenerate"></a>

### 23. API 키 시크릿 재생성

HMAC 서명에 사용되는 `hmac_secret`을 새로 생성합니다.

**엔드포인트**: `POST /v1/admin/api-keys/:seq/regenerate-secret`

**응답**:

```json
{
    "ok": true,
    "hmac_secret": "새로 생성된 시크릿 값"
}
```

> ⚠️ 재생성 즉시 기존 시크릿은 무효화됩니다. 클라이언트 설정을 함께 갱신하세요.

↑ [목록으로 이동](#summary)

---

## 계정 관리 (`/v1/admin/accounts`)

> `account` 엔티티의 관리자 전용 CRUD입니다.
>
> **범위**: 사용자 토큰(JWT)으로 부르면 **그 토큰의 라이선스의 계정만** 다룹니다 — 목록은 자기 라이선스의 계정만 나오고, 다른 라이선스의 계정을 조회 · 수정 · 삭제하면 404, 생성은 본문의 `license_seq` 와 상관없이 자기 라이선스에 만들어지며, 수정으로 `license_seq` 를 옮길 수 없습니다(무시). 서명된 API Key 는 모든 라이선스의 계정을 다룹니다.

<a id="admin-accounts-list"></a>

### 24. 계정 목록 조회

**엔드포인트**: `GET /v1/admin/accounts`

**쿼리 파라미터**: `page` (default: 1), `page_size` (default: 50), `search` (email 정확 일치 — 해시로 비교하므로 부분 검색은 안 됨)

`seq` 내림차순이며, 응답의 쪽 크기 키는 `limit` 입니다. `email` 은 `hash: true` 필드라 DB 에 해시로만 저장됩니다.

**응답**:

```json
{
    "ok": true,
    "data": {
        "items": [
            {
                "seq": 1,
                "license_seq": 1,
                "email": "...",
                "name": "관리자",
                "status": "active",
                "rbac_role": "admin"
            }
        ],
        "total": 1,
        "page": 1,
        "limit": 50
    }
}
```

---

<a id="admin-accounts-get"></a>

### 25. 계정 단건 조회

**엔드포인트**: `GET /v1/admin/accounts/:seq`

**응답**: `{ "ok": true, "data": { ... } }`

---

<a id="admin-accounts-create"></a>

### 26. 계정 생성

**엔드포인트**: `POST /v1/admin/accounts`

**요청 본문**:

```json
{
    "email": "user@example.com",
    "name": "홍길동",
    "status": "active",
    "rbac_role": "viewer"
}
```

**응답**: `{ "ok": true, "seq": 2 }` (HTTP 201). 저장 검증에 실패하면 422.

---

<a id="admin-accounts-update"></a>

### 27. 계정 수정

**엔드포인트**: `PATCH /v1/admin/accounts/:seq`

**요청 본문** (변경할 필드만 포함): `{ "rbac_role": "editor", "status": "blocked" }` — `status` 는 `active` · `inactive` · `blocked` · `dormant`

**응답**: `{ "ok": true }`

> `status` 를 `active` 가 아닌 값으로 바꾸면 그 계정은 로그인(403)도, 이미 가진 리프레시 토큰으로 토큰 갱신(401)도 할 수 없습니다. `active` 로 되돌리면 다시 됩니다.

---

<a id="admin-accounts-delete"></a>

### 28. 계정 삭제

**엔드포인트**: `DELETE /v1/admin/accounts/:seq`

**응답**: `{ "ok": true, "deleted": 2 }`

> **2FA**: ES 는 2FA 를 다루지 않습니다(강제하지 않음 — 필요하면 앞단 앱 서버에서 처리). 예전의 `DELETE /v1/admin/accounts/:seq/2fa`(2FA 강제 해제) 라우트는 없어졌습니다. `account` 의 `totp_*` 칸은 앱 서버가 쓰는 값입니다.

↑ [목록으로 이동](#summary)

---

## 라이선스 관리 (`/v1/admin/licenses`)

> `license` 엔티티의 관리자 전용 CRUD입니다. 필드는 `entities/System/Auth/license.json` 을 따릅니다 — `name`(필수) · `name_abbr` · `bizno` · `email` · `contract_date` · `expire_date` · `pic` · `sido` · `sigungu` · `max_account_cnt` · `storage_limit_gb`. `expire_date`(`YYYY-MM-DD`, 또는 `YYYY-MM-DD HH:MM:SS` · RFC3339)가 지나면 그 라이선스의 계정은 로그인 · 토큰 갱신이 거부됩니다(날짜만 적으면 그날 끝까지 유효, 비어 있으면 만료 없음).
>
> **범위**: 사용자 토큰(JWT)으로 부르면 **자기 라이선스 한 줄만 조회**할 수 있습니다 — 목록은 그 한 줄만(`total: 1`), 다른 라이선스 단건 조회는 404 이고, 응답에서 `secret_key`(그 라이선스 데이터의 암호화 키)는 빠집니다. **생성 · 수정 · 삭제는 서명된 API Key 로만** 됩니다(사용자 토큰은 403 `license management requires a signed API key`).

<a id="admin-licenses-list"></a>

### 29. 라이선스 목록 조회

**엔드포인트**: `GET /v1/admin/licenses`

**쿼리 파라미터**: `page` (default: 1), `page_size` (default: 50)

> `status` 쿼리도 코드가 읽지만, 기본 `license` 엔티티에는 `status` 인덱스 필드가 없어 넣으면 조회가 오류(500)로 끝납니다. 프로젝트가 `license` 에 `status` 인덱스 필드를 더한 경우에만 씁니다.

**응답**:

```json
{
    "ok": true,
    "data": {
        "items": [
            {
                "seq": 1,
                "name": "기본 라이선스",
                "name_abbr": "기본",
                "contract_date": "2026-01-01",
                "expire_date": "2027-01-01",
                "max_account_cnt": 0,
                "storage_limit_gb": 0
            }
        ],
        "total": 1,
        "page": 1,
        "limit": 50
    }
}
```

---

<a id="admin-licenses-get"></a>

### 30. 라이선스 단건 조회

**엔드포인트**: `GET /v1/admin/licenses/:seq`

**응답**: `{ "ok": true, "data": { ... } }`

---

<a id="admin-licenses-create"></a>

### 31. 라이선스 생성

**엔드포인트**: `POST /v1/admin/licenses`

**요청 본문**:

```json
{
    "name": "서비스 A",
    "name_abbr": "A",
    "contract_date": "2026-01-01",
    "expire_date": "2027-12-31",
    "max_account_cnt": 50,
    "storage_limit_gb": 10
}
```

**응답**: `{ "ok": true, "seq": 2 }` (HTTP 201)

---

<a id="admin-licenses-update"></a>

### 32. 라이선스 수정

**엔드포인트**: `PATCH /v1/admin/licenses/:seq`

**요청 본문** (변경할 필드만 포함): `{ "expire_date": "2028-12-31" }`

**응답**: `{ "ok": true }`

---

<a id="admin-licenses-delete"></a>

### 33. 라이선스 삭제

**엔드포인트**: `DELETE /v1/admin/licenses/:seq`

**응답**: `{ "ok": true, "deleted": 2 }`

↑ [목록으로 이동](#summary)

---

## 삭제 보존함 (`/v1/admin/trash`)

> 하드 삭제한 행은 지우기 직전에 보존 표 `entity_trash`(DB 그룹마다 하나)로 옮겨져 보관 기간 동안 남습니다. 그 행의 data · idx · 검색 토큰 · 이력이 저장된 모양 그대로(암호문은 암호문으로) 한 줄에 담기고, 삭제한 계정 · 시각 · 트랜잭션 ID 가 함께 적힙니다. 하드 삭제의 이력(`DELETE_HARD`)은 이력 표에 남지 않습니다.
>
> - **보관 일수**: 엔티티 설정 `trash_days`. 없으면 `hard_delete: true` 엔티티는 0(보존 안 함), 그 밖(평소 소프트 삭제, 요청이 `?hard=true`)은 30일. 기간이 지난 행은 워커가 한 시간마다 지웁니다.
> - **즉시 파기**: 삭제 요청에 `?purge=true` 를 붙이면 보존 없이 지웁니다 — 서명된 API Key 요청과 `entity:purge` 권한이 있는 사용자만([엔티티 라우트](entity-routes.md) 참고).
> - **권한**: `admin:trash`. 사용자 토큰(JWT)은 **자기 라이선스의 보존 행만** 보고 되살립니다(다른 라이선스의 것은 404). 서명된 API Key 는 전부.
> - 보존되지 않는 것: 외래 키 CASCADE 로 함께 지워지는 하위 행, 관리 API 의 `reset` · `truncate` · `drop` 으로 지운 행. 보존 표는 백업(raw-v2)에 들어가지 않습니다.

<a id="admin-trash-list"></a>

### 39. 보존 행 목록 조회

보존 중인 하드 삭제 행을 최근 것부터 돌려줍니다. 행의 내용은 싣지 않습니다.

**엔드포인트**: `GET /v1/admin/trash`

**쿼리 파라미터**:

- `entity` (string, 선택) — 그 엔티티의 보존 행만. 기본 DB 그룹이 아닌 엔티티의 보존 표를 보려면 반드시 줍니다. 없는 엔티티 이름이면 404.
- `license_seq` (int, 선택) — 그 라이선스의 것만. 사용자 토큰은 이 값과 상관없이 자기 라이선스로 고정됩니다.
- `limit` (int, default: 100, 최대 500)

**응답**:

```json
{
    "ok": true,
    "items": [
        {
            "seq": 12,
            "entity": "board_post",
            "target_seq": 345,
            "license_seq": 1,
            "transaction_id": "…",
            "deleted_by": 7,
            "deleted_time": "2026-11-11 15:00:00",
            "purge_time": "2026-12-11 15:00:00"
        }
    ]
}
```

- `seq` 는 보존 행의 번호(복구에 씀), `target_seq` 는 원래 행의 seq 입니다. `license_seq` · `transaction_id` · `deleted_by` 는 값이 없으면 빠집니다.

---

<a id="admin-trash-restore"></a>

### 40. 보존 행 복구

보존 행 하나를 원래 표로 되돌립니다(data · idx · 이력, 검색 토큰은 다시 만듦). 복구되면 보존 행은 사라집니다.

**엔드포인트**: `POST /v1/admin/trash/:seq/restore`

**쿼리 파라미터**: `entity` (string, 선택) — 기본 DB 그룹이 아닌 엔티티면 줍니다.

**응답**: `{ "ok": true, "restored": { "entity": "board_post", "target_seq": 345, "license_seq": 1, ... } }` — 복구 응답의 `deleted_time` · `purge_time` 은 빈 문자열입니다.

**에러**:

- `400` — 잘못된 seq
- `404` — 그 번호의 보존 행이 없음(이미 복구했거나 파기됨, 또는 사용자 토큰인데 다른 라이선스의 것)
- `409` — 그 번호(seq)의 행이 이미 있거나, unique 값을 다른 행이 쓰고 있음. 보존 행은 그대로 남습니다.

> 복구는 훅을 돌리지 않습니다(`after_delete` 로 줄었던 카운터가 다시 늘지 않습니다 — 필요하면 복구 뒤 다시 셉니다). 복구한 이력 행은 번호(seq)를 새로 받습니다(순서는 유지).

---

<a id="admin-trash-purge"></a>

### 41. 기간 지난 보존 행 파기

보관 기간(`purge_time`)이 지난 보존 행을 지금 지웁니다. 평소에는 워커가 한 시간마다 지우므로 부를 필요가 없습니다.

**엔드포인트**: `POST /v1/admin/trash/purge`

**쿼리 파라미터**: `entity` (string, 선택) — 기본 DB 그룹이 아닌 엔티티의 보존 표를 고를 때 줍니다.

**응답**: `{ "ok": true, "purged": 3 }`

> 기간이 남은 보존 행은 지우지 않습니다. 한 번에 최대 5000건을 지웁니다.

↑ [목록으로 이동](#summary)

---

## 백업 관리 (`/v1/admin/backup`)

> `backup.json`이 활성화된 경우에만 라우트가 등록됩니다(미설정이거나 standby 서버이면 라우트 자체가 없습니다). 스케줄러 없이 핸들러만 있는 경우의 방어 응답은 `503 backup is not configured` 입니다. 모든 백업 라우트는 `POST`입니다.

<a id="admin-backup-run"></a>

### 34. 백업 즉시 실행

스케줄과 무관하게 백업을 즉시 1회 실행합니다. **백업이 끝날 때까지 응답하지 않습니다**(동기 실행) — 응답의 `status` 는 끝난 결과입니다.

**엔드포인트**: `POST /v1/admin/backup/run`

**응답**:

```json
{
    "ok": true,
    "data": { "session_id": "2026-06-05T020000Z", "status": "completed" }
}
```

- `session_id` 는 시작 시각(UTC) `YYYY-MM-DDTHHMMSSZ` 꼴입니다.
- `status`: `completed` · `partial`(일부 엔티티 실패) · `failed`.
- 이미 백업이 돌고 있으면 `409 backup is already running`.

---

<a id="admin-backup-status"></a>

### 35. 백업 상태 조회

이 서버가 기동한 뒤 가장 최근에 실행한 백업 세션을 반환합니다(데이터 단계가 끝난 뒤에 기록됩니다). 기동 뒤 한 번도 실행하지 않았으면 `idle`을 반환합니다.

**엔드포인트**: `POST /v1/admin/backup/status`

**응답**: `{ "ok": true, "data": { "status": "idle" } }` 또는 세션 객체

```json
{
    "ok": true,
    "data": {
        "id": "2026-06-05T020000Z",
        "started_at": "2026-06-05T02:00:00Z",
        "completed_at": "2026-06-05T02:00:41Z",
        "status": "completed",
        "db_groups": {
            "default": {
                "driver": "mysql",
                "entities": [
                    { "name": "user", "record_count": 100, "history_count": 240, "format": "raw-v2", "size_bytes": 20480, "checksum": "..." }
                ],
                "total_records": 100,
                "total_bytes": 20480
            }
        },
        "schema": { "backed_up": true, "entity_count": 12, "total_size_bytes": 4096, "files": ["..."] },
        "total_records": 100,
        "total_bytes": 20480
    }
}
```

> 실패한 엔티티는 `entities[].error`, 세션 전체 실패는 `error_message` 에 사유가 실립니다. `schema` 는 스키마 백업이 켜져 있을 때만 있습니다.

---

<a id="admin-backup-list"></a>

### 36. 백업 목록 조회

**엔드포인트**: `POST /v1/admin/backup/list`

**응답**: `{ "ok": true, "message": "use GET /v1/entity/backup_log to list backup sessions" }`

> 이 라우트는 안내 문구만 돌려줍니다(문구의 경로는 코드에 적힌 그대로입니다). 실제 세션 목록은 `backup_log` 엔티티의 목록 API(`POST /v1/entity/backup_log/list`)로 조회합니다.

---

<a id="admin-backup-restore"></a>

### 37. 백업 복원

**엔드포인트**: `POST /v1/admin/backup/restore`

**요청 본문**:

```json
{
    "session_id": "2026-06-05T020000Z",
    "db_group": "default",
    "mode": "merge"
}
```

- `session_id` (필수) — 비어 있으면 `400`.
- `db_group` (default: `default`)
- `mode` (default: `merge`)

**응답**: `{ "ok": true, "message": "restore is not yet implemented via admin API — use entity-cli restore" }`

> 현재 admin API 복원은 스텁 상태입니다. 실제 복원은 `entity-cli restore`를 사용하세요(세 모드 clean · merge · overwrite, 같은 `ENCRYPTION_KEY` 필요 — [백업 가이드](../extensions/backup-guide.md) 참고).

---

<a id="admin-backup-delete"></a>

### 38. 백업 세션 삭제

지정한 세션의 manifest와 파일을 삭제합니다.

**엔드포인트**: `POST /v1/admin/backup/delete`

**요청 본문**: `{ "session_id": "2026-06-05T020000Z" }` (필수, 비어 있으면 `400`)

**응답**: `{ "ok": true, "message": "session deleted" }`

↑ [목록으로 이동](#summary)

---

## 관련 문서

### API 라우트

- [API 라우트 개요](api-routes.md)
- [엔티티 라우트](entity-routes.md)
- [인증 라우트](auth-routes.md)
- [파일 라우트](files-routes.md)
- [SMTP 라우트](smtp-routes.md)
- [편의 기능 라우트](utils-routes.md)
- [Join 가이드](join-routes.md)
- [훅 가이드](../data/hooks.md)

### 운영 가이드

- [엔티티 설정](../data/entity-config-guide.md)
- [운영 플레이북](../operations/operations-playbook.md)
- [스크립트](../operations/scripts-guide.md)
- [목록으로 돌아가기](../README.md)
