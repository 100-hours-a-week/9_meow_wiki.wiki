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
   "animal": "고양이:", 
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
- `text`, `animal`, `emotion` 중 하나라도 비어 있을 경우
- 서버 내부 에러로 AI 모델 응답 실패 시

### 400 (Bad Request)

> 필수 입력값 누락 또는 비어 있음

```json
{
  "message": "프롬프트가 비어 있습니다.",
  "data": null
}

```
### 500 (Server error)

> AI 서버 연결 실패, 모델 응답 실패, 처리 중 예외 발생 등

```json
{
  "message": "AI 서버 연결에 실패 했습니다.",
  "data": null
}
```

# 3. **서비스 전체 구조에서 API의 역할과 연동 관계**

AI API 설계 시 고려해야 할 사항



         항목        |       고려 사항                             |                        개선 방법.                                 |
--------------------| ---------------------------------------- | ---------------------------------------------------------------- |
1. LLM 추론 지연      | 고성능 모델 호출시 평균 수 초 소요 (특히 GPT-4 등) | - 응답 허용 시간 설정- 사용자에게 Progress UI 표시- 답변 생성을 비동기로 분리. |
2. 동시 사용자 처리 한계 | 다수 요청 시 모델/서버 부하                    | - Gunicorn/Uvicorn Worker 수 조절- 모델 캐시 사용- Queue 기반 요청 처리. |
3. 모델 로딩 시간 | 서버 초기 부팅 또는 모델 교체시 지연                   | - 모델 Preload & Lazy Loading- Warmup Endpoint 마련.               |

| 항목                 | 고려사항 | 개선 방법                                                               |
|---------------------|--------|----------------------------------------------------------------------|
| 1. LLM 추론 지연      | 고성능 모델 호출시 평균 수 초 소요 (특히 GPT-4 등)   | - 응답 허용 시간 설정- 사용자에게 Progress UI 표시- 답변 생성을 비동기로 분리. |
| 2. 동시 사용자 처리 한계 | 다수 요청 시 모델/서버 부하   | Uvicorn Worker 수 조절- 모델 캐시 사용- Queue 기반 요청 처리.                      |
| 3. 모델 로딩 시간      |서버 초기 부팅 또는 모델 교체시 지연     | - 모델 Preload & Lazy Loading- Warmup Endpoint 마련.             |




