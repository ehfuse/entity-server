# 엔티티 라우트

`/v1/entity/:entity` 엔드포인트 상세 가이드입니다.

- 공통 인증 헤더 및 `skipHooks` 사용법은 [API 라우트](api-routes.md)를 참조하세요.

<a id="entity-permissions"></a>

## 권한 · 공통 규칙

RBAC 가 켜져 있으면 경로의 동작마다 아래 권한이 필요합니다(`internal/security/rbac.go` `extractPermission`).

| 경로                                          | 필요한 권한                                            |
| --------------------------------------------- | ------------------------------------------------------ |
| `/:entity/meta`                               | `entity:meta`                                          |
| `/:entity/validate`                           | `entity:validate`                                      |
| `/:entity/:seq`, `/:entity/find`              | `entity:read`                                          |
| `/:entity/list`                               | `entity:list`                                          |
| `/:entity/count`                              | `entity:count`                                         |
| `/:entity/query`                              | `entity:query`                                         |
| `/:entity/history/:seq`                       | `entity:history`                                       |
| `/:entity/submit`, `/:entity/batch-submit`    | `entity:create`                                        |
| `/:entity/rollback/:history_seq`              | `entity:rollback`                                      |
| `/:entity/delete/:seq`                        | `entity:delete` (`?purge=true` 는 추가로 `entity:purge`) |
| `/v1/transaction/submit` 의 op                | op 마다 `entity:create`(submit) · `entity:delete`(delete) |
| `/v1/transaction/rollback/:transaction_id`    | `entity:rollback`                                      |

- **경로는 대소문자를 구분합니다.** `/v1/entity/account/LIST` 처럼 대문자로 쓴 동작은 라우트에 없습니다.
- `/:entity/<동작>` 의 동작이 위 표에 없고 숫자(seq)도 아니면 어떤 역할에도 허용하지 않습니다(403).
- **API 키(`X-API-Key`) 요청은 항상 HMAC 서명이 필요합니다.** `/v1/entity/*` 와 `/v1/transaction/*` 모두 서명 대상이며, `Authorization: Bearer` 를 함께 실어도 서명 검사를 건너뛰지 않습니다.
- **사용자 토큰(JWT)으로는 시스템 엔티티 `api_keys` · `rbac_roles` · `license` 를 이 API 로 다룰 수 없습니다**(403 `Entity access denied`). 관리 API(`/v1/admin/roles` · `api-keys` · `licenses`)나 서명된 API 키로 다룹니다.
- 사용자 토큰의 저장(`submit` · `batch-submit` · `transaction/submit`)에서
    - 본문의 `license_seq` 가 토큰의 라이선스와 다르면 403 입니다(`admin:licenses` 권한이 있으면 허용).
    - `account` 의 `rbac_role` 을 쓰려면 `admin:accounts` 권한이 필요합니다(자기 행에 지금 역할을 그대로 되보내는 것은 허용).
- 단건 저장 · 수정 · 삭제는 요청 하나가 **한 DB 트랜잭션**(격리 수준 READ COMMITTED)입니다. 실패하면 data 행 · 인덱스 행 · SQL 훅의 결과가 함께 되돌려지고, `after_*` 웹훅은 커밋 뒤에 나갑니다.
- 응답 JSON 의 키 순서는 정렬되지 않습니다(저장된 순서 그대로). 키 순서에 기대지 마세요.

<a id="summary"></a>

## 목록

