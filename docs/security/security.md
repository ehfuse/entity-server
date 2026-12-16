# 보안 설정 가이드

Entity Server의 인증(Authentication) 및 권한(Authorization) 보안 설정을 다룹니다.

---

## 보안 아키텍처

```
[Client Request]
  ↓
  ① HMAC 미들웨어          → 서명/타임스탬프/논스 검증 (인증 + 무결성)
  ↓
  ② Auth 미들웨어          → JWT(사용자 토큰) 검증 · API 키 인증 확정 (JWT 가 켜져 있을 때)
  ↓
  ③ RBAC 미들웨어          → 역할 기반 접근 제어 (권한)
  ↓
  [Handler]                → 사용자 토큰의 라이선스 격리 · 본문 단위 권한 검사
  ↓
  ④ 패킷 암호화 미들웨어   → 2xx 응답 본문 XChaCha20-Poly1305 암호화 (전송 보호)
  ↓
  [Client Response]
```

- **HMAC**: 요청이 정당한가? (인증 + 무결성)
- **Auth(JWT)**: 사용자 토큰이 유효한가? 자세한 것은 [인증 가이드](auth-guide.md)
- **RBAC**: 이 API 키 · 사용자가 이 작업을 할 수 있는가? (권한)
- **패킷 암호화**: 응답 본문을 클라이언트별 키로 암호화 (전송 중 탈취 방지)

HMAC · RBAC · 패킷 암호화는 독립적으로 활성화/비활성화 가능합니다.

> **경로는 대소문자를 구분합니다.** `/v1/Entity/...` · `/V1/admin/...` 같은 경로는 라우트에 닿지 않고 `404` 입니다.

> **ES 로그인은 2FA 를 강제하지 않습니다 — 필요하면 앞단(앱 서버)에서 처리합니다.** ES 에는 2FA 설정 · 라우트가 없습니다.

---

## 환경 변수

| 환경 변수        | 필수 | 설명                                               |
| ---------------- | ---- | -------------------------------------------------- |
| `ENCRYPTION_KEY` | ✅   | 데이터 암/복호화 키 (XChaCha20-Poly1305, 32바이트) |
| `JWT_SECRET`     | JWT 사용 시 | JWT 서명 키 (HS256, 32바이트 이상 권장). 비어 있으면 JWT 인증이 꺼집니다 |
| `DB_PASSWORD_*`  | 선택 | DB 비밀번호 (`configs/database.json` 매핑)         |

> API 키(`key`)와 HMAC 시크릿(`hmac_secret`)은 환경 변수가 아닙니다.
> `./scripts/api-key.sh`로 DB에 생성·관리합니다.

---

## 설정 파일: `configs/auth/security.json`

### 전체 스키마

```json
{
    "enable_hmac": true,
    "enable_rbac": true,
    "enable_data_encryption": true,
    "enable_packet_encryption": false,
    "timestamp_skew_sec": 300,
    "nonce_ttl_sec": 300,
    "auth_fail_limit_per_min": 120,
    "auth_block_sec": 60,
    "nonce_store": {
        "driver": "memory"
    },
    "environments": {
        "production": {
            "enable_packet_encryption": true
        },
        "development": {
            "enable_data_encryption": false
        }
    }
}
```

> 역할과 API 키는 DB(`rbac_roles` · `api_keys` 엔티티)에서 관리합니다 (`./scripts/api-key.sh`, `./scripts/rbac-role.sh`, Admin API).
> `security.json` 의 `roles` 는 DB 에 역할이 없거나 읽지 못했을 때만 쓰이는 대체값입니다. `security.json` 의 `api_keys` 는 읽지 않습니다 — API 키는 DB 의 것만 씁니다.

`nonce_store` 를 `redis` · `memcache` 로 바꿀 때의 키:

```json
"nonce_store": {
    "driver": "redis",
    "redis_addr": "localhost:6379",
    "redis_password": "",
    "redis_db": 0,
    "redis_prefix": "nonce:",
    "memcache_servers": ["localhost:11211"]
}
```

### 필드 설명

