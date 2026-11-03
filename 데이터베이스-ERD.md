# 상속길잡이 데이터베이스 ERD

## 1. 저장 위치 한눈에 보기

| 영역                        | 실제 저장 위치                                                        | 구현 기준                                   | 현재 구분                                                        |
| --------------------------- | --------------------------------------------------------------------- | ------------------------------------------- | ---------------------------------------------------------------- |
| 사용자·인증                 | PostgreSQL `app.users`, `app.refresh_sessions`, `app.one_time_tokens` | Alembic `20261026_01_app_accounts`          | **DDL 구현**, 환경변수와 마이그레이션 적용에 따라 사용           |
| 로그인 사용자 체크리스트    | PostgreSQL `app.server_checklists`                                    | 동일 Alembic revision                       | **DDL·Postgres 저장소 구현**, 환경변수에 따라 메모리 저장소 대체 |
| RAG 임베딩, 출처, 게시 상태   | PostgreSQL `rag.chunks`                                               | Alembic `20261023_01_rag_chunks`            | **16개 컬럼, 768차원**, 검색 Evidence는 별도 DB 테이블이 아님     |
| 공통 절차 8개               | Backend `checklist/procedures.py` 정적 정의                           | `PROCEDURE_DETAILS` / `PROCEDURE_SUMMARIES` | **PostgreSQL 절차 테이블 없음**                                  |
| 체크리스트, 대화, 동의        | 브라우저 IndexedDB (`inheritance-guide`, Dexie v1)                    | `frontend/src/shared/storage/db.ts`         | **4개 Object Store**, 사용자 동의 조건                           |
| 카카오→웹 인계 토큰         | Backend 프로세스 메모리                                               | `kakao/handoff/repository.py`               | 10분 TTL, 1회 교환, **DB 테이블 없음**                           |
| AI 채팅 세션, 질문, 답변 원문 | 실행 중 메모리, 사용자 동의 시 브라우저 IndexedDB                     | `features/chat/chat-storage.ts`             | **서버 DB에 대화 원문 저장용 테이블 없음**                       |

## 2. PostgreSQL 물리 ERD

```mermaid
erDiagram
    APP_USERS ||--o{ APP_REFRESH_SESSIONS : "user_id"
    APP_USERS ||--o{ APP_ONE_TIME_TOKENS : "user_id"
    APP_USERS ||--o| APP_SERVER_CHECKLISTS : "user_id"

    APP_USERS {
        text user_id PK
        text email UK
        text password_hash
        boolean verified
        timestamptz created_at
    }
    APP_REFRESH_SESSIONS {
        text token_hash PK
        text user_id FK
        text family_id
        timestamptz expires_at
        boolean used
        boolean revoked
    }
    APP_ONE_TIME_TOKENS {
        text token_hash PK
        text kind
        text user_id FK
        timestamptz expires_at
        boolean used
    }
    APP_SERVER_CHECKLISTS {
        text user_id PK,FK
        jsonb item_states
        timestamptz updated_at
    }
    RAG_CHUNKS {
        text chunk_id PK
        text content
        vector768 embedding
        text source_id
        text version
        text publication_state
        text collection_id
        text content_sha256
        text location
        text source_title
        text source_url
        text publisher
        text embedding_model_id
        text embedding_model_revision
        boolean is_synthetic
        json metadata
    }
```

`APP_*`는 실제 `app.*` 테이블을, `RAG_CHUNKS`는 `rag.chunks`를 뜻합니다. RAG 자료는 회원 테이블과 **물리 FK 관계가 없습니다**.

### `app` 스키마 — 4개 테이블

| 테이블                  | PK           | FK·제약                                                                                  | 데이터와 동작                                                          |
| ----------------------- | ------------ | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `app.users`             | `user_id`    | `email` UNIQUE                                                                           | 이메일, 비밀번호 해시, 인증 여부, 생성 시각                            |
| `app.refresh_sessions`  | `token_hash` | `user_id → app.users` (`ON DELETE CASCADE`)                                              | 토큰 계열(`family_id`), 만료, 사용·폐기 상태. 토큰 **원문 저장 안 함** |
| `app.one_time_tokens`   | `token_hash` | `user_id → app.users` (`ON DELETE CASCADE`), `kind IN ('email_verify','password_reset')` | 이메일 인증 및 비밀번호 재설정 토큰을 **단일 테이블**에 저장           |
| `app.server_checklists` | `user_id`    | `user_id → app.users` (`ON DELETE CASCADE`)                                              | 계정별 `item_states` JSONB 한 행, 갱신 시간                            |

- `app.refresh_sessions`에 `user_id`, `family_id` B-tree 인덱스가 있습니다.
- `app.one_time_tokens`에 `user_id` 인덱스가 있습니다.
- 사용자를 삭제하면 연관된 세션, 1회용 토큰, 서버 체크리스트를 FK CASCADE로 삭제합니다.

### `rag.chunks` — 16개 컬럼

