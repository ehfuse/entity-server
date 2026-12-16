# API 라우트

Entity Server의 API 엔드포인트 개요 및 공통 규격을 설명합니다.

상세 엔드포인트는 아래 파일을 참조하세요:

- **[엔티티 라우트](entity-routes.md)** — `/v1/entity/:entity` 엔티티 CRUD API · `/v1/transaction/*`
- **[인증 라우트](auth-routes.md)** — `/v1/auth/*` 인증·계정 관리 API
- **[훅 가이드](../data/hooks.md)** — 엔티티 생명주기 훅 타입/시점/바인딩
- **[관리자 라우트](admin-routes.md)** — `/v1/admin` 관리자 API (엔티티 · 설정 · 역할 · API 키 · 계정 · 라이선스 · 삭제 보존함 · 백업)
- **[파일 라우트](files-routes.md)** — `/v1/files/:entity` 파일 API
- **[SMTP 라우트](smtp-routes.md)** — `/v1/smtp` 이메일 API (3개)
- **[편의 기능 라우트](utils-routes.md)** — `/v1/utils` QR 코드 · 바코드 · 주소 · PDF 변환 편의 API
- **[History · Revision · Rollback](../data/history-revision-guide.md)** — 이력 저장 시점, 트랜잭션 ID, 롤백 원리

<a id="summary"></a>

## 공통 목록

