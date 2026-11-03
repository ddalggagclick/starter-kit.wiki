# Bootstrap 보안 설정·프로필 검증 보고서

**검증일:** 2026-10-31  
**대상:** `starter-kit`의 암호화 설정 저장, 프로필 선택형 `scripts/bootstrap.sh`, 필수 도구 사전 검사

## 검증 환경

- 저장소를 `/private/tmp` 아래 별도 checkout으로 복사했다. `.git`, 기존 `.venv`, `node_modules`, `.env*` 파일은 복사하지 않았다.
- 전체 앱, LLM, RAG마다 독립적인 HOME을 사용했다. 모든 API 키와 DB 주소는 실제 서비스에 연결되지 않는 테스트용 합성 값이었다.
- DB, API, 모델, Ollama 서비스에는 연결하지 않았다.

## 프로필별 bootstrap 결과

| 프로필                                 |     결과 | 확인한 동작                                                                                                                                         |
| -------------------------------------- | -------: | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| 상속길잡이 전체                        | `exit 0` | `uv sync --locked --group bootstrap`, `npm ci`; doctor가 Python/npm 설치와 설정 유무를 별도 표시하고 `VITE_USE_MOCK_API=false`를 확인했다.          |
| LLM CLI                                | `exit 0` | `uv sync --package starter-llm --extra ollama --locked --group bootstrap`; 대문자 `Y` 입력을 포함한 Ollama 선택 메뉴가 macOS Bash 3.2에서 동작했다. |
| RAG CLI                                | `exit 0` | `uv sync --package starter-rag --extra ingestion --locked --group bootstrap`; PostgreSQL 서비스 연결은 시도하지 않았다.                             |
| RAG, PostgreSQL/pgvector 경로에서 제거 | `exit 0` | Python 패키지 설치는 `COMPLETE`; pg_config, postgres, pgvector 누락은 공식 설치 링크와 함께 `MISSING`으로 표시됐다.                                 |

## 암호화·비밀값 검증

- 전체 앱, LLM, RAG 설정 파일은 `starter-kit-encrypted-config` JSON envelope로 저장됐다.
- 세 프로필 파일에서 `synthetic-` 평문을 찾지 못했다. POSIX 설정 디렉터리는 `0700`, 파일은 `0600`이었다.
- 새 암호 문구는 숨김 입력으로 두 번 확인됐다. bootstrap 내부 doctor는 같은 메모리 설정을 재사용해 추가 잠금 해제를 요청하지 않았다. 독립 doctor 명령은 한 번 입력을 요청했다.
- 기존 평문 설정은 bootstrap 설정 과정에서 암호화 파일로 전환됐다.
- 잘못된 암호 문구와 변경된 ciphertext는 `exit 1`로 거부됐다. 출력에는 키, DB 주소, 임시 경로가 포함되지 않았다.
- `uv`가 없을 때는 패키지 설치 전에 `exit 1`로 종료했다. 전체 프로필에서 Node.js/npm이 없을 때도 설치 전 `exit 1`과 공식 안내 링크를 표시했다.

## 자동 검증 결과

- `uv run pytest tests`: **670 passed, 28 skipped**, 기존 Docling/Pydantic 사용 중단 예정 경고 3건.
- Bootstrap 보안·사전 조건 집중 테스트: **18 passed**.
- `uv run ruff check scripts tests`: 통과.
- 수정한 Python 파일 `ruff format --check`: 통과.
- `uv lock --check`: 180 packages, 통과.
- `scripts/verify_contracts.py`: 187 files, 0 problems.
- `bash -n scripts/bootstrap.sh`, `git diff --check`: 통과.
- `AGENTS.md`와 `CLAUDE.md`: 동일.

## 관련 Wiki 안내

- [빠른 시작](빠른-시작): 현재 원격 코드로 실행 가능한 설치 경로
- [재사용 가이드](재사용-가이드): 다른 서비스로 바꾸는 방법과 설치 지원 범위
- [검증 자료 목록](검증-자료-목록): 다른 검증 결과와의 구분