| 필드                       | 타입 | 기본값 | 설명                                             |
| -------------------------- | ---- | ------ | ------------------------------------------------ |
| `enable_hmac`              | bool | true   | HMAC 서명 검증 활성화                            |
| `enable_rbac`              | bool | false  | RBAC 역할 기반 접근 제어 활성화 — 예시 설정은 `true` 이며 운영에서는 켭니다 |
| `enable_data_encryption`   | bool | true   | DB `data` 칼럼 저장 암호화 기본값 (엔티티의 `data_encryption` 으로 개별 지정) |
| `enable_packet_encryption` | bool | false  | API 응답 패킷 암호화 활성화 (XChaCha20-Poly1305) |
| `timestamp_skew_sec`       | int  | 300    | 타임스탬프 허용 오차 (초)                        |
| `nonce_ttl_sec`            | int  | 300    | 일회용 값(nonce) 유효 기간 (초)                  |
| `auth_fail_limit_per_min`  | int  | 120    | IP당 분당 인증 실패 허용 횟수                    |
| `auth_block_sec`           | int  | 60     | 인증 실패 초과 시 차단 시간 (초)                 |
| `nonce_store.driver`       | string | `memory` | nonce 저장소 — `memory` · `redis` · `memcache` |
| `environments`             | map  | —      | 환경별 `enable_data_encryption` · `enable_packet_encryption` 오버라이드 |

---

## 1단계: HMAC 인증

HMAC은 요청의 **인증**과 **무결성**을 보장합니다.

### 활성화

```json
{
    "enable_hmac": true
}
```

서명을 검사하는 경로는 `/v1/entity/*` · `/v1/admin/*` · `/v1/transaction/*` 입니다.

- **API 키는 항상 서명이 필요합니다.** 이 경로들에서 `X-API-Key` 가 있으면 `Authorization: Bearer` 가 함께 있어도 서명을 검증합니다. 서명 헤더가 없으면 `401` 입니다.
- `X-API-Key` 없이 `Authorization: Bearer` 만 있는 요청은 서명 검사를 건너뛰고 JWT 검증으로 넘어갑니다(JWT 가 켜져 있을 때만 — JWT 가 꺼진 설치에서는 Bearer 헤더로 서명 검사를 건너뛰지 못합니다).
- 그 밖의 경로(`/v1/files/*` · `/v1/auth/*` · `/v1/smtp/*` · `/v1/utils/*`)는 서명을 검사하지 않고, `X-API-Key` 가 등록된 키인지만 봅니다.

### 클라이언트 요청 헤더

| 헤더          | 설명                         |
| ------------- | ---------------------------- |
| `X-API-Key`   | API 키                       |
| `X-Signature` | HMAC-SHA256 서명값           |
| `X-Timestamp` | Unix 타임스탬프              |
| `X-Nonce`     | 일회용 값 (재전송 공격 방지) |
| `X-Signature-Version` | 서명 판(선택) — 없거나 `1` 이면 판 1, `2` 면 판 2 |

### 서명 생성 방식

```
payload = "METHOD|PATH|TIMESTAMP|NONCE|BODY"
signature = HMAC-SHA256(API_HMAC_SECRET, payload)
```

`PATH` 는 쿼리 문자열을 포함한 요청 URL 입니다(쿼리를 뺀 경로만으로 만든 서명도 하위 호환으로 받습니다). `BODY` 는 요청 본문 원문입니다.

판 2(`X-Signature-Version: 2`)는 범위 머리를 서명에 넣습니다 — `payload = "METHOD|PATH|TIMESTAMP|NONCE|<X-License-Seq>|<X-Account-Seq>|BODY"`(머리가 없으면 빈 자리, `|` 는 그대로). `security.json` 의 `hmac_require_v2: true` 면 판 2 만 받습니다(기본 `false`). 자세한 것은 [Auth Guide 1.3 · 1.4](auth-guide.md).

**예시** (Python):

```python
import hmac, hashlib, time, uuid, json, requests

api_key = "your-api-key"
secret = "your-hmac-secret"
url = "http://localhost:47200/v1/entity/user/list"
body = json.dumps({"page": 1, "limit": 10})

timestamp = str(int(time.time()))
nonce = str(uuid.uuid4())
payload = f"POST|/v1/entity/user/list|{timestamp}|{nonce}|{body}"
signature = hmac.new(secret.encode(), payload.encode(), hashlib.sha256).hexdigest()

response = requests.post(url, json={"page": 1, "limit": 10}, headers={
    "X-API-Key": api_key,
    "X-Signature": signature,
    "X-Timestamp": timestamp,
    "X-Nonce": nonce,
})
```

### API 키 사용

`X-API-Key` 헤더에 DB에서 발급한 API 키(`key` 값)를 전달합니다.

| 경로           | 사용 키                                     |
| -------------- | ------------------------------------------- |
| `/v1/entity/*` | `api-key.sh`로 발급한 키 (`X-API-Key` 헤더) |
| `/v1/admin/*`  | `api-key.sh`로 발급한 키 (`X-API-Key` 헤더) |
| `/v1/transaction/*` | `api-key.sh`로 발급한 키 (`X-API-Key` 헤더) |

