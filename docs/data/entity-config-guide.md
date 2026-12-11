# Entity Config Guide (엔티티 설정 가이드)

## 최소 예시

```json
{
    "name": "user",
    "description": "사용자 기본 정보",
    "fields": {
        "email": {
            "index": true,
            "comment": "사용자 이메일",
            "type": "email",
            "required": true,
            "unique": true
        },
        "name": {
            "index": true,
            "comment": "사용자명",
            "type": "varchar(100)",
            "required": true,
            "encrypt": true,
            "search": true
        },
        "status": {
            "index": true,
            "comment": "상태",
            "type": ["active", "inactive"],
            "default": "active"
        },
        "bio": {
            "comment": "자기소개",
            "type": "text"
        }
    },
    "reset_defaults": [
        {
            "email": "admin@example.com",
            "name": "Admin"
        }
    ],
    "history_ttl": 1095
}
```

## 전체 예시

모든 설정 키를 사용한 예시입니다.

```json
{
    "name": "user",
    "description": "사용자 계정",
    "enabled": true,

    "fields": {
        "email": {
            "index": true,
            "comment": "이메일",
            "type": "email",
            "required": true,
            "unique": true,
            "hash": true
        },
        "name": {
            "index": true,
            "comment": "사용자명",
            "type": "varchar(100)",
            "required": true
        },
        "status": {
            "index": true,
            "comment": "계정 상태",
            "type": ["active", "inactive", "suspended"],
            "default": "active"
        },
        "role": {
            "index": true,
            "comment": "역할",
            "type": "varchar(50)",
            "default": "member"
        },
        "event_seq": {
            "index": true,
            "comment": "관련 일정 seq"
        },
        "joined_at": {
            "index": true,
            "comment": "가입일시",
            "nullable": false
        },
        "bio": {
            "comment": "자기소개",
            "type": "text",
            "required": true
        },
        "profile_image_url": {
            "comment": "프로필 이미지 URL",
            "type": "string"
        },
        "extra_data": {
            "comment": "추가 데이터",
            "fields": {
                "theme": {
                    "type": ["light", "dark"],
                    "default": "light"
                }
            }
        }
    },

    "unique": [["event_seq", "email"]],
    "indexes": [["role", "status"]],

    "fk": {
        "event_seq": "calendar_events.seq"
    },

    "reset_defaults": [
        {
            "email": "{{DEFAULT_EMAIL}}",
            "name": "Admin",
            "role": "admin",
            "status": "active"
        }
    ],

    "history_ttl": 1095,
    "license_scope": true,
    "optimistic_lock": true,
    "hard_delete": false,
    "trash_days": 30,
    "default_limit": 20,
    "max_limit": 1000,
    "compress": false,
    "db_group": "development",

    "cache": {
        "enabled": true,
        "ttl_seconds": 300
    }
}
```

## 동작 요약

엔티티 데이터는 **자유 형식 JSON**입니다. `fields` 설정은 DB 컬럼이나 필드를 강제로 생성하지 않으며, submit 시 검증·색인용 힌트 역할만 합니다.

| 기능          | 설명                                                                           |
| ------------- | ------------------------------------------------------------------------------ |
| Data 저장     | **자유 형식 JSON blob** (암호화) — `fields`에 없는 키도 그대로 저장됨          |
| Index 저장    | submit 시 `index: true` 필드 값이 있으면 인덱스 테이블에 저장, **없으면 스킵** |
| History 저장  | 액션별 `data_snapshot` 저장                                                    |
| List 필터     | index 테이블 기반 조건 검색                                                    |
| `fields` 검증 | submit 데이터에 해당 키가 **있을 경우에만** 타입·enum·필수 여부를 검사         |

> **핵심**: 엔티티에 어떤 JSON 키를 저장할지는 클라이언트가 자유롭게 결정합니다. `fields`는 그 중에서 색인(`index: true`)하거나 검증하고 싶은 필드를 선언하는 선택적 힌트입니다.

## enabled

엔티티별 사용 여부를 `enabled`로 제어할 수 있습니다.

```json
{
    "name": "legacy_entity",
    "enabled": false,
    "fields": {
        "name": { "index": true }
    }
}
```

- 기본값: `true` (생략 시 사용)
- `enabled=false`인 엔티티는 로드 대상에서 제외됩니다.
- API 호출 시 비활성 엔티티는 사용 불가(설정 없음과 동일하게 처리)됩니다.

## fields 통합 형식

`fields`는 인덱스 필드와 데이터 필드를 하나의 블록에서 선언합니다. 인덱스 필드는 `"index": true`를 추가합니다.

### 인덱스 필드만 있는 경우

```json
{
    "fields": {
        "email": { "index": true },
        "name": { "index": true },
        "status": { "index": true }
    }
}
```

### 인덱스 + 데이터 필드 통합 (권장)

```json
{
    "fields": {
        "email": {
            "index": true,
            "comment": "사용자 이메일",
            "type": "varchar(255)",
            "required": true,
            "unique": true,
            "hash": true
        },
        "status": {
            "index": true,
            "comment": "상태",
            "type": ["active", "inactive"],
            "default": "active"
        },
        "name": {
            "comment": "사용자명",
            "required": true,
            "encrypt": true,
            "search": true
        },
        "bio": {
            "comment": "자기소개",
            "type": "text"
        }
    }
}
```

### 확장 필드 의미

아래 키들은 `fields.<field>` 내에서 사용합니다.

