# SMTP 이메일 발송 가이드

Entity Server는 SMTP 프로토콜을 통해 이메일을 비동기 발송하는 기능을 내장하고 있습니다.

> 엔티티 서버가 직접 보내는 알림은 **이메일(SMTP)과 웹훅**뿐입니다. 문자(SMS) · 알림톡 · 친구톡 · 푸시는 앱 서버가 맡습니다 — 엔티티 서버에는 그 API(`/v1/sms` 등)와 훅 타입이 없습니다.

## 개요

엔티티 훅 시스템의 `smtp` 타입을 사용하면, **엔티티에 insert 한 번으로 이메일이 자동으로 발송**됩니다.

```
클라이언트 → POST /v1/entity/smtp_msg/submit (insert)
                ↓
         after_insert 훅 (smtp 타입)
                ↓
         smtp_log(pending) 레코드 생성
                ↓
         디스패처 → CAS claim → 워커 풀
                ↓
         go-mail 라이브러리로 실제 SMTP 전송
                ↓
         smtp_log 상태 갱신 (sent / failed)
```

### 발송 큐 타이밍

- `type: "smtp"` 훅 실행 시 즉시 외부 전송하지 않고 `smtp_log(status=pending)`에 적재합니다.
- SMTP 서비스 시작 직후 디스패처가 1회 즉시 실행되고, 이후 `dispatch_interval_sec` 주기로 돕니다.
- 훅은 저장과 별개로 대기열에 넣습니다 — 훅을 건 저장이 그 뒤에 실패해 되돌려져도 이미 넣은 메일은 나갈 수 있습니다.

### 시스템 필수 엔티티

SMTP 활성화 시 다음 엔티티가 필수입니다:

- `smtp_msg` (`entities/System/Email/`) — 이메일 트리거
- `smtp_log` (`entities/System/Email/`) — 발송 이력

---

## 설정

### 1. smtp.json

`configs/smtp.json`:

```json
{
    "enabled": true,
    "default": "main",
    "workers": 2,
    "dispatch_interval_sec": 5,
    "max_retries": 3,

    "providers": {
        "main": {
            "host": "smtp.gmail.com",
            "port": 587,
            "username": "${SMTP_USERNAME}",
            "password": "${SMTP_PASSWORD}",
            "from": "noreply@example.com",
            "encryption": "starttls",
            "auth": "plain",
            "timeout_sec": 30
        },
        "transactional": {
            "host": "smtp.sendgrid.net",
            "port": 465,
            "username": "apikey",
            "password": "${SENDGRID_API_KEY}",
            "from": "alerts@example.com",
            "encryption": "ssl",
            "auth": "plain"
        }
    },

    "templates": {
        "dir": "./templates/email",
        "default_layout": "layout.html"
    },

    "rate_limit": {
        "per_minute": 0,
        "per_hour": 0
    }
}
```

> `configs/smtp.json` 파일이 없으면 SMTP 기능이 비활성화됩니다. **선택적 기능**입니다. (예전 경로 `configs/notification/smtp.json` 도 읽습니다.)

### 2. 설정 필드

| 필드                    | 기본값 | 설명                                     |
| ----------------------- | ------ | ---------------------------------------- |
| `enabled`               | `true` | SMTP 기능 활성화 (`false`면 전체 비활성) |
| `default`               | —      | 기본으로 사용할 프로바이더 키 (필수)     |
| `workers`               | `2`    | 동시 발송 워커 수                        |
| `dispatch_interval_sec` | `5`    | 디스패치 주기 (초)                       |
| `max_retries`           | `3`    | 최대 재시도 횟수                         |
| `providers`             | —      | SMTP 프로바이더 맵 (최소 1개 필수)       |
| `templates`             | —      | 이메일 템플릿 설정                       |
| `rate_limit`            | —      | 발송량 제한 (아래 "발송량 제한" 참고)    |

> `queue_size`, 프로바이더의 `from_name` · `max_connections` 는 예전 문서 · 예시에 있었지만 **읽는 코드가 없습니다.** 적어 두어도 동작이 달라지지 않습니다.

### 3. 프로바이더 설정