> 키 발급: `./scripts/api-key.sh add --role=admin --apply`

### Nonce 저장소

재전송 공격 방지를 위해 사용된 nonce를 저장합니다.

| 드라이버   | 설정                                       | 용도                     |
| ---------- | ------------------------------------------ | ------------------------ |
| `memory`   | 기본값, 별도 설정 불필요                   | 개발/단일 인스턴스       |
| `redis`    | `redis_addr`, `redis_password`, `redis_db` | 프로덕션 (다중 인스턴스) |
| `memcache` | `memcache_servers`                         | 프로덕션 대안            |

**여러 인스턴스를 띄우는 환경에서는 `redis` 또는 `memcache`를 사용하세요.** 메모리 저장소는 프로세스마다 따로이고 서버 재시작 시 초기화됩니다. `redis` 를 쓸 때는 이 서버 전용 주소 · DB 번호 · `redis_prefix` 를 적습니다 — 같은 호스트의 다른 서비스가 쓰는 Redis(`localhost:6379`)를 그대로 가리키지 않게 합니다. 저장소에 연결하지 못하면 메모리 저장소로 대신 뜹니다.

### Rate Limiting

> ⚠️ Rate Limiting은 **HMAC 미들웨어 내부**에서 동작합니다. `enable_hmac: false`이면 적용되지 않습니다.

IP 기반 인증 실패 제한 (`enable_hmac: true`인 경우에만 동작):

- `auth_fail_limit_per_min: 120` → 분당 120회 초과 시 차단
- `auth_block_sec: 60` → 60초간 해당 IP 차단
- 루프백 주소(`127.0.0.1` · `::1`)는 세지 않습니다(같은 기계의 앱 서버).

**로그인 실패 제한**은 이것과 별개로 항상 동작합니다: 같은 이메일로 1분에 10번 틀리면 5분 동안 그 이메일의 로그인을 `429` 로 받지 않습니다(IP 가 아니라 이메일 단위, 설정 키 없음). 자세한 것은 [인증 가이드](auth-guide.md).

---

## 2단계: 패킷 암호화 (응답 암호화)

`enable_packet_encryption: true` 시 인증에 성공한 **2xx 응답 본문**을 XChaCha20-Poly1305로 암호화합니다.  
4xx/5xx 오류 응답은 평문 JSON 그대로 전송됩니다.

> **admin 라우트 제외** — `/v1/admin/` 경로는 패킷 암호화 대상에서 항상 제외됩니다.  
> admin-web은 서버 내부망 전용 관리 도구이므로 plain JSON으로 통신합니다.  
> HMAC 서명 + RBAC 역할 인가가 이미 적용되어 있어 추가 암호화 없이도 충분히 안전합니다.

### 암호화 키 결정 규칙

| 인증 방식        | 패킷 암호화 키                                                  |
| ---------------- | -------------------------------------------------------------- |
| JWT 인증         | `HKDF-SHA256(jwt_token, "entity-server:packet-encryption")`    |
| HMAC API 키 인증 | `HKDF-SHA256(hmac_secret, "entity-server:packet-encryption")`  |

> 클라이언트는 `Content-Type: application/octet-stream` 수신 시 동일 키로 복호화합니다.

### 설정 예시

```json
{
    "enable_packet_encryption": true
}
```

> magic 바이트 길이(K)는 `K = 2 + key[31] % 14` 공식으로 패킷 키에서 자동 파생됩니다.  
> 서버와 클라이언트가 동일한 패킷 키를 보유하면 별도 설정 공유 없이 자동 일치합니다.

### 환경별 오버라이드

개발 환경은 평문, 프로덕션만 암호화하려면 `environments`를 사용합니다:

```json
{
    "enable_packet_encryption": false,
    "environments": {
        "production": {
            "enable_packet_encryption": true
        }
    }
}
```

> `environments` 키는 `configs/server.json`의 `environment` 값과 일치할 때 오버라이드가 적용됩니다.

### DB 데이터 암호화와의 차이

