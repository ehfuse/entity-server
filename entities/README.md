# Example Entities

이 폴더는 배포용 예제 엔티티 스키마입니다.

## 예제 엔티티 목록

| 파일                                                         | 설명           | 주요 특징                                                             |
| ------------------------------------------------------------ | -------------- | --------------------------------------------------------------------- |
| [todo.json](#1-todojson)                                     | 할 일 목록     | 기본 인덱스, enum 타입                                                |
| [goods.json](#2-goodsjson)                                   | 상품 관리      | 유니크 제약, `defaults/goods.defaults.json` 시딩                      |
| [System/Auth/account.json](#3-systemauthaccountjson)         | 계정 관리      | rbac_role, 감사 훅 / **JWT 사용 시 필수**                             |
| [System/Auth/rbac_roles.json](#4-systemauthrbac_rolesjson)   | RBAC 역할 정의 | permissions 포함 역할, reset-all 시 자동 시딩 / **항상 필수**         |
| [System/Auth/api_keys.json](#5-systemauthapi_keysjson)       | API 키 관리    | HMAC 인증 키 / **항상 필수**                                          |
| [System/Auth/license.json](#6-systemauthlicensejson)         | 라이선스 관리  | 계약/만료일, 자동 시딩                                                |
| [company.json](#7-companyjson)                               | 회사 정보      | license_scope, 사업자번호 해시, 캐시, `trash_days`                    |

> `System/` 아래는 서버가 내부적으로 쓰는 시스템 엔티티입니다(주소 · 인증 · 메일 · 스토리지 · 감사 로그). 저장소의 `entities/System/` 과 같은 정의입니다. 상세는 [시스템 엔티티 가이드](../docs/data/system-entities.md).

## 문서 바로가기

| 섹션                                                                 | 내용                                      |
| -------------------------------------------------------------------- | ----------------------------------------- |
| [포함된 예제](#포함된-예제)                                          | 각 예제 파일 상세 설명                    |
| [엔티티 설정 규칙](#엔티티-설정-규칙)                                | 자동 추론 필드, 타입, fields 형식, 복합키 |
| [훅 (Hooks)](#훅-hooks)                                              | SQL 훅, Entity 훅, 실행 시점, 템플릿 변수 |
| [라이선스 스코프](#라이선스-스코프란)                                | 멀티테넌트 / 단일 시스템 모드             |
| [Entity Config Guide](../docs/data/entity-config-guide.md)           | 전체 엔티티 설정 레퍼런스                 |

---

## 포함된 예제

### 1. todo.json

간단한 할 일 목록 엔티티

**특징**:

- 기본 인덱스 필드 (`title`, `status`)
- enum 타입 (`status`: `pending` / `done`)

### 2. goods.json

제품 관리 엔티티

**특징**:

- 유니크 제약 (`name`) - 제품명 중복 방지
- 초기 데이터 시딩 — `defaults/goods.defaults.json` 사이드카 (`reset-all` 시 입력)

### 3. System/Auth/account.json

계정 엔티티 (배포 시 `entities/System/Auth/account.json`)

> **⚠️ JWT 인증을 사용하려면 필수입니다.**  
> `jwt.json` 이 `enabled: true` 이고 `JWT_SECRET` 이 설정된 경우, 서버 기동 시 이 파일이 없으면 오류로 멈춥니다(자동으로 만들어지지 않습니다).

**특징**:

- `rbac_role` 필드 - JWT 토큰에 포함되는 RBAC 역할 (인증/인가에 사용)
- 해시 + 유니크 (`email`) - 이메일 중복 방지
- **훅 예제**:
    - `after_insert` / `after_update` / `after_delete`: 감사 기록 (`account_audit` 에 `submit` 훅)
    - `after_get`: 기기 목록 붙이기 (`entity` 훅)
- 엔티티 서버 로그인은 2FA 를 강제하지 않습니다 — 필요하면 앞단(앱 서버)에서 처리합니다.

### 4. System/Auth/rbac_roles.json

RBAC 역할 정의 엔티티 (배포 시 `entities/System/Auth/rbac_roles.json`)

> **⚠️ 항상 필수입니다.**  
> `reset-all` 실행 시 `defaults/rbac_roles.defaults.json` 의 역할이 자동 시딩됩니다.  
> 역할 조회/추가/삭제는 `/v1/admin/roles` API 및 `scripts/rbac-role.sh` 로 합니다(사용자 토큰으로는 일반 엔티티 API 에서 이 엔티티를 다룰 수 없습니다).

**특징**:

- `name` 유니크 제약 - 역할명 중복 방지
- `index_table_only: true`, `license_scope: false`
- `account.rbac_role` 필드와 구성이 일치해야 함

### 5. System/Auth/api_keys.json

API 키 관리 엔티티 (배포 시 `entities/System/Auth/api_keys.json`)

> **⚠️ 항상 필수입니다.**  
> `reset-all` 실행 시 API 키가 생성되며 `key_value`와 `hmac_secret`이 출력됩니다.  
> 키 조회/추가/삭제/재생성은 `/v1/admin/api-keys` API 및 `scripts/api-key.sh` 로 합니다(사용자 토큰으로는 일반 엔티티 API 에서 이 엔티티를 다룰 수 없습니다).  
> API 키 요청은 항상 HMAC 서명이 필요합니다.

**특징**:

- `key_value` 해시 저장 - 원본 키는 생성 시 1회만 노출
- `hmac_secret` - HMAC 서명 검증용 시크릿 (재생성 가능)
- `account_seq` 필드 (nullable) - 특정 계정에 키를 귀속
- `entities` 필드 - 접근 가능한 엔티티 목록
- `license_scope: false`

### 6. System/Auth/license.json

라이선스 관리 엔티티

**특징**:

- 계약일/만료일 관리
- `defaults/license.defaults.json` 으로 기본 라이선스 자동 생성

### 7. company.json

회사 정보 엔티티 (라이선스 스코프)

**특징**:

- **`license_scope: true`** - 라이선스별 데이터 분리
- 해시 필드 (`tax_id`) - 사업자번호는 해시로만 저장
- 캐시 활성화 (TTL 300초)
- **`trash_days: 90`** - `?hard=true` 로 하드 삭제한 행을 보존 표(`entity_trash`)에 90일 보관 (생략 시 30일). 관리 API `/v1/admin/trash` 로 복구

## 엔티티 설정 규칙

### 자동 추론되는 필드

필드명 패턴에 따라 타입이 자동으로 추론됩니다:

**식별자**:

- `_seq`, `_id` → BIGINT UNSIGNED

**날짜/시간**:

- `_date` → DATE
- `_time`, `_at` → DATETIME

**불리언**:

- `is_*`, `has_*`, `can_*` → TINYINT(1)

**숫자**:

- `_count`, `_cnt`, `_qty`, `_quantity` → INT
- `_amount`, `_price`, `_total`, `_cost` → DECIMAL(15,2)

**문자열**:

- `name`, `*_name` → VARCHAR(100)
- `*email*` → VARCHAR(255)
- `*phone*`, `*tel*` → VARCHAR(50)

### 타입 정의

필드명 패턴으로 자동 추론이 안되는 경우에만 `fields.<필드>.type` 을 명시합니다. top-level `types` · `comments` · `required` · `nullable` · `defaults` · `hash` 는 더 이상 지원하지 않습니다(검증 오류) — 모두 `fields` 안에 선언합니다.

#### 사용 가능한 타입

| 타입                              | 사용 예시                      | MySQL 매핑        | 설명                       |
| --------------------------------- | ------------------------------ | ----------------- | -------------------------- |
| **enum**                          | `["active", "expired"]`        | `ENUM(...)`       | 허용 값 목록 (배열로 정의) |
| `"int"` / `"number"` / `"bigint"` | `"type": "int"`                | `BIGINT`          | 정수 (음수 가능)           |
| `"uint"`                          | `"type": "uint"`               | `BIGINT UNSIGNED` | 양의 정수                  |
| `"string"`                        | `"type": "string"`             | `VARCHAR(255)`    | 일반 문자열                |
| `"text"`                          | `"type": "text"`               | `TEXT`            | 긴 텍스트                  |
| `"boolean"` / `"bool"`            | `"type": "bool"`               | `TINYINT(1)`      | 참/거짓                    |
| `"date"`                          | `"type": "date"`               | `DATE`            | 날짜 (시간 제외)           |
| `"datetime"` / `"timestamp"`      | `"type": "datetime"`           | `DATETIME`        | 날짜+시간                  |
| `"decimal"`                       | `"type": "decimal"`            | `DECIMAL(15,2)`   | 소수점 숫자                |
| `"email"`                         | `"type": "email"`              | `VARCHAR(255)`    | 이메일 (검증 포함)         |
| `"phone"`                         | `"type": "phone"`              | `VARCHAR(50)`     | 전화번호 (검증 포함)       |

**참고**: 자동 추론 가능한 필드는 `type` 을 생략하세요 (위 "자동 추론되는 필드" 섹션 참고). 전체 타입 목록은 [Entity Config Guide](../docs/data/entity-config-guide.md) 를 봅니다.

### fields 통합 형식

- 모든 필드는 `fields` 에 선언합니다. 조회 · 정렬 · 필터에 쓰는 필드에는 `"index": true` 를 붙입니다(인덱스 테이블에 저장). 나머지는 암호화된 data blob 에 저장됩니다.
- 필드에 `comment`, `type`, `default`, `required`, `nullable`, `unique`, `hash`, `search`, `encrypt` 를 선언할 수 있습니다.
- `type`은 대소문자 구분 없이 동작하며 소문자 통일 권장 (예: `bigint`, `varchar(32)`)

```json
{
    "fields": {
        "user_seq": {
            "index": true,
            "comment": "사용자 seq",
            "type": "bigint",
            "required": true
        },
        "action": {
            "index": true,
            "comment": "작업 유형",
            "type": "varchar(32)",
            "required": true,
            "unique": true,
            "hash": true
        },
        "memo": {
            "comment": "메모 (data blob 에 저장)",
            "type": "text"
        }
    }
}
```

### 복합키(복합 유니크) 설정

- `fields.<field>.unique=true`는 단일 유니크만 설정합니다.
- 두 개 이상 필드의 복합키는 `unique`에 배열로 선언합니다.

```json
{
    "fields": {
        "account_seq": {
            "index": true,
            "comment": "계정seq",
            "required": true
        },
        "device_id": {
            "index": true,
            "comment": "기기ID",
            "required": true
        }
    },
    "unique": [["account_seq", "device_id"]]
}
```

### 삭제와 보존 (`hard_delete` · `trash_days`)

- 기본은 소프트 삭제입니다(`deleted_time`). `hard_delete: true` 엔티티는 항상 물리 삭제합니다.
- 하드 삭제한 행은 `trash_days` 일 동안 보존 표(`entity_trash`)에 남습니다. 생략하면 `hard_delete: true` 엔티티는 0(보존 안 함), 그 밖은 30일입니다.

```json
{
    "name": "company",
    "trash_days": 90
}
```

## 훅 (Hooks)

훅은 엔티티 이벤트 발생 시 자동으로 실행되는 기능입니다.

### 사용 가능한 훅 타입

`webhook`, `sql`, `procedure`, `entity`, `submit`, `update`, `delete`, `smtp` 를 지원합니다. 알림(문자 · 알림톡 · 친구톡 · 푸시)은 엔티티 서버가 보내지 않습니다 — 앱 서버가 합니다.

**SQL 훅** - 직접 SQL 실행:

```json
{
    "type": "sql",
    "query": "UPDATE todo SET status = ? WHERE seq = ?",
    "params": ["done", "${new.todo_seq}"]
}
```

**Submit 훅** - 다른 엔티티 생성/수정:

```json
{
    "type": "submit",
    "entity": "account_audit",
    "data": {
        "account_seq": "${new.seq}",
        "action": "INSERT"
    }
}
```

**Entity 훅** - 다른 엔티티를 조회해 결과에 붙이기:

```json
{
    "type": "entity",
    "entity": "todo",
    "action": "list",
    "conditions": {
        "user_id": "${new.seq}"
    },
    "assign_to": "todos"
}
```

### 훅 실행 시점

| 이벤트            | 설명                     | 사용 예시                                      |
| ----------------- | ------------------------ | ---------------------------------------------- |
| `before_insert` / `before_update` / `before_delete` | 쓰기 직전 실행 | 검증 (`required: true` 인 훅이 실패하면 중단) |
| `after_insert`    | 데이터 삽입 후 실행      | 감사 로그, 후속 생성                           |
| `after_update`    | 데이터 수정 후 실행      | 변경 이력 기록                                 |
| `after_delete`    | 데이터 삭제 후 실행      | 관련 데이터 정리, 카운터 감소                  |
| `after_get` / `after_find` | 데이터 조회 후 실행 | 관련 데이터 병합 (join 과 유사, 한 단계만)  |
| `after_list`      | 목록 조회 후 실행        | 조회 로그/통계 (항목별 부착은 하지 않음)       |
| `after_list_each` | 목록의 각 항목마다 실행  | 각 항목에 추가 정보 부착 (`entity` 훅)         |

### 템플릿 변수

훅에서 사용 가능한 변수:

- `${new.field}` - 새로 삽입/수정된(또는 조회된) 데이터의 필드. `${new.seq}`, `${new.license_seq}`, `${new.account_seq}` 포함
- `${old.field}` - 수정/삭제 이전 데이터의 필드
- `${target.field}` - `update` 훅에서 `match` 로 찾은 대상 레코드의 필드

**참고**: 자세한 내용은 [Hooks Guide](../docs/data/hooks.md)를 참고하세요.

## 라이선스 스코프란?

### 전역 설정 (권장)

**server.json**에서 전체 시스템의 기본 동작을 설정할 수 있습니다:

**멀티테넌트 SaaS 모드** (기본값):

```json
{
    "global_license_scope": true
}
```

- 라이선스별 데이터 완전 분리
- `license` 엔티티 필수
- 각 라이선스의 `secret_key`로 암호화

**단일 시스템 모드**:

```json
{
    "global_license_scope": false
}
```

- `license` 엔티티 불필요
- 모든 사용자가 동일한 데이터 공유
- `.env`의 `ENCRYPTION_KEY`로 암호화
- 소규모 팀, 내부 시스템에 적합

**개별 엔티티**에서 이 설정을 덮어쓸 수 있습니다:

```json
{
    "name": "shared_config",
    "license_scope": false,
    "fields": {
        "key": { "index": true },
        "value": { "index": true }
    }
}
```

### 멀티테넌트 모드 (license_scope: true)

라이선스별로 데이터가 **완전히 분리**됩니다:

- A 라이선스 사용자는 B 라이선스의 데이터를 볼 수 없습니다
- 멀티테넌트 SaaS 구조에 적합합니다
- **암호화 키**: 각 라이선스의 `secret_key` 사용
- `license` 엔티티 필수

**예시**: `license.json` + `company.json` 조합

- `license`: 라이선스별 계약/만료 관리
- `company`: 각 라이선스가 관리하는 회사 목록 (분리 저장)

### 단일 시스템 모드 (license_scope: false)

라이선스 구분 없이 단일 시스템으로 동작합니다:

- `license` 엔티티 불필요
- 모든 사용자가 동일한 데이터 공유
- **암호화 키**: `.env`의 `ENCRYPTION_KEY` 사용
- 소규모 팀, 내부 시스템에 적합

**설정 우선순위**:

1. 엔티티 개별 설정 (`license_scope`)
2. server.json 전역 설정 (`global_license_scope`)
3. 기본값 (`true`)

예제 파일을 복사하여 수정 후 사용하세요:

```bash
# 서버 실행 시 자동으로 테이블이 생성됩니다
./scripts/run.sh dev
```

## 더 많은 예제

전체 문서는 [Entity Config Guide](../docs/data/entity-config-guide.md)를 참고하세요.