| 필드              | 기본값     | 설명                                       |
| ----------------- | ---------- | ------------------------------------------ |
| `host`            | —          | SMTP 서버 호스트 (필수)                    |
| `port`            | —          | SMTP 서버 포트 (필수)                      |
| `username`        | —          | 인증 사용자명                              |
| `password`        | —          | 인증 비밀번호 (환경 변수 권장)             |
| `from`            | —          | 발신자 이메일 (필수)                       |
| `encryption`      | `starttls` | `"starttls"`, `"ssl"`, `"none"`            |
| `auth`            | `plain`    | `"plain"`, `"login"`, `"cram-md5"`         |
| `timeout_sec`     | `30`       | 연결 타임아웃 (초)                         |

### 발송량 제한 (`rate_limit`) · 수신자 상한

```json
{
    "rate_limit": {
        "per_minute": 60,
        "per_hour": 1000
    }
}
```

| 필드         | 기본값 | 설명                                              |
| ------------ | ------ | ------------------------------------------------- |
| `per_minute` | `0`    | 최근 1분 동안 받을 수신자 수 상한. 0 = 제한 없음  |
| `per_hour`   | `0`    | 최근 1시간 동안 받을 수신자 수 상한. 0 = 제한 없음 |

- **수신자 수로 셉니다.** 메일 한 통의 `to` + `cc` + `bcc` 가 5명이면 5로 셉니다.
- 발송 API(`POST /v1/smtp/send`)와 `smtp` 훅이 모두 같은 제한을 거칩니다(큐에 넣는 시점에 검사).
- 넘으면 발송 API 는 **429** (`smtp rate limit exceeded, try again later`)를 돌려주고 큐에 넣지 않습니다. 훅은 실패로 처리됩니다 — 경고 로그만 남고 저장은 그대로 진행됩니다(`required` 여부와 무관).
- 서버 프로세스 안에서만 셉니다 — 인스턴스가 여럿이면 인스턴스마다 따로 세고, 재시작하면 0 부터입니다.
- **메일 한 통의 수신자(`to` + `cc` + `bcc`)는 50명까지**입니다(설정으로 바꿀 수 없음). 넘으면 발송 API 는 400 (`too many recipients`), 훅은 실패입니다.

### 4. 환경 변수

비밀번호 등 민감 정보는 `${ENV_VAR}` 형식으로 환경 변수를 참조할 수 있습니다:

```dotenv
SMTP_USERNAME=user@gmail.com
SMTP_PASSWORD=app-specific-password
SENDGRID_API_KEY=SG.xxxx...
```

---

## 사용법

발송 API 는 인증이 필요합니다(아래 예시는 인증 헤더를 생략했습니다). RBAC 권한은 `smtp:send`(발송) · `smtp:status`(상태 조회) · `smtp:templates`(템플릿 미리보기)입니다.

| 메서드 · 경로                | 권한             | 설명                              |
| ---------------------------- | ---------------- | --------------------------------- |
| `POST /v1/smtp/send`         | `smtp:send`      | 발송(큐 등록)                     |
| `POST /v1/smtp/status/:seq`  | `smtp:status`    | 발송 상태 조회 (`smtp_log` seq)   |
| `GET /v1/smtp/template/*`    | `smtp:templates` | 템플릿 미리보기 (HTML)            |

이 라우트들은 `smtp.json` 이 있을 때만 등록됩니다.

### 이메일 보내기

```bash
curl -X POST http://localhost:47200/v1/smtp/send \
  -H "Content-Type: application/json" \
  -d '{
    "to": ["recipient@example.com"],
    "subject": "테스트 이메일",
    "body_html": "<h1>안녕하세요!</h1><p>Entity Server에서 보낸 이메일입니다.</p>"
  }'
```

응답의 `seq` 는 큐에 들어간 `smtp_log` 의 seq 입니다:

```json
{ "ok": true, "message": "queued", "seq": 15, "data": { "seq": 15 } }
```

| 상태 | 뜻                                                                  |
| ---- | ------------------------------------------------------------------- |
| 400  | `to` 가 비었거나, `subject` 가 비었거나, 수신자가 50명을 넘음       |
| 429  | `rate_limit` 초과                                                   |
| 500  | 큐 등록 실패 (없는 프로바이더 등)                                   |

### 발송 상태 조회

```bash
curl -X POST http://localhost:47200/v1/smtp/status/15
```

없는 seq 는 404 입니다.

### 여러 수신자에게 발송

```bash
curl -X POST http://localhost:47200/v1/smtp/send \
  -H "Content-Type: application/json" \
  -d '{
    "to": ["user1@example.com", "user2@example.com"],
    "cc": ["manager@example.com"],
    "bcc": ["audit@example.com"],
    "subject": "팀 공지사항",
    "body_text": "이번 주 회의가 변경되었습니다."
  }'
```