| 항목                | DB 데이터 암호화                                 | 패킷 암호화                                               |
| ------------------- | ------------------------------------------------ | --------------------------------------------------------- |
| 설정 위치           | `configs/auth/security.json` → `enable_data_encryption` | `configs/auth/security.json` → `enable_packet_encryption` |
| 엔티티별 오버라이드 | entity JSON의 `data_encryption: true/false`      | 없음 (전체 응답 적용)                                     |
| 암호화 범위         | DB `data` 컬럼 (저장 시)                         | HTTP 응답 본문 (전송 시)                                  |
| 복호화 주체         | 서버 자체 (읽기 시 자동 복호화)                  | 클라이언트 (수신 후 복호화)                               |
| 키                  | `ENCRYPTION_KEY` 환경변수 기반                   | 인증 토큰/HMAC secret 기반 (요청별 동적)                  |

---

## 3단계: RBAC 역할 기반 접근 제어

RBAC은 API 키와 사용자(JWT 의 `rbac_role`)에 **역할(Role)**을 부여하고, 역할에 따라 **권한(Permission)**을 제어합니다.

권한 판정 대상 경로는 `/v1/entity/*` · `/v1/transaction/*` · `/v1/admin/*` · `/v1/files/*`(GET · HEAD 는 핸들러가 공개 여부를 판단) · `/v1/smtp/*` · `/v1/utils/*` 입니다.

> `enable_rbac: false` 이면 아래의 권한 검사와 "사용자 토큰에 걸리는 제한" 가운데 권한에 기대는 것(시스템 엔티티 차단, 트랜잭션 op 별 권한, `license_seq` · `rbac_role` 쓰기 제한)이 걸리지 않습니다. 사용자 토큰을 받는 설치에서는 반드시 켭니다.

### 활성화

```json
{
    "enable_rbac": true
}
```

### 역할 정의

역할은 **DB(`rbac_roles` 엔티티)에서 관리**합니다. 서버 실행 여부에 따라 두 가지 방법을 사용합니다.

**CLI 스크립트** (서버 미실행 시에도 사용 가능):

```bash
./scripts/rbac-role.sh list
./scripts/rbac-role.sh add --name=editor --permissions='["entity:*"]' --description="편집자" --apply
./scripts/rbac-role.sh delete --name=editor --apply
```

**Admin API** (서버 실행 중):

```bash
GET    /v1/admin/roles       # 목록
POST   /v1/admin/roles       # 생성
PATCH  /v1/admin/roles/:seq  # 수정
DELETE /v1/admin/roles/:seq  # 삭제
```

역할 데이터 구조:

```json
{
    "name": "editor",
    "permissions": [
        "entity:read",
        "entity:list",
        "entity:create",
        "admin:entities"
    ],
    "description": "편집자"
}
```

> `security.json`의 `roles` 필드는 최초 부트스트랩 시드 전용입니다. 일반 운영에서는 CLI 스크립트 또는 Admin API를 사용하세요.

### 권한(Permission) 목록

#### Entity 권한

| Permission        | 라우트                                | 설명        |
| ----------------- | ------------------------------------- | ----------- |
| `entity:meta`     | `POST /:entity/meta`                  | 메타 조회   |
| `entity:validate` | `POST /:entity/validate`              | 유효성 검증 |
| `entity:read`     | `GET/POST /:entity/:seq`, `POST /:entity/find` | 단건 조회 · 조건으로 한 행 찾기 |
| `entity:list`     | `POST /:entity/list`                  | 목록 조회   |
| `entity:count`    | `POST /:entity/count`                 | 조건별 개수 |
| `entity:query`    | `POST /:entity/query`                 | 커스텀 쿼리 |
| `entity:create`   | `POST /:entity/submit`, `POST /:entity/batch-submit` | 생성/수정(단건 · 일괄) |
| `entity:delete`   | `POST /:entity/delete/:seq`           | 삭제        |
| `entity:purge`    | `POST /:entity/delete/:seq?purge=true` | 보존 표를 거치지 않는 즉시 파기 — `entity:delete` 에 더해 필요. 서명된 API 키는 이 권한 없이 가능 |
| `entity:history`  | `POST /:entity/history/:seq`          | 이력 조회   |
| `entity:rollback` | `POST /:entity/rollback/:history_seq`, `POST /v1/transaction/rollback/:transaction_id` | 롤백 |

- `/:entity/<동작>` 의 동작이 위 목록에도 없고 숫자(seq)도 아니면 어떤 역할로도 `403` 입니다(모르는 동작을 읽기 권한으로 넘기지 않습니다).
- **트랜잭션**(`/v1/transaction/start` · `submit` · `commit/:transaction_id`)은 경로 자체의 권한 문자열이 없고, op 마다 핸들러가 권한과 엔티티 범위를 봅니다 — `submit` op 는 `entity:create`, `delete` op 는 `entity:delete`. `rollback/:transaction_id` 는 `entity:rollback` 입니다.

