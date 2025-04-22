작성자 : Haebo.seo(서재석)

# 🐈 Introduction 
이 문서는 한국어 자연어 처리를 위한 최적의 텍스트 생성 모델을 선정하고 최적화하는 계획을 담고 있습니다. 여러 모델 중 한국어에 최적화된 KoLlama2-7b를 선택했으며, 이 모델을 효율적으로 운영하기 위해 병렬 처리, 모델 양자화, GPU 가속 등의 최적화 기법을 적용할 예정입니다. 또한 하드웨어 리소스 제약을 고려해 QLoRA라는 파인튜닝 방식을 채택하여 메모리 사용량을 줄이면서도 효과적인 학습이 가능하도록 했습니다. 이를 통해 한국어 텍스트 처리에 특화된 모델을 더 빠르고 효율적으로 구현하는 것이 이 계획의 핵심입니다. 추가적으로 동일한 입력과 프롬프트로 성능을 비교해야 합니다. 

# 🐈 Model Selection 

## MVP LLM모델
실험용 입력 텍스트: 
```
user_text = "오늘 날씨 좋다. 밖에 나가고 싶다. 이번주가 벚꽃이 예쁘다던데...  "
selected_emotion = "까칠"
```

실행 결과 : 
```
4o-mini :  오늘 날씨 좋다니, 밖에 나가고 싶다냥. 이번주 벚꽃이 예쁘다고? 흠, 그냥 그런 걸로 보일지도 모른다옹. 😼
gemini-2.0-flash : 흥, 오늘 날씨 좋다는 건 나도 안다옹. 😼 그래서 뭐, 나가달라고 조르는 거냐옹? 😾 벚꽃? 그게 나랑 무슨 상관이냐옹! 벚꽃 보러 간다고 나 혼자 집에 놔두는 건 절대 반대다옹! 
```
|후보|특징|실행 시간 (s) |가격|
|--|--|--|--|
|gpt-4o-mini|- '그냥 그런 걸로 보일지도 모른다옹.'부분을 보면 맥락이 자연스럽지 못하다.<br> - 이모티콘의 쓰임은 적절하나 하나밖에 사용되지 않았다.<br> - '싶다냥', '모른다옹' 등 고양이 어말어미가 적절히 사용되었다.|1.962|$0.60 / 1M input tokens<br>$0.30 / 1M cached input tokens<br>$2.40 / 1M output tokens|
|gemini-2.0-flash ✅|- 감정에 알맞은 문맥 변환이 수행되었으며 내용이 자연스럽게 이어진다.<br> - 적절한 이모티콘이 2개 이상 알맞게 사용되었다.<br> - '안다옹', '거냐옹'등 고양이 말투가 잘 구현되었다.<br>|1.793|무료, 시간당 최대 1,000,000개 토큰의 스토리지|

✅ gemini-2.0-flash 선정 이유: 원본 맥락을 유지하면서 이모티콘과 고양이 말투의 활용이 적절하고, 실행 속도도 빠르다.


<br>

## 모델 비교 

| 모델명 | 모델 크기 | 특징 | 단점 |
| ---- | ------- | --- | --- |
| google/gemma-3-1b-it | 1.3B | - Transformer 디코더 기반 Text generation 모델 <br/> - 다양한 양자화 포맷(GGUF 등) 지원 <br/> - 대화 및 지시에 따른 응답 생성에 특화 | - 한국어에 특화되지 않음 |
| unsloth/Llama-3.2-3B-Instruct-GGUF | 3.21B | - GGUF 파일 제공 <br/> - 코랩 예제 코드 제공 | - 한국어에 특화되지 않음 | 
| psymon/KoLlama2-7b ✅ | 7B | - Llama_2_7B 모델을 한국어에 최적화 한 모델 <br/> - Text generation 모델 <br/> - 양자화를 고려했을 때 충분히 큰 파라미터 수 | - 파인튜닝을 통해 성능 개선 필요 <br/> - gemma3 기반 모델 보다 성능 저조 | 
| gogamza/kobart-base-v2 | 124M | - 한국어 문장을 사용하여 BART(BERT+GPT) 모델을 학습시킨 모델 <br/> - Text to Text Model <br/> - 여러 이모티콘도 모델에 학습됨 | - 다른 LLM 모델들에 비해 성능부진 <br/> - 짧은 텍스트에 대해 결과 도출 안함. |

✅ psymon/KoLlama2-7b 선정 이유 : 문맥적인 의미를 모두 바꾸는 복잡한 말투 변환을 하기 위해 어느정도 사이즈가 있고, 여러가지 최적화 및 파인튜닝을 하기에 좋은 모델로 선정. 

<br>

## LLM/모델 추론 환경 최적화 기법 정리

