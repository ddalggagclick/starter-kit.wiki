# LLM 모듈

`llm/starter_llm/`은 모델 호출을 맡는 공통 패키지입니다. 상속 관련 질문이나 법률 규칙은 여기에 넣지 않습니다.

## 주요 기능

- `ModelPort.generate()`는 완성된 응답을 생성합니다.
- `ModelPort.stream()`은 생성 내용을 순차적으로 돌려줍니다.
- 공급자별 연결 코드는 `providers/`에 둡니다. 호출자는 공개 계약을 이용합니다.
- 응답 시간 제한, 오류 분류, 공급자 전환은 LLM 모듈에서 처리합니다.

## 공급자 전환

기본 공급자는 Gemini입니다. 설정에 따라 Groq를 후속 공급자로 사용하고, 로컬 개발에서는 Ollama를 선택할 수 있습니다. 전환 조건은 사용량 제한(429), 공급자 장애, 시간 초과 등입니다. 같은 공급자에 무한 재시도하지 않습니다.

```mermaid
flowchart TD
  A[Backend의 ModelPort 호출] --> B[Gemini]
  B --> C{호출 성공?}
  C -->|예| D[응답 반환]
  C -->|설정된 전환 사유| E[Groq 또는 Ollama]
  E --> F{호출 성공?}
  F -->|예| D
  F -->|아니오| G[모델 오류 반환]
```

## 로컬에서 확인하기

```bash
uv run starter-llm status
uv run starter-llm validate --prompt '안녕하세요'
```

`status`와 `validate`는 외부 모델을 호출하지 않습니다. 실제 생성 시험은 API 키를 준비한 뒤 다음 명령으로 실행합니다.

```bash
uv run starter-llm generate --prompt '안녕하세요'
```

실패 시 `3`은 키 없음, `4`는 사용량 제한, `5`는 시간 초과, `6`은 공급자 사용 불가, `7`은 출력 오류입니다. `2`는 입력이나 설정 오류입니다. 이 값은 `llm/starter_llm/cli.py`의 종료 코드 기준입니다.

## 다른 서비스에서 바꿀 것

모델 호출 목적과 프롬프트, 사용 가능한 공급자, 환경변수를 검토합니다. 공개 Port와 반환 DTO는 필요한 변경이 입증되기 전까지 유지하는 편이 좋습니다.

**코드 참고:** [`llm/starter_llm/`](https://github.com/ddalggagclick/starter-kit/tree/dev/llm/starter_llm)

← [핵심 모듈로 돌아가기](핵심-모듈)