| No. | 항목                                                       | 메서드     | 경로                                       |
| --- | ---------------------------------------------------------- | ---------- | ------------------------------------------ |
| 1   | [메타데이터 조회](#entity-meta)                            | `POST/GET` | `/v1/entity/:entity/meta`                  |
| 2   | [데이터 검증](#entity-validate)                            | `POST/GET` | `/v1/entity/:entity/validate`              |
| 3   | [단건 조회](#entity-get)                                   | `POST/GET` | `/v1/entity/:entity/:seq`                  |
| 3.5 | [조건 기반 단건 조회](#entity-find)                        | `POST`     | `/v1/entity/:entity/find`                  |
| 4   | [목록 조회](#entity-list)                                  | `POST/GET` | `/v1/entity/:entity/list`                  |
| 5   | [조건 기반 개수 조회](#entity-count)                       | `POST/GET` | `/v1/entity/:entity/count`                 |
| 6   | [커스텀 SQL 쿼리](#entity-query)                           | `POST/GET` | `/v1/entity/:entity/query`                 |
| 7   | [변경 이력 조회](#entity-history)                          | `POST/GET` | `/v1/entity/:entity/history/:seq`          |
| 8   | [신규 생성](#entity-submit-create)                         | `POST`     | `/v1/entity/:entity/submit`                |
| 9   | [Submit 기반 생성/수정 (Upsert)](#entity-submit-upsert)    | `POST`     | `/v1/entity/:entity/submit`                |
| 9.5 | [배치 생성/수정](#entity-batch-submit)                     | `POST`     | `/v1/entity/:entity/batch-submit`          |
| 10  | [히스토리 기준 트랜잭션 롤백](#entity-rollback-by-history) | `POST`     | `/v1/entity/:entity/rollback/:history_seq` |
| 11  | [삭제](#entity-delete)                                     | `POST`     | `/v1/entity/:entity/delete/:seq`           |

**트랜잭션 API** (`/v1/transaction`)

| No. | 항목                               | 메서드 | 경로                                       |
| --- | ---------------------------------- | ------ | ------------------------------------------ |
| T1  | [트랜잭션 ID 발급](#tx-start)      | `POST` | `/v1/transaction/start`                    |
| T1.5 | [op 목록 일괄 실행](#tx-submit)   | `POST` | `/v1/transaction/submit`                   |
| T2  | [트랜잭션 커밋](#tx-commit)        | `POST` | `/v1/transaction/commit/:transaction_id`   |
| T3  | [트랜잭션 전체 롤백](#tx-rollback) | `POST` | `/v1/transaction/rollback/:transaction_id` |

---

<a id="entity-meta"></a>

### 1. 메타데이터 조회

엔티티 설정 정보를 조회합니다.

**엔드포인트**: `POST/GET /v1/entity/:entity/meta`

**요청 예시**:

```bash
curl http://localhost:47200/v1/entity/account/meta
```

**응답**:

```json
{
    "ok": true,
    "data": {
        "name": "user",
        "required": ["name", "email"],
        "index": [
            { "name": "name", "type": "string" },
            { "name": "email", "type": "string" }
        ]
    }
}
```

---

<a id="entity-validate"></a>

### 2. 데이터 검증

실제 저장 없이 유효성만 검증합니다.

**엔드포인트**: `POST/GET /v1/entity/:entity/validate`

**요청 본문**:

```json
{
    "name": "홍길동",
    "email": "hong@example.com"
}
```

**응답**:

```json
{
    "ok": true,
    "valid": true
}
```

---

<a id="entity-get"></a>

### 3. 단건 조회

일련번호로 엔티티를 조회합니다.

**엔드포인트**: `POST/GET /v1/entity/:entity/:seq`

**쿼리 파라미터**:

- `skipHooks` (boolean, default: false) - true일 경우 훅 실행 건너뛰기

**요청 예시**:

```bash
curl http://localhost:47200/v1/entity/account/1
```

**응답**:

```json
{
    "ok": true,
    "data": {
        "seq": 1,
        "name": "홍길동",
        "email": "hong@example.com",
        "created_time": "2026-01-01 00:00:00"
    }
}
```

---

<a id="entity-find"></a>

### 3.5. 조건 기반 단건 조회

조건(conditions)을 본문으로 전달하여 첫 번째 일치 레코드를 조회합니다.  
`data` 컬럼을 **항상 완전히 복호화**하여 반환합니다.

**엔드포인트**: `POST /v1/entity/:entity/find`

**쿼리 파라미터**:

- `skipHooks` (boolean, default: false) - true일 경우 훅 실행 건너뛰기

**요청 본문** (JSON 객체):

```json
{
    "email": "hong@example.com"
}
```

**요청 예시**:

```bash
curl -X POST http://localhost:47200/v1/entity/account/find \
  -H 'Content-Type: application/json' \
  -d '{"email":"hong@example.com"}'
```

**응답 (성공)**:

```json
{
    "ok": true,
    "data": {
        "seq": 1,
        "name": "홍길동",
        "email": "hong@example.com",
        "passwd": "...",
        "created_time": "2026-01-01 00:00:00"
    }
}
```

**응답 (미발견)** — HTTP 404:

```json
{ "ok": false, "message": "entity not found" }
```

↑ [목록으로 이동](#summary)

---

<a id="entity-list"></a>

### 4. 목록 조회

페이지네이션 기반 목록을 조회합니다.

**엔드포인트**: `POST/GET /v1/entity/:entity/list`

**쿼리 파라미터**:

- `page` (int, default: 1) - 페이지 번호
- `limit` (int, default: 20) - 페이지당 항목 수. **사용자 토큰(JWT) 요청은 최대 1000**(엔티티 설정 `max_limit` 이 더 작으면 그 값)으로 잘립니다. 서명된 API 키 요청에는 상한이 없습니다.
- `skip_count` (boolean, default: false) - true 면 전체 건수를 세지 않습니다. 응답의 `total` 은 `-1` 입니다(건수가 필요 없는 폴링 · 무한 스크롤용)
- `order_by` (string, 선택) - 정렬 필드 (예: `email` 오름차순, `-email` 내림차순)
- `fields` (string, 선택) - 반환할 필드 목록. **미지정 시 인덱스 필드만 반환** (빠름). `*` 지정 시 전체 필드 반환 (복호화 수행). 특정 필드명을 쉼표로 구분하여 지정 가능
- `skipHooks` (boolean, default: false) - true일 경우 훅 실행 건너뛰기

**요청 본문** (조건 필터):

```json
{
    "active": true,
    "role": "admin"
}
```

**조건 연산자**:

조건 키에 연산자를 지정하지 않으면 값 타입에서 자동 추론합니다.

| 지정 방식     | 예시                                                                     |
| ------------- | ------------------------------------------------------------------------ |
| **자동 추론** | `"name": "홍%"` → LIKE, `"ids": [1,2]` → IN, `"deleted": null` → IS NULL |
| **붙여쓰기**  | `"age>=": 20`, `"age<": 40`, `"name!=": "홍"`                            |
| **띄어쓰기**  | `"age >=": 20`, `"status not in": ["x"]`, `"memo is null": true`         |

지원 연산자: `=` `!=` `>` `>=` `<` `<=` `LIKE` `IN` `NOT IN` `IS NULL` `IS NOT NULL`

```json
{
    "age>=": 20,
    "age<": 40,
    "name": "홍%",
    "status": ["active", "pending"],
    "status not in": ["deleted"],
    "deleted_at": null
}
```

**필드 선택 예시**:

```bash
# 인덱스 필드만 반환 (기본값, 복호화 불필요, 가장 빠름)
GET /v1/entity/account/list

# 전체 필드 반환 (복호화 수행)
GET /v1/entity/account/list?fields=*

# 특정 인덱스 필드만 반환 (복호화 불필요)
GET /v1/entity/account/list?fields=email,active

# 특정 일반 필드 반환 (복호화 수행)
GET /v1/entity/account/list?fields=name,email
```

> **성능 최적화**:
>
> - 기본값(미지정): 인덱스 필드만 반환, 복호화 건너뛰기 → 가장 빠름
> - `fields=*`: 전체 필드 반환 (복호화 수행)
> - 인덱스 필드만 지정해도 자동으로 복호화 건너뛰기
> - `seq`, `created_time`, `updated_time`, `license_seq`는 항상 포함
>
> **필드 검증**: 존재하지 않는 필드를 요청하면 에러 발생

**응답**:

```json
{
    "ok": true,
    "data": {
        "total": 100,
        "page": 1,
        "limit": 20,
        "items": [{ "seq": 1, "name": "홍길동", "email": "hong@example.com" }]
    }
}
```

> `?skip_count=true` 로 부르면 `total` 은 `-1` 입니다.

---

<a id="entity-count"></a>

### 5. 조건 기반 개수 조회

`list`와 동일한 조건 규칙(index/hash/unique + `seq`)으로 레코드 수를 조회합니다.

**엔드포인트**: `POST/GET /v1/entity/:entity/count`

**요청 본문** (조건 필터, 선택):

```json
{
    "active": true,
    "role": "admin"
}
```

**응답**:

```json
{
    "ok": true,
    "count": 42
}
```

---

<a id="entity-query"></a>

### 6. 커스텀 SQL 쿼리

엔티티 인덱스 테이블을 대상으로 JOIN을 포함한 SELECT 쿼리를 직접 실행할 수 있습니다.

**엔드포인트**: `POST/GET /v1/entity/:entity/query`

**요청 본문**:

```json
{
    "sql": "SELECT o.data_seq, o.status, g.name FROM orders o JOIN goods g ON o.goods_id = g.data_seq WHERE o.status = ?",
    "params": ["pending"],
    "limit": 100
}
```

**파라미터**:

- `sql` (string, 필수) - SELECT 쿼리문
- `params` (array, 선택) - SQL의 `?` 플레이스홀더에 바인딩할 값 배열
- `limit` (int, 선택) - 결과 제한 (최대 1000). 사용자 토큰(JWT) 요청은 `limit` 을 주지 않아도 항상 1000행에서 잘립니다

> **보안 주의**: 사용자 입력값을 SQL에 포함할 때는 반드시 `params`를 사용하세요 (SQL Injection 방지).

#### 테이블명 자동 치환 규칙

`FROM goods` 또는 `JOIN goods`처럼 테이블명을 사용할 때, 서버는 아래 순서로 처리합니다.

1. **실제 DB 테이블 존재 확인** — DB에 `goods` 테이블이 실제로 존재하면 그대로 `goods`를 사용합니다.
2. **엔티티 인덱스 테이블로 치환** — `goods` 테이블이 없으면 `goods` 엔티티의 인덱스 테이블(`entity_idx_goods`)로 치환합니다.

위 예시에서:

- `orders` → DB에 없으면 `entity_idx_orders`로 치환
- `goods` → DB에 실제로 존재하면 `goods` 그대로 사용 (치환 없음)

#### 제약사항 (모든 호출자)

- SELECT 쿼리만 허용. `;`(여러 문장), 널 바이트, 실행 주석(`/*! … */` · `/*M! … */`)은 거부
- `DROP` · `DELETE` · `UPDATE` · `INSERT` · `CREATE` · `ALTER` · `TRUNCATE` · `EXEC` · `EXECUTE` · `CALL` · `GRANT` · `REVOKE` 낱말 거부
- `SELECT … INTO`(공백 · 줄바꿈 · 주석을 끼운 변형 포함) 거부
- `LOAD_FILE()` · `SLEEP()` · `BENCHMARK()` · `GET_LOCK()`(백틱으로 감싼 이름 포함), `information_schema` · `performance_schema` · `mysql.` 참조 거부
- 엔티티(치환 대상)의 WHERE/ON 조건 필드는 **인덱스/해시/유니크 필드**만 허용 — 실제 DB 테이블 참조 시에는 제한 없음
- SELECT 절에 `*` 를 쓰면 인덱스 테이블의 컬럼만 그대로 반환합니다(data 필드 복호화 없음)
- 거부되면 HTTP 400 과 사유 메시지를 반환합니다

#### 사용자 토큰(JWT) 요청의 추가 제한

서명된 API 키(앱 서버)의 질의는 위 제약만 받습니다. 사용자 토큰으로 보낸 질의는 **허용한 꼴만** 받고, 자기 라이선스의 행만 보입니다.

- FROM 절은 `표 [AS 별칭] { [INNER|LEFT|RIGHT|CROSS|NATURAL [OUTER]] JOIN 표 [AS 별칭] [ON 조건 | USING (...)] }` 꼴만 허용. FROM 절은 하나뿐이어야 합니다
- 표 이름은 **엔티티 이름**만 허용 — 실제 DB 테이블 직접 참조, 스키마 접두어(`db.table`), 시스템 엔티티(`api_keys` · `rbac_roles` · `license`)는 거부
- 서브쿼리(중첩 SELECT), 콤마 조인, `UNION` · `INTERSECT` · `EXCEPT` · `WITH` · `STRAIGHT_JOIN` · `PARTITION` · `FOR` · `LOCK` · `USE` · `FORCE` · `IGNORE` · `TABLE` · `VALUES` · `ROW` · `WINDOW` · `OVER` · `LATERAL` · `JSON_TABLE` · `RECURSIVE` 거부
- 문자열 밖의 주석(`--` · `/* */` · `#`), 백틱, `@`, `;`, `\`, 비-ASCII 글자 거부
- 함수는 허용 목록만 — 집계(`COUNT` · `SUM` · `AVG` · `MIN` · `MAX` · `GROUP_CONCAT`), 널 처리(`COALESCE` · `IFNULL` · `NULLIF` · `IF` · `ISNULL` · `GREATEST` · `LEAST`), 문자열(`CONCAT` · `CONCAT_WS` · `LOWER` · `UPPER` · `TRIM` · `LTRIM` · `RTRIM` · `LENGTH` · `CHAR_LENGTH` · `SUBSTRING` · `SUBSTR` · `LEFT` · `RIGHT` · `REPLACE` · `LPAD` · `RPAD` · `INSTR` · `LOCATE` · `FIND_IN_SET`), 숫자(`ROUND` · `FLOOR` · `CEIL` · `CEILING` · `ABS` · `TRUNCATE`), 날짜(`DATE` · `TIME` · `DATE_FORMAT` · `YEAR` · `MONTH` · `DAY` · `HOUR` · `MINUTE` · `SECOND` · `WEEK` · `WEEKDAY` · `DAYOFWEEK` · `QUARTER` · `NOW` · `CURDATE` · `CURTIME` · `DATEDIFF` · `TIMESTAMPDIFF` · `DATE_ADD` · `DATE_SUB` · `ADDDATE` · `SUBDATE` · `LAST_DAY` · `STR_TO_DATE` · `UNIX_TIMESTAMP` · `FROM_UNIXTIME`), 변환(`CAST` · `CONVERT`), JSON(`JSON_EXTRACT` · `JSON_UNQUOTE` · `JSON_VALUE` · `JSON_CONTAINS` · `JSON_LENGTH`)
- 민감 필드 이름(`passwd` · `temp_password_hash` · `temp_password_issued_time` · `totp_secret` · `totp_recovery_codes` · `secret_key` · `hmac_secret` · `key_value`)과 `__es_` 로 시작하는 이름은 쓸 수 없습니다
- 라이선스 범위가 있는 엔티티는 표 참조마다 호출자 라이선스의 행만 담은 파생 표로 바뀝니다(data 필드 복호화도 자기 라이선스의 행만)
- 결과는 항상 최대 1000행

#### SELECT 필드 규칙

| 참조 대상         | SELECT 필드 규칙                                       |
| ----------------- | ------------------------------------------------------ |
| 실제 DB 테이블    | 모든 컬럼 선택 가능                                    |
| 엔티티(치환 대상) | 인덱스 필드는 그대로 / data 필드는 자동 복호화 후 반환 |

엔티티의 비인덱스 필드(data 내 필드)를 SELECT하면 내부적으로 data blob을 복호화하여 해당 값을 반환합니다.

**응답**:

```json
{
    "ok": true,
    "data": {
        "items": [{ "data_seq": 1, "status": "pending", "name": "상품A" }],
        "count": 1
    }
}
```

---

<a id="entity-history"></a>

### 7. 변경 이력 조회

엔티티의 수정 이력을 조회합니다.

**엔드포인트**: `POST/GET /v1/entity/:entity/history/:seq`

**쿼리 파라미터**:

- `page` (int, default: 1)
- `limit` (int, default: 50)

> 사용자 토큰(JWT) 요청은 그 행이 자기 라이선스의 것이어야 합니다. 다른 라이선스의 행(또는 없는 행)은 404 입니다. 이력이 꺼진 엔티티는 400 입니다.

**응답**:

```json
{
    "ok": true,
    "data": {
        "total": 3,
        "page": 1,
        "limit": 50,
        "items": [
            {
                "seq": 10,
                "action": "INSERT",
                "data_snapshot": { "name": "홍길동", "email": "hong@example.com" },
                "changed_by": 2,
                "changed_time": "2026-01-01 12:00:00"
            },
            {
                "seq": 15,
                "action": "UPDATE",
                "data_snapshot": { "name": "홍길동", "email": "hong@example.com" },
                "changed_by": 2,
                "changed_time": "2026-01-02 09:30:00"
            }
        ]
    }
}
```

> `data_snapshot`은 **after 통일 모델**을 따릅니다.
>
> - `INSERT` / `UPDATE`: 변경 **후** 데이터 (after — revision 결과)
> - `DELETE_SOFT`: 삭제 **직전** 데이터 (before — tombstone, 복원에 사용)
> - 하드 삭제는 이력을 남기지 않습니다(`DELETE_HARD` 이력 없음). 하드 삭제한 행과 그 이력은 보존 표(`entity_trash`)로 옮겨집니다 — [삭제](#entity-delete) 참조  
>   상세 내용은 [History · Revision · Rollback](../data/history-revision-guide.md)를 참조하세요.

---

<a id="entity-submit-create"></a>

### 8. 신규 생성

새로운 엔티티를 생성합니다.

**엔드포인트**: `POST /v1/entity/:entity/submit`

**쿼리 파라미터**:

- `skipHooks` (boolean, default: false) - true일 경우 훅 실행 건너뛰기

**요청 본문**:

```json
{
    "name": "홍길동",
    "email": "hong@example.com",
    "active": true
}
```

**응답**:

```json
{
    "ok": true,
    "seq": 1
}
```

---

<a id="entity-submit-upsert"></a>

### 9. Submit 기반 Upsert (생성/수정)

`submit`은 일련번호(`seq`)가 있으면 수정, 없으면 생성합니다. 또한 `seq` 없는 요청에서 unique 기준 중복이 감지되면 수정으로 처리됩니다. `seq` 를 지정한 수정이 **다른 행**의 unique 값과 부딪히면 오류로 끝납니다.

본문에 `"update_mode": "partial"` 과 `seq` 를 함께 실으면 빠른 부분 수정 경로를 먼저 시도합니다(안전 조건이 깨지면 일반 수정으로 자동 전환). `update_mode` 는 저장되지 않는 메타 파라미터입니다.

`read_only` 엔티티는 403 입니다.

**엔드포인트**: `POST /v1/entity/:entity/submit`

**쿼리 파라미터**:

- `skipHooks` (boolean, default: false) - true일 경우 훅 실행 건너뛰기

**요청 본문** (신규):

```json
{
    "name": "홍길동",
    "email": "hong@example.com"
}
```

**요청 본문** (수정):

```json
{
    "seq": 1,
    "name": "홍길순",
    "email": "hong@example.com"
}
```

**응답**:

```json
{
    "ok": true,
    "seq": 1
}
```

---

<a id="entity-batch-submit"></a>

### 9.5. 배치 생성/수정

여러 엔티티 레코드를 한 번의 요청으로 일괄 생성/수정합니다. 각 항목은 단건 `submit`과 동일한 Upsert 규칙을 따릅니다.

**엔드포인트**: `POST /v1/entity/:entity/batch-submit`

**쿼리 파라미터**:

- `skipHooks` (boolean, default: false) - true일 경우 훅 실행 건너뛰기

**요청 본문**:

```json
{
    "items": [
        { "name": "홍길동", "email": "hong@example.com" },
        { "seq": 1, "name": "홍길순", "email": "hong@example.com" }
    ]
}
```

**응답**:

```json
{
    "ok": true,
    "results": [
        { "ok": true, "seq": 2 },
        { "ok": true, "seq": 1 }
    ],
    "success_count": 2,
    "failure_count": 0
}
```

**개별 항목 실패 시**:

```json
{
    "ok": true,
    "results": [
        { "ok": true, "seq": 2 },
        { "ok": false, "error": "required field missing: email" }
    ],
    "success_count": 1,
    "failure_count": 1
}
```

> **참고**: 개별 항목의 실패가 다른 항목에 영향을 주지 않습니다. 최상위 `ok`는 요청 자체의 성공 여부를 나타내고, 각 항목의 처리 결과는 `results` 배열에서 확인합니다.
>
> 필요한 권한은 `entity:create` 입니다. 사용자 토큰 요청에서 어느 항목이든 `license_seq` 불일치 · `rbac_role` 변경 가드에 걸리면 아무것도 저장하지 않고 요청 전체가 403(`items[N] …`)입니다.

---

<a id="entity-rollback-by-history"></a>

### 10. 히스토리 기준 트랜잭션 롤백

해당 히스토리 레코드의 `transaction_id`를 조회해 트랜잭션 단위로 롤백합니다.

**엔드포인트**: `POST /v1/entity/:entity/rollback/:history_seq`

**요청 예시**:

```bash
curl -X POST http://localhost:47200/v1/entity/account/rollback/10
```

- 필요한 권한: `entity:rollback`. 이력이 꺼진 엔티티는 400 입니다.
- 사용자 토큰(JWT) 요청은 그 트랜잭션이 건드린 라이선스 범위 행이 **전부 자기 라이선스**여야 합니다. 아니면 403 입니다.
- 롤백은 data 뿐 아니라 인덱스 칸(그때의 `idx_snapshot`)과 검색 토큰까지 되돌리고 캐시를 비웁니다.
- 하드 삭제된 행은 이력으로 되살리지 않습니다 — 보존 표에서 복구합니다(`POST /v1/admin/trash/:seq/restore`).

**응답**:

```json
{
    "ok": true,
    "transaction_id": "TX202602150001",
    "rolled_back_count": 2,
    "source_entity": "user",
    "source_history_seq": 10
}
```

---

<a id="tx-start"></a>

### T1. 트랜잭션 ID 발급

새 트랜잭션 ID를 생성하여 반환합니다. 여러 요청을 하나의 revision 그룹으로 묶을 때 사용합니다.

**엔드포인트**: `POST /v1/transaction/start`

**응답**:

```json
{
    "ok": true,
    "transaction_id": "TX-20260201-abc123"
}
```

발급받은 ID를 이후 `submit` · `delete` 요청의 `X-Transaction-ID` 헤더에 넣으면 그 요청들은 바로 실행되지 않고 큐에 쌓입니다(응답 `{"ok": true, "queued": true, "seq": "$tx.N"}` — `$tx.N` 을 뒤 op 의 필드 값에 넣으면 커밋 때 실제 seq 로 치환됩니다).

> `/v1/transaction/*` 는 API 키 요청이면 HMAC 서명이 필요하고, 쿠키 인증만으로는 부를 수 없습니다.
> 사용자 토큰(JWT) 요청은 **다른 계정이 연 대기 트랜잭션**에 op 를 끼워 넣거나 커밋 · 폐기할 수 없습니다(403 `transaction belongs to another account`).

---

<a id="tx-submit"></a>

### T1.5. op 목록 일괄 실행

요청 본문의 op 목록을 큐를 거치지 않고 그 자리에서 단일 DB 트랜잭션으로 실행합니다(start/commit 왕복 없이 요청 한 번). 하나라도 실패하면 전체 ROLLBACK 됩니다.

**엔드포인트**: `POST /v1/transaction/submit`

**요청 본문**:

```json
{
    "ops": [
        { "entity": "order", "action": "submit", "data": { "title": "주문" } },
        { "entity": "order_item", "data": { "order_seq": "$tx.0", "qty": 2 } },
        { "entity": "cart", "action": "delete", "seq": 12, "hard": false }
    ]
}
```

- `action` 은 `submit`(기본) 또는 `delete`. 그 밖의 값은 400
- `data` 안의 `"$tx.{i}"` 는 i 번째 op 의 결과 seq 로 치환됩니다
- 모든 op 는 같은 DB 그룹의 엔티티여야 합니다(아니면 400). `read_only` 엔티티는 403
- op 마다 호출자의 권한(`entity:create` · `entity:delete`)과 엔티티 접근 범위, `license_seq` · `rbac_role` 가드를 확인합니다. 걸리면 403(`op[N] …`)

**응답**:

```json
{
    "ok": true,
    "results": [
        { "entity": "order", "action": "submit", "seq": 55 },
        { "entity": "order_item", "action": "submit", "seq": 101 },
        { "entity": "cart", "action": "delete", "seq": 12 }
    ]
}
```

> 이 경로로 쓴 이력에는 `transaction_id` 가 붙지 않아 `transaction/rollback/:transaction_id` 로 되돌릴 수 없습니다.

---

<a id="tx-commit"></a>

### T2. 트랜잭션 커밋

큐에 쌓인 모든 작업을 단일 DB 트랜잭션으로 일괄 실행합니다. 하나라도 실패하면 전체 ROLLBACK됩니다.

**엔드포인트**: `POST /v1/transaction/commit/:transaction_id`

**요청 예시**:

```bash
curl -X POST http://localhost:47200/v1/transaction/commit/TX-20260201-abc123
```

**응답**:

```json
{
    "ok": true,
    "results": [
        { "entity": "order", "action": "submit", "seq": 55 },
        { "entity": "inventory", "action": "delete", "seq": 12 }
    ]
}
```

> 트랜잭션 큐의 TTL은 5분입니다(op 를 추가할 때마다 갱신). 5분 이내에 커밋하지 않으면 자동 만료되고 커밋은 404 입니다. 커밋 실패는 500 입니다.
> 다중 op 트랜잭션도 격리 수준 READ COMMITTED 로 실행됩니다.

---

<a id="tx-rollback"></a>

### T3. 트랜잭션 전체 롤백

transaction_id가 같은 모든 history 레코드를 찾아 모든 엔티티에 걸쳐 한 번에 롤백합니다.
SQL 경로에서는 **단일 트랜잭션 all-or-nothing**으로 처리되어, 복원 대상 중 하나라도 복원할 수 없으면 롤백 전체가 실패(500)하고 아무것도 변경되지 않습니다.

> 참고: 큐에 남아 있는(아직 commit 전) 트랜잭션은 단순히 큐를 폐기합니다. 이 엔드포인트의 history 기반 보상 롤백은 이미 commit된(또는 구버전 saga) 트랜잭션에 적용됩니다.

**엔드포인트**: `POST /v1/transaction/rollback/:transaction_id`

- 필요한 권한: `entity:rollback`
- 사용자 토큰(JWT) 요청은 다른 계정이 연 대기 트랜잭션을 폐기할 수 없고(403), 이력 기반 롤백은 그 트랜잭션이 건드린 라이선스 범위 행이 전부 자기 라이선스여야 합니다(아니면 403).
- 하드 삭제된 행은 이력으로 되살리지 않습니다 — 롤백이 실패하며 보존 표 복구(`POST /v1/admin/trash/:seq/restore`)를 안내합니다.

**요청 예시**:

```bash
curl -X POST http://localhost:47200/v1/transaction/rollback/TX-20260201-abc123
```

**응답**:

```json
{
    "ok": true,
    "transaction_id": "TX-20260201-abc123",
    "rolled_back": [
        {
            "entity": "order",
            "data_seq": 55,
            "action": "DELETE (rollback INSERT)",
            "history_seq": 201
        },
        {
            "entity": "inventory",
            "data_seq": 12,
            "action": "RESTORE (rollback UPDATE)",
            "history_seq": 202
        }
    ],
    "rolled_back_count": 2
}
```

> 롤백 메커니즘 상세는 [History · Revision · Rollback](../data/history-revision-guide.md)를 참조하세요.

↑ [목록으로 이동](#summary)

---

<a id="entity-delete"></a>

### 11. 삭제

엔티티를 삭제합니다 (소프트 삭제 또는 하드 삭제).

**엔드포인트**: `POST /v1/entity/:entity/delete/:seq`

**쿼리 파라미터**:

- `hard` (boolean, default: false) - true일 경우 완전 삭제(하드 삭제). 엔티티 설정이 `hard_delete: true` 면 항상 하드 삭제
- `purge` (boolean, default: false) - true일 경우 보존 표를 거치지 않고 즉시 파기. **서명된 API 키 요청과 `entity:purge` 권한이 있는 사용자만** 가능(없으면 403)
- `skipHooks` (boolean, default: false) - true일 경우 훅 실행 건너뛰기

**하드 삭제 보존**:

- 하드 삭제한 행은 지우기 직전에 data · 인덱스 · 검색 토큰 · 이력이 보존 표 `entity_trash` 로 옮겨집니다(삭제와 같은 트랜잭션). 보관 기간이 지나면 보존 표에서도 지워집니다.
- 보관 일수는 엔티티 설정 `trash_days`. 없으면 `hard_delete: true` 엔티티는 0(보존 안 함), 그 밖(`?hard=true` 로 지운 경우)은 30일입니다.
- 목록 · 복구 · 기간 지난 것 파기는 관리 API `/v1/admin/trash`(권한 `admin:trash`) — [관리자 라우트](admin-routes.md) 참조.
- 하드 삭제는 이력 표에 `DELETE_HARD` 를 남기지 않습니다.
- 삭제 뒤 `after_delete` 훅이 실행됩니다(소프트 · 하드 · index-only 모두. 훅 실패는 경고만 남고 삭제는 성공).
- `read_only` 엔티티는 403 입니다.

**응답** (`deleted` 는 삭제한 행의 seq):

```json
{
    "ok": true,
    "deleted": 1
}
```

↑ [목록으로 이동](#summary)

---

## 관련 문서

- [관리자 라우트](admin-routes.md)
- [API 라우트](api-routes.md)
- [파일 라우트](files-routes.md)
- [Join 가이드](join-routes.md)
- [SMTP 라우트](smtp-routes.md)

## 다음 문서

- [엔티티 설정](../data/entity-config-guide.md)
- [이력 · 리비전 · 롤백](../data/history-revision-guide.md)
- [목록으로 돌아가기](../README.md)
