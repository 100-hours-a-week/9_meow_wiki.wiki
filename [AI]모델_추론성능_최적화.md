작성자 : Haebo.seo(서재석)

## 개요 
이 문서는 한국어 자연어 처리를 위한 최적의 텍스트 생성 모델을 선정하고 최적화하는 계획을 담고 있습니다. 여러 모델 중 한국어에 최적화된 KoLlama2-7b를 선택했으며, 이 모델을 효율적으로 운영하기 위해 병렬 처리, 모델 양자화, GPU 가속 등의 최적화 기법을 적용할 예정입니다. 또한 하드웨어 리소스 제약을 고려해 QLoRA라는 파인튜닝 방식을 채택하여 메모리 사용량을 줄이면서도 효과적인 학습이 가능하도록 했습니다. 이를 통해 한국어 텍스트 처리에 특화된 모델을 더 빠르고 효율적으로 구현하는 것이 이 계획의 핵심입니다. 추가적으로 동일한 입력과 프롬프트로 성능을 비교해야 합니다. 

## 모델 비교 

| 모델명 | 모델 크기 | 특징 | 단점 |
| ---- | ------- | --- | --- |
| google/gemma-3-1b-it | 1.3B | - Transformer 디코더 기반 Text generation 모델 <br/> - 다양한 양자화 포맷(GGUF 등) 지원 <br/> - 대화 및 지시에 따른 응답 생성에 특화 | - 한국어에 특화되지 않음 |
| unsloth/Llama-3.2-3B-Instruct-GGUF | 3.21B | - GGUF 파일 제공 <br/> - 코랩 예제 코드 제공 | - 한국어에 특화되지 않음 | 
| ✅ psymon/KoLlama2-7b  | 7B | - Llama_2_7B 모델을 한국어에 최적화 한 모델 <br/> - Text generation 모델 | - QLoRA, LoRA, Full-Finetuning 등 개선필요 <br/> - gemma 2 모델을 기반으로 하였기에 gemma 3 모델 보다 성능 저조 | 
| gogamza/kobart-base-v2 | 124M | - korean wiki 등의 한국어 문장을 사용하여 BART(BERT+GPT) 모델을 학습 시킨 모델 <br/> - Text to Text Model <br/> - 여러 이모티콘도 모델에 학습됨 | - 다른 LLM 모델들에 비해 성능이 부진 <br/> - 요약용 생성 모델이라 텍스트가 짧으면 결과를 도출하지 않음 |

✅ psymon/KoLlama2-7b 선정 이유 : 문맥적인 의미를 모두 바꾸는 복잡한 말투 변환을 하기 위해 어느정도 사이즈가 있고, 여러가지 최적화 및 파인튜닝을 하기에 좋은 모델로 선정. 

## LLM/모델 추론 환경 최적화 기법 정리

### 최적화 기법
| 최적화 기법 | 적용 범위 | 설명 | 기대 효과 |
|-----------------|-----------|------|------------|
| 프롬프트 캐싱 | LLM 프롬프트 기반 API | 동일 입력에 대해 이전 응답을 캐시하여 재사용 | 네트워크 호출 및 추론 시간 감소 |
| API 응답 캐싱 | API 서버/클라이언트 | 응답 결과를 저장하여 중복 요청 방지 | API 호출 횟수 및 비용 절감 |
| ✅ 병렬 처리  | FastAPI, 서버 인프라, LLM inference | 여러 요청 또는 inference를 동시에 처리 | 처리량 증가, 평균 응답 시간 감소 |
| ✅ multi-prompting 최적화 | LangChain, 텍스트 변환 LLM | 복잡한 프롬프트 체계를 단순화 | 프롬프트 연산량 및 지연시간 감소 |
| ✅ 모델 양자화 (Quantization)  | 모델 추론 엔진 (ex. llama.cpp, ONNX, TensorRT 등) | 모델의 파라미터 precision을 32bit→8bit/4bit로 줄임 | 메모리 사용량 감소, 추론 속도 향상 |
| ☑️ 배치 처리 (Batching)  | 모델 서버, inference 엔진 | 여러 입력을 하나의 배치로 묶어 동시에 처리 | 처리 효율 및 GPU/CPU 활용도 향상 |
| ✅ GPU 가속  | 로컬/클라우드 인프라 | 연산 집약적인 작업을 GPU에서 실행 | 추론 속도 대폭 향상 |
| ☑️ 적절한 인스턴스 선택  | AWS, GCP, Azure 등 클라우드 | 워크로드에 맞는 인스턴스 유형(c6g, a10g 등) 사용 | 비용 대비 성능 최적화 |
| lazy loading 및 모델 압축 | 모델 초기화 및 메모리 관리 | 사용 시점에만 모델을 로드하거나 모델 크기를 줄임 | 초기 로딩 지연 감소, 리소스 사용량 감소 |
| 로컬 최적화 라이브러리 사용 | llama.cpp, ggml, kobart 등 | 연산 최적화가 적용된 라이브러리 활용 | CPU 기반 환경에서 성능 향상 |
| request queue 및 rate limit 설정 | API 게이트웨이, 서버 설계 | 과도한 요청 방지 및 부하 분산 | 서버 안정성 및 예측 가능한 처리 가능 |
| ☑️ 로깅 최소화 및 비동기 처리  | 서버 애플리케이션 | I/O 병목 방지를 위해 비동기 방식으로 로그 처리 | 응답 지연 최소화 |

