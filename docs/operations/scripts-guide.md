# Scripts Guide (스크립트 가이드)

운영용 스크립트 요약 문서입니다.

## 전제 조건

| 항목      | 내용                                                                                        |
| --------- | ------------------------------------------------------------------------------------------- |
| 설치      | `npm create entity-server@latest my-api` — 설치 시 플랫폼 바이너리 자동 다운로드            |
| 언어 설정 | `.env`의 `LANGUAGE` (`ko`/`en`, 기본 `ko`)                                                  |
| 정책      | 스크립트는 바이너리를 자동 생성하지 않음 — 프로젝트 폴더 초기화 후 바이너리가 있어야 동작함 |

> **OS별 스크립트**: `scripts/` 폴더에는 설치 시 현재 OS에 맞는 파일만 복사됩니다.
> Linux/macOS → `.sh` 파일만, Windows → `.ps1` 파일만 존재합니다.
> `update-server` 실행 시에도 현재 OS에 맞지 않는 스크립트는 함께 정리됩니다.

## 스크립트 한눈에 보기

모든 스크립트는 `scripts/` 폴더에 있으며, 프로젝트 루트에서 실행합니다.

| 스크립트                                           | 용도                                                        | 예시                                              |
| -------------------------------------------------- | ----------------------------------------------------------- | ------------------------------------------------- |
| [`update-server`](#script-update)                  | 바이너리 버전 업데이트 (최신 / 특정 버전)                   | `./update-server.sh latest`                       |
| [`release`](#script-release)                       | `origin/main`을 `release`로 머지 후 push (배포 트리거)      | `./release.sh start`                              |
| [`run`](#script-run)                               | 서버 실행/중지/재시작/상태(dev/start/stop/restart/status, `--force`) | `./run.sh start`                          |
| [`entity`](#script-entity)                         | 단일 엔티티 add/reset/truncate                              | `./entity.sh --entity=account --truncate --apply` |
| [`generate-env-keys`](#script-generate-api-key)    | ENCRYPTION_KEY/JWT_SECRET 랜덤 값 생성                      | `./generate-env-keys.sh --create`                 |
| [`api-key`](#script-api-key)                       | API 키 DB 관리 (CLI 직접, 서버 불필요)                      | `./api-key.sh list`                               |
| [`rbac-role`](#script-rbac-role)                   | RBAC 역할 DB 관리 (CLI 직접, 서버 불필요)                   | `./rbac-role.sh list`                             |
| [`reset-all`](#script-reset-all)                   | 전체 엔티티 초기화 + 기본 데이터 시드                       | `./reset-all.sh --force`                          |
| [`cli`](#script-cli)                               | `entity-cli` 래퍼 실행                                      | `./cli.sh help`                                   |
| [`sync`](#script-sync)                             | 단일 엔티티 인덱스 스키마 동기화                            | `./sync.sh account --apply`                       |
| [`cleanup-history`](#script-cleanup-history)       | `history_ttl` 기준 이력 정리                                | `./cleanup-history.sh --apply`                    |
| [`normalize-entities`](#script-normalize-entities) | 엔티티 JSON 정규화 (기본값 제거/키 순서 + 필수 엔티티 확인) | `./normalize-entities.sh --apply`                 |
| [`service-install`](#script-service-install)       | systemd 서비스 등록/enable/start                            | `./service-install.sh`                            |
| [`service-remove`](#script-service-remove)         | systemd 서비스 stop/disable/remove                          | `./service-remove.sh`                             |

> **Windows**: `.sh` → `.ps1`로 확장자만 바꿔 실행합니다. 일부 플래그는 `--flag` → `-Flag` 형식으로 변경됩니다 (예: `./reset-all.ps1 -Force`).  
> `service-install`, `service-remove`는 Linux 전용입니다.
>
> 스크립트가 없는 명령(백업 조회 · 복원, 마스터 키 교체, 라이선스 이동, 스토리지 사용량)은 `entity-cli` 를 직접(또는 `./cli.sh <명령>` 으로) 실행합니다 — [9) `entity-cli` 직접 명령](#cli-direct).

## 주요 사용 패턴

<a id="script-update"></a>

### -1) 바이너리 버전 업데이트 (`./update-server.sh` / `./update-server.ps1`)

프로젝트 폴더에서 실행하면 `entity-server` / `entity-cli` 바이너리를 GitHub Releases 에서 받아 교체합니다.

```bash
# Linux / macOS
./update-server.sh                # 도움말 + 현재 버전 + 최신 버전 확인
./update-server.sh latest         # 최신 버전으로 업데이트
./update-server.sh 1.5.0          # 특정 버전으로 업데이트
```

```powershell
# Windows (PowerShell)
./update-server.ps1
./update-server.ps1 latest
./update-server.ps1 1.5.0
```

> **주의**: 업데이트 후 실행 중인 서버를 재시작해야 적용됩니다.
> `configs/`, `entities/`, `.env` 등 설정 파일은 변경되지 않습니다.

<a id="script-release"></a>

### -0) release 브랜치 배포 트리거 (`./release.sh`)

`origin/main`을 로컬 `release`에 머지한 뒤 `origin/release`로 push합니다.

```bash
# Linux / macOS
./release.sh         # 사용법 출력
./release.sh start   # 배포 트리거 실행
```

실행 순서:

1. `git fetch --prune origin`
2. 로컬 `release` 체크아웃 (없으면 생성)
3. `origin/main` 머지
4. `origin/release` push
5. 시작 브랜치로 자동 복귀

> 워킹트리가 깨끗하지 않으면 중단됩니다.

<a id="script-run"></a>

### 0) 서버 실행 (`./run.sh`)

| 모드      | 동작                                                                                                                                                                                                                                  |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `dev`     | `configs/server.json.environment=development`로 맞춘 뒤, `configs/database.json.default`는 그대로 유지하고 `bin/entity-server`를 포그라운드 실행. **systemd 서비스가 등록되어 있으면 실행을 막고 안내만 출력**                          |
| `start`   | `configs/server.json.environment=production`으로 맞춘 뒤, production 환경일 때만 `configs/database.json.default=production`으로 맞추고 시작 배너(`bin/entity-server banner`)를 먼저 출력한 다음 `bin/entity-server`를 백그라운드 실행 |
| `stop`    | `./run.sh`가 관리하는 백그라운드 PID를 종료하고 pid 파일 정리                                                                                                                                                                         |
| `restart` | `stop` 후 `start`. systemd 서비스가 등록되어 있으면 `systemctl restart`로 직행                                                                                                                                                        |
| `status`  | 시작 배너를 출력하며, 저작권 위 라인에 `Status: RUNNING/STOPPED`를 삽입해 표시                                                                                                                                                        |

**`--force` 플래그** (`stop` / `restart`): 프로세스명을 따지지 않고 설정 포트를 점유한 PID를 강제 종료합니다. 다른 사용자(root) 소유 프로세스도 sudo로 종료하며, systemd 서비스면 먼저 `systemctl stop`으로 완전 중지(재기동 방지)한 뒤 잔여 프로세스를 정리합니다.

**systemd 서비스로 등록된 경우** start/stop/restart는 systemctl로 동작합니다:

| 모드      | systemd 동작                                                            |
| --------- | ----------------------------------------------------------------------- |
| `start`   | `systemctl enable`(미등록 시) + `systemctl start` — 부팅 자동시작도 켬   |
| `stop`    | `systemctl disable` + `systemctl stop` — 부팅 자동시작도 끔              |
| `restart` | `systemctl restart` 직행 — enable 상태 유지(disable 하지 않음)           |
| `dev`     | 실행을 막고 안내만 출력                                                  |

> `run.sh dev`는 더 이상 `database.json`에 `development` 그룹이 있음을 요구하지 않습니다. 현재 `default`로 지정된 DB 그룹을 그대로 사용합니다.
> `run.sh start`는 서버 환경을 `production`으로 바꾸며, 이때 `database.json`에 `production` 그룹이 있어야 `default`를 `production`으로 맞출 수 있습니다.

```bash
# Linux / macOS
./run.sh dev
./run.sh start
./run.sh stop
./run.sh restart
./run.sh status
./run.sh stop --force      # 포트 점유 프로세스를 이름 무관 강제 종료
./run.sh restart --force   # 포트 기준 강제 종료 후 재시작
```

```powershell
# Windows (PowerShell)
./run.ps1 dev
./run.ps1 start
./run.ps1 stop
./run.ps1 status
```

<a id="script-generate-api-key"></a>

### 0-1) 환경 키/시크릿 생성 (`./generate-env-keys.sh` / `./generate-env-keys.ps1`)

| 목적               | Linux / macOS                     | Windows (PowerShell)              |
| ------------------ | --------------------------------- | --------------------------------- |
| 도움말 출력(기본)  | `./generate-env-keys.sh`          | `./generate-env-keys.ps1`         |
| `.env` 복붙용 출력 | `./generate-env-keys.sh --create` | `./generate-env-keys.ps1 -Create` |
| `export` 형식 출력 | `./generate-env-keys.sh --export` | `./generate-env-keys.ps1 -Export` |
| `.env` 즉시 반영   | `./generate-env-keys.sh --apply`  | `./generate-env-keys.ps1 -Apply`  |

> 기본 실행은 도움말만 출력합니다. 실제 키 생성은 옵션(`--create`, `--export`, `--apply`)으로 실행합니다.

생성/반영되는 키:

- `ENCRYPTION_KEY`
- `JWT_SECRET`

> API 키(api_keys 엔티티)와 HMAC 시크릿은 `reset-all` 또는 `./api-key.sh add` 로 DB에서 관리합니다. `.env`에 하드코딩하지 않습니다.

<a id="script-api-key"></a>

### 0-2) API 키 DB 관리 (`./api-key.sh` / `./api-key.ps1`)

API 키와 HMAC 시크릿을 `api_keys` 엔티티(DB)에 직접 조작합니다. 서버가 실행 중이지 않아도 사용 가능합니다.

| 목적                    | Linux / macOS                                                            | Windows (PowerShell)                                       |
| ----------------------- | ------------------------------------------------------------------------ | ---------------------------------------------------------- |
| 도움말(기본)            | `./api-key.sh`                                                           | `./api-key.ps1`                                            |
| 목록 조회               | `./api-key.sh list`                                                      | `./api-key.ps1 list`                                       |
| 목록 조회 (50건)        | `./api-key.sh list --limit=50`                                           | `./api-key.ps1 list --limit=50`                            |
| 상세 조회               | `./api-key.sh show --seq=1`                                              | `./api-key.ps1 show --seq=1`                               |
| 상세 조회 (시크릿 표시) | `./api-key.sh show --seq=1 --reveal-secret`                              | `./api-key.ps1 show --seq=1 --reveal-secret`               |
| admin 키 생성 (dry-run) | `./api-key.sh add --role=admin`                                          | `./api-key.ps1 add --role=admin`                           |
| admin 키 생성 (실행)    | `./api-key.sh add --role=admin --apply`                                  | `./api-key.ps1 add --role=admin --apply`                   |
| 뷰어 키 생성 (실행)     | `./api-key.sh add --role=viewer --entities='["user","product"]' --apply` | `./api-key.ps1 add --role=viewer --entities=[...] --apply` |
| 사용자 연결 키 생성     | `./api-key.sh add --role=admin --user-seq=1 --apply`                     | `./api-key.ps1 add --role=admin --user-seq=1 --apply`      |
| 키 삭제 (dry-run)       | `./api-key.sh delete --seq=3`                                            | `./api-key.ps1 delete --seq=3`                             |
| 키 삭제 (실행)          | `./api-key.sh delete --seq=3 --apply`                                    | `./api-key.ps1 delete --seq=3 --apply`                     |

> `add` 실행 시 `API_KEY`와 `API_HMAC_SECRET` 값이 터미널에 1회 출력됩니다. 반드시 저장하세요.

<a id="script-rbac-role"></a>

### 0-3) RBAC 역할 DB 관리 (`./rbac-role.sh` / `./rbac-role.ps1`)

RBAC 역할(권한 집합)을 `rbac_roles` 엔티티(DB)에 직접 조작합니다. 서버가 실행 중이지 않아도 사용 가능합니다.

| 목적                 | Linux / macOS                                                                | Windows (PowerShell)                                                |
| -------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| 도움말(기본)         | `./rbac-role.sh`                                                             | `./rbac-role.ps1`                                                   |
| 목록 조회            | `./rbac-role.sh list`                                                        | `./rbac-role.ps1 list`                                              |
| 상세 조회 (seq)      | `./rbac-role.sh show --seq=1`                                                | `./rbac-role.ps1 show --seq=1`                                      |
| 상세 조회 (이름)     | `./rbac-role.sh show --name=admin`                                           | `./rbac-role.ps1 show --name=admin`                                 |
| 역할 추가 (dry-run)  | `./rbac-role.sh add --name=readonly --permissions='["entity:read"]'`         | `./rbac-role.ps1 add --name=readonly --permissions=[...]`           |
| 역할 추가 (실행)     | `./rbac-role.sh add --name=readonly --permissions='["entity:read"]' --apply` | `./rbac-role.ps1 add --name=readonly --permissions=[...] --apply`   |
| 전체 권한 역할 추가  | `./rbac-role.sh add --name=superadmin --permissions='["*"]' --apply`         | `./rbac-role.ps1 add --name=superadmin --permissions=["*"] --apply` |
| 이름으로 삭제 (실행) | `./rbac-role.sh delete --name=readonly --apply`                              | `./rbac-role.ps1 delete --name=readonly --apply`                    |
| seq로 삭제 (실행)    | `./rbac-role.sh delete --seq=5 --apply`                                      | `./rbac-role.ps1 delete --seq=5 --apply`                            |

> 기본 역할(`admin`, `editor`, `viewer`, `auditor`, `user`)은 `reset-all` 시 자동 시드됩니다.

<a id="script-entity"></a>

### 1) 단일 엔티티 관리 (`./entity.sh` / `./entity.ps1`)

| 작업                                    | Linux / macOS                                     | Windows (PowerShell)                               |
| --------------------------------------- | ------------------------------------------------- | -------------------------------------------------- |
| 추가(없으면 생성)                       | `./entity.sh --entity=account --apply`            | `./entity.ps1 --entity=account --apply`            |
| 재생성(테이블 드롭 후 생성)             | `./entity.sh --entity=account --reset --apply`    | `./entity.ps1 --entity=account --reset --apply`    |
| truncate(데이터/인덱스/히스토리 비우기) | `./entity.sh --entity=account --truncate --apply` | `./entity.ps1 --entity=account --truncate --apply` |
| 도움말                                  | `./entity.sh`                                     | `./entity.ps1`                                     |

> `--reset` 과 `--truncate` 는 동시에 사용할 수 없습니다.

<a id="script-reset-all"></a>

### 2) 전체 초기화 (`./reset-all.sh` / `./reset-all.ps1`)

| 모드           | Linux / macOS              | Windows (PowerShell)      |
| -------------- | -------------------------- | ------------------------- |
| 미리보기       | `./reset-all.sh --dry-run` | `./reset-all.ps1 -DryRun` |
| 확인 후 실행   | `./reset-all.sh --apply`   | `./reset-all.ps1 -Apply`  |
| 확인 없이 실행 | `./reset-all.sh --force`   | `./reset-all.ps1 -Force`  |

> `--apply` / `--force` 실행 전 `./normalize-entities.sh --apply`를 자동 호출해 필수 엔티티 파일이 있는지 먼저 확인합니다(없으면 멈춥니다).  
> 기본: `api_keys`, `rbac_roles`, `system_audit_log` / JWT 활성 시: `account`, `account_device`, `account_login_log` / 스토리지 활성 시: `file_meta`, `file_download_log`, `file_backup_log` / SMTP 활성 시: `smtp_msg`, `smtp_log`.
> 실행 결과 마지막에 `[summary] dropped=... created=... seeded_entities=... seeded_rows=...` 형식의 요약이 출력됩니다.  
> 엔티티별 시드 row 미리보기도 출력되며, 민감값(`passwd`, `secret_key`, `token`류)은 마스킹됩니다.

> `npm run cli -- sync-all --apply` 는 모든 엔티티의 **없는 표와 빠진 인덱스 칸만** 만들고 아무것도 지우지 않습니다. `npm start` 가 서버를 켜기 전에 부릅니다.

<a id="script-sync"></a>

### 3) 인덱스 동기화 (`./sync.sh` / `./sync.ps1`)

| 모드                   | Linux / macOS                        | Windows (PowerShell)               |
| ---------------------- | ------------------------------------ | ---------------------------------- |
| 도움말                 | `./sync.sh`                          | `./sync.ps1`                       |
| 미리보기               | `./sync.sh user --dry-run`           | `./sync.ps1 user`                  |
| 적용(기본: index-only) | `./sync.sh user --apply`             | `./sync.ps1 user -Apply`           |
| 적용 + 데이터 백필     | `./sync.sh user --apply --with-data` | `./sync.ps1 user -Apply -WithData` |
| 전체 엔티티 미리보기   | `./sync.sh --all --dry-run`          | `./sync.ps1 -All`                  |
| 전체 엔티티 적용       | `./sync.sh --all --apply`            | `./sync.ps1 -All -Apply`           |

> `--index-only` / `--with-data`를 생략하면 기본값은 `--index-only` 입니다.
> 스키마 동기화는 값이 들어 있는 것을 지우지 않습니다 — 설정에서 빠진 인덱스 칼럼에 값이 있으면 칼럼을 남기고(NULL 허용으로 바꿈), index-only 로 바꾼 엔티티의 data · history 표는 `<표>_legacy_<날짜>` 로 이름만 바꿉니다. 정리는 [운영 플레이북 — 스키마 동기화가 남기는 것](operations-playbook.md#스키마-동기화가-남기는-것) 참고.
> index-only 엔티티는 재색인(데이터 백필)할 수 없습니다 — 원본 data 표가 없어 다시 만들 재료가 없습니다.
> 실행 결과 마지막에 `[summary] target=... mode=... apply=... total=... success=... failed=...` 형식의 요약을 출력합니다.

<a id="script-cleanup-history"></a>

### 4) 히스토리 정리 (`./cleanup-history.sh` / `./cleanup-history.ps1`)

| 범위             | Linux / macOS                                   | Windows (PowerShell)                           |
| ---------------- | ----------------------------------------------- | ---------------------------------------------- |
| 도움말           | `./cleanup-history.sh`                          | `./cleanup-history.ps1`                        |
| 전체 엔티티 적용 | `./cleanup-history.sh --apply`                  | `./cleanup-history.ps1 -Apply`                 |
| 단일 엔티티 적용 | `./cleanup-history.sh --entity=account --apply` | `./cleanup-history.ps1 -Entity account -Apply` |

> `history_ttl` 이 `0` 이하인 엔티티는 무제한이 아니라 기본 3년(1095일)으로 정리됩니다.

<a id="script-normalize-entities"></a>

### 5) 엔티티 JSON 정규화 (`./normalize-entities.sh` / `./normalize-entities.ps1`)

엔티티 JSON 파일에서 불필요한 기본값을 제거하고 키 순서를 정렬합니다.  
전체 모드(`--entity` 미지정)에서는 먼저 **필수 엔티티 파일이 있는지 확인**합니다. 없는 것이 있으면 이름을 출력하고 종료합니다 — 파일을 자동으로 만들지는 않으므로 `samples/` 나 배포본에서 복사해 넣습니다.  
JWT 활성 기준: `jwt.enabled=true` 이고 `JWT_SECRET`(또는 `jwt.json` 의 `secret`)이 설정된 경우.

| 모드                 | Linux / macOS                                      | Windows (PowerShell)                              |
| -------------------- | -------------------------------------------------- | ------------------------------------------------- |
| 도움말               | `./normalize-entities.sh`                          | `./normalize-entities.ps1`                        |
| 전체 적용            | `./normalize-entities.sh --apply`                  | `./normalize-entities.ps1 -Apply`                 |
| 단일 엔티티 미리보기 | `./normalize-entities.sh --entity=account`         | `./normalize-entities.ps1 -Entity account`        |
| 단일 엔티티 적용     | `./normalize-entities.sh --entity=account --apply` | `./normalize-entities.ps1 -Entity account -Apply` |

**정규화 규칙:**

| 규칙                          | 조건                                                             |
| ----------------------------- | ---------------------------------------------------------------- |
| `enabled: true` 제거          | 기본값 (생략 시 자동 true 처리)                                  |
| `hard_delete: false` 제거     | 기본값                                                           |
| `optimistic_lock: false` 제거 | 기본값                                                           |
| `optimistic_lock: true` 제거  | `global_optimistic_lock: true`와 중복                            |
| `license_scope: true` 제거    | `global_license_scope: true`와 중복                              |
| `cache.enabled: true` 제거    | cache 블록 내 기본값                                             |
| 최상위 키 순서 정규화         | `name → description → cache → index → unique → fields → ...`     |
| index 내부 키 순서 정규화     | `comment → type → default → required → nullable → unique → hash` |

**필수 엔티티 확인 (전체 모드):**

| 엔티티                                             | 조건              |
| -------------------------------------------------- | ----------------- |
| `api_keys`, `rbac_roles`, `system_audit_log`       | 항상 필수         |
| `account`, `account_device`, `account_login_log`   | JWT 활성 시       |
| `file_meta`, `file_download_log`, `file_backup_log` | 스토리지 활성 시 |
| `smtp_msg`, `smtp_log`                             | SMTP 활성 시      |

> `--entity` 지정 시 필수 엔티티 체크는 건너뜁니다.  
> `license_scope: false`는 명시적 비활성화이므로 `global_license_scope: true`인 경우에도 제거하지 않습니다.  
> 필수 엔티티 상세 설명 → [엔티티 설정 — 필수 엔티티](../data/entity-config-guide.md#필수-엔티티)

<a id="script-cli"></a>

### 6) CLI 래퍼 (`./cli.sh` / `./cli.ps1`)

| 항목        | Linux / macOS                                | Windows (PowerShell) |
| ----------- | -------------------------------------------- | -------------------- |
| 도움말 실행 | `./cli.sh help`                              | `./cli.ps1 help`     |
| 출력 표기   | `Usage: cli <command> [options]` 형태로 표시 | 동일                 |

<a id="script-service-install"></a>

### 7) systemd 등록 (`./service-install.sh`) — Linux 전용

| 항목        | 명령                   |
| ----------- | ---------------------- |
| 실행 (기본) | `./service-install.sh` |

> root 권한이 필요하며, root가 아니면 자동으로 `sudo`로 재실행합니다.
> 실행 사용자/그룹은 현재 사용자(`id -un` / `id -gn`)로 자동 설정되며, 등록 후 `systemctl enable`까지 수행합니다.
> 이미 등록되어 있으면 기존 `ExecStart`와 함께 안내하고 재등록(덮어쓰기)으로 진행합니다.
> 서비스명은 `configs/server.json`의 `namespace`를 기준으로 자동 생성됩니다: `<namespace>-entity-server`

<a id="script-service-remove"></a>

### 8) systemd 제거 (`./service-remove.sh`) — Linux 전용

| 항목        | 명령                  |
| ----------- | --------------------- |
| 실행 (기본) | `./service-remove.sh` |

> 인수 없이 실행하면 바로 인터랙티브 모드로 진입합니다.
> 서비스가 등록되어 있지 않으면 안내 메시지와 함께 `./service-install.sh` 등록 명령을 출력합니다.
> 제거 완료 후 재등록 명령(`./service-install.sh`)을 안내합니다.
> 제거 대상 서비스명은 자동 계산됩니다: `<namespace>-entity-server`

<a id="cli-direct"></a>

### 9) `entity-cli` 직접 명령

래퍼 스크립트가 없는 명령입니다. 프로젝트 루트에서 `entity-cli <명령>`(또는 `./scripts/cli.sh <명령>`)으로 실행합니다. `entity-cli help` 가 전체 목록을 보여 줍니다.

| 명령              | 용도                                                         | 예시                                                                 |
| ----------------- | ------------------------------------------------------------ | -------------------------------------------------------------------- |
| `seed-defaults`   | 엔티티의 `reset_defaults` 행 중 없는 것만 넣기               | `entity-cli seed-defaults --entity=license --apply`                  |
| `backup-list`     | 백업 세션 목록 (`--limit`, 기본 20)                          | `entity-cli backup-list --limit=5`                                   |
| `backup-info`     | 백업 세션 상세(manifest)                                     | `entity-cli backup-info --session=2025-01-15T020000Z`                |
| `restore`         | 백업에서 엔티티 데이터 복원                                  | `entity-cli restore --session=<id> --mode=merge --dry-run`           |
| `restore-schema`  | 백업에서 엔티티 JSON 파일 복원 (`--target-dir`, 기본 `./entities`) | `entity-cli restore-schema --session=<id>`                     |
| `relicense`       | 행을 다른 라이선스로 옮김(다시 암호화, seq 유지)             | `entity-cli relicense --entity=user --seq=3,4 --to=5 --apply`        |
| `rotate-key`      | 마스터 키(`ENCRYPTION_KEY`) 교체                             | `entity-cli rotate-key` (미리 보기) / `entity-cli rotate-key --apply` |
| `rehash-index`    | hash 칸을 판 2(`h2:` HMAC) 해시로 다시 씀                    | `entity-cli rehash-index --all` (미리 보기) / `--apply`              |
| `storage-usage`   | 라이선스별 스토리지 사용량 / `--recalc` 로 `file_meta` 에서 다시 계산 | `entity-cli storage-usage --recalc --license=5`             |

#### `restore` — 세 가지 모드

```bash
entity-cli restore --session=<세션 ID> [--entities=a,b] [--mode=merge|overwrite|clean] [--db-group=default] [--dry-run]
```

| `--mode`          | 동작                                                         |
| ----------------- | ------------------------------------------------------------ |
| `merge` (기본)    | 이미 있는 행은 건너뛰고 없는 행만 넣는다                     |
| `overwrite`       | 이미 있는 행은 딸린 행(인덱스 · 검색 토큰 · 이력)까지 백업 값으로 바꾼다 |
| `clean`           | 표를 비우고 백업을 그대로 넣는다(번호까지 같다)              |

- 지금 백업 형식(`raw-v2`)은 표의 행을 그대로 담습니다 — data blob · encrypt 칸이 암호문 그대로라 **백업을 뜬 서버와 같은 `ENCRYPTION_KEY`** 가 있어야 복원한 데이터가 읽힙니다. 예전 형식의 백업도 계속 복원됩니다.
- 엔티티 하나는 한 트랜잭션입니다 — 중간에 실패하면 그 엔티티는 통째로 되돌려지고, 실패가 하나라도 있으면 종료 코드가 1 입니다.
- 복원할 표가 먼저 있어야 합니다. 완전히 빈 DB 라면 스키마부터 만듭니다(`restore-schema` → `reset-all` 또는 `sync`).
- 형식 · 백업에 들어가지 않는 표 등 자세한 것은 [백업 가이드](../extensions/backup-guide.md)를 참고하세요.

#### `rotate-key` — 마스터 키 교체

```bash
entity-cli rotate-key                      # 미리 보기(아무것도 쓰지 않고 센다)
entity-cli rotate-key --apply              # 실제 교체 (서버를 먼저 내린다)
```

| 옵션                  | 설명                                                              |
| --------------------- | ----------------------------------------------------------------- |
| `--apply`             | 실제로 다시 암호화한다. 없으면 세기만 한다                        |
| `--batch=500`         | 한 번에 처리할 행 수                                              |
| `--allow-unreadable`  | 어느 키로도 못 여는 값이 있어도 진행(그 값은 그대로 둔다)         |
| `--allow-running`     | 서버 포트가 열려 있어도 멈추지 않는다(**권장하지 않음**)          |

키는 인자로 받지 않습니다(명령 기록 · 프로세스 목록에 남기 때문). 옛 키는 환경 변수 `ENCRYPTION_KEY_OLD` → `ENCRYPTION_KEY` → 입력, 새 키는 `ENCRYPTION_KEY_NEW` → 입력(두 번) 순으로 받습니다. 절차 전체는 [운영 플레이북 — 마스터 키 교체](operations-playbook.md#마스터-키-교체)에 있습니다.

#### `rehash-index` — hash 칸을 판 2 해시로

```bash
entity-cli rehash-index --entity=account           # 미리 보기(엔티티별 옛 해시 행 수 · 다시 쓸 행 수)
entity-cli rehash-index --all --apply              # 모든 hash 칸 엔티티를 다시 쓴다
```

| 옵션          | 설명 |
| ------------- | ---- |
| `--entity=a,b` / `--all` | 대상 엔티티 |
| `--apply`     | 실제로 다시 쓴다. 없으면 세기만 한다. `security.index_hash_version` 이 `2` 가 아니면 거부한다 |
| `--recheck`   | 이미 `h2:` 인 값도 원문에서 다시 계산해 지금 키와 다르면 고친다(해시 키를 바꾼 뒤 · 다른 키의 백업을 되돌린 뒤) |
| `--batch=500` | 묶음 크기(묶음마다 커밋 — 끊기면 다시 돌리면 이어진다) |
| `--show=20`   | 엔티티마다 보여 줄 건너뛴 행 수 |

- 키는 서버와 같이 `INDEX_HASH_KEY` → `ENCRYPTION_KEY` 순으로 환경 변수에서 읽습니다. 키 지문이 `configs/keys/index-hash-key.fp` 와 다르면 멈춥니다(`--recheck` 일 때만 진행).
- 원문은 data blob(복호화)에서, `index_table_only` 엔티티는 같은 `path` 의 encrypt 칸에서 얻습니다. 원문으로 만든 옛 해시가 저장 값과 다르면(`MISMATCH`) · 원문이 없으면(`NO-SOURCE`) · unique 값을 다른 행이 쥐고 있으면(`CONFLICT`) 그 행은 건드리지 않고 목록으로 보여 줍니다.
- 서버가 떠 있어도 됩니다 — 읽은 값 그대로일 때만 덮고, 행의 `updated_time` 은 그대로 둡니다. 자세한 것은 [암호화 가이드 — hash 필드 처리](../security/encryption-guide.md#33-hash-필드-처리).

---

## 관련 문서

- [Commercial Policy](commercial-policy.md)
- [Operations Playbook (운영 플레이북)](operations-playbook.md)
- [Prefork 벤치마크 가이드](prefork-benchmark-guide.md)

## 다음 문서

- [시작하기](../setup/getting-started.md)
- [설정](../setup/config-guide.md)
- [API 라우트](../api-routes/api-routes.md)
- [목록으로 돌아가기](../README.md)
