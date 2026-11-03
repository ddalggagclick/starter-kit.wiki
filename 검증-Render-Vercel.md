# 배포 시험 기록 — Render, Vercel (웹, 카카오 서버, 백엔드) 및 Vercel 백엔드 재시험 절차

담당: 배포·시험 담당; 작성일: 2026-10-27
용도: ① 지금까지 한 배포와 확인을 단계별로 빠짐없이 남긴다. ② Docker 이미지가 바뀔 때마다 Vercel 백엔드를 같은 순서로 다시 시험한다(§5).
관련 기록: [PRD 1-4-1 검증](검증-PRD-1-4-1) §5(카카오→웹 인계), [PRD 7-4-3 검증](검증-PRD-7-4-3) §3(Render 로그), [Docker/Vercel 시험](검증-Docker-Vercel)(Vercel Docker 1회차 시험).
비밀값(DB 주소·비밀번호, API 키, 비밀 헤더 값, Deploy Hook 주소)은 어디에도 적지 않는다. 환경 변수는 이름과 "값의 형태"만 쓴다.

## 1. 현재 구성 한눈에 보기 (2026-10-27 15:10 기준)
| 구분 | 위치 | 주소 | 역할 | 백엔드 부품 |
|---|---|---|---|---|
| 카카오 스킬 서버 | Render `kakaogil` | (Render 주소) | 카카오가 부르는 `/skill`, 인계 발급 호출 | — |
| 백엔드 (경량) | Render `starter-kit-api` | https://starter-kit-api.onrender.com | 인계·일반 API. 진입점 `inheritance.main:app`, RAG 없음 | AI 답변 없음(503) |
| 웹 | Vercel (프런트) | https://starter-kit-five-eosin.vercel.app | 체크리스트 화면 | — |
| 백엔드 (전체) | Vercel `starter-kit-api` (Container) | https://starter-kit-api.vercel.app | 진입점 `backend/app_entry.py:app`, RAG·AI 포함 | 시험 중 |

- 웹과 카카오 서버가 연결된 백엔드는 **Render**다. Vercel 백엔드는 아직 연결하지 않았다.

## 2. Render

### 2-1. 카카오 스킬 서버 (`kakaogil`)
- 저장소: 별도 카카오 스킬 서버 저장소, 서버 파일 `main.py`(배포한 버전은 main_v9.py 기준). 배포한 커밋: `c1e2922`(main 브랜치), Render Deploys 화면의 상태는 Live (2026-10-27 15:24 담당자 확인)
- 환경 변수(2026-10-27 10:27 확인, 값 제외)
  | 이름 | 값의 형태 |
  |---|---|
  | `STARTER_KIT_API_URL` | `https://starter-kit-api.onrender.com` |
  | `FRONTEND_ORIGIN` | `https://starter-kit-five-eosin.vercel.app` |
  | `HANDOFF_SERVER_SECRET` | 백엔드와 같은 값(비밀) |
- 동작: [웹 체크리스트에서 보기]를 누르면 백엔드 `POST /api/handoff`(헤더 `X-Handoff-Secret`)로 관계, 사망일, 안심상속, 위험 답을 보내 토큰을 받고, `FRONTEND_ORIGIN/checklist?handoff=<토큰>` 링크를 말풍선으로 준다. 발급 실패 시 "답변을 웹으로 넘기지 못했어요…"로 응답한다.
- 제한: 서버 호출 제한 3초(`API_TIMEOUT` 3.0), 카카오 자체 한도 5초.
- 유휴 방지: cron-job으로 10분 간격 호출(계획). 실제 동작 확인은 **미완**(실패 화면이 있으면 확인할 항목).

### 2-2. 백엔드 (`starter-kit-api`, 경량)
- 진입점: `inheritance.main:app`(RAG 없음).
- 환경 변수(이름만): `HANDOFF_SERVER_SECRET`(카카오 서버와 같은 값), `HANDOFF_HASH_KEY`, `FRONTEND_ORIGIN`, `APP_ENV=development` 등. 확인 방법: Render Dashboard → 서비스 → Environment.
- Render 무료 서버의 성질: 약 15분 조용하면 잠들고, 다시 깨우는 데 50초 이상 걸린다(카카오 3초 제한 초과).
- 인계 토큰은 서버 메모리에 10분 보관하고 첫 교환 때 삭제한다. 서버가 재시작하면 사라질 수 있다. 프로세스 1개 전제.

