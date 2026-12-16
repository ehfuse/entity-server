# Operations Playbook (운영 플레이북)

## 초기 배포

1. `configs/database.json` 설정
2. `.env` 설정 (`ENCRYPTION_KEY` 필수. `JWT_SECRET` 이 비면 JWT 가 꺼진 채 기동한다)
3. `npm install -g entity-server` 설치 (postinstall이 자동으로 바이너리 다운로드)
4. `entity-cli reset-all --apply`로 초기 엔티티/시드 생성

## 주기 운영 커맨드

- 스크립트 옵션/전체 사용법: [Scripts Guide](scripts-guide.md)
- `백필(backfill)`은 이미 저장된 기존 데이터를 다시 읽어서, 누락된 인덱스/파생 데이터를 채워 넣는 작업입니다.

| 작업                 | 명령                                                      |
| -------------------- | --------------------------------------------------------- |
| 전체 재초기화        | `entity-cli reset-all --force`                            |
| 단일 엔티티 재생성   | `entity-cli init-entity --entity=account --reset --apply` |
| 인덱스 전체 동기화   | `./scripts/sync.sh --all --apply`                         |
| 인덱스 + 데이터 백필 | `./scripts/sync.sh --all --apply --with-data`             |
| 히스토리 정리        | `entity-cli cleanup-history --apply`                      |
| 엔티티 JSON 정규화   | `./scripts/normalize-entities.sh --apply`                 |
| 백업 세션 목록 · 복원 | `entity-cli backup-list` · `entity-cli restore --session=<id> --mode=merge --dry-run` |
| 보관 기간 지난 하드 삭제 행 파기 | `POST /v1/admin/trash/purge` (평소에는 워커가 한 시간마다) |
| 마스터 키 교체       | `entity-cli rotate-key` → `entity-cli rotate-key --apply` |

## 장애 대응 체크리스트

| 증상                  | 점검                                              |
| --------------------- | ------------------------------------------------- |
| 조회 누락/조건 불일치 | `sync.sh --with-data`로 인덱스/검색용 데이터 백필 |
| 히스토리 과적재       | `cleanup-history.sh` 실행 + `history_ttl` 점검    |
| 암복호화 오류         | `ENCRYPTION_KEY`/license secret_key 정합성 확인   |
| 성능 저하             | index 필드 재검토, cache 설정 확인                |
| 로그인이 429          | 같은 이메일로 1분에 10번 틀리면 5분 동안 그 이메일의 로그인을 받지 않는다(맞는 비밀번호도). 5분 뒤 풀린다 — 설정으로 바꿀 수 없다 |
| 토큰 갱신이 401 / 세션 복원이 `authenticated: false` | 토큰 갱신은 로그인과 같은 기준으로 계정 상태(`active` 가 아니면 거부)와 라이선스 만료를 본다. 계정 `status` 와 라이선스 만료일 확인 |
| 서버가 `rotation in progress` 로 안 뜸 | 키 교체가 끝나지 않았다 — 같은 옛 키 · 새 키로 `entity-cli rotate-key --apply` 를 다시 돌려 끝낸다 |
| 웹훅이 안 감          | `entity_webhook_outbox` 의 `state` · `attempt_count` · `last_error` 확인, 내부 주소면 `server.json` `webhook_allow_hosts` |
| 실수로 하드 삭제      | `GET /v1/admin/trash` 로 찾아 `POST /v1/admin/trash/:seq/restore` (보관 기간 안에서만) |
| 썸네일 · PDF 변환이 느리거나 413 · 503 | 아래 "이미지 · PDF 워커" 의 상한 확인 |

## 안전 수칙

- 운영에서 `reset-all --force`는 백업 후에만 사용
- `with-data`는 데이터량이 크면 배치 윈도우에서 실행
- 문서화되지 않은 임의 SQL 수정보다 `sync.sh` 우선
- 엔티티 설정 PUT(`PUT /v1/admin/:entity/config`)으로 인덱스를 바꾸면 **그 요청 안에서 바로 재색인**한다 — 큰 표에서는 오래 걸리므로 한가한 시간에 한다
- index-only 엔티티는 재색인할 수 없다(400 으로 거부, 데이터는 그대로) — 원본 data 표가 없다
- data 표가 비어 있는데 idx 표에 행이 있으면 재색인을 거부한다(인덱스를 통째로 잃지 않게)

## 하드 삭제 보존 표

하드 삭제한 행은 지우기 직전에 보존 표 `entity_trash`(DB 그룹마다 하나, 처음 쓸 때 만들어진다)로 옮겨지고, 보관 기간이 지나면 거기서도 지워진다. 하드 삭제 이력(DELETE_HARD)은 이력 표에 남기지 않는다.

