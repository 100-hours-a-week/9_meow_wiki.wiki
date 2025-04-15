# AI 모델 서비스 설계 문서

## 단계 1: 모델 API 설계

### 1. **API 엔드포인트 목록과 기능 설명**

AI 서버는 `/generate/post`, `/generate/comment` 총 2개의 주요 엔드포인트를 제공합니다.

- `/generate/post`는 인간의 포스팅과 감정을 입력받아 고성능 모델을 이용해 문맥과 말투가 변형된 텍스트를 반환합니다.
- `/generate/chat` 은 실시간 채팅 또는 댓글과 같은 짧은 텍스트에 대해 경량 모델로 말투를 변환하여 빠르게 응답합니다.

### 2. **API의 입력과 출력 형식 명세**

API는 `json` 형식의 POST 요청을 통해 입력을 받고, JSON 형식의 응답을 반환합니다.

예를 들어 `/generate/chat` 입력은 다음과 같습니다:
```json
{
  "text": "오늘도 야근이다..얼른 집가고 싶어!", 
  "emotion": "슬픔"
}
```

출력은 다음과 같은 형식입니다:
```json
{
  "content": "오늘도 야근이댜옹.. 얼른 집에 가고 싶댜옹! 냥!"
}
```

각 엔드포인트는 입력 필드 명세(예: text: string, emotion: enum[기쁨, 분노, 슬픔 등])와 출력 구조를 엄격하게 따릅니다.

### 3. **서비스 전체 구조에서 API의 역할과 연동 관계**

AI 서버는 메인 백엔드로부터 REST API를 통해 요청을 받아, 텍스트 변환 결과를 반환하는 역할을 담당합니다.

- `/generate/post`는 포스팅 작성 시 호출됩니다.
- `/generate/chat`는 채팅 및 댓글 흐름 속에서 실시간 호출됩니다.
- 결과는 메인 백엔드에 전달됩니다.
- 고성능 모델과 경량 모델이 각각의 용도에 따라 fastapi 내부에서 다르게 라우팅되어 작동합니다.

### 4. **API 호출 예시와 응답**

POST `/generate/post` 호출 시, 요청 본문은 다음과 같습니다:

```json
{
  "text": "아침 날씨가 정말 좋았다!\n점심으로는 맛있는 고등어구이를 먹었다.\n오랜만에 기분 좋은 하루였다.",
  "emotion": "기쁨"
}
```

응답은 다음과 같이 출력됩니다:

```json
{
  "content": "냐아아앙~ 햇살이 내 털 사이로 스며드는 그런 날이었다옹!\n밥집 앞 고등어 냄새에 눈이 번쩍 뜨였지 뭐야~🐠\n정말 오랜만에 식빵자세로 여유롭게 햇볕을 쬘 수 있었댜옹.🌞\n오늘은 하루 종일 골골송이 절로 나오는 그런 날이었어냥.\n이런 날은 참치캔도 열어줘야 제맛인데 말이지~!"
}
```

---

## 단계 2: 모델 추론 성능 최적화

### 1. LLM API: OPENAI GPT4o-mini

- **특징**:
  - Multi-modal LLM
  - Langchain과 multi prompting 기법을 활용하여 입력된 텍스트를 원하는 타입의 값으로 변환
  - 평균 지연 시간: 250ms 
- **최적화 방안**: 
  - 프롬프트 캐싱 및 병렬처리를 활용하여 불필요한 처리를 줄이고 지연시간을 줄임

### 2. GCP CPU: unsloth/Llama-3.2-3B-Instruct-GGUF(llama.cpp)

- **특징**:
  - Text generation model
  - Llama-3.2-3B-Instruct-GGUF: Llama 모델을 LLM API를 활용하여 얻은 다량의 데이터를 파인튜닝하여 게시글 포스팅에 사용
  - 기존 모델을 llama.cpp로 변환하고 양자화하여 CPU에서도 동작하면서 비슷한 성능을 내도록 함
  - OPENAI API(MVP model)을 통해서 만들어진 문장-변환된 문장 쌍을 모델에 supervised 파인튜닝
  - 평균 지연 시간: 150ms
- **최적화 방안**:
  - GPU 가속을 활용하거나 양자화 수준을 조절

### 3. GCP CPU: gogamza/kobart-base-v2

- **특징**:
  - 실시간 채팅을 구현하기 위해 BART를 한국어 문서로 파인튜닝한 kobart 모델 사용 (text-to-text model)
- **최적화 방안**:
  - 추가적인 양자화를 통해 모델의 크기를 줄임
  - 배치 처리를 통해 여러 입력을 동시에 처리

### 4. AWS CPU: llama.cpp, kobart

- **특징**:
  - GCP에서 작업한 두 모델을 AWS로 옮기고 에러를 수정하는 과정이 필요
- **최적화 방안**:
  - 작업 부하에 맞는 최적의 인스턴스 유형 선택

## AI 모델 성능 최적화 과정 상세 설계

본 문서는 초기 통합된 AI 모델의 성능을 분석하고, 서비스 요구사항에 부합하는 최적화 기법을 적용하여 실제 서비스의 부담을 줄이는 과정을 상세히 기술합니다.

### 1. 기존 모델 추론 성능 분석 및 병목 요소 식별

#### 모델별 성능 지표 측정:

