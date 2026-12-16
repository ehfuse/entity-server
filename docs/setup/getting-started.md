# 시작하기

> 배포용 문서 전체 흐름은 [문서 목록](../README.md)에서 확인하세요.

## 빠른 시작 체크리스트

<a id="4-환경변수-비밀값배포별-값"></a>

| #   | 단계                 | 설명                                                        | 참고 문서                                                                                   |
| --- | -------------------- | ----------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| 1   | **아키텍처 이해**    | 시스템 구성, 데이터 모델, 클라이언트 연동 패턴 파악         | [아키텍처](../intro/architecture-deployment.md)                                             |
| 2   | **설치 · 실행** | `npm create entity-server@latest` — SQLite 로 바로 켜집니다 | [아래 §2](#2-설치) |
| 3   | **configs 설정** | 서버 · 보안 · 캐시 설정. MySQL 등으로 바꿀 때는 DB 설정도 | [Config Guide](config-guide.md) |
| 4   | **환경변수 확인** | 열쇠와 관리자 비밀번호는 설치할 때 만들어집니다 | [아래 §4](#4-환경변수-비밀값배포별-값) |
| 5   | **entities 설정**    | 도메인 엔티티 JSON 파일 작성                                | [Entity Config Guide](../data/entity-config-guide.md)                                       |
| 6   | **표 반영** | `npm start` 가 새 표와 새 인덱스 칸을 만듭니다(지우지 않음) | [아래 §6](#6-초기화동기화) |
| 7   | **DB 확인**          | 테이블·데이터 정상 생성 여부 확인                           | [Operations Playbook](../operations/operations-playbook.md)                                 |
| 8   | **관리자 웹 접속**   | Admin Web UI 실행 및 접속 후 엔티티 관리                    | [아래 §7](#admin-web-setup)                                                                 |
| 9   | **인증 설정**        | JWT / HMAC / RBAC 설정 및 인증 흐름 확인                    | [Auth Guide](../security/auth-guide.md) · [Security](../security/security.md)               |
| 10  | **API 목록**         | 엔티티 CRUD·조회·필터 API 엔드포인트 확인                   | [엔티티 라우트](../api-routes/entity-routes.md) · [API 라우트](../api-routes/api-routes.md) |
| 11  | **조인 방법**        | 엔티티 간 관계 및 join 쿼리 패턴                            | [조인 가이드](../api-routes/join-routes.md)                                                 |
| 12  | **버전 업데이트**    | `./scripts/update-server.sh` 로 바이너리+배포 파일 업데이트 | [아래 §8](#8-버전-업데이트)                                                                 |
| 13  | **운영 플레이북**    | 배포·점검·장애 대응 절차                                    | [Operations Playbook](../operations/operations-playbook.md)                                 |
| 14  | **스크립트 가이드**  | 전체 CLI 스크립트 옵션 및 사용 예제                         | [Scripts Guide](../operations/scripts-guide.md)                                             |

## 1) 요구사항

| 항목           | 내용                                                                        |
| -------------- | --------------------------------------------------------------------------- |
| **OS**         | Linux / macOS / Windows                                                     |
| **Node.js**    | 18 이상 (`npm create entity-server` · `npm start` 에 필요, 서버 프로그램 자체에는 불필요) |
| **DB (SQL)**   | 설치 불필요(SQLite 내장). 규모가 커지면 MySQL 8+, MariaDB 10.x+, TiDB, PostgreSQL 14+, SQL Server |
| **DB (NoSQL)** | 아직 지원하지 않음 — MongoDB · DynamoDB · Firestore · ScyllaDB · CouchDB 어댑터는 들어 있지만 SQL 그룹과 함께일 때만 올라옵니다([데이터스토어 가이드](datastore-guide.md)) |
| **포트**       | 제공되는 `configs/server.json` 템플릿은 `47200` — 방화벽 허용 또는 변경. 설정에 `port`가 없으면 코드 기본값 `3400` 사용 |
| **메모리**     | 최소 128MB, 권장 512MB 이상 (엔티티/트래픽 규모에 따라 상이)                |
| **아키텍처**   | amd64 (x86_64) / arm64 바이너리 제공                                        |

## 2) 설치

```bash
npm create entity-server@latest my-api
```

이 명령 하나로 서버가 켜집니다. 데이터베이스를 따로 설치하지 않습니다(SQLite 내장). 차례로 이런 일을 합니다.

1. `my-api/` 폴더를 만들고 이 컴퓨터에 맞는 서버 프로그램을 받습니다.
2. `ENCRYPTION_KEY` · `JWT_SECRET` · 관리자 비밀번호를 새로 만들어 `.env` 에 적습니다.
3. 표와 관리자 계정을 만듭니다. 이메일과 비밀번호를 화면에 보여 줍니다.
4. 서버를 켭니다(`http://localhost:47200`, 그 포트를 이미 쓰고 있으면 다음 번호). 끄기는 `Ctrl+C` 입니다.

다음부터는 이렇게 켭니다.

```bash
cd my-api
npm start
```

```
my-api/
├── .env                 ← 열쇠 · 관리자 비밀번호 (git 에 올리지 마세요)
├── bin/                 ← 서버 프로그램 (entity-server · entity-cli)
├── configs/             ← 서버 · 보안 · DB 설정
├── data/entity.sqlite   ← 저장한 데이터
├── entities/            ← 표 정의 (JSON 파일 하나가 표 하나)
├── package.json         ← npm start · npm run cli
├── scripts/             ← 운영 스크립트
└── samples/             ← 클라이언트 예제
```

| 옵션             | 하는 일                                                                      |
| ---------------- | ---------------------------------------------------------------------------- |
| `--db mysql`     | SQLite 대신 이미 있는 MySQL · MariaDB 를 씁니다. 접속 정보를 `.env` 의 `DB_…` 에 적고 `npm start` |
| `--no-start`     | 만들기만 하고 켜지 않습니다. 사람이 보는 터미널이 아니면(CI · AI 도구) 원래 켜지 않습니다 |
| `--skip-binary`  | 서버 프로그램을 지금 받지 않습니다. 첫 `npm start` 때 받습니다                |
| `--lang ko\|en`  | 안내 언어                                                                    |

`npm create` 로 부를 때는 옵션 앞에 `--` 를 붙입니다: `npm create entity-server@latest my-api -- --db mysql`. 특정 버전은 `npm create entity-server@0.11.19 my-api` 입니다.

- `npm run cli -- <명령>` 은 `entity-cli` 를 부릅니다(`npm run cli -- help`). 윈도우 · 맥 · 리눅스가 같습니다.
- `bin/` 은 git 에 올라가지 않습니다. 다른 컴퓨터에서 받은 폴더도 `npm start` 하면 맞는 프로그램을 다시 받습니다. 저장한 데이터를 함께 옮기려면 `data/` 와 `.env` 를 따로 복사하세요.
- GitHub 에 닿지 못하는 곳에서는 릴리스 파일을 둔 주소를 환경 변수 `ENTITY_SERVER_DOWNLOAD_URL` 에 적습니다.
- 처음 설정은 **이 컴퓨터에서만** 열립니다(`configs/server.json` 의 `"host": "127.0.0.1"`). 다른 기기에서 열려면 `host` 를 지웁니다. 인터넷에 공개하기 전에는 [운영 플레이북](../operations/operations-playbook.md)을 먼저 보세요.

## 3) 데이터베이스 설정

`configs/database.json`에서 기본 그룹을 지정합니다. `groups` 에 적은 그룹에는 모두 접속하므로 쓰지 않는 그룹은 지웁니다.

### SQLite (기본)

```json
{
    "default": "main",
    "groups": {
        "main": { "driver": "sqlite", "database": "data/entity.sqlite" }
    }
}
```

상대 경로는 프로젝트 폴더(`configs/` 의 위) 기준이고, 폴더가 없으면 만듭니다.

**이럴 때 알맞습니다:** 개발, 사내 도구, 서버 한 대로 도는 작은 서비스. **아래에 해당하면 MySQL · MariaDB 를 쓰세요.**

- 쓰기는 한 번에 하나씩 처리합니다. 동시에 쓰는 사람이 많으면 기다림이 길어집니다.
- 서버를 여러 대로 늘리거나 데이터베이스를 복제할 수 없습니다.
- `query` API 의 SQL 은 SQLite 문법을 따릅니다. `DATE_FORMAT` · `YEAR` · `LEFT` · `IF` · `CONCAT` 처럼 자주 쓰는 MySQL 함수는 그대로 되지만 `DATE_ADD(… INTERVAL …)` 은 되지 않습니다.
- 외래 키는 데이터베이스가 아니라 서버가 검사합니다.

백업은 서버를 끄고 `data/` 폴더와 `.env` 를 함께 복사합니다(`ENCRYPTION_KEY` 없이는 읽을 수 없습니다). 켠 채로 하려면 [백업 · 복원](../extensions/backup-guide.md)을 씁니다.

### MySQL 예시

```json
{
    "default": "development",
    "groups": {
        "development": {
            "driver": "mysql",
            "host": "127.0.0.1",
            "port": 3306,
            "database": "entity_server",
            "user": "root",
            "password": "${DB_PASSWORD_DEVELOPMENT}",
            "maxOpenConns": 20,
            "maxIdleConns": 10,
            "connMaxLifetimeSec": 3600
        }
    }
}
```

### PostgreSQL 예시

```json
{
    "default": "development",
    "groups": {
        "development": {
            "driver": "postgres",
            "host": "127.0.0.1",
            "port": 5432,
            "database": "entity_server",
            "user": "postgres",
            "password": "${DB_PASSWORD_DEVELOPMENT}",
            "maxOpenConns": 20,
            "maxIdleConns": 10,
            "connMaxLifetimeSec": 3600
        }
    }
}
```

## 4) 환경변수 (비밀값/배포별 값)

### 자동 생성

`npm create entity-server` 로 만든 프로젝트에는 이미 들어 있습니다. **데이터를 저장한 뒤에는 아래를 실행하지 마세요** — 열쇠가 바뀌면 서버가 켜지지 않습니다.

```bash
# Linux / macOS
./scripts/generate-env-keys.sh --apply   # 랜덤 값 생성 후 .env 에 바로 반영
./scripts/generate-env-keys.sh --create  # 복붙용 출력만 (직접 .env 에 붙여넣기)
```

> `--apply` 는 프로젝트 루트 `.env` 파일에 즉시 덮어씁니다.

### `.env` 구조

```env
# 기본 암복호화 키 (32바이트, XChaCha20-Poly1305) — generate-env-keys 로 자동 생성
ENCRYPTION_KEY=change-this-to-32char-hex-string

# JWT 서명 키 (HS256, 32바이트 이상 권장) — generate-env-keys 로 자동 생성
JWT_SECRET=change-this-jwt-secret

# 처음 표를 만들 때 넣는 관리자 계정 (account.defaults.json 의 ${ADMIN_…} 와 매핑)
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=change-this-password

# DB 비밀번호 (configs/database.json의 ${...} 패턴과 매핑) — SQLite 에는 필요 없음
DB_PASSWORD=your-db-password
```

일반 정책값(언어/서버 포트/모드, 보안 TTL, 로깅)은 `configs/*.json`에서 관리합니다.
비밀값(`ENCRYPTION_KEY`, `JWT_SECRET`, `DB_PASSWORD_*`)은 `.env` 또는 시스템 환경변수로 관리합니다.
API 키는 `.env`가 아니라 `api_keys` 엔티티(`entity-cli api-key`)로 등록·관리합니다.

> - **`JWT_SECRET` 이 비어 있으면 서버는 JWT 가 꺼진 채 기동합니다**(로그인 · 토큰 인증 불가, HMAC 만 동작). 치환되지 않은 `${JWT_SECRET}` 자리표시도 서명 키로 받지 않습니다.
> - `ENCRYPTION_KEY` 는 처음 기동할 때 지문이 `configs/keys/encryption-key.fp` 에 기록되고, 이후 다른 키(또는 빈 키)로는 서버가 뜨지 않습니다. 키를 바꾸려면 `entity-cli rotate-key` 를 씁니다([운영 플레이북 — 마스터 키 교체](../operations/operations-playbook.md#마스터-키-교체)).
> - 서버는 `.env` 를 읽은 뒤 `.env.local` 이 있으면 그 값을 덮어씁니다(서버별 전용 값).

### 환경변수 오버라이드 (configs/server.json·database.json 일부 값)

일부 설정값은 환경변수가 있으면 `configs/*.json` 값을 **덮어씁니다**(env 우선). 컨테이너·systemd 등에서 파일 수정 없이 포트/모드 등을 바꿀 때 유용합니다.

| 설정 (위치)                              | 환경변수 (우선순위 순)                | 비고                       |
| ---------------------------------------- | ------------------------------------- | -------------------------- |
| `port` (server.json)                     | `SERVER_PORT` → `PORT`                | 양의 정수일 때만 적용      |
| `host` (server.json)                     | `SERVER_HOST`                         | 요청을 받을 주소. 비우면 모든 주소 |
| `environment` (server.json)              | `SERVER_ENVIRONMENT` → `ENVIRONMENT`  |                            |
| `namespace` (server.json)                | `SERVER_NAMESPACE` → `NAMESPACE`      |                            |
| `default_email_domain` (server.json)     | `DEFAULT_EMAIL_DOMAIN`                |                            |
| `default` 그룹 (database.json)           | `DB_GROUP` → `DATABASE_GROUP`         | 사용할 DB 그룹 선택        |
| `enabled` (auth/jwt.json)                | `JWT_ENABLED`                         | `true` / `false`           |
| `worker.mode` (storage.json)             | `ENTITY_MEDIA_WORKER`                 | `child` / `shared` / `inline` |

> 위 표에 없는 값은 환경변수로 덮어쓰지 않으며 `configs/*.json` 값이 그대로 사용됩니다.
> `run.sh` 도 포트 판별 시 `.env`/환경변수의 `SERVER_PORT`(없으면 `PORT`)를 먼저 참조합니다.

## 5) 빠른 실행

```bash
npm start              # 새 표를 반영하고 켭니다 (윈도우 · 맥 · 리눅스)
./bin/entity-server    # 서버 프로그램만 바로 켭니다
```

리눅스 · 맥에서 뒤에서 돌리거나 실행 모드를 바꿀 때는 스크립트를 씁니다:

```bash
# Linux / macOS
./scripts/run.sh dev     # environment=development로 실행, database.default는 유지
./scripts/run.sh start   # environment=production으로 실행, production일 때만 database.default=production 적용
./scripts/run.sh stop    # 백그라운드 서버 중지
./scripts/run.sh status  # 상태 확인
```

> `run.sh dev`는 현재 `configs/database.json`의 `default` 그룹을 그대로 사용합니다.
> `run.sh start`는 production 실행을 전제로 하며, `configs/database.json`에 `production` 그룹이 있을 때만 `default`를 `production`으로 맞춥니다.

## 6) 초기화/동기화

### 새 표 · 새 칸 반영

`entities/` 에 표를 더하거나 `fields` 에 인덱스 칸을 더한 뒤 `npm start` 하면 반영됩니다. 손으로 하려면:

```bash
npm run cli -- sync-all --apply
```

없는 표와 빠진 인덱스 칸만 만들고 **아무것도 지우지 않습니다**. 새 인덱스 칸에는 이미 저장된 값을 채웁니다. 데이터베이스가 비어 있으면 기본 데이터까지 넣습니다.

### 전체 초기화 — 저장한 데이터가 모두 지워집니다

윈도우에서는 `npm run cli -- reset-all --apply` 를 씁니다.

```bash
# Linux / macOS
./scripts/reset-all.sh --dry-run   # 미리보기
./scripts/reset-all.sh --apply     # 확인 후 실행
./scripts/reset-all.sh --force     # 확인 없이 즉시 실행
```

### 스키마 동기화 (뺀 칸을 DB 에서도 지움)

```bash
# Linux / macOS
./scripts/sync.sh --all --dry-run
./scripts/sync.sh --all --apply
```

> **Windows**: `npm run cli -- sync-index --entity=<name> --apply` 를 엔티티별로 실행하세요.

### 엔티티별 초기화/비우기

```bash
# Linux / macOS

# 테이블 추가 (없으면 생성, 이미 있으면 그대로)
./scripts/entity.sh --entity=<name> --apply

# 테이블 드롭 후 재생성 (스키마 변경 시)
./scripts/entity.sh --entity=<name> --reset --apply

# 데이터 전체 삭제 + AUTO_INCREMENT 초기화
./scripts/entity.sh --entity=<name> --truncate --apply
```

<a id="admin-web-setup"></a>

## 7) 관리자 Web 실행 및 접속

Admin Web은 API 서버(`./scripts/run.sh dev`)가 실행 중일 때 접속할 수 있습니다.

```bash
cd admin-web
npm install
```

`admin-web/.env` 파일을 만들고 API 주소를 지정합니다.

```env
VITE_API_BASE_URL=http://localhost:47200
```

> entity-server 의 포트를 변경했다면 위 값도 동일하게 맞춰야 합니다.

개발 서버를 실행합니다.

```bash
npm run dev
```

브라우저에서 `http://localhost:5173`으로 접속해 로그인 후 관리자 기능을 사용합니다.

## 7-1) 클라이언트 SDK 연동 (`entity-client`)

React/브라우저 클라이언트는 공용 패키지 사용을 권장합니다.

```bash
npm install entity-client
```

```ts
import { entityServer } from "entity-client";
import { useEntityServer } from "entity-client/react";

entityServer.configure({
    baseUrl: import.meta.env.VITE_ENTITY_SERVER_URL,
});

// React Hook으로 사용 시
const client = useEntityServer({
    tokenResolver: () => localStorage.getItem("auth_access_token"),
});
```

```env
VITE_ENTITY_SERVER_URL=http://localhost:47200
```

## 8) 버전 업데이트

바이너리(`entity-server`, `entity-cli`)와 배포 파일(`scripts/`, `samples/`)을 업데이트합니다.  
`packages/` 디렉터리는 배포/업데이트 대상에 포함되지 않습니다.
사용자 설정(`configs/`, `entities/`)과 데이터는 건드리지 않습니다.

```bash
# Linux / macOS
./scripts/update-server.sh             # 도움말 + 현재 버전 + 최신 버전 확인
./scripts/update-server.sh latest      # 최신 버전으로 업데이트
./scripts/update-server.sh 1.5.0       # 특정 버전으로 업데이트
```

윈도우에서는 `package.json` 의 `entityServer` 를 새 버전으로 바꾸고 `bin` 폴더를 지운 뒤 `npm start` 합니다(맥 · 리눅스에서도 됩니다).

업데이트 후 서버를 재시작하면 적용됩니다.

## 9) 관련 문서

- [설정 가이드](config-guide.md)
- [데이터스토어 가이드 (비SQL 스토어)](datastore-guide.md)
- [타임존 목록 (IANA)](timezone-list.md)

## 10) 다음 문서

- [엔티티 설정](../data/entity-config-guide.md)
- [스크립트](../operations/scripts-guide.md)
- [API 라우트](../api-routes/api-routes.md)
- [목록으로 돌아가기](../README.md)