| 항목        | 내용                                                                                             |
| ----------- | ------------------------------------------------------------------------------------------------ |
| 보관 일수   | 엔티티 설정 `trash_days`. 없으면 `hard_delete: true` 엔티티는 0(보존 안 함), 그 밖(요청이 `?hard=true`)은 30일 |
| 자동 파기   | 이력 대기열 워커가 한 시간마다 기간 지난 행을 지운다                                             |
| 목록        | `GET /v1/admin/trash?entity=<이름>&license_seq=<번호>&limit=<수>` — 행 내용은 싣지 않는다        |
| 복구        | `POST /v1/admin/trash/:seq/restore?entity=<이름>` — 그 번호의 행이 이미 있거나 unique 값이 다시 쓰였으면 409 |
| 지금 파기   | `POST /v1/admin/trash/purge` — 기간 지난 것만                                                    |
| 권한        | `admin:trash`. 사용자 토큰은 자기 라이선스의 것만 보고 복구한다(서명된 API 키는 전부)            |
| 즉시 파기   | 삭제 요청에 `?purge=true` — 보존 표에 남기지 않는다. 서명된 API 키 또는 `entity:purge` 권한       |

알아 둘 것:

- 외래 키 CASCADE 로 함께 지워지는 하위 행, 관리 API 의 `reset` · `truncate` · `drop`, 재색인의 TRUNCATE 는 보존 표를 거치지 않는다.
- 복구는 훅을 돌리지 않는다 — `after_delete` 로 줄인 수(댓글 수 등)는 복구 뒤 다시 센다.
- 보존 표는 백업(`raw-v2`)에 들어가지 않는다. 첨부 파일 삭제는 스토리지 GC 의 유예를 따른다(보존 기간과 맞춰져 있지 않다).

## 웹훅 대기열

after_* 웹훅(`type: webhook`)은 쓰기와 같은 트랜잭션에서 DB 대기열 `entity_webhook_outbox` 에 적히고, 워커(2초 주기)가 꺼내 보낸다. 커밋되면 반드시 남고, 되돌려지면 함께 사라진다.