✅ 선정 이유 : 가능한 GPU의 성능 및 효율성을 극대화 하는 방향으로, 모델 양자화 및 구조 최적화를 가능하게 하는 방법들로 선택.

### 파인튜닝 방식
| 파인튜닝 방식 | 적용 범위 | 설명 | 기대 효과 |
|---------------|-----------|--------|-------------|
| **Full Fine-Tuning** | 전체 모델 학습 | 모든 파라미터를 새 데이터에 맞게 재학습 | 최대 성능 향상, 높은 비용 |
| **LoRA (Low-Rank Adaptation)** | 경량 파인튜닝 | 파라미터 일부만 low-rank 행렬로 분해하여 학습 | 적은 리소스로 준수한 성능 |
| ✅ **QLoRA** | 메모리 최적화 + LoRA | 4-bit 양자화 모델에 LoRA를 결합하여 학습 | GPU 메모리 절감 + 빠른 학습 |
| **PEFT (Parameter-Efficient Fine-Tuning)**  | HuggingFace 기반 | LoRA, Prompt Tuning 등 전체 포함 개념 | 다양한 경량 파인튜닝 기법의 집합 |

✅ QLoRA 선정 이유 : 사용할 7B 모델은 VRAM 48GB 이상 필요하여 양자화롸 함께 LoRA로 파라미터 업데이트 진행이 적합하다 판단

## 모델을 불러오는 방법 정리 

### Transformer 라이브러리 사용
- 장점 : 허깅페이스 기반 간편한 설치와 사용, 다양한 모델 지원
- 단점 : 높은 메모리 사용, 초기 로딩 시간 오래걸림, 최적화가 제한됨(제한된 양자화)
```
# pip install transformers torch

from transformers import AutoModelForCausalLM, AutoTokenizer
import torch
```

### GGUF 파일 로컬 사용
- 장점 : 인터넷 연결 없이 사용, 하드웨어 최적화(다양한 수준의 양자화), 메모리 효율성 높음(CPU 또는 저사양 GPU 환경에 적합), llama.cpp등 경량화된 추론엔진에서 작동가능
- 단점 : 직접 다운로드 필요, 호환성 문제, 저장공간 많이 필요

```
# pip install llama-cpp-python

from llama_cpp import Llama
model_path = "./models/llama-2-7b-chat.Q4_K_M.gguf"
```


## 참고자료
### gogamza/kobart-base-v2 모델 구조 
```
BartForConditionalGeneration(
  (model): BartModel(
    (shared): BartScaledWordEmbedding(30000, 768, padding_idx=3)
    (encoder): BartEncoder(
      (embed_tokens): BartScaledWordEmbedding(30000, 768, padding_idx=3)
      (embed_positions): BartLearnedPositionalEmbedding(1028, 768)
      (layers): ModuleList(
        (0-5): 6 x BartEncoderLayer(
          (self_attn): BartSdpaAttention(
            (k_proj): Linear(in_features=768, out_features=768, bias=True)
            (v_proj): Linear(in_features=768, out_features=768, bias=True)
            (q_proj): Linear(in_features=768, out_features=768, bias=True)
            (out_proj): Linear(in_features=768, out_features=768, bias=True)
          )
          (self_attn_layer_norm): LayerNorm((768,), eps=1e-05, elementwise_affine=True)
          (activation_fn): GELUActivation()
          (fc1): Linear(in_features=768, out_features=3072, bias=True)
          (fc2): Linear(in_features=3072, out_features=768, bias=True)
          (final_layer_norm): LayerNorm((768,), eps=1e-05, elementwise_affine=True)
        )
      )
      (layernorm_embedding): LayerNorm((768,), eps=1e-05, elementwise_affine=True)
    )
    (decoder): BartDecoder(
      (embed_tokens): BartScaledWordEmbedding(30000, 768, padding_idx=3)
      (embed_positions): BartLearnedPositionalEmbedding(1028, 768)
      (layers): ModuleList(
        (0-5): 6 x BartDecoderLayer(
          (self_attn): BartSdpaAttention(
            (k_proj): Linear(in_features=768, out_features=768, bias=True)
            (v_proj): Linear(in_features=768, out_features=768, bias=True)
            (q_proj): Linear(in_features=768, out_features=768, bias=True)
            (out_proj): Linear(in_features=768, out_features=768, bias=True)
          )
          (activation_fn): GELUActivation()
          (self_attn_layer_norm): LayerNorm((768,), eps=1e-05, elementwise_affine=True)
          (encoder_attn): BartSdpaAttention(
            (k_proj): Linear(in_features=768, out_features=768, bias=True)
            (v_proj): Linear(in_features=768, out_features=768, bias=True)
            (q_proj): Linear(in_features=768, out_features=768, bias=True)
            (out_proj): Linear(in_features=768, out_features=768, bias=True)
          )
          (encoder_attn_layer_norm): LayerNorm((768,), eps=1e-05, elementwise_affine=True)
          (fc1): Linear(in_features=768, out_features=3072, bias=True)
          (fc2): Linear(in_features=3072, out_features=768, bias=True)
          (final_layer_norm): LayerNorm((768,), eps=1e-05, elementwise_affine=True)
        )
      )
      (layernorm_embedding): LayerNorm((768,), eps=1e-05, elementwise_affine=True)
    )
  )
  (lm_head): Linear(in_features=768, out_features=30000, bias=False)
)
```