#### File 권한

| Permission       | 라우트                                                        | 설명 |
| ---------------- | ------------------------------------------------------------- | ---- |
| `files:upload`   | `POST /files/:entity/upload`(나눠 올리기 `upload/session…` · `upload/migrate/:uuid` 포함), `replace/:uuid`, `attach/:uuid` | 올리기 · 바꾸기 · 행에 붙이기 |
| `files:list`     | `POST /files/:entity/list`                                    | 파일 목록 |
| `files:download` | `POST /files/:entity/download/:uuid`, `POST /files/:entity/meta/:uuid`, `POST /files/token/:uuid` | 내려받기 · 메타 조회 · 임시 링크 발급 |
| `files:delete`   | `POST /files/:entity/delete/:uuid`                            | 파일 삭제 |

`GET · HEAD /v1/files/:uuid`(보기)는 권한 문자열 없이 핸들러가 공개 파일 · 임시 토큰 · 인증 여부로 판단합니다. `POST /v1/files/usage` 는 인증만 필요합니다.

#### SMTP · Utils 권한

| Permission       | 라우트                         | 설명 |
| ---------------- | ------------------------------ | ---- |
| `smtp:send`      | `POST /smtp/send`              | 메일 발송 |
| `smtp:status`    | `POST /smtp/status/:seq`       | 발송 상태 조회 |
| `smtp:templates` | `GET /smtp/template/*`         | 템플릿 미리보기 |
| `utils:qrcode`   | `GET/POST /utils/qrcode[/*]`   | QR 코드 |
| `utils:barcode`  | `GET/POST /utils/barcode`      | 바코드 |

`/v1/utils/address/*` · `pdf2png` · `pdf2jpg` 는 인증만 필요합니다(권한 문자열 없음).

#### Admin 권한

| Permission          | 라우트                                  | 설명             |
| ------------------- | --------------------------------------- | ---------------- |
| `admin:entities`    | `GET/POST /admin/entities`              | 엔티티 목록 조회 |
| `admin:ensure`      | `POST /admin/entities/batch-ensure`     | 엔티티 설정(훅 포함) 일괄 등록 |
| `admin:erd`         | `GET /admin/erd/schema`                 | ERD 스키마 조회  |
| `admin:configs`     | `GET/PATCH /admin/configs[/:domain]`    | 서버 설정 조회/수정 — **서명된 API 키만**(사용자 토큰은 역할과 무관하게 `403`) |
| `admin:roles`       | `GET/POST/PATCH/DELETE /admin/roles`    | 역할 관리        |
| `admin:api-keys`    | `GET/POST/PATCH/DELETE /admin/api-keys`, `POST /admin/api-keys/:seq/regenerate-secret` | API 키 관리 |
| `admin:accounts`    | `GET/POST/PATCH/DELETE /admin/accounts` | 계정 관리. `account` 의 `rbac_role` 을 쓰는 데도 필요 |
| `admin:licenses`    | `GET/POST/PATCH/DELETE /admin/licenses` | 라이선스 관리(생성 · 수정 · 삭제는 서명된 API 키만). 요청 본문의 `license_seq` 를 다른 라이선스로 지정하는 데도 필요 |
| `admin:backup`      | `POST /admin/backup/*`                  | 백업 실행 · 상태 · 목록 · 복원 · 삭제 |
| `admin:trash`       | `GET /admin/trash`, `POST /admin/trash/:seq/restore`, `POST /admin/trash/purge` | 하드 삭제 보존 표 조회 · 복구 · 기간 지난 것 파기 |
| `admin:create`      | `POST /admin/:entity/create`            | 엔티티 설정 등록 |
| `admin:config`      | `GET/PUT /admin/:entity/config`         | 엔티티 설정 조회/수정 |
| `admin:validate`    | `POST /admin/:entity/validate`          | 엔티티 설정 검증 |
| `admin:normalize`   | `POST /admin/:entity/normalize`         | 엔티티 설정 정규화 |
| `admin:stats`       | `GET/POST /admin/:entity/stats`         | 통계 조회        |
| `admin:reindex`     | `POST /admin/:entity/reindex`           | 인덱스 재구축    |
| `admin:sync-schema` | `POST /admin/:entity/sync-schema`       | 스키마 동기화    |
| `admin:reset`       | `POST /admin/:entity/reset`             | 테이블 초기화    |
| `admin:truncate`    | `POST /admin/:entity/truncate`          | 데이터 비우기    |
| `admin:drop`        | `POST /admin/:entity/drop`              | 엔티티 삭제      |
| `admin:reset-all`   | `POST /admin/reset-all`                 | 전체 초기화      |

