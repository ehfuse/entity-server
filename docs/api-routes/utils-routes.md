# 편의 기능 라우트 (Utils Routes)

> `/v1/utils/*` — 행정구역 조회·주소 정제, QR 코드·바코드 생성, PDF→이미지 변환 등 범용 편의 API

---

## 라우트 목록

### 행정구역 조회

| 메서드 | 경로                                            | 설명                                            |
| ------ | ----------------------------------------------- | ----------------------------------------------- |
| `GET`  | [`/v1/utils/address/sido`](#address-sido)       | 시/도 전체 목록                                 |
| `GET`  | [`/v1/utils/address/sigungu`](#address-sigungu) | 시/군/구 목록 (`?sido=` 필터)                   |
| `GET`  | [`/v1/utils/address/dong`](#address-dong)       | 읍/면/동 목록 (`?sido=&sigungu=` 필터)          |
| `GET`  | [`/v1/utils/address/clean`](#address-clean)     | 자유형식 주소 → 시도·시군구·읍면동 분해 (`?q=`) |
| `GET` `POST` | [`/v1/utils/address/resolve`](#address-resolve) | 자유형식 주소 → 시도·시군구·읍면동(seq 포함) 분해 (`?q=` / `?address=` / JSON body) |

### QR 코드

| 메서드       | 경로                                    | 설명                        |
| ------------ | --------------------------------------- | --------------------------- |
| `GET` `POST` | [`/v1/utils/qrcode`](#qr-png)           | QR 코드 → PNG 바이너리      |
| `GET` `POST` | [`/v1/utils/qrcode/base64`](#qr-base64) | QR 코드 → Base64 + data URI |
| `GET` `POST` | [`/v1/utils/qrcode/text`](#qr-text)     | QR 코드 → ASCII 아트        |

### 바코드

| 메서드       | 경로                                | 설명                         |
| ------------ | ----------------------------------- | ---------------------------- |
| `GET` `POST` | [`/v1/utils/barcode`](#barcode-png) | 바코드(1D/2D) → PNG 바이너리 |

### PDF 변환

| 메서드       | 경로                                     | 설명                                         |
| ------------ | ---------------------------------------- | -------------------------------------------- |
| `POST`       | [`/v1/utils/pdf2png`](#pdf2png)          | PDF 업로드 → PNG (단일: 바이너리, 복수: ZIP) |
| `GET` `POST` | [`/v1/utils/pdf2png/:fileSeq`](#pdf2png) | 스토리지 파일 → PNG                          |
| `POST`       | [`/v1/utils/pdf2jpg`](#pdf2jpg)          | PDF 업로드 → JPG (단일: 바이너리, 복수: ZIP) |
| `GET` `POST` | [`/v1/utils/pdf2jpg/:fileSeq`](#pdf2jpg) | 스토리지 파일 → JPG                          |

### 인증 · 권한

`/v1/utils/*` 는 인증 대상 경로입니다(공통 인증 헤더는 [API 라우트 개요](api-routes.md) 참조). RBAC 가 켜져 있으면 `qrcode` 계열은 `utils:qrcode`, `barcode` 는 `utils:barcode` 권한이 필요하고, 주소 조회와 PDF 변환에는 따로 권한 이름이 없습니다(`internal/security/rbac.go` `extractPermission`). 경로는 대소문자를 구분합니다.

---

<a id="address"></a>

## 행정구역 조회

`addr_sido` / `addr_sigungu` / `addr_dong` 엔티티 데이터를 조회합니다.  
데이터는 엔티티 서버 `reset_defaults`로 자동 주입됩니다 (시도 17건 · 시군구 228건 · 읍면동 1,440건).

<a id="address-sido"></a>

### GET /v1/utils/address/sido

시/도 전체 목록을 반환합니다.

```
GET /v1/utils/address/sido
```

#### 응답

```json
{
    "ok": true,
    "data": {
        "total": 17,
        "page": 1,
        "limit": 50,
        "items": [
            { "seq": 1, "sido": "경기도", "sido_short": "경기" },
            { "seq": 2, "sido": "경상남도", "sido_short": "경남" }
        ]
    }
}
```

> `data` 는 엔티티 목록 응답 꼴(`total` · `page` · `limit` · `items`)입니다. `items` 의 각 행에는 위 필드 외에 `created_time` 과 엔티티의 다른 인덱스 필드(`sido_aliases` 등)가 함께 실립니다. 시도는 `sido` 오름차순 최대 50건, 시군구는 `sigungu` 오름차순 최대 300건, 읍면동은 `dong` 오름차순 최대 1,500건이며 `page` · `limit` 쿼리는 받지 않습니다. 시군구 · 읍면동 목록은 서버 메모리에 캐시됩니다.

---

<a id="address-sigungu"></a>

### GET /v1/utils/address/sigungu

시/군/구 목록을 반환합니다. `sido` 파라미터로 특정 시도만 필터링할 수 있습니다.

```
GET /v1/utils/address/sigungu
GET /v1/utils/address/sigungu?sido=서울특별시
```

#### 쿼리 파라미터

| 파라미터 | 타입   | 설명                                    |
| -------- | ------ | --------------------------------------- |
| `sido`   | string | 시도 정식명칭 필터 (생략 시 전체 228건) |

#### 응답

```json
{
    "ok": true,
    "data": {
        "total": 25,
        "items": [
            {
                "seq": 1,
                "sigungu": "강남구",
                "sido": "서울특별시",
                "sido_short": "서울",
                "sido_seq": 9
            }
        ]
    }
}
```

---

<a id="address-dong"></a>

### GET /v1/utils/address/dong

읍/면/동 목록을 반환합니다. `sigungu`를 지정하지 않으면 해당 시도의 전체 읍면동이 반환됩니다.

```
GET /v1/utils/address/dong?sigungu=강남구
GET /v1/utils/address/dong?sido=서울특별시&sigungu=강남구
```

#### 쿼리 파라미터

| 파라미터  | 타입   | 설명                                          |
| --------- | ------ | --------------------------------------------- |
| `sido`    | string | 시도 정식명칭 필터                            |
| `sigungu` | string | 시군구명 필터 (권장 — 미지정 시 최대 1,500건) |

#### 응답

```json
{
    "ok": true,
    "data": {
        "total": 23,
        "items": [
            {
                "seq": 1,
                "dong": "개포동",
                "sigungu": "강남구",
                "sido": "서울특별시",
                "sigungu_seq": 1,
                "sido_seq": 9
            }
        ]
    }
}
```

---

<a id="address-clean"></a>

### GET /v1/utils/address/clean

자유 형식 한국 주소를 시도·시군구·읍면동으로 분해합니다.  
시도 정식명칭 → 별칭(`addr_sido.sido_aliases`) → 축약명칭 순으로 인식하며, 매칭되지 않은 나머지는 `detail`로 반환합니다. 매칭되지 않은 항목(`sigungu` · `dong` · `detail` 등)은 응답에서 빠집니다.

```
GET /v1/utils/address/clean?q=서울 강남구 역삼동 123-4
GET /v1/utils/address/clean?q=경기 수원시 팔달구 인계동
```

#### 쿼리 파라미터

| 파라미터 | 타입   | 필수 | 설명               |
| -------- | ------ | ---- | ------------------ |
| `q`      | string | ✅   | 정제할 주소 문자열 |

#### 응답

```json
{
    "ok": true,
    "data": {
        "input": "서울 강남구 역삼동 123-4",
        "sido": "서울특별시",
        "sido_short": "서울",
        "sido_seq": 9,
        "sigungu": "강남구",
        "sigungu_seq": 1,
        "dong": "역삼동",
        "dong_seq": 42,
        "detail": "123-4",
        "ok": true
    }
}
```

시도 매칭 실패 시 `ok: false`로 반환됩니다:

```json
{ "ok": true, "data": { "input": "알수없는주소", "ok": false } }
```

#### 에러

| 상태 코드 | 조건                 | 응답                                                          |
| --------- | -------------------- | ------------------------------------------------------------- |
| `400`     | `q` 파라미터 누락    | `{"ok": false, "message": "q parameter is required"}`         |
| `503`     | 엔티티 서비스 미설정 | `{"ok": false, "message": "entity service is not available"}` |

---

<a id="address-resolve"></a>

### GET · POST /v1/utils/address/resolve

자유 형식 한국 주소를 **시도·시군구·읍면동**(각 `seq` 포함)으로 분해합니다. 분해 방식은 `clean`과 같고, 응답에 `detail`(남은 상세 주소)이 없으며 매칭되지 않은 항목도 빈 값(`""` · `0`)으로 항상 실린다는 점이 다릅니다. 입력은 쿼리스트링과 JSON 본문을 모두 허용합니다.

```
GET  /v1/utils/address/resolve?q=서울 강남구 역삼동 123-4
GET  /v1/utils/address/resolve?address=경기 수원시 팔달구 인계동
POST /v1/utils/address/resolve   { "address": "서울 강남구 역삼동" }
```

#### 입력 (우선순위 순)

| 위치       | 파라미터                | 설명                          |
| ---------- | ----------------------- | ----------------------------- |
| JSON body  | `address` → `q`         | `Content-Type: application/json` 일 때 |
| query      | `address` → `q`         | 본문이 비어 있을 때 사용      |

> `address`와 `q` 중 하나는 필수입니다. 모두 비어 있으면 `400`.

#### 응답

```json
{
    "ok": true,
    "data": {
        "input": "서울 강남구 역삼동 123-4",
        "ok": true,
        "sido": "서울특별시",
        "sido_short": "서울",
        "sido_seq": 9,
        "sigungu": "강남구",
        "sigungu_seq": 1,
        "dong": "역삼동",
        "dong_seq": 42
    }
}
```

시도 매칭 실패 시 `data.ok: false`로 반환됩니다(나머지 항목은 `""` · `0`).

#### 에러

| 상태 코드 | 조건                          | 응답                                                          |
| --------- | ----------------------------- | ------------------------------------------------------------- |
| `400`     | `address`/`q` 모두 누락        | `{"ok": false, "message": "address or q parameter is required"}` |
| `400`     | 잘못된 JSON 본문              | `{"ok": false, "message": "Invalid request body"}`            |
| `503`     | 엔티티 서비스 미설정          | `{"ok": false, "message": "entity service is not available"}` |

---

<a id="qr-png"></a>

## QR 코드 생성 (PNG)

QR 코드를 PNG 이미지 바이너리로 반환합니다.

### POST /v1/utils/qrcode

```json
{
    "content": "https://example.com",
    "size": 256,
    "error_correction": "medium",
    "fg_color": "#000000",
    "bg_color": "#ffffff"
}
```

### GET /v1/utils/qrcode

쿼리 파라미터로도 호출할 수 있습니다:

```
GET /v1/utils/qrcode?content=https://example.com&size=256&error_correction=medium&fg_color=%23003366&bg_color=%23fffff0
```

### 응답

- **Content-Type**: `image/png`
- **Body**: PNG 바이너리 데이터

> `<img src="/v1/utils/qrcode?content=hello">` 형태로 HTML에서 직접 사용 가능합니다.

---

<a id="qr-base64"></a>

## QR 코드 생성 (Base64)

QR 코드를 base64 인코딩 문자열과 data URI로 반환합니다.

### POST /v1/utils/qrcode/base64

```json
{
    "content": "otpauth://totp/MyService:user@example.com?secret=JBSWY3DPEHPK3PXP&issuer=MyService",
    "size": 300,
    "error_correction": "high",
    "fg_color": "#1a1a2e"
}
```

### GET /v1/utils/qrcode/base64

```
GET /v1/utils/qrcode/base64?content=hello&size=300
```

### 응답

```json
{
    "ok": true,
    "data": {
        "base64": "iVBORw0KGgo...",
        "data_uri": "data:image/png;base64,iVBORw0KGgo..."
    }
}
```

> `data_uri`는 `<img src="...">` 태그에 직접 삽입할 수 있는 형식입니다.

---

<a id="qr-text"></a>

## QR 코드 생성 (ASCII 아트)

QR 코드를 터미널에서 표시 가능한 ASCII 문자열로 반환합니다. 디버깅, 서버측 복붙 시나리오에 유용합니다.

### POST /v1/utils/qrcode/text

```json
{
    "content": "https://example.com",
    "error_correction": "medium"
}
```

### GET /v1/utils/qrcode/text

```
GET /v1/utils/qrcode/text?content=https://example.com
```

### 응답

- **Content-Type**: `text/plain; charset=utf-8`
- **Body**: 화이트스페이스/기호 문자로 구성된 QR 코드

> `size` 파라미터는 ASCII 출력에 적용되지 않습니다.

---

<a id="barcode-png"></a>

## 바코드 생성 (PNG)

선형(1D) 및 2D 바코드를 PNG 이미지 바이너리로 반환합니다.

### POST /v1/utils/barcode

```json
{
    "content": "12345678901",
    "type": "code128",
    "width": 300,
    "height": 100
}
```

### GET /v1/utils/barcode

```
GET /v1/utils/barcode?content=12345678901&type=code128&width=300&height=100
```

### 응답

- **Content-Type**: `image/png`
- **Body**: PNG 바이너리 데이터

### 지원 타입

| `type`       | 이름                     | 허용 내용                             | 비고                         |
| ------------ | ------------------------ | ------------------------------------- | ---------------------------- |
| `code128`    | Code 128                 | ASCII 128자 전체                      | **기본값**, 범용 1D 바코드   |
| `code39`     | Code 39                  | 대문자·숫자·일부 특수문자 (`-.$/+% `) | 산업/물류용                  |
| `ean13`      | EAN-13                   | 숫자 **12 또는 13**자리               | 국제 상품 코드 (체크섬 자동) |
| `ean8`       | EAN-8                    | 숫자 **7 또는 8**자리                 | 소형 상품용                  |
| `codabar`    | Codabar                  | 숫자·`-$:/.+`                         | 의료·도서관용                |
| `datamatrix` | Data Matrix              | ASCII 텍스트                          | 2D 바코드 (항상 정사각형)    |
| `itf`        | ITF (Interleaved 2 of 5) | 숫자 **짝수 자리** 필수               | 물류 외부 포장용             |

---

<a id="pdf2png"></a>

## PDF→PNG 변환

PDF 파일을 PNG 이미지로 변환합니다. 단일 페이지는 PNG 바이너리, 멀티 페이지는 ZIP 아카이브로 응답합니다.

### POST /v1/utils/pdf2png

multipart/form-data로 PDF 파일을 직접 업로드합니다.

```bash
curl -X POST http://localhost:47200/v1/utils/pdf2png \
  -F "file=@document.pdf" \
  -F "dpi=300" \
  -F "page=1" \
  --output page.png
```

### POST /v1/utils/pdf2png/:fileSeq

스토리지에 업로드된 파일을 fileSeq(file_meta의 seq)로 참조하여 변환합니다.

```bash
curl -X POST http://localhost:47200/v1/utils/pdf2png/12345 \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"dpi": 300, "page": 1}' \
  --output page.png
```

### GET /v1/utils/pdf2png/:fileSeq

쿼리 파라미터로 옵션을 전달합니다.

```
GET /v1/utils/pdf2png/12345?dpi=300&page=1
```

### 응답

**단일 페이지** (page 파라미터 지정 또는 1페이지 PDF):

- **Content-Type**: `image/png`
- **Content-Disposition**: `inline; filename="page-001.png"`
- **X-PDF-Total-Pages**: 원본 PDF 총 페이지 수
- **X-PDF-Page-Num**: 반환된 페이지 번호
- **Body**: PNG 바이너리 데이터

**멀티 페이지**:

- **Content-Type**: `application/zip`
- **Content-Disposition**: `attachment; filename="pdf2png-pages.zip"`
- **X-PDF-Total-Pages**: 원본 PDF 총 페이지 수
- **X-PDF-Page-Count**: ZIP에 포함된 페이지 수
- **Body**: ZIP 아카이브 (page-001.png, page-002.png, ...)

---

<a id="pdf2jpg"></a>

## PDF→JPG 변환

PDF 파일을 JPEG 이미지로 변환합니다. 동작 방식은 PDF→PNG와 동일하며, 추가로 `quality` 파라미터를 지원합니다.

### POST /v1/utils/pdf2jpg

```bash
curl -X POST http://localhost:47200/v1/utils/pdf2jpg \
  -F "file=@document.pdf" \
  -F "dpi=200" \
  -F "quality=85" \
  --output pages.zip
```

### POST /v1/utils/pdf2jpg/:fileSeq

```bash
curl -X POST http://localhost:47200/v1/utils/pdf2jpg/12345 \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"dpi": 200, "quality": 85, "page": 2}' \
  --output page2.jpg
```

### GET /v1/utils/pdf2jpg/:fileSeq

```
GET /v1/utils/pdf2jpg/12345?dpi=200&quality=85&first_page=1&last_page=3
```

### 응답

**단일 페이지**:

- **Content-Type**: `image/jpeg`
- **Content-Disposition**: `inline; filename="page-001.jpg"`

**멀티 페이지**:

- **Content-Type**: `application/zip`
- **Content-Disposition**: `attachment; filename="pdf2jpg-pages.zip"`

> 응답 헤더는 PDF→PNG와 동일합니다 (X-PDF-Total-Pages, X-PDF-Page-Count 등).

---

<a id="qr-common-params"></a>

## QR 코드 공통 파라미터

| 파라미터           | 타입   | 기본값      | 설명                                                                      |
| ------------------ | ------ | ----------- | ------------------------------------------------------------------------- |
| `content`          | string | **(필수)**  | QR에 인코딩할 텍스트 (최대 4,296바이트)                                   |
| `size`             | int    | `256`       | PNG 이미지 크기 (픽셀, 1~2048) — `/qrcode/text`에는 무시됨                |
| `error_correction` | string | `"medium"`  | 오류 복구 수준: `low` (7%), `medium` (15%), `high` (25%), `highest` (30%) |
| `fg_color`         | string | `"#000000"` | QR 전경색 hex 코드 (코드 모듈 색상) — PNG/Base64 전용                     |
| `bg_color`         | string | `"#ffffff"` | QR 배경색 hex 코드 — PNG/Base64 전용                                      |

> `fg_color` / `bg_color`는 `#RRGGBB` 또는 `RRGGBB` 형식을 모두 지원합니다. 3자리 단축 `#RGB`도 동작합니다. 형식이 맞지 않는 색은 무시되고 기본색이 쓰입니다.
>
> QR · 바코드 모두 JSON body 와 쿼리 파라미터를 함께 보내면 **쿼리 파라미터가 우선**합니다. `error_correction` 은 `l` · `m` · `q` · `h` 약자도 받고, 알 수 없는 값은 `medium` 입니다.

### 오류 복구 수준 가이드

| 수준      | 복구율 | 권장 용도                                      |
| --------- | ------ | ---------------------------------------------- |
| `low`     | ~7%    | 화면 표시 전용, 파일 크기 최소화               |
| `medium`  | ~15%   | 일반 용도 (기본값)                             |
| `high`    | ~25%   | 인쇄물, 로고 삽입 시                           |
| `highest` | ~30%   | 열악한 환경 (작은 크기 인쇄, 손상 가능성 높음) |

---

<a id="barcode-common-params"></a>

## 바코드 공통 파라미터

| 파라미터  | 타입   | 기본값     | 설명                                                            |
| --------- | ------ | ---------- | --------------------------------------------------------------- |
| `content` | string | **(필수)** | 바코드에 인코딩할 데이터                                        |
| `type`    | string | `code128`  | 바코드 타입 (위 지원 타입 목록 참조). 목록에 없는 값은 오류 없이 `code128` 로 처리 |
| `width`   | int    | `300`      | 출력 너비 (픽셀, 1~2048)                                        |
| `height`  | int    | `100`      | 출력 높이 (픽셀, 1~2048; `datamatrix`는 정사각형으로 자동 조정) |

---

<a id="pdf-common-params"></a>

## PDF 변환 공통 파라미터

JSON body, form 필드, 쿼리 파라미터를 모두 지원합니다. 우선순위: **쿼리 파라미터 > form 필드 > JSON body**.

| 파라미터     | 타입 | 기본값 | 설명                                                              |
| ------------ | ---- | ------ | ----------------------------------------------------------------- |
| `file`       | file | —      | PDF 파일 (multipart 업로드 시 필수, `:fileSeq` 라우트에선 불필요) |
| `dpi`        | int  | `300`  | 출력 해상도 (72~1200)                                             |
| `quality`    | int  | `90`   | JPEG 품질 (1~100, PDF→PNG에서는 무시)                             |
| `page`       | int  | —      | 단일 페이지 지정 (1-based, `first_page`/`last_page`보다 우선)     |
| `first_page` | int  | —      | 시작 페이지 (1-based)                                             |
| `last_page`  | int  | —      | 종료 페이지 (1-based)                                             |

> `page` 파라미터를 지정하면 `first_page`/`last_page`는 무시됩니다.
> `page`, `first_page`, `last_page` 모두 생략하면 전체 페이지를 변환합니다.

### 변환 상한

| 한도                | 값                                                                 | 넘으면 |
| ------------------- | ------------------------------------------------------------------ | ------ |
| 한 요청의 변환 양   | 쪽수 × dpi² ≤ 60 × 300² — 300dpi 60쪽 · 600dpi 15쪽 · 1200dpi 3쪽 | `413`  |
| `pdftoppm` 실행 시간 | 60초                                                              | `413`  |
| 동시 변환           | 2건. 자리가 20초 안에 나지 않으면 포기                             | `503`  |
| 업로드 PDF 크기     | 100MB                                                              | `413`  |

> 쪽수가 많은 PDF 는 `page` 또는 `first_page`/`last_page` 로 범위를 나누거나 `dpi` 를 낮춰 부르세요. 예: 61쪽 이상인 PDF 를 기본 해상도(300dpi)로 쪽 범위 없이 변환하면 `413` 입니다.
> 변환은 이미지 · PDF 워커(`storage.json` `worker`)가 맡고, 워커에 닿지 못하면 서버 안에서 처리합니다 — [스토리지](../extensions/storage-guide.md) 참조.

### `:fileSeq` 사용 시

- `fileSeq`는 `file_meta` 엔티티의 `seq` 값 (파일 업로드 시 반환되는 번호)
- 스토리지가 설정되지 않은 서버에서는 `503 Service Unavailable` 반환
- `file_meta`의 `mime_type`이 `application/pdf`가 아니면 `400 Bad Request`
- 삭제된 파일(`status=deleted`)은 `410 Gone` 반환
- 사용자 토큰(JWT) 요청이 다른 라이선스의 파일을 가리키면 없는 파일과 같이 `404` 반환

### 런타임 의존성

변환에 `poppler-utils` 패키지가 필요합니다(서버 · 워커가 `pdftoppm` 으로 변환하고 `pdfinfo` 로 쪽수를 셉니다):

```bash
# Alpine
apk add poppler-utils

# Ubuntu/Debian
apt install poppler-utils

# macOS
brew install poppler
```

---

<a id="error-response"></a>

## 에러 응답

### 주소 조회

| 상태 코드 | 조건                 | 응답 예시                                                     |
| --------- | -------------------- | ------------------------------------------------------------- |
| `400`     | `q` 파라미터 누락    | `{"ok": false, "message": "q parameter is required"}`         |
| `404`     | 엔티티 정의 없음     | `{"ok": false, "message": "addr_sido entity not found"}`      |
| `503`     | 엔티티 서비스 미설정 | `{"ok": false, "message": "entity service is not available"}` |

### QR 코드 / 바코드

| 상태 코드 | 조건                             | 응답 예시                                                                        |
| --------- | -------------------------------- | -------------------------------------------------------------------------------- |
| `400`     | `content` 누락                   | `{"ok": false, "message": "content is required"}`                                |
| `400`     | `content` 길이 초과 (QR, 4,296B) | `{"ok": false, "message": "content exceeds maximum length (4296 bytes)"}`        |
| `400`     | EAN13에 12·13자리 이외           | `{"ok": false, "message": "barcode: ean13 requires 12 or 13 digits, got N"}`     |
| `400`     | EAN8에 7·8자리 이외              | `{"ok": false, "message": "barcode: ean8 requires 7 or 8 digits, got N"}`        |
| `400`     | ITF에 홀수 자리 입력             | `{"ok": false, "message": "barcode: itf requires even number of digits, got N"}` |
| `400`     | 타입에 맞지 않는 내용(인코딩 실패) | `{"ok": false, "message": "barcode: code39 encode failed: ..."}`             |
| `500`     | QR 코드 생성 실패                | `{"ok": false, "message": "Failed to generate QR code"}`                         |

### PDF 변환

| 상태 코드 | 조건                             | 응답 예시                                                                   |
| --------- | -------------------------------- | --------------------------------------------------------------------------- |
| `400`     | `file` 필드 누락 (multipart)     | `{"ok": false, "message": "file field is required (multipart/form-data)"}`  |
| `400`     | PDF가 아닌 파일 · 빈 파일        | `{"ok": false, "message": "file is not a valid PDF"}`                       |
| `400`     | 업로드 Content-Type 이 PDF 아님  | `{"ok": false, "message": "file must be a PDF (got image/png)"}`            |
| `400`     | 스토리지 파일 내용이 PDF가 아님  | `{"ok": false, "message": "stored file is not a valid PDF"}`                |
| `400`     | 스토리지 파일이 PDF가 아님       | `{"ok": false, "message": "file is not a PDF (mime_type=image/png)"}`       |
| `400`     | 잘못된 fileSeq                   | `{"ok": false, "message": "invalid fileSeq: must be a number"}`             |
| `404`     | fileSeq에 해당하는 파일 없음, 다른 라이선스의 파일(JWT) | `{"ok": false, "message": "file not found: seq=99999"}` |
| `410`     | 삭제된 파일                      | `{"ok": false, "message": "file has been deleted"}`                         |
| `413`     | PDF 크기 초과 (100MB)            | `{"ok": false, "message": "PDF file too large (... bytes, max ... bytes)"}` |
| `413`     | 변환 양 초과 (쪽수 × dpi²)       | `{"ok": false, "message": "pdf conversion too large: 70 pages at 300 dpi — narrow the page range or lower the dpi (about 60 pages at this dpi)"}` |
| `413`     | 변환 시간 초과 (60초)            | `{"ok": false, "message": "pdf conversion too large: pdftoppm did not finish in 1m0s"}` |
| `503`     | 동시 변환 자리 없음 (20초 대기)  | `{"ok": false, "message": "pdf conversion is busy, try again later"}`       |
| `500`     | 변환 실패 (pdftoppm 오류)        | `{"ok": false, "message": "PDF conversion failed: ..."}`                    |
| `503`     | 스토리지 미설정 (fileSeq 라우트) | `{"ok": false, "message": "storage is not configured"}`                     |

---

## 사용 예시

### cURL — QR PNG 저장

```bash
curl -X POST http://localhost:47200/v1/utils/qrcode \
  -H "Content-Type: application/json" \
  -d '{"content": "https://example.com", "size": 512}' \
  --output qrcode.png
```

### cURL — QR 색상 지정

```bash
curl -X POST http://localhost:47200/v1/utils/qrcode \
  -H "Content-Type: application/json" \
  -d '{"content": "https://example.com", "size": 512, "fg_color": "#003366", "bg_color": "#fffff0"}' \
  --output qrcode-color.png
```

### cURL — QR Base64 JSON

```bash
curl -X POST http://localhost:47200/v1/utils/qrcode/base64 \
  -H "Content-Type: application/json" \
  -d '{"content": "https://example.com"}'
```

### cURL — QR ASCII 아트 (터미널 표시)

```bash
curl "http://localhost:47200/v1/utils/qrcode/text?content=https://example.com"
```

### HTML 직접 삽입 (GET)

```html
<img
    src="http://localhost:47200/v1/utils/qrcode?content=https://example.com&size=200"
    alt="QR Code"
/>
```

### TOTP 2FA QR 코드

```bash
curl -X POST http://localhost:47200/v1/utils/qrcode/base64 \
  -H "Content-Type: application/json" \
  -d '{
    "content": "otpauth://totp/EntityServer:admin@example.com?secret=JBSWY3DPEHPK3PXP&issuer=EntityServer",
    "size": 300,
    "error_correction": "high"
  }'
```

### cURL — Code128 바코드 저장

```bash
curl "http://localhost:47200/v1/utils/barcode?content=HELLO-WORLD-123&type=code128&width=400&height=120" \
  --output barcode.png
```

### cURL — EAN-13 바코드 (POST)

```bash
curl -X POST http://localhost:47200/v1/utils/barcode \
  -H "Content-Type: application/json" \
  -d '{"content": "590123412345", "type": "ean13", "width": 300, "height": 150}' \
  --output ean13.png
```

### cURL — Data Matrix (2D)

```bash
curl -X POST http://localhost:47200/v1/utils/barcode \
  -H "Content-Type: application/json" \
  -d '{"content": "https://example.com", "type": "datamatrix", "width": 200, "height": 200}' \
  --output datamatrix.png
```

### cURL — ITF (짝수 자리 숫자 필수)

```bash
curl "http://localhost:47200/v1/utils/barcode?content=12345678&type=itf" \
  --output itf.png
```

### cURL — PDF→PNG 전체 페이지 (파일 업로드)

```bash
curl -X POST http://localhost:47200/v1/utils/pdf2png \
  -F "file=@document.pdf" \
  -F "dpi=300" \
  --output pages.zip
```

### cURL — PDF→PNG 단일 페이지

```bash
curl -X POST http://localhost:47200/v1/utils/pdf2png \
  -F "file=@document.pdf" \
  -F "page=1" \
  --output page1.png
```

### cURL — PDF→JPG 스토리지 파일 (fileSeq)

```bash
curl -X POST http://localhost:47200/v1/utils/pdf2jpg/12345 \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"dpi": 200, "quality": 85, "first_page": 1, "last_page": 5}' \
  --output pages.zip
```

### cURL — PDF→PNG 스토리지 파일 (GET, 단일 페이지)

```bash
curl "http://localhost:47200/v1/utils/pdf2png/12345?page=3&dpi=150" \
  -H "Authorization: Bearer <TOKEN>" \
  --output page3.png
```

### cURL — PDF→JPG 페이지 범위

```bash
curl -X POST http://localhost:47200/v1/utils/pdf2jpg \
  -F "file=@scan.pdf" \
  -F "first_page=2" \
  -F "last_page=4" \
  -F "quality=90" \
  --output pages-2-4.zip
```

---

## 관련 문서

- [API 라우트 개요](api-routes.md)
