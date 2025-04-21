# RAG 유사도 검색 방식의 타당성


## 목적

사용자 입력 (ex. 인간의 포스팅) → 다음과 같은 절차로 처리:

1. 감정/주제/톤에 따라 적절한 체인으로 **라우팅**
2. 관련 문맥 예시(context)를 **벡터 DB에서 검색** (RAG)
3. 설계된 프롬프트 + context → **LLM 응답 생성**

---

## RAG 구성 방식 비교

| 구성 방식 | 설명 | 장점 | 단점 |
|-----------|------|------|------|
| **[1] Simple RAG (StuffDocumentsChain)** ☑️ | 벡터 DB에서 Top-k 예시를 바로 프롬프트에 삽입 | - 구조 단순<br>- 빠른 구현 | - 컨텍스트 길이 초과 위험<br>- 덜 중요한 문서 포함 가능성 |
| **[2] RAG + Filtering (Score/Tag 기반 재정렬)** ✅ | Top-k 유사도 결과를 감정/주제 태그 기준으로 재선택 | - 더 정밀한 문맥 제공<br>- 의미 없는 반복 방지 | - vector DB에 메타데이터 구조 필요 |
| **[3] Condense + RAG (문맥 요약 후 사용)** | 검색된 예시들을 요약/압축하여 프롬프트에 삽입 | - token 절약<br>- 정보 밀도 증가 | - 처리 비용 증가<br>- 요약에 따른 왜곡 가능성 |

---

## 방식 흐름

```text
인간 포스팅
   ↓
문장 임베딩 생성
   ↓
벡터 DB 검색
   ↓
유사한 포스팅 + 고양이 말투 변환 예시 추출
   ↓
프롬프트에 삽입 (context)
   ↓
LLM 응답 생성
```

# 한국어 특화 임베딩 모델 성능 비교

---

## 비교 대상 모델

| 모델명         | 모델 경로                                  |
|----------------|---------------------------------------------|
| **KoE5**        | [nlpai-lab/KoE5](https://huggingface.co/nlpai-lab/KoE5) |
| **KLUE-RoBERTa**| [klue/roberta-base](https://huggingface.co/klue/roberta-base) |
| **KLUE-BERT**   | [klue/bert-base](https://huggingface.co/klue/bert-base) |
| **KoSimCSE-roberta**✅   | [BM-K/KoSimCSE-roberta](https://huggingface.co/BM-K/KoSimCSE-roberta) |

---

## 모델 용량 및 파라미터 수

| 모델명         | 총 파라미터 수     | 예상 모델 용량 (MB) |
|----------------|--------------------|---------------------|
| KoE5           | 559,890,432        | 2135.81             |
| KLUE-RoBERTa   | 110,618,112        | 421.97              |
| KLUE-BERT      | 110,617,344        | 421.97              |
| KoSimCSE-roberta    | 110,618,112        | 421.97              |

---

## 임베딩 처리 속도

> 입력 문장 6개 기준

| 모델명         | 평균 임베딩 소요 시간 (초) |
|----------------|-----------------------------|
| KoE5           | 0.8211                      |
| KLUE-RoBERTa   | 0.0705                      |
| KLUE-BERT      | 0.0198                      |
| KoSimCSE-roberta    | 0.0200                 |

---

## STS 정확도 (Pearson Correlation)

> KorSTS 벤치마크 기반 (100 샘플)

| 모델명         | Pearson Correlation |
|----------------|----------------------|
| KoE5           | 0.9053               |
| KLUE-RoBERTa   | 0.5713               |
| KLUE-BERT      | 0.5612               |
| KoSimCSE-roberta    | 0.9136              |

---

## 모델 로딩 시간

| 모델명         | 로딩 시간 (초) |
|----------------|----------------|
| KoE5           | 2.63           |
| KLUE-RoBERTa   | 0.42           |
| KLUE-BERT      | 0.41           |
| KoSimCSE-roberta    | 0.47          |


---



### 선택 이유

현재 서비스에서 실시간 유사 문장 검색 및 감정 기반 포스팅 문맥 구성 등 **임베딩 속도와 정확도를 모두 고려해야 하는 상황**에서,  
`BM-K/KoSimCSE-roberta`는 다음과 같은 이유로 채택되었습니다:

- KoE5보다 **정확도가 더 높음**
- 5배 이상 **빠른 임베딩 처리 시간**
- **경량화 모델**이라 배포, 운영 측면에서 매우 유리

---

*테스트 환경: Google Colab + PyTorch (CUDA), Sentence 수 6개 기준*

