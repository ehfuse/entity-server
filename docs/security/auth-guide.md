# 인증 가이드 (Auth Guide)

> 대상: 운영/인프라/SRE/온콜 엔지니어, 개발자  
> 범위: Entity Server의 인증 방식 — HMAC·JWT·RBAC

---

## 개요

Entity Server 인증은 2계층과 공통 권한 제어로 구성됩니다.

| 계층    | 방식                      | 대상              | 용도                                                      |
| ------- | ------------------------- | ----------------- | --------------------------------------------------------- |
| Layer 1 | **API Key + HMAC-SHA256** | 서비스/백엔드     | 서버 간 통신, 관리 API — 요청 무결성 + 타임스탬프 + Nonce |
| Layer 2 | **JWT (HS256)**           | 프론트엔드 사용자 | 이메일/비밀번호 로그인 → Access + Refresh 토큰 발급       |
| 공통    | **RBAC**                  | 모든 인증 방식    | 엔티티별 역할/권한 제한                                   |

요청 우선순위:

1. `X-API-Key` 헤더가 있으면 **HMAC/API Key 흐름** 우선 — `Authorization: Bearer` 가 함께 있어도 서명 검증을 건너뛰지 않습니다
2. `X-API-Key` 가 없고 `Authorization: Bearer`(또는 `token_access` 쿠키)가 있으면 **JWT 인증** 흐름
3. 둘 다 없으면 `401 Unauthorized`

알아 둘 것:

- **API 키는 항상 서명이 필요합니다.** 서명 요구 경로(`/v1/entity/*` · `/v1/admin/*` · `/v1/transaction/*`)에서 `X-API-Key` 만 싣고 서명(`X-Signature` · `X-Timestamp` · `X-Nonce`)이 없으면 `401` 입니다. `X-API-Key` 와 `Authorization: Bearer` 를 함께 싣고 서명이 없는 요청도 `401` 입니다. (`enable_hmac: false` 로 서명 검사를 끈 설치에서는 등록된 키인지만 봅니다.)
- 서명 요구 경로가 아닌 곳(`/v1/files/*` · `/v1/auth/*` · `/v1/smtp/*` · `/v1/utils/*`)에서는 `X-API-Key` 가 **등록된 키**일 때만 API 키 인증으로 받습니다. 등록되지 않은 키는 헤더가 없는 것으로 다룹니다.
- **경로는 대소문자를 구분합니다.** `/v1/Entity/...` 같은 경로는 `404` 입니다.
- 서명 요구 경로(`/v1/entity/*` · `/v1/admin/*` · `/v1/transaction/*`)는 `token_access` **쿠키만으로는 부를 수 없습니다**(`enable_hmac: true` 일 때 `401`). 사용자 토큰으로 부르려면 `Authorization: Bearer` 헤더로 보냅니다.
- **ES 로그인은 2FA 를 강제하지 않습니다 — 필요하면 앞단(앱 서버)에서 처리합니다.** ES 에는 2FA 설정 · 라우트가 없습니다(`account` 의 `totp_*` 칸은 앱 서버가 쓰는 값이며 응답에서는 빠집니다).

---

## 미들웨어 처리 순서

```
Request
  → [1] recover (패닉 핸들러)
  → [2] CORS
  → [3] TransactionID 주입
  → [4] 요청/슬로우 로깅
  → [5] HMAC 미들웨어 (활성화 시)
  → [6] Auth 미들웨어 (JWT + API Key 분기)
  → [7] RBAC 미들웨어
  → Handler
  → [8] 패킷 암호화 (2xx 응답 XChaCha20-Poly1305)
```

---

## 1. API Key + HMAC 인증

### 1.1 개요

HMAC은 요청의 **인증**과 **무결성**을 동시에 보장합니다.  
내부 서비스 간 통신, 관리 API(`/v1/admin/`)에 사용합니다.

서명을 검사하는 경로는 `/v1/entity/*` · `/v1/admin/*` · `/v1/transaction/*` 입니다.

### 1.2 요청 헤더

