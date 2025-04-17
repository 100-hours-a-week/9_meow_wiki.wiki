# 2단계: CI(지속적 통합) 파이프라인 구축 설계

---

## 1. CI 도입 이유

저희 커뮤니티 서비스는 사용자가 원하는 시간에 언제나 이용 가능해야 하므로 **높은 가용성**과 **안정성**이 필수적입니다.  
CI(지속적 통합)를 도입하면 자동화된 빌드·테스트·코드 검증 과정을 통해 에러를 사전에 방지하고, 서비스의 가용성을 높여 이러한 요구사항을 충족할 수 있습니다.

---

### 1.1 실시간 사용자 경험 보장

#### 1.1.1 일관된 서비스 품질 유지
- **자동화된 테스트 및 검증**  
  - 커뮤니티 서비스는 사용자가 지속적으로 콘텐츠를 생성·소비하는 환경입니다.  
  - 특히 LLM 기반 “동물 말투 변환” 기능은 모델 버전 변경이나 코드 수정으로 예기치 않은 결과가 나올 수 있습니다.  
  - CI가 매 커밋마다 자동 빌드·테스트를 실행하여 핵심 로직, UI, API 연동 오류를 미리 차단합니다.

- **변환 품질 및 일관성 테스트**  
  - 다양한 입력 케이스(짧은 문장, 이모티콘, 특수문자 등)에 대해 변환 결과가 의도한 동물 말투로 정확히 출력되는지 검증하는 테스트 스크립트를 작성합니다.  
  - 변환 오류를 빠르게 캐치하고 수정하여, 사용자 신뢰를 유지합니다.

#### 1.1.2 배포 전 문제 발견 및 빠른 피드백
- **빠른 피드백 루프**  
  - 코드 수정 직후 CI 결과를 확인하여, 오류 발생 시 즉시 대응할 수 있습니다.  
  - 서비스 중단 없이 안정적인 운영을 보장합니다.

---

## 2. CI 도구 선택 및 필요성

- **도구**: GitHub Actions

- **선정 이유**  
  1. **깊은 GitHub 통합**  
     - 워크플로우(YAML)만으로 즉시 사용 가능, 별도 서버 불필요  
  2. **비용 효율성**  
     - 호스티드 러너 제공 → 초기 인프라 비용 제로  
  3. **Marketplace 지원**  
     - Slack 알림, 보안 스캔, API 테스트 등 미리 작성된 액션 활용  
  4. **서비스 특성 반영**  
     - 프론트엔드·백엔드·API·DB·Nginx 등 다중 컴포넌트 개별 테스트 및 빠른 피드백 지원

---

## 3. CI 파이프라인 설계

1. **Trigger 이벤트**
    - `main`·`develop` 브랜치에 Push
    - Pull Request 생성·병합
2. **코드 체크아웃 & 환경 설정**
    
    ```yaml
    yaml
    - uses: actions/checkout@v3
    
    ```
    
    - **프론트엔드**: Node.js (`actions/setup-node@v3`)
    - **백엔드/API**: Python 3.9 (`actions/setup-python@v4`)
3. **의존성 설치 & 빌드**
    - **프론트엔드**
        
        ```bash
        bash
        cd frontend
        npm install
        npm run build
        
        ```
        
    - **백엔드/API 서버**
        
        ```bash
        bash
        cd backend
        pip install -r requirements.txt
        
        ```
        
4. **테스트 단계**
    - **프론트엔드**: `npm test`, `npm run lint`
    - **백엔드/API**: `pytest`, `flake8`
    - **커뮤니티 특화 테스트**
        - 댓글 작성 → LLM 변환 결과 검증
        - 게시글 조회 → 응답 스키마 검사
5. **산출물 저장** 
    
    ```yaml
    yaml
    - uses: actions/upload-artifact@v3
    
    ```
    
    - 빌드 아티팩트 보관
6. **결과 통보 & 로그 관리**
    - GitHub Actions 내 알림
    - Slack 연동 액션으로 실시간 팀 알림
7. **브랜치 전략**
    - 안정화된 `main`/`develop` 브랜치에서만 자동 빌드·테스트 수행

## 5. 예시 워크플로우 (`.github/workflows/ci.yml`)

```yaml
yaml
name: CI Pipeline for Community Service

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]

jobs:
  frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '16'
      - run: |
          cd frontend
          npm install
          npm run build
          npm test
          npm run lint

  backend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-python@v4
        with:
          python-version: '3.9'
      - run: |
          cd backend
          pip install -r requirements.txt
          pytest
          flake8 .

  community-tests:
    runs-on: ubuntu-latest
    needs: [frontend, backend]
    steps:
      - uses: actions/checkout@v3
      - name: API Sanity Tests
        run: |
          pytest tests/api/test_post_comment.py
          pytest tests/api/test_llm_conversion.py

```