- [기본 정보](#base-info)
- [인증 헤더](#auth-headers)
- [훅 실행 제어 (skipHooks)](#skip-hooks)
- [권한 (RBAC)](#permissions)
- [헬스 체크](#health-check) — `GET /v1/health`
- [에러 응답](#error-response)
- [보안 고려사항](#security)
- [참고 문서](#references)

<a id="base-info"></a>

## 기본 정보

- **Base URL**: `http://localhost:47200/v1`
- **인증**: HMAC-SHA256 + API Key(서버 간 호출) 또는 JWT(사용자 토큰)
- **Content-Type**: `application/json`
- **HTTP 메서드**: POST/GET 모두 지원
- **경로는 대소문자를 구분합니다** — `/v1/entity/user/LIST`, `/V1/entity/user/list` 는 404 입니다.
- **이 서버가 제공하는 라우트 묶음**: `/v1/entity` · `/v1/transaction` · `/v1/admin` · `/v1/auth` · `/v1/files` · `/v1/smtp` · `/v1/utils` · `/v1/health`. 문자 · 알림톡 · 친구톡 · 푸시 · 결제(PG) · 본인인증 · 2FA 는 ES 가 다루지 않습니다 — 앱 서버가 합니다.

### HTTP 메서드 선택 가이드

| 작업 유형                                 | 메서드            | 설명                        |
| ----------------------------------------- | ----------------- | --------------------------- |
| 조회 (Get, List, Query, Meta, History)    | **GET** 또는 POST | RESTful, 브라우저 캐싱 가능 |
| 생성/수정/삭제 (Submit, Delete, Rollback) | **POST 만**       | RESTful 원칙, 부작용 방지   |

> **참고**:
>
> - 조회 작업: GET/POST 모두 허용
> - 변경 작업: POST만 허용 (Submit, Delete, Rollback)
> - HMAC 인증은 메서드를 서명에 포함하므로 안전합니다.

<a id="auth-headers"></a>

## 인증 헤더

인증 방식별 상세 절차(HMAC 서명식, JWT 발급/검증, RBAC)는
**[Auth Guide](../security/auth-guide.md)**를 기준으로 사용하세요.

이 문서에는 라우트 호출에 필요한 최소 헤더만 요약합니다.

- **HMAC + API Key**

```http
X-API-Key: <api-key>
X-Timestamp: <unix-seconds>
X-Nonce: <unique-nonce>
X-Signature: <hmac-sha256-hex>
X-Signature-Version: 2   # 선택 — 판 2 는 X-License-Seq · X-Account-Seq 까지 서명(Auth Guide 1.3)
```

- **JWT**

```http
Authorization: Bearer <access-token>
```

### 인증 규칙

| 경로                                                    | 인증                                                                 |
| ------------------------------------------------------- | -------------------------------------------------------------------- |
| `/v1/entity/*` · `/v1/admin/*` · `/v1/transaction/*`    | 서명된 API Key(HMAC) 또는 JWT. **API Key 는 항상 서명이 필요**합니다 |
| `/v1/files/*` · `/v1/smtp/*` · `/v1/utils/*`            | 등록된 API Key(서명 검사 없음) 또는 JWT                              |
| `GET` · `HEAD /v1/files/:uuid`                          | 핸들러가 판단(공개 파일 · 임시 토큰 링크는 인증 불필요)              |
| `/v1/auth/login` · `refresh` · `token_refresh` · `logout` | 인증 불필요                                                        |
| `/v1/auth/me` · `/v1/auth/withdraw`                     | JWT                                                                  |
| `/v1/health`                                            | 인증 불필요                                                          |

- **`X-API-Key` 가 있으면 `Authorization: Bearer` 가 함께 있어도 서명을 검증합니다.** 서명 요구 경로(`/v1/entity` · `/v1/admin` · `/v1/transaction`)에 키와 Bearer 를 함께 싣고 서명이 없으면 401 입니다. 서명이 검증된 요청만 키 인증으로 받습니다.
- JWT 가 꺼진 설치에서는 Bearer 헤더로 서명 검사를 건너뛰지 못합니다.
- 등록되지 않은 `X-API-Key` 는 없는 것으로 다룹니다(서명 요구 경로에서는 401 `Invalid API key`).
- 쿠키 인증(`token_access`)만으로는 `/v1/entity/*` · `/v1/admin/*` · `/v1/transaction/*` 를 부를 수 없습니다(서명 검사가 켜져 있으면 Bearer 헤더나 서명된 키가 필요합니다).
- 액세스 토큰과 리프레시 토큰은 `typ` 클레임으로 종류를 가립니다 — 리프레시 토큰을 `Authorization: Bearer` 에 넣으면 거부합니다.
- 서명된 API Key 요청은 `X-Account-Seq`(행위 계정) · `X-License-Seq`(요청의 라이선스 범위) 헤더를 실을 수 있습니다 — [계정 · 라이선스 주입](../account-license-injection.md) 참고.
- `enable_hmac: false` 로 서명 검사를 끈 설치에서는 등록된 키인지만 봅니다.

---

<a id="permissions"></a>

## 권한 (RBAC)

`enable_rbac` 가 켜져 있으면 경로에서 필요한 권한을 뽑아 호출자의 역할(API Key 에 묶인 역할 또는 토큰의 `rbac_role`)과 견줍니다. `"*"` 는 모든 권한, `"entity:*"` 는 그 범주 전체입니다.

| 경로                                                         | 필요한 권한                                   |
| ------------------------------------------------------------ | --------------------------------------------- |
| `/v1/entity/:entity/meta`                                    | `entity:meta`                                 |
| `/v1/entity/:entity/validate`                                | `entity:validate`                             |
| `/v1/entity/:entity/list`                                    | `entity:list`                                 |
| `/v1/entity/:entity/count`                                   | `entity:count`                                |
| `/v1/entity/:entity/query`                                   | `entity:query`                                |
| `/v1/entity/:entity/submit` · `batch-submit`                 | `entity:create`                               |
| `/v1/entity/:entity/:seq` · `find`                           | `entity:read`                                 |
| `/v1/entity/:entity/history/:seq`                            | `entity:history`                              |
| `/v1/entity/:entity/rollback/:history_seq`                   | `entity:rollback`                             |
| `/v1/entity/:entity/delete/:seq`                             | `entity:delete` (`?purge=true` 는 사용자 토큰이면 `entity:purge` 도) |
| `/v1/transaction/rollback/:transaction_id`                   | `entity:rollback`                             |
| `/v1/transaction/start` · `submit` · `commit/:transaction_id` | 경로 권한 없음 — op 마다 그 엔티티의 권한과 엔티티 범위를 확인 |
| `/v1/files/:entity/upload` · `replace/:uuid` · `attach/:uuid` (나눠 올리기 · 옮기기 포함) | `files:upload`     |
| `/v1/files/:entity/list`                                     | `files:list`                                  |
| `/v1/files/:entity/download/:uuid` · `meta/:uuid`, `/v1/files/token/:uuid` | `files:download`                |
| `/v1/files/:entity/delete/:uuid`                             | `files:delete`                                |
| `/v1/admin/*`                                                | [관리자 라우트 — 권한](admin-routes.md#admin-permissions) 참고 |
| `/v1/smtp/send` · `status/:seq` · `template/*`               | `smtp:send` · `smtp:status` · `smtp:templates` |
| `/v1/utils/qrcode*` · `barcode`                              | `utils:qrcode` · `utils:barcode`              |

- 위 표에 없는 동작 이름(`/v1/entity/:entity/<모르는 동작>`, `/v1/files/:entity/<모르는 동작>`)은 어떤 역할에도 허용하지 않습니다(403).
- **사용자 토큰(JWT)은 시스템 엔티티 `api_keys` · `rbac_roles` · `license` 를 `/v1/entity` 로 다루지 못합니다**(관리자 역할도 403 `Entity access denied`). 관리 API(`/v1/admin/roles` · `api-keys` · `licenses`)나 서명된 API Key 로 다룹니다.
- 사용자 토큰이 `account` 의 `rbac_role` 을 쓰려면 `admin:accounts` 권한이 있어야 합니다(자기 행에 지금 역할을 그대로 되보내는 것은 허용).
- 사용자 토큰의 요청 본문 `license_seq` 가 토큰의 라이선스와 다르면 거부합니다(`admin:licenses` 가 있으면 허용).
- API Key 는 역할의 권한에 더해 키의 엔티티 허용 목록(`entities`)도 봅니다.
- `GET` · `HEAD /v1/files/...` 는 권한 검사 대신 핸들러가 공개 여부 · 라이선스를 직접 판단합니다.
- `enable_rbac: false` 인 설치에서는 위 권한 · 시스템 엔티티 · `license_seq` 보호가 걸리지 않습니다.

---

<a id="auth-routes"></a>

## 인증 라우트 (`/v1/auth`)

상세 엔드포인트는 **[인증 라우트](auth-routes.md)**를 참조하세요.

---

<a id="skip-hooks"></a>

## 훅 실행 제어 (`skipHooks`)

엔티티 조회, 생성, 수정, 삭제 작업 시 설정된 훅(hook)을 건너뛸 수 있습니다.

### 사용 사례

- **관리자 작업**: 관리자가 직접 데이터를 수정할 때 부가 작업 방지
- **대량 작업**: 벌크 데이터 가져오기/내보내기 시 성능 향상
- **디버깅**: 훅 없이 순수한 CRUD 동작만 테스트

### 사용 방법

`skipHooks=true` 쿼리 파라미터를 추가합니다:

```bash
# 훅 없이 조회 (GET)
curl http://localhost:47200/v1/entity/account/1?skipHooks=true

# 훅 없이 생성 (POST)
curl -X POST http://localhost:47200/v1/entity/account/submit?skipHooks=true \
  -H "Content-Type: application/json" \
  -d '{"name": "홍길동"}'

# 훅 없이 삭제 (POST)
curl -X POST http://localhost:47200/v1/entity/account/delete/1?skipHooks=true
```

> `skipHooks=true` 는 **API Key 인증 요청이거나 `rbac_role` 이 `admin` 인 사용자 토큰**일 때만 받아들입니다. 그 밖의 호출자가 보내면 무시하고 훅을 실행합니다.

### 동작

- **기본값**: `false` (훅이 정상적으로 실행됨)
- **`skipHooks=true`**: 모든 훅 실행 건너뛰기
    - `after_get`, `after_list` 훅 미실행
    - `before_insert`, `after_insert` 훅 미실행
    - `before_update`, `after_update` 훅 미실행
    - `before_delete`, `after_delete` 훅 미실행
    - Submit/Delete 훅도 실행되지 않음

### 주의사항

- 훅에서 수행하던 검증, 알림, 연관 데이터 처리 등이 건너뛰어집니다.
- 데이터 일관성에 영향을 줄 수 있으므로 신중하게 사용하세요.

---

<a id="health-check"></a>

## 헬스 체크 (`/v1/health`)

서버 상태를 확인합니다 (인증 불필요).

**엔드포인트**: `GET /v1/health`

**응답**:

```json
{
    "ok": true,
    "status": "ok"
}
```

- 패킷 암호화가 켜져 있으면 `packet_encryption: true`, CSRF 설정의 `issue_on_health` 가 켜져 있으면 `csrf_enabled: true` 가 붙고 CSRF 쿠키를 발급합니다.
- 요청 헤더 `X-Session-Bootstrap: 1` 과 인증 쿠키(`token_access` · `token_refresh`)를 함께 보내면 쿠키로 세션을 복원하고 `authenticated: true | false` 를 돌려줍니다(JWT 가 켜진 설치). 정지 · 휴면 · 탈퇴 계정과 만료 라이선스는 `authenticated: false` 입니다.

---

<a id="error-response"></a>

## 에러 응답

모든 에러는 다음 형식으로 반환됩니다:

```json
{
    "ok": false,
    "message": "에러 메시지"
}
```

일부 오류는 `code` 필드가 함께 옵니다(예: 로그인 때 라이선스 만료 — `"code": "LICENSE_EXPIRED"`).

### HTTP 상태 코드

| 코드 | 의미                           |
| ---- | ------------------------------ |
| 200  | 성공                           |
| 400  | 잘못된 요청 (유효성 검증 실패) |
| 401  | 인증 실패 (API Key, HMAC 서명, JWT) |
| 403  | 권한 없음 (RBAC, 시스템 엔티티, 다른 라이선스, CSRF) |
| 404  | 리소스 없음 (다른 라이선스의 행 · 파일 포함, 대소문자가 다른 경로) |
| 409  | 충돌 (삭제 보존함 복구 때 번호 · unique 값이 이미 쓰임) |
| 413  | 요청이 너무 큼 (PDF 변환 상한 초과 등) |
| 429  | 인증 실패 누적(같은 IP 의 서명 실패, 같은 이메일의 로그인 실패), SMTP 발송 한도 |
| 500  | 서버 내부 오류                 |
| 503  | 일시적으로 처리 불가 (PDF 변환 자리 없음, 백업 미설정) |

---

<a id="security"></a>

## 보안 고려사항

### Nonce Store

HMAC 인증 사용 시 Nonce 저장소를 설정하여 replay attack 방지:

```json
// configs/auth/security.json
{
    "nonce_store": {
        "driver": "redis", // "memory"(기본) | "redis" | "memcache"
        "redis_addr": "localhost:6379",
        "redis_password": "",
        "redis_db": 0,
        "redis_prefix": "nonce:"
    }
}
```

| Driver   | 용도                                |
| -------- | ----------------------------------- |
| memory   | 개발/테스트 (서버 재시작 시 초기화) |
| redis    | 프로덕션 (영속성 + 멀티 서버)       |
| memcache | 간단한 분산 환경 (메모리만)         |

> `driver` 를 적지 않으면 `memory` 입니다. `redis` 로 둘 때는 같은 호스트의 다른 서비스와 Redis 를 나눠 쓰지 않는지(`redis_db` · `redis_prefix`) 확인하세요.

### API Key

API Key 는 시스템 엔티티 `api_keys` 에 등록합니다(관리 API `/v1/admin/api-keys` 또는 `entity-cli`). 키마다 역할(`role`)과 엔티티 허용 목록(`entities`)이 묶이며, 엔티티와 관리자 API 는 같은 키를 쓰고 실제 권한 통제는 RBAC 로 수행합니다. 호출하는 쪽은 발급받은 키 값과 HMAC 시크릿을 자기 환경 변수에 둡니다:

```bash
# 호출하는 쪽의 .env
API_KEY=api-key
```

↑ [전체 목록 요약으로 이동](#summary)

---

<a id="references"></a>

## 관련 문서

- [관리자 라우트](admin-routes.md)
- [엔티티 라우트](entity-routes.md)
- [파일 라우트](files-routes.md)
- [Join 가이드](join-routes.md)
- [SMTP 라우트](smtp-routes.md)

## 다음 문서

- [시작하기](../setup/getting-started.md)
- [설정](../setup/config-guide.md)
- [목록으로 돌아가기](../README.md)
