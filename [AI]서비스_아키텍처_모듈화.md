담당자 : sophie
# 🐾 서비스 아키텍처 모듈화

## 모듈화의 기대 효과 및 장점

| 항목                  | 설명 |
|-----------------------|------|
| 1. 개발 효율성 향상 | - 프론트/메인 BE는 사용자 요청에 빠르게 응답하고, AI 모듈은 비동기적·배치 중심으로 동작하는 구조가 실제 사용 시나리오에 부합<br>- API 경계가 명확해, 각 모듈에 대한 **독립 테스트 및 단위 테스트** 설계가 용이<br>- 변경사항이 한 모듈에 국한되어 전체 영향도 낮음 |
| 2. 유지보수 용이    | - 서비스 운영 중 특정 기능에 오류 발생 시, 해당 모듈만 롤백하거나 패치 가능<br>- 에러 범위가 좁아 **디버깅 속도 향상 및 안정적 운영 유지** 가능<br>- 기능 추가/삭제 시 전체 구조 수정 없이 **모듈 교체 또는 확장만으로 대응 가능** |
| 3. 확장성 확보      | - 감정, 말투, 종 등 요소별로 기능 단위가 분리되어 있어 **신규 캐릭터 추가 또는 기능 확장 시 부담 적음**<br>- 각 기능이 API 기반으로 동작하므로, 외부 서비스와 연동하거나 서드파티 기능으로 대체도 쉬움 |
| 4. 재사용성 증가    | - 공통 말투 변환, 프롬프트 선택, 응답 처리 등은 **서비스 전체에서 공유 가능한 유틸화된 구조로 구현 가능**<br>- 향후 AI 모델이나 로직 변경, 또는 추가 기능 요청이 발생할 가능성이 높은 서비스 특성상 **낮은 결합도, 높은 응집도**의 모듈화 설계가 유리 |
| 5. 협업 최적화   | - 프론트/백엔드/AI/클라우드 팀이 **자신의 책임 영역(API 레벨까지)만 집중하여 작업** 가능<br>- API 계약 기반으로 협업하며, 병렬 작업 시 **코드 충돌 최소화 + 의사소통 구조 간결화** |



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

#### 아키텍처
**MVP**

<img width="736" alt="image" src="https://github.com/user-attachments/assets/3ee53d43-d0de-460a-b735-a83fcd8d4291" />

**ver.2~최종**

<img width="630" alt="image" src="https://github.com/user-attachments/assets/a1c86142-ed76-4562-a6b5-50fccabc916e" />

---

### 🐾 모듈2. 댓글
```
[동물, 댓글(input)] → [LLM모델 호출] → [고양이 말투 댓글(output)]
```

| 항목          | 내용 |
|---------------|------|
| **책임**       | 사용자 댓글을 고양이 말투로 변환 |
| **주요 기능**   | - 짧은 댓글 입력 대응<br>- 맥락 반영 간결한 응답 생성<br>- 말투 중심 변환 수행 |
| **분리 이유**   | - 말투만 바꾸는 단순 기능<br>- 빠른 처리와 호출 빈도 고려<br>- 경량 모델 사용, 실시간성 확보 |

#### 아키텍처
<img width="630" alt="image" src="https://github.com/user-attachments/assets/d28c81f2-82e5-4585-a61b-329a19112074" />

---

### 🐾 모듈3. 채팅
```
[동물, 채팅(input)] → [LLM모델 호출] → [고양이 말투 채팅(output)]
```

| 항목          | 내용 |
|---------------|------|
| **책임**       | 실시간 채팅 메시지를 고양이 말투로 변환 |
| **주요 기능**   | - 실시간 채팅 수신<br>- 선택 동물 말투 스타일링<br>- 최소 처리로 응답 제공 |
| **분리 이유**   | - 실시간 스트림 특화<br>- 초경량 모델 기반<br>- 포스팅보다 높은 실시간성, 댓글에는 없는 동물선택 |

#### 아키텍처
<img width="729" alt="image" src="https://github.com/user-attachments/assets/4c581956-1794-473a-9afb-fcad3061aeda" />


---

### 🐾 모듈4. 프로필 추천
```
[사용자 얼굴 이미지(input)] → [고양이 이미지 유사도 분석] → [닮은 고양이 3장(output)]
```

| 항목            | 설명 |
|-----------------|------|
| **책임** | 사용자의 얼굴 이미지를 분석하여, 가장 닮은 고양이 이미지 3장을 추천하는 기능을 담당 |
| **주요 기능**     | - 사용자 얼굴 이미지 입력 및 전처리<br>- 얼굴 특징 벡터 추출<br>- 사전 등록된 고양이 이미지들과 유사도 계산<br>- 유사도 상위 3개의 고양이 이미지 선택 및 반환 |
| **모듈 분리 이유** | - NLP 기반 LLM과 달리 컴퓨터 비전 기반 처리이므로 기술 스택이 다름<br>- 향후 다양한 동물 종, 기능(아바타 생성 등)으로 확장이 쉬움<br>- 이미지 분석 특성상 비동기 처리 및 자원 분산 필요<br>- 별도 모듈로 운영하여 성능 최적화 가능 |
#### 아키텍처
<img width="1366" alt="image" src="https://github.com/user-attachments/assets/9ab088a4-6c1a-4d10-aaac-ac0cb80e427e" />

---
## 서비스 측면에서의 모듈 구조화 예시
```
ai_server/
├── main.py                     # FastAPI 앱 엔트리포인트

├── routers/
│   ├── post_router.py          # /generate/post
│   ├── comment_router.py       # /generate/comment
│   ├── chat_router.py          # /generate/chat
│   └── system_router.py        # /health, /models

├── services/
│   ├── post_service.py         # 포스팅 문맥+감정 변환
│   ├── comment_service.py      # 댓글 말투 변환
│   ├── chat_service.py         # 실시간 채팅 말투 변환

├── domain/
│   ├── prompt_registry.py             # 동물+감정 조합에 따른 프롬프트 예시 사전
│   ├── prompt_builder.py              # 위 레지스트리 기반으로 system/user prompt 구성
│   ├── tone_converter.py              # 감정 상태에 따른 텍스트 톤 조정
│   └── animal_speech_styler.py        # 동물 고유 말투로 변환하는 로직

├── models/
│   ├── base_llm.py             # 공통 LLM 인터페이스
│   ├── gemini_llm.py           # Google Gemini 계열
│   ├── local_llm.py            # KoLLaMA2 7B
│   ├── text_embedding_model.py          # 문서 임베딩 모델
│   └── image_embedding_model.py          # 이미지 임베딩 모델

├── infra/
│   ├── vector_db.py            # Chroma 벡터 DB 핸들러
│   └── prompt_store.py         # 프롬프트 템플릿 로딩기

├── prompts/
│   ├── post_template.json
│   ├── comment_template.json
│   └── chat_template.json

├── schemas/
│   ├── request.py
│   └── response.py

└── config/
    └── settings.py

```
