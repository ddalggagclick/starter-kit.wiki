# Frontend 구조

프론트엔드는 React·Vite로 개발했습니다. 화면 기능은 `frontend/src/features/`, 공통 HTTP·상태·저장 로직은 `frontend/src/shared/`에서 관리합니다.

## 사용자에게 보이는 기능

| 기능 | 코드 영역 |
|---|---|
| 로그인·회원가입·계정 관리 | `features/auth/` |
| 초기 질문·체크리스트 | `features/checklist/` |
| AI 질문과 SSE 응답 | `features/chat/` |
| 절차 목록·상세 | `features/procedures/` |
| 카카오→웹 인계 | `features/kakao/` |
| 상속 관계·상속세 일반 안내 | `features/law/` |
| 오류 제보 화면 | `features/reports/` |

2026-10-28 확인한 코드에서는 AI 대화창을 첫 화면의 `#ai` 영역에 배치하고 `/ai` 접근을 해당 위치로 연결합니다. **화면 구조는 계속 수정 중입니다.** Mock이 남아 있는 기능도 있어 화면이 보인다는 사실만으로 실서버 연동을 확인할 수는 없습니다.

## 저장 위치와 동의

화면 상태와 영속 저장을 구분합니다. 브라우저 기록은 사용자 동의를 확인한 뒤 IndexedDB(Dexie)에 저장하며, 서버 기록과의 충돌 처리도 별도 정책을 따릅니다. 코드만으로 개인정보 정책의 법률 적합성을 단정하지 않습니다.

← [핵심 모듈로 돌아가기](핵심-모듈)
