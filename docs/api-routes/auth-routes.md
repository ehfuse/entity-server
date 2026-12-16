# 인증 라우트 (`/v1/auth`)

인증·계정 관리 API 엔드포인트를 설명합니다.

---

## 목차

- [공개 라우트 (인증 불필요)](#public-routes)
- [JWT 보호 라우트](#jwt-routes)
- [계정 관리](#account-management)

---

<a id="public-routes"></a>

## 공개 라우트 (인증 불필요)

API Key, JWT 모두 불필요한 공개 엔드포인트입니다.

> `/v1/auth` 라우트는 `configs/auth/jwt.json` 으로 JWT 가 켜져 있고 `JWT_SECRET` 이 채워진 설치에서만 등록됩니다. 경로는 대소문자를 구분합니다(`/v1/auth/Login` 은 404).

| 메서드 | 경로               | 설명                            |
| ------ | ------------------ | ------------------------------- |
| `POST` | `/v1/auth/login`         | 이메일+비밀번호 로그인          |
| `POST` | `/v1/auth/refresh`<br>`/v1/auth/token_refresh` | Access Token 재발급 (두 경로는 동일) |
| `POST` | `/v1/auth/logout`        | 로그아웃 (세션 무효화 — Access·Refresh 동시 거부) |

---

### `POST /v1/auth/login`

이메일과 비밀번호로 로그인합니다. 성공 시 Access Token + Refresh Token 쌍을 반환합니다.
`account` 엔티티에서 이메일로 사용자를 조회하고 `passwd` 필드와 비교합니다.

**요청 본문**:

```json
{
    "email": "admin@example.com",
    "passwd": "password"
}
```

**응답 (200)**:

```json
{
    "ok": true,
    "data": {
        "access_token": "eyJhbGciOi...",
        "refresh_token": "eyJhbGciOi...",
        "expires_in": 3600
    }
}
```

- 임시 비밀번호로 로그인했거나 계정의 `force_password_change` 가 켜져 있으면 `data.force_password_change: true` 가 함께 옵니다.
- 같은 이메일이 여러 라이선스에 있으면 요청 헤더 `X-Login-License-Seq: <라이선스 번호>` 로 로그인할 라이선스를 지정합니다. 없으면 seq 가 가장 낮은 계정으로 인증합니다.

> **2FA**: ES 로그인은 2FA 를 강제하지 않습니다 — 필요하면 앞단(앱 서버)에서 처리합니다. ES 에는 2FA 검증 · 설정 라우트(`/v1/auth/2fa/*`)가 없고, 로그인 응답에 `requires_2fa` · `two_factor_token` · `setup_token` 이 실리지 않습니다. `account` 의 `totp_*` 칸은 앱 서버가 쓰는 값이며 ES 는 응답에서 빼기만 합니다.

응답 헤더에도 동일한 토큰이 포함됩니다:

- `X-Access-Token: <access_token>`
- `X-Refresh-Token: <refresh_token>` (`refresh_token_delivery: "body"` 일 때만 — 아래)

같은 토큰이 HttpOnly 쿠키 `token_access` · `token_refresh` 로도 내려갑니다(쿠키 인증). CSRF 검사가 켜져 있으면 CSRF 쿠키도 함께 발급됩니다 — [CSRF 가이드](../security/csrf-guide.md) 참고.

> **리프레시 토큰 전달 방식** (`configs/auth/jwt.json` 의 `refresh_token_delivery`): 로그인 · 갱신 응답에서 리프레시 토큰을 어디에 싣는지 정합니다. 쿠키 `token_refresh` 는 어느 쪽이든 늘 내려갑니다.
>
> | 값 | 본문 `data.refresh_token` | 응답 머리 `X-Refresh-Token` |
> | --- | --- | --- |
> | `"body"` (기본 · 설정 없음) | 실음 | 실음 |
> | `"cookie"` | 요청 머리 `X-Refresh-Token-Delivery: body` 가 있거나 요청 `Origin` 이 `refresh_token_body_origins` 에 들 때만 실음 | 싣지 않음 |
>
> `"cookie"` 는 페이지 스크립트(XSS)가 본문 · 머리에서 14일짜리 리프레시 토큰을 읽어 가지 못하게 하려는 것입니다. 쿠키를 쓰지 못하는 앱 · 서버 간 호출은 `X-Refresh-Token-Delivery: body` 를 보내거나 그 `Origin` 을 `refresh_token_body_origins`(배열, 기본 빈 값 — 끝의 `/` 는 무시, 대소문자 구분 없음)에 적습니다. 갱신 요청은 어느 모드에서나 본문 `refresh_token` · 쿠키 둘 다 받습니다. `/v1/health` 세션 복원(`X-Session-Bootstrap: 1`)의 `X-Refresh-Token` 머리도 같은 규칙을 따릅니다.

**에러**:

| 코드 | 사유                                                                                           |
| ---- | ---------------------------------------------------------------------------------------------- |
| 400  | email 또는 passwd 누락, 이메일 형식 오류, 길이 초과(email 320자 · passwd 128자)                |
| 401  | 이메일/비밀번호 불일치, 임시 비밀번호 만료                                                     |
| 403  | 계정 상태가 `active` 가 아님(`"Account is not active"`) 또는 `rbac_role` 미설정                |
| 403  | 휴면 계정(`dormant`) — `"Account is dormant. Use POST /api/v1/auth/reactivate to reactivate."` |
| 403  | 라이선스 만료 — `code: "LICENSE_EXPIRED"`, `"License expired"`                                 |
| 429  | 로그인 실패 제한 — `"Too many failed login attempts. Try again later."`                        |

> **로그인 실패 제한**: 같은 이메일로 1분에 10번 틀리면 5분 동안 그 이메일의 로그인을 429 로 받지 않습니다(막힌 동안은 맞는 비밀번호도 429). IP 가 아니라 이메일(소문자)로 셉니다 — 로그인은 앱 서버를 거쳐 와 IP 가 모두 같기 때문입니다. 다른 이메일은 영향을 받지 않습니다.

> **휴면 계정**: `status: "dormant"`인 계정은 로그인이 거부됩니다. ES 의 `/v1/auth` 라우트에는 재활성화 엔드포인트가 없습니다(안내 메시지의 경로는 앱 서버 쪽 경로입니다).

---

### `POST /v1/auth/refresh`

> `POST /v1/auth/token_refresh`는 이 라우트의 별칭으로, 동일한 핸들러로 처리됩니다.

Refresh Token으로 새 Access Token을 발급합니다.
Refresh Token의 유효성을 검증하고, `account` 엔티티에서 최신 `rbac_role`을 다시 읽어 반영합니다.

- 갱신할 때마다 계정 상태와 라이선스 만료를 로그인과 같은 기준으로 다시 봅니다. `status` 가 `active` 가 아니거나(정지 · 휴면 · 탈퇴) 라이선스가 만료됐으면 401 로 거부합니다. 라이선스를 읽지 못한 경우(DB 오류)는 갱신을 막지 않습니다.
- Refresh Token 자리에 Access Token 을 넣으면 거부합니다 — 토큰에는 종류를 나타내는 `typ` 클레임(`access` | `refresh`)이 있습니다. `typ` 가 없는 옛 토큰은 꼴(jti · session_id · sub)로 가려 받습니다.
- 본문에 `refresh_token` 이 없으면 쿠키 `token_refresh` 를 씁니다. 쿠키로 갱신할 때 CSRF 검사가 켜져 있으면 CSRF 토큰(`X-CSRF-Token` 헤더 = CSRF 쿠키 값)이 있어야 하며, 없으면 403 `CSRF token required` 입니다.

**요청 본문**:

```json
{
    "refresh_token": "eyJhbGciOi..."
}
```

**응답 (200)**:

```json
{
    "ok": true,
    "data": {
        "access_token": "eyJhbGciOi...",
        "refresh_token": "eyJhbGciOi...",
        "expires_in": 3600
    }
}
```

응답 헤더: `X-Access-Token: <access_token>`, `X-Refresh-Token: <refresh_token>` (쿠키 `token_access` · `token_refresh` 도 새 값으로 바뀝니다)

`refresh_token_delivery: "cookie"` 면 본문 `refresh_token` 과 `X-Refresh-Token` 머리가 로그인과 같은 규칙으로 빠집니다(위 「리프레시 토큰 전달 방식」).

**에러**:

| 코드 | 사유                                                                              |
| ---- | --------------------------------------------------------------------------------- |
| 400  | refresh_token 누락(본문 · 쿠키 모두 없음), 길이 초과                              |
| 401  | 만료되었거나 블랙리스트에 등록된 토큰, Refresh Token 이 아닌 토큰                 |
| 401  | 계정 상태가 `active` 가 아님, 라이선스 만료, 계정 없음 또는 `rbac_role` 미설정    |
| 403  | 쿠키로 갱신하는데 CSRF 토큰 없음                                                  |

> **쿠키 세션 복원**: `GET /v1/health` 에 `X-Session-Bootstrap: 1` 헤더와 쿠키를 실어 보내면 같은 기준(계정 상태 · 라이선스 만료)으로 세션을 복원하고, 안 되면 `authenticated: false` 로 답합니다.

---

### `POST /v1/auth/logout`

세션(`session_id`)을 서버 측 블랙리스트에 등록하여 무효화합니다.
Access Token과 Refresh Token은 동일한 `session_id`를 공유하므로, 로그아웃 시
**Access Token도 만료(기본 1시간) 전에 즉시 거부**되고 해당 Refresh Token으로도 재발급이 불가능합니다.
(검증 시 Access·Refresh 모두 `session_id` 블랙리스트를 확인합니다. 구버전 `session_id` 없는 토큰은 Refresh `jti`로 폴백합니다.)

> **블랙리스트 구현**: 메모리 목록과 기본 DB 그룹의 시스템 표 `auth_token_revocation` 에 함께 둡니다(`jwt.json` 의 `revocation_store` — 기본 `"db"`, `"memory"` 면 예전처럼 메모리만). 표에는 세션 ID · 회전된 Refresh `jti` 의 SHA-256 16진(`value`) · 종류(`kind`: `session` | `jti`) · 만료 시각(`expires_time` = 토큰 만료)만 두고 토큰 원문은 두지 않습니다.
> - 서버를 다시 띄워도 기동 때 만료 전 항목을 읽어 들여, 로그아웃한 세션 · 회전된 옛 Refresh Token 이 남은 수명 동안 다시 통하지 않습니다.
> - 같은 DB 를 쓰는 다른 인스턴스(무중지 재기동의 두 인스턴스 등)의 로그아웃은 늦어도 5초 안에 반영됩니다(메모리에 없으면 표를 보고, "없다" 는 결과는 5초 동안 기억합니다).
> - 표에 쓰지 못하면 로그아웃은 그대로 성공하고 그 인스턴스 메모리에만 남깁니다(경고 로그). 표를 읽지 못하면 폐기되지 않은 것으로 봅니다(DB 가 흔들릴 때 전원이 로그아웃되지 않게).
> - 대기 서버(`SERVER_ROLE=standby`)는 표를 읽기만 합니다(복제 DB). 대기 서버가 받은 로그아웃은 그 인스턴스 메모리에만 남습니다.
> - 만료된 행은 5분마다 지웁니다.
>
> Refresh Token이 이미 만료된 경우에도 성공으로 응답합니다.

**요청 본문**:

```json
{
    "refresh_token": "eyJhbGciOi..."
}
```

**응답 (200)**:

```json
{
    "ok": true,
    "message": "Logged out"
}
```

본문에 `refresh_token` 이 없으면 쿠키 `token_refresh` 를 씁니다. 어느 쪽에도 없으면 쿠키만 지우고 성공으로 응답합니다. 로그아웃하면 인증 쿠키와 CSRF 쿠키가 지워집니다.

**에러**:

| 코드 | 사유                                   |
| ---- | -------------------------------------- |
| 403  | 쿠키로 로그아웃하는데 CSRF 토큰 없음   |

---

<a id="jwt-routes"></a>

## JWT 보호 라우트

`Authorization: Bearer <access_token>` 헤더(또는 쿠키 `token_access`)가 필수인 라우트입니다. Access Token 자리에 Refresh Token 을 넣으면 거부합니다(`typ` 클레임).

| 메서드 | 경로                | 설명                    |
| ------ | ------------------- | ----------------------- |
| `GET`  | `/v1/auth/me`       | 현재 로그인 사용자 정보 |
| `POST` | `/v1/auth/withdraw` | 현재 로그인 사용자 탈퇴 |

---

### `GET /v1/auth/me`

현재 로그인한 사용자의 `account` 엔티티 데이터를 반환합니다.
`passwd` · `temp_password_hash` · `temp_password_issued_time` · `totp_secret` · `totp_recovery_codes` 필드는 응답에서 자동으로 제거됩니다.

**헤더**: `Authorization: Bearer <access_token>` 필수

**응답 (200)**:

```json
{
    "ok": true,
    "data": {
        "seq": 1,
        "email": "admin@example.com",
        "name": "관리자",
        "rbac_role": "admin",
        "status": "active"
    }
}
```

**에러**:

| 코드 | 사유                |
| ---- | ------------------- |
| 401  | 토큰 없음 또는 만료 |
| 404  | 계정 없음           |

---

### `POST /v1/auth/withdraw`

현재 로그인한 사용자를 탈퇴 처리하고 `account.status`를 `inactive`로 변경합니다. 이메일은 `<이메일>#<seq>` 꼴로 바뀝니다(같은 이메일로 다시 가입할 수 있게).
비밀번호 기반 계정은 요청 본문에 비밀번호를 포함해야 합니다.

> 이 라우트는 앱 서버 없이 ES 를 단독으로 쓸 때를 위한 것입니다. 앱 서버를 쓰는 설치에서는 앱 서버의 탈퇴 경로를 씁니다(연결된 `account_oauth` 삭제 등은 앱 서버가 처리합니다).

**헤더**: `Authorization: Bearer <access_token>` 필수

**요청 본문** (비밀번호 계정인 경우):

```json
{
    "passwd": "password"
}
```

**응답 (200)**:

```json
{
    "ok": true,
    "message": "Account withdrawn"
}
```

**에러**:

| 코드 | 사유                           |
| ---- | ------------------------------ |
| 400  | 비밀번호 계정인데 passwd 누락  |
| 401  | 인증 없음 또는 비밀번호 불일치 |
| 403  | 관리자 계정은 자가 탈퇴 불가   |
| 404  | account 레코드를 찾을 수 없음  |

---

<a id="account-management"></a>

## 계정 관리

### 휴면 계정

ES 는 계정을 자동으로 휴면 전환하지 않고, 휴면 해제(재활성화) 라우트도 없습니다. `account.status` 를 `dormant` 로 바꾸는 것과 되돌리는 것은 앱 서버(또는 관리자 API)의 몫입니다.
ES 는 `status: "dormant"` 인 계정의 로그인을 403 으로, 토큰 갱신을 401 로 거부하기만 합니다.

### 회원 탈퇴

`POST /v1/auth/withdraw`로 계정을 비활성화합니다. 탈퇴된 계정은 `status: "inactive"` 상태가 되며 로그인도 토큰 갱신도 할 수 없습니다.

> **복구**: 관리자가 `/v1/admin/` API를 통해 수동으로 status를 `active`로 복원할 수 있습니다.

---

## 관련 문서

- [API 라우트](api-routes.md)
- [관리자 라우트](admin-routes.md)
- [엔티티 라우트](entity-routes.md)
- [파일 라우트](files-routes.md)
- [훅](../data/hooks.md)
- [가입 라우트](join-routes.md)
- [SMTP 라우트](smtp-routes.md)
- [유틸리티 라우트](utils-routes.md)
- [Auth Guide (인증 상세)](../security/auth-guide.md)
