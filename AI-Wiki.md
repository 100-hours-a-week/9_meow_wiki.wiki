AI wiki

[notion](https://www.notion.so/adapterz/1d5394a4806180f99a54cee061ec790e)

<html><head></head><body><h1>AI 고양이 말투 변환 서비스 기술 위키</h1>
<h2>목차</h2>
<ul>
<li><a href="https://claude.ai/chat/b2a2f438-df10-4dec-bc6e-38e65effa0d0#%EC%84%9C%EB%B9%84%EC%8A%A4-%EA%B0%9C%EC%9A%94">서비스 개요</a></li>
<li><a href="https://claude.ai/chat/b2a2f438-df10-4dec-bc6e-38e65effa0d0#api-%EC%84%A4%EA%B3%84">API 설계</a>
<ul>
<li><a href="https://claude.ai/chat/b2a2f438-df10-4dec-bc6e-38e65effa0d0#api-%EC%97%94%EB%93%9C%ED%8F%AC%EC%9D%B8%ED%8A%B8">API 엔드포인트</a></li>
<li><a href="https://claude.ai/chat/b2a2f438-df10-4dec-bc6e-38e65effa0d0#%EC%9E%85%EB%A0%A5-%EB%B0%8F-%EC%B6%9C%EB%A0%A5-%ED%98%95%EC%8B%9D">입력 및 출력 형식</a></li>
<li><a href="https://claude.ai/chat/b2a2f438-df10-4dec-bc6e-38e65effa0d0#api-%ED%98%B8%EC%B6%9C-%EC%98%88%EC%8B%9C">API 호출 예시</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/b2a2f438-df10-4dec-bc6e-38e65effa0d0#%EB%AA%A8%EB%8D%B8-%EC%B6%94%EB%A1%A0-%EC%84%B1%EB%8A%A5">모델 추론 성능</a>
<ul>
<li><a href="https://claude.ai/chat/b2a2f438-df10-4dec-bc6e-38e65effa0d0#%EC%82%AC%EC%9A%A9-%EB%AA%A8%EB%8D%B8-%EB%AA%A9%EB%A1%9D">사용 모델 목록</a></li>
<li><a href="https://claude.ai/chat/b2a2f438-df10-4dec-bc6e-38e65effa0d0#%EC%84%B1%EB%8A%A5-%EC%A7%80%ED%91%9C">성능 지표</a></li>
<li><a href="https://claude.ai/chat/b2a2f438-df10-4dec-bc6e-38e65effa0d0#%EC%B5%9C%EC%A0%81%ED%99%94-%EB%B0%A9%EC%95%88">최적화 방안</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/b2a2f438-df10-4dec-bc6e-38e65effa0d0#%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98">서비스 아키텍처</a>
<ul>
<li><a href="https://claude.ai/chat/b2a2f438-df10-4dec-bc6e-38e65effa0d0#%EB%AA%A8%EB%93%88%ED%99%94-%EA%B5%AC%EC%A1%B0">모듈화 구조</a></li>
<li><a href="https://claude.ai/chat/b2a2f438-df10-4dec-bc6e-38e65effa0d0#%EB%AA%A8%EB%93%88%ED%99%94-%EC%9D%B4%EC%A0%90">모듈화 이점</a></li>
</ul>
</li>
</ul>
<h2>서비스 개요</h2>
<p>본 서비스는 일반 텍스트를 고양이 말투로 변환해주는 AI 기반 서비스입니다. 포스팅과 댓글/채팅에 대해 각각 다른 모델을 사용하여 적절한 성능과 지연 시간을 보장합니다.</p>
<h2>API 설계</h2>
<h3>API 엔드포인트</h3>
<p>서비스는 다음 두 가지 주요 엔드포인트를 제공합니다:</p>
<ol>
<li>
<p><strong><code>/generate/post</code></strong></p>
<ul>
<li>목적: 인간의 포스팅과 감정을 입력받아 고성능 모델을 통해 문맥과 말투가 변형된 텍스트 반환</li>
<li>용도: 긴 포스팅 텍스트 변환</li>
</ul>
</li>
<li>
<p><strong><code>/generate/comment</code></strong> (또는 <code>/generate/chat</code>)</p>
<ul>
<li>목적: 실시간 채팅 또는 댓글과 같은 짧은 텍스트에 대해 경량 모델로 말투 변환</li>
<li>용도: 빠른 응답이 필요한 실시간 채팅/댓글</li>
</ul>
</li>
</ol>
<h3>입력 및 출력 형식</h3>
<p>모든 API는 <code>JSON</code> 형식의 POST 요청을 통해 입력을 받고, JSON 형식의 응답을 반환합니다.</p>
<p><strong>입력 형식:</strong></p>
<pre><code class="language-json">{
  "text": "변환할 원본 텍스트",
  "emotion": "기쁨|슬픔|분노|etc"
}
</code></pre>
<p><strong>출력 형식:</strong></p>
<pre><code class="language-json">{
  "content": "변환된 고양이 말투 텍스트"
}
</code></pre>
<h3>API 호출 예시</h3>
<p><strong>요청 예시 (<code>/generate/post</code>):</strong></p>
<pre><code class="language-json">{
  "text": "아침 날씨가 정말 좋았다!\n점심으로는 맛있는 고등어구이를 먹었다.\n오랜만에 기분 좋은 하루였다.",
  "emotion": "기쁨"
}
</code></pre>
<p><strong>응답 예시:</strong></p>
<pre><code class="language-json">{
  "content": "냐아아앙~ 햇살이 내 털 사이로 스며드는 그런 날이었다옹!\n밥집 앞 고등어 냄새에 눈이 번쩍 뜨였지 뭐야~🐠\n정말 오랜만에 식빵자세로 여유롭게 햇볕을 쬘 수 있었댜옹.🌞\n오늘은 하루 종일 골골송이 절로 나오는 그런 날이었어냥.\n이런 날은 참치캔도 열어줘야 제맛인데 말이지~!"
}
</code></pre>
<h2>모델 추론 성능</h2>
<h3>사용 모델 목록</h3>
<ol>
<li>
<p><strong>OPENAI GPT4o-mini</strong></p>
<ul>
<li>유형: Multi-modal LLM</li>
<li>사용처: Langchain과 multi prompting 기법 활용</li>
<li>평균 지연 시간: 250ms</li>
</ul>
</li>
<li>
<p><strong>unsloth/Llama-3.2-3B-Instruct-GGUF (llama.cpp)</strong></p>
<ul>
<li>환경: GCP CPU</li>
<li>유형: Text generation model</li>
<li>사용처: 게시글 포스팅 텍스트 변환</li>
<li>특징: LLM API를 통해 얻은 데이터로 파인튜닝, llama.cpp 변환 및 양자화</li>
<li>평균 지연 시간: 150ms</li>
</ul>
</li>
<li>
<p><strong>gogamza/kobart-base-v2</strong></p>
<ul>
<li>환경: GCP CPU</li>
<li>유형: Text-to-text model</li>
<li>사용처: 실시간 채팅/댓글 처리</li>
<li>특징: 한국어 문서로 파인튜닝된 BART 모델</li>
</ul>
</li>
<li>
<p><strong>AWS CPU 배포 모델</strong></p>
<ul>
<li>모델: llama.cpp, kobart</li>
<li>특징: GCP에서 작업한 모델을 AWS로 이관</li>
</ul>
</li>
</ol>
<h3>성능 지표</h3>
<p><strong>초기 모델 성능:</strong></p>

모델 | 평균 지연 시간 | 평균 처리량
-- | -- | --
OPENAI GPT4o-mini | 250ms | 4 requests/sec
GCP GPU (Llama-3.2-3B) | 120ms | 8 requests/sec
GCP CPU (kobart-base-v2) | 300ms | 3 requests/sec
AWS CPU (llama.cpp) | 150ms | 2~6 requests/sec
AWS CPU (kobart-base-v2) | 350ms | 2~6 requests/sec


<h3>최적화 방안</h3>
<ol>
<li>
<p><strong>OPENAI GPT4o-mini</strong></p>
<ul>
<li>프롬프트 캐싱을 통한 불필요한 처리 감소</li>
<li>병렬 처리 활용</li>
<li>API 호출 캐싱을 통한 네트워크 지연 최소화</li>
<li>multi-prompting 로직 최적화</li>
</ul>
</li>
<li>
<p><strong>Llama-3.2-3B-Instruct-GGUF</strong></p>
<ul>
<li>GPU 가속 활용</li>
<li>양자화 수준 조절</li>
<li>배치 처리를 통한 처리량 향상</li>
</ul>
</li>
<li>
<p><strong>kobart-base-v2</strong></p>
<ul>
<li>추가 양자화를 통한 모델 크기 축소</li>
<li>배치 처리 구현</li>
<li>모델 경량화(knowledge distillation)</li>
<li>CPU 연산 최적화</li>
</ul>
</li>
<li>
<p><strong>AWS 배포</strong></p>
<ul>
<li>작업 부하에 맞는 최적 인스턴스 선택</li>
<li>라이브러리 최적화를 통한 연산 효율 증가</li>
</ul>
</li>
</ol>
<h2>서비스 아키텍처</h2>
<h3>모듈화 구조</h3>
<p>서비스는 다음과 같이 모듈화되어 있습니다:</p>
<ol>
<li>
<p><strong>포스팅 모듈</strong></p>
<pre><code>[글, 동물 종, 감정(input)] → [LLM모델 호출] → [고양이 말투 글(output)]
</code></pre>
</li>
<li>
<p><strong>댓글 모듈</strong></p>
<pre><code>[댓글(input)] → [LLM모델 호출] → [고양이 말투 댓글(output)]
</code></pre>
</li>
</ol>
<p>FastAPI 내부적으로는 라우터에서 입력 데이터를 수신하고, 각 모델에 맞는 처리 로직으로 분기되어 비동기적으로 응답을 반환하는 구조입니다.</p>
<h3>모듈화 이점</h3>
<ol>
<li>
<p><strong>유지보수 용이성</strong></p>
<ul>
<li>기능별 분리로 코드 복잡성 감소</li>
<li>모듈별 독립적인 업데이트 가능</li>
</ul>
</li>
<li>
<p><strong>성능 최적화</strong></p>
<ul>
<li>용도에 맞는 모델 사용으로 리소스 효율화</li>
<li>각 모듈별 최적화 용이</li>
</ul>
</li>
<li>
<p><strong>확장성</strong></p>
<ul>
<li>새로운 감정이나 동물 말투 추가 시 기존 모듈 영향 최소화</li>
<li>새로운 기능 추가가 용이함</li>
</ul>
</li>
<li>
<p><strong>팀 협업</strong></p>
<ul>
<li>모듈별 개발 책임 명확화</li>
<li>병렬 개발 가능</li>
</ul>
</li>
<li>
<p><strong>테스트 용이성</strong></p>
<ul>
<li>모듈별 단위 테스트 가능</li>
<li>문제 발생 시 영향 범위 최소화</li>
</ul>
</li>
</ol></body></html># AI 고양이 말투 변환 서비스 기술 위키

## 목차
- [[서비스 개요](https://claude.ai/chat/b2a2f438-df10-4dec-bc6e-38e65effa0d0#%EC%84%9C%EB%B9%84%EC%8A%A4-%EA%B0%9C%EC%9A%94)](#서비스-개요)
- [[API 설계](https://claude.ai/chat/b2a2f438-df10-4dec-bc6e-38e65effa0d0#api-%EC%84%A4%EA%B3%84)](#api-설계)
  - [[API 엔드포인트](https://claude.ai/chat/b2a2f438-df10-4dec-bc6e-38e65effa0d0#api-%EC%97%94%EB%93%9C%ED%8F%AC%EC%9D%B8%ED%8A%B8)](#api-엔드포인트)
  - [[입력 및 출력 형식](https://claude.ai/chat/b2a2f438-df10-4dec-bc6e-38e65effa0d0#%EC%9E%85%EB%A0%A5-%EB%B0%8F-%EC%B6%9C%EB%A0%A5-%ED%98%95%EC%8B%9D)](#입력-및-출력-형식)
  - [[API 호출 예시](https://claude.ai/chat/b2a2f438-df10-4dec-bc6e-38e65effa0d0#api-%ED%98%B8%EC%B6%9C-%EC%98%88%EC%8B%9C)](#api-호출-예시)
- [[모델 추론 성능](https://claude.ai/chat/b2a2f438-df10-4dec-bc6e-38e65effa0d0#%EB%AA%A8%EB%8D%B8-%EC%B6%94%EB%A1%A0-%EC%84%B1%EB%8A%A5)](#모델-추론-성능)
  - [[사용 모델 목록](https://claude.ai/chat/b2a2f438-df10-4dec-bc6e-38e65effa0d0#%EC%82%AC%EC%9A%A9-%EB%AA%A8%EB%8D%B8-%EB%AA%A9%EB%A1%9D)](#사용-모델-목록)
  - [[성능 지표](https://claude.ai/chat/b2a2f438-df10-4dec-bc6e-38e65effa0d0#%EC%84%B1%EB%8A%A5-%EC%A7%80%ED%91%9C)](#성능-지표)
  - [[최적화 방안](https://claude.ai/chat/b2a2f438-df10-4dec-bc6e-38e65effa0d0#%EC%B5%9C%EC%A0%81%ED%99%94-%EB%B0%A9%EC%95%88)](#최적화-방안)
- [[서비스 아키텍처](https://claude.ai/chat/b2a2f438-df10-4dec-bc6e-38e65effa0d0#%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98)](#서비스-아키텍처)
  - [[모듈화 구조](https://claude.ai/chat/b2a2f438-df10-4dec-bc6e-38e65effa0d0#%EB%AA%A8%EB%93%88%ED%99%94-%EA%B5%AC%EC%A1%B0)](#모듈화-구조)
  - [[모듈화 이점](https://claude.ai/chat/b2a2f438-df10-4dec-bc6e-38e65effa0d0#%EB%AA%A8%EB%93%88%ED%99%94-%EC%9D%B4%EC%A0%90)](#모듈화-이점)

## 서비스 개요

본 서비스는 일반 텍스트를 고양이 말투로 변환해주는 AI 기반 서비스입니다. 포스팅과 댓글/채팅에 대해 각각 다른 모델을 사용하여 적절한 성능과 지연 시간을 보장합니다.

## API 설계

### API 엔드포인트

서비스는 다음 두 가지 주요 엔드포인트를 제공합니다:

1. **`/generate/post`**
   - 목적: 인간의 포스팅과 감정을 입력받아 고성능 모델을 통해 문맥과 말투가 변형된 텍스트 반환
   - 용도: 긴 포스팅 텍스트 변환

2. **`/generate/comment`** (또는 `/generate/chat`)
   - 목적: 실시간 채팅 또는 댓글과 같은 짧은 텍스트에 대해 경량 모델로 말투 변환
   - 용도: 빠른 응답이 필요한 실시간 채팅/댓글

### 입력 및 출력 형식

모든 API는 `JSON` 형식의 POST 요청을 통해 입력을 받고, JSON 형식의 응답을 반환합니다.

**입력 형식:**
```json
{
  "text": "변환할 원본 텍스트",
  "emotion": "기쁨|슬픔|분노|etc"
}
```

**출력 형식:**
```json
{
  "content": "변환된 고양이 말투 텍스트"
}
```

### API 호출 예시

**요청 예시 (`/generate/post`):**
```json
{
  "text": "아침 날씨가 정말 좋았다!\n점심으로는 맛있는 고등어구이를 먹었다.\n오랜만에 기분 좋은 하루였다.",
  "emotion": "기쁨"
}
```

**응답 예시:**
```json
{
  "content": "냐아아앙~ 햇살이 내 털 사이로 스며드는 그런 날이었다옹!\n밥집 앞 고등어 냄새에 눈이 번쩍 뜨였지 뭐야~🐠\n정말 오랜만에 식빵자세로 여유롭게 햇볕을 쬘 수 있었댜옹.🌞\n오늘은 하루 종일 골골송이 절로 나오는 그런 날이었어냥.\n이런 날은 참치캔도 열어줘야 제맛인데 말이지~!"
}
```

## 모델 추론 성능

### 사용 모델 목록

1. **OPENAI GPT4o-mini**
   - 유형: Multi-modal LLM
   - 사용처: Langchain과 multi prompting 기법 활용
   - 평균 지연 시간: 250ms

2. **unsloth/Llama-3.2-3B-Instruct-GGUF (llama.cpp)**
   - 환경: GCP CPU
   - 유형: Text generation model
   - 사용처: 게시글 포스팅 텍스트 변환
   - 특징: LLM API를 통해 얻은 데이터로 파인튜닝, llama.cpp 변환 및 양자화
   - 평균 지연 시간: 150ms

3. **gogamza/kobart-base-v2**
   - 환경: GCP CPU
   - 유형: Text-to-text model
   - 사용처: 실시간 채팅/댓글 처리
   - 특징: 한국어 문서로 파인튜닝된 BART 모델

4. **AWS CPU 배포 모델**
   - 모델: llama.cpp, kobart
   - 특징: GCP에서 작업한 모델을 AWS로 이관

### 성능 지표

**초기 모델 성능:**

| 모델 | 평균 지연 시간 | 평균 처리량 |
|------|----------|----------|
| OPENAI GPT4o-mini | 250ms | 4 requests/sec |
| GCP GPU (Llama-3.2-3B) | 120ms | 8 requests/sec |
| GCP CPU (kobart-base-v2) | 300ms | 3 requests/sec |
| AWS CPU (llama.cpp) | 150ms | 2~6 requests/sec |
| AWS CPU (kobart-base-v2) | 350ms | 2~6 requests/sec |

**최적화 후 기대 성능:**

| 모델 | 기대 지연 시간 | 기대 처리량 |
|------|----------|----------|
| OPENAI GPT4o-mini | 150ms 이하 | 8 requests/sec 이상 |
| GCP GPU (Llama-3.2-3B) | 80ms 이하 | 15 requests/sec 이상 |
| GCP CPU (kobart-base-v2) | 200ms 이하 | 5 requests/sec 이상 |
| AWS CPU | 100~300ms | 4~10 requests/sec |

### 최적화 방안

1. **OPENAI GPT4o-mini**
   - 프롬프트 캐싱을 통한 불필요한 처리 감소
   - 병렬 처리 활용
   - API 호출 캐싱을 통한 네트워크 지연 최소화
   - multi-prompting 로직 최적화

2. **Llama-3.2-3B-Instruct-GGUF**
   - GPU 가속 활용
   - 양자화 수준 조절
   - 배치 처리를 통한 처리량 향상

3. **kobart-base-v2**
   - 추가 양자화를 통한 모델 크기 축소
   - 배치 처리 구현
   - 모델 경량화(knowledge distillation)
   - CPU 연산 최적화

4. **AWS 배포**
   - 작업 부하에 맞는 최적 인스턴스 선택
   - 라이브러리 최적화를 통한 연산 효율 증가

## 서비스 아키텍처

### 모듈화 구조

서비스는 다음과 같이 모듈화되어 있습니다:

1. **포스팅 모듈**
   ```
   [글, 동물 종, 감정(input)] → [LLM모델 호출] → [고양이 말투 글(output)]
   ```

2. **댓글 모듈**
   ```
   [댓글(input)] → [LLM모델 호출] → [고양이 말투 댓글(output)]
   ```

FastAPI 내부적으로는 라우터에서 입력 데이터를 수신하고, 각 모델에 맞는 처리 로직으로 분기되어 비동기적으로 응답을 반환하는 구조입니다.

### 모듈화 이점

1. **유지보수 용이성**
   - 기능별 분리로 코드 복잡성 감소
   - 모듈별 독립적인 업데이트 가능

2. **성능 최적화**
   - 용도에 맞는 모델 사용으로 리소스 효율화
   - 각 모듈별 최적화 용이

3. **확장성**
   - 새로운 감정이나 동물 말투 추가 시 기존 모듈 영향 최소화
   - 새로운 기능 추가가 용이함

4. **팀 협업**
   - 모듈별 개발 책임 명확화
   - 병렬 개발 가능

5. **테스트 용이성**
   - 모듈별 단위 테스트 가능
   - 문제 발생 시 영향 범위 최소화
