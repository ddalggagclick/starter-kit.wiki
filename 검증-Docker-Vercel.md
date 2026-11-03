# Docker 이미지 Vercel Hobby 배포 시험 기록 — 전체 백엔드(RAG·AI 포함)를 Vercel 무료 요금제에서 서빙할 수 있는가

담당: 배포·시험 담당, Docker 이미지 작성: RAG 담당(`Dockerfile.vercel`, PR #176 = 배포용 이미지, 이슈 #175 = 설정); 작성일: 2026-10-27
대상: Vercel 프로젝트 `starter-kit-api`(도메인 https://starter-kit-api.vercel.app), 브랜치 `dev`
배포 방식: Vercel Container Runtime(베타, Hobby 포함)으로 `Dockerfile.vercel` 빌드. 실행 진입점은 `backend/app_entry.py:app`(RAG 포함).
시험 이유: Render 무료 서버에는 RAG(메모리)를 올릴 수 없어 AI 답변용 백엔드의 배포처를 찾는 중이다.

## 1. 시험 기준과 결과 요약 (2026-10-27 14:27~15:02, 한국 시간)
| # | 기준 | 결과 | 상태 |
|---|---|---|---|
| ① | 이미지 빌드·배포 | 빌드 로그에서 빌드 완료 확인(13:15) | 통과 |
| ② | `/health` 200 | 14:27 HTTP 200, 0.55초, `{"status":"ok","service":"inheritance-backend"}` | 통과 |
| ③ | 인계 발급, 교환 20회 왕복 모두 200 | 14:29 발급 200, 교환 200이 20회, 성공 20 / 실패 0 | 통과 |
| ④ | 5분 이상 쉰 뒤 첫 응답(카카오 서버 제한 3초와 비교) | HTTP 200, **14.68초**. 마지막 요청(③, 14:29) 뒤 약 11분 경과 | 3초 기준 미통과 |
| ⑤ | AI 질문에 공식 출처가 붙은 답변 | 검색(`searching`)까지 진행, 법령 확인(`lawChecking`) 단계에서 `PROVIDER_UNAVAILABLE` 오류. 답변·출처 못 받음 | 미통과 |

## 2. 시험 절차와 명령어
비밀값은 기록하지 않았다. `<…>`는 실제 값으로 바꿔 쓰는 자리다.

### 2-1. 배포
1. Vercel 프로젝트 `starter-kit-api` Settings → Build and Deployment에서 Framework Preset을 **Container**로 설정(처음에 Other로 두었더니 `/health`가 404였다).
2. 환경 변수를 Vercel에 입력(값은 기록하지 않음): `DATABASE_URL`, `RAG_DB_SCHEMA=rag`, `RAG_VECTOR_TABLE=chunks`, `APP_ENV`, `HANDOFF_SERVER_SECRET`, `HANDOFF_HASH_KEY`, `FRONTEND_ORIGIN`, `GEMINI_API_KEY`, `GROQ_API_KEY`, `LLM_PROVIDER` 등.
3. `dev` 브랜치에 묶은 Deploy Hook으로 배포한다.
   ```
   curl -X POST "<Deploy Hook 주소>"
   ```
   응답: `{"job":{"id":"…","state":"PENDING","createdAt":…}}` (배포가 시작되었다는 뜻이며 완료가 아니다. Vercel Deployments에서 Ready 확인).

### 2-2. ② 상태 확인
```
curl -s -w "\n%{http_code} %{time_total}s\n" https://starter-kit-api.vercel.app/health
```

### 2-3. ③ 인계 20회 왕복
`SECRET`은 Vercel의 `HANDOFF_SERVER_SECRET` 값이며 터미널 변수로 미리 넣어 둔다.
```
BASE=https://starter-kit-api.vercel.app
ok=0; fail=0
for i in $(seq 1 20); do
  R=$(curl -s -w "\n%{http_code}" -X POST "$BASE/api/handoff" \
    -H "Content-Type: application/json" -H "X-Handoff-Secret: $SECRET" \
    -d '{"relationship":"spouse","deathDate":null,"deathDateUnknown":true,"oneStopApplication":"unknown","risks":[]}')
  CODE1=$(echo "$R" | tail -1); BODY=$(echo "$R" | sed '$d')
  TOK=$(echo "$BODY" | python3 -c 'import sys,json
try:
    d=json.load(sys.stdin); print(d.get("token") or d.get("handoffToken") or "")
except Exception: print("")')
  if [ -z "$TOK" ]; then echo "$i 발급 실패 HTTP $CODE1 : ${BODY:0:120}"; fail=$((fail+1)); continue; fi
  CODE2=$(curl -s -o /dev/null -w "%{http_code}" -X POST "$BASE/api/handoff/exchange" \
    -H "Content-Type: application/json" -d "{\"token\":\"$TOK\"}")
  echo "$i 발급 $CODE1 교환 $CODE2"
  if [ "$CODE1" = "200" ] && [ "$CODE2" = "200" ]; then ok=$((ok+1)); else fail=$((fail+1)); fi
done
echo "성공 $ok / 실패 $fail"
```
출력: 1~20번 모두 `발급 200 교환 200`, 마지막 줄 `성공 20 / 실패 0`.

### 2-4. ④ 쉰 뒤 첫 응답
③ 이후 5분 이상 서버로 요청을 보내지 않고 기다린 뒤 한 번만 실행했다.
```
curl -s -o /dev/null -w "%{http_code} %{time_total}s\n" https://starter-kit-api.vercel.app/health
```
출력: `200 14.679668s`

### 2-5. ⑤ AI 질문
```
curl -N -s --max-time 120 -X POST https://starter-kit-api.vercel.app/api/ai/ask \
  -H "Content-Type: application/json" \
  -d '{"question":"상속포기는 언제까지 해야 하나요?","requestId":"test-001","previousQuestions":[]}'
```
- 14:40: `{"code":"PROVIDER_UNAVAILABLE","message":"PROVIDER_UNAVAILABLE"}` (HTTP 503, 스트림이 열리기 전)
- 15:02:
  ```
  event: status
  data: {"stage": "searching"}

  event: status
  data: {"stage": "lawChecking"}

  event: error
  data: {"code": "PROVIDER_UNAVAILABLE", "message": "PROVIDER_UNAVAILABLE", "requestId": "test-001"}
  ```

## 3. 시험 중 만난 문제와 조치
| 시각 | 증상 | 확인한 내용 | 조치·결과 |
|---|---|---|---|
| 13:03 | `/health` 404 | Framework Preset이 Container가 아니었다 | Container로 변경, 13:15 빌드 로그에서 빌드 완료 확인 |
| 13:39 | `/health`, 인계, AI 모두 500 `FUNCTION_INVOCATION_FAILED`, 응답 5~12초 | 런타임 로그: `{"event": "app.db", "status": "invalid_settings"}`, `DatabaseConfigurationError: DATABASE_URL 설정이 올바르지 않습니다(Supabase Session Pooler 5432 확인)`, `Application exited with code 1.` 서버가 시작하다 종료됨 | 코드(`config.py` 검사, `database.py`)를 확인: 이 문구는 DATABASE_URL뿐 아니라 설정 검사가 하나라도 실패하면 같은 문구로 나온다. `RAG_VECTOR_TABLE`은 정확히 `chunks`, `RAG_DB_SCHEMA`는 `rag`여야 한다 |
| 14:16 | 같은 500, 10.7초 | 같은 오류 로그 | DATABASE_URL 모양을 비밀번호 없이 점검하는 명령으로 확인: 시작 `postgresql+asyncpg`, 호스트 끝 `.pooler.supabase.com`, 포트 `5432`(담당자 확인: 처음부터 맞았음) |
| 14:27 | `/health` 200 | 서버 시작 성공 | 환경 변수를 수정한 뒤 Deploy Hook으로 재배포한 결과(담당자 확인). **[입력: 수정한 환경 변수 이름]** |

## 4. 해석
- 이미지 빌드, 서버 시작, 인계 발급·교환 반복은 Vercel Hobby의 Container에서 동작했다.
- 쉬었다 깨어나는 첫 응답이 14.68초라, 카카오 서버(3초 제한)가 쉬는 Vercel 서버를 직접 호출하면 실패한다. 웹 화면은 이 제한이 없다.
- AI 질문은 서버가 AI 답변을 여는 조건(모델, 검색, 법령 설정)은 통과했고(15:02에 스트림이 열림), 공식자료 검색 단계까지 진행됐다. 법령 확인 단계에서 기술 오류(`PROVIDER_UNAVAILABLE`)가 났다.
- 코드상 법령 조문 조회는 서버가 `npx -y korean-law-mcp@4.15.7`을 자식 프로세스로 실행하는 방식이다(`law/mcp_client.py`). 원인 후보는 ① 실행 이미지에 Node(npx)가 없음, ② `LAW_OC` 값이 법령 사이트에서 받아들여지지 않거나 접속이 허용되지 않는 문제다(Vercel에는 `LAW_OC`가 설정되어 있음, 2026-10-27 15:24 확인). 서버가 오류 원문을 남기지 않아 로그만으로는 구분하지 못했다.

## 5. 확인하지 못한 것
- ⑤의 실패 원인이 Node(npx) 부재인지 `LAW_OC` 문제인지 확정하지 못했다. 실행 이미지의 Node 유무와 `LAW_OC` 사용 조건(서버 주소 등록 필요 여부)을 문의했다(15:06 송부, 답변 대기).
- 공식 출처가 붙은 AI 답변을 받지 못했다. "Vercel Docker로 AI 답변까지 동작"은 확인되지 않았다.
- ③은 20회 모두 200이었으나 각 회차의 응답 시간은 기록하지 않았다.
- ③은 `SECRET` 변수를 이전 시험에서 터미널에 넣어 둔 값으로 실행했다(그 순간 입력 명령이 오류였다). 20회 모두 200이므로 값은 유효했다.
- ④는 1회 측정이다. 쉬는 시간 조건은 "5분 이상"이며 이번에는 약 11분이었다.
- Vercel Hobby의 월 사용량 한도(깨워 두는 호출을 쓸 경우)는 확인하지 않았다.
- AI 질문의 일일 호출 한도, 법령 이외의 로그(AI·RAG 로그의 개인정보 비포함 여부)는 확인하지 않았다.

## 6. 다음 단계
1. 실행 이미지에 Node를 추가하거나 `LAW_OC` 조건을 맞춘 뒤 다시 배포하고 ⑤만 다시 실행한다.
2. 카카오 서버가 3초 제한을 지키려면 (a) 카카오·인계는 Render를 계속 쓰고 AI 답변만 Vercel로 보내거나 (b) Vercel을 깨워 두는 호출을 설정하는 방법이 있다. 선택은 팀과 정한다.
3. ⑤가 통과하면 이 기록의 §1 ⑤와 §4를 갱신한다.

← [검증 자료 목록으로 돌아가기](검증-자료-목록)
