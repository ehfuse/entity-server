# Join 가이드

Entity Server에서 엔티티 간 조인을 수행하는 방법을 설명합니다.

## 목차

- [조인 방식 개요](#조인-방식-개요)
- [자동 인덱스 조인](#자동-인덱스-조인)
- [커스텀 SQL 조인](#커스텀-sql-조인)
- [제약사항](#제약사항)
- [사용 예시](#사용-예시)

---

## 조인 방식 개요

Entity Server는 두 가지 조인 방식을 제공합니다:

| 방식                 | 사용 시점      | 장점                            | 제약사항                       |
| -------------------- | -------------- | ------------------------------- | ------------------------------ |
| **자동 인덱스 조인** | List API 호출  | 자동으로 최적화된 조인 수행     | 단일 엔티티의 검색 조건만 가능 |
| **커스텀 SQL 조인**  | Query API 호출 | 복잡한 조인 구문 직접 작성 가능 | 조건은 인덱스 필드만 사용 가능 |

---

## 자동 인덱스 조인

### 동작 원리

List API는 데이터 테이블(`entity_data_*`)과 인덱스 테이블(`entity_idx_*`)을 자동으로 INNER JOIN합니다. 검색 조건 · 정렬 · 기본 응답 필드(인덱스 필드)가 모두 인덱스 테이블에 있기 때문입니다.

**API 호출 예시**:

```bash
POST /v1/entity/account/list
Content-Type: application/json

{
    "status": "active",
    "email": "hong@example.com"
}
```

**내부적으로 생성되는 쿼리**:

```sql
-- 내부적으로 생성되는 쿼리 (fields 미지정 — 인덱스 필드만, data 컬럼은 읽지 않음)
SELECT d.seq, d.license_seq, d.created_time, d.updated_time,
       i.email_hash AS email, i.status AS status, ...   -- 인덱스 필드들
FROM entity_data_account d
INNER JOIN entity_idx_account i ON i.data_seq = d.seq
WHERE d.license_seq = ?            -- license_scope 엔티티일 때
    AND i.status = ?
    AND i.email_hash = ?           -- hash 필드는 <field>_hash 컬럼, 값은 해시로 바꿔 비교
    AND i.deleted_time IS NULL
ORDER BY d.seq ASC
LIMIT ? OFFSET ?
```

### 언제 사용되는가?

- **일반 엔티티(소프트 삭제)**: 조건 유무와 관계없이 항상 Data + Index 테이블 INNER JOIN (삭제 여부도 `i.deleted_time IS NULL` 로 판정)
- **`hard_delete: true` 엔티티**: `fields=*` 이고 조건 · 인덱스 필드 정렬이 없을 때만 Data 테이블 단독 조회. 조건이 있거나, 인덱스 필드로 정렬하거나, 인덱스 필드만 반환하는 경우(기본)는 JOIN
- **`index_table_only: true` 엔티티**: 인덱스 테이블만 조회 (JOIN 없음)

### 성능 고려사항

**Index 테이블 활용**:

- 검색 조건이 있는 필드는 반드시 인덱스 필드(`index` · `hash` · `unique`) 또는 `search: true` 필드여야 함
- 인덱스에 없는 필드로 검색하면 스캔하지 않고 **에러**(`condition field '<필드>' is not indexed`)를 반환. `encrypt: true` 필드도 비교 조건으로 쓸 수 없음

**정렬 최적화**:

- `order_by`가 index 필드면 해당 컬럼으로 정렬 (쉼표 · 공백으로 여러 필드 지정 가능, 필드마다 `-`/`+` 접두사)
- `order_by`가 없으면 `seq` 오름차순으로 정렬
- `order_by`가 인덱스 필드가 아니면 **에러**(`order field '<필드>' is not indexed`)
- `-` 접두사로 내림차순 지정 (`order_by=-email` → 이메일 내림차순)

**필드 선택 최적화**:

- `fields` 파라미터로 필요한 필드만 요청하면 네트워크 전송량 감소
- **기본값(미지정) 또는 `fields=@indexes`**: 인덱스 필드만 반환 (복호화 건너뛰기, 가장 빠름)
- **`fields=*`**: 전체 필드 반환 (복호화 수행)
- **특정 필드 지정**: `?fields=email,status,rbac_role` - 해당 필드만 반환, 모두 인덱스 필드면 복호화 건너뛰기
- `seq`, `created_time`, `updated_time`, `license_seq`는 항상 포함
- **검증**: 존재하지 않는 필드 요청 시 에러 발생

**`fields` 미지정 시 동작 요약**:

- 반환 범위: 인덱스 선언 필드 + 기본 메타 필드(`seq`, `created_time`, `updated_time`, `license_seq`)
- 처리 방식: data 컨럼 복호화 생람 (빠름)
- 전체 필드 반환이 필요하면 `fields=*` 명시

### 예시

**엔티티 설정** (`entities/System/Auth/account.json`):

```json
{
    "name": "account",
    "fields": {
        "email": { "index": true, "hash": true, "type": "email", "required": true, "unique": true },
        "status": { "index": true, "type": ["active", "inactive", "blocked"] },
        "rbac_role": { "index": true, "type": ["admin", "editor", "viewer"] }
    }
}
```

**API 요청**:

```bash
POST /v1/entity/account/list
Content-Type: application/json

{
    "status": "active",
    "email": "hong@example.com"
}
```

**쿼리 파라미터**:

- `page=1`
- `limit=20`
- `order_by=email` (선택, 오름차순)
- `order_by=-email` (선택, 내림차순)
- `fields=email,status` (선택, 특정 필드만)
- `fields=*` (선택, 전체 필드 반환, 복호화 수행)

**내부 생성 쿼리**:

```sql
-- order_by=email, fields=email,status 일 때
SELECT d.seq, d.license_seq, d.created_time, d.updated_time,
       i.email_hash AS email, i.status AS status
FROM entity_data_account d
INNER JOIN entity_idx_account i ON i.data_seq = d.seq
WHERE d.license_seq = ?
    AND i.status = 'active'
    AND i.email_hash = '<hong@example.com 의 SHA-256>'
    AND i.deleted_time IS NULL
ORDER BY i.email_hash ASC
LIMIT 20 OFFSET 0
```

---

## 커스텀 SQL 조인

### 동작 원리

Query API를 사용하여 여러 엔티티의 인덱스 테이블을 직접 조인할 수 있습니다.

**핵심 특징**:

- 엔티티명을 인덱스 테이블(`entity_idx_<엔티티>`)로 자동 변환
- WHERE/JOIN ON 조건 필드는 인덱스 필드만 허용
- SELECT 필드는 인덱스 필드는 즉시 반환, 일반 필드는 결과 단계에서 복호화해 채움

### 엔티티명 변환 규칙

SQL에서 사용하는 엔티티명은 자동으로 인덱스 테이블명으로 변환됩니다:

| SQL에서 사용  | 실제 테이블명            |
| ------------- | ------------------------ |
| `user`        | `entity_idx_user`        |
| `company`     | `entity_idx_company`     |
| `user_device` | `entity_idx_user_device` |

> 서명된 API 키 요청에서는 같은 이름의 **실제 DB 테이블**이 있으면 변환하지 않고 그 테이블을 그대로 씁니다(모든 컬럼 허용, 복호화 없음).
> 사용자 토큰(JWT) 요청에서는 엔티티 이름만 받으며(실제 테이블 직접 참조 불가), 라이선스 범위가 있는 엔티티는 호출자 라이선스의 행만 담은 파생 표로 바뀝니다.

### 기본 구조

**엔드포인트**: `POST/GET /v1/entity/:entity/query`

**요청 본문**:

```json
{
    "sql": "SELECT u.name, u.email, c.name as company FROM user u LEFT JOIN company c ON u.company_seq = c.data_seq WHERE u.active = ? AND c.industry = ?",
    "params": [true, "IT"],
    "limit": 100
}
```

- `params[0]` (true)이 첫 번째 `?`에 바인딩
- `params[1]` ("IT")이 두 번째 `?`에 바인딩

**응답**:

```json
{
    "ok": true,
    "data": {
        "items": [...],
        "count": 10
    }
}
```

### 사용 가능한 필드

Query API는 용도별로 필드 규칙이 다릅니다.

- **WHERE/JOIN ON 조건 필드**: 반드시 각 엔티티의 `index` 또는 `hash`(및 기본 인덱스 필드)에 있어야 함
- **SELECT 필드**: 인덱스 필드는 바로 반환, 일반 필드는 `alias.field` 형태로 지정 시 복호화 후 채워 반환

**기본 제공 필드**:

- `data_seq` - 원본 데이터 seq (FK)
- `created_time` - 생성 시각
- `updated_time` - 수정 시각

**엔티티 설정 필드**:

- `index` 배열에 정의된 모든 필드
- `hash` 배열에 정의된 모든 필드

### JOIN 유형

**INNER JOIN**:

```sql
SELECT u.name, c.name as company
FROM user u
INNER JOIN company c ON u.company_seq = c.data_seq
WHERE u.active = ?
```

**LEFT JOIN**:

```sql
SELECT u.name, c.name as company
FROM user u
LEFT JOIN company c ON u.company_seq = c.data_seq
WHERE u.active = ?
```

**RIGHT JOIN**:

```sql
SELECT u.name, d.device_name
FROM user u
RIGHT JOIN user_device d ON u.data_seq = d.user_seq
WHERE d.active = ?
```

**다중 JOIN**:

```sql
SELECT
    u.name,
    e.position,
    d.department_name
FROM user u
INNER JOIN employee e ON u.data_seq = e.user_seq
LEFT JOIN department d ON e.department_seq = d.data_seq
WHERE u.active = ?
```

---

## 제약사항

### 1. 조건 필드는 인덱스 필드만 사용 가능

**불가능** (조건에 일반 필드 사용):

```sql
-- 일반 필드는 WHERE/JOIN ON 조건에서 사용 불가
SELECT u.name FROM user u WHERE u.memo = ?
```

**가능** (SELECT 일반 필드는 허용):

```sql
-- 인덱스 필드
SELECT u.name, u.email FROM user u WHERE u.email = ?

-- 일반 필드 (alias.field 형식): 결과 단계에서 복호화 후 채움
SELECT u.memo, u.profile_json FROM user u WHERE u.email = ?
```

### 2. SELECT 문만 허용

**불가능**:

```sql
-- UPDATE, DELETE, INSERT 등 불가
UPDATE user SET active = false WHERE seq = 1
```

**가능**:

```sql
-- SELECT만 가능
SELECT * FROM user WHERE active = true
```

모든 호출자에게 거부되는 구문(HTTP 400):

- `;`(여러 문장), 실행 주석(`/*! … */` · `/*M! … */`)
- `DROP` · `DELETE` · `UPDATE` · `INSERT` · `CREATE` · `ALTER` · `TRUNCATE` · `EXEC` · `EXECUTE` · `CALL` · `GRANT` · `REVOKE`
- `SELECT … INTO`(`INTO OUTFILE` · `INTO DUMPFILE` 포함, 공백 · 줄바꿈 · 주석 변형도)
- `LOAD_FILE()` · `SLEEP()` · `BENCHMARK()` · `GET_LOCK()`, `information_schema` · `performance_schema` · `mysql.` 참조

### 2-1. 사용자 토큰(JWT) 요청의 추가 제한

서명된 API 키(앱 서버)의 질의는 위 제한만 받습니다. 사용자 토큰으로 직접 보낸 질의는 허용한 꼴만 받습니다.

- FROM 절은 `표 [AS 별칭] { [INNER|LEFT|RIGHT|CROSS|NATURAL [OUTER]] JOIN 표 [AS 별칭] [ON 조건 | USING (...)] }` 꼴만
- **불가**: 서브쿼리, `UNION`, 콤마 조인(`FROM a, b`), `STRAIGHT_JOIN`, `WITH`, 윈도 함수(`OVER`), 주석, 백틱, `@` 변수, 스키마 접두어(`db.table`)
- 표 이름은 엔티티만 — 시스템 엔티티(`api_keys` · `rbac_roles` · `license`)는 불가
- 함수는 허용 목록만(집계 · 문자열 · 날짜 · `CAST` · `JSON_EXTRACT` 등). 전체 목록은 [엔티티 라우트 — 커스텀 SQL 쿼리](entity-routes.md#entity-query) 참조
- `passwd` · `secret_key` 같은 민감 필드 이름과 `__es_` 로 시작하는 이름은 쓸 수 없음
- 다른 라이선스의 행은 보이지 않음

### 3. 와일드카드 제한

**권장하지 않음**:

```sql
-- 인덱스 테이블의 컬럼만 그대로 반환 (data 필드 복호화 없음)
SELECT * FROM user
```

**권장**:

```sql
-- 필요한 필드만 명시
SELECT u.name, u.email, u.active FROM user u
```

### 4. LIMIT 제한

- 기본 제한: 요청 시 `limit` 파라미터로 지정
- 최대값: 1000개
- 초과 시 자동으로 1000으로 제한
- 사용자 토큰(JWT) 요청은 `limit` 을 주지 않아도, SQL 에 더 큰 `LIMIT` 을 적어도 항상 1000행에서 잘립니다

### 5. 파라미터 바인딩

**동적 값이 포함된 쿼리는 반드시 파라미터 바인딩 사용** (SQL Injection 방지):

**잘못된 예** (SQL Injection 위험):

```json
{
    "sql": "SELECT * FROM user WHERE email = 'test@example.com'"
}
```

**올바른 예**:

```json
{
    "sql": "SELECT * FROM user WHERE email = ?",
    "params": ["test@example.com"]
}
```

**정적 쿼리** (파라미터 없이도 가능):

```json
{
    "sql": "SELECT name, email FROM user WHERE active = true"
}
```

> **보안 권장사항**: 사용자 입력값이나 외부 데이터를 SQL에 포함할 때는 **반드시** 파라미터 바인딩을 사용하세요.

---

## 사용 예시

### 예시 1: 사용자와 회사 정보 조인

**엔티티 설정**:

`entities/System/Auth/account.json`:

```json
{
    "name": "account",
    "fields": {
        "email": { "index": true },
        "status": { "index": true },
        "rbac_role": { "index": true },
        "company_seq": { "index": true }
    }
}
```

`entities/company.json`:

```json
{
    "name": "company",
    "fields": {
        "name": { "index": true },
        "industry": { "index": true }
    }
}
```

**API 요청**:

```bash
POST /v1/entity/account/query
Content-Type: application/json

{
    "sql": "SELECT u.name as user_name, u.email, c.name as company_name, c.industry FROM user u LEFT JOIN company c ON u.company_seq = c.data_seq WHERE u.active = ?",
    "params": [true],
    "limit": 50
}
```

**응답**:

```json
{
    "ok": true,
    "data": {
        "items": [
            {
                "user_name": "홍길동",
                "email": "hong@example.com",
                "company_name": "ABC회사",
                "industry": "IT"
            },
            {
                "user_name": "김철수",
                "email": "kim@example.com",
                "company_name": null,
                "industry": null
            }
        ],
        "count": 2
    }
}
```

### 예시 2: 사용자와 디바이스 조인

**엔티티 설정**:

`entities/System/Auth/account.json`:

```json
{
    "name": "account",
    "fields": {
        "email": { "index": true },
        "status": { "index": true },
        "rbac_role": { "index": true }
    }
}
```

`entities/User/user_device.json`:

```json
{
    "name": "user_device",
    "fields": {
        "user_seq": { "index": true },
        "device_name": { "index": true },
        "device_type": { "index": true },
        "last_login": { "index": true }
    }
}
```

**API 요청**:

```bash
POST /v1/entity/account/query
Content-Type: application/json

{
    "sql": "SELECT u.name, u.email, d.device_name, d.device_type, d.last_login FROM user u INNER JOIN user_device d ON u.data_seq = d.user_seq WHERE d.device_type = ? ORDER BY d.last_login DESC",
    "params": ["mobile"],
    "limit": 100
}
```

### 예시 3: 다중 조인 (사용자 + 직원 + 부서)

**엔티티 설정**:

`entities/System/Auth/account.json`:

```json
{
    "name": "account",
    "fields": {
        "email": { "index": true },
        "status": { "index": true },
        "rbac_role": { "index": true }
    }
}
```

`entities/employee.json`:

```json
{
    "name": "employee",
    "fields": {
        "user_seq": { "index": true },
        "department_seq": { "index": true },
        "position": { "index": true },
        "hire_date": { "index": true }
    }
}
```

`entities/department.json`:

```json
{
    "name": "department",
    "fields": {
        "name": { "index": true },
        "manager_seq": { "index": true }
    }
}
```

**API 요청**:

```bash
POST /v1/entity/account/query
Content-Type: application/json

{
    "sql": "SELECT u.name as user_name, u.email, e.position, e.hire_date, d.name as department_name FROM user u INNER JOIN employee e ON u.data_seq = e.user_seq LEFT JOIN department d ON e.department_seq = d.data_seq WHERE u.active = ? ORDER BY e.hire_date DESC",
    "params": [true],
    "limit": 200
}
```

**응답**:

```json
{
    "ok": true,
    "data": {
        "items": [
            {
                "user_name": "홍길동",
                "email": "hong@example.com",
                "position": "Manager",
                "hire_date": "2025-01-15",
                "department_name": "개발팀"
            },
            {
                "user_name": "김철수",
                "email": "kim@example.com",
                "position": "Developer",
                "hire_date": "2024-11-20",
                "department_name": "개발팀"
            }
        ],
        "count": 2
    }
}
```

### 예시 4: 집계 함수 사용

**API 요청**:

```bash
POST /v1/entity/company/query
Content-Type: application/json

{
    "sql": "SELECT c.name as company_name, c.industry, COUNT(u.data_seq) as employee_count FROM company c LEFT JOIN user u ON c.data_seq = u.company_seq WHERE u.active = ? GROUP BY c.data_seq, c.name, c.industry ORDER BY employee_count DESC",
    "params": [true],
    "limit": 50
}
```

**응답**:

```json
{
    "ok": true,
    "data": {
        "items": [
            {
                "company_name": "ABC회사",
                "industry": "IT",
                "employee_count": 150
            },
            {
                "company_name": "XYZ회사",
                "industry": "제조",
                "employee_count": 85
            }
        ],
        "count": 2
    }
}
```

---

## 베스트 프랙티스

### 1. 자주 조인되는 필드는 인덱스에 추가

**권장**:

```json
{
    "name": "account",
    "fields": {
        "company_seq": { "index": true },
        "department_seq": { "index": true },
        "manager_seq": { "index": true }
    }
}
```

외래 키 역할을 하는 필드를 인덱스에 추가하면 조인 성능이 향상됩니다.

### 2. 필요한 필드만 SELECT

**비권장**:

```sql
SELECT * FROM user u JOIN company c ON u.company_seq = c.data_seq
```

**권장**:

```sql
SELECT u.name, u.email, c.name as company_name
FROM user u JOIN company c ON u.company_seq = c.data_seq
```

### 3. 파라미터 바인딩 사용

**위험** (SQL Injection 취약점):

```json
{
    "sql": "SELECT * FROM user WHERE email = 'test@example.com'"
}
```

**안전** (파라미터 바인딩):

```json
{
    "sql": "SELECT * FROM user WHERE email = ?",
    "params": ["test@example.com"]
}
```

**허용** (정적 쿼리, 동적 값 없음):

```json
{
    "sql": "SELECT * FROM user WHERE active = true"
}
```

### 4. LIMIT 설정

대량 데이터 조회 시 반드시 limit를 설정하세요:

```json
{
    "sql": "SELECT u.name, c.name FROM user u JOIN company c ON u.company_seq = c.data_seq",
    "limit": 100
}
```

### 5. 기본적으로 인덱스 전용 모드로 성능 최적화

`fields`를 미지정하면 기본적으로 인덱스 필드만 반환하여 복호화를 건너뛰기 성능을 향상시킵니다:

**인덱스 필드만 반환 (기본값)**:

```bash
GET /v1/entity/account/list
```

**특정 인덱스 필드만 반환**:

```bash
GET /v1/entity/account/list?fields=email,status,rbac_role
```

**전체 필드 반환**:

```bash
GET /v1/entity/account/list?fields=*
```

**장점**:

- data 컬럼 조회 생략
- 복호화 과정 건너뛰기
- 쿼리 속도 향상
- 네트워크 전송량 감소

**사용 시나리오**:

- 대시보드 목록 (이름, 상태만)
- 검색 결과 (제목, 요약만)
- 드롭다운 선택지 (ID, 이름만)

### 6. 엔티티 훅으로 관계 데이터 자동 로드

간단한 1:N 관계는 커스텀 SQL 대신 Entity 훅 사용을 권장합니다:

```json
{
    "hooks": {
        "after_get": [
            {
                "type": "entity",
                "entity": "user_device",
                "action": "list",
                "conditions": {
                    "user_seq": "${new.seq}"
                },
                "assign_to": "devices"
            }
        ]
    }
}
```

**장점**:

- SQL 작성 불필요
- 암호화된 본문 데이터 접근 가능
- 자동으로 검증/암복호화 수행

**단점**:

- 복잡한 조인이나 집계 쿼리는 불가능
- N+1 문제 발생 가능 (대량 조회 시)
- 조회 훅은 **한 단계만** 돕니다 — 훅으로 읽어 온 행에는 그 엔티티의 조회 훅을 다시 돌리지 않습니다(자기 참조 · 순환 · 여러 단계 겹침 없음)

---

## 요약

| 기능            | 자동 인덱스 조인                        | 커스텀 SQL 조인                 | Entity 훅          |
| --------------- | --------------------------------------- | ------------------------------- | ------------------ |
| **API**         | List                                    | Query                           | Get                |
| **복잡도**      | 낮음                                    | 높음                            | 낮음               |
| **조인 제어**   | 자동                                    | 수동                            | 자동               |
| **필드 접근**   | 전체 또는 인덱스만 (fields 파라미터)    | 조건=인덱스, SELECT=인덱스+일반 | 전체 (암호화 포함) |
| **복호화**      | 선택적 (인덱스 전용 모드 가능)          | 일반 필드 선택 시 수행          | 필수               |
| **집계 함수**   | 불가능                                  | 가능                            | 불가능             |
| **다중 엔티티** | 단일만                                  | 가능                            | 가능               |
| **성능**        | 최적화됨                                | 수동 최적화                     | N+1 위험           |
| **필드 선택**   | `fields=*` 로 전체 반환 (기본=인덱스만) | SELECT 절                       | 전체 반환          |

**선택 가이드**:

- **단일 엔티티 전체 조회**: List API (기본)
- **단일 엔티티 인덱스만 조회**: List API (기본, 빠름)
- **복잡한 조인/집계**: Query API (커스텀 SQL)
- **단건 조회 + 관계 데이터**: Entity 훅

---

## 관련 문서

- [관리자 라우트](admin-routes.md)
- [API 라우트](api-routes.md)
- [엔티티 라우트](entity-routes.md)
- [파일 라우트](files-routes.md)
- [SMTP 라우트](smtp-routes.md)

## 다음 문서

- [이력 · 리비전 · 롤백](../data/history-revision-guide.md)
- [운영 플레이북](../operations/operations-playbook.md)
- [설정 가이드](../setup/config-guide.md)
- [목록으로 돌아가기](../README.md)
