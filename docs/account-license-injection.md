# ES 계정·라이선스 자동 주입 설계

## 개요

ES(Entity Server)는 쓰기 작업(Insert, Update, Delete)에서 `license_seq`, `created_by`, `updated_by` 를 자동으로 주입한다.
이 값들은 data BLOB 이 아닌 **data 테이블의 별도 DB 컬럼**에 저장된다.

---

## 인증 흐름

```
프런트 → AS(entity-app-server) → ES(entity-server)
```

1. **프런트 → AS**: Bearer JWT 토큰으로 인증.
2. **AS**: JWT 를 검증하여 `req.account` 를 구성하고, ES 요청 시 서명(HMAC)된 요청에 `X-Account-Seq` 헤더를 실어 보낸다. 요청 컨텍스트(로그인 토큰)의 라이선스가 계정 행의 소속과 다를 수 있으면 `X-License-Seq` 도 함께 싣는다. Bearer JWT 는 ES 로 직접 전달하지 않는다.
3. **ES (JWT 경로)**: JWT 인증 미들웨어에서 `claims.Subject` → `account_seq`, `claims.LicenseSeq` → `jwt_license_seq` 를 `c.Locals()` 에 저장한다.
4. **ES (HMAC 경로)**: `X-Account-Seq`(없으면 `X-Acting-User-Seq`) 헤더를 읽어 `account_seq` 를 설정한다. `X-License-Seq` 헤더가 있으면 그 값을, 없으면 `AccountLicenseResolver` 콜백으로 계정의 `license_seq` 를 내부 조회하여 `jwt_license_seq` 에 설정한다.

`X-Account-Seq` · `X-License-Seq` 헤더는 **API 키 인증으로 확정된 요청에서만** 읽는다 — `/v1/entity/*` · `/v1/admin/*` · `/v1/transaction/*` 에서는 서명이 검증된 요청, 그 밖의 경로에서는 등록된 키의 요청이다. 사용자 토큰(JWT) 요청이 이 헤더를 실어도 무시된다.

---

## 필드별 주입 규칙

### license_seq

| 우선순위 | 출처 | 설명 |
|---------|------|------|
| 1 | 페이로드 내 `license_seq` | 요청 본문이 명시한 값. **사용자 토큰(JWT)** 요청에서는 토큰의 라이선스와 같을 때만 받는다(아래) |
| 2 | JWT `jwt_license_seq` | JWT 클레임에 포함된 값 |
| 2 | HMAC `X-License-Seq` 헤더 | AS 가 요청 컨텍스트의 라이선스를 실어 보낸 값 (`jwt_license_seq` 에 설정) |
| 2 | HMAC `AccountLicenseResolver` | `X-License-Seq` 가 없을 때 X-Account-Seq 기반 내부 조회 결과 (`jwt_license_seq` 에 설정) |
| — | 에러 | 위 모두 없으면 에러 반환 (`license_seq is required for entity: …`) |

- `license_scope: true` 이거나 `HasLicenseSeqColumn()` 인 엔티티에만 적용.
- 저장 경로는 페이로드의 `license_seq` 를 인증 컨텍스트의 값보다 먼저 쓴다 — 서명된 API 키(AS · 관리 작업)가 다른 라이선스의 데이터를 만들 때 쓰는 의도된 동작이다.
- **사용자 토큰(JWT) 요청은 페이로드의 `license_seq` 가 토큰의 라이선스와 다르면 `403` 으로 거부한다**(`license_seq does not match the caller's license`). 예외: 호출자의 역할에 `admin:licenses` 권한이 있으면 허용한다. 단건 저장 · 일괄 저장 · 트랜잭션 op 모두 같다. (RBAC 이 꺼진 설치 — `enable_rbac: false` — 에서는 이 검사가 걸리지 않는다.)
- 수정(Update)에서는 페이로드 → 인증 컨텍스트 → 그 행의 현재 값 순으로 정한다.

### created_by

- **항상** 인증 경로(JWT 또는 HMAC+X-Account-Seq)에서 추출한 `account_seq` (`currentAccountSeq`) 를 사용한다.
- 페이로드에 명시된 값이 있어도 **무시**된다.
- **Insert 시에만** 기록된다.
- **API 응답에 포함되지 않는다.** DB 컬럼에만 기록되는 내부 필드이다.

### updated_by

