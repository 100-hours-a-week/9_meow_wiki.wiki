
# 🐾 서비스 아키텍처 모듈화

## 🔧 API 설계 개요

각 기능은 모델 특성에 따라 분리된 API로 구성되어 있으며, 모두 `POST` 방식의 JSON 포맷으로 통신합니다.

| API Endpoint          | 목적                        | 사용 모델     |
|-----------------------|-----------------------------|----------------|
| `/generate/post`      | 포스트 고양이 말투 변환      | 고성능 LLM     |
| `/generate/comment`   | 댓글 고양이 말투 변환        | 경량 모델      |
| `/generate/chat`      | 채팅 고양이 말투 변환        | 초경량 모델    |

- **입력**: 원문 텍스트 + 동물  (+ 감정)
- **출력**: 변환된 고양이(또는 선택 동물) 말투의 텍스트

FastAPI 라우터에서 입력을 수신하고, 각 모델에 맞는 처리 로직으로 비동기 분기되어 응답을 반환합니다.

---

## 🧩 모듈화 구조

### 🐱 모듈1. 포스팅
```
[글, 동물, 감정(input)] → [LLM모델 호출] → [고양이 말투 글(output)]
```


| 항목          | 내용 |
|---------------|------|
| **책임**       | 사용자 포스트를 감정이 담긴 고양이 말투로 변환 |
| **주요 기능**   | - 글/감정/동물 입력 수집<br>- 감정 기반 말투 스타일링<br>- 고성능 LLM 호출 후 포스트 형태로 반환 |
| **분리 이유**   | - 문맥 재구성과 감정 표현 필요<br>- 품질 중심 고성능 LLM 사용<br>- 응답 품질 우선, 비동기 처리 고려 |

#### 아키텍쳐
<img width="1160" alt="image" src="https://github.com/user-attachments/assets/3827a96a-b981-4641-a5b9-b5fb00709969" />

---

### 🐾 모듈2. 댓글
```
[동물, 댓글(input)] → [LLM모델 호출] → [고양이 말투 댓글(output)]
```

| 항목          | 내용 |
|---------------|------|
| **책임**       | 사용자 댓글을 고양이 말투로 변환 |
| **주요 기능**   | - 짧은 댓글 입력 수집<br>- 맥락 반영 간결한 응답 생성<br>- 말투 중심 변환 수행 |
| **분리 이유**   | - 말투만 바꾸는 단순 기능<br>- 빠른 처리와 호출 빈도 고려<br>- 경량 모델 사용, 실시간성 확보 |

#### 아키텍쳐
<img width="1160" alt="image" src="https://github.com/user-attachments/assets/3647d649-e72d-4c16-b73b-bb33a32be45e" />

---

### 🐾 모듈3. 채팅
```
[동물, 채팅(input)] → [LLM모델 호출] → [고양이 말투 채팅(output)]
```

| 항목          | 내용 |
|---------------|------|
| **책임**       | 실시간 채팅 메시지를 고양이 말투로 변환 |
| **주요 기능**   | - 실시간 채팅 수신<br>- 선택 동물 말투 스타일링<br>- 최소 처리로 응답 제공 |
| **분리 이유**   | - 실시간 스트림 특화<br>- 초경량 모델 기반<br>- 댓글보다 높은 빈도 대응 목적 |

---

#### 아키텍처 다이어그램
```
+----------------------+        +----------------------+
|  Main backend Layer  | -----> |  Application Layer   |
| (User Input / UI)    |        | (Router, Prompt)     |
+----------------------+        +----------+-----------+
                                          |
                                          v
                             +---------------------------+
                             |     Model Serving Layer    |
                             | (LLM / Embedding)          |
                             +-----------+---------------+
                                         |
                                         v
                             +---------------------------+
                             |  Model Optimization Layer  |
                             | (Quant, LoRA, Monitor)     |
                             +-----------+---------------+
                                         |
                                         v
                             +---------------------------+
                             |      Data Store Layer      |
                             |        (ChromaDB)          |
                             +-----------+---------------+
                                         |
                                         v
                        +------------------------------+
                        |      Feedback / Loop Up      |
                        |  (Results → Application)     |
                        +------------------------------+

```
## 모듈 구성 요약

### 응용 서비스 계층 모듈 (Application)

| 항목       | 내용 |
|------------|------|
| **책임**   | - 입력 분기 처리 (RouterChain)<br>- 적절한 프롬프트 구성 (MultiPromptChain)<br>- 컨텍스트 검색 및 LLM 호출 파이프라인 조율 |
| **주요 기능** | - 감정/캐릭터 기반 체인 라우팅<br>- 프롬프트 템플릿 선택 및 인젝션<br>- 임베딩 생성 → 벡터 DB 검색 → 컨텍스트 활용<br>- 생성 결과 후처리 및 반환 |
| **분리 이유** | - AI 체인 로직과 FastAPI API 처리를 집중 관리<br>- LLM/임베딩 모델과 직접적인 결합을 분리하여 테스트 유연성 확보 |

---

### 모델 서빙 모듈 (Model Serving)