### 템플릿 사용

```bash
curl -X POST http://localhost:47200/v1/smtp/send \
  -H "Content-Type: application/json" \
  -d '{
    "to": ["user@example.com"],
    "subject": "인증 코드",
    "template_name": "auth/verification",
    "template_data": {"code": "123456", "expires_in": "10분"}
  }'
```

### 특정 프로바이더 사용

```bash
curl -X POST http://localhost:47200/v1/smtp/send \
  -H "Content-Type: application/json" \
  -d '{
    "provider": "transactional",
    "to": ["user@example.com"],
    "subject": "결제 확인",
    "template_name": "payment_receipt",
    "template_data": {"amount": "50,000원", "order_id": "ORD-123"}
  }'
```

### 첨부파일 포함

```bash
# 먼저 파일을 업로드
curl -X POST http://localhost:47200/v1/files/file_meta/upload \
  -F "file=@report.pdf"
# → {"seq": 42}

# 첨부파일 포함 이메일
curl -X POST http://localhost:47200/v1/smtp/send \
  -H "Content-Type: application/json" \
  -d '{
    "to": ["user@example.com"],
    "subject": "월간 보고서",
    "body_text": "첨부된 보고서를 확인해주세요.",
    "attachments": [42]
  }'
```

### 발송 이력 조회

```bash
# smtp_log 엔티티에서 조회
curl http://localhost:47200/v1/entity/smtp_log/list?status=sent

# 특정 이메일 상태 확인
curl http://localhost:47200/v1/entity/smtp_log/1
```

---

## 커스텀 엔티티에 SMTP 훅 추가

`smtp_msg` 외에 다른 엔티티에도 SMTP 훅을 추가하여 이메일 발송을 자동화할 수 있습니다:

```json
{
    "name": "order",
    "hooks": {
        "after_insert": [
            {
                "type": "smtp",
                "to": "${new.customer_email}",
                "subject": "주문 확인 — #${new.seq}",
                "template_name": "backup/backup_completed",
                "template_data": "{\"session_id\": \"${new.seq}\", \"backup_type\": \"data\"}"
            }
        ]
    }
}
```

### smtp 훅 필드

| 필드            | 기본값          | 설명                                       |
| --------------- | --------------- | ------------------------------------------ |
| `type`          | —               | `"smtp"` (필수)                            |
| `provider`      | config 기본     | SMTP 프로바이더 키                         |
| `from`          | 프로바이더 기본 | 발신자 이메일                              |
| `to`            | —               | 수신자 (쉼표 구분, 템플릿 지원) (필수)     |
| `cc`            | —               | 참조 (쉼표 구분, 템플릿 지원)              |
| `bcc`           | —               | 숨은 참조 (쉼표 구분, 템플릿 지원)         |
| `subject`       | —               | 제목 (템플릿 지원) (필수)                  |
| `body_text`     | —               | 텍스트 본문 (템플릿 지원)                  |
| `body_html`     | —               | HTML 본문 (템플릿 지원)                    |
| `template_name` | —               | 템플릿 이름 (`templates.dir` 아래, 확장자 없이) |
| `template_data` | —               | 템플릿 변수 JSON 문자열 (템플릿 지원)      |
| `attachments`   | —               | 첨부 file_meta seq 배열 JSON (템플릿 지원) |
| `reply_to`      | —               | 회신 주소 (템플릿 지원)                    |
| `enabled`       | `true`          | 훅 활성화 여부                             |
| `required`      | `false`         | **저장을 막지 않습니다.** `smtp` 훅은 after 훅에서만 돌고 실패는 늘 경고 로그로 끝납니다. `true` 면 이 훅이 실패했을 때 같은 묶음의 뒤 `smtp` 훅을 실행하지 않는 것만 다릅니다 |

- 수신자(`to` + `cc` + `bcc`)는 쉼표 구분 또는 JSON 배열 문자열이며, 합쳐 **50명까지**입니다. `to: "${new.email}"` 처럼 저장된 값에서 가져올 때 그 칸에 주소가 여러 개 들어 있으면 그만큼 셉니다.
- `rate_limit` 에 걸리면 훅은 실패로 처리됩니다.
- `smtp.json` 이 없으면(SMTP 비활성) `smtp` 훅은 조용히 건너뜁니다.

