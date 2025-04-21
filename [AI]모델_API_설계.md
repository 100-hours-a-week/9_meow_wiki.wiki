# 1. **API 엔드포인트 목록과 기능 설명**

| Endpoint            | Method | 설명                                                                 |
|---------------------|--------|----------------------------------------------------------------------|
| `/generate/post`    | POST   | 사용자 포스팅과 감정을 입력받아 문맥과 말투가 반영된 텍스트를 생성 (고성능 모델 사용) |
| `/generate/chat`    | POST   | 실시간 채팅 문장을 경량 모델로 빠르게 말투 변환                      |
| `/generate/comment` | POST   | 포스팅에 대한 댓글을 실시간으로 말투 변환 (경량 모델 기반)             |
| `/healthcheck`      | GET    | 서버 상태를 확인 (GCP 환경에서의 상태 점검용)                         |
| `/info`             | GET    | 사용 중인 모델 정보 및 서버 설정 반환 (버전, 해상도 등)              |

## `/generate/post` 흐름도

```
POST /generate/post → [FastAPI 서버] 
                            ├─ 사용자 포스팅 + 감정 입력 수신 
                            ├─ 감정에 따른 프롬프트 템플릿 선택 
                            ├─ 선택된 프롬프트 기반으로 RAG를 통해 유사 문맥의 예시 포스팅을 벡터 DB에서 검색하여 LLM의 컨텍스트로 추가
                            ├─ 고성능 LLM 호출 (문맥 + 말투 동시 변환 + 이모지 등 스타일링)
                            └─ 최종 텍스트 응답 반환

                        ← 응답: { "content": "냐아아앙~🐾 햇살이 내 털 사이로 스며드는 그런 날이었다옹!..." }
```

# 2. **API의 입력과 출력 형식 명세**

`/generate/post` -post
```json
{  
   "text": "아침 날씨가 정말 좋았다!\n점심으로는 맛있는 고등어구이를 먹었다.\n오랜만에 기분 좋은 하루였다.",
   "animal": "고양이", 
   "emotion": "기쁨"
}
```

### 1. text
`type`: string

인간의 시점으로 작성한 사용자의 포스팅 본문 내용

### 2.animal
`type`: string

회원가입 당시 설정한 동물

[고양이/강아지]

### 3.emotion
`type`: string

게시글 작성 시 선택하는 감정의 종류

[냥(일반),행복, 호기심, 슬픔, 까칠, 화남]

fast api 설계 예시
```python
@router.post("/generate/post", response_model=PostResponse)
async def generate_post(req: PostRequest) -> PostResponse:
        prompt_template = prompt_emotion(req.emotion)
        example = retrieve(req.text)
        full_prompt = prompt_template.format(
            user_text=req.text,
            context="\n".join(example)
        )
        generated_text = call_llm(full_prompt)

        return PostResponse(content=generated_text)

```

응답 본문:
```json
{
  "content": "냐아아앙~🐾 햇살이 내 털 사이로 스며드는 그런 날이었다옹!\n밥집 앞 고등어 냄새에 눈이 번쩍 뜨였지 뭐야~🐠😻\n정말 오랜만에 식빵자세로 여유롭게 햇볕을 쬘 수 있었댜옹.🌞\n오늘은 하루 종일 골골송이 절로 나오는 그런 날이었어냥.🎵\n이런 날은 참치캔도 열어줘야 제맛인데 말이지~!"
}
```
## 오류 처리 방안 및 예외 사항

### 유효성 검사 (Validation)
> 메인 백엔드에서 유효성 검사 이후 AI 서버로 api 요청 전달
- `text`, `animal`, `emotion` 중 하나라도 비어 있을 경우
- 서버 내부 에러로 AI 모델 응답 실패 시

### 500 (Server error)

> AI 서버 연결 실패, 모델 응답 실패, 처리 중 예외 발생 등

```json
{
  "message": "AI 서버 연결에 실패 했습니다.",
  "data": null
}
```

## 3. **서비스 전체 구조에서 API의 역할과 연동 관계**

## 3. 서비스 전체 구조에서 AI API의 역할과 연동 관계

### 시스템 내 AI 서버의 위치와 역할

AI 서버는 전체 시스템에서 **모델 추론만 전담하는 독립적인 마이크로서비스(Microservice)**로 설계되어 있으며,  
요청 흐름은 **메인 백엔드 서버가 주도**합니다.

- 클라이언트(앱/웹)는 AI 서버에 직접 접근하지 않습니다.
- 메인 백엔드 서버가 사용자 입력을 수집 및 전처리하여 AI 서버에 전달하고,  
  AI 응답을 다시 사용자에게 반환하는 구조입니다.
- 이 구조를 통해 다음과 같은 이점을 얻습니다:
  - 클라이언트의 로직 단순화 (AI 호출 방식 추상화)
  - 백엔드 중심의 권한 및 흐름 제어
  - AI 서버는 모델 추론에만 집중 가능

### 연동 구조 요약

```text
[Client (앱/웹)]
        │
        ▼
[Main Backend Server]
  - 사용자 입력 수신
  - 입력 전처리 및 유효성 검사
  - 권한 검증
  - AI 요청 전송
        │
        ▼
[AI Inference Server (FastAPI)]
  - 프롬프트 분기
  - LLM 또는 임베딩 모델 추론
  - 결과 반환
        │
        ▼
[Main Backend Server]
  - 결과 후처리
  - 사용자에게 응답 전달
        │
        ▼
[Client에게 최종 결과 전달]
```

### AI API 설계 시 고려해야 할 사항

| 항목                   | 고려 사항                                                                 | 개선 방향 및 대응 전략                                                                                   |
|------------------------|--------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| 서비스 내 역할           | AI 서버는 추론 전용 마이크로서비스이며, 메인 백엔드가 요청 흐름을 제어                           | - 직접 호출 불가<br>- 응답 형식 및 입력 구조의 명확한 규약 필요                                           |
| LLM 추론 지연           | 고성능 모델(GPT-4, KoLLaMA2 등) 호출 시 평균 수 초 소요                                             | - 비동기 응답 처리 구조 적용<br>- 대기 시간 초과 방지 로직<br>- 진행 상태 표시 UI 고려                    |
| 동시 요청 처리           | 고성능 LLM은 병렬 추론 처리에 한계 있음                                                             | - Gunicorn/Uvicorn worker 수 조정<br>- 큐 기반 요청 처리<br>- 추론 캐시 전략 적용                         |
| 모델 로딩 시간           | 서버 재시작 또는 모델 교체 시 초기 로딩 지연                                                         | - 모델 preload<br>- lazy loading 전략<br>- warm-up endpoint 도입                                         |
| API 경량화 및 표준화     | 추론 요청을 경량화하고 응답 포맷은 일관되게 유지 필요                                               | - 입력 필드 최소화<br>- 응답 JSON 스키마 표준화<br>- `/health`, `/info`, `/generate/*` 명확한 역할 구분 |

---

### 추가 메모

- 현재 구조는 **서버 주도형(Server-driven architecture)**이며,  
  AI 서버는 **명령 기반(Microservice Command Pattern)**으로 동작합니다.
- 클라이언트는 추론 방식, 프롬프트 구성, 모델 선택 등에 관여하지 않고,  
  모든 로직은 메인 백엔드와 AI 서버에서 처리됩니다.
- 향후 유연한 API 구조가 필요하다면, 파라미터 기반 옵션 제어 방식으로 확장 가능합니다.
