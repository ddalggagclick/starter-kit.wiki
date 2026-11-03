# CI와 배포

CI는 코드를 자동 검사하는 과정이고, CD는 검사를 통과한 버전을 배포하는 과정입니다. **설정 파일 존재, 시험 결과, 운영 배포 확인**을 구분합니다.

## 현재 저장소의 워크플로 (2026-10-31 `dev` 확인)

| 파일 | 실행 조건 | 동작 |
|---|---|---|
| `.github/workflows/ci.yml` | `main`/`dev` 대상 PR, `main` push, 다른 워크플로의 재사용 호출 | 계약 검사, Frontend typecheck, test, build |
| `.github/workflows/deploy-backend.yml` | 예약 실행(UTC 15:00, 한국 시간 다음 날 00:00), 수동 실행 | `main`의 최근 25시간 커밋 확인 → CI 성공 시 Vercel Deploy Hook 요청 |
| `.github/workflows/deploy-frontend.yml` | 수동 트리거 파일만 존재 | 배포 job 비활성. Frontend는 Vercel Git 연동 사용 |

`backend-deploy` GitHub Environment Secret `BACKEND_DEPLOY_HOOK_URL`은 실제 값을 Wiki에 기록하지 않습니다. GitHub 예약 실행은 지정 시각보다 늦어질 수 있습니다.

## 보고된 시험 결과와 미확인 항목

2026-10-30 `information`의 PRD 7-3-1 / 7-3-5 검증 기록에는 예약 실행에서 CI가 통과하고 `main` 배포 Hook이 HTTP 201을 반환했다고 기록돼 있습니다. Vercel Production 배포의 Ready 상태도 해당 보고서에서 확인했습니다. **이번 Wiki 갱신에서 Actions와 Vercel의 실제 로그를 다시 시험한 것은 아닙니다.**

- CI 실패 시 배포 생략은 코드의 `needs.ci.result == 'success'` 조건으로 구현했지만, 보고서는 실패 사례를 실제로 시험하지 않았다고 명시합니다.
- Backend 전체 `pytest` 및 Ruff/Biome 전체 검사는 해당 CI 설정에 포함되지 않았습니다.
- 프론트엔드는 Vercel Git 연결 및 `main` 빌드 설정을 사용합니다.
- 배포 사용량과 컨테이너 기동, 법령 MCP, RAG 검색 성공은 CI 녹색 상태만으로 보장할 수 없습니다.

## 코드와 근거

- [GitHub CI 워크플로](https://github.com/ddalggagclick/starter-kit/blob/dev/.github/workflows/ci.yml)
- [GitHub Backend 배포 워크플로](https://github.com/ddalggagclick/starter-kit/blob/dev/.github/workflows/deploy-backend.yml)
- [GitHub Frontend 배포 워크플로](https://github.com/ddalggagclick/starter-kit/blob/dev/.github/workflows/deploy-frontend.yml)
- [기존 Docker·Vercel 시험 기록](검증-Docker-Vercel) — 작성 당시 판정은 변경하지 않음

실제 배포에 사용할 키와 DB 주소를 공개 Wiki, GitHub 소스, 로그에 올리지 않습니다.

← [아키텍처로 돌아가기](아키텍처)
