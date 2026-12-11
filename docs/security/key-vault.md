# 외부 키 보관 (AWS KMS) — 선택 기능

## 왜

데이터는 라이선스 `secret_key` 로, 라이선스 표는 `ENCRYPTION_KEY` 로 암호화한다. 결국 `ENCRYPTION_KEY` 하나가 뿌리라
그 값과 DB 가 함께 새면(서버 파일 · 키 백업) 모든 라이선스 데이터가 풀린다.

이 기능을 켜면 키 자리(`.env` · TPM 자격 증명 · 키 백업)에는 **KMS 키로 감싼 값**(`kms:aws:<base64>`)만 두고,
ES 는 시작할 때 KMS 를 불러 풀어 **메모리에만** 둔다.

- 감싼 값 · DB · 백업이 모두 새도 KMS 를 부를 권한 없이는 풀 수 없다.
- IAM 정책에 `aws:SourceIp` 를 걸면 그 권한도 서버 IP 밖에서는 쓸 수 없다.
- 키를 푼 기록이 서버 밖(CloudTrail)에 남는다. 이상하면 KMS 키를 끄는 즉시 새 시작이 막힌다.
- 감싼 값은 변수 이름에 묶인다(암호화 문맥 `entity-server-env=<이름>`). 다른 변수 자리로 옮기면 풀리지 않는다.
- 막지 못하는 것: 돌고 있는 서버 자체를 빼앗긴 경우. 프로세스 메모리에 푼 키가 있다.

## 호환

- `configs/auth/key-vault.json` 이 없거나 `enabled: false` 면 아무것도 하지 않는다(예전과 같다).
- 켜져 있어도 평문 값은 그대로 받는다. 변수 하나씩 옮겨도 된다.
- 감싼 값인데 꺼져 있으면 시작을 멈춘다. 그 글자를 키로 쓰면 엉뚱한 키로 데이터를 쓰게 된다.
- 푼 키로 기존 지문 검사(`configs/keys/encryption-key.fp`)를 그대로 한다. 데이터 재암호화는 없다 — 키 값 자체는 같다.

## 설정 — `configs/auth/key-vault.json`

| 칸 | 뜻 |
| --- | --- |
| `enabled` | 켜기 |
| `provider` | `aws-kms` 만 |
| `region` | KMS 키 리전(예: `ap-northeast-2`) |
| `key_id` | 감쌀 때 쓰는 KMS 키(ARN 또는 `alias/…`). 풀 때 적혀 있으면 그 키인지도 확인한다 |
| `env` | 풀 환경 변수 이름들. 비우면 `ENCRYPTION_KEY`, `BACKUP_ENCRYPT_KEY` |
| `endpoint` | 선택 — VPC 엔드포인트 등 |
| `timeout_sec` | KMS 한 번 부르는 시간 제한(기본 10) |

AWS 자격 증명은 SDK 기본 순서를 따른다(`AWS_ACCESS_KEY_ID` · `AWS_SECRET_ACCESS_KEY` 환경 변수 등).
IAM 사용자에게는 그 KMS 키의 `kms:Decrypt` 만 준다. `kms:Encrypt` 는 감쌀 때만 잠깐 준다.
조건 `aws:SourceIp = <서버 IP>` 를 함께 건다.

## 옮기는 순서

1. KMS 대칭 키를 만들고, 위 권한의 IAM 사용자를 만든다.
2. `key-vault.json` 을 `enabled: true` 로 둔다. 이 상태로도 평문 키로 그대로 뜬다.
3. `entity-cli keyvault-wrap --env=ENCRYPTION_KEY` 가 감싼 값을 찍는다. 그 값을 키 자리에 넣는다.
   `BACKUP_ENCRYPT_KEY` 도 같은 방법으로 감싼다.
4. ES 를 재기동한다. `entity-cli keyvault-check` 에 `wrapped → unwrapped OK` 가 나오는지 본다.
5. 평문 키는 오프라인 비상 보관 한 곳에만 남긴다. KMS 키나 AWS 계정을 잃으면 그것 말고는 되살릴 길이 없다.

되돌리기: 키 자리에 평문 값을 다시 넣고 `enabled: false`.