### 2-3. Render 확인 결과 (2026-10-27)
| 시각 | 확인 | 결과 |
|---|---|---|
| 08:18 | 백엔드 `/health` | `ok` |
| 08:18 | kakaogil 응답 | 정상 |
| 10:13 | 터미널 curl로 인계 발급 → 교환 | 발급 200 / 교환 200 |
| 10:33~11:09 | 실제 카카오톡(PC) → 링크 → 웹 → 같은 링크 재사용 | 발급·교환 성공, 재사용은 400 `HANDOFF_INVALID`. 상세 표는 [PRD 1-4-1](검증-PRD-1-4-1) §5 |
| 같은 시간대 | Render 로그 `handoff.issue`/`handoff.exchange` | `issued`/`exchanged`/`invalid`가 시험 순서와 일치, 줄에는 timestamp, event, status, duration_ms만 있음. [PRD 7-4-3](검증-PRD-7-4-3) §3 |

Render 로그 확인 방법: Render Dashboard → `starter-kit-api` → Logs. 로그 원문 시각은 UTC라 한국 시간은 +9시간이다.

## 3. Vercel 웹 (프런트)
- 주소: https://starter-kit-five-eosin.vercel.app
- 환경 변수(Production)
  | 이름 | 값 | 비고 |
  |---|---|---|
  | `VITE_USE_MOCK_API` | `false` | 정확히 `false`일 때만 실제 API를 쓰고, 그 밖의 값은 Mock |
  | `VITE_API_BASE_URL` | `https://starter-kit-api.onrender.com` | 백엔드 주소 |
- 주의: `VITE_*` 값은 **빌드할 때 코드에 들어간다.** 값을 바꾸면 Redeploy(Production)를 해야 반영된다.
- 확인 결과(2026-10-27)
  - 08:18 `/checklist` 정상, `/checklist?handoff=test`(없는 토큰)는 "카카오톡 답변을 불러오지 못했습니다…" 문구 표시.
  - 환경 변수를 위 값으로 바꾸고 Redeploy(Production) 후, 10:33부터 실제 카카오 링크로 답 복원 확인([PRD 1-4-1](검증-PRD-1-4-1) §5).
  - 오전 08:10~08:36 시험은 Render 로그에 발급 줄 없이 `invalid`만 남았다. 당시 Redeploy 전이었을 가능성이 있으나 확정하지 못했다.

## 4. Vercel 백엔드 (`starter-kit-api`, Docker Container)

