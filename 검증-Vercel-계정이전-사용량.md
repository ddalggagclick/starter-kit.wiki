# 배포·운영 기록 — Vercel 계정 이전과 사용량 (2026-10-29~30)

작성일: 2026-10-30 (최종, 확인하지 못한 항목은 "미확인"으로 표기)

## 1. 이전 사유와 조치
| 문제 | 증거 | 조치 |
|---|---|---|
| 빌드 거절 "repository has reached the maximum allowed number of images" (이미지 50개 한도) | 10/28 13:43 빌드 오류 로그 | 새 팀 `ddalggagclick`에 `gil-web`, `gil-web-api` 신규 배포, 이미지 정리 |
| 이전 계정 Active CPU 3h51m(4시간 한도), Invocations 947 | 이전 계정 Usage 캡처 | 카카오 서버의 Vercel 반복 호출 제거(`KEEPALIVE_SECONDS=0`; 설정 시점은 10/28 Render 변경 내역에 없고 Render 화면으로 확인하지 못함), cron은 Render 루트 주소만 |
| PR마다 빌드·이미지 누적 | 10/28 PR 빌드 시도 후 Canceled 없이 빌드됨(선님 보고) | Ignored Build Step(main만 빌드) 설정, 배포는 CI 성공 시 Hook로만(하루 1회) |

## 2. 새 팀 배포 확인
- 웹 `gil-web.vercel.app`, 백엔드 `gil-web-api` Ready(10/28 17:46).
- 카카오 → 웹 링크 발급 07:30, 07:38, 웹 AI 질문(출처 포함) 8:06 영상(10/29).
- Vercel Git 연결을 실수로 해제했다가 같은 날 재연결, Deploy Hook 삭제 후 재생성(`gil-main`, main), GitHub Secret `BACKEND_DEPLOY_HOOK_URL` 교체.
- SMTP 환경변수(SMTP_HOST, PORT, USERNAME, PASSWORD, FROM)를 Production에 설정(10/29, 화면 "19시간 전 추가"). 인증 메일 시험은 10/30 10:58에 통과했다(가입 201 → 서버 `auth.email.verify` 발송 기록 → 받은 편지함 도착 화면 → 메일 인증 200 → 로그인 200, 배포환경_APP_ENV_인증시험_기록 참조).
- 10/30 `APP_ENV` 값이 `development`로 남아 있어 가입, 로그인이 403이었고, `production`으로 수정 후 재배포하여 가입, 메일 인증, 로그인이 정상화되었다(별도 기록).

## 3. 사용량 기준값 (gil-web-api, 새 팀)
| 시각 | Active CPU | Invocations | Build CPU | Images Storage | Functions Storage |
|---|---|---|---|---|---|
| 10/29 오전 | 18m 14s | 125 | 26m | 1.49 GB | 1.49 GB |
| 10/29 17:14 | 42m 59s | 299 | 54m | 3.72 GB | 4.47 GB |
| 10/30 07:29 | 46m 38s | 313 | 1h 8m | 4.47 GB | 7.48 GB |
| 10/30 11:21 | 56m 41s | 445 | 1h 22m | 5.98 GB | 미확인 |
| 11/02 08:14 | 1h 9m | 544 | 1h 50m | 10.49 GB | 11.99 GB |
| 11/02 17:32 | 1h 29m | 717 | 2h 4m | 3.51 GB | 10.49 GB |
| 11/03 07:31 | 1h 29m | 720 | 2h 4m | 3.27 GB | 10.49 GB |
- 10/30 11:21 화면의 다른 항목: Fast Data Transfer 639.42 kB, Fast Origin Transfer 398.49 kB, CDN Requests 449, Function Invocations 445, Fluid Provisioned Memory 5.4 GB-Hrs. 화면에 프로젝트·기간 표기가 없어 앞의 표와 같은 범위인지는 확인하지 않았다.
- 밤사이(사용 없음, 10/29 17:14→10/30 07:29) Invocations +14, Active CPU +3m39s: 반복 호출 없음. Build CPU +14m, Functions Storage +3.01 GB는 00시대 예약 배포(Actions `Backend deploy #1`)로 보인다.
- 오늘 아침 이후(07:29→11:21): Active CPU +10m03s, Invocations +132, Build CPU +14m, Images Storage +1.51 GB. 이 시간대에 시험(토큰 시험, 가입·로그인 시험 다수)을 했다. 확인된 빌드는 10:50대 수동 Redeploy(6m 35s) 1회이고, Build CPU 증가분의 나머지 원인은 확인하지 못했다.
- 10/30 11:21 → 11/02 08:14(약 69시간): Active CPU +약 12분(56m41s → 1h 9m), Invocations +99, Build CPU +약 28분, Images Storage +4.51 GB, Fast Data Transfer 639.42 kB → 778.25 kB, CDN Requests 449 → 548, Fluid Provisioned Memory 5.4 → 6.7 GB-Hrs. 사용하지 않은 주말 동안 Invocations, CPU 증가는 작아 반복 호출은 없는 것으로 보인다. Build CPU와 Images Storage 증가는 이 기간의 빌드(배포 목록으로 확인 필요)에서 온 것으로 보이며 원인 배포는 확인하지 않았다. 11/02 화면에도 프로젝트, 기간 표기는 없다.
- 한도: Active CPU 4시간 중 약 24%(10/30 11:21, 56m41s), 약 29%(11/02 08:14, 1h 9m). 이전 계정은 3h51m이었다.