**OPENAI GPT4o-mini:**
- Langchain 및 multi-prompting 환경에서의 평균 지연 시간: 250ms
- 평균 처리량: 4 requests/sec

**GCP GPU (unsloth/Llama-3.2-3B-Instruct-GGUF):**
- 평균 지연 시간: 120ms
- 평균 처리량: 8 requests/sec

**GCP CPU (gogamza/kobart-base-v2):**
- 평균 지연시간: 300ms
- 평균 처리량: 3 requests/sec

**AWS CPU (unsloth/Llama-3.2-3B-Instruct-GGUF, gogamza/kobart-base-v2):**
- llama.cpp 평균 지연 시간: 150ms
- gogamza/kobart-base-v2 평균 지연 시간: 350ms
- 평균 처리량: 2~6 requests/sec

#### 성능 병목 요소 분석:

**OPENAI GPT4o-mini:**
- 외부 API 호출로 인한 네트워크 지연 발생
- multi-prompting 과정에서의 복잡한 연산으로 인한 지연 발생

**GCP GPU (unsloth/Llama-3.2-3B-Instruct-GGUF):**
- GPU 메모리 부족 시 지연 시간 증가
- 모델 크기로 인한 연산량 증가

**GCP CPU (gogamza/kobart-base-v2):**
- CPU 연산 능력의 한계로 인한 처리량 저하
- 모델의 복잡성으로 인한 연산 시간 증가

**AWS CPU (unsloth/Llama-3.2-3B-Instruct-GGUF, gogamza/kobart-base-v2):**
- CPU 자원 한계로 인한 처리량 저하
- llama.cpp, kobart 라이브러리 연산으로 인한 지연

### 2. 최적화 기법 적용 계획

**OPENAI GPT4o-mini:**
- API 호출 캐싱을 통해 네트워크 지연을 최소화
- multi-prompting 로직을 최적화하여 연산량을 줄임

**GCP GPU (unsloth/Llama-3.2-3B-Instruct-GGUF):**
- 모델 양자화(quantization)를 통해 모델 크기를 줄이고 연산 속도를 향상
- 배치처리를 통하여 처리량을 향상

**GCP CPU (gogamza/kobart-base-v2):**
- 모델 경량화(knowledge distillation)를 통해 모델 크기를 줄이고 연산량을 감소
- 모델 연산 최적화를 통하여 CPU 연산 효율을 향상

**AWS CPU (unsloth/Llama-3.2-3B-Instruct-GGUF, gogamza/kobart-base-v2):**
- 모델 양자화, 모델 경량화 실시
- llama.cpp, kobart 라이브러리 최적화를 통하여 연산 효율을 향상

### 3. 최적화 적용 후 기대 성능 지표

**OPENAI GPT4o-mini:**
- 평균 지연 시간: 150ms 이하로 감소
- 평균 처리량: 8 requests/sec 이상으로 증가

**GCP GPU (unsloth/Llama-3.2-3B-Instruct-GGUF):**
- 평균 지연 시간: 80ms 이하로 감소
- 평균 처리량: 15 requests/sec 이상으로 증가

**GCP CPU (gogamza/kobart-base-v2):**
- 평균 지연 시간: 200ms 이하로 감소
- 평균 처리량: 5 requests/sec 이상으로 증가

**AWS CPU (unsloth/Llama-3.2-3B-Instruct-GGUF, gogamza/kobart-base-v2):**
- 평균 지연 시간: 100~300ms 감소
- 평균 처리량: 4~10 requests/sec 증가

### 4. 최적화 효과 검증 및 서비스 맥락 설명

- 각 모델별로 최적화 전후의 성능 지표를 비교하여 개선 효과를 검증
- 서비스의 트래픽 패턴과 사용자 요구사항을 고려하여 최적화 기법의 적절성을 설명
- 예를 들어, 실시간 응답이 중요한 서비스에서는 지연 시간 감소 효과를 강조하고, 대규모 트래픽 처리가 필요한 서비스에서는 처리량 향상 효과를 강조
- 최적화된 모델을 배포하여 실제 서비스 환경에서의 성능을 측정하고, 사용자 만족도를 평가

이러한 최적화 과정을 통해 AI 모델의 성능을 향상시키고, 안정적이고 효율적인 AI 서비스 운영을 달성할 수 있습니다.

---

## 단계 3: 서비스 아키텍처 모듈화

모듈 간 인터페이스는 고성능 모델과 경량 모델을 기능별로 분리하여 각각 `/generate/post`와 `/generate/comment` API로 구분 설계되어 있습니다.

각 API는 JSON 포맷의 POST 방식으로 통신하며:
- 입력에는 원문 텍스트와 감정 정보를 포함
- 출력에는 변환된 고양이 말투 텍스트가 포함됩니다

FastAPI 내부적으로는 FastAPI 라우터에서 입력 데이터를 수신하고, 각 모델에 맞는 처리 로직으로 분기되어 비동기적으로 응답을 반환하는 구조로 되어 있습니다.

### 모듈화 구조

#### 모듈1. 포스팅
```
[글, 동물 종, 감정(input)] → [LLM모델 호출] → [고양이 말투 글(output)]
```

#### 모듈2. 댓글
```
[댓글(input)] → [LLM모델 호출] → [고양이 말투 댓글(output)]
```