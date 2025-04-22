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
    - skip ci 시에는 실행 안함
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
        - 게시글 작성 → 게시글 업로드 확인  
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
8. **CI 흐름도**
```mermaid
flowchart TD
  A["push / pull_request"]
  B["Unit Tests<br/>• Frontend: 컴포넌트 렌더링, Lint<br/>• Backend‑Core: 함수 로직, Lint<br/>• LLM‑API: 변환 함수, Lint"]
  C["Integration Tests<br/>• Backend‑Core: DB read/write, 인증 흐름<br/>• LLM‑API: API 라우터 ↔ 변환 로직"]
  D["E2E Tests<br/>• 게시글 생성 → 댓글 작성 → 변환 결과 검증<br/>• UI ↔ API 전체 플로우"]
  E["Store Artifacts<br/>• 빌드 결과물<br/>• 테스트 리포트(.xml, .json)"]

  A --> B
  B --> C
  C --> D
  D --> E

  style A fill:#f2f2f2,stroke:#333,stroke-width:3px,color:#000,font-weight:bold
  style B fill:#cce5ff,stroke:#005cbf,stroke-width:3px,color:#000,font-weight:bold
  style C fill:#d4edda,stroke:#155724,stroke-width:3px,color:#000,font-weight:bold
  style D fill:#f8d7da,stroke:#721c24,stroke-width:3px,color:#000,font-weight:bold
  style E fill:#e2e3e5,stroke:#6c757d,stroke-width:3px,color:#000,font-weight:bold
```

## 5. 예시 워크플로우 (`.github/workflows/ci.yml`)

