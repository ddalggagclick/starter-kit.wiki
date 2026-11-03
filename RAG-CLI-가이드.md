# RAG CLI 가이드

RAG CLI는 로컬에서 문서를 처리하고 검색하는 도구입니다. 작업 전에 입력 형식과 컬렉션을 확인하세요. 명령마다 DB를 수정하는 범위가 다릅니다.

## 명령별 용도

| 명령 | 역할 | DB 변경 |
|---|---|---|
| `status` | 구현·설정 상태 확인 | 없음 |
| `parse` | 문서 구조 확인 | 없음 |
| `chunk` | 청크 생성 확인 | 없음 |
| `review` | 문제 항목 검수와 승인 | 승인 파일 변경 가능 |
| `check` | Source Unit 검증 | 없음 |
| `index` | 임베딩 생성 및 색인 | 있음 |
| `publish` | 색인된 버전 게시 | 있음 |
| `search` | 게시된 자료 검색 | 없음 |
| `test` | Golden Truth 평가 | 없음 |

## 청킹 시 확인할 값

`chunk`와 `index`의 `--target-tokens` 기본값은 **512**입니다. XLSX 표는 1행 1청크를 유지하고 목표를 초과하면 `over_target`으로 표시합니다. 비-XLSX 표 행은 토큰 상한에 맞춰 나눕니다. 일반 문서는 Agentic 청킹 및 결정적 fallback을 사용합니다.

청킹 출력의 `over_target`과 입력 형식, 행 누락 여부를 검토한 뒤 승인·색인을 진행합니다. XLSX를 강제로 분할해 512토큰 이하로 만든다고 가정하지 마세요.

## 안전하게 게시하는 순서

1. 입력 파일을 확인하고 필요한 검수를 마칩니다.
2. 지정한 컬렉션에 `index`를 실행하고 결과 JSON을 저장합니다.
3. 결과 JSON을 확인한 다음 `publish --from-index-result`로 게시합니다.
4. 같은 컬렉션에 `search`를 실행해 검색 결과를 확인합니다.

다음은 명령의 *형식*을 보여주는 예입니다. 파일, DB, 모델은 환경에 맞게 준비해야 합니다.

```bash
uv run --project rag --locked starter-rag check ./reviewed.xlsx
uv run --project rag --locked starter-rag index ./reviewed.xlsx \
  --type source-v2 --db-profile local --collection-id local-test \
  > index-result.json
uv run --project rag --locked starter-rag publish \
  --from-index-result index-result.json --db-profile local \
  --collection-id local-test
uv run --project rag --locked starter-rag search '신청 방법' \
  --collection-id local-test --top-k 3
```

`publish`는 DB를 변경합니다. 실제 운영 컬렉션에서는 결과와 대상 환경을 확인한 관리자가 실행해야 합니다. 색인 결과의 오류나 일부 실패를 무시하고 반복 게시하지 마세요.

## 환경변수

RAG용 토크나이저와 청킹 공급자 설정은 LLM 생성용 설정과 분리합니다. `RAG_TOKENIZER_PATH`, `RAG_CHUNKING_PROVIDER`, `RAG_CHUNKING_MODEL` 등은 작업 전에 확인합니다. `.env.example` 파일은 자동으로 로드되지 않습니다.

**상세 옵션의 기준:** [`rag/README.md`](https://github.com/ddalggagclick/starter-kit/blob/dev/rag/README.md) 및 실제 CLI 도움말.

← [핵심 모듈로 돌아가기](핵심-모듈)