| 헤더           | 설명                  | 예시                |
| -------------- | --------------------- | ------------------- |
| `X-API-Key`    | 발급된 API 키         | `ak_prod_xxxxxx`    |
| `X-Timestamp`  | UNIX 초 타임스탬프    | `1708000000`        |
| `X-Nonce`      | 일회용 값 (UUID 권장) | `f47ac10b-58cc-...` |
| `X-Signature`  | HMAC-SHA256 서명      | `a3f7...` (hex)     |
| `X-Signature-Version` | 서명 판(선택) — 없거나 `1` 이면 판 1, `2` 면 판 2 | `2` |
| `Content-Type` | `application/json`    | —                   |

### 1.3 서명 생성

```
HMAC_INPUT = <method>|<path>|<timestamp>|<nonce>|<body>
SIGNATURE  = HMAC-SHA256(<hmac_secret>, HMAC_INPUT)
```

- 구분자는 파이프(`|`)입니다.
- `path`: 쿼리 문자열을 포함한 요청 URL(`/v1/entity/user/list?page=1`)입니다. 하위 호환으로 쿼리를 뺀 경로만으로 만든 서명도 받습니다.
- `body`: 요청 본문 원본 문자열 (없으면 빈 문자열). SHA-256 해시가 **아닙니다**.
- `hmac_secret`: API 키에 연결된 비밀 값 (`scripts/api-key.sh`로 관리)

**판 2** (`X-Signature-Version: 2`) — 범위 머리 `X-License-Seq` · `X-Account-Seq` 까지 서명합니다:

```
HMAC_INPUT = <method>|<path>|<timestamp>|<nonce>|<X-License-Seq>|<X-Account-Seq>|<body>
SIGNATURE  = HMAC-SHA256(<hmac_secret>, HMAC_INPUT)
```

- 머리가 없으면 그 자리는 빈 글이고 구분자 `|` 는 그대로 둡니다(예: 둘 다 없고 본문도 없으면 `GET|/p|1|n|||`). 값은 보낸 머리 글 그대로(앞뒤 공백만 뺍니다).
- `path` · `body` · 서명 계산은 판 1 과 같습니다(쿼리를 뺀 경로 서명도 받습니다). nonce 재사용 방지도 같습니다.
- 판 1 은 범위 머리가 서명 밖이라 요청을 가로챈 쪽이 머리만 바꿔 다른 라이선스 · 계정 범위로 돌릴 수 있습니다. 판 2 요청에서는 서명 밖의 옛 머리 `X-Acting-User-Seq` 로 계정을 고르지 않습니다(`X-Account-Seq` 만 봅니다).
- 고정 대조값: 비밀 `secret`, `POST`, `/v1/entity/memo/list?page=1`, `1700000000`, `nonce-1`, 라이선스 `12`, 계정 `34`, 본문 `{"a":1}` → `639957001111b2f51d37f156c909b30a3fd57583e6c11c63a929af7ff647c02a`.

### 1.4 설정

`configs/auth/security.json`:

```json
{
    "enable_hmac": true,
    "timestamp_skew_sec": 300,
    "nonce_ttl_sec": 300,
    "auth_fail_limit_per_min": 120,
    "auth_block_sec": 60,
    "nonce_store": {
        "driver": "memory"
    }
}
```

- `enable_hmac` 의 기본값은 `true` 입니다(파일이 없거나 키가 없을 때).
- `hmac_require_v2`(기본 `false`): `true` 면 서명 판 2 만 받고 판 1 은 `401 "HMAC signature version 2 required"` 입니다. `false` 면 판 1 · 판 2 를 다 받습니다. 켜기 전에 서버 로그의 `[INFO] hmac: signature v1 usage since start …` 줄(10분마다, 판 1 을 보낸 키가 있을 때만 — 키는 앞 8자만)로 아직 판 1 을 보내는 소비자가 없는지 봅니다. `X-Signature-Version` 이 `1` · `2` 밖의 값이면 `401 "Unsupported signature version"` 입니다.
- `nonce_store.driver` 는 `memory`(기본) · `redis` · `memcache` 입니다. 여러 인스턴스를 띄울 때만 `redis` · `memcache` 로 바꾸고, **이 서버 전용 주소 · `redis_prefix`** 를 적습니다(같은 호스트의 다른 서비스가 쓰는 Redis 를 그대로 가리키지 않게).
- `auth_fail_limit_per_min` · `auth_block_sec` 은 서명 검증 실패를 IP 별로 세는 제한입니다(루프백 주소는 세지 않습니다). 로그인 실패 제한은 아래 2.5 절처럼 따로 있습니다.

