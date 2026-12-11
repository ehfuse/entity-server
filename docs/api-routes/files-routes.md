# 파일 라우트

`/v1/files` 엔드포인트 상세 가이드입니다.

- 공통 인증 헤더 및 에러 응답 형식은 [API 라우트](api-routes.md)를 참조하세요.
- 스토리지 설정, 썸네일, 쿼터 등 운영 가이드는 [스토리지](../extensions/storage-guide.md)를 참조하세요.

<a id="summary"></a>

## 목록

| No. | 항목                             | 메서드 | 경로                               | 인증                  |
| --- | -------------------------------- | ------ | ---------------------------------- | --------------------- |
| 1   | [파일 인라인 뷰](#files-view)    | `GET` · `HEAD` | `/v1/files/:uuid`          | 공개/토큰/JWT/API Key |
| 2   | [임시토큰 발급](#files-token)    | `POST` | `/v1/files/token/:uuid`            | `files:download`      |
| 2-1 | [스토리지 사용량](#files-usage)  | `POST` | `/v1/files/usage`                  | 인증 필수             |
| 3   | [파일 업로드](#files-upload)     | `POST` | `/v1/files/:entity/upload`         | `files:upload`        |
| 4   | [파일 교체](#files-replace)      | `POST` | `/v1/files/:entity/replace/:uuid`  | `files:upload`        |
| 4-1 | [파일 붙이기](#files-attach)     | `POST` | `/v1/files/:entity/attach/:uuid`   | `files:upload`        |
| 4-2 | [저장소 옮기기](#files-migrate)  | `POST` | `/v1/files/:entity/upload/migrate/:uuid` | API 키 전용 (`files:upload`) |
| 5   | [파일 다운로드](#files-download) | `POST` | `/v1/files/:entity/download/:uuid` | `files:download`      |
| 6   | [파일 삭제](#files-delete)       | `POST` | `/v1/files/:entity/delete/:uuid`   | `files:delete`        |
| 7   | [파일 목록](#files-list)         | `POST` | `/v1/files/:entity/list`           | `files:list`          |
| 8   | [파일 메타 조회](#files-meta)    | `POST` | `/v1/files/:entity/meta/:uuid`     | `files:download`      |

> 모든 파일 API는 `configs/storage.json`이 설정되어 있어야 사용 가능합니다. 미설정이면 `/v1/files` 라우트 자체가 등록되지 않습니다.
>
> 경로는 대소문자를 구분합니다. `/v1/files/:entity/<동작>` 의 동작이 위 표(와 아래 서버 간 전용 경로)에 없으면 어떤 역할에도 허용하지 않습니다(403).
>
> **라이선스 격리**: 사용자 토큰(JWT) 요청이 다른 라이선스의 파일을 download · delete · meta · token · attach · replace 로 다루거나 비공개 파일을 `GET /v1/files/:uuid` 로 열면 `404 File not found` 입니다. 목록은 자기 라이선스의 파일만 나옵니다. 공개 파일과 임시토큰 링크, 서명된 API 키 요청, 라이선스가 적히지 않은 파일에는 적용되지 않습니다.
>
> **서버 간 전용 경로**(API 키 요청만 — 사용자 토큰은 403, 등록 저장소가 없는 설치에서는 404. 권한 판정은 `files:upload`): 큰 파일 나눠 올리기 `POST /v1/files/:entity/upload/session` · `PUT /v1/files/:entity/upload/session/:id` · `POST /v1/files/:entity/upload/session/:id/complete` · `DELETE /v1/files/:entity/upload/session/:id`, 저장소 옮기기 `POST /v1/files/:entity/upload/migrate/:uuid`, 등록 저장소 대조 `POST /v1/files/file_storage_backend/upload/reconcile/:key`.

---

<a id="files-view"></a>

### 1. 파일 인라인 뷰

브라우저에서 파일을 바로 표시합니다. 이미지·PDF는 브라우저가 인라인 렌더링하고, `?download` 파라미터 추가 시 강제 다운로드합니다.

인라인으로 여는 것은 **안전한 형식만**입니다 — 래스터 이미지(`image/png` · `jpeg` · `gif` · `webp` · `avif` · `bmp` · `x-icon` · `heic` · `heif`), `application/pdf`, `text/plain`, `audio/*`, `video/*`. 그 밖의 형식(HTML · SVG 등)은 `?download` 가 없어도 `attachment` 로 내려갑니다(`<img>` · `<video>` 로 쓰는 데는 영향 없음).

**엔드포인트**: `GET /v1/files/:uuid`

`HEAD /v1/files/:uuid` 는 같은 인증 흐름을 거친 뒤 본문 없이 스토리지에 실제 파일이 있는지만 확인해 `200` / `404` 로 답합니다.

**URL 파라미터:**

| 파라미터 | 필수 | 설명      |
| -------- | ---- | --------- |
| `:uuid`  | ✅   | 파일 UUID |

**Query 파라미터:**

| 파라미터   | 기본값 | 설명                                                                               |
| ---------- | ------ | ---------------------------------------------------------------------------------- |
| `download` | -      | 존재 시 `Content-Disposition: attachment` (값은 무관 — `=1`, `=timestamp` 등 가능) |
| `thumb`    | -      | 썸네일 크기: `sm`, `md`, `lg`                                                      |
| `token`    | -      | 비공개 파일 접근용 임시토큰 (`ft_` 접두어)                                         |

**인증 흐름:**

```
GET /v1/files/:uuid
 │
 ├─ file_meta.is_public == true → 인증 불필요 (바로 응답)
 │
 ├─ ?token=ft_xxx 있음
 │   ├─ 유효 + UUID 일치 → 응답
 │   └─ 무효/만료 → 401
 │
 ├─ Authorization 헤더 (JWT/API Key) → 인증 성공 시 응답
 │   └─ JWT: 다른 라이선스의 파일 → 404, 올린 계정이 다른 파일 → 403
 │
 └─ 인증 없음 → 401
```

**요청 예시:**

```bash
# 공개 파일 — 브라우저에서 바로 보기
http://localhost:47200/v1/files/a1b2c3d4-e5f6-7890-abcd-ef1234567890

# 공개 파일 — 강제 다운로드
http://localhost:47200/v1/files/a1b2c3d4-...?download=1

# 비공개 파일 — 임시토큰으로 접근
http://localhost:47200/v1/files/a1b2c3d4-...?token=ft_abc123...

# 캐시 방지 (타임스탬프 쿼리)
http://localhost:47200/v1/files/a1b2c3d4-...?download=1709140800
```

**응답 헤더:**

| 헤더                  | 값 (인라인)                           | 값 (?download)                        |
| --------------------- | ------------------------------------- | ------------------------------------- |
| `Content-Type`        | 파일 MIME 타입                        | 파일 MIME 타입                        |
| `Content-Disposition` | `inline; filename*=UTF-8''photo.jpg` (안전한 형식만, 그 밖은 `attachment`) | `attachment; filename*=UTF-8''photo.jpg` |
| `X-Content-Type-Options` | `nosniff`                          | `nosniff`                             |
| `Content-Security-Policy` | PDF 외: `sandbox; default-src 'none'; style-src 'unsafe-inline'; img-src data:; media-src 'self' data:` | 같음 |
| `Cache-Control`       | 공개 파일 `public, max-age=31536000, immutable` / 비공개 파일 `private, max-age=31536000, immutable` | 같음 |

**에러 응답:**

| 상태 코드 | 원인                    |
| --------- | ----------------------- |
| `401`     | 비공개 파일 인증 실패(인증 없음, 무효·만료 토큰) |
| `403`     | JWT 호출자가 올린 계정이 아님 |
| `404`     | 파일 미존재 또는 삭제됨, 다른 라이선스의 비공개 파일(JWT) |
| `500`     | 스토리지 읽기 실패      |
| `502` · `503` | 등록 저장소에 닿지 못함 |

---

<a id="files-token"></a>

### 2. 임시토큰 발급

비공개 파일을 브라우저(GET)로 접근하기 위한 임시토큰을 발급합니다. `<img src>`, `<iframe src>` 등에서
Authorization 헤더를 보낼 수 없을 때 사용합니다.

**엔드포인트**: `POST /v1/files/token/:uuid`

**URL 파라미터:**

| 파라미터 | 필수 | 설명      |
| -------- | ---- | --------- |
| `:uuid`  | ✅   | 파일 UUID |

**요청 Body (JSON):**

| 필드  | 타입 | 기본값 | 설명                                                        |
| ----- | ---- | ------ | ----------------------------------------------------------- |
| `ttl` | int  | `300`  | 토큰 유효 시간 (초). 최대 3600초(1시간). 생략 시 300초(5분) |

**요청 예시:**

```bash
# 기본 TTL (5분)
curl -X POST http://localhost:47200/v1/files/token/a1b2c3d4-... \
  -H "Authorization: Bearer <TOKEN>"

# 사용자 지정 TTL (10분)
curl -X POST http://localhost:47200/v1/files/token/a1b2c3d4-... \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"ttl": 600}'
```

**응답:**

```json
{
    "ok": true,
    "token": "ft_a1b2c3d4e5f6...(64자)",
    "expires_time": "2026-02-28 21:05:00",
    "url": "/v1/files/a1b2c3d4-...?token=ft_a1b2c3d4e5f6..."
}
```

> 시간 필드는 응답에서 `YYYY-MM-DD HH:MM:SS` 형식으로 반환됩니다.
> timezone은 `configs/server.json`의 `timezone`으로 설정하며,
> 미설정 시 서버 OS의 시스템 로컬 타임존을 따릅니다.
>
> 지원 형식:
>
> - IANA 타임존: [타임존 목록](../setup/timezone-list.md)
> - UTC 오프셋 직접 지정: `+0900`, `+09:00`, `-0530`, `-05:30`

**토큰 생명주기:**

| 속성        | 값                                                          |
| ----------- | ----------------------------------------------------------- |
| 형식        | `ft_` 접두어 + 32바이트 랜덤 hex (67자)                     |
| 기본 TTL    | 300초 (5분)                                                 |
| 최대 TTL    | 3600초 (1시간)                                              |
| 사용 횟수   | 무제한 (TTL 내 반복 접근 가능 — `<img src>` 등 재로드 대응) |
| UUID 바인딩 | 발급 시 지정한 UUID에만 사용 가능 (다른 파일 접근 불가)     |
| 저장 방식   | 인메모리 (sync.Map) — 서버 재시작 시 모든 토큰 만료         |
| 만료 정리   | 백그라운드 고루틴이 60초 간격으로 만료된 토큰 자동 제거     |

**에러 응답:**

| 상태 코드 | 원인                    |
| --------- | ----------------------- |
| `400`     | UUID 누락               |
| `404`     | 파일 미존재 또는 삭제됨, 다른 라이선스의 파일(JWT) |
| `500`     | 토큰 생성 실패          |

---

<a id="files-usage"></a>

### 2-1. 스토리지 사용량

라이선스의 스토리지 사용량과 적용 한도를 조회합니다. `GET` 은 열려 있지 않습니다(`/v1/files` 의 GET 은 무인증 뷰 경로라 POST 전용).

**엔드포인트**: `POST /v1/files/usage`

라이선스는 인증 값(JWT)에서 읽고, 없으면 본문(form) · 쿼리의 `license_seq` 를 씁니다. 둘 다 없으면 `400`.

**응답:**

```json
{
    "ok": true,
    "data": {
        "license_seq": 1,
        "used_bytes": 1048576,
        "used_human": "1.0 MB",
        "file_count": 12,
        "license_limit_gb": 10,
        "limit_bytes": 10737418240,
        "limit_human": "10.0 GB",
        "unlimited": false,
        "remaining_bytes": 10736369664,
        "percent": 0.01,
        "exceeded": false,
        "recalc_time": null
    }
}
```

> `used_bytes` 는 원본 파일 기준(썸네일 제외)입니다. 한도는 `license.storage_limit_gb` → `storage.json` `default_limit_gb` 순으로 적용되며, 한도가 없으면 `unlimited: true` · `remaining_bytes: -1` 이고 `limit_human` 은 없습니다.

---

<a id="files-upload"></a>

### 3. 파일 업로드

파일을 업로드하고 `file_meta` 시스템 엔티티에 메타데이터를 기록합니다.

**엔드포인트**: `POST /v1/files/:entity/upload`

**Content-Type**: `multipart/form-data`

**URL 파라미터:**

| 파라미터  | 필수 | 설명                  |
| --------- | ---- | --------------------- |
| `:entity` | ✅   | 첨부 대상 엔티티 이름 |

**Form 필드:**

| 필드         | 필수 | 설명                 |
| ------------ | ---- | -------------------- |
| `file`       | ✅   | 파일 데이터          |
| `field_name` | -    | 첨부 필드 이름       |
| `entity_seq` | -    | 첨부 대상 레코드 seq. 있으면 `status=active`, 없으면 `status=pending` 으로 기록([붙이기](#files-attach)로 나중에 연결) |
| `storage_backend` | - | 올릴 등록 저장소 이름. 비우면 기본 저장소. **API 키 요청만** 쓸 수 있고(사용자 토큰은 `403`), 지정하면 중복 감지 · 쿼터 검사를 하지 않으며 `backup_status` 는 `skipped` |

**Query 파라미터:**

| 파라미터         | 기본값  | 설명                                                 |
| ---------------- | ------- | ---------------------------------------------------- |
| `dedup`          | `false` | `true` 시 동일 해시의 `active` 파일이 있으면 기존 레코드 반환 |
| `is_public`      | `false` | `true` 시 공개 파일로 설정 (인증 없이 GET 접근 가능) |
| `skip_thumbnail` | `false` | `true` 시 이미지 썸네일 생성을 생략                  |

> 세 값 모두 `true` 또는 `1` 이며, 쿼리 대신 form 필드로 보내도 됩니다(둘 다 있으면 form 필드 우선).

**요청 예시:**

```bash
curl -X POST http://localhost:47200/v1/files/Employee/upload \
  -H "Authorization: Bearer <TOKEN>" \
  -F "file=@photo.jpg" \
  -F "field_name=profile_photo" \
  -F "entity_seq=42"
```

**처리 순서:**

1. 엔티티 존재 확인 (없으면 404)
2. 파일 수신
3. 개별 파일 용량 제한 확인 (`max_file_size_mb`, 초과 시 413)
4. 이미지일 경우 EXIF 기반 자동 회전 (auto-orient)
5. SHA-256 해시 계산(회전 뒤 바이트 기준) + UUID v4 · 저장 경로 생성
6. 중복 감지 (`dedup=true`일 때 `content_hash`로 기존 `active` 파일 검색)
7. 쿼터 확인 (초과 시 413)
8. 스토리지에 저장
9. 이미지일 경우 썸네일 비동기 생성
10. `file_meta` 시스템 엔티티에 메타 기록 (실패하면 저장한 파일을 지움)

> 가로×세로가 **1억 화소를 넘는 그림**은 자동 회전과 썸네일 생성을 건너뛰고 원본 그대로 저장합니다(업로드 자체는 성공).
> 회전 · 썸네일 처리는 이미지 워커(`storage.json` `worker`)가 맡습니다 — [스토리지](../extensions/storage-guide.md) 참조.

**응답 (성공):**

```json
{
    "ok": true,
    "seq": 42,
    "uuid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "data": {
        "uuid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
        "original_name": "photo.jpg",
        "mime_type": "image/jpeg",
        "size": 1048576,
        "content_hash": "abc123...(SHA-256 hex 64자)"
    }
}
```

**응답 (중복 감지 시)** — `data` 는 기존 `file_meta` 레코드 전체입니다:

```json
{
    "ok": true,
    "seq": 42,
    "uuid": "a1b2c3d4-...",
    "dedup": true,
    "data": { ... }
}
```

**에러 응답:**

| 상태 코드 | 원인                           |
| --------- | ------------------------------ |
| `400`     | 파일 누락(`File field 'file' is required`), `entity_seq` 가 숫자가 아님 |
| `403`     | 사용자 토큰으로 `storage_backend` 지정 |
| `404`     | 엔티티 미존재(`Entity not found: <이름>`) |
| `413`     | 파일 크기 초과 또는 쿼터 초과  |
| `500`     | 저장 실패, `file_meta` 기록 실패 |
| `502` · `503` | 지정한 등록 저장소에 닿지 못함 |

---

<a id="files-replace"></a>

### 4. 파일 교체

기존 파일을 삭제하고 새 파일을 업로드한 뒤, 새 UUID를 반환합니다. 호출자는 응답의 새 UUID를 기존 엔티티 필드에 다시 저장해야 합니다.

기존 UUID를 유지하지 않으므로 브라우저 캐시에 남은 이미지가 계속 보이는 문제를 피할 수 있습니다. 삭제와 신규 업로드를 하나의 파일 API 호출로 묶고 싶을 때 사용합니다.

**엔드포인트**: `POST /v1/files/:entity/replace/:uuid`

**Content-Type**: `multipart/form-data`

**URL 파라미터:**

| 파라미터  | 필수 | 설명                  |
| --------- | ---- | --------------------- |
| `:entity` | ✅   | 첨부 대상 엔티티 이름 |
| `:uuid`   | ✅   | 삭제할 기존 파일 UUID |

**Form/Query 필드:**

| 필드             | 필수 | 설명                                                                                    |
| ---------------- | ---- | --------------------------------------------------------------------------------------- |
| `file`           | ✅   | 새 파일 데이터                                                                          |
| `field_name`     | -    | 새 파일의 첨부 필드 이름. 생략하면 기존 파일 메타의 값을 이어받음                       |
| `entity_seq`     | -    | 새 파일의 첨부 대상 레코드 seq(`ref_seq` 로 보내도 같다). 생략하면 기존 파일 메타의 값을 이어받음 |
| `is_public`      | -    | 새 파일 공개 여부. 생략하면 기존 파일 메타의 값을 이어받음                              |
| `skip_thumbnail` | -    | `true` 시 이미지 썸네일 생성을 생략. Web Push 알림 이미지처럼 원본만 필요한 경우에 사용 |

**요청 예시:**

```bash
curl -X POST http://localhost:47200/v1/files/Employee/replace/a1b2c3d4-... \
  -H "Authorization: Bearer <TOKEN>" \
  -F "file=@new-photo.jpg" \
  -F "skip_thumbnail=true"
```

**처리 순서:**

1. 기존 UUID의 `file_meta` 조회 및 엔티티 일치 확인
2. 새 파일 수신
3. 개별 파일 용량 제한 확인
4. 이미지일 경우 EXIF 기반 자동 회전
5. 스토리지 쿼터 확인(기존 파일 크기를 뺀 사용량 기준)
6. SHA-256 해시 계산 + 새 UUID v4 생성
7. 새 스토리지 경로에 파일 저장 (이미지는 썸네일 비동기 생성)
8. `file_meta` 시스템 엔티티에 새 파일 메타 기록 (`status=active`)
9. 기존 `file_meta` 레코드 삭제 (실패하면 새 파일 · 새 메타를 되돌리고 500)
10. 기존 스토리지 객체와 썸네일 삭제 (실패는 경고 로그만)
11. 새 UUID 반환

**응답 (성공):**

```json
{
    "ok": true,
    "seq": 43,
    "uuid": "b2c3d4e5-f6a7-4890-bcde-f12345678901",
    "replaced_uuid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "data": {
        "uuid": "b2c3d4e5-f6a7-4890-bcde-f12345678901",
        "replaced_uuid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
        "original_name": "new-photo.jpg",
        "mime_type": "image/jpeg",
        "size": 1048576,
        "content_hash": "abc123..."
    }
}
```

**에러 응답:**

| 상태 코드 | 원인                                |
| --------- | ----------------------------------- |
| `400`     | UUID 누락, 파일 누락, 엔티티 불일치(`File entity mismatch`), `entity_seq` 가 숫자가 아님 |
| `403`     | 사용자 토큰으로 `storage_backend` 지정 |
| `404`     | 엔티티 또는 기존 파일 미존재, 다른 라이선스의 파일(JWT) |
| `413`     | 파일 크기 초과 또는 쿼터 초과       |
| `500`     | 스토리지 저장 또는 메타 기록 실패   |
| `502` · `503` | 지정한 등록 저장소에 닿지 못함  |

---

<a id="files-download"></a>

### 4-1. 파일 붙이기

<a id="files-attach"></a>

**엔드포인트**: `POST /v1/files/:entity/attach/:uuid`

**Content-Type**: `application/json`(또는 form)

행이 생기기 전에 먼저 올려 `status=pending` 으로 남은 파일을 행에 붙여 `active` 로 바꿉니다. 업로드에 `entity_seq` 가 없으면
`file_meta` 는 pending 으로 남고 GC(`storage.json` `gc`)가 `orphan_threshold_hours` + 유예 뒤 지우므로, 행을 만든 뒤 이 API 로 붙여야
참조되는 파일이 지워지지 않습니다. 파일 바이트 · UUID · 공개 여부는 그대로입니다. `file_meta` 는 `read_only` 라 일반 submit 으로는 바꿀 수 없습니다.

**URL 파라미터:**

| 파라미터  | 필수 | 설명                                                  |
| --------- | ---- | ----------------------------------------------------- |
| `:entity` | ✅   | 파일을 올릴 때 쓴 엔티티 이름(다르면 `400 File entity mismatch`) |
| `:uuid`   | ✅   | 붙일 파일 UUID                                        |

**본문 필드:**

| 필드         | 필수 | 설명                                                     |
| ------------ | ---- | -------------------------------------------------------- |
| `entity_seq` | ✅   | 붙일 행 seq(`ref_seq` 로 보내도 같다)                     |
| `field_name` | -    | 첨부 필드 이름. 생략하면 기존 값 유지                     |

**응답 (성공):**

```json
{ "ok": true, "data": { "uuid": "…", "entity_name": "booking_setting", "entity_seq": 4, "status": "active", "changed": true } }
```

- 이미 같은 행에 `active` 로 붙어 있으면 바꾸지 않고 `changed: false`(몇 번 불러도 같다).
- `status` 가 `deleted` · `orphan` 인 파일은 `409`(`File is deleted` · `File is orphan`).

**에러 응답:**

| 상태 코드 | 원인 |
| --------- | ---- |
| `400`     | UUID 누락, 본문 형식 오류(`Invalid request body`), `entity_seq` 누락(`entity_seq is required`), 엔티티 불일치(`File entity mismatch`) |
| `404`     | 엔티티 미존재, 파일 미존재, 다른 라이선스의 파일(JWT) |
| `409`     | `deleted` · `orphan` 상태의 파일 |
| `500`     | `file_meta` 갱신 실패 |

---

<a id="files-migrate"></a>

### 4-2. 저장소 옮기기 (서버 간 전용)

파일 한 건을 다른 저장소(등록 저장소 ↔ 기본 저장소)로 옮깁니다. **API 키 요청만** 받고(사용자 토큰은 `403`), 등록 저장소가 켜져 있지 않으면 `404` 입니다.

**엔드포인트**: `POST /v1/files/:entity/upload/migrate/:uuid`

**Content-Type**: `application/json`

**본문 필드:**

| 필드             | 필수 | 설명                                                          |
| ---------------- | ---- | ------------------------------------------------------------- |
| `target_backend` | -    | 옮겨 갈 등록 저장소 이름. 빈 문자열이면 기본 저장소로 되돌린다 |

> 본문은 JSON 이어야 합니다(빈 본문은 `400 Invalid JSON body` — 기본 저장소로 옮길 때도 `{}` 또는 `{"target_backend": ""}` 를 보냅니다).

**동작**: 작업은 백그라운드로 돌고, **같은 요청을 되풀이해 불러 결과를 받습니다.**

| 응답 | 뜻 |
| ---- | -- |
| `202` `{ "ok": true, "state": "running" }` | 방금 시작했거나 아직 도는 중. 잠시 뒤 같은 요청을 다시 보낸다 |
| `200` `{ "ok": true, "uuid": "…", "storage_backend": "<target>", "moved": true, "size": 1048576 }` | 끝남. `moved: false` 는 이미 그 저장소에 있었다는 뜻. 결과는 한 번 돌려주면 지워진다 |
| `502` `{ "ok": false, "uuid": "…", "message": "<사유>" }` | 실패(원본은 그대로). 결과는 한 번 돌려주면 지워지고, 다시 부르면 새로 시작한다 |
| `409` | 같은 파일을 다른 대상으로 옮기는 작업이 도는 중 |
| `400` | UUID 형식 오류(`invalid uuid`), JSON 본문 오류 |
| `503` | 대상 등록 저장소에 닿지 못함 |

- 원본을 읽어 크기 · `content_hash` 를 확인하고, 대상에 쓴 뒤 다시 읽어 크기 · 해시가 같은지 검증한 다음 `file_meta.storage_backend` 를 바꾸고 원본을 지웁니다. 썸네일도 함께 옮깁니다.
- 옮긴 뒤 `backup_status` 는 등록 저장소면 `skipped`, 기본 저장소면 `none`(백업이 켜져 있으면 `pending`)이 됩니다. 라이선스 사용량(`storage_usage`)은 기본 저장소에 있는 파일만 세므로 함께 조정됩니다.
- 진행 표시(heartbeat)가 2분 넘게 끊긴 작업은 죽은 것으로 보고 다음 요청이 새로 시작합니다.

---

### 5. 파일 다운로드

UUID로 파일을 다운로드합니다. API 클라이언트용으로, 항상 `Content-Disposition: attachment`로 응답합니다.
브라우저 인라인 뷰는 [GET /v1/files/:uuid](#files-view)를 사용하세요.

**엔드포인트**: `POST /v1/files/:entity/download/:uuid`

**URL 파라미터:**

| 파라미터  | 필수 | 설명        |
| --------- | ---- | ----------- |
| `:entity` | ✅   | 엔티티 이름 |
| `:uuid`   | ✅   | 파일 UUID   |

**Query 파라미터:**

| 파라미터 | 기본값 | 설명                          |
| -------- | ------ | ----------------------------- |
| `thumb`  | -      | 썸네일 크기: `sm`, `md`, `lg` |

**요청 예시:**

```bash
# 원본 다운로드
curl -X POST http://localhost:47200/v1/files/Employee/download/a1b2c3d4-... \
  -H "Authorization: Bearer <TOKEN>" -o photo.jpg

# 썸네일 다운로드
curl -X POST "http://localhost:47200/v1/files/Employee/download/a1b2c3d4-...?thumb=sm" \
  -H "Authorization: Bearer <TOKEN>" -o thumb.jpg
```

**응답 헤더:**

| 헤더                  | 값                                                            |
| --------------------- | ------------------------------------------------------------- |
| `Content-Type`        | 파일 MIME 타입                                                |
| `Content-Disposition` | `attachment; filename="original_name.ext"`                    |
| `X-Content-Type-Options` | `nosniff`                                                  |
| `Content-Security-Policy` | PDF 외에는 `sandbox; …` ([인라인 뷰](#files-view)와 같음) |
| `Cache-Control`       | 공개 파일 `public, max-age=31536000, immutable` / 비공개 파일 `private, max-age=31536000, immutable` |

> 요청한 `thumb` 크기의 썸네일이 없으면 원본을 반환합니다.

**에러 응답:**

| 상태 코드 | 원인                    |
| --------- | ----------------------- |
| `404`     | 파일 미존재 또는 삭제됨, 다른 라이선스의 파일(JWT) |
| `500`     | 스토리지 읽기 실패      |
| `502` · `503` | 등록 저장소에 닿지 못함 |

---

<a id="files-delete"></a>

### 6. 파일 삭제

파일, 썸네일, `file_meta` 레코드를 모두 삭제합니다.

**엔드포인트**: `POST /v1/files/:entity/delete/:uuid`

**URL 파라미터:**

| 파라미터  | 필수 | 설명        |
| --------- | ---- | ----------- |
| `:entity` | ✅   | 엔티티 이름 |
| `:uuid`   | ✅   | 파일 UUID   |

**요청 예시:**

```bash
curl -X POST http://localhost:47200/v1/files/Employee/delete/a1b2c3d4-... \
  -H "Authorization: Bearer <TOKEN>"
```

**응답:**

```json
{
    "ok": true,
    "uuid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "deleted": true
}
```

> 필요한 권한은 `files:delete` 입니다. 스토리지 객체 삭제가 실패해도(등록 저장소 장애 등) 경고 로그만 남기고 `file_meta` 는 지웁니다.

**에러 응답:**

| 상태 코드 | 원인               |
| --------- | ------------------ |
| `404`     | 파일 미존재, 다른 라이선스의 파일(JWT) |

---

<a id="files-list"></a>

### 7. 파일 목록

`file_meta` 레코드를 조회합니다. `seqs`로 특정 레코드를 직접 조회하거나, `seqs` 없이 `:entity` 에 붙은 파일(`status` 가 `active` · `pending`)의 목록을 조회합니다.

**엔드포인트**: `POST /v1/files/:entity/list`

**URL 파라미터:**

| 파라미터  | 필수 | 설명        |
| --------- | ---- | ----------- |
| `:entity` | ✅   | 엔티티 이름 |

**요청 Body:**

```json
{
    "seqs": "1,2,3"
}
```

| 필드      | 타입   | 설명                                                                   |
| --------- | ------ | ---------------------------------------------------------------------- |
| `seqs`    | string | 조회할 `file_meta` seq 를 쉼표로 이은 문자열. 있으면 아래 필드는 무시  |
| `ref_seq` | int64  | 첨부 대상 레코드 seq(`entity_seq`)로 거르기                            |
| `page`    | int    | 페이지 번호 (기본 1)                                                   |
| `limit`   | int    | 페이지당 항목 수 (기본 50)                                             |

> 필드는 JSON 본문 · form · 쿼리 어느 쪽으로 보내도 됩니다. 사용자 토큰(JWT) 요청은 자기 라이선스의 파일만 나옵니다(토큰에 라이선스가 없으면 403).

**요청 예시:**

```bash
curl -X POST http://localhost:47200/v1/files/Employee/list \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"seqs": "42,43"}'
```

**응답:**

```json
{
    "ok": true,
    "data": {
        "items": [
            {
                "seq": 42,
                "uuid": "a1b2c3d4-...",
                "original_name": "photo.jpg",
                "mime_type": "image/jpeg",
                "size": 1048576,
                "status": "active"
            },
            {
                "seq": 43,
                "uuid": "e5f6a7b8-...",
                "original_name": "doc.pdf",
                "mime_type": "application/pdf",
                "size": 2097152,
                "status": "active"
            }
        ],
        "total": 2
    }
}
```

> **참고**: `seqs` 가 없을 때는 `entity_name`(= `:entity`) · `status` · `entity_seq`(`ref_seq`) 인덱스 조건으로 최신순(`seq` 내림차순) 최대 10,000건을 읽은 뒤 `page` · `limit` 로 잘라 돌려줍니다. `items` 의 각 항목은 `file_meta` 레코드 전체입니다. `field_name` 은 data 필드라 조건으로 쓸 수 없습니다.

---

<a id="files-meta"></a>

### 8. 파일 메타 조회

파일의 메타데이터만 조회합니다. 파일 본문은 다운로드하지 않습니다.

**엔드포인트**: `POST /v1/files/:entity/meta/:uuid`

**URL 파라미터:**

| 파라미터  | 필수 | 설명        |
| --------- | ---- | ----------- |
| `:entity` | ✅   | 엔티티 이름 |
| `:uuid`   | ✅   | 파일 UUID   |

**요청 예시:**

```bash
curl -X POST http://localhost:47200/v1/files/Employee/meta/a1b2c3d4-... \
  -H "Authorization: Bearer <TOKEN>"
```

**응답:**

```json
{
    "ok": true,
    "data": {
        "seq": 42,
        "uuid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
        "original_name": "photo.jpg",
        "mime_type": "image/jpeg",
        "size": 1048576,
        "status": "active",
        "content_hash": "abc123...(SHA-256 hex)",
        "backup_status": "synced",
        "created_time": "2026-02-28 09:00:00",
        "updated_time": "2026-02-28 09:00:00"
    },
    "exists": true
}
```

> `exists` 는 스토리지에 실제 파일이 있는지입니다(`file_meta` 가 `active` 여도 파일이 없을 수 있어 재업로드 판단에 씁니다).

**에러 응답:**

| 상태 코드 | 원인        |
| --------- | ----------- |
| `404`     | 파일 미존재, 다른 라이선스의 파일(JWT) |

---

## RBAC 권한

| 권한             | 설명                                              |
| ---------------- | ------------------------------------------------- |
| `files:upload`   | 파일 업로드 · 교체(`replace`) · 붙이기(`attach`)  |
| `files:download` | 파일 다운로드 · 메타 조회(`meta`) · 임시토큰 발급(`token`) |
| `files:delete`   | 파일 삭제                                         |
| `files:list`     | 파일 목록 조회                                    |
| `files:*`        | 모든 파일 권한                                    |

> `files:token` · `files:meta` 라는 권한은 없습니다 — 임시토큰 발급과 메타 조회는 `files:download` 로 판정합니다(`internal/security/rbac.go` `extractPermission`).

---

## file_meta 시스템 엔티티

파일 메타데이터는 `file_meta` 시스템 엔티티에 저장됩니다.

### 인덱스 필드

| 필드            | 타입        | 설명                                             |
| --------------- | ----------- | ------------------------------------------------ |
| `uuid`          | VARCHAR(36) | 파일 UUID (UNIQUE)                               |
| `size`          | BIGINT UNSIGNED | 파일 크기 (bytes)                            |
| `status`        | ENUM        | `pending`, `active`, `orphan`, `deleted`         |
| `backup_status` | ENUM        | `none`, `pending`, `synced`, `failed`, `skipped` |
| `is_public`     | BOOLEAN     | 공개 파일 여부 (기본값 `false`)                  |
| `content_hash`  | VARCHAR     | SHA-256 해시 (hex). 중복 감지 조건               |
| `entity_name`   | VARCHAR     | 첨부 대상 엔티티 이름. 목록 조건                 |
| `entity_seq`    | BIGINT UNSIGNED | 첨부 대상 레코드 seq (연결 전에는 NULL). 목록 조건 |
| `mime_type`     | VARCHAR     | MIME 타입                                        |
| `original_name` | 암호문      | 원본 파일명 — `encrypt: true` + `search: true`. `original_name_encrypt` 칸에 암호화 저장, 검색은 토큰으로 |

### data 필드 (암호화 blob)

| 필드             | 설명                  |
| ---------------- | --------------------- |
| `storage_key`    | 스토리지 상대 경로    |
| `storage_path`   | 전체 경로             |
| `field_name`     | 첨부 필드 이름        |
| `backup_retries` | 백업 재시도 횟수      |

> `storage_backend`(등록 저장소 이름)는 기본 `file_meta.json` 에 선언돼 있지 않습니다 — 등록 저장소를 쓰는 설치에서만 값이 실립니다.

> 암호화 방식: XChaCha20-Poly1305. 암호화 키는 `license_scope` 설정에 따라 결정됩니다:
>
> - `license_scope: false` → `ENCRYPTION_KEY` 환경변수 (마스터 키)
> - `license_scope: true` (기본값) + `license_seq` 존재 → 해당 라이선스의 `secret_key` (per-license 키)
>
> 상세 규칙은 [시스템 엔티티 — 암호화 키 결정 규칙](../data/system-entities.md#11-암호화-키-결정-규칙)을 참조하세요.

---

## 관련 문서

- [관리자 라우트](admin-routes.md)
- [API 라우트](api-routes.md)
- [엔티티 라우트](entity-routes.md)
- [Join 가이드](join-routes.md)
- [SMTP 라우트](smtp-routes.md)

## 다음 문서

- [스토리지](../extensions/storage-guide.md)
- [시스템 엔티티](../data/system-entities.md)
- [운영 플레이북](../operations/operations-playbook.md)
- [목록으로 돌아가기](../README.md)