- `/admin/:entity/<동작>` 의 권한은 `admin:<동작>` 입니다.
- 이름이 관리 경로(`entities` · `configs` · `roles` · `api-keys` · `accounts` · `licenses` · `backup` · `erd` · `trash` · `reset-all`)와 같은 엔티티는 `/admin/:entity/<동작>` 으로 다룰 수 없습니다(`403`).
- `/admin/entities/` 아래에서 `batch-ensure` 가 아닌 하위 경로는 `403` 입니다.

### 와일드카드 권한

| 패턴       | 의미                            |
| ---------- | ------------------------------- |
| `*`        | 모든 권한 (admin + entity 전체) |
| `entity:*` | Entity API 전체 권한(`entity:purge` 포함) |
| `admin:*`  | Admin API 전체 권한             |
| `files:*`  | File API 전체 권한              |

### 사용자 토큰(JWT)에 걸리는 제한

서명된 API 키(앱 서버)의 요청은 서버 간 호출로 보고 역할 · 엔티티 범위만 검사합니다. **사용자 토큰(JWT)** 으로 온 요청에는 역할 권한에 더해 아래 제한이 걸립니다.

| 대상 | 제한 |
| ---- | ---- |
| 시스템 엔티티 | `api_keys` · `rbac_roles` · `license` 는 일반 엔티티 API(`/v1/entity/*`, 트랜잭션 op, `/query`)로 다루지 못합니다(`403`). `admin` 역할도 관리 API(`/v1/admin/roles` · `api-keys` · `licenses`)로만 다룹니다 |
| `account.rbac_role` | `admin:accounts` 권한이 없으면 `account` 저장에 `rbac_role` 을 실을 수 없습니다(`403`). 자기 행에 지금 역할을 그대로 되보내는 것은 허용 |
| 본문의 `license_seq` | 토큰의 라이선스와 다르면 `403`(`admin:licenses` 가 있으면 허용). [계정·라이선스 자동 주입](../account-license-injection.md) 참고 |
| 목록 | `limit` 상한 1000(엔티티 `max_limit` 이 더 작으면 그 값) |
| `/query` | 허용한 꼴만 받습니다 — 주석 · 백틱 · `@` · `;` 금지, 함수는 허용 목록, FROM 절은 "표 [AS 별칭] { JOIN 표 … [ON · USING] }" 만(서브쿼리 · UNION · 콤마 조인 불가), 표 이름은 시스템 엔티티가 아닌 엔티티만. 표 참조마다 호출자 라이선스의 행만 보이고, 민감 칸(`passwd` 등)은 금지, 행 수 상한 1000 |
| 파일 | 다른 라이선스의 파일은 download · delete · meta · token · attach · replace · list · 비공개 `GET /v1/files/:uuid` · `pdf2png/:fileSeq` 에서 `404`. 공개 파일과 임시 토큰 링크는 그대로 |
| 이력 · 롤백 | 이력 조회는 그 행이 자기 라이선스여야 합니다. 롤백(`rollback/:history_seq`, `transaction/rollback/:transaction_id`)은 그 트랜잭션이 건드린 라이선스 범위 행이 전부 자기 라이선스여야 합니다 |
| 대기 트랜잭션 | 다른 계정이 연 트랜잭션에 op 를 넣거나 commit · 폐기하면 `403` |
| 즉시 파기 | `delete?purge=true` 는 `entity:purge` 권한 필요(`403`) |
| 관리 API — 계정 | `/v1/admin/accounts` 는 자기 라이선스의 계정만 보고 만들고 고칩니다(다른 라이선스의 계정은 없는 것으로 답함) |
| 관리 API — 라이선스 | `/v1/admin/licenses` 는 자기 라이선스 한 줄만 보이고 `secret_key` 는 받지 못합니다. 생성 · 수정 · 삭제는 서명된 API 키만 |
| 관리 API — 보존 표 | `/v1/admin/trash` 는 자기 라이선스의 보존 행만(다른 것은 `404`) |
| 관리 API — 서버 설정 | `/v1/admin/configs` 는 사용자 토큰으로 `403`(서명된 API 키만). 응답의 비밀 값(`password` · `secret` · `token` · `key` 류)은 가려지고, 가려진 값을 그대로 되보내면 기존 값이 유지됩니다 |