### 템플릿 변수

- `${new.필드명}` — insert/update된 데이터의 필드 값
- `${old.필드명}` — update/delete 시 이전 값
- `${new.seq}` — 생성된 레코드의 seq

---

## 이메일 템플릿

### 디렉터리 구조

```
templates/email/
├── layout.html              ← 기본 레이아웃 (모든 템플릿에 공통 적용)
├── backup/
│   ├── backup_completed.html         ← 백업 완료
│   ├── backup_failed.html            ← 백업 실패
│   └── backup_partial.html           ← 백업 부분 성공
└── storage/
    ├── storage_quota_exceeded.html    ← 용량 초과
    └── storage_quota_warning.html     ← 용량 경고
```

> 기본 제공 템플릿은 위 `backup/`·`storage/` 뿐입니다. 커스텀 템플릿은 `templates/email/` 아래에 추가하고 `template_name`으로 참조합니다.

### 템플릿 이름 규칙

`template_name` 은 `templates.dir` 아래의 `<이름>.html` 파일을 가리킵니다.

- 쓸 수 있는 글자: 영문 · 숫자 · `_` · `-`, 그리고 하위 폴더를 가르는 `/` (예: `backup/backup_completed`, `auth/verification`).
- `.`, `..`, 맨 앞 · 맨 뒤의 `/`, 그 밖의 글자가 들어가면 받지 않습니다. 템플릿 폴더 밖의 파일은 읽지 않습니다.
- 확장자(`.html`)는 붙이지 않습니다.
- 규칙에 맞지 않거나 파일이 없으면 `template "<이름>" not found` 입니다(서버 경로는 오류에 싣지 않습니다).
- 발송(API · 훅)에서 템플릿을 읽지 못하면 오류로 끝나지 않고 경고 로그를 남긴 뒤 `body_html` 을 본문으로 씁니다(없으면 `body_text` 만). 미리보기는 404 입니다.
- 템플릿 파일은 처음 읽을 때 메모리에 담아 둡니다 — 파일을 고치면 서버를 재시작해야 반영됩니다.

### 템플릿 문법

`${변수명}` 으로 변수를 치환합니다. `${변수명|기본값}` 형태로 fallback 값을 지정할 수 있습니다.

| 패턴            | 설명                                             |
| --------------- | ------------------------------------------------ |
| `${name}`       | data에 `name` 키가 있으면 치환, 없으면 빈 문자열 |
| `${name\|회원}` | data에 `name` 키가 없으면 `회원`으로 치환        |
| `${content}`    | 레이아웃 전용 — 콘텐츠 템플릿 삽입 위치          |

### 레이아웃 예시

```html
<!-- layout.html -->
<!DOCTYPE html>
<html>
    <head>
        <meta charset="UTF-8" />
    </head>
    <body style="margin:0; padding:0; background:#f4f4f6;">
        <div style="max-width:600px; margin:0 auto; padding:40px 20px;">
            <div style="background:#fff; border-radius:8px; padding:32px;">
                ${content}
            </div>
            <p
                style="text-align:center; font-size:12px; color:#aaa; margin-top:24px;"
            >
                &copy; ${company|Entity Server}
            </p>
        </div>
    </body>
</html>
```

### 템플릿 예시

```html
<!-- verification.html -->
<h2>인증 코드</h2>
<p>아래 코드를 입력하세요:</p>
<div
    style="font-size:32px; font-weight:bold; padding:20px; background:#f0f0f0; text-align:center;"
>
    ${code|000000}
</div>
<p>이 코드는 ${expires_in|10분} 동안 유효합니다.</p>
```

### 인라인 본문

`template_name` 없이 `body_html` · `body_text` 를 직접 줄 수 있습니다. **이때 `template_data` 의 `${변수}` 치환은 일어나지 않습니다** — 본문은 준 그대로 나갑니다(`${변수|기본값}` 치환은 템플릿 파일에만 적용됩니다). `smtp` 훅에서는 훅 필드의 `${new.필드}` · `${old.필드}` 가 먼저 치환되므로 저장된 값을 본문에 넣을 수 있습니다.

```json
{
    "type": "smtp",
    "to": "${new.customer_email}",
    "subject": "알림",
    "body_html": "<p>${new.name}님, 주문 #${new.seq}이 접수되었습니다.</p>"
}
```