### 최적화 기법
| 최적화 기법 | 적용 범위 | 설명 | 기대 효과 |
|-----------------|-----------|------|------------|
| 프롬프트 캐싱 | LLM 프롬프트 기반 API | 동일 입력에 대해 이전 응답을 캐시하여 재사용 | 네트워크 호출 및 추론 시간 감소 |
| API 응답 캐싱 | API 서버/클라이언트 | 응답 결과를 저장하여 중복 요청 방지 | API 호출 횟수 및 비용 절감 |
| 병렬 처리 | FastAPI, 서버 인프라, LLM inference | 여러 요청 또는 inference를 동시에 처리 | 처리량 증가, 평균 응답 시간 감소 |
| multi-prompting 최적화 | LangChain, 텍스트 변환 LLM | 복잡한 프롬프트 체계를 단순화 | 프롬프트 연산량 및 지연시간 감소 |
| 모델 양자화 (Quantization) ✅| 모델 추론 엔진(ex.llama.cpp, ONNX) | 모델의 파라미터 precision을 32bit→8bit/4bit로 줄임 | 메모리 사용량 감소, 추론 속도 향상 |
| 배치 처리 (Batching)  | 모델 서버, inference 엔진 | 여러 입력을 하나의 배치로 묶어 동시에 처리 | 처리 효율 및 GPU/CPU 활용도 향상 |
| GPU 가속 ✅ | 로컬/클라우드 인프라 | 연산 집약적인 작업을 GPU에서 실행 | 추론 속도 대폭 향상 |
| 적절한 인스턴스 선택 ✅ | AWS, GCP, Azure 등 클라우드 | 워크로드에 맞는 인스턴스 유형(c6g, a10g 등) 사용 | 비용 대비 성능 최적화 |
| lazy loading 및 모델 압축 | 모델 초기화 및 메모리 관리 | 사용 시점에만 모델을 로드하거나 모델 크기를 줄임 | 초기 로딩 지연 감소, 리소스 사용량 감소 |
| 로컬 최적화 라이브러리 사용 ✅ | llama.cpp, ggml, kobart 등 | 연산 최적화가 적용된 라이브러리 활용 | CPU 기반 환경에서 성능 향상 |
| request-queue/rate-limit 설정 | API 게이트웨이, 서버 설계 | 과도한 요청 방지 및 부하 분산 | 서버 안정성 및 예측 가능한 처리 가능 |
| 로깅 최소화 및 비동기 처리  | 서버 애플리케이션 | I/O 병목 방지를 위해 비동기 방식으로 로그 처리 | 응답 지연 최소화 |

✅ 모델 양자화 : 거대한 모델에 양자화를 수행하여 부족한 리소스에서도 구동가능하게 하고 추론 속도를 올리기 위해 사용.<br/>
✅ GPU 가속 : 트랜스포머 구조 사전학습 모델의 추론 속도를 올리기 위해 GPU를 사용. <br/>
✅ 적절한 인스턴스 선택 : GPU 사용시 비용문제를 해결하기 위해 GPU 가속기가 포함된 인스턴스를 사용. <br/>
✅ 로컬 최적화 라이브러리 사용 : 모델을 클라우드 서버에 올려 사용하기 위해 적잘한 모델저장포멧을 사용.

<br>

### 파인튜닝 방식(Supervised Finetuning)
| 파인튜닝 방식 | 적용 범위 | 설명 | 기대 효과 |
|---------------|-----------|--------|-------------|
| **Full Fine-Tuning** | 전체 모델 학습 | 모든 파라미터를 새 데이터에 맞게 재학습 | 최대 성능 향상, 높은 비용 |
| **LoRA (Low-Rank Adaptation)** ✅ | 경량 파인튜닝 | 파라미터 일부만 low-rank 행렬로 분해하여 학습 | 적은 리소스로 준수한 성능 |
| **QLoRA** | 메모리 최적화 + LoRA | 4-bit 양자화 모델에 LoRA를 결합하여 학습 | GPU 메모리 절감 + 빠른 학습 |
| **PEFT (Parameter-Efficient Fine-Tuning)**  | HuggingFace 기반 | LoRA, Prompt Tuning 등 전체 포함 개념 | 다양한 경량 파인튜닝 기법의 집합 |

✅ LoRA 선정 이유 : 사용할 7B 모델은 VRAM 48GB 이상 필요하여 양자화와 함께 LoRA로 파라미터 업데이트 진행이 적합하다 판단

<br>

# 🐈 Model Test
## 모델을 불러오는 방법 정리 

### Transformer 라이브러리 사용
- 장점 : 허깅페이스 기반 간편한 설치와 사용, 다양한 모델 지원
- 단점 : 높은 메모리 사용, 초기 로딩 시간 오래걸림, 최적화가 제한됨(제한된 양자화)
```
# pip install transformers pytorch
from transformers import pipeline
pipe = pipeline("text-generation", model="psymon/KoLlama2-7b")

from transformers import AutoTokznizer, AutoModelForCausalLM
tokenizer = AutoTokenizer.from_pretrained("psymon/KoLlama2-7b")
model = AutoModelForCausalLM.from_pretrained("psymon/KoLlama2-7b")
```