## 3-1. 배포 목록 확인 (gil-web-api, 2026-10-30 08:17, 10:58 화면, 11/02 08:36 화면 추가)
| 시각(10:58 화면 기준) | 출처 | 브랜치 | 비고 |
|---|---|---|---|
| 약 2일 전 | #225/#226 커밋 525b35b | dev | 프로젝트 첫 배포(가져오기 시 기본 브랜치 dev). Ignored Build Step 설정 전 |
| 1일 전 | "Merge repaired dev history into main" bf6ebce | main | 10/29 08:59 토큰 시험 로그의 배포(옛 코드, 5m 50s) |
| 22시간 전 | PR #236 병합 c8a9d05 | main | Git 연동 빌드 (6m 19s) |
| 19시간 전 | Redeploy of 위 배포 | main | Git 재연결 후 수동 재배포 (6m 21s) |
| 6시간 전 | c8a9d05 | main | 예약 실행의 Deploy Hook 빌드 (6m 48s) |
| 6분 전(약 10:50) | Redeploy of BMkpKW… (위 Hook 빌드의 재배포) | main | `APP_ENV` 수정 반영용 수동 재배포 (6m 35s), 10/30 시험 당시 Production. 배포 ID `dpl_GZSCLX…` |
| 이후(11/02 08:36 화면에서 "3일 전", "2일 전") | PR #238 병합 `8b2a2fe` "진입 선택 창, 플로팅 내비게이션, 저장 설정 통합, 황금비 여백"(#239) 2회 빌드(6m 19s, 6m 17s) | main | 10/30 시험 이후에 생긴 Production 배포. "2일 전" 빌드(6m 17s)의 상세 화면에서 생성 경로가 Deploy Hook, 상태 Ready, Current(현재 Production)임을 확인했다. "3일 전" 빌드(6m 19s)의 생성 경로는 확인하지 않았다. 11/02 08:36 화면 기준 현재 Production은 `8b2a2fe`였고(이후 아래 행의 `95b989b`로 바뀜) 10/30 검증 기록의 시험 대상(`c8a9d05`)과 다르다. 제목 기준으로 화면 변경 PR로 보이나 백엔드 변경 여부는 확인하지 않았다. 정확한 시각은 목록에 없음 |
| 11/03 08:58 화면에서 "19h ago"(11/02 약 14시) | "chore: 화면 수정 최종 반영 (#248)" `95b989b` | main | Production, Ready, 6m 16s. 목록 맨 위 항목이며 Current 표시 여부와 생성 경로(Git 연동/Hook)는 붙여 준 화면에 없어 확인하지 않았다. `8b2a2fe` 이후의 새 Production이며 10/30 시험 대상(`c8a9d05`)과 다르다. 같은 화면에서 `8b2a2fe` 빌드는 Oct 31(6m 17s)·Oct 30(6m 19s)로 표시됨 |
- 첫 배포 이후 `dev` 브랜치 배포는 목록에 없음: Ignored Build Step이 dev 빌드를 막은 것으로 판단.
- 11/02 08:36 화면은 Author `ksunnyoo`, Environment `Production`으로 거른 목록이다. 다른 작성자의 배포와 Preview 배포는 보이지 않아, 10/30 11:21 이후 Build CPU 약 28분 증가를 이 목록의 빌드 2회(약 12.6분)만으로는 설명하지 못한다(나머지는 확인하지 않음).
- 11/03 08:58 화면은 Author 2명(ksunnyoo, many-1482), Environment Production, Status 필터가 걸린 목록이라 전체 배포가 아닐 수 있다. 이 목록에는 Production 3건(`95b989b`, `8b2a2fe` ×2)만 보이고 이전 `c8a9d05` 배포들은 없다(필터 때문인지 보존 정책으로 삭제됐는지는 확인하지 않음). 화면 하단에 "Deployment Retention is enabled for this project — some deployments will be deleted after a set time period" 안내가 있다. 11/02 17:32 사용량의 Build CPU +14분 중 약 6분은 `95b989b` 빌드(6m 16s)와 맞는 것으로 보이나 나머지 약 8분은 확인하지 않았다. 11/03 00:00 예약 배포로 볼 수 있는 빌드는 이 목록과 11/03 07:31 사용량에서 보이지 않는다(원인 미확인).
- Active CPU 잔여: 한도 4시간에서 11/02 08:14의 1h 9m을 빼면 약 2시간 50분이다(1h 9m은 반올림된 값). 한도 기간(청구 주기)의 시작일은 화면으로 확인하지 않았다.
- 같은 커밋 c8a9d05가 4번 빌드됨(Git 연동 1, 재배포 1, Hook 1, 환경변수 반영 재배포 1). 이미지·Build CPU가 그만큼 늘었다. main 병합 시 Git 연동 빌드와 하루 한 번 Hook 빌드가 겹치는 구조이다. 개선 여부는 팀에서 결정하지 않았다(미결정).
- Hook 빌드가 Ignored Build Step(main만 빌드)에 막히지 않고 생성됨: 두 설정이 함께 동작.
- 환경변수는 수정만으로 적용되지 않고 새 배포(Redeploy)가 필요하다. 이번에 확인했다.