### psymon/KoLlama2-7b 모델 구조 
```
LlamaForCausalLM(
  (model): LlamaModel(
    (embed_tokens): Embedding(32000, 4096, padding_idx=0)
    (layers): ModuleList(
      (0-31): 32 x LlamaDecoderLayer(
        (self_attn): LlamaAttention(
          (q_proj): Linear(in_features=4096, out_features=4096, bias=False)
          (k_proj): Linear(in_features=4096, out_features=4096, bias=False)
          (v_proj): Linear(in_features=4096, out_features=4096, bias=False)
          (o_proj): Linear(in_features=4096, out_features=4096, bias=False)
        )
        (mlp): LlamaMLP(
          (gate_proj): Linear(in_features=4096, out_features=11008, bias=False)
          (up_proj): Linear(in_features=4096, out_features=11008, bias=False)
          (down_proj): Linear(in_features=11008, out_features=4096, bias=False)
          (act_fn): SiLU()
        )
        (input_layernorm): LlamaRMSNorm((4096,), eps=1e-06)
        (post_attention_layernorm): LlamaRMSNorm((4096,), eps=1e-06)
      )
    )
    (norm): LlamaRMSNorm((4096,), eps=1e-06)
    (rotary_emb): LlamaRotaryEmbedding()
  )
  (lm_head): Linear(in_features=4096, out_features=32000, bias=False)
)
```


# 한국어 특화 임베딩 모델 성능 비교

---

## 비교 대상 모델

| 모델명         | 모델 경로                                  |
|----------------|---------------------------------------------|
| **KoE5**        | [nlpai-lab/KoE5](https://huggingface.co/nlpai-lab/KoE5) |
| **KLUE-RoBERTa**| [klue/roberta-base](https://huggingface.co/klue/roberta-base) |
| **KLUE-BERT**   | [klue/bert-base](https://huggingface.co/klue/bert-base) |

---

## 모델 용량 및 파라미터 수

| 모델명         | 총 파라미터 수     | 예상 모델 용량 (MB) |
|----------------|--------------------|---------------------|
| KoE5           | 559,890,432        | 2135.81             |
| KLUE-RoBERTa   | 110,618,112        | 421.97              |
| KLUE-BERT      | 110,617,344        | 421.97              |

---

## 임베딩 처리 속도

> 입력 문장 6개 기준

| 모델명         | 평균 임베딩 소요 시간 (초) |
|----------------|-----------------------------|
| KoE5           | 0.8211                      |
| KLUE-RoBERTa   | 0.0705                      |
| KLUE-BERT      | 0.0198                      |

---

## STS 정확도 (Pearson Correlation)

> KorSTS 벤치마크 기반 (100 샘플)

| 모델명         | Pearson Correlation |
|----------------|----------------------|
| KoE5           | 0.9053               |
| KLUE-RoBERTa   | 0.5713               |
| KLUE-BERT      | 0.5612               |

---

## 모델 로딩 시간

| 모델명         | 로딩 시간 (초) |
|----------------|----------------|
| KoE5           | 2.63           |
| KLUE-RoBERTa   | 0.42           |
| KLUE-BERT      | 0.41           |


---

## GPU 메모리 사용량 (추론 시)

> 단일 배치, 평균 사용량 기준 (CUDA 기준)

| 모델명         | GPU 메모리 사용량 (MB) |
|----------------|-------------------------|
| KoE5           | 0.0                     |
| KLUE-RoBERTa   | 0.0                     |
| KLUE-BERT      | 0.0                     |

> 실제 사용 GPU에 따라 값은 다를 수 있으며, 매우 적은 배치로 실험된 수치.

---

## 요약

- **KoE5**는 가장 높은 정확도와 큰 모델 크기 및 느린 속도를 보입니다.
- **KLUE-RoBERTa**, **KLUE-BERT**는 가볍고 빠르며, 정확도는 KoE5에 비해 낮지만 추론 속도가 빠릅니다.
- **사용 목적**에 따라 선택이 달라질 수 있습니다:
  - **정확도 우선**: KoE5
  - **속도 우선, 실시간 임베딩**: KLUE-BERT 또는 KLUE-RoBERTa

---

*테스트 환경: Google Colab + PyTorch (CUDA), Sentence 수 6개 기준*