| 분류            | 실제 컬럼                                                                           |
| --------------- | ----------------------------------------------------------------------------------- |
| 식별, 본문, 벡터  | `chunk_id`(PK), `content`(NOT NULL), `embedding`(`extensions.vector(768)` NOT NULL) |
| 출처, 버전, 게시  | `source_id`, `version`, `publication_state`, `collection_id` (모두 NOT NULL)        |
| 원본 추적(선택) | `content_sha256`, `location`, `source_title`, `source_url`, `publisher`             |
| 모델·분리       | `embedding_model_id`, `embedding_model_revision`, `is_synthetic`(NOT NULL)          |
| 기타            | `metadata`(JSON, nullable)                                                          |

게시 상태 CHECK: `staging`, `indexed`, `published`, `failed`, `retired` 중 하나만 허용합니다. 인덱스는 PK, `chunks_publication_scope_idx`(컬렉션, 게시 상태, 출처, 버전), `chunks_embedding_hnsw_idx`(cosine HNSW)입니다. `pgvector` 확장은 `extensions` 스키마에 미리 설치돼 있어야 합니다.

- 운영 데이터와 로컬 테스트의 테이블 이름·스키마는 구분합니다. 로컬 RAG CLI 기본 스키마는 `rag_test.chunks`이며 운영 경로는 설정된 `rag.chunks`입니다.
- 색인(`index`)과 게시(`publish`)는 별개입니다. 검색은 게시된 컬렉션 자료를 대상으로 합니다.
- Evidence는 검색 반환 **DTO**입니다. `EVIDENCE`나 별도 Source/Document 테이블이 실제 DDL에 생성되는 것은 아닙니다.

## 3. 브라우저 IndexedDB — Dexie v1

```mermaid
erDiagram
    CONVERSATIONS ||--o{ MESSAGES : "namespace + conversationId"
    CHECKLISTS {
        string namespace PK
        object answers
        object riskAnswers
        object procedureStates
        number updatedAt
    }
    CONVERSATIONS {
        string namespace PK
        string id PK
        string title
        number createdAt
        number updatedAt
    }
    MESSAGES {
        string namespace PK
        string id PK
        string conversationId
        string role
        string content
        array sources
        number createdAt
    }
    CONSENTS {
        string namespace PK
        string scope PK
        number grantedAt
    }
```

| Object Store    | 실제 주 키          | 역할                                   |
| --------------- | ------------------- | -------------------------------------- |
| `checklists`    | `namespace`         | 초기 답변, 위험 답변, 8개 절차 확인 상태 |
| `conversations` | `[namespace+id]`    | 동의된 대화의 제목과 생성·수정 시각    |
| `messages`      | `[namespace+id]`    | 질문, 답변, 검증된 출처 목록             |
| `consents`      | `[namespace+scope]` | `checklist`/`chat` 저장 동의 기록      |

- namespace는 `guest` 또는 `account:{id}`로 구분합니다. 다른 계정의 같은 ID가 충돌하지 않게 복합 키를 사용합니다.
- 대화와 체크리스트 동의는 별개입니다. 저장 전 동의 확인을 거치고, 삭제·철회는 순서 큐로 실행해 데이터가 다시 생기지 않게 처리합니다.
- 검증된 답변은 본문, 출처를 저장합니다. 판단 유보 답변은 질문만 남기며, 기술 오류, 사용 제한 결과는 저장하지 않습니다.
- 위 다이어그램의 연결선은 **애플리케이션에서 사용하는 논리 관계**이며 SQL FK가 아닙니다.

## 4. 실제 데이터 흐름

```mermaid
flowchart TD
    A[카카오 / 웹 시작] --> B[공통 절차 8개 조회]
    B --> C[Backend 정적 안내 데이터]
    A --> D[체크리스트, 질문]
    D --> E{사용자 동의}
    E -->|이 기기에 저장| I[(브라우저 IndexedDB)]
    E -->|동의 없음| M[현재 메모리만 사용]
    D -->|계정 저장을 선택| S[(app.server_checklists)]
    D -->|AI 질문| X[Backend ModelPort + SearchPort + LawPort]
    X --> R[(rag.chunks)]
    X --> L[최종 답변과 근거]
```

- 서버 체크리스트 기록과 이 기기 기록이 충돌하면 **자동 병합하지 않습니다**. 사용자가 서버 기록 불러오기 또는 이 기기 내용으로 덮어쓰기를 선택하는 정책(M-05)을 적용합니다. 실제 화면 연결의 완료 여부는 별도 시험으로 확인해야 합니다.
- 운영 API는 시작 시 자동으로 색인·게시하지 않습니다. DB 구조 변경은 승인 후 Alembic 명령으로 실행합니다.
- 카카오 인계 토큰은 HTTP 전달용으로만 발급, 교환하고 10분, 1회 사용 후 제거합니다. 서비스가 토큰 원문을 DB에 저장하지 않습니다.

[아키텍처로 돌아가기](아키텍처)