| 키         | 설명                                                                                                                 |
| ---------- | -------------------------------------------------------------------------------------------------------------------- |
| `index`    | `true`면 인덱스 필드로 동작 (정렬/필터/정확 비교 대상). idx 테이블이 canonical source 이므로 data blob 에는 저장되지 않음 |
| `comment`  | 필드 코멘트                                                                                                          |
| `type`     | 타입 힌트 (문자열 또는 enum 배열)                                                                                    |
| `default`  | 기본값                                                                                                               |
| `required` | `true`면 입력 필수                                                                                                   |
| `nullable` | 인덱스 필드는 생략하면 NULL 허용이고, `false`를 적어야 `NOT NULL` 컬럼이 된다. `required: true` 인덱스 필드의 누락 검사도 `nullable: false`일 때만 걸린다(아래 "동작 규칙") |
| `unique`   | `true`면 단일 필드 유니크. `index` 를 적지 않아도 인덱스 필드가 된다                                                 |
| `hash`     | `true`면 인덱스 값 평문 대신 해시를 `<field>_hash` 컬럼(`VARCHAR(64)`)에 저장 — `security.index_hash_version` 판 1(기본)은 SHA-256, 판 2 는 키를 쓴 `h2:` HMAC([암호화 가이드 §3.3](../security/encryption-guide.md#33-hash-필드-처리)). `index` 를 적지 않아도 인덱스 필드가 된다. `search: true`와 함께 사용할 수 없음 |
| `search`   | `true`면 검색 토큰 테이블에 HMAC 토큰을 저장. 원문 복원은 불가하며 LIKE/키워드 검색용. `hash: true`와 함께 사용할 수 없음 |
| `encrypt`  | `true`면 `<field>_encrypt` idx 컬럼에 암호화 저장. blob 없이 index-only 조회에서 복호 표시 가능                      |
| `no_store` | `true`면 data blob에 저장하지 않고 훅 컨텍스트에만 전달 (data 필드 전용)                                             |
| `path`     | payload 내 중첩 경로를 dot 표기로 지정 (인덱스 필드와 `search: true` 필드)                                           |
| `where`    | 배열 와일드카드(`*`) 경로에서 대상 요소를 필터링하는 조건 객체                                                       |

### idx 필드는 자동으로 blob 에서 제외됨

모든 `index: true` 필드는 **인덱스 테이블(`entity_idx_*`)에만 저장**되며, 암호화된 data blob 에는 포함되지 않습니다. idx 테이블이 해당 필드의 canonical source 입니다.

```json
{
    "name": "device",
    "fields": {
        "device_id": { "index": true, "required": true, "unique": true },
        "status": { "index": true, "default": "active" },
        "rssi": { "index": true, "type": "int" }
    }
}
```

#### 동작

- **Submit/Update**: idx 필드는 인덱스 테이블에만 저장되고, data blob 암호화에서 제외됩니다.
- **Get/List**: 응답에 idx 필드가 자동으로 병합됩니다 (인덱스 테이블에서 조회).
- **History**: history 기록 시 `data_snapshot`(blob) + `idx_snapshot`(idx 필드) 두 스냅샷을 함께 저장하여 완전한 revision 을 보장합니다.
- **Partial update**: idx 필드만 패치하면 ES 가 idx-only fast path 로 처리해 blob 복호/재암호화를 생략합니다.

#### 용도

- 검색/정렬/필터에 쓰이는 모든 필드
- 빈번하게 갱신되는 상태 필드 (온라인/오프라인, 신호 강도 등)
- 복호화 없이 빠르게 조회/필터링이 필요한 메타데이터

> **참고**: 이전 버전의 `index_only` 키는 폐기되었습니다. 모든 idx 필드가 자동으로 동일한 동작을 하므로 별도 키가 필요하지 않습니다. 설정에 `index_only` 키가 남아 있으면 검증 오류가 발생합니다.

### search (검색 토큰)

`search: true`는 원문을 저장하지 않고 검색용 HMAC 토큰만 `entity_search_*` 테이블에 저장합니다. 따라서 `search:true` 필드만으로는 고인명, 계약자명 같은 원문을 응답에 표시할 수 없습니다.

`hash: true`와 `search: true`는 같은 필드에 함께 선언할 수 없습니다. `hash`는 정확 일치 비교용 단일 해시 값이고, `search`는 n-gram 키워드 검색용 토큰 집합이므로 저장 구조와 조회 의미가 다릅니다. 함께 선언하면 엔티티 설정 검증에서 오류가 발생합니다.

```json
{
    "fields": {
        "deceased_name": {
            "search": true,
            "path": "deceasedInfo.name",
            "comment": "고인명 검색용"
        }
    }
}
```

#### 동작

- **Submit/Update**: 필드 값을 토큰화한 뒤 HMAC 해시로 저장합니다.
- **List/Find 조건**: 해당 필드 조건은 검색 토큰 테이블을 통해 매칭합니다.
- **응답 표시**: 검색 토큰은 비가역이므로 원문 표시에는 사용할 수 없습니다.

#### `index: true`와 함께 쓰는 경우

`index: true`와 `search: true`는 함께 사용할 수 있습니다. 이 경우 idx 테이블에는 정렬/필터/정확 비교용 컬럼이 만들어지고, 검색 테이블에는 부분 검색용 토큰이 함께 저장됩니다.

다만 같은 논리 필드에 `search: true`가 있으면 List/Find 조건은 검색 토큰 경로를 우선 사용합니다. 정확 일치 조건과 정렬을 안정적으로 분리해야 하는 필드는 아래처럼 검색 전용 필드를 별도로 두고 `path`로 같은 원문을 바라보게 하는 구성을 권장합니다.

```json
{
    "fields": {
        "customer_name": {
            "index": true,
            "comment": "고객명 정확 비교/정렬용"
        },
        "customer_name_search": {
            "search": true,
            "path": "customer_name",
            "comment": "고객명 부분 검색용"
        }
    }
}
```

### encrypt (복호 가능한 idx 필드)

`encrypt: true`는 해당 필드를 idx 필드로 취급하고, 물리 컬럼명은 `<field>_encrypt`로 생성합니다. 저장값은 data blob 암호화와 같은 키 정책을 사용합니다. `license_scope` 엔티티에서는 해당 행의 `license.secret_key`로 암호화합니다.

```json
{
    "fields": {
        "deceased_name": {
            "search": true,
            "encrypt": true,
            "path": "deceasedInfo.name",
            "comment": "고인명"
        }
    }
}
```

#### 동작

- **Submit/Update**: 원문은 data blob에 중복 저장하지 않고 `<field>_encrypt` idx 컬럼에 암호화 저장합니다.
- **Get/List**: `@indexes` 같은 index-only 조회에서도 idx 값을 복호해 논리 필드명(`deceased_name`)으로 반환합니다.
- **검색/정렬/유니크**: 암호문은 랜덤 nonce를 사용하므로 비교·정렬·유니크 용도에 적합하지 않습니다. 검색이 필요하면 `search:true`를 함께 사용합니다.

#### hash/search/encrypt 선택 기준

| 목적                    | 권장 설정                        |
| ----------------------- | -------------------------------- |
| 정확 일치/중복 검사     | `hash: true`                     |
| 키워드 검색             | `search: true`                   |
| index-only 목록 표시    | `encrypt: true`                  |
| 검색도 하고 표시도 하기 | `search: true` + `encrypt: true` |

`hash: true`와 `search: true`는 함께 사용할 수 없습니다. 정확 일치 보호와 부분 검색이 모두 필요하면 해시 필드와 검색 필드를 분리해 선언합니다.

### no_store (훅 전용 pass-through 필드)

`no_store: true`인 필드는 submit/update 시 **data blob에 저장되지 않습니다**.
훅 컨텍스트(`${new.필드명}`)에는 전달되므로, `after_insert`/`after_update` 훅에서
다른 엔티티로 데이터를 라우팅하는 용도로 사용합니다.

```json
{
    "name": "account",
    "fields": {
        "email": {
            "index": true,
            "hash": true,
            "required": true,
            "unique": true
        },
        "name": { "no_store": true, "comment": "가입 시 user 엔티티로 전달" },
        "phone": { "no_store": true, "comment": "가입 시 user 엔티티로 전달" }
    },
    "hooks": {
        "after_insert": [
            {
                "type": "submit",
                "entity": "user",
                "data": {
                    "account_seq": "${new.seq}",
                    "name": "${new.name}",
                    "phone": "${new.phone}"
                },
                "assign_seq_to": "user_seq"
            }
        ]
    }
}
```

#### 동작

- **Submit/Update**: `no_store` 필드는 검증은 수행되지만, data blob 암호화에서 제외
- **Hook context**: `${new.name}` 등으로 참조 가능 — 다른 엔티티 submit 훅에서 활용
- **Get/List**: data blob에 없으므로 응답에 포함되지 않음

#### 용도

- 가입 시 프로필 정보를 account가 아닌 별도 user 엔티티에 저장
- 한 엔티티의 submit 데이터를 훅을 통해 다른 엔티티로 라우팅
- 민감 정보를 account data blob에 남기지 않고 처리 후 폐기

### path (중첩 경로 인덱싱)

`path`를 사용하면 payload 내 **중첩된 JSON 경로**에서 값을 추출하여 인덱스 필드에 저장할 수 있습니다.
인덱스 필드(`index` · `unique` · `hash` · `encrypt` · `fk`)와 `search: true` 필드에서 사용합니다.

#### dot 표기법

경로는 `.`으로 구분합니다. 배열 인덱스도 지원합니다.

```json
{
    "name": "member",
    "fields": {
        "name": {
            "index": true,
            "path": "basicInfo.name",
            "comment": "data.basicInfo.name 에서 추출"
        },
        "first_role": {
            "index": true,
            "path": "roles.0.name",
            "comment": "data.roles[0].name 에서 추출"
        }
    }
}
```

Submit payload:

```json
{
    "basicInfo": { "name": "홍길동", "age": 30 },
    "roles": [{ "name": "개발자" }, { "name": "디자이너" }]
}
```

결과: `name` 인덱스 → `"홍길동"`, `first_role` 인덱스 → `"개발자"`

#### 와일드카드 + where (배열 필터링)

배열 경로에 `*`를 사용하고 `where` 조건으로 대상 요소를 필터링합니다.
인덱스 필드에서 `*`가 포함된 `path`에는 반드시 `where`를 함께 선언해야 합니다.

```json
{
    "name": "household",
    "fields": {
        "representative_name": {
            "index": true,
            "path": "residents.*.name",
            "where": { "is_representative": true },
            "comment": "대표 세대원 이름"
        }
    }
}
```

Submit payload:

```json
{
    "residents": [
        { "name": "김철수", "is_representative": false },
        { "name": "김영희", "is_representative": true }
    ]
}
```

결과: `representative_name` 인덱스 → `"김영희"` (where 조건에 맞는 첫 번째 요소)

#### where에서 dot 표기법

`where`의 키도 dot 표기법을 지원합니다.

```json
{
    "leader_name": {
        "index": true,
        "path": "members.*.name",
        "where": { "info.role": "leader" }
    }
}
```

위 조건은 `members[i].info.role === "leader"`인 요소의 `name`을 추출합니다.

#### 값 해석 우선순위

인덱스 필드의 값을 결정할 때 다음 순서로 탐색합니다:

1. **index_fields** — payload 루트의 `index_fields` 맵에 해당 필드가 있으면 그 값 사용 (AS hook에서 직접 주입)
2. **루트 필드** — payload 루트에 같은 이름의 키가 있으면 그 값 사용 (`path` 보다 우선)
3. **path** — 엔티티 설정의 `path` (및 `where`)로 payload에서 추출

#### 검증 규칙

- `path`는 비어 있지 않은 문자열이어야 합니다.
- 인덱스 필드에서 `*`가 포함된 `path`에는 `where`가 필수입니다(`search: true`만 있는 데이터 필드는 `where` 없이 `*`를 쓸 수 있습니다).
- `where`는 `path` 없이 단독 사용할 수 없습니다.
- 인덱스 필드에서 `*`가 없는 `path`에 `where`를 붙이면 설정 로드가 실패합니다.
- 인덱스 필드의 `where`는 빈 객체가 아닌, 최소 하나의 키-값 쌍이 필요합니다.

#### backfill 지원

`path`/`where`는 ES가 직접 해석하므로, `sync.sh --with-data`로 기존 data blob을 재인덱싱할 때도 자동으로 적용됩니다. AS hook의 `index_fields` 주입 없이도 중첩 데이터를 인덱싱할 수 있습니다.

## fields (선택적 검증 스키마)

`fields`는 **완전히 선택 사항**입니다. 선언하지 않아도 엔티티는 정상 동작합니다.

엔티티 data는 **자유 형식 JSON blob**입니다. `fields`에 선언한다고 해서 DB 컬럼이 생기거나 해당 키가 강제로 저장되는 것이 아닙니다. `fields`는 submit 시 **특정 키가 제출됐을 때 그 값을 어떻게 검증할지**를 힌트로 제공하는 스키마입니다.

> **유연한 구조**: `fields`에 정의하지 않은 키도 submit에 포함하면 그대로 data JSON에 저장됩니다. 반대로 `fields`에 선언된 키를 submit에 보내지 않으면 data JSON에 존재하지 않을 뿐이며, 그 자체는 에러가 아닙니다(`required: true`인 경우 제외).

인덱스 필드(`index: true`)도 마찬가지입니다. `required: true` / `unique: true`가 아닌 인덱스 필드는 submit 시 값을 보내지 않아도 무방합니다. 값이 있으면 인덱스 테이블에 기록되고, 없으면 기록하지 않을 뿐입니다.

### 예시

```json
{
    "name": "notice",
    "fields": {
        "user_seq": { "index": true, "required": true },
        "title": { "index": true, "required": true },
        // read_at 은 선언 없이도 submit에서 자유롭게 저장 가능
        // 아래 키가 submit에 있을 경우에만 검증 적용
        "message": { "type": "string", "nullable": true },
        "details": { "type": "string", "nullable": true },
        "meta": {
            "fields": {
                "priority": {
                    "type": ["low", "normal", "high"],
                    "default": "normal"
                }
            }
        }
        // fields에 없는 키(예: "extra": {...})도 submit에 포함하면 저장됨
    }
}
```

### 동작 규칙

| 상황                                              | 결과                                                     |
| ------------------------------------------------- | -------------------------------------------------------- |
| `fields`에 없는 키를 submit에 포함                | **그대로 저장** — 검증 없이 data JSON에 포함             |
| 데이터 필드(`index` 아님)로 선언된 키를 submit에 포함 | 선언된 `type`(변환 · enum) **검증 적용**             |
| `fields`에 선언된 키를 submit에 미포함            | **에러 아님** — data JSON에 해당 키 없이 저장            |
| 데이터 필드 `required=true`인 키를 미포함(또는 `null` · 빈 문자열) | **에러**(`required field missing: <필드>`) |
| 인덱스 필드 `required=true`인 키를 미포함         | `nullable: false`도 함께 적은 필드만 **에러**. `nullable`을 생략하면(기본 NULL 허용) 누락 · `null`은 통과하고 빈 문자열 `""`만 에러 |
| `index: true` non-required 필드를 submit에 미포함 | 인덱스 컨럼에 기록 안 됨 — **에러 아님**                 |
| `fields.<name>.default` 선언, 값 미포함 시        | 기본값 자동 적용 후 저장                                 |

추가 규칙:

- 데이터 필드의 `type`이 문자열이면 타입 강제 변환/검증이 적용됩니다 — 정수 계열(`int` · `number` · `uint` · `integer` · `tinyint` · `smallint` · `bigint` · `year` · `month`), 실수 계열(`float` · `double` · `decimal`), `bool`/`boolean`, `json`, 문자열 계열(`string` · `text` · `email` 등은 문자열로 변환). `date` · `datetime` · `varchar(n)` 등 그 밖의 타입은 값 검사 없이 그대로 통과합니다.
- 데이터 필드의 `type`이 배열이면 enum 허용값으로 검증합니다.
- **인덱스 필드의 `type`은 인덱스 컬럼의 DB 타입을 정할 뿐, submit 값의 타입 · enum 검사는 하지 않습니다**(필수 여부만 검사). 형식이 맞지 않는 값은 DB 가 거절할 때 오류가 됩니다.
- `fields.<name>.fields`로 그룹(중첩 객체) 스키마를 정의할 수 있습니다. 중첩도 동일하게 **조건부**로 동작합니다. 부모 키(`meta`)가 submit에 없으면 자식 스키마(`priority`)도 검증/기본값 적용이 일어나지 않습니다. 부모가 있고 자식이 없으면 자식에 `default`가 있다면 자동 적용됩니다.

> **정리**: `fields`는 "이 키가 오면 이렇게 처리해라"는 조건부 검증기입니다. 오지 않으면 동작하지 않고, 오지 않은 키를 강제 삽입하거나 누락을 에러로 처리하지 않습니다(`required` 제외). 중첩(`fields.fields`)도 재귀적으로 동일 규칙이 적용됩니다.

권장 선언 순서: `comment` → `type` → `default` → `required` → `nullable` → `unique` → `hash`

### 지원 타입 목록

`fields.<field>.type`에 사용할 수 있는 타입 문자열입니다. 인덱스 필드(`index: true`)와 데이터 필드 모두 동일하게 적용됩니다.

#### 명시 타입 (type 키에 문자열로 선언)

| 타입 문자열                                          | DB 컬럼 타입                                                                          | 비고                             |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------- | -------------------------------- |
| `"int"` / `"number"` / `"bigint"`                    | `BIGINT`                                                                              | 부호 있는 64비트 정수. 필드명이 `_seq` · `_id`로 끝나면 `uint`와 같은 타입 |
| `"integer"`                                          | `INT`                                                                                 | 부호 있는 32비트 정수            |
| `"tinyint"`                                          | `TINYINT` (MySQL/MSSQL) / `SMALLINT` (PgSQL) / `INTEGER` (SQLite)                     | 8비트 정수                       |
| `"smallint"`                                         | `SMALLINT` (MySQL/PgSQL/MSSQL) / `INTEGER` (SQLite)                                   | 16비트 정수                      |
| `"uint"`                                             | `BIGINT UNSIGNED` (MySQL) / `BIGINT` (PgSQL/MSSQL) / `INTEGER` (SQLite)               | 부호 없는 64비트 정수            |
| `"string"`                                           | `VARCHAR(255)`                                                                        |                                  |
| `"text"`                                             | `TEXT`                                                                                | 대용량 문자열                    |
| `"mediumtext"`                                       | `MEDIUMTEXT` (MySQL) / `TEXT` (PgSQL/SQLite) / `NVARCHAR(MAX)` (MSSQL)                | 중간 크기 텍스트                 |
| `"longtext"`                                         | `LONGTEXT` (MySQL) / `TEXT` (PgSQL/SQLite) / `NVARCHAR(MAX)` (MSSQL)                  | 최대 크기 텍스트                 |
| `"bool"` / `"boolean"`                               | `TINYINT(1)` (MySQL) / `BOOLEAN` (PgSQL) / `INTEGER` (SQLite) / `BIT` (MSSQL)         |                                  |
| `"date"`                                             | `DATE`                                                                                |                                  |
| `"datetime"` / `"timestamp"`                         | `DATETIME` (MySQL/SQLite) / `TIMESTAMP` (PgSQL) / `DATETIME2` (MSSQL)                 |                                  |
| `"year"`                                             | `YEAR` (MySQL) / `SMALLINT` (PgSQL/MSSQL) / `INTEGER` (SQLite)                        | 연도 (1901~2155, MySQL YEAR형)   |
| `"month"`                                            | `TINYINT` (MySQL/MSSQL) / `SMALLINT` (PgSQL) / `INTEGER` (SQLite)                     | 월 (1~12)                        |
| `"decimal"`                                          | `DECIMAL(15,2)`                                                                       | 금액/소수 전용                   |
| `"float"`                                            | `FLOAT` (MySQL/MSSQL) / `REAL` (PgSQL/SQLite)                                         | 단정밀도 부동소수점              |
| `"double"`                                           | `DOUBLE` (MySQL) / `DOUBLE PRECISION` (PgSQL) / `REAL` (SQLite) / `FLOAT(53)` (MSSQL) | 배정밀도 부동소수점              |
| `"blob"` / `"binary"`                                | `LONGBLOB` (MySQL) / `BYTEA` (PgSQL) / `BLOB` (SQLite) / `VARBINARY(MAX)` (MSSQL)     | 바이너리 대용량 객체             |
| `"json"`                                             | 데이터 필드: data 컬럼 내 저장 / 인덱스 필드: `json` 이 그대로 SQL 컬럼 타입으로 전달 | 데이터 필드는 submit 시 JSON 형식 검증 |
| `"file"`                                             | `BIGINT UNSIGNED` (MySQL) / `BIGINT` (PgSQL/MSSQL) / `INTEGER` (SQLite)               | 첨부 파일 1건 참조               |
| `"file[]"`                                           | `TEXT`                                                                                | 첨부 파일 여러 건 참조           |
| `"email"` / `"url"` / `"uuid"` / `"phone"` / `"tel"` | `VARCHAR(255)`                                                                        | 의미 표현용 별칭, DB 타입은 동일 |
| `"varchar(n)"` 등                                    | 입력한 문자열 그대로 SQL에 전달                                                       | DB별 지원 여부 확인 필요         |
| 배열 `["a", "b", ...]`                               | `VARCHAR(255)`                                                                        | enum 허용값 선언, 입력 시 검증   |

> `text` 타입은 데이터 필드에서 자유롭게 사용할 수 있습니다. `index: true` 필드에 선언하면 인덱스 테이블에 `TEXT` 컬럼이 생성되어 정렬/필터 성능이 저하됩니다.
>
> `"json"` 타입은 데이터 필드에 선언하면 submit 시점에 유효한 JSON인지 검증합니다 (문자열이면 파싱 시도, map/배열이면 통과). 인덱스 필드에 선언하면 매핑 표에 없는 타입으로 취급되어 `json` 이 그대로 컬럼 타입이 됩니다.
>
> `hash: true` 필드는 `type`과 무관하게 `VARCHAR(64)`, `encrypt: true` 필드는 `LONGTEXT` (MySQL) / `TEXT` (PgSQL/SQLite) / `NVARCHAR(MAX)` (MSSQL) 컬럼으로 만들어집니다.
>
> `"varchar(n)"` 등 매핑 테이블에 없는 타입 문자열은 DB에 그대로 전달됩니다. DB별 지원 여부와 이식성을 직접 확인해야 합니다.

#### 필드명 자동 추론 패턴

인덱스 필드는 `type`을 별도 선언하지 않아도 필드명으로 인덱스 컬럼 타입이 자동 결정됩니다(대소문자 구분 없음, 위에서부터 먼저 맞는 규칙 적용). 데이터 필드는 컬럼이 없으므로 해당하지 않습니다.

| 필드명 패턴                                | DB 컬럼 타입                                 |
| ------------------------------------------ | -------------------------------------------- |
| `*_seq`, `*_id`                            | `BIGINT UNSIGNED` (MySQL) / `BIGINT` (PgSQL/MSSQL) / `INTEGER` (SQLite) |
| `date`, `*_date`                           | `DATE`                                       |
| `time`, `datetime`, `*_time`, `*_at`       | `DATETIME` (MySQL/SQLite) / `TIMESTAMP` (PgSQL) / `DATETIME2` (MSSQL) |
| `is_*`, `has_*`, `can_*`                   | `TINYINT(1)` (MySQL) / `BOOLEAN` (PgSQL) / `INTEGER` (SQLite) / `BIT` (MSSQL) |
| `*_amount`, `*_price`, `*_total`, `*_cost` | `DECIMAL(15,2)`                              |
| `*_count`, `*_cnt`, `*_qty`, `*_quantity`  | `INT`                                        |
| `name`, `*_name`                           | `VARCHAR(100)`                               |
| `*email*`                                  | `VARCHAR(255)`                               |
| `*phone*`, `*tel*`                         | `VARCHAR(50)`                                |
| 그 외                                      | `VARCHAR(255)` (기본값)                      |

> 자동 추론보다 명시 `type`이 우선 적용됩니다. `user_seq`처럼 `_seq`로 끝나는 필드는 `type` 없이도 `BIGINT UNSIGNED`로 생성됩니다.

### index 필드 기본값 예시 (`default`)

인덱스 필드는 `default`를 직접 선언할 수 있습니다.

```json
{
    "name": "user",
    "fields": {
        "status": {
            "index": true,
            "comment": "상태",
            "type": ["active", "inactive"],
            "default": "active"
        },
        "role": {
            "index": true,
            "comment": "역할",
            "type": "varchar(20)",
            "default": "member"
        }
    }
}
```

- 인덱스 필드 기본값은 `fields.<field>.default`에 선언합니다.
- 동일 필드의 인덱스 컬럼 기본값과 데이터 기본값은 동일한 `default` 키를 사용합니다.

### 병합/우선순위 규칙

- `index: true` 필드는 검색/정렬/필터 조건으로 동작합니다.
- `comment/type/required/unique/hash`를 한 위치에서 선언합니다.
- 복합 유니크는 기존처럼 `unique: [["field_a", "field_b"]]`를 사용합니다.
- 복합 인덱스는 `indexes: [["field_a", "field_b"]]`를 사용합니다 (`unique`와 동일한 패턴, 묶음마다 필드 2개 이상).
- `type` 문자열은 대소문자 구분 없이 동작하며, 문서/설정 일관성을 위해 소문자 표기를 권장합니다.

### 복합 유니크(복합키) 설정

- `fields.<field>.unique=true`는 **단일 필드 유니크**만 의미합니다.
- **복합 유니크(복합키)**는 top-level `unique` 배열에서 정의합니다.

```json
{
    "fields": {
        "user_seq": {
            "index": true,
            "comment": "사용자 seq",
            "required": true
        },
        "device_id": {
            "index": true,
            "comment": "디바이스 ID",
            "required": true
        }
    },
    "unique": [["user_seq", "device_id"]]
}
```

- 단일 + 복합을 함께 쓸 수 있습니다.
    - 단일: `fields.email.unique=true`
    - 복합: `unique: [["user_seq", "device_id"]]`

## description

- `description`은 엔티티 설명 문자열입니다.
- 설정 시 data/index/history 테이블의 DB COMMENT에 함께 반영됩니다.
- 필드 코멘트(`fields.<field>.comment`)와 용도가 다릅니다.

## reset_defaults

- `reset-all` 실행 시 엔티티별 기본 데이터로 입력됩니다.
- 실행 결과에 엔티티별 row가 출력되며 민감값은 마스킹됩니다.

## history

- `history`는 변경 이력(INSERT/UPDATE/DELETE) 기록 여부를 제어합니다.
- **기본값은 `true`**(생략 시 활성). 명시적으로 `false`를 설정하면 비활성화됩니다.

```json
{
    "name": "sensor_log",
    "history": false,
    "fields": {
        "device_seq": { "index": true },
        "value": { "index": true },
        "logged_at": { "index": true }
    }
}
```

### 동작

| 값      | 이력 테이블 | INSERT/UPDATE/DELETE 시 기록 | history 조회 API | rollback API |
| ------- | ----------- | ---------------------------- | ---------------- | ------------ |
| `true`  | 생성됨      | 기록 (하드 삭제 제외)        | 사용 가능        | 사용 가능    |
| `false` | 미생성      | 스킵                         | 400 에러         | 400 에러     |

> **normalizer 규칙**: `history: true`는 기본값이므로 정규화 시 제거됩니다.

### 용도

- 대량 삽입 엔티티(센서 로그, 이벤트 스트림 등)에서 이력 테이블 부하 제거
- 변경 추적이 불필요한 캐시성/일시적 데이터

## data_encryption

- `data_encryption`은 `entity_data_*` 테이블의 data 컬럼 암호화 여부를 제어합니다.
- **기본값은 `true`**(생략 시 XChaCha20-Poly1305 암호화). `false`로 설정하면 평문 JSON 저장됩니다.

```json
{
    "name": "public_config",
    "data_encryption": false,
    "fields": {
        "key": { "index": true },
        "category": { "index": true }
    }
}
```

### 동작

| 값      | data 컬럼   | 복호화 필요 | 비고                                  |
| ------- | ----------- | ----------- | ------------------------------------- |
| `true`  | 암호화 blob | 예          | 기본 동작, 운영 권장                  |
| `false` | 평문 JSON   | 아니오      | DB에서 직접 조회 가능, 보안 주의 필요 |

> **normalizer 규칙**: `data_encryption: true`는 기본값이므로 정규화 시 제거됩니다.
>
> **우선순위**: `license_scope: true` + 라이선스 키가 있으면 라이선스 키가 사용되고, `data_encryption: false`이면 암호화를 완전히 건너뜁니다.

## history_ttl

- `history_ttl`은 보존일입니다(단위: **일**).
- 생략하거나 `0` 이하로 적으면 **기본 1095일(3년)** 이 적용됩니다. `0` 은 "무제한" 이 아닙니다 — 이력을 무기한 남기는 설정은 없습니다(아주 큰 값을 적으면 사실상 그렇게 됩니다).
- 보존일 초과 이력 삭제는 두 경로로 수행됩니다.
    - 엔티티 `INSERT` 발생 시: 엔티티별로 하루 1회 자동 정리 (저장 트랜잭션이 커밋된 뒤에 돕니다)
    - 운영 명령 실행 시: `cleanup-history`로 수동 정리

> **normalizer 규칙**: `history_ttl: 0` 은 기본값과 같으므로 정규화 시 제거됩니다.

## license_scope / isolated

| 항목                 | 현재 동작                                         |
| -------------------- | ------------------------------------------------- |
| `license_scope=true` | `license_seq` 스코프 및 라이선스 키 기반 암복호화 |
| `isolated=license`   | 라이선스 전용 동작(암복호화/스코프 규칙)          |
| `db_group`           | 엔티티별 DB 그룹 라우팅                           |

### global_license_scope (server.json)

`server.json`의 `global_license_scope: true`로 설정하면 **모든 엔티티**에 `license_scope: true`가 자동 적용됩니다.

| 값               | 적합한 상황                                                                                                                                                                                                                                                                                                   |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `true` (기본값)  | **멀티 테넌트** 시스템. 엔티티 데이터를 라이선스(고객사)별로 파티션하고, 라이선스마다 별도 암복호화 키(`license.secret_key` 파생)를 사용해야 할 때. 엔티티마다 `license_scope: true`를 반복 선언하는 부담을 없앨 수 있음                                                                                      |
| `false`          | **단일 라이선스** 시스템. `license` 엔티티를 사용하더라도 데이터를 `license_seq`별로 파티션할 필요가 없는 경우. `license_seq` 컬럼이 테이블에 생성되지 않으며, 암복호화는 전역 `ENCRYPTION_KEY`를 직접 사용 (`license.secret_key` 미사용). 필요한 엔티티에만 개별적으로 `license_scope: true`를 선언하는 방식 |

```json
// configs/server.json
{
    "global_license_scope": true
}
```

**단, 아래 엔티티들은 라이선스에 속하지 않는 시스템 수준 데이터이므로 `license_scope: false`를 명시해야 합니다:**

| 대상         | 이유                                                      |
| ------------ | --------------------------------------------------------- |
| `rbac_roles` | 전체 시스템 공통 역할 정의, 특정 라이선스에 종속되지 않음 |
| `api_keys`   | 서버 전역 API 키, 라이선스 시드보다 먼저 생성됨           |
| `license`    | 라이선스 자체 (자동 제외 처리됨)                          |

```json
// entities/System/Auth/rbac_roles.json
{
    "name": "rbac_roles",
    "license_scope": false,
    ...
}
```

`global_license_scope: true` 상태에서 위 엔티티에 `license_scope: false`를 누락하면, `reset-all` 또는 초기 시드 시 license 테이블이 아직 없는 시점에 `license_seq is required` 에러가 발생합니다.

### 암복호화 키 선택 규칙

엔티티 데이터 저장/조회 시 사용되는 암복호화 키는 아래 우선순위로 결정됩니다.

| 경우                    | 사용 키                                                           |
| ----------------------- | ----------------------------------------------------------------- |
| 엔티티 이름이 `license` | 전역 `ENCRYPTION_KEY`                                             |
| `license_scope: false`  | 전역 `ENCRYPTION_KEY`                                             |
| `license_scope: true`   | 해당 레코드의 `license_seq`로 조회한 `license.secret_key` 파생 키 |

즉 `license` 엔티티 자체는 항상 전역 키로 암복호화되며, `license.secret_key`는 다른 `license_scope: true` 엔티티들의 파생 키 재료로만 사용됩니다.

### license 엔티티 필수 구조

`license_scope: true`를 사용하는 시스템에서 `license` 엔티티는 반드시 아래 필드를 포함해야 합니다.

| 필드         | 선언 위치                                  | 필수 | 설명                                                                                                                       |
| ------------ | ------------------------------------------ | ---- | -------------------------------------------------------------------------------------------------------------------------- |
| `name`       | `fields` (`index: true`, `required: true`) | ✓    | 라이선스명                                                                                                                 |
| `secret_key` | 자동 주입 (`varchar(32)`)                  | -    | 라이선스별 암복호화 파생 키 (submit 시 자동 생성, 16바이트 랜덤 hex = 32자 고정). 사용자 선언 불필요, 백엔드에서 강제 적용 |

```json
{
    "name": "license",
    "fields": {
        "name": {
            "index": true,
            "comment": "라이선스명",
            "required": true
        }
    }
    // secret_key는 types에 선언하지 않아도 자동 적용됨
}
```

- `secret_key`는 API로 제출하지 않아도 submit 시 자동으로 16바이트 랜덤 hex 값이 생성됩니다.
- 직접 값을 제공하면 제공한 값이 사용됩니다.
- `reset-all` 시드 출력에서는 마스킹되어 표시됩니다.

### unique 규칙 (license_scope)

- `license_scope=true` 엔티티는 `unique` 생성 시 `license_seq`가 자동으로 복합키에 포함됩니다.
- 따라서 아래 두 설정은 동일한 결과를 만듭니다.
    - `"unique": ["name"]`
    - `"unique": [["license_seq", "name"]]`
- 중복 명시를 줄이기 위해 권장 표기는 `"unique": ["name"]` 입니다.

## hard_delete

엔티티별로 삭제 시 기본 동작을 hard delete로 설정할 수 있습니다.

```json
{
    "name": "temp_data",
    "hard_delete": true
}
```

- **기본값**: `false` (soft delete - `deleted_time` 컬럼 업데이트)
- **`hard_delete: true`**: 삭제 시 항상 물리적으로 삭제 (레코드 완전 제거)
- API 요청의 `hard` 파라미터보다 우선 적용됨
- 로그나 임시 데이터처럼 완전 삭제가 필요한 엔티티에 유용
- 하드 삭제는 이력(`DELETE_HARD`)을 남기지 않습니다. 지운 행을 한동안 되살릴 수 있게 하려면 아래 `trash_days` 를 봅니다.

## trash_days

하드 삭제한 행을 **보존 표(`entity_trash`)** 에 남겨 두는 일수입니다. 하드 삭제 직전에 그 행의 data · 인덱스 · 검색 토큰 · 이력을 저장된 모양 그대로(암호문은 암호문으로) 보존 표 한 줄로 옮기고, 보관 기간이 지나면 거기서도 지웁니다.

```json
{
    "name": "contract",
    "trash_days": 90
}
```

| 설정                                         | 보관 일수            |
| -------------------------------------------- | -------------------- |
| `trash_days` 를 적음                         | 그 값 (`0` 이하 = 보존하지 않음) |
| 생략 + `hard_delete: true`                   | `0` (보존하지 않음 — 모든 삭제가 하드 삭제인 로그 · 상태 엔티티) |
| 생략 + 그 밖 (평소 소프트 삭제, 요청이 `?hard=true`) | `30`                 |

- 보존은 삭제와 **같은 트랜잭션**입니다. 보존에 실패하면 지우지 않고, 트랜잭션이 되돌려지면 보존 행도 사라집니다.
- 보존 표는 DB 그룹마다 하나이며 처음 쓸 때 자동으로 만들어집니다. 삭제한 계정 · 시각 · 트랜잭션 ID 도 함께 적습니다.
- 기간이 지난 보존 행은 한 시간마다 자동으로 지워집니다.
- **즉시 파기**: 삭제 요청에 `?hard=true&purge=true` 를 주면 보존하지 않고 지웁니다(탈퇴 · 보유 기간 만료처럼 반드시 지워야 하는 삭제). 서명된 API 키 요청과 `entity:purge` 권한이 있는 사용자만 쓸 수 있습니다.
- **목록 · 복구 · 파기**: 관리 API `GET /v1/admin/trash`, `POST /v1/admin/trash/:seq/restore`, `POST /v1/admin/trash/purge` (권한 `admin:trash`) — [관리 라우트](../api-routes/admin-routes.md) 참고. 복구하면 이력까지 돌아옵니다. 같은 번호의 행이 이미 있거나 unique 값을 다른 행이 쓰고 있으면 복구는 409 로 거부됩니다.
- 한계: 외래 키 `CASCADE` 로 DB 가 함께 지운 하위 행, 관리 API 의 `reset` · `truncate` · `drop` 으로 지운 행은 보존되지 않습니다. 보존 표는 백업에 들어가지 않습니다. 복구한 행에는 훅이 돌지 않습니다.

## default_limit / max_limit

목록 API(`list`)의 페이지 크기를 엔티티별로 정합니다.

```json
{
    "name": "notice",
    "default_limit": 50,
    "max_limit": 200
}
```

| 키              | 동작                                                                                                   |
| --------------- | ------------------------------------------------------------------------------------------------------ |
| `default_limit` | 요청에 `limit` 이 없을 때의 페이지 크기. 생략(0)이면 서버 기본값 20. `max_limit`(없으면 1000)을 넘지 않습니다 |
| `max_limit`     | **사용자 토큰(JWT)** 요청이 한 번에 받을 수 있는 최대 행 수. 생략(0)이면 1000. 1000보다 큰 값을 적어도 사용자 토큰의 상한은 1000입니다 |

- 서명된 API 키(앱 서버) 요청이 `limit` 을 명시하면 `max_limit` 과 관계없이 그 값을 그대로 씁니다(서버 쪽 전체 조회용).

## index_table_only

`true` 이면 인덱스 테이블(`entity_idx_*`)만 만들고 data · history 테이블을 만들지 않습니다. 모든 필드가 인덱스 필드인 마스터 데이터(주소 등)나 좋아요 · 태그 연결 같은 단순 행에 적합합니다.

- `history: false` 가 자동 적용됩니다(이력 · 롤백 없음).
- 인덱스 테이블이 유일한 사본이므로 **재색인(reindex)을 할 수 없습니다**(요청하면 400 으로 거부, 데이터는 그대로).
- 이미 data 테이블이 있는 엔티티를 `index_table_only: true` 로 바꾸면, 스키마 동기화가 data · history 테이블을 지우지 않고 `<테이블>_legacy_<날짜(YYYYMMDD)>` 로 **이름만 바꿔** 남깁니다. data blob 에만 있던 필드와 이력은 인덱스 테이블로 옮겨지지 않으므로, 확인한 뒤 직접 지우세요.

## index_updated_time

- 기본값 `true`. `false` 로 두면 data · 인덱스 테이블의 `updated_time` 컬럼을 만들지 않고 갱신하지 않습니다.

## read_only

- `true` 이면 API 를 통한 저장 · 수정 · 삭제(단건과 트랜잭션 모두)를 막습니다. 서버가 내부적으로만 기록하는 엔티티에 씁니다.

## sensitive_fields

- 훅(webhook · smtp 등)으로 넘기는 컨텍스트(`${new.*}` / `${old.*}`)에서 뺄 필드 목록입니다. 저장 · 색인에는 영향을 주지 않습니다.

```json
{
    "name": "patient",
    "sensitive_fields": ["rrn", "phone"]
}
```

## 스키마 동기화가 지우지 않는 것

엔티티 설정을 바꾸면 스키마 동기화(서버 기동 · 설정 저장 API)가 테이블을 설정에 맞춥니다. 이때 **값이 들어 있는 것은 지우지 않습니다.**

- 설정에서 빠진 인덱스 컬럼: 값이 하나도 없으면 지우고, **값이 있으면 지우지 않고 NULL 허용으로 바꿔 남깁니다**(인덱스 필드의 값은 data blob 에 없어서, 컬럼을 지우면 그 값이 전 행에서 사라집니다). 필요 없으면 확인한 뒤 직접 `ALTER TABLE … DROP COLUMN` 합니다.
- `index_table_only` 로 바꿀 때의 data · history 테이블: 위처럼 `_legacy_<날짜>` 로 이름만 바꿉니다.
- 관리 API 로 설정을 저장(`PUT /v1/admin/:entity/config`)하면 **그 요청 안에서** 스키마 동기화와 필요한 재색인이 실행됩니다(재시작 불필요). 큰 테이블에서는 오래 걸릴 수 있습니다.

## compress

엔티티별 MySQL InnoDB 테이블 압축을 설정합니다.

```json
{
    "name": "archive_log",
    "compress": true
}
```

- **기본값**: `false` (압축 없음)
- **`compress: true`**: data 테이블과 history 테이블을 `ROW_FORMAT=COMPRESSED`로 생성합니다.
- **index 테이블은 압축하지 않습니다** — 목록 조회/필터에 빈번히 사용되므로 압축 오버헤드가 성능을 저하시킵니다.
- PostgreSQL, SQLite에서는 무시됩니다.

### 트레이드오프

| 항목   | 내용                                                                              |
| ------ | --------------------------------------------------------------------------------- |
| 장점   | 디스크 사용량 20\~50% 절감, I/O 감소 (페이지당 더 많은 데이터 캐시)               |
| 단점   | INSERT/UPDATE 시 CPU 압축 오버헤드, 행 최대 크기 제한 (`KEY_BLOCK_SIZE` 기본 8KB) |
| 적합   | 자주 쓰지 않는 대용량 엔티티 — 아카이브, 로그, 감사 기록 등                       |
| 부적합 | 실시간 트랜잭션이 많은 엔티티                                                     |

### 주의사항

- `compress: true`는 **테이블 생성 시점**에만 적용됩니다. 이미 생성된 테이블은 `ALTER TABLE ... ROW_FORMAT=COMPRESSED`로 직접 변경해야 합니다.
- MySQL 5.7 이상 InnoDB에서 지원됩니다. `innodb_file_per_table=ON`(기본값)이 필요합니다.

## optimistic_lock

엔티티별 낙관적 락을 설정할 수 있습니다.

```json
{
    "name": "user",
    "optimistic_lock": true
}
```

- `true`면 `_version` 기반 충돌 검사를 수행합니다.
- `_version` 누락/형식 오류는 `400`, 버전 충돌은 `409`로 응답합니다.
- 우선순위는 `entity.optimistic_lock` > `server.global_optimistic_lock` > `false` 입니다.

## 엔티티별 DB 그룹 지정

- `db_group`이 설정되면 해당 엔티티는 지정한 DB 그룹으로 라우팅됩니다.
- `db_group`이 없으면 `database.json`의 `default` 그룹을 사용합니다.

## 권장 패턴

- 새 엔티티는 `fields` 통합 포맷을 기본으로 사용 (인덱스 필드에 `index: true` 추가)
- 조회/정렬 조건에 실제 사용하는 필드만 `index: true`로 선언
- 단일 유니크는 `fields.<field>.unique=true`, 복합 유니크는 `unique` 배열 사용
- 복합 인덱스는 `indexes` 배열 사용 (`unique`와 동일한 패턴)
- `history_ttl`을 업무 도메인별로 명확히 지정

## entities/\*.json 공통 키

| 키                | 설명                                                                                                                                                                             |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`            | 엔티티 이름                                                                                                                                                                      |
| `description`     | 엔티티 설명(테이블 COMMENT에 반영)                                                                                                                                               |
| `enabled`         | 엔티티 사용 여부 (`false`면 로드/사용 제외, 기본값 `true`)                                                                                                                       |
| `indexes`         | 복합 인덱스 설정 (예: `[["brand", "model"]]`). `unique`와 동일한 패턴                                                                                                            |
| `unique`          | 복합 유니크 제약 (예: `[["user_seq", "device_id"]]`)                                                                                                                             |
| `fields`          | 인덱스 + 데이터 필드 통합 선언. 인덱스 필드는 `"index": true` 추가. 확장 키: `comment/type/default/required/nullable/unique/hash/search/encrypt/no_store`. 중첩은 `fields.<name>.fields`로 선언 |
| `fk`              | (선택) 외래키 참조 선언 (예: `"user_seq": "user.seq"`). 생략 시 `*_seq` 패턴 자동 추론                                                                                           |
| `reset_defaults`  | reset-all 시 시드 데이터                                                                                                                                                         |
| `history`         | 변경 이력 기록 여부 (기본값 `true`). `false` 설정 시 `entity_history_*` 테이블 미생성, history/rollback API 비활성화                                                             |
| `history_ttl`     | 히스토리 보존일(INSERT 시 엔티티별 일 1회 자동 정리 + `cleanup-history` 수동 정리 시 보존일 초과 이력 삭제). 생략 · `0` 이하는 1095일                                              |
| `data_encryption` | 데이터 암호화 여부 (기본값 `true`). `false` 설정 시 data 컬럼에 평문 JSON 저장                                                                                                   |
| `license_scope`   | 라이선스 스코프 여부                                                                                                                                                             |
| `isolated`        | `license` 또는 일반 엔티티 동작 지정 (기본값: `entity`, 생략 가능)                                                                                                               |
| `optimistic_lock` | 낙관적 락 사용 여부 (`_version` 기반, 엔티티 값이 전역값보다 우선)                                                                                                               |
| `hard_delete`     | 삭제 시 항상 물리 삭제 여부 (기본값 `false` = soft delete)                                                                                                                       |
| `trash_days`      | 하드 삭제한 행을 보존 표(`entity_trash`)에 두는 일수. 생략 시 `hard_delete: true` 엔티티는 0, 그 밖은 30                                                                          |
| `default_limit`   | 목록 API 에서 `limit` 생략 시 페이지 크기 (기본 20)                                                                                                                              |
| `max_limit`       | 사용자 토큰 목록 요청의 최대 행 수 (기본 · 상한 1000)                                                                                                                            |
| `index_table_only` | `true`이면 인덱스 테이블만 생성 (data/history 테이블 없음, 재색인 불가)                                                                                                         |
| `index_updated_time` | `false`이면 `updated_time` 컬럼을 두지 않음 (기본값 `true`)                                                                                                                   |
| `read_only`       | `true`이면 API 를 통한 저장 · 수정 · 삭제 차단                                                                                                                                   |
| `sensitive_fields` | 훅 컨텍스트에서 제외할 필드 목록                                                                                                                                                |
| `reset_defaults_quiet` | `true`이면 `reset-all` 에서 이 엔티티의 시드 로그를 출력하지 않음                                                                                                           |
| `compress`        | `true`이면 MySQL InnoDB data/history 테이블을 `ROW_FORMAT=COMPRESSED`로 생성. index 테이블 제외. PostgreSQL/SQLite 무시. (기본값 `false`)                                        |
| `cache`           | 엔티티별 캐시 설정 (`enabled`, `ttl_seconds`). 생략 시 전역 캐시 설정 사용                                                                                                       |
| `hooks`           | (선택) 이벤트 훅 설정 (`before_insert`, `after_insert`, `after_get` 등)                                                                                                          |
| `db_group`        | 엔티티 라우팅 대상 DB 그룹명                                                                                                                                                     |

### fields 통합 포맷 빠른 참고

| 구분             | 설명                                                                   |
| ---------------- | ---------------------------------------------------------------------- |
| 인덱스 필드      | `fields.<field>`에 `"index": true` 추가 → 검색/정렬/필터 조건으로 사용 |
| 데이터 필드      | `fields.<field>`에 `index` 없이 선언 → data JSON 본문 검증용           |
| index: true 전용 | `unique`, `hash`                                                       |
| 검색 토큰 필드    | `search` (`hash`와 동시 사용 불가, `index`와 동시 사용 시 검색 조건은 토큰 경로 우선) |
| data 필드 전용   | `no_store`                                                             |

`fields` 권장 키 순서: `index` → `comment` → `type` → `default` → `required` → `nullable` → `unique` → `hash` → `search` → `encrypt`

복합 유니크는 `fields.<field>.unique=true`가 아니라 top-level `unique`에 선언합니다.

해시 저장은 top-level `hash`가 아니라 `fields.<field>.hash=true`로만 선언합니다.

해시 저장 필드는 검색 토큰과 의미가 충돌하므로 `fields.<field>.hash=true`와 `fields.<field>.search=true`를 함께 선언하면 검증 오류가 발생합니다.

필드 타입/코멘트/기본값/필수/nullable 규칙은 top-level(`types/comments/defaults/required/nullable`)이 아니라 `fields`에서 선언합니다.

## cache (엔티티별 캐시 설정)

엔티티별로 캐시 동작을 재정의할 수 있습니다.

### 예시

```json
{
    "name": "user",
    "fields": {
        "email": { "index": true },
        "name": { "index": true }
    },
    "cache": {
        "enabled": true,
        "ttl_seconds": 600
    }
}
```

### 필드

| 필드          | 타입    | 설명                                     |
| ------------- | ------- | ---------------------------------------- |
| `enabled`     | boolean | 이 엔티티의 캐시 사용 여부 (선택)        |
| `ttl_seconds` | number  | 캐시 TTL (초), 전역 설정보다 우선 (선택) |

### 동작

- `enabled`가 명시되지 않으면 전역 캐시 설정(`cache.json`)을 따릅니다.
- `enabled=false`로 설정하면 전역 캐시가 활성화되어 있어도 이 엔티티는 캐시하지 않습니다.
- `ttl_seconds`가 명시되면 전역 TTL 대신 이 값을 사용합니다.

### 사용 예

#### 읽기 빈도가 높고 수정이 드문 엔티티

```json
{
    "name": "country",
    "cache": {
        "enabled": true,
        "ttl_seconds": 3600
    }
}
```

#### 수정이 빈번한 엔티티 (캐시 비활성화)

```json
{
    "name": "session",
    "cache": {
        "enabled": false
    }
}
```

#### 전역 캐시 설정 사용 (기본 동작)

```json
{
    "name": "user"
    // cache 블록 생략 → 전역 설정 따름
}
```

### 우선순위

1. 엔티티별 `cache.enabled` (명시된 경우)
2. 전역 `cache.json`의 `defaults.enabled`

TTL도 동일하게 엔티티별 → 전역 순서로 우선 적용됩니다.

## fk

- `fk`는 인덱스 필드(`index: true`)의 `*_seq` 필드가 참조하는 엔티티를 명시할 때 사용합니다.
- 참조 컬럼은 기본적으로 `seq`를 사용합니다.
- `fk`를 명시하지 않아도, `fields`의 인덱스 필드에 `*_seq` 패턴 필드가 있으면 필드명 기준으로 자동 추론합니다.
    - 예: `user_seq` -> `user.seq`, `employee_seq` -> `employee.seq`
- 자동 추론은 동일 이름의 엔티티가 실제로 존재할 때만 적용됩니다.
- `fk`를 명시하면 자동 추론보다 우선 적용됩니다.
- 값은 아래 형식만 허용합니다.
    - 문자열 축약형: `"event_seq": "calendar_events"` 또는 `"event_seq": "calendar_events.seq"`
    - 객체형 정책 지정: `"event_seq": { "ref": "calendar_events", "onDelete": "SET NULL" }`
    - 명시적 비활성화: `"parent_seq": false`
- `false`는 `*_seq` 자동 FK 추론을 의도적으로 끄되, 해당 필드는 인덱스 필드로 유지할 때 사용합니다.
- `true`, `null`, 숫자, 빈 문자열, `ref`/`entity`가 없는 객체는 엔티티 설정 검증에서 오류로 처리됩니다.

### FK 정책 기본값

| 항목       | 기본값     |
| ---------- | ---------- |
| `onDelete` | `RESTRICT` |
| `onUpdate` | `CASCADE`  |

- 엔티티 설정에서 별도 정책이 필요 없으면 축약형 문자열을 우선 사용합니다.
- `onDelete`, `onUpdate`를 바꿔야 할 때만 객체형 FK를 사용합니다.

## AS ensure 검증

AS가 `/v1/admin/entities/batch-ensure` 또는 개별 create 경로로 엔티티 설정을 보내면 ES는 신규 엔티티와 기존 엔티티 모두에 대해 동일한 설정 검증을 수행합니다.

- 검증 오류가 있으면 해당 엔티티 결과의 `error`에 원인이 담깁니다.
- AS는 batch ensure의 `results[].error`를 시작 오류로 전파해야 하며, 잘못된 엔티티 설정을 캐시에 처리 완료로 표시하지 않아야 합니다.
- 대표적인 검증 오류는 `hash + search` 동시 선언, `fields`에 없는 `fk` 필드, 잘못된 `fk` 값 형식입니다.
- 단, 이미 존재하는 엔티티를 AS 플러그인이 확장하는 additive ensure는 데이터 필드만 추가하는 부분 설정을 허용하므로 `index: true` 필드가 없어도 됩니다.

## 필수 엔티티

서버가 내부적으로 사용하는 시스템 엔티티(인증, SMTP, 스토리지 등)는 기능 활성화 여부에 따라 필요한 엔티티가 달라집니다.

- 시스템 엔티티의 상세 스펙, 활성 조건, 암호화 키 규칙 → **[시스템 엔티티](system-entities.md)**
- 서버 시작 시 활성된 기능에 필요한 엔티티 파일이 없으면 **에러를 출력하고 시작을 중단**합니다.
- 엔티티 파일은 자동으로 생성되지 않으며, 배포 패키지의 `entities/` 샘플에서 복사하여 사용합니다.

## 초기 설정 확인

엔티티 JSON 파일 작성이 끝나면 반드시 `reset-all`을 실행해 모든 테이블이 DB에 정상 생성되는지 확인합니다.

```bash
cd scripts
./reset-all.sh --apply
```

- 누락된 엔티티 파일이 있으면 에러를 출력하고 실행이 중단됩니다.
- 각 엔티티의 data/index/history 테이블이 생성되고, `reset_defaults` 시드 데이터가 삽입됩니다.
- 출력에 `✅` 또는 성공 메시지가 표시되면 정상입니다.
- 오류가 있으면 해당 엔티티 JSON 파일의 타입·FK·유니크 설정을 먼저 확인합니다.

> 이미 운영 중인 서버에서 기존 데이터를 유지한 채 스키마만 변경하려면 `--apply` 대신 서버를 재시작하면 됩니다. `--force`는 시드 데이터를 강제 재삽입하므로 초기화 용도로만 사용합니다.

---

## 관련 문서

- [History · Revision · Rollback 가이드](history-revision-guide.md)
- [시스템 엔티티 가이드](system-entities.md)

## 다음 문서

- [조인](../api-routes/join-routes.md)
- [이력 · 리비전 · 롤백](history-revision-guide.md)
- [API 라우트](../api-routes/api-routes.md)
- [목록으로 돌아가기](../README.md)
