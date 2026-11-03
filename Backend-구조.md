# Backend 구조

FastAPI 백엔드는 인증, 절차 안내, AI 질문, 법령 조회를 연결합니다. LLM, RAG의 내부 코드를 복사하지 않고 공개 계약으로 호출합니다.

## 두 가지 실행 경로

| 진입점 | 목적 | 주의사항 |
|---|---|---|
| `inheritance.main:app` | 기본 API와 프로세스 동작 확인 | 채팅 서비스가 없으면 AI 질문에 503 반환 가능 |
| `app_entry:app` | LLM, RAG, 법령 구성요소를 조립한 외부 의존성을 조립하는 실행 경로 | 필수 설정, DB, 모델, 법령 조회 조건을 준비해야 함 |

```bash
# 기본 Backend 확인
uv run uvicorn inheritance.main:app --port 8000

# AI 연동 구성
uv run uvicorn app_entry:app --app-dir backend --port 8000
```

같은 포트에서 두 명령을 동시에 실행하지 마세요. `/health`가 정상이어도 RAG와 LLM이 준비됐다는 뜻은 아닙니다.

## 코드 위치

- `core/`: 설정, DB, 보안, 오류, 의존성
- `auth/`: 회원 인증과 세션
- `chat/`: 질문 분류, 근거, 응답 조립
- `checklist/`: 절차 안내 규칙과 API
- `law/`: 법령 MCP 및 OPEN API
- `kakao/`: 카카오 입력과 웹 인계

← [핵심 모듈로 돌아가기](핵심-모듈)