## 3-2. 무료 한도 경고 (Function Storage 10 GB)
- Vercel 알림 메일(발신 notifications@vercel.com, 팀 ddalggagclick): 10/30(금) 오전 11:23 "Function Storage (10 GB)의 75% 사용", 10/30 오후 2:47 "100% 사용". 100% 이후에는 별도 알림이 없다고 안내됨.
- 사용량 화면: 10/30 07:29 Functions Storage 7.48 GB → 11/02 08:14 11.99 GB(한도 10 GB 초과). 10/29 오전 1.49 GB → 17:14 4.47 GB → 10/30 07:29 7.48 GB로 배포가 생길 때마다 1.5 GB 안팎씩 늘었다(관찰값, 정확한 배포별 증가량은 확인하지 않음).
- 증가 원인으로 보이는 것: 새 팀 이전 후 `gil-web-api` Production 배포 8개(c8a9d05 4회, 8b2a2fe 2회 포함)와 다른 프로젝트, Preview 배포. 11/02 08:36의 목록은 Author, Production으로 거른 것이라 전체 배포 수는 확인하지 않았다.
- Vercel 공지(2026-09-16 변경)에 따르면 Hobby 팀의 Deployment Storage는 10 GB이고, 초과하면 새 배포가 막힐 수 있다. 프로젝트마다 최근 Production 3개와 최근 배포 3개는 보존하고, 현재 Production 배포는 삭제되지 않는다. 한도 초과 팀은 보존 대상 밖의 배포가 즉시 삭제된다고 안내됨(Vercel changelog). 실제로 이 팀의 배포가 삭제되었는지는 확인하지 않았다.
- 11/02 09:10경 담당자 김선이 Vercel에서 이미지를 최근 2개만 남기고 삭제했다고 알려 왔다(삭제 전후 사용량 화면은 확인하지 않음). 빌드 로그에는 `buildah`로 컨테이너 이미지를 만들어 Vercel 레지스트리에 올리는 단계가 있어, 배포마다 이미지가 쌓이는 구조로 보인다.
- 11/02 09:34 담당자가 `gil-web-api.vercel.app/health`를 열어 `{"status":"ok","service":"inheritance-backend"}` 응답을 확인했다(담당자 제공 화면). 주소 끝에 `/health`가 없는 최상위 주소는 `{"detail":"Not Found"}`(연결된 화면 없음, 서버는 응답).
- 11/02 17:32 사용량 화면(08:14 화면과 같은 항목, 누적 형태): Images Storage 3.51 GB(08:14의 10.49 GB에서 감소), Functions Storage 10.49 GB(11.99 GB에서 감소했으나 한도 10 GB 초과 상태), Active CPU 1h 29m(+20분), Invocations 717(+173), Build CPU 2h 4m(+14분), Fast Data Transfer 1.03 MB, Fast Origin Transfer 642.99 kB, CDN Requests 722, Fluid Provisioned Memory 8.8 GB-Hrs. Active CPU 잔여는 한도 4시간에서 1h 29m을 뺀 약 2시간 30분이다. Build CPU +14분의 원인 빌드는 확인하지 않았다. 같은 날 09:34에 제공된 화면(Images Storage 3.01 GB, Active CPU 2m 6s, Invocations 55)은 기간, 범위가 달라 이 표에 넣지 않았다.
- 11/02 17:32 기준 새 배포가 막히는지는 확인하지 않았다.
- 11/03 07:31 사용량 화면(17:32 화면과 같은 형태): Active CPU 1h 29m, Build CPU 2h 4m, Functions Storage 10.49 GB는 17:32와 같고, Invocations 717→720(+3), CDN Requests 722→724, Fast Data Transfer 1.03→1.04 MB, Images Storage 3.51→3.27 GB(감소, 원인 미확인). 밤사이 Build CPU와 Functions Storage가 늘지 않았으므로 00:00 KST 예약 배포로 인한 새 빌드는 이 값에서는 보이지 않는다(예약 배포가 실행되지 않은 이유는 확인하지 않음). Functions Storage는 여전히 한도 10 GB를 넘은 상태이다.

## 4. 카카오 관찰 (해결 아님)
- 10/29 13:27 카카오톡에 "안녕하세요", "상속 절차 시작"을 보냈으나 응답이 없었고 Render 로그에도 해당 시각 `[skill]` 기록이 없음(UTC 04:27 전후 공백). 13:32 이후 정상. 서버 재시작 흔적은 없음. 원인 미확인, 카카오 쪽 입력 전달 문제로 추정.
- 입력창 근처 문구는 카카오톡 앱 기능이며 챗봇 설정으로 제어할 수 없음.