### GGUF 파일 로컬 사용
- 장점 : 인터넷 연결 없이 사용, 하드웨어 최적화(다양한 수준의 양자화), 메모리 효율성 높음(CPU 또는 저사양 GPU 환경에 적합), llama.cpp등 경량화된 추론엔진에서 작동가능
- 단점 : 직접 다운로드 필요, 호환성 문제, 저장공간 많이 필요

```
# pip install huggingface_hub
from huggingface_hub import snapshot_download
import subprocess

snapshot_download(
    repo_id="psymon/KoLlama2-7b", ...  
subprocess.run([
    "python3", "llama.cpp/convert_hf_to_gguf.py", ... 
```

## 참고자료 
best_model : psymon/KoLlama2-7b
### 양자화 용량 비교 
| 모델 버전              | 파일 경로                                          | 파일 크기 (MB) |
|----------------------|--------------------------------------------------|-------------|
| Original (float32)   | KoLlama2-7b/KoLlama2-7b.gguf                     | 26.95GB     |
| Q4_0 Quantized       | KoLlama2-7b/quantized/KoLlama2-7b-q4_0.gguf      | 3.83GB      |
| Q4_1 Quantized       | KoLlama2-7b/quantized/KoLlama2-7b-q4_1.gguf      | 4.24GB      |
| Q5_0 Quantized       | KoLlama2-7b/quantized/KoLlama2-7b-q5_0.gguf      | 4.65GB      |
| Q8_0 Quantized       | KoLlama2-7b/quantized/KoLlama2-7b-q8_0.gguf      | 7.16GB      |
<br>

### 속도 성능 비교(CPU env)
| 모델 버전        | 평균 추론 시간 (s) | 처리 속도 (토큰/초) |
|----------------|-----------------|-----------------|
| Q4_0 Quantized | 2.16            | 5.16            |
| Q4_1 Quantized | 2.39            | 4.71            |
| Q5_0 Quantized | 2.90            | 3.84            |
| Q8_0 Quantized | 3.93            | 2.84            |
<br>

### 텍스트 변환 결과 샘플
input_text: 
```
저는 어제 영화를 보러 극장에 갔어요. 영화가 정말 재미있었고 다음에 또 보고 싶습니다.
```

emotion_guide
```
감정 없음: 기본 말투, 이모티콘 거의 없음
행복: 들뜬 말투, 💗✨😸
호기심: 의문형 많음, ❓🐾🧐
슬픔: 처진 말투, 😿🥺
까칠: 툭툭 끊는 말투, 😼😾
화남: 강한 어조, 💢😾🔥, '캬악!' 같은 의성어 사용
```

output_text: 
```
Q4_0 Quantized: 저는 어제 영화를 보러 극장에 갔어요. 실제로 재미있었고 다음에 또 보고 싶네요.

Q4_1 Quantized: 저는 어제 영화를 보러 극장에 갔어요. 정말 재미있었고 다음에 또 보고 싶습니다.

Q5_0 Quantized: 저는 어제 영화를 보러 극장에 갔어요. 예쁘게 보았고 다음에 또 보고 싶습니다. 😻🎥

Q8_0 Quantized: 저는 어제 영화를 보러 극장에 갔어요. 영화가 정말 재미있었고 다음에 또 보고 싶습니다. 😸🎥
```
<br>

### 모델 구조 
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

### 저장된 파일 구조 
```
model_KoLlama2-7b/
├── install.sh                         # 의존성 설치 및 llama.cpp 빌드 스크립트
├── convert_to_gguf.py                 # HF 모델 → GGUF 변환 스크립트
├── quantize_all.py                    # GGUF 모델 양자화 스크립트
├── requirements.txt                   # Python 의존성 명세 (transformers, hf-hub 등)

├── KoLlama2-7b/                       # Hugging Face 모델 다운로드 경로
│   ├── config.json                    # 모델 설정 파일
│   ├── tokenizer.model                # SentencePiece tokenizer
│   ├── model.safetensors              # PyTorch 모델 가중치
│   ├── KoLlama2-7b.gguf               # GGUF 포맷으로 변환된 원본 (float32)
│   └── quantized/                     # 양자화된 모델 저장 폴더
│       ├── KoLlama2-7b-q4_0.gguf      # Q4_0 양자화 버전
│       ├── KoLlama2-7b-q4_1.gguf      # Q4_1 양자화 버전
│       ├── KoLlama2-7b-q5_0.gguf      # Q5_0 양자화 버전
│       └── KoLlama2-7b-q8_0.gguf      # Q8_0 양자화 버전

├── llama.cpp/                         # llama.cpp GitHub 저장소 클론
│   ├── CMakeLists.txt
│   ├── convert_hf_to_gguf.py          # GGUF 변환용 스크립트
│   ├── cmake-build/                   # 빌드 아티팩트 (실행 파일 포함)
│   │   └── bin/
│   │       ├── llama-quantize         # 양자화 실행 파일
│   │       ├── llama-cli              # CLI 추론 실행 파일
│   │       └── llama-server           # HTTP API 서버 실행 파일

```