- 실패하면 10초 · 30초 · 2분 · 10분 · 30분 · 1시간 · 2시간 간격으로 다시 보내고, 8번째 실패에 `state = 'dead'` 로 남긴다(`last_error` 에 사유).
- 본문(저장한 행의 값)은 마스터 키로 잠겨 있다 — 표를 직접 읽어도 내용은 보이지 않는다. 키 교체 도구가 이 표도 다룬다.
- 내부 대역 주소는 기본으로 막힌다. 같은 기계의 앱 서버로 보내려면 `server.json` 의 `webhook_allow_hosts` 에 `"호스트:포트"` 를 적는다([설정 가이드](../setup/config-guide.md#webhook_allow_hosts)). 막힌 주소의 행은 `pending` 으로 남아 시도 수만 는다.
- 점검: `SELECT seq, entity_name, state, attempt_count, next_attempt_time, last_error FROM entity_webhook_outbox ORDER BY seq DESC LIMIT 50;` — `dead` 행은 자동으로 다시 보내지 않으니 원인을 고친 뒤 직접 처리한다.

## 이미지 · PDF 워커

이미지 처리(방향 보정 · 썸네일)와 PDF 변환은 서버 밖의 워커 프로세스가 맡는다(`storage.json` 의 `worker` — [설정 가이드](../setup/config-guide.md#storage-worker)).

| `worker.mode`  | 동작                                                                                                  |
| -------------- | ----------------------------------------------------------------------------------------------------- |
| `child` (기본) | 서버가 기동 때 자기 자신을 `entity-server worker --socket=<경로>` 자식으로 띄운다. 소켓은 임시 폴더에 서버 프로세스 번호로 만든다. 죽으면 다시 띄우고(1초 ~ 30초 간격), 서버가 죽으면 자식도 함께 죽는다 |
| `shared`       | `worker.socket` 의 공용 워커 하나를 여러 서버가 함께 쓴다                                             |
| `inline`       | 서버 프로세스 안에서 처리한다                                                                         |

- **워커에 닿지 못하면(소켓 오류 · 프로토콜 판 불일치) 그 요청은 서버 안에서 처리한다.** 워커가 내려가 있어도 올리기 · 변환은 된다(경고 로그만 남는다). 공용 워커가 아직 안 떠 있어도 서버는 뜬다.
- 워커는 설정 · DB · `.env` 를 읽지 않는다 — 바이트를 받아 바이트를 돌려줄 뿐이다. 스토리지 쓰기는 서버가 한다.
- `child` 의 `memory_limit_mb`(기본 768)는 `GOMEMLIMIT` 목표치일 뿐 딱 끊는 한도가 아니다. 실제 상한은 화소 상한과 동시 처리 수가 만든다. 공용 워커는 systemd `MemoryMax` 로 끊는다.
- 서버가 여러 개 도는 기계에서는 `child` 면 워커도 서버 수만큼 뜬다 — `shared` 로 하나만 둔다.

처리 상한(워커 방식과 무관):

| 대상      | 상한                                                                                              |
| --------- | ------------------------------------------------------------------------------------------------- |
| 큰 그림   | 1억 화소를 넘으면 방향 보정 · 썸네일을 건너뛰고 원본 그대로 저장한다. 동시 디코드 2장             |
| PDF 변환  | 한 요청의 "쪽수 × dpi²" 상한(300dpi 60쪽 · 600dpi 15쪽 · 1200dpi 3쪽) — 넘으면 413. 변환 60초 제한, 동시 2건(자리가 20초 안에 안 나면 503) |

### 공용 워커 systemd 유닛 예시

```ini
# /etc/systemd/system/entity-media-worker.service
[Unit]
Description=Entity Server shared media worker (image / PDF)
After=network.target

[Service]
Type=simple
User=entity-media
Group=entity-media
# /run/entity-media 를 만들고 서비스가 내려가면 지운다
RuntimeDirectory=entity-media
RuntimeDirectoryMode=0750
ExecStart=/opt/entity-server/bin/entity-server worker --socket=/run/entity-media/worker.sock
Restart=always
RestartSec=1
# 딱 끊는 메모리 한도. GOMEMLIMIT 는 그보다 낮게 잡아 GC 가 먼저 일하게 한다
MemoryMax=1G
Environment=GOMEMLIMIT=768MiB
NoNewPrivileges=true

[Install]
WantedBy=multi-user.target
```

각 서버의 `configs/storage.json`:

```json
{
    "worker": { "mode": "shared", "socket": "/run/entity-media/worker.sock" }
}
```

- 워커는 소켓 파일 권한을 `0660` 으로 만든다 — **소켓의 소유 계정과 그룹만 붙을 수 있다.** 서버들이 워커와 다른 계정으로 돈다면 그 계정들을 워커의 그룹(`entity-media`)에 넣는다(`usermod -aG entity-media <서버 계정>` 뒤 서버 재시작). 소켓 폴더(`/run/entity-media`)도 그 그룹이 들어갈 수 있어야 한다(`RuntimeDirectoryMode=0750`).
- 소켓에 닿을 수 있으면 그림 · PDF 처리를 시킬 수 있으니 그룹은 엔티티 서버 계정으로만 채운다.
- 같은 소켓에 워커가 이미 떠 있으면 두 번째 워커는 뜨지 않는다. `pdftoppm`(PDF 변환)은 워커가 도는 계정의 PATH 에 있어야 한다.
- 서버 바이너리를 올릴 때는 공용 워커도 같은 바이너리로 재시작한다 — 프로토콜 판이 다르면 서버가 워커를 쓰지 않고 안에서 처리한다.

## 마스터 키 교체

`ENCRYPTION_KEY` 를 바꿀 때는 `entity-cli rotate-key` 를 쓴다. 옛 키로 잠긴 값을 모두 새 키로 다시 잠근다.

절차:

1. **백업을 뜨고 서버를 내린다.** 서버 포트가 열려 있으면 `--apply` 를 거부한다(돌고 있는 서버가 옛 키로 계속 쓰기 때문).
2. 미리 보기: `ENCRYPTION_KEY_NEW=<새 키> entity-cli rotate-key` — 아무것도 쓰지 않고 표 · 칸별로 바꿀 값 수를 센다. 옛 키는 `ENCRYPTION_KEY_OLD` → `ENCRYPTION_KEY`(.env) → 입력 순으로, 새 키는 `ENCRYPTION_KEY_NEW` → 입력(두 번) 순으로 받는다. 키는 인자로 받지 않는다.
3. 교체: 같은 명령에 `--apply`.
4. 끝나면 도구가 안내하는 대로: 새 키를 서버가 읽는 곳(`.env` · 자격 증명 저장소)에 넣고 서버 밖에 사본을 둔다 → 캐시 저장소를 비우고 서버를 올린다 → **새 백업을 뜬다**(교체 전 `raw-v2` 백업은 옛 키로만 읽힌다 — 그 백업을 두는 동안 옛 키도 보관한다).

무엇을 바꾸나:

- `license` 와 라이선스 범위가 아닌 엔티티의 data blob · encrypt 인덱스 칸 · 이력 스냅숏(`data_snapshot` · `idx_snapshot`), 이력 대기열 · 하드 삭제 보존 표 · 웹훅 대기열에 든 같은 값, 그 엔티티들의 검색 토큰(다시 계산), 키 지문 `configs/keys/encryption-key.fp`.
- 라이선스 범위 엔티티의 값은 라이선스의 `secret_key` 로 잠겨 있어 건드리지 않는다(`secret_key` 가 든 `license` 행은 바뀐다). `_hash` 칸 · 비밀번호 해시 · JWT 서명 키 · 백업 암호 · 패킷 키는 마스터 키와 무관하다.
- 엔티티 설정으로 대상을 고르지 않고 모든 `entity_data_*` · `entity_idx_*` · `entity_history_*` 표(`_legacy_` 표 포함)를 훑는다. `updated_time` 은 건드리지 않는다.

안전장치:

- `--apply` 없이는 세기만 한다. 옛 키가 지문 파일과 맞지 않으면 멈춘다.
- 어느 키(옛 키 · 새 키 · 라이선스 키)로도 못 여는 값이 있으면 멈춘다(`--allow-unreadable` 로 그 값은 둔 채 진행).
- 교체 중에는 `configs/keys/rotation-in-progress` 가 놓이고, 이 파일이 있으면 **서버가 뜨지 않는다.** 도중에 끊기면 같은 두 키로 같은 명령을 다시 돌리면 이어서 끝낸다(다른 키로는 거부).
- 쓰기 전에 새 키로 다시 풀어 원문과 같은지 보고, 끝나면 옛 키 값이 남지 않았는지 다시 훑은 뒤 지문을 새 키로 바꾼다.

한계: NoSQL 저장소는 다루지 않는다. 복제 서버는 따라 바뀌지만 별도 사본(다른 서버의 덤프 등)은 바뀌지 않는다. 라이선스의 `secret_key` 자체를 바꾸는 도구는 아니다.

## 백업 · 복원

형식과 설정은 [백업 가이드](../extensions/backup-guide.md), 명령은 [Scripts Guide — `restore`](scripts-guide.md#cli-direct)에 있다. 운영에서 기억할 것만 적는다.

- 백업(`raw-v2`)은 엔티티의 표를 행 그대로 담는다 — **복원하려면 같은 `ENCRYPTION_KEY` 가 필요하다.** 키를 바꿨으면 새 백업을 뜬다.
- 복원 모드는 `merge`(기본 — 없는 행만) · `overwrite`(있는 행도 백업 값으로) · `clean`(비우고 넣기) 세 가지다. 먼저 `--dry-run` 으로 본다.
- 백업에 들어가지 않는 표: 엔티티 이름 등록 표 `entities`, 이력 대기열 `entity_history_outbox`(백업 시점에 대기 중이던 이력은 빠진다), `entity_maintenance_state`, 하드 삭제 보존 표 `entity_trash`.
- 복원할 표가 먼저 있어야 한다(빈 DB 에는 스키마 동기화부터). 시각 칸은 DB 연결 시간대의 값으로 옮겨지므로 시간대 설정이 다른 서버로 되돌리면 어긋난다.

## 스키마 동기화가 남기는 것

스키마 동기화 · 설정 저장은 값이 들어 있는 칼럼 · 표를 지우지 않는다. 남은 것은 확인한 뒤 손으로 정리한다.

| 남는 것                       | 언제                                                       | 정리                                              |
| ----------------------------- | ---------------------------------------------------------- | ------------------------------------------------- |
| `<표>_legacy_<날짜>` 표       | 엔티티를 index-only 로 바꿀 때 data · history 표를 DROP 하지 않고 이름만 바꾼다(같은 날 또 생기면 시각까지 붙는다) | 내용이 필요 없음을 확인한 뒤 `DROP TABLE`         |
| 설정에 없는 idx 칼럼          | 설정에서 뺀 인덱스 필드의 칼럼에 값이 있으면 지우지 않고 NULL 허용으로 남긴다(값이 없으면 지운다) | 필요 없음을 확인한 뒤 `ALTER TABLE … DROP COLUMN` |

- 재색인은 설정에 없는 칼럼의 값, 소프트 삭제 행의 idx 행, encrypt 인덱스 칸의 암호문을 떠 두었다가 되돌린다.
- `_legacy_` 표도 마스터 키 교체의 대상이다 — 지우지 않고 두는 동안에도 키 교체 뒤 읽힌다.

---

## 관련 문서

- [Commercial Policy](commercial-policy.md)
- [Prefork 벤치마크 가이드](prefork-benchmark-guide.md)
- [Scripts Guide (스크립트 가이드)](scripts-guide.md)

## 다음 문서

- [설정](../setup/config-guide.md)
- [엔티티 설정](../data/entity-config-guide.md)
- [API 라우트](../api-routes/api-routes.md)
- [목록으로 돌아가기](../README.md)