```yaml
yaml
# .github/workflows/ci.yml
name: CI Pipeline for Community Service  # 워크플로우 이름

on:
  push:
    branches: [ main, develop ]           # main/develop 브랜치에 직접 코드가 푸시될 때 실행
  pull_request:
    branches: [ main, develop ]           # main/develop 브랜치로 향하는 PR이 열리거나 업데이트될 때 실행

jobs:
  # 1) 프론트엔드 컴포넌트 검증
  frontend:
    name: Build & Test Frontend
    runs-on: ubuntu-latest               # Ubuntu 최신 환경에서 실행
    steps:
      - name: Checkout code
        uses: actions/checkout@v3         # 리포지토리 코드를 가져오기

      - name: Set up Node.js
        uses: actions/setup-node@v3       # Node.js 런타임 설치
        with:
          node-version: '16'              # 버전 16 사용

      - name: Install dependencies & build
        run: |
          cd frontend                     # 프론트엔드 디렉터리로 이동
          npm install                     # 라이브러리 설치
          npm run build                   # 정적 자산 번들링

      - name: Run frontend tests
        run: |
          cd frontend
          npm test                        # 유닛 테스트 실행
          npm run lint                    # 코드 스타일 검사
        # TODO: frontend/__tests__/example.spec.js 같은 테스트 파일을 직접 작성해야 합니다.

  # 2) 핵심 백엔드 로직 검증 (DB, 인증 등)
  backend-core:
    name: Build & Test Backend Core
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Set up Python
        uses: actions/setup-python@v4      # Python 런타임 설치
        with:
          python-version: '3.9'            # 버전 3.9 사용

      - name: Install dependencies
        run: |
          cd backend-core                  # 백엔드 코어 디렉터리로 이동
          pip install --upgrade pip        # pip 최신화
          pip install -r requirements.txt  # 필수 패키지 설치

      - name: Lint & Type‑Check
        run: |
          cd backend-core
          flake8 .                         # 코드 스타일(PEP8) 검사
          mypy .                           # 타입 안정성 검사

      - name: Run core tests
        run: |
          cd backend-core
          pytest --maxfail=1 --disable-warnings -q  # 단위·통합 테스트 실행
        # TODO: backend-core/tests/test_core_example.py 같은 테스트 파일을 직접 작성해야 합니다.

  # 3) LLM 변환 전용 FastAPI 서버 검증
  llm-api:
    name: Build & Test LLM‑API (FastAPI)
    runs-on: ubuntu-latest
    needs: backend-core                  # backend-core 성공 후 실행
    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.9'

      - name: Install dependencies
        run: |
          cd llm-api                       # LLM API 디렉터리로 이동
          pip install --upgrade pip
          pip install -r requirements.txt  # OpenAI SDK, Uvicorn 등 설치

      - name: Lint & Type‑Check
        run: |
          cd llm-api
          flake8 .                         # 코드 스타일 검사
          mypy .                           # 타입 안정성 검사

      - name: Run LLM API tests
        run: |
          cd llm-api
          pytest --maxfail=1 --disable-warnings -q  # 변환 기능 단위 테스트
        # TODO: llm-api/tests/test_llm_conversion.py 같은 테스트 파일을 직접 작성해야 합니다.

      - name: FastAPI Health Check
        run: |
          cd llm-api
          uvicorn app.main:app --host 127.0.0.1 --port 8000 &  # 서버 기동
          sleep 5                                               # 기동 대기
          curl -f http://127.0.0.1:8000/health                  # 헬스 체크

  # 4) 통합 E2E 시나리오 검증
  community-e2e:
    name: Community End‑to‑End Tests
    runs-on: ubuntu-latest
    needs: [frontend, backend-core, llm-api]  # 앞의 세 컴포넌트 모두 성공 후 실행
    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Run E2E Scenarios
        run: |
          pytest tests/e2e/test_post_and_convert.py
        # TODO: tests/e2e/test_post_and_convert.py #파일을 직접 작성해야 합니다.


```
## 6. 브랜치 전략과 테스팅 수행
![image](https://github.com/user-attachments/assets/c0106129-822b-4ae6-acd3-8f48dd91fbb4)
## 7. 테스트케이스 설계 - 진행중
### 1. 프론트엔드 unit test
```
// cypress/integration/ui_interaction.spec.js
import 'cypress-file-upload';

describe('Next.js UI Interaction Tests', () => {
  beforeEach(() => {
    // 테스트 전 항상 홈으로
    cy.visit('/');
  });

  it('텍스트 박스에 글 입력 후 값 확인', () => {
    // 예: 댓글 입력란
    cy.get('[data-cy=comment-input]')
      .type('안녕하세요!')
      .should('have.value', '안녕하세요!');
  }); //cy.get(...).type(...)으로 입력하고, .should('have.value', ...)로 실제 값 반영 확인

  it('프로필 사진 업로드 시 미리보기 노출', () => {
    // 프로필 페이지로 이동
    cy.visit('/profile');
    // 파일 선택
    cy.get('[data-cy=file-input]').attachFile('test-image.jpg');
    // 업로드 후 미리보기(img 태그)에 src가 data:image인지 확인
    cy.get('[data-cy=avatar-preview]')
      .should('have.attr', 'src')
      .and('match', /^data:image\//);
  });

  it('버튼 클릭 후 페이지 이동', () => {
    // 예: 댓글 작성 페이지 → 댓글 목록으로 리다이렉트
    cy.visit('/comments/new');
    cy.get('[data-cy=comment-input]').type('테스트 댓글');
    cy.get('[data-cy=submit-button]').click();
    // 클릭 후 URL 확인
    cy.url().should('include', '/comments');
    // 댓글 목록에 방금 작성한 내용이 보이는지
    cy.contains('.comment-item', '테스트 댓글').should('exist');
  });

  it('네비게이션 링크 클릭 시 올바른 페이지로 이동', () => {
    // 예: 헤더 내 "Home" / "Comments" 링크
    cy.get('[data-cy=nav-comments]').click();
    cy.url().should('include', '/comments');
    cy.get('h1').should('contain', 'Comments');
  });
});
```


