# Frontend 구조

프론트엔드는 React·Vite로 구현했습니다. 화면별 기능은 `frontend/src/features/`, 공통 API·상태·저장은 `frontend/src/shared/`, 공통 사이드바·모달은 `frontend/src/app-shell.tsx`에서 관리합니다.

## 현재 사용자 흐름 (2026-10-31 `dev` 코드 확인)

| 기능 | 구현 영역 |
|---|---|
| 첫 화면 진입 선택 창 | `features/checklist/entry-gateway.tsx` |
| 데스크톱 사이드바·모바일 메뉴·안내 모달 | `app-shell.tsx` |
| 초기 질문·공통 체크리스트·위험 안내 | `features/checklist/` |
| 독립 AI 대화 화면 `/ai`·플로팅 내비게이션 | `features/chat/floating-chat.tsx` |
| 저장 설정 통합 창(기기·서버·AI 대화) | `features/checklist/storage-settings.tsx` |
| 로그인·회원가입·계정 관리 | `features/auth/` |
| 절차 상세·공식 안내 | `features/procedures/`, `features/law/` |
| 카카오→웹 Handoff 수신 | `features/kakao/` |

전체 절차·상속 관계·상속세 안내는 화면 위 모달로 열 수 있고, 기존 주소도 유지됩니다. 첫 진입 시 체크리스트와 AI 질문 경로를 선택하며 `/ai`는 별도 대화 화면입니다. 기존 Wiki의 `/ai → /#ai` 설명은 **현재 구현과 다릅니다.**

## 저장 위치와 동의

체크리스트·AI 대화의 기기 저장과 계정 서버 저장은 별도 동의를 사용합니다. 저장 관련 설정은 통합 창에서 다루며, 서버와 기기 기록이 충돌하면 자동 병합하지 않고 사용자의 선택을 받습니다. UI 표시만으로 저장 성공이나 법적 적합성을 확정하지 않습니다.

검증 시 [화면과 디자인](상속길잡이-화면과-디자인), [구현·검증 현황](상속길잡이-검증-현황)을 함께 확인하세요.

← [핵심 모듈로 돌아가기](핵심-모듈)
