# 라이선스 비밀키 TPM 봉인 — 선택 기능

## 왜

데이터는 라이선스 `secret_key` 로 암호화하고, license 행은 `ENCRYPTION_KEY`(마스터 키)로 암호화한다.
그래서 DB 와 마스터 키가 함께 새면 license 행을 풀어 모든 라이선스 데이터가 풀린다.

이 기능을 켜면 license 행에는 평문 `secret_key` 대신 `secret_key_sealed` 만 둔다.

| 봉인 | 푸는 것 | 쓰임 |
| --- | --- | --- |
| `tpm.<서버>` | 그 서버 TPM(TPM2 sealed object, FixedTPM · 소유자 SRK 아래) | 평소 |
| `recovery` | 오프라인 복구 개인키(RSA-4096 OAEP-SHA256) — 서버에는 공개키만 있다 | TPM 고장 · 서버 이전 · 대기 서버 |

- DB · 마스터 키 · `.env` · 백업이 모두 새도 이 서버 TPM 이나 오프라인 개인키 없이는 `secret_key` 를 얻지 못한다.
- TPM 안의 봉인 열쇠(SRK)는 TPM 밖으로 나오지 않는다.
- 막지 못하는 것: 돌고 있는 서버의 root · ES 프로세스를 빼앗긴 경우. TPM 에 풀어 달라고 하거나 메모리의 키를 읽을 수 있다.
- PCR 에 묶지 않는다. 커널 · 펌웨어 갱신 뒤에도 풀려야 한다.
  TPM 을 초기화(clear)하면 SRK 가 바뀌므로, 복구 키로 다시 봉인한다.

## 같이 바뀌는 것(켜고 끄는 것과 상관없이)

- license 조회 응답(get · list · query · 이력)에서 `secret_key` · `secret_key_sealed` 를 뺀다.
  비밀키는 ES 안에서만 쓴다.
- license 업데이트 패치의 `secret_key` · `secret_key_sealed` 는 무시한다.
  키가 바뀌면 그 라이선스 데이터를 다시는 못 푼다.
- 비밀키가 없는 license 행은 쓰지 않는다(오류).

## 호환

- `configs/auth/license-seal.json` 이 없거나 `enabled: false` 면 봉인하지 않는다(예전과 같다).
- 켜져 있어도 평문 행은 그대로 읽는다. 그 행을 다음에 쓸 때, 또는 `license-seal --apply` 로 봉인한다.
- 봉인한 행이 있는 채로 끄면 그 라이선스 데이터를 못 푼다. 끄기 전에 `license-unseal --apply` 를 한다.

## 설정 — `configs/auth/license-seal.json`

| 칸 | 뜻 |
| --- | --- |
| `enabled` | 켜기 |
| `host` | 봉인에 붙는 이 서버 이름(비우면 hostname) |
| `tpm_device` | 기본 `/dev/tpmrm0` |
| `recovery_public_key` | 복구 공개키 PEM. configs 기준 상대 경로이며 기본은 `keys/license-recovery.pub.pem` |

ES 실행 계정은 TPM 장치를 열 수 있어야 한다(`tss` 그룹). 켜져 있는데 TPM 이나 공개키가 없으면 ES 는 시작하지 않는다.

## 명령

```
entity-cli license-seal-keygen --private=<파일>   # 복구 키 쌍 — 개인키는 오프라인으로 옮기고 서버에서 지운다
entity-cli license-seal-check                      # 행마다 plain/sealed · 봉인 서버 · 이 TPM 에서 풀리는지
entity-cli license-seal [--apply]                  # 평문 → 봉인(옛 이력 · 대기열의 평문도 봉인 값으로)
entity-cli license-reseal --recovery-key=<파일> [--apply]  # 이 서버 TPM 봉인 더하기(새 서버 · TPM 초기화 뒤)
entity-cli license-unseal [--recovery-key=<파일>] [--apply] # 봉인 → 평문(기능 끄기 전)
```

## 옮기는 순서

1. `license-seal-keygen` 으로 키 쌍을 만든다. 개인키는 비밀번호 관리자로 옮기고 서버에서 지운다.
2. `license-seal.json` 을 켜고 ES 를 재기동한다. 새 license 는 이때부터 봉인으로 저장된다.
3. `license-seal-check` 로 대상을 본 뒤 `license-seal --apply` 를 한다.
4. `license-seal-check` 에서 모든 행이 `sealed unseal_ok=true` 인지 본다.
5. 복구 연습: 개인키를 잠깐 가져와 `license-unseal --recovery-key=…` 를 드라이런으로 돌린다.
   봉인 전 백업(옛 DB 덤프)에는 평문이 남아 있다. 보관 기한이 지나 지워질 때까지는 그 백업이 약점이다.

## 조직마다 라이선스 · 공용 표 (`platform_license`)

조직(테넌트)마다 라이선스를 하나씩 두면 그 조직 데이터는 그 라이선스 키로 암호화되고, ES 는 요청 라이선스로 행을 거른다.
계정 · 소속 · 세션처럼 조직을 넘나드는 표는 엔티티 설정에 `"platform_license": true` 를 두고, server.json 에
`"platform_license_seq": <공용 라이선스>` 를 둔다.

- 공용 표는 요청 라이선스 · 본문 `license_seq` 와 상관없이 공용 라이선스로 읽고 쓴다.
- 조직 표가 공용 표를 FK 로 가리켜도 공용 라이선스에서 찾는다.
- 공용 표 행을 완전 삭제할 때 역참조 검사는 모든 라이선스의 자식을 본다.
- `platform_license_seq` 가 0 이거나 없으면 이 표시는 무시된다(예전과 같다).

## 행 키 모드 (`license_row_keys`)

여러 조직을 한 화면에 모아 보는 서비스(업무함)는 요청 라이선스로 행을 거르면 다른 조직 행이 사라진다.
server.json 에 `"license_row_keys": true` 를 두면, 라이선스는 행을 거르는 조건이 아니라 **그 행의 키를 고르는 값**이 된다.

- 읽기 · 삭제 · FK · 역참조 검사는 요청 라이선스로 거르지 않는다. 행마다 그 행의 라이선스 키로 푼다.
  공용 표(`platform_license`)는 그대로 공용 라이선스로만 본다.
- 수정은 행의 라이선스를 지킨다. 본문에 다른 `license_seq` 가 와도 무시한다(옮기기는 `relicense`).
- 새 행은 본문 `license_seq`, 없으면 요청 라이선스로 넣는다. 앱이 그 행의 주인 조직 라이선스를 본문에 싣는다.
- 검색(`search: true`)은 라이선스를 모르면, 그 엔티티 검색 표에 행이 있는 라이선스마다 토큰을 만들어 함께 맞춘다(목록은 60초 메모).
- 거르기는 앱이 조직 · 작업공간 · 본인 조건으로 한다. ES 는 행마다 다른 키로 암호화할 뿐이다.
- 끄면(없으면) 예전과 같다.