- **항상** 인증 경로(JWT 또는 HMAC+X-Account-Seq)에서 추출한 `account_seq` (`currentAccountSeq`) 를 사용한다.
- 페이로드에 명시된 값이 있어도 **무시**된다.
- **Insert, Update, Delete(soft)** 모두에서 갱신된다.
- **API 응답에 포함되지 않는다.** DB 컬럼에만 기록되는 내부 필드이다.

---

## 작업별 적용 범위

| 작업 | license_seq | created_by | updated_by |
|------|:-----------:|:----------:|:----------:|
| Submit (Insert) | ✅ | ✅ | ✅ |
| Update | ✅ | — | ✅ |
| Delete (Soft) | ✅ (WHERE절) | — | ✅ |
| Delete (Hard) | ✅ (WHERE절) | — | — (보존할 때는 삭제 계정이 보존 표 `entity_trash` 의 `deleted_by` 에 남는다) |
| CompareAndSwap | ✅ | — | ✅ |

---

## 내부 코드 경로

```
[요청] → middleware/auth.go
         [JWT 경로]
           JWT 파싱 → c.Locals("account_seq", accountSeq)
                      c.Locals("jwt_license_seq", claims.LicenseSeq)
         [HMAC 경로 — 서명이 검증된 API 키 요청]
           X-Account-Seq 헤더 → c.Locals("account_seq", seq)
           X-License-Seq 헤더 또는 AccountLicenseResolver(seq) → c.Locals("jwt_license_seq", licSeq)

       → handler/write_guard.go → privilegedWriteReason()   (JWT 요청만)
         본문 license_seq ≠ 토큰 라이선스 → 403 (admin:licenses 예외)

       → handler/handler.go → setServiceContext()
         c.Locals("account_seq") → accountSeqPtr
         → Service.WithRequestContext(ctx, txID, accountSeqPtr)
           → clone.currentAccountSeq = accountSeqPtr

       → Service.Submit() / Update() / Delete()
         s.currentAccountSeq → INSERT created_by, updated_by
                              → UPDATE updated_by
                              → history changed_by
```

### 주요 파일

| 파일 | 역할 |
|------|------|
| `internal/middleware/auth.go` | JWT 파싱, HMAC X-Account-Seq · X-License-Seq 파싱, `c.Locals("account_seq")` 설정 |
| `internal/handler/write_guard.go` | 사용자 토큰의 본문 `license_seq` · `account.rbac_role` 쓰기 검사 |
| `internal/handler/handler.go` | `setServiceContext()` — Locals → Service 전달 |
| `internal/service/entity/service.go` | `currentAccountSeq` 필드, `WithRequestContext()` |
| `internal/service/entity/crud_submit.go` | INSERT — `created_by`, `updated_by` |
| `internal/service/entity/crud_update.go` | UPDATE — `updated_by` |
| `internal/service/entity/crud_delete.go` | DELETE(soft) — `updated_by` |
| `internal/service/entity/history.go` | history — `changed_by` |
| `internal/service/entity/license.go` | `resolveEffectiveLicenseSeq()` — license_seq 우선순위 |
| `cmd/setup_web.go` | `newAccountLicenseResolver()` — HMAC 경로 license_seq 내부 조회 (5분 TTL 캐시) |

---

## 특수 케이스

### 비로그인 요청 (스케줄러, 배치, guest)

- `req.account.seq` 가 없어 AS 에서 요청 전용 클라이언트가 만들어지지 않는다.
- `currentAccountSeq` 가 nil 이므로 `created_by`, `updated_by` 는 NULL 로 저장된다.
- `license_scope` 엔티티는 페이로드에 `license_seq` 를 직접 넣어야 한다. `X-License-Seq` 헤더는 `X-Account-Seq` 가 함께 있을 때만 읽으므로, 계정 없는 요청에서는 대신 쓸 수 없다. 빠뜨리면 `license_seq is required` 오류다(트랜잭션 `submit` 도 같다).

### after_insert 훅 컨텍스트

- `currentAccountSeq` 가 있으면 훅의 `hookCtx.New["account_seq"]` 에 자동 주입된다.
- 이 값은 DB 에 저장되는 것이 아니라 훅 로직에서 참조용으로만 사용된다.

### 트랜잭션 큐

- `Register()` 시 `accountSeq` 를 함께 저장하고, `CommitPendingOps` 에서 일괄 적용한다.
- 사용자 토큰(JWT)은 다른 계정이 연 대기 트랜잭션에 op 를 넣거나 commit · 폐기할 수 없다(`403`). 서명된 API 키(AS)는 한 트랜잭션 안에서 계정 헤더를 바꿔 이어 갈 수 있다.