### 1.5 API 키 관리

```bash
# 신규 API 키 발급
./scripts/api-key.sh add --role=editor --apply

# 목록 조회
./scripts/api-key.sh list

# 삭제
./scripts/api-key.sh delete --seq=1 --apply
```

---

## 2. JWT 인증 (이메일/비밀번호)

### 2.1 활성화 조건

- `configs/auth/jwt.json` 파일 존재
- `configs/auth/jwt.json`의 `enabled: true` (환경변수 `JWT_ENABLED` 로 덮어쓸 수 있음)
- `JWT_SECRET` 환경변수 설정 — 비어 있으면 JWT 인증이 **꺼진 채** 기동합니다(경고 로그). 설정의 `${JWT_SECRET}` 이 치환되지 않은 채 남아 있어도 서명 키로 받지 않고 JWT 를 끕니다. 32바이트 미만이면 경고만 남깁니다.
- `entities/System/Auth/account.json`에 `email` + `rbac_role` 인덱스 필드 존재

### 2.2 설정

파일: `configs/auth/jwt.json`

```json
{
    "enabled": true,
    "secret": "${JWT_SECRET}",
    "access_ttl_sec": 3600,
    "refresh_ttl_sec": 1209600,
    "issuer": "entity-server"
}
```

| 필드              | 설명                         | 기본값          |
| ----------------- | ---------------------------- | --------------- |
| `enabled`         | JWT 인증 활성화 토글         | `true`          |
| `secret`          | HS256 서명 키 (`JWT_SECRET`) | (필수)          |
| `access_ttl_sec`  | Access 토큰 만료 (초)        | 3600 (1시간)    |
| `refresh_ttl_sec` | Refresh 토큰 만료 (초)       | 1209600 (14일)  |
| `issuer`          | JWT `iss` 클레임             | `entity-server` |
| `refresh_token_delivery` | 리프레시 토큰을 본문 · `X-Refresh-Token` 머리에도 실을지(`"body"`) 쿠키에만 실을지(`"cookie"`) — [auth-routes](../api-routes/auth-routes.md#post-v1authlogin) | `"body"` |
| `refresh_token_body_origins` | `"cookie"` 모드에서도 본문에 실어 줄 요청 `Origin` 목록 | `[]` |
| `revocation_store` | 폐기 목록(로그아웃 세션 · 회전된 리프레시 토큰)을 DB 표 `auth_token_revocation` 에도 둘지(`"db"`) 메모리에만 둘지(`"memory"`) | `"db"` |

> 서명 알고리즘은 **HS256 고정**입니다. `algorithm` 키는 읽지 않으며, 검증은 HMAC 계열 서명만 받습니다(RS256 등 비대칭 키는 지원하지 않습니다).

### 2.3 토큰 구조

**Access Token 클레임:**

| 클레임        | 설명                               |
| ------------- | ---------------------------------- |
| `sub`         | account seq (문자열)               |
| `email`       | 사용자 이메일                      |
| `name`        | 사용자 이름                        |
| `rbac_role`   | RBAC 역할 (admin/editor/viewer 등) |
| `license_seq` | 소속 라이선스 seq                  |
| `session_id`  | 세션 ID (Refresh 토큰과 공유)      |
| `typ`         | 토큰 종류 — `access`               |
| `iss`, `iat`, `exp` | 발급자, 발급/만료 시각       |

**Refresh Token 클레임:** `sub`, `jti`, `session_id`, `typ`(`refresh`), `iss`, `iat`, `exp`

> **토큰 종류 구분(`typ`):** Access 토큰 자리에는 `typ: access`, Refresh 토큰 자리에는 `typ: refresh` 인 토큰만 받습니다 — Refresh 토큰을 `Authorization: Bearer` 로 쓰거나 Access 토큰으로 갱신할 수 없습니다. `typ` 이 없는 옛 토큰(2026-11-11 이전 발급)은 꼴로 가려 받습니다: Access 는 `jti` 가 없고 `session_id` · `sub` 가 있는 것, Refresh 는 `jti` · `session_id` 가 있는 것.

### 2.4 엔드포인트

| 메서드 | 경로               | 설명                                 |
| ------ | ------------------ | ------------------------------------ |
| POST   | `/v1/auth/login`   | 이메일/비밀번호 로그인 → 토큰 발급   |
| POST   | `/v1/auth/refresh` | Refresh 토큰 → 새 Access · Refresh 토큰 발급(회전). `/v1/auth/token_refresh` 도 같은 동작 |
| GET    | `/v1/health`       | 브라우저 쿠키 세션 부트스트랩/연장   |
| POST   | `/v1/auth/logout`  | 세션 revoke (session_id 블랙리스트 → access·refresh 동시 무효화) |
| GET    | `/v1/auth/me`      | 현재 인증 사용자 정보 조회           |
| POST   | `/v1/auth/withdraw` | 회원 탈퇴 (JWT 필요)                |

> 회원가입 · 비밀번호 변경/재설정 · 2FA 는 ES 라우트가 아닙니다(앱 서버가 처리합니다).

> **Refresh 토큰 회전:** 갱신하면 옛 Refresh 토큰은 폐기되고 새 토큰 쌍이 나옵니다. 같은 옛 토큰으로 30초 안에 겹쳐 들어온 갱신 요청(탭 여러 개 · 모바일 복귀 직후)은 첫 요청이 받은 토큰 쌍을 그대로 돌려받습니다.

> **갱신 때의 계정 검사:** 토큰 갱신(그리고 쿠키 세션 복원)은 로그인과 같은 기준으로 계정 상태와 라이선스 만료를 봅니다. `status` 가 `active` 가 아닌 계정(정지 · 휴면 · inactive)과 만료된 라이선스의 계정은 갱신이 `401` 로 거부됩니다. 라이선스를 읽지 못한 경우(DB 일시 오류)에는 갱신을 막지 않습니다.

> **로그아웃 시 Access 토큰 즉시 무효화:** Access 토큰과 Refresh 토큰은 동일한 `session_id` 를 공유합니다. `/v1/auth/logout` 은 이 `session_id` 를 블랙리스트에 등록하므로, 같은 세션의 **Access 토큰도 만료(기본 1시간) 전에 즉시 거부**됩니다(이전에는 Refresh 토큰만 revoke 되어 Access 토큰이 만료까지 유효했습니다). Access·Refresh 검증 모두 `session_id` 블랙리스트를 확인합니다. (구버전 `session_id` 없는 토큰은 refresh `jti` 로 폴백.)

### 2.5 오류 코드

| 코드 | 엔드포인트 | 원인                                  |
| ---- | ---------- | ------------------------------------- |
| 400  | login      | 입력 누락 / 형식 오류                 |
| 401  | login      | 계정 없음 또는 비밀번호 불일치        |
| 403  | login      | 비활성(`active` 가 아닌) 계정, 라이선스 만료, 또는 `rbac_role` 미설정 |
| 429  | login      | 로그인 실패 제한 — 같은 이메일로 1분에 10번 틀리면 5분 동안 그 이메일의 로그인을 받지 않음(맞는 비밀번호도 429) |
| 400  | refresh    | token 누락                            |
| 401  | refresh    | 만료 / 변조 / revoked / 사용자 미존재 / 계정이 `active` 아님 / 라이선스 만료 |
| 403  | refresh    | 쿠키로 갱신하는데 CSRF 토큰 없음      |

> **로그인 실패 제한**은 IP 가 아니라 **이메일**(소문자) 단위로 셉니다 — 로그인은 대개 앱 서버를 거쳐 와 IP 가 모두 같기 때문입니다. 횟수 · 시간은 고정값이며 설정 키가 없습니다. 다른 이메일의 로그인에는 영향이 없습니다. 비밀번호 해시 연산은 동시에 도는 수가 제한됩니다.

### 2.6 curl 예시

```bash
# 로그인
curl -s -X POST http://localhost:8080/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@example.com","passwd":"secret"}'

# 사용자 정보 조회
TOKEN="<access_token>"
curl -s http://localhost:8080/v1/auth/me \
  -H "Authorization: Bearer $TOKEN"

# 토큰 갱신
REFRESH="<refresh_token>"
curl -s -X POST http://localhost:8080/v1/auth/refresh \
  -H "Content-Type: application/json" \
  -d "{\"refresh_token\":\"$REFRESH\"}"

# 로그아웃
curl -s -X POST http://localhost:8080/v1/auth/logout \
  -H "Content-Type: application/json" \
  -d "{\"refresh_token\":\"$REFRESH\"}"
```

### 2.7 브라우저 직접 통신과 CSRF

브라우저가 Entity Server에 직접 접속하고 JWT를 쿠키로 저장하는 경우에는 CSRF 보호가 필요합니다.

- 쿠키 기반 JWT 요청에서만 CSRF 검사
- 기본 발급 경로: GET /v1/health
- 로그인/리프레시 응답도 CSRF 토큰 재발급 가능
- 브라우저 세션 연장은 /v1/auth/refresh 직접 호출보다 health 부트스트랩 권장
- 보호 헤더 기본값: X-CSRF-Token

상세 통신 흐름, 샘플 헤더, fetch와 curl 예제는 [CSRF 보호 가이드](csrf-guide.md)를 참고하세요.

### 2.8 운영 절차

**기동 전 체크:**

1. `.env` 또는 secret manager에 `JWT_SECRET` 설정
2. `configs/auth/jwt.json` TTL/issuer 검토
3. `configs/auth/security.json` role/permission 검토

**기동 후 점검:**

1. 기동 배너의 `JWT` 항목이 켜짐인지 확인(꺼졌다면 로그에 `JWT auth disabled` 경고)
2. `/v1/auth/login`으로 토큰 발급 정상 확인
3. 발급 토큰으로 `/v1/auth/me` 확인
4. `/v1/auth/refresh` 재발급 확인
5. `/v1/auth/logout` 후 동일 refresh 재사용 차단 확인

**revoke 제한사항:**  
revoke 저장소는 기본적으로 인메모리입니다.

- 서버 재시작 시 revoke 상태 초기화
- 다중 인스턴스 간 revoke 공유 불가

revoke 저장소를 외부 스토어로 두는 설정은 없습니다(`nonce_store` 는 HMAC nonce 용이며 revoke 와 무관합니다). 다중 인스턴스에서는 로그아웃한 세션이 다른 인스턴스에서 Access 토큰 만료 때까지 유효할 수 있으므로 `access_ttl_sec` 을 짧게 둡니다.

---

## 3. RBAC (역할 기반 접근 제어)

### 3.1 개요

HMAC과 JWT는 동일한 RBAC 정책을 공유합니다.  
인증 성공 후 `rbac_role`(JWT 클레임 또는 API 키에 묶인 역할)이 역할 목록에 매핑됩니다. 역할은 DB(`rbac_roles`)에서 읽고, DB 에 없을 때만 `security.json` 의 `roles` 를 씁니다.

권한 판정 대상 경로는 `/v1/entity/*` · `/v1/transaction/*` · `/v1/admin/*` · `/v1/files/*`(GET · HEAD 제외) · `/v1/smtp/*` · `/v1/utils/*` 입니다. 경로별 권한 표와 사용자 토큰에만 걸리는 제한(시스템 엔티티 · 라이선스 격리)은 [보안 설정 가이드](security.md)를 참고하세요.

### 3.2 역할 매핑

| 역할      | 설명        | 핵심 권한                        |
| --------- | ----------- | -------------------------------- |
| `admin`   | 전체 관리자 | `*` (모든 권한)                  |
| `editor`  | 편집자      | CRUD + history + rollback        |
| `viewer`  | 조회자      | read/list/count/query            |
| `auditor` | 감사자      | read/list + history + stats      |
| `user`    | 일반 사용자 | meta/read/list/count — 쓰기 불가 |

> `role` vs `rbac_role`
>
> - `role`: 비즈니스 업무 구분용 (권한 판정에 사용 안 함)
> - `rbac_role`: 인증/인가 전용 — JWT 클레임, RBAC 판정에서 사용

### 3.3 JWT Locals (인증 성공 후 핸들러에서 사용 가능한 값)

| key               | 설명                     |
| ----------------- | ------------------------ |
| `account_seq`     | int64 — 사용자 seq       |
| `rbac_role`       | string — 역할            |
| `auth_method`     | `"jwt"` 또는 `"api_key"` |
| `jwt_email`       | 사용자 이메일            |
| `jwt_name`        | 사용자 이름              |
| `jwt_license_seq` | int64 — 라이선스 seq     |

---

## 4. 환경 변수 요약

| 환경 변수        | 필수 | 설명                                           |
| ---------------- | ---- | ---------------------------------------------- |
| `JWT_SECRET`     | JWT 사용 시 | JWT HS256 서명 키 (32바이트 이상 권장). 비면 JWT 인증이 꺼집니다 |
| `ENCRYPTION_KEY` | ✅   | XChaCha20-Poly1305 데이터 암호화 키 (32바이트) |

---

## 5. 장애 대응

### JWT 서버가 기동 실패

```
JWT configuration prerequisite failed
```

원인: `entities/System/Auth/account.json` 미존재 또는 `index`에 `email`/`rbac_role` 누락  
조치: `./scripts/normalize-entities.sh --apply` 실행 후 재기동

### 모든 보호 API가 401

점검:

- `JWT_SECRET` 인스턴스 간 불일치
- `JWT_SECRET` 이 비어 JWT 인증이 꺼진 채 기동(로그에 `JWT auth disabled`)
- `X-API-Key` 를 서명 없이 실었는지(서명 요구 경로는 `Missing security headers` 401)
- Access Token 만료 (TTL 설정 확인)
- `Authorization: Bearer` 헤더 전달 여부

조치: secret 일치화 → 롤링 재배포, 클라이언트 토큰 재발급 유도

### Refresh 토큰만 401

점검:

- refresh 토큰 만료 (기본 14일)
- 로그아웃 후 동일 토큰 재사용
- 계정 `status` 가 `active` 가 아니거나 라이선스가 만료됨
- 서버 재시작으로 인메모리 revoke 목록 초기화 후 키 회전 여부

조치: 재로그인 안내, 키 회전 절차 점검

### 특정 role만 403 증가

점검:

- `configs/auth/security.json` role 권한 변경 이력
- account 엔티티의 `rbac_role` 데이터 정합성

조치: role 정책 롤백 또는 데이터 정정

---

## 6. 보안 운영 원칙

- 운영 환경 HTTPS 필수
- 토큰 원문 로그 저장 금지
- `JWT_SECRET` 정기 회전
- 최소 권한(Role) 원칙 유지
- revoke 저장소는 인메모리입니다(재시작 시 초기화, 인스턴스 간 공유 안 됨) — `access_ttl_sec` 을 짧게 유지

---

## 7. 빠른 점검 체크리스트

- [ ] 기동 배너의 `JWT` 항목 켜짐 확인
- [ ] `/v1/auth/login` 200 확인
- [ ] `/v1/auth/me` 200 확인
- [ ] `/v1/auth/refresh` 200 확인
- [ ] `/v1/auth/logout` 후 Refresh 재사용 차단 확인
- [ ] 401/403 비율 정상 범위 확인
- [ ] 다중 인스턴스 환경에서 revoke 가 공유되지 않음을 감안해 `access_ttl_sec` 확인

---

## 8. 관련 문서

- [인증](auth-guide.md)
- [JWT 인증](jwt-auth-guide.md)
- [보안](security.md)
- [암호화](encryption-guide.md)

---

## 9. 다음 문서

- [설정](../setup/config-guide.md)
- [API 라우트](../api-routes/api-routes.md)
- [운영 플레이북](../operations/operations-playbook.md)
- [목록으로 돌아가기](../README.md)
