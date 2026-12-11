# 파일 스토리지 가이드

> Entity Server 파일 스토리지 설정 및 사용법

---

## 목차

1. [빠른 시작](#1-빠른-시작)
2. [설정 파일 (storage.json)](#2-설정-파일-storagejson)
3. [스토리지 백엔드](#3-스토리지-백엔드)
4. [파일 API](#4-파일-api)
5. [file/file[] 엔티티 타입](#5-filefile-엔티티-타입)
6. [썸네일](#6-썸네일)
7. [쿼터 (용량 제한)](#7-쿼터-용량-제한)
8. [백업](#8-백업)
9. [GC (고아 파일 정리)](#9-gc-고아-파일-정리)
10. [보안](#10-보안)
11. [운영 참고사항](#11-운영-참고사항)
12. [이미지 · PDF 워커](#12-이미지--pdf-워커)

---

## 1) 빠른 시작

### 1-1. 최소 설정

`configs/` 디렉터리에 `storage.json` 파일을 생성합니다. 로컬 스토리지만 사용하는 최소 설정:

```json
{
    "enabled": true,
    "default": "local-main",
    "storages": {
        "local-main": {
            "driver": "local",
            "root": "./uploads"
        }
    }
}
```

### 1-2. 지원 드라이버

| 드라이버 | 설명                                              | 상세 설정                                         |
| -------- | ------------------------------------------------- | ------------------------------------------------- |
| `local`  | 로컬 파일시스템                                   | [3-1. Local](#3-1-local-로컬-파일시스템)          |
| `s3`     | AWS S3 및 S3 호환 서비스 (R2, B2, MinIO 등 13개+) | [3-2. S3](#3-2-s3-aws--minio--cloudflare-r2)      |
| `azure`  | Azure Blob Storage                                | [3-3. Azure](#3-3-azure-blob-storage)             |
| `gcs`    | Google Cloud Storage                              | [3-4. GCS](#3-4-google-cloud-storage-gcs)         |
| `sftp`   | SFTP (NAS/온프레미스 서버)                        | [3-5. SFTP](#3-5-sftp)                            |
| `swift`  | OpenStack Swift (KT Cloud Storage 등)             | [3-6. Swift](#3-6-swift-openstack-object-storage) |

### 1-3. 파일 업로드 테스트

```bash
curl -X POST http://localhost:47200/v1/files/MyEntity/upload \
  -H "Authorization: Bearer <TOKEN>" \
  -F "file=@photo.jpg" \
  -F "field_name=profile_photo"
```

응답:

```json
{
    "ok": true,
    "seq": 1,
    "uuid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "data": {
        "uuid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
        "original_name": "photo.jpg",
        "mime_type": "image/jpeg",
        "size": 1048576,
        "content_hash": "abc123...(SHA-256 hex)"
    }
}
```

### 1-4. 파일 다운로드

```bash
curl -X POST -o photo.jpg http://localhost:47200/v1/files/MyEntity/download/a1b2c3d4-e5f6-7890-abcd-ef1234567890 \
  -H "Authorization: Bearer <TOKEN>"
```

`POST /v1/files/:entity/download/:uuid` 는 항상 내려받기(attachment)입니다. 브라우저에서 바로 보려면 `GET /v1/files/:uuid` 를 씁니다([10-4](#10-4-파일-응답-헤더) 참고).

---

## 2) 설정 파일 (storage.json)

### 2-1. 파일 위치

서버의 `configs/` 디렉터리에 `storage.json`으로 저장합니다.

> **참고:** `configs-example/storage.json.example`에 참조 템플릿이 있습니다.

### 2-2. 전체 구조

```json
{
    "enabled": true,
    "default": "local-main",

    "storages": {
    "local": { ... },
    "s3-main": { ... },
    "s3-backup": { ... }
  },

    "thumbnail": {
    "enabled": true,
    "auto_orient": true,
    "sizes": {
      "sm": { "width": 160, "height": 160 },
      "md": { "width": 480, "height": 480 },
      "lg": { "width": 1024, "height": 1024 }
    },
    "quality": 85
  },

  "worker": {
    "mode": "child",
    "socket": "",
    "memory_limit_mb": 768
  },

  "quota": {
    "default_limit_gb": 0,
    "threshold_percent": 80,
    "notify": ["log"]
  },

  "gc": {
    "enabled": true,
    "orphan_threshold_hours": 720,
    "cron": "0 3 * * *"
  },

  "max_file_size_mb": 0
}
```

| 키                    | 설명                                                                          |
| --------------------- | ----------------------------------------------------------------------------- |
| `enabled`             | 생략하면 `true`. `false` 면 파일 스토리지 비활성                              |
| `default`             | 기본 저장소 이름(`storages` 의 키). 필수                                      |
| `storages`            | 저장소 목록. 하나 이상 필수 ([3절](#3-스토리지-백엔드))                       |
| `thumbnail`           | 썸네일 · 방향 보정 ([6절](#6-썸네일))                                         |
| `worker`              | 이미지 · PDF 처리 워커 ([12절](#12-이미지--pdf-워커)). 없으면 `child`         |
| `quota`               | 용량 한도 ([7절](#7-쿼터-용량-제한))                                          |
| `gc`                  | 고아 파일 정리 ([9절](#9-gc-고아-파일-정리))                                  |
| `max_file_size_mb`    | 파일 한 건의 상한(MB). 0 또는 생략 = 무제한                                   |
| `max_session_file_mb` | 나눠 올리기(upload session)로 받는 파일 한 건의 상한(MB). 0 또는 생략 = 2048  |
| `thumb_cache`         | 등록 저장소 파일의 작은 썸네일을 이 서버에 두는 캐시                          |
| `registry_allow_hosts`| 등록 저장소 주소 검사(사설 · 루프백 차단)를 건너뛸 주소. 시험용 — 운영에서는 비웁니다 |

### 2-3. 환경변수 치환

설정 값에 `${ENV_VAR}` 형식을 사용하면 실행 시 환경변수로 대체됩니다:

```json
{
    "storages": {
        "s3-main": {
            "access_key": "${AWS_ACCESS_KEY_ID}",
            "secret_key": "${AWS_SECRET_ACCESS_KEY}"
        }
    }
}
```

### 2-4. 설정 미존재 시

`storage.json`이 없으면 파일 스토리지 기능은 **비활성화**됩니다. 서버는 정상 구동되며, 파일 관련 API 호출 시 에러를 반환합니다.

`storage.json`이 있어도 최상위 `enabled: false`면 동일하게 파일 스토리지가 비활성화됩니다.

---

## 3) 스토리지 백엔드

### 3-1. Local (로컬 파일시스템)

```json
{
    "local": {
        "driver": "local",
        "root": "/data/files"
    }
}
```

| 옵션     | 필수 | 설명                |
| -------- | ---- | ------------------- |
| `driver` | ✅   | `"local"`           |
| `root`   | ✅   | 파일 저장 루트 경로 |

- 루트 디렉터리 자동 생성 (0755). 그 아래 새로 만드는 하위 디렉터리는 setgid + 그룹 쓰기(2770)
- Atomic write: temp 파일에 쓴 후 rename (중단 시 불완전 파일 방지)

<a id="3-2-s3-aws--minio--cloudflare-r2"></a>

### 3-2. S3 (AWS / MinIO / Cloudflare R2)

```json
{
    "s3-main": {
        "driver": "s3",
        "bucket": "my-bucket",
        "region": "ap-northeast-2",
        "access_key": "${AWS_ACCESS_KEY_ID}",
        "secret_key": "${AWS_SECRET_ACCESS_KEY}",
        "endpoint": "",
        "prefix": "files"
    }
}
```

| 옵션         | 필수 | 설명                                     |
| ------------ | ---- | ---------------------------------------- |
| `driver`     | ✅   | `"s3"`                                   |
| `bucket`     | ✅   | S3 버킷 이름                             |
| `region`     | ✅   | AWS 리전                                 |
| `access_key` | -    | 명시적 자격증명 (없으면 기본 체인 사용)  |
| `secret_key` | -    | 명시적 자격증명                          |
| `endpoint`   | -    | S3 호환 서비스 엔드포인트 (MinIO, R2 등) |
| `prefix`     | -    | 키 접두어                                |
| `path_style` | -    | 경로 방식 주소(`https://host/bucket/key`) 사용 여부. 생략하면 `endpoint` 가 있을 때 경로 방식 |

**MinIO 예시:**

```json
{
    "minio": {
        "driver": "s3",
        "bucket": "files",
        "region": "us-east-1",
        "endpoint": "http://localhost:9000",
        "access_key": "minioadmin",
        "secret_key": "minioadmin"
    }
}
```

### 3-3. Azure Blob Storage

```json
{
    "azure-main": {
        "driver": "azure",
        "container": "my-container",
        "connection_string": "${AZURE_STORAGE_CONNECTION_STRING}",
        "prefix": "files"
    }
}
```

| 옵션                | 필수 | 설명                                                   |
| ------------------- | ---- | ------------------------------------------------------ |
| `driver`            | ✅   | `"azure"`                                              |
| `container`         | ✅   | Blob 컨테이너 이름                                     |
| `connection_string` | -    | 연결 문자열 (이것 또는 `account_name` + `account_key`) |
| `account_name`      | -    | 스토리지 계정 이름 (Shared Key 인증)                   |
| `account_key`       | -    | 스토리지 계정 키                                       |
| `prefix`            | -    | Blob 키 접두어                                         |

> 인증 우선순위: `connection_string` > `account_name` + `account_key`. 둘 다 없으면 설정 오류.

**Shared Key 예시:**

```json
{
    "azure-main": {
        "driver": "azure",
        "container": "files",
        "account_name": "${AZURE_STORAGE_ACCOUNT}",
        "account_key": "${AZURE_STORAGE_KEY}"
    }
}
```

**Azurite (로컬 개발) 예시:**

```json
{
    "azure-local": {
        "driver": "azure",
        "container": "devfiles",
        "connection_string": "DefaultEndpointsProtocol=http;AccountName=devstoreaccount1;AccountKey=${AZURITE_ACCOUNT_KEY};BlobEndpoint=http://127.0.0.1:10000/devstoreaccount1;"
    }
}
```

> Azure 드라이버는 `endpoint` 옵션을 읽지 않습니다. 커스텀 엔드포인트는 연결 문자열의 `BlobEndpoint=` 로 지정합니다(`account_name` + `account_key` 방식은 항상 `https://{account_name}.blob.core.windows.net/`).

### 3-4. Google Cloud Storage (GCS)

GCS 네이티브 JSON API를 사용합니다. SA 키 파일, 인라인 JSON, 또는 ADC(Application Default Credentials) 인증을 지원합니다.

```json
{
    "gcs-main": {
        "driver": "gcs",
        "bucket": "my-entity-files",
        "credentials_file": "./configs/keys/gcp-sa.json",
        "prefix": "entity-files"
    }
}
```

| 옵션               | 필수 | 설명                                |
| ------------------ | ---- | ----------------------------------- |
| `driver`           | ✅   | `"gcs"`                             |
| `bucket`           | ✅   | GCS 버킷 이름                       |
| `credentials_file` | -    | Service Account JSON 키 파일 경로   |
| `credentials_json` | -    | SA JSON 인라인 (환경변수 치환 가능) |
| `prefix`           | -    | 오브젝트 키 접두어                  |

> 인증 우선순위: `credentials_file` > `credentials_json` > ADC 자동 탐색.
> GKE/Cloud Run에서는 Workload Identity로 자동 인증되므로 credentials 설정이 불필요합니다.

**GKE/Cloud Run 예시 (ADC):**

```json
{
    "gcs-main": {
        "driver": "gcs",
        "bucket": "my-entity-files",
        "prefix": "entity-files"
    }
}
```

**인라인 JSON 예시:**

```json
{
    "gcs-main": {
        "driver": "gcs",
        "bucket": "my-entity-files",
        "credentials_json": "${GCP_SA_JSON}"
    }
}
```

### 3-5. SFTP

SSH를 통한 원격 파일시스템 접근으로, NAS나 온프레미스 서버와 연동할 때 사용합니다.

```json
{
    "sftp-nas": {
        "driver": "sftp",
        "host": "nas.company.com",
        "port": 22,
        "user": "backup",
        "private_key_file": "./configs/keys/backup_rsa",
        "root": "/volume1/entity-files"
    }
}
```

| 옵션               | 필수 | 설명                                         |
| ------------------ | ---- | -------------------------------------------- |
| `driver`           | ✅   | `"sftp"`                                     |
| `host`             | ✅   | SSH 호스트                                   |
| `port`             | -    | SSH 포트 (기본값: 22)                        |
| `user`             | ✅   | SSH 사용자                                   |
| `password`         | -    | 비밀번호 인증 (이것 또는 `private_key_file`) |
| `private_key_file` | -    | SSH 키 파일 경로                             |
| `private_key`      | -    | 키 파일 대신 넣는 개인 키 본문(PEM)          |
| `host_key`         | -    | 믿을 서버 키 지문(`SHA256:…`). 비면 서버 키를 검사하지 않음 |
| `root`             | ✅   | 원격 파일 저장 루트 경로                     |

> 인증: `private_key_file` · `private_key` · `password` 중 하나 이상 필요. 여러 개를 설정하면 키 → 비밀번호 순으로 시도합니다.
> 연결이 끊어지면 자동으로 재연결합니다.

**비밀번호 인증 예시:**

```json
{
    "sftp-nas": {
        "driver": "sftp",
        "host": "nas.company.com",
        "user": "backup",
        "password": "${SFTP_PASSWORD}",
        "root": "/volume1/entity-files"
    }
}
```

### 3-6. Swift (OpenStack Object Storage)

OpenStack Swift API를 사용하는 스토리지 서비스와 연동합니다. KT Cloud Storage 등 OpenStack 기반 서비스를 지원합니다.

```json
{
    "swift-kt": {
        "driver": "swift",
        "auth_url": "https://ssproxy.ucloudbiz.olleh.com/identity/v3",
        "container": "my-files",
        "user": "${KT_USER}",
        "password": "${KT_PASSWORD}",
        "tenant_name": "${KT_TENANT}",
        "domain_name": "Default",
        "region": "kr1"
    }
}
```

| 옵션          | 필수 | 설명                                            |
| ------------- | ---- | ----------------------------------------------- |
| `driver`      | ✅   | `"swift"`                                       |
| `auth_url`    | ✅   | Keystone 인증 엔드포인트 (v2/v3)                |
| `container`   | ✅   | Swift 컨테이너 이름                             |
| `user`        | ✅   | 인증 사용자명                                   |
| `password`    | ✅   | 인증 비밀번호                                   |
| `tenant_name` | -    | 프로젝트/테넌트 이름                            |
| `tenant_id`   | -    | 프로젝트/테넌트 ID (테넌트 이름 대신 사용 가능) |
| `domain_name` | -    | Keystone v3 도메인 (기본: `"Default"`)          |
| `region`      | -    | 서비스 리전                                     |
| `prefix`      | -    | 오브젝트 키 접두어                              |

> Keystone v3에서 `domain_name`이 비어있으면 자동으로 `"Default"`가 사용됩니다 (`tenant_name` 또는 `tenant_id`가 설정된 경우).

**OpenStack DevStack 예시:**

```json
{
    "swift-dev": {
        "driver": "swift",
        "auth_url": "http://devstack.local:5000/v3",
        "container": "files",
        "user": "admin",
        "password": "secret",
        "tenant_name": "admin",
        "domain_name": "Default"
    }
}
```

### 3-7. S3 호환 서비스

S3 드라이버의 `endpoint` 필드를 설정하면 다양한 S3 호환 서비스를 **코드 변경 없이** 사용할 수 있습니다:

| 서비스                  | endpoint                                                     | region              | 비고             |
| ----------------------- | ------------------------------------------------------------ | ------------------- | ---------------- |
| **AWS S3**              | _(생략 — 자동)_                                              | `ap-northeast-2` 등 | 기본             |
| **Cloudflare R2**       | `https://{account_id}.r2.cloudflarestorage.com`              | `auto`              | 이그레스 무료    |
| **Backblaze B2**        | `https://s3.{region}.backblazeb2.com`                        | `us-west-004` 등    | S3 대비 1/4 가격 |
| **Wasabi**              | `https://s3.{region}.wasabisys.com`                          | `ap-northeast-2` 등 | Hot storage 전문 |
| **DigitalOcean Spaces** | `https://{region}.digitaloceanspaces.com`                    | `sgp1`, `nyc3` 등   | CDN 통합         |
| **Linode (Akamai)**     | `https://{region}.linodeobjects.com`                         | `ap-south-1` 등     | Akamai CDN       |
| **Vultr**               | `https://{region}.vultrobjects.com`                          | `ewr1` 등           |                  |
| **MinIO**               | `http://{host}:9000`                                         | `us-east-1`         | 자체 호스팅      |
| **Naver Cloud**         | `https://kr.object.ncloudstorage.com`                        | `kr-standard`       | 한국 시장        |
| **Oracle Cloud**        | `https://{ns}.compat.objectstorage.{region}.oraclecloud.com` | `ap-seoul-1` 등     |                  |
| **IDrive e2**           | `https://{region}.idrivee2.com`                              | `e2-1` 등           | 저가             |
| **Ceph RadosGW**        | `http://{host}:{port}`                                       | 설정에 따라         | 자체 호스팅      |
| **SeaweedFS**           | `http://{host}:8333`                                         | `us-east-1`         | 자체 호스팅      |

**Cloudflare R2 예시:**

```json
{
    "r2-storage": {
        "driver": "s3",
        "bucket": "my-files",
        "region": "auto",
        "endpoint": "https://${CF_ACCOUNT_ID}.r2.cloudflarestorage.com",
        "access_key": "${R2_ACCESS_KEY}",
        "secret_key": "${R2_SECRET_KEY}"
    }
}
```

**Backblaze B2 예시:**

```json
{
    "b2-storage": {
        "driver": "s3",
        "bucket": "my-files",
        "region": "us-west-004",
        "endpoint": "https://s3.us-west-004.backblazeb2.com",
        "access_key": "${B2_KEY_ID}",
        "secret_key": "${B2_APP_KEY}"
    }
}
```

**Naver Cloud Object Storage 예시:**

```json
{
    "ncloud-storage": {
        "driver": "s3",
        "bucket": "my-files",
        "region": "kr-standard",
        "endpoint": "https://kr.object.ncloudstorage.com",
        "access_key": "${NCLOUD_ACCESS_KEY}",
        "secret_key": "${NCLOUD_SECRET_KEY}"
    }
}
```

---

## 4) 파일 API

스토리지 관점에서 파일 API는 다음만 기억하면 됩니다.

- `POST /v1/files/...` 는 모두 인증이 필요합니다 (`Authorization: Bearer <TOKEN>` 또는 서명된 API 키).
- `GET` · `HEAD /v1/files/:uuid`(바로 보기)는 공개 파일(`is_public`)이면 인증 없이, 비공개 파일은 임시 토큰(`?token=`, `POST /v1/files/token/:uuid` 로 발급) 또는 인증으로 엽니다.
- RBAC 권한은 `files:*` 또는 세부 권한(`files:upload`, `files:download`, `files:delete`, `files:list`)이 필요합니다. 메타 조회와 임시 토큰 발급은 `files:download` 로 판정합니다. 파일 삭제(`POST /v1/files/:entity/delete/:uuid`)는 `files:delete` 입니다.
- **사용자 토큰(JWT)은 자기 라이선스의 파일만 다룹니다.** 다른 라이선스의 파일을 download · delete · meta · token · attach · replace · 비공개 `GET /v1/files/:uuid` 로 다루면 404 이고, list 에는 나오지 않습니다. 서명된 API 키(앱 서버)의 요청과 공개 파일 · 임시 토큰 링크, 라이선스가 적히지 않은 파일은 그대로입니다.

| 메서드 · 경로                              | 용도                                       |
| ------------------------------------------ | ------------------------------------------ |
| `GET` · `HEAD /v1/files/:uuid`             | 바로 보기 / 존재 확인                      |
| `POST /v1/files/token/:uuid`               | 임시 파일 토큰 발급                        |
| `POST /v1/files/usage`                     | 라이선스 사용량 · 한도                     |
| `POST /v1/files/:entity/upload`            | 업로드 (multipart/form-data)               |
| `POST /v1/files/:entity/replace/:uuid`     | 기존 파일을 새 파일로 교체                 |
| `POST /v1/files/:entity/attach/:uuid`      | pending 파일을 행에 붙여 active 로         |
| `POST /v1/files/:entity/download/:uuid`    | 내려받기                                   |
| `POST /v1/files/:entity/delete/:uuid`      | 삭제                                       |
| `POST /v1/files/:entity/list`              | 목록                                       |
| `POST /v1/files/:entity/meta/:uuid`        | 메타 조회                                  |
| `/v1/files/:entity/upload/session…` · `upload/migrate/:uuid` | 큰 파일 나눠 올리기 · 저장소 옮기기 (등록 저장소 · API 키 전용) |

엔드포인트 목록, 요청/응답 예시, 파라미터, 처리 순서는 아래 문서를 단일 기준으로 확인하세요.

- [파일 라우트](../api-routes/files-routes.md)

---

## 5) file/file[] 엔티티 타입

### 5-1. 엔티티에서 파일 필드 선언

엔티티 JSON의 `fields` 에서 타입으로 `"file"` 또는 `"file[]"`을 사용합니다(인덱스 필드 · 데이터 필드 모두 가능):

```json
{
    "name": "employee",
    "fields": {
        "profile_photo": {
            "index": true,
            "type": "file",
            "comment": "프로필 사진"
        },
        "attachments": {
            "type": "file[]",
            "comment": "첨부파일"
        }
    }
}
```

### 5-2. DB 저장 방식

| 타입     | 인덱스 필드일 때 SQL 컬럼 | 저장 값               | 예시           |
| -------- | ----------------- | --------------------- | -------------- |
| `file`   | `BIGINT UNSIGNED` (MySQL) / `BIGINT` (PgSQL/MSSQL) / `INTEGER` (SQLite) | file_meta seq 단일 값 | `42`           |
| `file[]` | `TEXT`            | JSON 배열             | `[42, 43, 44]` |

데이터 필드로 선언하면 컬럼 없이 data blob 안에 같은 값으로 저장됩니다.

### 5-3. 자동 확장

단건 조회(`/:entity/:seq`) · `find` · `list` 응답에서 `FileExpander`가 file_meta seq를 메타 정보 객체로 자동 변환합니다(`file[]` 에서 file_meta 에 없는 seq 는 빠집니다):

**DB 저장 값:**

```json
{ "profile_photo": 42, "attachments": "[42, 43]" }
```

**API 응답 (자동 확장 후):**

```json
{
    "profile_photo": {
        "seq": 42,
        "uuid": "a1b2c3d4-...",
        "original_name": "photo.jpg",
        "mime_type": "image/jpeg",
        "size": 1048576,
        "status": "active"
    },
    "attachments": [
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
    ]
}
```

### 5-4. 확장 비활성화

성능이 중요한 경우 쿼리 파라미터로 비활성화할 수 있습니다:

```
GET  /v1/entity/employee/42?expand_files=false
POST /v1/entity/employee/list?expand_files=false
```

값은 `false` 또는 `0` 입니다.

이 경우 file_meta seq 값이 그대로 반환됩니다.

---

## 6) 썸네일

### 6-1. 설정

```json
{
    "thumbnail": {
        "enabled": true,
        "auto_orient": true,
        "sizes": {
            "sm": { "width": 160, "height": 160 },
            "md": { "width": 480, "height": 480 },
            "lg": { "width": 1024, "height": 1024 }
        },
        "quality": 85,
        "webp_sizes": ["sm", "md"]
    }
}
```

| 옵션          | 기본값  | 설명                                                                      |
| ------------- | ------- | ------------------------------------------------------------------------- |
| `enabled`     | `false` | 썸네일 생성 여부 (`sizes` 가 비어 있으면 만들지 않음)                     |
| `auto_orient` | `false` | 올릴 때 EXIF 방향대로 그림을 돌려 저장                                    |
| `sizes`       | (없음)  | 이름 → `{ "width", "height" }`. 비율을 지키며 이 크기 안으로 줄임(확대하지 않음) |
| `quality`     | 85      | 인코딩 품질 (0 이하이면 85)                                               |
| `webp_sizes`  | (없음)  | 여기에 적은 크기의 썸네일은 원본 포맷 대신 손실 webp 로 저장(전송량 절감) |

### 6-2. 큰 그림 · 동시 처리 제한

- **1억 화소(가로 × 세로)를 넘는 그림은 방향 보정과 썸네일을 건너뜁니다.** 그림을 풀지 않고 머리만 읽어 판단하며, 원본은 그대로 저장되고 업로드는 성공합니다(경고 로그). 썸네일을 요청하면 원본이 나갑니다.
- 그림을 풀어 처리하는 작업은 **한 번에 2장까지**입니다(프로세스마다). 나머지는 줄을 섭니다.
- webp 원본은 방향 보정을 하지 않고 그대로 둡니다(썸네일은 만듭니다).
- 실제 처리는 [이미지 · PDF 워커](#12-이미지--pdf-워커)가 맡습니다. 썸네일 파일을 저장소에 쓰는 것은 서버입니다.

### 6-3. 저장 위치

썸네일은 원본과 동일한 디렉터리에 `{uuid}_{size}.{확장자}` 형식으로 저장됩니다(원본 포맷을 따르고, `webp_sizes` 의 크기는 `.webp`):

```
/data/files/1/2026/02/27/Employee/a1b2c3d4.jpg       ← 원본
/data/files/1/2026/02/27/Employee/a1b2c3d4_sm.jpg     ← 150px
/data/files/1/2026/02/27/Employee/a1b2c3d4_md.jpg     ← 480px
/data/files/1/2026/02/27/Employee/a1b2c3d4_lg.jpg     ← 1024px
```

### 6-4. 썸네일 다운로드

```
POST /v1/files/:entity/download/:uuid?thumb=sm
GET  /v1/files/:uuid?thumb=sm
```

해당 크기의 썸네일이 없으면 원본을 반환합니다.

---

## 7) 쿼터 (용량 제한)

### 7-1. 설정

한도는 두 단계로 정한다. **라이선스별 한도가 우선**이고, 없으면 `storage.json` 의 기본값, 둘 다 0 이면 무제한이다.

| 위치                                | 키                 | 기본값 | 설명                                                        |
| ----------------------------------- | ------------------ | ------ | ----------------------------------------------------------- |
| `license` 엔티티 (라이선스별)       | `storage_limit_gb` | `0`    | 이 라이선스의 한도 (GB, 소수 허용). 0 = 미설정(기본값 적용) |
| `configs/storage.json` `quota`      | `default_limit_gb` | `0`    | 라이선스 한도가 없을 때 쓰는 기본 한도 (GB). 0 = 무제한     |
| `configs/storage.json` `quota`      | `threshold_percent`| `80`   | 경고 알림 임계값 (%). 0 이하이면 80                         |
| `configs/storage.json` `quota`      | `notify`           | (없음) | 경고/초과 알림 채널 (`log`, `smtp`). 비우면 알림 없음 (예시 설정은 `["log", "smtp"]`) |

```json
{
    "quota": {
        "default_limit_gb": 10,
        "threshold_percent": 80,
        "notify": ["log", "smtp"]
    }
}
```

라이선스별 한도는 `license` 레코드의 `storage_limit_gb` 를 수정하면 된다(예: `submit license {seq, storage_limit_gb: 5}`).
`license` 엔티티는 `cache.ttl_seconds` 캐시를 타므로 변경은 최대 그 시간 뒤에 업로드 검사에 반영된다.

### 7-2. 사용량 집계 — `storage_usage` 엔티티

라이선스별 사용량은 매번 합산하지 않고 **`storage_usage` 시스템 엔티티(`entities/System/Storage/storage_usage.json`)에 카운터로 유지**한다.

- `file_meta` 행이 **INSERT** 되면(업로드·교체) `used_bytes += size`, `file_count += 1`
- `file_meta` 행이 **HARD DELETE** 되면(삭제·교체된 원본·GC 정리) `used_bytes -= size`, `file_count -= 1`
- 증감은 엔티티 서비스의 Submit/Delete 안에서 SQL 상대 갱신(`used_bytes = used_bytes + delta`)으로 일어나므로 API·GC·CLI 어느 경로든 즉시 반영되고 동시 업로드에도 정확하다.
- 집계 대상은 **원본 파일 바이트**(`file_meta.size`)이며 썸네일(sm/md/lg/webp) 파생본은 포함하지 않는다. `pending`/`orphan` 상태 파일도 디스크를 차지하므로 포함한다.
- 카운터 행이 없는 라이선스(신규·배포 직후)는 첫 조회/업로드 때 `file_meta` 합계로 자동 시딩된다. 서버 부팅 시 카운터가 하나도 없으면 전량을 1회 시딩한다.

카운터 재대조(드리프트 교정 — `relicense`·백업 복원처럼 서비스 계층을 거치지 않은 변경 뒤):

```bash
entity-cli storage-usage                    # 라이선스별 사용량/한도 조회
entity-cli storage-usage --recalc           # file_meta SUM(size)/COUNT(*) 로 전량 재집계 (drift 표시)
entity-cli storage-usage --recalc --license=5
```

### 7-2-1. 사용량 조회 API

```
POST /v1/files/usage                # 인증 컨텍스트(JWT/HMAC)의 라이선스 (POST 전용 — GET 은 무인증 뷰 경로라 제공하지 않음)
POST /v1/files/usage?license_seq=5  # apiKey 인증(AS 프록시)에서 라이선스 명시
```

```json
{
    "ok": true,
    "data": {
        "license_seq": 5,
        "used_bytes": 31187052,
        "used_human": "29.74 MB",
        "file_count": 465,
        "license_limit_gb": 0,
        "limit_bytes": 0,
        "unlimited": true,
        "remaining_bytes": -1,
        "percent": 0,
        "exceeded": false,
        "recalc_time": "2026-08-28 18:40:12"
    }
}
```

한도가 있으면 `limit_human`, `remaining_bytes`, `percent`, `exceeded` 가 채워진다.

### 7-2-2. 업로드 검사

- 업로드/교체 시 적용 한도(라이선스 → 기본값)가 0 보다 크면 `storage_usage` 카운터 + 새 파일 크기로 초과 여부를 확인한다(교체는 기존 파일 크기를 뺀 뒤 비교).
- 등록 저장소(`storage_backend` 지정)에 올리는 파일은 이 서버의 디스크가 아니므로 쿼터를 검사하지 않는다.
- 사용량을 읽지 못하면 경고 로그만 남기고 업로드를 진행한다.
- 초과 시 **HTTP 413** 응답:

```json
{
    "ok": false,
    "message": "Storage quota exceeded: used 8.50 GB + upload 2.00 GB exceeds limit 10.00 GB (100.0% used)"
}
```

### 7-3. 알림 채널

| 채널      | 설명                                       |
| --------- | ------------------------------------------ |
| `log`     | 서버 로그에 경고 출력                      |
| `smtp`    | 이메일 알림 (`configs/smtp.json` 활성 시)  |
| `webhook` | **미구현** — 지정해도 로그만 남습니다      |

### 7-4. 개별 파일 용량 제한 (max_file_size_mb)

쿼터와 별도로 개별 파일의 최대 크기를 제한할 수 있습니다:

```json
{
    "max_file_size_mb": 50
}
```

| 옵션               | 기본값 | 설명                                 |
| ------------------ | ------ | ------------------------------------ |
| `max_file_size_mb` | `0`    | 개별 파일 최대 크기 (MB). 0 = 무제한 (예시 설정 파일은 20) |

초과 시 **HTTP 413** 응답:

```json
{
    "ok": false,
    "message": "File size 75.00 MB exceeds limit 50 MB"
}
```

### 7-5. 중복 파일 감지 (dedup)

업로드 시 `?dedup=true`(또는 `1`, 폼 값 `dedup` 도 가능)를 추가하면 동일한 `content_hash`를 가진 `active` 상태의 기존 파일이 있을 때 새로 저장하지 않고 기존 레코드를 반환합니다(등록 저장소에 올릴 때는 중복을 찾지 않습니다):

```bash
curl -X POST "http://localhost:47200/v1/files/MyEntity/upload?dedup=true" \
  -H "Authorization: Bearer <TOKEN>" \
  -F "file=@photo.jpg"
```

중복 발견 시 응답에 `"dedup": true` 플래그가 포함됩니다:

```json
{
    "ok": true,
    "seq": 42,
    "uuid": "a1b2c3d4-...",
    "dedup": true,
    "data": { ... }
}
```

---

## 8) 백업

파일 백업 설정은 `backup.json`에서 관리합니다. `storage.json`에서는 백업 관련 설정을 하지 않습니다.

> 백업 운영 절차와 정책은 [백업](backup-guide.md)를 참조하세요.

### 8-1. backup.json 파일 백업 설정

```json
{
    "enabled": true,
    "storage": "s3-backup",
    "prefix": "backups",
    "files": {
        "enabled": true
    }
}
```

| 옵션            | 기본값  | 설명                                                            |
| --------------- | ------- | --------------------------------------------------------------- |
| `storage`       | (필수)  | 백업 대상 저장소 이름 (`storage.json` 의 `storages` 키)         |
| `prefix`        | `""`    | DB 백업 세션을 두는 경로 접두어 (파일 복제는 원본 경로 그대로)  |
| `files.enabled` | `false` | 파일 백업 활성화                                                |

> `backup.json`은 파일 백업 외에 DB 백업(엔티티 정의 + 데이터)도 함께 관리합니다. 전체 설정과 알려진 제한은 [백업 및 복원 가이드](backup-guide.md)를 보세요.

### 8-2. 파일 상태 흐름

```
업로드 시:
  backup_status = "none" (파일 백업 꺼짐) · "pending" (켜짐) · "skipped" (등록 저장소에 올린 파일)

백업 워커 (60초마다 pending 50건):
  pending → synced  (복사 + 존재 확인 성공)
  pending → failed  (실패, backup_retries + 1)
  pending → skipped (backup_retries 가 3 에 이름)
```

> 워커는 `pending` 만 찾습니다 — `failed` 가 된 파일은 `backup_status` 를 `pending` 으로 되돌려야 다시 복제합니다.

### 8-3. 모니터링

`file_backup_log` 엔티티에 백업 작업 로그가 기록됩니다:

| 필드            | 설명                  |
| --------------- | --------------------- |
| `source_key`    | 원본 스토리지 키      |
| `target_key`    | 백업 스토리지 키      |
| `status`        | `completed`, `failed`, `skipped` |
| `file_count`    | 처리 파일 수          |
| `total_bytes`   | 총 바이트             |
| `error_count`   | 에러 수               |
| `error_message` | 에러 메시지 (실패 시) |

---

## 9) GC (고아 파일 정리)

### 9-1. 고아 파일이란?

업로드 후 엔티티에 연결되지 않은 파일입니다. 예:

- 파일을 업로드했지만 폼 제출을 취소한 경우
- `entity_seq`가 비어있는 상태로 `orphan_threshold_hours`가 경과한 경우

### 9-2. 설정

```json
{
    "gc": {
        "enabled": true,
        "orphan_threshold_hours": 720,
        "cron": "0 3 * * *"
    }
}
```

| 옵션                           | 기본값  | 설명                                                                 |
| ------------------------------ | ------- | -------------------------------------------------------------------- |
| `enabled`                      | `false` | GC 활성화                                                            |
| `orphan_threshold_hours`       | `720`   | 고아 판정 기준 시간. 0 이하이면 720(30일)                            |
| `cron`                         | (1시간) | 실행 주기. 5칸 cron 식(`"0 3 * * *"`) 또는 Go 기간(`"1h"`)           |
| `reconcile_max_delete_ratio`   | `0.05`  | 한 주기에 지울 수 있는 파일의 최대 비율(0~1). 넘으면 그 주기의 삭제를 전부 거부 |
| `reconcile_max_delete_per_run` | `500`   | 한 주기에 지울 수 있는 파일의 절대 상한. 넘으면 삭제를 전부 거부     |

### 9-3. 동작

1. `status=pending` + 생성 시간이 `orphan_threshold_hours` 를 넘은 레코드를 찾습니다.
2. **바로 지우지 않습니다.** 고아 후보 대장(`file_orphan_candidate` 엔티티)에 적어 두고, 유예 기간이 지난 뒤의 주기에도 여전히 `pending` 인 것만 지웁니다(두 번 확인 + 유예). 그 사이에 행에 붙으면(active) 지워지지 않습니다.
3. 지울 때: 스토리지의 원본 파일 → 딸린 썸네일 → 백업 스토리지의 사본(`backup.json` 파일 백업 활성 시) → `file_meta` 레코드 물리 삭제(hard delete).
4. 한 주기에 지울 양이 `reconcile_max_delete_ratio` · `reconcile_max_delete_per_run` 을 넘으면 `file_meta` 가 비정상 상태라고 보고 그 주기의 삭제를 전부 거부합니다.

- `file_orphan_candidate` 엔티티가 없으면 GC 는 지우지 않고 보고(로그)만 합니다.
- 대기 서버(`SERVER_ROLE=standby`)에서는 GC 가 돌지 않습니다.

---

## 10) 보안

### 10-1. 메타데이터 암호화

`file_meta` 시스템 엔티티는 `data_encryption: true`가 기본값입니다.

암호화되는 필드:

- `original_name` — 원본 파일명
- `storage_key` — 스토리지 상대 경로
- `storage_path` — 전체 경로
- `entity_name` — 첨부 대상 엔티티 이름
- `entity_seq` — 첨부 대상 레코드 seq
- `field_name` — 첨부 필드 이름
- `mime_type` — MIME 타입
- `content_hash` — SHA-256 해시
- `backup_retries` — 백업 재시도 횟수

암호화 방식: XChaCha20-Poly1305. 암호화 키는 `license_scope` 설정에 따라 결정됩니다:

- `license_scope: false` → `ENCRYPTION_KEY` 환경변수 (마스터 키)
- `license_scope: true` (기본값) + `license_seq` 존재 → 해당 라이선스의 `secret_key` (per-license 키)

> 상세 키 결정 규칙은 [시스템 엔티티 — 암호화 키 결정 규칙](../data/system-entities.md#11-암호화-키-결정-규칙)을 참조하세요.

> 인덱스 필드(`uuid`, `size`, `status`, `backup_status`)는 검색을 위해 평문으로 저장됩니다.

### 10-2. 인증 및 권한

- `POST /v1/files/...` 는 인증 필수(JWT 또는 서명된 API 키). `GET` · `HEAD /v1/files/:uuid` 는 공개 파일이거나 임시 토큰이 있으면 인증 없이 열립니다
- 사용자 토큰(JWT)은 자기 라이선스의 파일만 다룹니다 — 다른 라이선스의 파일은 404 ([4절](#4-파일-api))
- RBAC 권한으로 세분화된 접근 제어:

| 권한             | 설명           |
| ---------------- | -------------- |
| `files:upload`   | 파일 업로드 · 교체 · 첨부 |
| `files:download` | 파일 다운로드 · 메타 조회 · 임시 토큰 발급 |
| `files:delete`   | 파일 삭제      |
| `files:list`     | 파일 목록 조회 |
| `files:*`        | 모든 파일 권한 |

### 10-3. 스토리지 키 보안

파일은 UUID 기반 경로에 저장되므로 원본 파일명이 스토리지에 노출되지 않습니다:

```
원본: 중요문서_2026.pdf
저장: /data/files/1/2026/02/27/Contract/a1b2c3d4-e5f6-7890-abcd-ef1234567890.pdf
```

### 10-4. 파일 응답 헤더

파일 본문을 내려 줄 때(바로 보기 · 내려받기) 서버가 붙이는 헤더입니다. 저장된 `Content-Type` 은 올린 사람이 정한 값이라 그대로 믿지 않습니다.

| 헤더                      | 값                                                                                             |
| ------------------------- | ---------------------------------------------------------------------------------------------- |
| `Content-Disposition`     | 바로 보기(`GET /v1/files/:uuid`, `?download` 없음)이고 **안전한 형식**일 때만 `inline`. 그 밖에는 `attachment` |
| `X-Content-Type-Options`  | `nosniff` (항상)                                                                               |
| `Content-Security-Policy` | PDF 가 아니면 `sandbox; default-src 'none'; …` — 스크립트 · 양식 제출을 막음                   |
| `Cache-Control`           | 공개 파일(`is_public`)은 `public, max-age=31536000, immutable`, **비공개 파일은 `private, …`** |

- **inline 으로 열리는 안전한 형식**: `image/png` · `jpeg` · `gif` · `webp` · `avif` · `bmp` · 아이콘 · `heic` · `heif`, `application/pdf`, `text/plain`, `audio/*`, `video/*`.
- `text/html` · SVG · 그 밖의 형식은 요청이 바로 보기여도 **내려받기(attachment)** 가 됩니다. `<img>` · `<video>` 태그로 쓰는 데는 영향이 없습니다.
- 비공개 파일에 `private` 을 붙이는 것은 앞단 프록시 · CDN 이 인증 없이 다시 내주지 않게 하려는 것입니다.

---

## 11) 운영 참고사항

### 11-1. 경로 구조

```
{root}/
├── {license_seq}/
│   └── {YYYY}/
│       └── {MM}/
│           └── {DD}/
│               └── {entity_name}/
│                   ├── {uuid}.{ext}           ← 원본
│                   ├── {uuid}_sm.jpg          ← 썸네일 150px
│                   ├── {uuid}_md.jpg          ← 썸네일 480px
│                   └── {uuid}_lg.jpg          ← 썸네일 1024px
└── global/                                    ← license_scope: false 엔티티
    └── ... (동일 구조)
```

### 11-2. 디스크 용량 모니터링

쿼터와 별개로 디스크 용량을 주기적으로 확인하세요:

```bash
# 전체 사용량
du -sh /data/files/

# 라이선스별 사용량
du -sh /data/files/*/
```

### 11-3. 백엔드 전환

1. 새 백엔드를 `storage.json`의 `storages`에 추가
2. 기존 파일을 새 백엔드로 마이그레이션 (수동 또는 `rsync` / `aws s3 sync`)
3. `default`를 변경
4. 서버 재시작

> ⚠️ 기존 `file_meta` 레코드의 `storage_path`는 자동 갱신되지 않습니다. 백엔드 전환 시 경로 호환성을 확인하세요.

### 11-4. 문제 해결

| 증상            | 원인                    | 해결                                                         |
| --------------- | ----------------------- | ------------------------------------------------------------ |
| 업로드 시 413   | 쿼터 또는 파일크기 초과 | `license.storage_limit_gb`·`quota.default_limit_gb`·`max_file_size_mb` 확인, `entity-cli storage-usage` 로 사용량 확인 |
| 다운로드 시 404 | 파일 미존재             | `file_meta` 상태 확인, 스토리지 경로 확인                    |
| 다운로드 시 404 (사용자 토큰) | 다른 라이선스의 파일 | 사용자 토큰은 자기 라이선스의 파일만 받습니다([4절](#4-파일-api)) |
| 썸네일 없음 · 그림이 안 돌아감 | 1억 화소 초과, 풀 수 없는 형식, `thumbnail.enabled`/`auto_orient` 꺼짐 | 서버 로그의 `image exceeds … pixels` 확인, 설정 확인 |
| 바로 보기가 내려받기로 됨 | inline 안전 형식이 아님 | [10-4](#10-4-파일-응답-헤더) 참고                  |
| PDF 변환 413 / 503 | 변환 상한 초과 / 변환 자리 없음 | [12-6](#12-6-pdf-변환-상한) 참고 — 쪽 범위를 좁히거나 dpi 를 낮추고, 503 은 잠시 뒤 다시 |
| 백업 skipped    | 재시도 초과 또는 등록 저장소 파일 | `file_backup_log` 에러 확인, `backup_retries` 를 0, `backup_status` 를 `pending` 으로 되돌려 재시도 |
| GC 미작동       | 설정 미활성, 대기 서버, 후보 대장 엔티티 없음 | `gc.enabled: true`, `SERVER_ROLE`, `file_orphan_candidate` 확인 |
| `media worker … falling back in-process` 경고 | 워커에 닿지 못함 | [12절](#12-이미지--pdf-워커) — 기능은 그대로 동작합니다 |

---

## 12) 이미지 · PDF 워커

그림을 풀어 돌리고 줄이는 일(방향 보정 · 썸네일)과 PDF → 그림 변환(`/v1/utils/pdf2png` · `pdf2jpg`)은 메모리를 많이 씁니다. 이 일을 API 서버 프로세스 밖의 **워커 프로세스**에 맡겨, 큰 그림 한 장이 서버를 죽이지 않게 합니다.

- 워커는 "바이트를 받아 바이트를 돌려주는" 일만 합니다. **설정 · DB · `.env` 를 읽지 않고**, 스토리지에도 쓰지 않습니다(저장은 서버가 합니다).
- 서버와 워커는 유닉스 소켓으로 이야기합니다(요청 하나에 연결 하나). 프로토콜 판이 맞지 않으면 서버는 그 워커를 쓰지 않습니다.
- **어느 방식이든 워커에 닿지 못하면(소켓 오류 · 판 불일치) 그 요청은 서버 안에서 처리합니다.** 워커가 없어도 기능은 그대로이고, 경고 로그가 1분에 한 번 남습니다.

### 12-1. 설정

`storage.json`:

```json
{
    "worker": {
        "mode": "child",
        "socket": "",
        "memory_limit_mb": 768
    }
}
```

| 옵션              | 기본값    | 설명                                                                 |
| ----------------- | --------- | -------------------------------------------------------------------- |
| `mode`            | `"child"` | `child` · `shared` · `inline` (아래). `off` · `none` 은 `inline` 과 같고, 그 밖의 값은 `child` 로 처리 |
| `socket`          | `""`      | `shared` 방식에서 공용 워커의 유닉스 소켓 경로                       |
| `memory_limit_mb` | `768`     | `child` 방식에서 자식 워커에 주는 메모리 목표치(`GOMEMLIMIT`, MiB). 0 이하이면 768 |

환경 변수 **`ENTITY_MEDIA_WORKER`** 에 `child` · `shared` · `inline` 을 주면 설정 파일의 `mode` 보다 우선합니다(시험 · 자식 프로세스를 띄울 수 없는 환경용).

| 방식     | 동작                                                             | 맞는 경우                               |
| -------- | ---------------------------------------------------------------- | --------------------------------------- |
| `child`  | 서버가 기동 때 자기 자신을 worker 모드 자식 프로세스로 띄움      | 기본. 따로 할 일 없음                   |
| `shared` | `socket` 의 공용 워커 하나를 여러 서버가 함께 씀                 | 한 기계에 ES 인스턴스가 여럿일 때       |
| `inline` | 서버 프로세스 안에서 처리 (워커 없음)                            | 자식 프로세스를 띄울 수 없는 환경 · 시험 |

### 12-2. `child` 방식 (기본)

- 서버가 뜰 때 같은 실행 파일을 `entity-server worker --socket=<경로>` 로 띄웁니다. 소켓은 임시 폴더에 **서버 프로세스 번호**로 만듭니다(`entity-server-media-<pid>.sock`) — 무중지 재기동으로 옛 서버와 새 서버가 잠깐 함께 떠 있어도 서로의 워커를 건드리지 않습니다.
- 워커가 죽으면 다시 띄웁니다(간격 1초부터 두 배씩 늘려 30초까지, 1분 넘게 살아 있었으면 다시 1초). 그 사이의 요청은 서버 안에서 처리합니다.
- 서버가 어떻게 죽든(강제 종료 포함) 자식이 남지 않습니다(`Pdeathsig`). 정상 종료 때는 워커를 내리고 소켓 파일을 지웁니다.
- `memory_limit_mb` 는 Go 런타임의 **목표치**(`GOMEMLIMIT`)입니다. 이 값에 가까워지면 GC 를 세게 돌릴 뿐 딱 끊는 한도가 아닙니다 — 실제 상한은 화소 상한(1억)과 동시 처리 2건이 만듭니다.
- 기동 로그: `media worker: child process (memory target 768MiB)`.

### 12-3. `shared` 방식 (공용 워커)

한 기계에서 ES 가 여러 개 돌면 `child` 방식은 워커 프로세스도 그만큼 뜹니다. 공용 워커 하나를 띄우고 각 ES 의 `storage.json` 을 이렇게 둡니다:

```json
{
    "worker": {
        "mode": "shared",
        "socket": "/run/entity-media-worker/worker.sock"
    }
}
```

- 서버가 뜰 때 공용 워커가 아직 없어도 서버는 뜹니다. 닿을 때부터 넘기고, 그 전에는 서버 안에서 처리합니다.
- `mode` 가 `shared` 인데 `socket` 이 비어 있으면 경고를 남기고 서버 안에서 처리합니다.
- 워커는 소켓 파일의 권한을 `0660` 으로 둡니다 — **소켓의 소유 계정과 그룹만** 붙을 수 있습니다. 계정이 다른 ES 들이 한 소켓을 쓰려면 그 계정들을 워커의 그룹에 넣고, 소켓이 놓이는 폴더도 그 그룹이 들어갈 수 있어야 합니다.
- 같은 소켓에 이미 살아 있는 워커가 있으면 두 번째 워커는 뜨지 않고 오류로 끝납니다. 죽은 워커가 남긴 소켓 파일은 치우고 뜹니다.

### 12-4. 워커 직접 실행

```bash
entity-server worker --socket=/run/entity-media-worker/worker.sock
```

- `--socket=<경로>` 는 필수입니다(`=` 로 붙여 씁니다 — `--socket <경로>` 처럼 띄어 쓰면 인식하지 못하고 사용법을 찍고 끝납니다). 설정 파일 · DB · `.env` 가 없어도 뜹니다.
- PDF 변환을 맡기려면 워커가 도는 환경(`PATH`)에 `pdftoppm` 과 `pdfinfo`(둘 다 poppler-utils)가 있어야 합니다. `pdftoppm` 이 없으면 변환이 실패하고, `pdfinfo` 가 없으면 쪽수를 세지 못해 "쪽수 × dpi²" 사전 검사만 건너뜁니다(60초 제한은 그대로).
- 기동 로그: `media worker listening on <경로> (protocol v1)`.

### 12-5. 공용 워커 systemd 유닛 예시

`/etc/systemd/system/entity-media-worker.service`:

```ini
[Unit]
Description=Entity Server media worker (image / PDF)
After=network.target

[Service]
Type=simple
# 워커 전용 계정. 이 워커를 쓰는 ES 실행 계정들을 entity-media 그룹에 넣는다
User=entity-media
Group=entity-media
# /run/entity-media-worker 를 만들고(재시작 때마다) 그룹만 들어가게 한다
RuntimeDirectory=entity-media-worker
RuntimeDirectoryMode=0750
# 소켓은 워커가 0660 으로 만든다 — 그룹 쓰기가 가려지지 않게
UMask=0007
ExecStart=/opt/entity-server/bin/entity-server worker --socket=/run/entity-media-worker/worker.sock
Restart=always
RestartSec=1

# 메모리: GOMEMLIMIT 은 목표치, MemoryMax 가 딱 끊는 한도다
Environment=GOMEMLIMIT=1024MiB
MemoryMax=1536M
MemorySwapMax=0

# 워커는 바이트만 다룬다 — 파일 · 네트워크가 필요 없다
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
PrivateNetwork=true

[Install]
WantedBy=multi-user.target
```

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin entity-media
sudo usermod -aG entity-media <ES 실행 계정>     # ES 마다
sudo systemctl daemon-reload
sudo systemctl enable --now entity-media-worker
# 그룹을 새로 넣은 ES 는 재시작해야 그룹이 적용된다
```

- 경로(`/opt/entity-server/bin/entity-server`)와 계정 이름은 설치에 맞게 바꿉니다. 워커와 서버는 **같은 판의 실행 파일**이어야 합니다(프로토콜 판이 다르면 서버가 워커를 쓰지 않고 안에서 처리합니다).
- `MemoryMax` 에 걸려 워커가 죽어도 그 요청은 서버 안에서 처리되고, systemd 가 워커를 다시 띄웁니다.
- `ProtectHome` · `PrivateTmp` 는 워커가 임시 폴더에 PDF 변환 결과를 쓰는 것을 막지 않습니다(전용 임시 폴더를 받습니다).

### 12-6. PDF 변환 상한

`/v1/utils/pdf2png` · `pdf2jpg`(올린 PDF 또는 `/:fileSeq` 의 저장된 PDF)에 걸리는 제한입니다. 변환은 `pdftoppm`, 쪽수 확인은 `pdfinfo`(둘 다 poppler-utils)를 부릅니다.

| 제한                     | 값                                                                  | 넘으면 |
| ------------------------ | ------------------------------------------------------------------- | ------ |
| 한 요청의 "쪽수 × dpi²"  | 300dpi 로 60쪽 · 600dpi 로 15쪽 · 1200dpi 로 3쪽에 해당하는 양      | 413    |
| `pdftoppm` 한 번의 시간  | 60초                                                                | 413    |
| 올리는 PDF 의 크기       | 100MB                                                               | 413    |
| 동시 변환                | 2건 (프로세스마다). 자리가 20초 안에 나지 않으면                    | 503    |

- `dpi` 기본값은 300(범위 72 ~ 1200)입니다. 기본 해상도로 쪽 범위 없이 61쪽 이상의 PDF 를 변환하면 413 입니다 — `page` 또는 `first_page` · `last_page` 로 범위를 나눠 부르거나 `dpi` 를 낮춥니다.
- PDF 가 아닌 파일 · 빈 파일은 400 입니다.
- 사용자 토큰(JWT)으로 `/:fileSeq` 를 부를 때 그 파일이 다른 라이선스의 것이면 404 입니다.

---

## 부록: 전체 설정 예시

로컬 + S3 백업 + Azure + GCS + SFTP 구성의 프로덕션 설정 예시:

```json
{
    "enabled": true,
    "default": "local",
    "max_file_size_mb": 100,

    "storages": {
        "local": {
            "driver": "local",
            "root": "/data/files"
        },
        "s3-backup": {
            "driver": "s3",
            "bucket": "mycompany-backup",
            "region": "ap-northeast-2",
            "access_key": "${AWS_ACCESS_KEY_ID}",
            "secret_key": "${AWS_SECRET_ACCESS_KEY}",
            "prefix": "entity-files"
        },
        "s3-r2": {
            "driver": "s3",
            "bucket": "cdn-files",
            "region": "auto",
            "endpoint": "https://${CF_ACCOUNT_ID}.r2.cloudflarestorage.com",
            "access_key": "${R2_ACCESS_KEY}",
            "secret_key": "${R2_SECRET_KEY}"
        },
        "azure-archive": {
            "driver": "azure",
            "container": "archive",
            "connection_string": "${AZURE_STORAGE_CONNECTION_STRING}"
        },
        "gcs-main": {
            "driver": "gcs",
            "bucket": "mycompany-files",
            "credentials_file": "./configs/keys/gcp-sa.json",
            "prefix": "entity-files"
        },
        "sftp-nas": {
            "driver": "sftp",
            "host": "nas.internal.company.com",
            "port": 22,
            "user": "backup",
            "private_key_file": "./configs/keys/backup_rsa",
            "root": "/volume1/entity-backups"
        },
        "swift-kt": {
            "driver": "swift",
            "auth_url": "https://ssproxy.ucloudbiz.olleh.com/identity/v3",
            "container": "entity-files",
            "user": "${KT_USER}",
            "password": "${KT_PASSWORD}",
            "tenant_name": "${KT_TENANT}",
            "region": "kr1"
        }
    },

    "thumbnail": {
        "enabled": true,
        "auto_orient": true,
        "sizes": {
            "sm": { "width": 160, "height": 160 },
            "md": { "width": 480, "height": 480 },
            "lg": { "width": 1024, "height": 1024 }
        },
        "quality": 85
    },

    "worker": {
        "mode": "child",
        "memory_limit_mb": 768
    },

    "quota": {
        "default_limit_gb": 50,
        "threshold_percent": 80,
        "notify": ["log"]
    },

    "gc": {
        "enabled": true,
        "orphan_threshold_hours": 720,
        "cron": "0 3 * * *"
    }
}
```

---

## 관련 문서

- [백업 및 복원 가이드](backup-guide.md)
- [SMTP 이메일 발송 가이드](../notification/smtp-guide.md)

## 다음 문서

- [백업](backup-guide.md)
- [SMTP](../notification/smtp-guide.md)
- [API 라우트](../api-routes/api-routes.md)
- [목록으로 돌아가기](../README.md)