### 4-1. 설정 단계
1. 이미지: 저장소의 `Dockerfile.vercel`(PR #176 = 배포용 이미지, 이슈 #175 = 설정). Vercel Container Runtime(베타, 모든 요금제)이 이 파일로 빌드한다.
2. Settings → Build and Deployment → **Framework Preset = Container**. (Other로 두면 `/health`가 404였다.)
3. 환경 변수(이름과 조건만, 값은 비밀)
   | 이름 | 조건 |
   |---|---|
   | `DATABASE_URL` | `postgresql+asyncpg://…@<호스트>.pooler.supabase.com:5432/postgres` 형태 (Session Pooler 5432). 비밀번호의 특수문자는 URL 인코딩 |
   | `RAG_DB_SCHEMA` | 정확히 `rag` |
   | `RAG_VECTOR_TABLE` | 정확히 `chunks` |
   | `RAG_COLLECTION_ID` | 비어 있으면 안 됨 (RAG 검색 컬렉션) |
   | `APP_ENV` | `development`, `test`, `production` 중 하나 |
   | `HANDOFF_SERVER_SECRET`, `HANDOFF_HASH_KEY` | 비밀 값. production이면 32자 이상 |
   | `FRONTEND_ORIGIN` | 웹 주소 |
   | `LLM_PROVIDER`, `LLM_MODEL`, `GEMINI_API_KEY`, `GROQ_API_KEY` 등 | 모델 설정 |
   | `LAW_OC` | 비어 있으면 안 됨 (법령 조회). 2026-10-27 15:24 Vercel에 설정되어 있음을 담당자가 확인 |
4. 배포: Deploy Hook(`dev` 브랜치에 묶임)을 실행한다. 명령은 `curl -X POST "<Deploy Hook 주소>"`.
5. 배포 상태: Vercel → Deployments에서 새 배포가 Ready가 될 때까지 기다린다(약 4분). Deploy Hook 응답의 `PENDING`은 시작됐다는 뜻이다.
6. 화면 위치(새 UI): Production Branch는 Settings → Environments → Production → Branch Tracking에 있다. 예전에 만든 `test` 이름의 Deploy Hook은 폐기 예정이다(담당자 작업).

### 4-2. 서버 시작 조건 (코드로 확인)
- 서버가 시작할 때 설정 검사(`Settings.validate()`)에 하나라도 실패하면 **같은 문구**로 종료한다: `DATABASE_URL 설정이 올바르지 않습니다(Supabase Session Pooler 5432 확인)`. 로그 줄은 `{"event": "app.db", "status": "invalid_settings"}`와 `Application exited with code 1.`이며 사용자에게는 500 `FUNCTION_INVOCATION_FAILED`로 보인다.
- AI 답변(`POST /api/ai/ask`)은 모델, 검색, 법령 세 부품이 모두 준비되어야 열린다. 하나라도 없으면 스트림을 열기 전에 503 `PROVIDER_UNAVAILABLE`이다(오류 원문은 남기지 않음).
- 법령 조문 조회는 서버가 `npx -y korean-law-mcp@4.15.7`을 실행하는 방식이다.
- 다른 브랜치의 Preview 배포도 같은 이미지로 시작하며, 2026-10-27 14:09(UTC 05:09)에 브랜치 `191-feat-ai-…`의 Preview가 같은 DATABASE_URL 오류로 종료한 로그가 있다. Preview의 환경 변수 범위는 확인하지 못했다.
- Vercel 컨테이너는 요청이 없으면 꺼진다: Production은 약 5분, Preview는 약 30초.

### 4-3. 1회차 결과 (2026-10-27, 상세는 [Docker/Vercel 시험](검증-Docker-Vercel))
| # | 기준 | 결과 |
|---|---|---|
| ① | 빌드 | 통과 (13:15 빌드 로그) |
| ② | `/health` 200 | 통과 (14:27, 0.55초) |
| ③ | 인계 20회 왕복 모두 200 | 통과 (14:29, 20/20) |
| ④ | 5분 이상 쉰 뒤 첫 응답 | 200, **14.68초** (카카오 3초 초과) |
| ⑤ | AI 답변 + 출처 | 미통과: `searching` → `lawChecking`에서 `PROVIDER_UNAVAILABLE` |

## 5. Vercel 백엔드 재시험 절차 (Docker 이미지를 바꿀 때마다)
같은 순서로 하고, 결과를 §5-4 표의 새 열에 적는다.

### 5-1. 시험 전 기록
- 변경 내용(PR 번호, 커밋): **[입력]**
- 배포 시각, Deployment 주소 또는 ID: **[입력]**
- 환경 변수 중 바꾼 것(이름만): **[입력]**

### 5-2. 준비
1. 변경이 `dev` 브랜치에 병합됐는지 확인한다(Deploy Hook이 `dev`에 묶여 있다).
2. Vercel `starter-kit-api`에서 §4-1 표의 환경 변수가 모두 있는지 확인한다(이름만 확인, 값은 보지 않아도 된다).
3. Deploy Hook을 실행한다.
   ```
   curl -X POST "<Deploy Hook 주소>"
   ```
4. Deployments에서 새 배포가 **Ready**가 될 때까지 기다리고, 빌드 로그의 마지막에 오류가 없는지 본다.
5. 터미널(zsh)에서 비밀 헤더 값을 변수에 넣는다. 입력은 화면에 보이지 않으며, 값을 붙여넣은 뒤 Enter를 누른다. 끝나면 `unset SECRET`으로 지울 수 있다.
   ```
   read -s "SECRET?HANDOFF_SERVER_SECRET: "; echo
   ```
   (bash에서는 `read -s -p "HANDOFF_SERVER_SECRET: " SECRET; echo`)

### 5-3. 시험 명령
**② `/health`**
```
curl -s -w "\n%{http_code} %{time_total}s\n" https://starter-kit-api.vercel.app/health
```
기대: `{"status":"ok","service":"inheritance-backend"}`와 `200`. 500이면 Vercel Logs에서 `Application exited` 바로 위 줄을 확인한다.

**③ 인계 20회 왕복** (SECRET 설정 후)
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
기대: `성공 20 / 실패 0`.

**④ 쉰 뒤 첫 응답** — ③ 끝난 시각을 적어 두고, 5분 이상(권장 10분) 아무 요청도 보내지 않은 뒤 한 번만 실행한다. 브라우저로 `/health`를 여는 것도 요청이다.
```
curl -s -o /dev/null -w "%{http_code} %{time_total}s\n" https://starter-kit-api.vercel.app/health
```
기대: 3초 미만이면 카카오 서버가 직접 호출해도 된다. 3초 이상이면 Render 유지 또는 깨워 두기가 필요하다.

**⑤ AI 질문** — ④ 직후에 실행한다.
```
curl -N -s --max-time 120 -X POST https://starter-kit-api.vercel.app/api/ai/ask \
  -H "Content-Type: application/json" \
  -d '{"question":"상속포기는 언제까지 해야 하나요?","requestId":"test-001","previousQuestions":[]}'
```
기대: `status` 단계(`searching`, `lawChecking` 등) 뒤에 답변 문장과 공식 출처가 이어지고 `error` 이벤트가 없다. 결과를 아래 구분으로 적는다.
- 503 JSON이 바로 나옴 → 모델, 검색, 법령 부품 중 하나가 서버에서 준비되지 않음(환경 변수 확인).
- `lawChecking`에서 `error` → 법령 조회 실패(Node(npx) 유무, `LAW_OC`).
- 그 밖의 `error` 코드 → 코드와 단계를 그대로 적는다.

### 5-4. 결과 기록표
| 항목 | 기준 | 1회차 2026-10-27 | 2회차 | 3회차 |
|---|---|---|---|---|
| 이미지 변경 내용 | — | PR #176(배포용 Dockerfile.vercel) 최초, 설정은 이슈 #175 | | |
| ① 빌드 | 빌드 완료 | 통과 | | |
| ② `/health` | 200 | 200, 0.55초 | | |
| ③ 인계 20회 | 20/20 | 20/20 | | |
| ④ 쉰 뒤 첫 응답 | 3초 미만 | 14.68초 | | |
| ⑤ AI 답변 + 출처 | 답변과 출처 | `lawChecking`에서 `PROVIDER_UNAVAILABLE` | | |
| 비고 | | 법령 단계 원인 미확정 | | |

### 5-5. 이미지가 바뀌었을 때 추가로 볼 것 (아직 한 적 없음)
- Vercel Logs에서 `handoff.issue`/`handoff.exchange`와 AI 요청 로그에 토큰, 질문 본문, 비밀값이 없는지 확인한다(Render 로그는 §2-3에서 확인했고, Vercel 로그는 개별 확인을 하지 않았다).
- ⑤가 통과하면 같은 질문 몇 개를 더 던져 답변마다 출처가 붙는지, 법령 조회 실패 시 사용자에게 어떤 응답이 가는지 본다.
- 웹이 Vercel 백엔드를 쓰게 바꿀 때는 `VITE_API_BASE_URL`을 바꾸고 웹을 Redeploy(Production)한 뒤 §2-3의 카카오 인계 시험을 다시 한다. 카카오 서버는 `STARTER_KIT_API_URL`을 바꾼 뒤 재배포한다. 이 전환은 ④(쉰 뒤 14.68초)의 대응이 정해진 뒤에 한다.

## 6. 확인하지 못한 것 / 열린 항목
- Vercel 백엔드에서 법령 확인 단계 실패의 원인(Node 부재 또는 `LAW_OC` 값 또는 접속 허용 문제).
- 쉬었다 깨어나는 첫 응답(14.68초) 대응 방안 결정: Render 유지 vs 깨워 두기.
- Render `kakaogil`의 배포 커밋, Render 시작 명령, cron-job 유휴 방지 동작.
- Preview 배포의 환경 변수 범위.
- 로그 보관 기간 설정(7일 등).
- 오전 08:10~08:36 `invalid`만 남은 원인 확정.
- Vercel 사용량 한도(월)와 깨워 두는 호출을 썼을 때의 소모량.

← [검증 자료 목록으로 돌아가기](검증-자료-목록)