모든 호출자(API 키 포함)의 `/query` 에서 `SELECT … INTO`, 실행 주석(`/*! */`), `SLEEP` · `BENCHMARK` · `GET_LOCK` · `LOAD_FILE`, `information_schema` · `performance_schema` · `mysql.` 참조는 `400` 입니다.

### API 키 바인딩

API 키는 **DB에서 관리**하는 것을 권장합니다. 서버 실행 여부에 따라 두 가지 방법을 사용합니다.

**CLI 스크립트** (서버 미실행 시에도 사용 가능):

```bash
./scripts/api-key.sh list
./scripts/api-key.sh add --role=admin --apply
./scripts/api-key.sh add --role=viewer --entities='["user","product"]' --description="뷰어" --apply
./scripts/api-key.sh delete --seq=<n> --apply
```

**Admin API** (서버 실행 중): `GET/POST/PATCH/DELETE /v1/admin/api-keys`

#### 엔티티 접근 제한

`entities` 필드로 접근 가능한 엔티티를 제한합니다:

| 값                    | 의미                      |
| --------------------- | ------------------------- |
| `["*"]`               | 모든 엔티티 접근 허용     |
| `["user", "product"]` | user, product만 접근 가능 |

---

## 운영 시나리오별 설정 예시

### 시나리오 1: 내부 서비스 전용 (최소 보안)

서버 간 내부 통신만 사용하는 경우:

```json
{
    "enable_hmac": false,
    "enable_rbac": false
}
```

서명 검증과 권한 검사가 모두 꺼집니다. JWT 가 켜져 있으면 `X-API-Key` 가 등록된 키인지만 확인하고, JWT 도 꺼져 있으면 **인증 없이 통과**합니다. 외부에서 닿지 않는 격리된 개발 환경에서만 씁니다.

### 시나리오 2: RBAC만 사용 (역할 분리)

HMAC 서명 없이 역할 기반 접근 제어만 사용(키 값만 알면 그 키의 권한으로 통과하므로 내부망 전용):

1. `security.json`에서 RBAC 활성화:

```json
{
    "enable_hmac": false,
    "enable_rbac": true
}
```

2. Admin API로 역할과 API 키 생성:

```bash
# 역할 생성
POST /v1/admin/roles  {"name": "readonly", "permissions": ["entity:meta", "entity:read", "entity:list", "entity:count"]}

# API 키 생성
./scripts/api-key.sh add --role=admin --apply
./scripts/api-key.sh add --role=readonly --apply
```

### 시나리오 3: HMAC + RBAC (최대 보안)

인증 + 무결성 + 역할 기반 권한 모두 적용:

1. `security.json`:

```json
{
    "enable_hmac": true,
    "enable_rbac": true
}
```

2. Admin API로 역할과 API 키 생성:

```bash
# 역할 생성
POST /v1/admin/roles  {"name": "editor", "permissions": ["entity:*"]}
POST /v1/admin/roles  {"name": "viewer", "permissions": ["entity:meta", "entity:read", "entity:list", "entity:count", "entity:query"]}

# API 키 생성
./scripts/api-key.sh add --role=admin --apply
```

### 시나리오 4: 멀티 서비스 환경

서비스별로 접근 가능한 엔티티를 분리:

1. `security.json`:

```json
{
    "enable_rbac": true
}
```

2. Admin API로 역할과 API 키 생성:

```bash
# 역할 생성
POST /v1/admin/roles  {"name": "user_service", "permissions": ["entity:*"]}
POST /v1/admin/roles  {"name": "report_service", "permissions": ["entity:read", "entity:list", "entity:count", "entity:query"]}

# 서비스별 API 키 생성 (엔티티 범위 제한은 api_keys 엔티티 데이터로 설정)
./scripts/api-key.sh add --role=user_service --entities='["user","user_profile","user_setting"]' --description="사용자 서비스" --apply
./scripts/api-key.sh add --role=report_service --apply
```

---

## 미들웨어 처리 흐름

### HMAC 비활성화 + RBAC 비활성화

```
요청 → (건너뜀) → (건너뜀) → Handler
```

서명 · 권한 검사가 없습니다(JWT 가 켜져 있을 때만 등록된 키 · 토큰 확인).

### HMAC 활성화 + RBAC 비활성화

```
요청 → HMAC 검증 → Handler
       ├─ X-API-Key 확인
       ├─ X-Signature 검증
       ├─ X-Timestamp 범위 확인
       └─ X-Nonce 재사용 여부 확인
```

### HMAC 활성화 + RBAC 활성화

