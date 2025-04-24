```
- LangChain이나 유사 프레임워크를 활용하여 설계한 AI 추론 흐름도 (체인의 각 단계와 작동 방식 설명).
- 체인 내에서 사용된 도구나 외부 리소스(예: 위키백과 검색, 계산기 API 등)가 있다면 무엇을 어떻게 활용했는지 명시.
- 실제 구현한 코드의 일부 (프롬프트 구성 또는 LangChain 체인 정의 부분 등) 또는 의사코드.
- 서비스를 위해 멀티스텝 체인을 도입한 경우, 그에 따른 장점 (예: 답변 정확도 향상, 복잡한 작업 자동화 등)과 서비스 기능과의 연관성에 대한 설명.
- 체인을 도입하지 않기로 한 경우, 현재 단일 단계 모델 호출로도 서비스 요구를 충족할 수 있는 근거와, 향후 필요 시 어떻게 확장할 수 있을지에 대한 언급.
```

# LangChain 기반 멀티스텝 AI 설계 검토서

## 1. 목적

단일 질문-응답 기반의 LLM 호출만으로는 복잡한 기능을 구현하기에 한계가 존재합니다. 특히 본 서비스는 다음과 같은 복잡성을 포함하고 있습니다:

- 감정과 문맥을 반영한 문체 변환
- 실시간 채팅 톤 변환
- 캐릭터 기반 프롬프트 분기
- RAG(Vector DB) 기반 문맥 검색

LangChain은 위와 같은 복잡도를 체계적으로 처리하기 위한 체인 구조 및 외부 리소스 연동을 제공합니다.

---

## 2. 기능별 체인 구조

### 2.1 포스팅 변환 (Post)

**설명**: 감정(emotion) 및 동물 타입(post_type)에 따라 문맥 생성 및 말투 변환

**처리 흐름**: 사용자 요청 입력 → Embedding 생성 → Chroma DB에서 문맥 검색 → Prompt 구성 → LLM 응답 생성

**LangChain 구성요소**:
- `EmbeddingRetriever`
- `PromptTemplate` (감정/동물 분기)
- `StuffDocumentsChain(기본 RAG 구조)`
- `LLMChain`

---

### 2.2 댓글 변환 (Comment)

**설명**: 짧은 댓글을 고양이 스타일로 간단히 변환

**처리 흐름**:

입력 텍스트 → PromptTemplate → LLM 응답

---

**LangChain 구성요소**:
- 단일 `PromptTemplate`
- `LLMChain`

> 벡터 검색(RAG) 불필요, 속도 최적화 중심

---

### 2.3 실시간 채팅 변환 (Live Chat)

**설명**: 실시간 입력 텍스트를 사용자 선택 캐릭터에 따라 변환

**처리 흐름**:

입력 (text + animal) → 캐릭터 기반 PromptTemplate 선택 → LLM 응답

---

**LangChain 구성요소**:
- `MultiPromptChain`
- `LLMChain`

> 비동기 WebSocket 또는 Redis 기반 처리와 호환성 좋음



## 3. FastAPI 라우팅 구조

```
POST /generate/post → PostTransformerChain POST /generate/comment → CommentToneChain POST /generate/chat → ChatStyleChain
```


각 체인은 `FastAPI` 라우터에서 요청 분기 처리하며, 내부적으로 LangChain 체인을 호출합니다.

---

## 4. 멀티스텝 체인 예시 (포스팅 변환)

```python
from langchain.chains import RetrievalQA
from langchain.prompts import PromptTemplate
from langchain.vectorstores import Chroma

# 1. 문서 임베딩 및 벡터 DB 생성
docs = load_documents("post_contexts.md")
vectordb = Chroma.from_documents(docs, embedding_model)
retriever = vectordb.as_retriever(k=3)

# 2. 프롬프트 구성
template = PromptTemplate(
    input_variables=["input", "context"],
    template="동물 말투로 변환해주세요.\n입력: {input}\n문맥 예시: {context}"
)

# 3. QA 체인 구성
rag_chain = RetrievalQA.from_chain_type(
    llm=llm,
    chain_type="stuff",
    retriever=retriever,
    chain_type_kwargs={"prompt": template}
)
```

## 5. 도입 판단 요약

| 기능             | 멀티스텝 필요성      | 외부 리소스 필요성         | LangChain 적합도 | 요약 설명                          |
|------------------|------------------------|------------------------------|------------------|-------------------------------------|
| 포스팅 변환       | 있음 (RAG + 분기 처리) | 예시 문서 (Vector DB 기반)   | 매우 높음         | 문맥 기반 응답 생성을 위한 체계적 구조 |
| 댓글 변환         | 낮음                   | 불필요                        | 중간              | 단일 프롬프트로 간단 응답 처리 가능    |
| 실시간 채팅 변환  | 중간 (속도 우선)       | 불필요                        | 높음              | MultiPrompt 기반 빠른 캐릭터 응답    |

## 6. 결론

LangChain 기반 멀티스텝 처리 구조는 본 서비스 아키텍처와 다음과 같은 측면에서 높은 적합성을 보입니다:

- **기능별 복잡도 대응력**: 단순한 Q&A 수준을 넘어, 문맥 주입(RAG), 감정/성격 기반 분기 등의 고도화된 기능을 체계적으로 구성 가능
- **FastAPI 기반 모듈 구조와의 높은 호환성**: 기능별 라우터에서 개별 체인 호출 → 체계적 API 설계 가능
- **기능별 독립성과 확장성 확보**: 캐릭터 추가, 프롬프트 변경 등 요구사항 변화에 유연하게 대응 가능
- **추론 비용 최적화 가능성**: 불필요한 LLM 호출 방지, 적절한 경량 모델 활용 구조 설계 가능

결론적으로, LangChain 도입은 단일 호출 방식보다 **시스템의 응답 품질과 확장성, 유지보수성** 측면에서 유리하며, 특히 포스팅/채팅과 같이 다양한 스타일과 문맥 처리가 필요한 기능에 매우 적합합니다.