| 항목       | 내용 |
|------------|------|
| **책임**   | - LLM 및 임베딩 모델 서빙<br>- 실시간 추론 요청 처리 |
| **주요 기능** | - KoLLaMA2, GPT 계열 모델 추론<br>- KoSimCSE 등 임베딩 모델 사용<br>- GGUF / LoRA 기반 추론 처리<br>- 추론 결과 정제 및 포맷 반환 |
| **분리 이유** | - GPU 메모리 및 계산 자원 집중 사용 영역<br>- 모델 교체 및 버전 관리 용이<br>- FastAPI 모듈과 독립 실행 가능 (예: llama-cpp-python 서브 프로세스) |

---

### 데이터 계층 모듈 (Data Store)

| 항목       | 내용 |
|------------|------|
| **책임**   | - 사용자 입력/결과/피드백 저장<br>- 벡터 DB를 통한 유사 문맥 검색 지원 |
| **주요 기능** | - Chroma (or FAISS): `human_text`, `cat_text`, `emotion`, `animal` 기반 벡터 검색<br>- 메타데이터 기반 문맥 필터링 지원 |
| **분리 이유** | - 저장소 역할과 검색 인덱스 구조를 분리함으로써 관리 효율성 증가<br>- 검색 최적화와 서비스 로직을 독립적으로 개선 가능 |

---

### 모델 최적화 모듈 (Model Optimization)

| 항목       | 내용 |
|------------|------|
| **책임**   | - 모델 압축 및 성능 향상<br>- 로깅 및 실험 추적 |
| **주요 기능** | - 4-bit/8-bit 양자화 (GPTQ, GGUF)<br>- LoRA 기반 파인튜닝 관리<br>- Inference 로깅 (latency, memory)<br>- 모델 버전별 성능 비교/배포 파이프라인 연동 |
| **분리 이유** | - 실험 기반 작업과 프로덕션 환경 분리<br>- 서빙 성능 개선을 위한 독립적 테스트 및 배포 필요성 |

## 서비스 측면에서의 모듈 구조화 예시
```
ai_server/
├── main.py                     # FastAPI 앱 엔트리포인트
│
├── routers/                    # API 라우터 계층
│   ├── post_router.py          # /generate/post
│   ├── comment_router.py       # /generate/comment
│   ├── chat_router.py          # /generate/chat
│   ├── match_router.py         # /match/cat
│   └── system_router.py        # /health, /models
│
├── services/                   # 응용 서비스 계층 (로직 흐름 조합)
│   ├── post_service.py         # 포스팅 문맥+감정 변환
│   ├── comment_service.py      # 댓글 말투 변환
│   ├── chat_service.py         # 실시간 채팅 말투 변환
│   ├── face_match_service.py   # 얼굴 기반 고양이 얼굴 추천
│   └── embed_service.py        # RAG 문서 임베딩 처리
│
├── domain/                     # 도메인 로직 계층 (기능 핵심 처리)
│   ├── prompt_builder.py       # 감정/캐릭터 프롬프트 구성기
│   ├── tone_converter.py       # 말투 변환 로직
│   ├── text_formatter.py       # 고양이 말투 스타일 포맷터
│   ├── image_preprocessor.py   # 얼굴 이미지 디코더, 전처리
│   ├── face_embedder.py        # 얼굴 임베딩 추출 (torch/onnx)
│   └── face_matcher.py         # 벡터 DB 검색 및 top-k 추천
│
├── models/                     # 모델 서빙 계층 (LLM, 임베딩, 추론 모듈)
│   ├── base_llm.py             # 공통 LLM 인터페이스
│   ├── openai_llm.py           # OpenAI GPT 계열
│   ├── local_llm.py            # KoLLaMA2, LLaMA3 등
│   ├── light_llm.py            # 경량화 모델 (댓글/채팅용)
│   ├── embed_model.py          # 문서 임베딩 모델
│   └── face_embedding_model.py # 얼굴 임베딩 모델
│
├── infra/                      # 외부 의존성 (DB, 저장소 등)
│   ├── vector_db.py            # FAISS 벡터 DB 핸들러
│   ├── prompt_store.py         # 프롬프트 템플릿 로딩기
│   └── image_store.py          # 고양이 이미지 ID → URL 매핑
│
├── prompts/                    # 프롬프트 템플릿 저장소
│   ├── post_template.json
│   ├── comment_template.json
│   └── chat_template.json
│
├── schemas/                    # Pydantic 요청/응답 스키마 정의
│   ├── request.py
│   └── response.py
│
└── config/                     # 설정 파일 및 모델 경로
    └── settings.py
```
## 모듈화의 기대 효과 및 장점

| 항목                  | 설명 |
|-----------------------|------|
| **1. 개발 효율성 향상** | - 각 모듈을 병렬로 개발 가능<br>- 테스트, 디버깅 범위 명확 |
| **2. 유지보수 용이**    | - 기능별 수정이 독립적<br>- 장애 대응 범위 축소 |
| **3. 확장성 확보**      | - 감정, 말투, 종 추가 등 기능 확장에 유리 |
| **4. 재사용성 증가**    | - 공통 말투 변환 로직의 유연한 재활용 가능 |
| **5. 팀 협업 최적화**   | - 프론트/백엔드/AI/클라우드 등 역할 분리<br>- 코드 충돌 최소화, 소통 간결 |