```
요청 → HMAC 검증 → RBAC 검증 → Handler
                ├─ API 키로 역할(role) 조회
                ├─ 요청 경로에서 필요 권한 추출
                ├─ 역할의 권한 목록 확인
                └─ 엔티티 접근 범위 확인
```

### 오류 응답

| HTTP 상태 | 원인                                |
| --------- | ----------------------------------- |
| 401       | HMAC 인증 실패 (등록되지 않은 키 · 서명 헤더 없음 · 서명/타임스탬프/nonce 불일치), 토큰 없음 · 만료 |
| 403       | RBAC 권한 부족, 모르는 동작, 엔티티 범위 밖, 사용자 토큰의 시스템 엔티티 접근 |
| 404       | 대소문자가 다른 경로, 사용자 토큰이 다른 라이선스의 파일 · 보존 행을 다룸 |
| 429       | 서명 실패 Rate Limit 초과, 로그인 실패 제한 |

---

## 보안 체크리스트

### 프로덕션 배포 전

- [ ] `ENCRYPTION_KEY` 랜덤 값으로 교체 (`./scripts/generate-env-keys.sh --apply`)
- [ ] `JWT_SECRET` 랜덤 값으로 교체 (`./scripts/generate-env-keys.sh --apply`)
- [ ] API 키 생성 (`./scripts/api-key.sh add --role=admin --apply`)
- [ ] 역할 생성 (`./scripts/rbac-role.sh add --name=<역할> --permissions='[...]' --apply`)
- [ ] `enable_hmac: true` 설정 (외부 접근이 있는 경우)
- [ ] `enable_rbac: true` 설정 및 역할/키 바인딩 구성
- [ ] `enable_packet_encryption: true` 설정 (클라이언트가 복호화 지원하는 경우)
- [ ] Nonce 저장소를 `redis`로 설정 (다중 인스턴스 환경 — 이 서버 전용 주소 · prefix)
- [ ] `auth_fail_limit_per_min` 값을 환경에 맞게 조정
- [ ] 불필요한 역할에 최소 권한만 부여 (최소 권한 원칙)
- [ ] 서비스별 별도 API 키 발급 및 엔티티 접근 범위 제한
- [ ] `ENCRYPTION_KEY`, `JWT_SECRET` 안전하게 관리 (환경 변수 또는 시크릿 매니저)

### 키 관리

**환경 변수 키 (`ENCRYPTION_KEY`, `JWT_SECRET`)**

- 생성 후 `.env` 반영: `./scripts/generate-env-keys.sh --apply`
- 출력만 (복붙): `./scripts/generate-env-keys.sh --create`
- 수동 생성: `openssl rand -hex 32`
- `.env` 파일을 코드 저장소에 포함하지 마세요
- `ENCRYPTION_KEY` 교체는 값을 바꾸는 것만으로는 안 됩니다 — 저장된 데이터를 다시 암호화해야 합니다. `entity-cli rotate-key` 를 씁니다([암호화 가이드 — 마스터 키 교체](encryption-guide.md#마스터-키-교체-entity-cli-rotate-key)).
- `JWT_SECRET` 을 바꾸면 발급된 토큰이 모두 무효가 됩니다(재로그인 필요).

**API 키 (`key` + `hmac_secret`) — DB 관리**

- API 키와 HMAC 시크릿은 자동 생성되어 DB(`api_keys` 엔티티)에 저장됩니다
- 생성: `./scripts/api-key.sh add --role=admin --apply`
- 목록: `./scripts/api-key.sh list`
- 삭제: `./scripts/api-key.sh delete --seq=<n> --apply`
- HMAC 시크릿 재생성: Admin API `POST /v1/admin/api-keys/:seq/regenerate-secret`

**역할 (`name` + `permissions`) — DB 관리**

- 역할은 `rbac_roles` 엔티티에 저장됩니다
- 생성: `./scripts/rbac-role.sh add --name=editor --permissions='["entity:*"]' --apply`
- 목록: `./scripts/rbac-role.sh list`
- 삭제: `./scripts/rbac-role.sh delete --name=editor --apply`

---

## 관련 문서

- [인증 가이드 (Auth Guide)](auth-guide.md)
- [Encryption Guide (암호화 가이드)](encryption-guide.md)
- [JWT 인증 가이드](jwt-auth-guide.md)

## 다음 문서

- [설정](../setup/config-guide.md)
- [API 라우트](../api-routes/api-routes.md)
- [운영 플레이북](../operations/operations-playbook.md)
- [목록으로 돌아가기](../README.md)
