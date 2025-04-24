```
- LangChain이나 유사 프레임워크를 활용하여 설계한 AI 추론 흐름도 (체인의 각 단계와 작동 방식 설명).
- 체인 내에서 사용된 도구나 외부 리소스(예: 위키백과 검색, 계산기 API 등)가 있다면 무엇을 어떻게 활용했는지 명시.
- 실제 구현한 코드의 일부 (프롬프트 구성 또는 LangChain 체인 정의 부분 등) 또는 의사코드.
- 서비스를 위해 멀티스텝 체인을 도입한 경우, 그에 따른 장점 (예: 답변 정확도 향상, 복잡한 작업 자동화 등)과 서비스 기능과의 연관성에 대한 설명.
- 체인을 도입하지 않기로 한 경우, 현재 단일 단계 모델 호출로도 서비스 요구를 충족할 수 있는 근거와, 향후 필요 시 어떻게 확장할 수 있을지에 대한 언급.
```

# LangChain 기반 멀티스텝 AI 설계 검토서

## 1. 서비스 요약

- 감정과 문맥을 반영한 문체 변환
- 실시간 채팅 톤 변환
- 캐릭터 기반 프롬프트 분기
- RAG(Vector DB) 기반 문맥 검색

---

## 2. 기능별 체인 구조

### 2.1 포스팅 변환 (Post)

**설명**: 감정(emotion) 및 동물 타입(post_type)에 따라 문맥 생성 및 말투 변환

**처리 흐름**: [User Input] → [EmbeddingRetriever] → [Chroma Search] → [PromptTemplate] → [StuffDocumentsChain] → [LLMChain] → [Response]


**LangChain 구성요소**:
- `EmbeddingRetriever`: `text`를 임베딩 모델에 넣어 벡터(embedding) 생성
- `VectorStoreRetriever`: Chroma DB에서 가장 유사한 예시 문서 Top-k 검색 (감정/동물 정보로 필터링)
- `PromptTemplate` (감정/동물 분기): 상황에 맞는 프롬프트 템플릿 선택 후, 검색된 context와 함께 LLM 입력으로 구성
- `StuffDocumentsChain(기본 RAG 구조)`: 검색된 예시 문서를 단순하게 프롬프트에 붙이는 방식으로 LLM 호출 준비
- `LLMChain`:  LLM (예: gemma 또는 GPT-4) 호출하여 결과 생성


### 2.2 댓글 변환 (Comment)

**설명**: 짧은 댓글을 고양이/강아지 스타일로 간단히 변환

**처리 흐름**: 입력 텍스트 → PromptTemplate → LLM 응답

**LangChain 구성요소**:
- 단일 `PromptTemplate`: 고정된 프롬프트 템플릿. 입력된 text와 animal에 따라 스타일 변환용 문장 구성
- `LLMChain`: 간단한 문체 변환을 위한 경량 모델 호출(LLM 양자화 모델)



> 벡터 검색(RAG) 불필요, 속도 최적화 중심


### 2.3 실시간 채팅 변환 (Live Chat)

**설명**: 실시간 입력 텍스트를 사용자 선택 캐릭터에 따라 변환

**처리 흐름**: 입력 (text + animal) → 동물 기반 PromptTemplate 선택 → LLM 응답

**LangChain 구성요소**:
- `MultiPromptChain`: 사용자의 선택한 동물 타입에 따라 금붕어용, 까마귀용 등 다른 PromptTemplate 분기 처리
- `LLMChain`: 각 분기에서의 프롬프트로 LLM 호출. 실시간성이 중요하므로 속도 중심 LLM 사용



> 비동기 WebSocket 또는 Redis 기반 처리와 호환성 좋음


---

## 3. FastAPI 라우팅 구조

```
POST /generate/post → PostChain
POST /generate/comment → CommentChain 
POST /generate/chat → ChatChain
```


> 각 체인은 FastAPI가 task별 endpoint로 라우팅을 하고 있으며, 내부적으로 LangChain 체인을 호출합니다.

---

## 4. 멀티스텝 체인 예시 (포스팅 변환)

```python
rom langchain.chains import StuffDocumentsChain, LLMChain
from langchain.prompts import PromptTemplate
from langchain.vectorstores import Chroma
from langchain.embeddings import HuggingFaceEmbeddings
from langchain.llms import OpenAI  # 또는 KoLLaMA wrapper

# 임베딩 모델 및 벡터 DB 설정
embedding_model = HuggingFaceEmbeddings(model_name="BM-K/KoSimCSE-roberta")
vector_store = Chroma(collection_name="post_contexts", embedding_function=embedding_model)

# 프롬프트 템플릿 구성 (감정, 동물 포함)
prompt = PromptTemplate(
    input_variables=["emotion", "animal", "user_input", "context"],
    template="""
사용자 감정: {emotion}
동물 스타일: {animal}
참고 문장들:
{context}
---
다음 문장을 {animal} 스타일로 변환해줘:
"{user_input}"
"""
)

# 체인 구성
retriever = vector_store.as_retriever(search_kwargs={"k": 3})
post_chain = StuffDocumentsChain(
    llm_chain=LLMChain(llm=OpenAI(), prompt=prompt),
    retriever=retriever,
    document_variable_name="context"
)

```
---

## 5. 도입 판단 요약

| 기능             | 멀티스텝 필요성      | 외부 리소스 필요성         | LangChain 적합도 | 요약 설명                          |
|------------------|------------------------|------------------------------|------------------|-------------------------------------|
| 포스팅 변환       | 있음 (RAG + 분기 처리) | 예시 문서 (Vector DB 기반)   | 매우 높음         | 문맥 기반 응답 생성을 위한 체계적 구조 |
| 댓글 변환         | 낮음                   | 불필요                        | 중간              | 단일 프롬프트로 간단 응답 처리 가능    |
| 실시간 채팅 변환  | 중간 (속도 우선)       | 불필요                        | 높음              | MultiPrompt 기반 빠른 캐릭터 응답    |

---

## 6. 결론

- **기능별 복잡도 대응력**: 단순한 Q&A 수준을 넘어, 문맥 주입(RAG), 감정/성격 기반 분기 등의 고도화된 기능을 체계적으로 구성 가능
- **FastAPI 기반 모듈 구조와의 높은 호환성**: 기능별 라우터에서 개별 체인 호출 → 체계적 API 설계 가능
- **기능별 독립성과 확장성 확보**: 캐릭터 추가, 프롬프트 변경 등 요구사항 변화에 유연하게 대응 가능
- **추론 비용 최적화 가능성**: 불필요한 LLM 호출 방지, 적절한 경량 모델 활용 구조 설계 가능