### 템플릿 미리보기

브라우저에서 이메일 템플릿을 렌더링하여 미리볼 수 있습니다:

```
GET /v1/smtp/template/*name
```

템플릿은 서브디렉토리를 포함한 경로로 접근합니다:

```bash
# 기본값으로 렌더링
curl http://localhost:47200/v1/smtp/template/auth/verification

# 변수 전달
curl "http://localhost:47200/v1/smtp/template/auth/verification?code=123456&expires_in=5분"

# 백업 완료 미리보기
curl http://localhost:47200/v1/smtp/template/backup/backup_completed

# 브라우저에서 직접 열기
http://localhost:47200/v1/smtp/template/storage/storage_quota_warning?usage_percent=85
```

- **인증이 필요합니다**(다른 `/v1/smtp/*` 와 같음). RBAC 권한은 `smtp:templates` 입니다. 위 예시는 인증 헤더를 생략했습니다.
- layout.html이 존재하면 자동으로 레이아웃이 적용됩니다.
- 쿼리 파라미터를 생략하면 템플릿에 설정된 `${변수|기본값}`이 사용됩니다.
- 쿼리 값은 **HTML 이스케이프**해서 넣습니다(`?name=<script>…` 가 실행되지 않음).
- 응답에 `X-Content-Type-Options: nosniff` 와 `Content-Security-Policy: sandbox; default-src 'none'; style-src 'unsafe-inline'; img-src data: https:` 가 붙습니다 — 미리보기 안의 스크립트는 돌지 않습니다.
- 템플릿 이름은 [템플릿 이름 규칙](#템플릿-이름-규칙)을 따릅니다. 없는 템플릿은 404 입니다.

---

## 아키텍처

```
                    ┌─────────────┐
  API Request ──→   │  Entity CRUD │   ← smtp_msg insert
                    │  (Submit)    │      또는 POST /v1/smtp/send
                    └──────┬──────┘
                           │ after_insert / API
                    ┌──────▼──────┐
                    │  SMTP Hook  │  EnqueueJob (non-blocking)
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │  smtp_log   │  status = pending
                    │  (DB 큐)    │
                    └──────┬──────┘
                           │ dispatch (5초 주기)
              ┌────────────┼────────────┐
              ▼            ▼            ▼
         Worker 0     Worker 1     Worker N
              │            │            │
              ▼            ▼            ▼
      ┌──────────┐  ┌──────────┐  ┌──────────┐
      │ go-mail  │  │ go-mail  │  │ go-mail  │
      │ SMTP Send│  │ SMTP Send│  │ SMTP Send│
      └──────────┘  └──────────┘  └──────────┘
              │            │            │
              └────────────┼────────────┘
                           ▼
                    ┌──────────────┐
                    │  finalize    │  smtp_log → sent / failed
                    │              │  smtp_msg → sent / failed
                    └──────────────┘
```

### 핵심 특성

- **비동기 처리**: SMTP 훅은 큐에 넣기만 하고 즉시 반환 → API 응답 지연 없음
- **워커 풀**: 설정된 수의 goroutine이 큐를 소비하며 병렬 발송
- **CAS Claim**: CompareAndSwap 기반으로 멀티 인스턴스 환경에서 중복 발송 방지
- **자동 재시도**: 발송 실패 시 지수 백오프로 재시도 (기본 최대 3회)
- **Stale 복구**: 서버 재시작 시 processing 상태에서 2분 이상 멈춘 레코드를 pending으로 복구. 이 복구가 실패해도(예: `smtp_log` 엔티티가 아직 없음) 서버는 뜨고 오류 로그만 남습니다
- **발송량 제한**: `rate_limit` 과 수신자 상한 50으로 한 통 · 분 · 시간 단위 발송량을 묶음
- **발송 이력**: `smtp_log` 엔티티에 모든 발송 시도/결과 기록

### 재시도 및 백오프

| 재시도 횟수 | 대기 시간 |
| ----------- | --------- |
| 1회차       | 15초      |
| 2회차       | 30초      |
| 3회차       | 60초      |

> 지수 백오프: `min(15s × 2^(retry_count − 1), 15분)`. `max_retries` 초과 시 status=failed.

### 상태 흐름

```
smtp_msg:  queued → sent     (성공)
                  → failed   (최종 실패)

smtp_log:  pending → processing → sent     (성공)
                                → pending  (재시도, retry_count++)
                                → failed   (max_retries 초과)
                                → expired  (stale 복구 후 최종 실패)
```

---

## 멀티 프로바이더

여러 SMTP 서버를 설정하여 용도별로 구분할 수 있습니다:

```json
{
    "default": "main",
    "providers": {
        "main": {
            "host": "smtp.gmail.com",
            "port": 587,
            "from": "noreply@company.com",
            "encryption": "starttls"
        },
        "transactional": {
            "host": "smtp.sendgrid.net",
            "port": 465,
            "from": "alerts@company.com",
            "encryption": "ssl"
        },
        "internal": {
            "host": "mail.internal.corp",
            "port": 25,
            "from": "system@internal.corp",
            "encryption": "none"
        }
    }
}
```

- `provider`를 지정하지 않으면 `default`로 설정된 프로바이더를 사용합니다.
- 훅이나 API에서 `"provider": "transactional"` 등으로 명시적으로 선택할 수 있습니다.

---

## 관련 엔티티

| 엔티티     | 위치                     | 역할                        |
| ---------- | ------------------------ | --------------------------- |
| `smtp_msg` | `entities/System/Email/` | 이메일 트리거 메시지 엔티티 |
| `smtp_log` | `entities/System/Email/` | 발송 이력 추적              |

### smtp_msg 주요 필드

| 필드            | 타입         | 설명                    |
| --------------- | ------------ | ----------------------- |
| `status`        | enum (index) | queued / sent / failed  |
| `provider`      | varchar(50)  | SMTP 프로바이더 키      |
| `to`            | text         | 수신자 (쉼표 구분)      |
| `cc`            | text         | 참조                    |
| `bcc`           | text         | 숨은 참조               |
| `subject`       | string       | 제목                    |
| `body_text`     | mediumtext   | 텍스트 본문             |
| `body_html`     | mediumtext   | HTML 본문               |
| `template_name` | string       | 템플릿 이름             |
| `template_data` | text         | 템플릿 변수 JSON        |
| `attachments`   | text         | file_meta seq 배열 JSON |
| `reply_to`      | string       | 회신 주소               |
| `ref_entity`    | string       | 참조 엔티티             |
| `ref_seq`       | string       | 참조 seq                |

### smtp_log 주요 필드

| 필드            | 타입         | 설명                                           |
| --------------- | ------------ | ---------------------------------------------- |
| `status`        | enum (index) | pending / processing / sent / failed / expired |
| `provider`      | varchar(50)  | SMTP 프로바이더 키                             |
| `smtp_msg_seq`  | string       | 원본 smtp_msg seq                              |
| `sent_time`     | datetime     | 발송 완료 시각                                 |
| `retry_count`   | uint         | 재시도 횟수                                    |
| `attempt_time`  | datetime     | 마지막 시도 시각                               |
| `error_message` | text         | 오류 메시지                                    |
| `message_id`    | string       | SMTP Message-ID 헤더                           |

---

## ESP 비교 (SMTP 라이브러리 선택 근거)

Entity Server는 직접 SMTP 전송 방식을 채택하고, SMTP 라이브러리로 `go-mail`을 선택했습니다.

### Go SMTP 라이브러리 비교

| 라이브러리               | Stars | TLS/STARTTLS   | DKIM  | 첨부파일         | 유지보수             |
| ------------------------ | ----- | -------------- | ----- | ---------------- | -------------------- |
| `net/smtp` (stdlib)      | —     | 수동 구현 필요 | ✗     | 수동 MIME 빌드   | deprecated (Go 1.24) |
| **`go-mail` (wneessen)** | 900+  | **자동**       | **✓** | **스트리밍 API** | **활발 (2026)**      |
| `gomail` (go-gomail)     | 4k+   | ✓              | ✗     | ✓                | 아카이브 (2020)      |
| `email` (jordan-wright)  | 2.5k+ | ✓              | ✗     | ✓                | 유지보수 중단        |
| `hermes` (matcornic)     | 2.5k+ | —              | —     | —                | 템플릿 전용          |

### 선택 근거: `go-mail`

1. **Go 1.24 공식 대체**: `net/smtp` deprecated 후 Go 팀이 공식 추천하는 대체 라이브러리
2. **TLS 자동 협상**: STARTTLS, SSL, 평문을 설정 한 줄로 제어
3. **DKIM 내장**: 별도 라이브러리 없이 도메인 서명 가능
4. **스트리밍 첨부**: `io.Reader` 기반으로 대용량 첨부파일 메모리 효율적 처리
5. **커넥션 관리**: 내부 커넥션 풀링 및 재사용 지원

### 직접 SMTP vs ESP API (SES/SendGrid) 비교

| 항목            | 직접 SMTP                        | ESP HTTP API                         |
| --------------- | -------------------------------- | ------------------------------------ |
| **설정 복잡도** | smtp.json 하나로 완료            | API 키 + 도메인 검증 + webhook 설정  |
| **의존성**      | SMTP 서버만 필요                 | 특정 ESP 벤더에 종속                 |
| **비용**        | 자체 SMTP = 무료, Gmail = 500/일 | SES $0.10/1000통, SendGrid 유료 플랜 |
| **발송 속도**   | SMTP 핸드셰이크 오버헤드         | HTTP API → 빠른 큐 등록              |
| **수신 확인**   | ✗ (SMTP 프로토콜 한계)           | Webhook으로 바운스/오픈 추적 가능    |
| **대량 발송**   | IP 평판 관리 필요                | ESP가 IP 평판 관리                   |
| **확장 비용**   | 프로바이더 교체만으로 전환 가능  | API 코드 교체 필요                   |

### 권장 시나리오

| 시나리오             | 권장 방식                            |
| -------------------- | ------------------------------------ |
| 사내 알림/승인 메일  | 직접 SMTP (자체 메일서버 또는 Gmail) |
| 거래 이메일 (영수증) | SMTP + SendGrid SMTP 릴레이          |
| 마케팅/대량 메일     | 전용 ESP 또는 SMTP 릴레이 검토       |
| 개발/테스트          | 직접 SMTP (Mailhog, Mailtrap 등)     |

> 현재 문서 기준으로는 SMTP 릴레이 구성이 기본 경로입니다. 대량 발송이 필요하면 전용 ESP를 별도 검토하는 편이 안전합니다.

---

## 주요 ESP SMTP 릴레이 설정

### Gmail (개인/Google Workspace)

```json
{
    "host": "smtp.gmail.com",
    "port": 587,
    "username": "your-email@gmail.com",
    "password": "${GMAIL_APP_PASSWORD}",
    "encryption": "starttls",
    "auth": "plain"
}
```

> Gmail은 일일 500통(개인) / 2000통(Workspace) 제한이 있습니다. 앱 비밀번호 사용 필수.

### SendGrid SMTP Relay

```json
{
    "host": "smtp.sendgrid.net",
    "port": 465,
    "username": "apikey",
    "password": "${SENDGRID_API_KEY}",
    "encryption": "ssl",
    "auth": "plain"
}
```

### Amazon SES SMTP

```json
{
    "host": "email-smtp.ap-northeast-2.amazonaws.com",
    "port": 587,
    "username": "${SES_SMTP_USERNAME}",
    "password": "${SES_SMTP_PASSWORD}",
    "encryption": "starttls",
    "auth": "plain"
}
```

> SES SMTP 자격증명은 IAM 콘솔에서 별도 생성해야 합니다. IAM Access Key와 다릅니다.

### Mailgun SMTP

```json
{
    "host": "smtp.mailgun.org",
    "port": 587,
    "username": "postmaster@your-domain.mailgun.org",
    "password": "${MAILGUN_SMTP_PASSWORD}",
    "encryption": "starttls",
    "auth": "plain"
}
```

---

## 개발/테스트 환경

로컬 테스트 시 실제 이메일을 보내지 않고 확인하려면 Mailhog 또는 Mailtrap을 사용합니다.

### Mailhog (Docker)

```bash
docker run -d -p 1025:1025 -p 8025:8025 mailhog/mailhog
```

```json
{
    "default": "dev",
    "providers": {
        "dev": {
            "host": "localhost",
            "port": 1025,
            "from": "test@localhost",
            "encryption": "none",
            "auth": "plain"
        }
    }
}
```

웹 UI: `http://localhost:8025`에서 발송된 이메일을 확인할 수 있습니다.

---

## 관련 문서

- [인증 가이드](../security/auth-guide.md)
- [스토리지 가이드](../extensions/storage-guide.md)
- [백업 가이드](../extensions/backup-guide.md)
- [API 라우트](../api-routes/api-routes.md)

## 다음 문서

- [목록으로 돌아가기](../README.md)
