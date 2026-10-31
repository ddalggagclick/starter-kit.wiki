# 배포·운영 기록 — Vercel 계정 이전과 사용량 (2026-10-29~30)

작성일: 2026-10-30 (최종, 확인하지 못한 항목은 "미확인"으로 표기)

## 1. 이전 사유와 조치
| 문제 | 증거 | 조치 |
|---|---|---|
| 빌드 거절 "repository has reached the maximum allowed number of images" (이미지 50개 한도) | 10/28 13:43 빌드 오류 로그 | 새 팀 `ddalggagclick`에 `gil-web`, `gil-web-api` 신규 배포, 이미지 정리 |
| 이전 계정 Active CPU 3h51m(4시간 한도), Invocations 947 | 이전 계정 Usage 캡처 | 카카오 서버의 Vercel 반복 호출 제거(`KEEPALIVE_SECONDS=0`), cron은 Render 루트 주소만 |
| PR마다 빌드·이미지 누적 | 10/28 PR 빌드 시도 후 Canceled 없이 빌드됨(선님 보고) | Ignored Build Step(main만 빌드) 설정, 배포는 CI 성공 시 Hook로만(하루 1회) |

## 2. 새 팀 배포 확인
- 웹 `gil-web.vercel.app`, 백엔드 `gil-web-api` Ready(10/28 17:46).
- 카카오 → 웹 링크 발급 07:30·07:38, 웹 AI 질문(출처 포함) 8:06 영상(10/29).
- Vercel Git 연결을 실수로 해제했다가 같은 날 재연결, Deploy Hook 삭제 후 재생성(`gil-main`, main), GitHub Secret `BACKEND_DEPLOY_HOOK_URL` 교체.
- SMTP 환경변수(SMTP_HOST·PORT·USERNAME·PASSWORD·FROM)를 Production에 설정(10/29, 화면 "19시간 전 추가"). 인증 메일 시험은 10/30 10:58에 통과했다(가입 201 → 서버 `auth.email.verify` 발송 기록 → 받은 편지함 도착 화면 → 메일 인증 200 → 로그인 200, 배포환경_APP_ENV_인증시험_기록 참조).
- 10/30 `APP_ENV` 값이 `development`로 남아 있어 가입·로그인이 403이었고, `production`으로 수정 후 재배포하여 가입·메일 인증·로그인이 정상화되었다(별도 기록).

## 3. 사용량 기준값 (gil-web-api, 새 팀)
| 시각 | Active CPU | Invocations | Build CPU | Images Storage | Functions Storage |
|---|---|---|---|---|---|
| 10/29 오전 | 18m 14s | 125 | 26m | 1.49 GB | 1.49 GB |
| 10/29 17:14 | 42m 59s | 299 | 54m | 3.72 GB | 4.47 GB |
| 10/30 07:29 | 46m 38s | 313 | 1h 8m | 4.47 GB | 7.48 GB |
| 10/30 11:21 | 56m 41s | 445 | 1h 22m | 5.98 GB | 미확인 |
- 10/30 11:21 화면의 다른 항목: Fast Data Transfer 639.42 kB, Fast Origin Transfer 398.49 kB, CDN Requests 449, Function Invocations 445, Fluid Provisioned Memory 5.4 GB-Hrs. 화면에 프로젝트·기간 표기가 없어 앞의 표와 같은 범위인지는 확인하지 않았다.
- 밤사이(사용 없음, 10/29 17:14→10/30 07:29) Invocations +14, Active CPU +3m39s: 반복 호출 없음. Build CPU +14m, Functions Storage +3.01 GB는 00시대 예약 배포(Actions `Backend deploy #1`)로 보인다.
- 오늘 아침 이후(07:29→11:21): Active CPU +10m03s, Invocations +132, Build CPU +14m, Images Storage +1.51 GB. 이 시간대에 시험(토큰 시험, 가입·로그인 시험 다수)을 했다. 확인된 빌드는 10:50대 수동 Redeploy(6m 35s) 1회이고, Build CPU 증가분의 나머지 원인은 확인하지 못했다.
- 한도: Active CPU 4시간 중 약 24%(56m41s). 이전 계정은 3h51m이었다.

## 3-1. 배포 목록 확인 (gil-web-api, 2026-10-30 08:17·10:58 화면)
| 시각(10:58 화면 기준) | 출처 | 브랜치 | 비고 |
|---|---|---|---|
| 약 2일 전 | #225/#226 커밋 525b35b | dev | 프로젝트 첫 배포(가져오기 시 기본 브랜치 dev). Ignored Build Step 설정 전 |
| 1일 전 | "Merge repaired dev history into main" bf6ebce | main | 10/29 08:59 토큰 시험 로그의 배포(옛 코드, 5m 50s) |
| 22시간 전 | PR #236 병합 c8a9d05 | main | Git 연동 빌드 (6m 19s) |
| 19시간 전 | Redeploy of 위 배포 | main | Git 재연결 후 수동 재배포 (6m 21s) |
| 6시간 전 | c8a9d05 | main | 예약 실행의 Deploy Hook 빌드 (6m 48s) |
| 6분 전(약 10:50) | Redeploy of BMkpKW… (위 Hook 빌드의 재배포) | main | `APP_ENV` 수정 반영용 수동 재배포 (6m 35s), 현재 Production. 배포 ID `dpl_GZSCLX…` |
- 첫 배포 이후 `dev` 브랜치 배포는 목록에 없음: Ignored Build Step이 dev 빌드를 막은 것으로 판단.
- 같은 커밋 c8a9d05가 4번 빌드됨(Git 연동 1, 재배포 1, Hook 1, 환경변수 반영 재배포 1). 이미지·Build CPU가 그만큼 늘었다. main 병합 시 Git 연동 빌드와 하루 한 번 Hook 빌드가 겹치는 구조이다. 개선 여부는 팀에서 결정하지 않았다(미결정).
- Hook 빌드가 Ignored Build Step(main만 빌드)에 막히지 않고 생성됨: 두 설정이 함께 동작.
- 환경변수는 수정만으로 적용되지 않고 새 배포(Redeploy)가 필요하다. 이번에 확인했다.

## 4. 카카오 관찰 (해결 아님)
- 10/29 13:27 카카오톡에 "안녕하세요"·"상속 절차 시작"을 보냈으나 응답이 없었고 Render 로그에도 해당 시각 `[skill]` 기록이 없음(UTC 04:27 전후 공백). 13:32 이후 정상. 서버 재시작 흔적은 없음. 원인 미확인, 카카오 쪽 입력 전달 문제로 추정.
- 입력창 근처 문구는 카카오톡 앱 기능이며 챗봇 설정으로 제어할 수 없음.
