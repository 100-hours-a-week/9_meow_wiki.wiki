## 1. Unit Tests

Integration Tests 단계(즉, CI 파이프라인)에서는

외부 서비스(카카오, S3, LLM, DB)를 stub/mock 혹은 테스트 전용 인프라로 대체하여

“API 레이어→서비스 레이어→DB/S3/모델 호출” 흐름만 확인

E2E Tests 단계에서는

DEV 환경에서 진행

실제 구성(Cloud SQL, S3, GPU VM)에 가까운 상태로 전체 사용자 플로우를 검증

각 컴포넌트·모듈의 핵심 로직만 빠르게 검증하는 테스트들입니다.
1. 통합 테스트 (CI/Dev 환경)
CI 파이프라인에서 Dev 클러스터(작은 Replica, Single‑AZ)에 코드를 배포하고

pytest + httpx 기반 Integration Tests 를 실행

DB→API→모델 호출 흐름, S3 업로드, 알림 레코드 생성 등을 실제 Dev 리소스에 대해 검증

장점: Prod와 같은 아키텍처 패턴·설정(Cloud SQL, S3, GPU VM)을 그대로 사용하므로 “Prod 이슈”와 거의 1:1 매핑

운영: PR 머지 시마다 자동 실행

```yaml
# .github/workflows/ci.yml (발췌)
jobs:
  integration:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to Dev
        run: ./scripts/deploy-dev.sh   # Dev 환경에 Docker 재배포
      - name: Wait for services
        run: sleep 20
      - name: Run Integration Tests
        run: pytest tests/integration/
```
2. E2E 테스트 (Dev 환경)
Dev 환경에 배포된 풀 스택(Frontend, Backend‑Core, Model Inference, Cloud SQL, S3)을 대상으로

Cypress 같은 브라우저 기반 E2E 스크립트를 실행

“로그인 → 사진 첨부 게시 → 댓글/좋아요 → 알림 확인” 전체 플로우

장점: Prod와 거의 동일한 네트워크·보안·인증 설정을 타므로, 배포 전 최종 사용자 경험을 검증

운영: Dev용 E2E Job 을 CI에 추가하거나, PR 머지 후 별도 워크플로우로 실행

```yaml
jobs:
  e2e:
    needs: integration
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run Cypress E2E on Dev
        uses: cypress-io/github-action@v4
        with:
          working-directory: cypress
          start: npm run start:dev       # Dev 환경 URL로 접속
          wait-on: http://dev.example.com
          script: npx cypress run
```
3. Prod 배포 후 스모크 테스트
비용 절감을 위해 Prod에 풀 E2E는 돌리지 않고, 경량 테스트만 실행합니다.

HTTP 헬스 체크(GET /health)

간단한 로그인 흐름(/login → OAuth 스텁 → 리다이렉트)

주요 페이지 로드 확인(/posts, /profile)
**실패 시 자동 롤백 등 설정**

```yaml
jobs:
  smoke:
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - name: Quick Smoke Tests
        run: |
          curl -f https://prod.example.com/health
          curl -f https://prod.example.com/posts
          # 로그인 스텁 엔드포인트 확인
```
### Frontend

- **`PostForm` 컴포넌트**  
  1. 제목, 본문, 파일 입력 필드가 렌더링되는지  
  2. `.type()`으로 텍스트와 파일(가짜 `File` 객체)을 입력했을 때 내부 `state`가 업데이트되는지  
  3. “등록” 버튼 클릭 시 `onSubmit` 콜백이 올바른 페이로드(텍스트 + `File` 객체)를 받는지  

- **`ReactionButton` 컴포넌트**  
  1. `liked=false` 상태에서 클릭하면 `liked=true`로 토글되는지  
  2. 클릭 시 `onLike(postId)` 콜백이 한 번 호출되는지  

- **`NotificationBadge` 컴포넌트**  
  1. `count` prop이 0이면 배지가 숨겨지는지  
  2. `count` prop이 1 이상이면 숫자가 표시되는지  

### Backend–Core (FastAPI)

- **`auth.py` (Kakao OAuth 처리)**  
  1. `parse_kakao_callback(code)`에 모의 Kakao 응답을 줬을 때 올바른 `user_id`, `email`, `avatar_url`을 리턴하는지  

- **`models.Post` 클래스**  
  1. `Post.create(data)` 호출 시 `id`, `created_at`, `author_id`가 올바르게 할당되는지  

- **`services.notification`**  
  1. `send_notification(user_id, type, meta)` 호출 시 내부 큐 혹은 DB에 알림 레코드가 쌓이는지  

### Model Inference Service (FastAPI + GPU)

- **`inference.transform_text` 함수**  
  1. `"안녕"` → stub으로 `"냥녕"` 응답을 반환하는지  
  2. `model.device == "cuda"`인지 확인하는 속성 검증  

- **API 핸들러**  
  1. `POST /infer`에 `{ text: "test" }` 전송 시 HTTP 200 + `{ converted: "..." }` 형태 리턴  

---

## 2. Integration Tests

여러 레이어(프론트→백→DB/S3/LLM) 간 실제 호출 흐름을 검증합니다. 백엔드용 `pytest` + `httpx`, 프론트용 `msw`나 `@testing-library/react`를 조합할 수 있습니다.

### 2.1 Post 생성 흐름

1. **프론트엔드 → Backend**  
   - `POST /api/posts`에 multipart 폼(텍스트 + 이미지 파일) 전송  
   - HTTP 201 응답, 리턴된 `post.id` 존재 확인  

2. **Backend → S3**  
   - 테스트용 `moto`로 모의 S3를 띄우고,  
   - 실제 `boto3`를 통해 이미지가 지정된 버킷에 업로드됐는지 검증  

3. **Backend → LLM API**  
   - 모의 OpenAI 서버에 `"밥 먹었어?"` 요청이 전달되고,  
   - 응답이 DB의 `Post.converted_text` 필드에 저장되는지  

4. **Backend → Cloud SQL**  
   - `SELECT * FROM posts WHERE id = ...` 실행해 원본·변환문이 모두 기록됐는지  

### 2.2 댓글 및 좋아요 알림 흐름

1. **댓글 생성**  
   - `POST /api/posts/{post_id}/comments` 호출 → HTTP 201 + `comment.id`  
   - DB에 `comments` 테이블 레코드 생성 확인  
   - 같은 트랜잭션 내에서 `notifications` 테이블에 “comment” 타입 알림 레코드 존재 확인  

2. **좋아요 생성**  
   - `POST /api/posts/{post_id}/like` 호출 → HTTP 200  
   - DB `likes` 테이블에 레코드 생성 확인  
   - `notifications`에 “like” 타입 알림 레코드 생성 확인  

3. **알림 조회**  
   - `GET /api/users/{author_id}/notifications` 호출 → 생성된 알림 항목들이 배열로 리턴되는지  

---

## 3. E2E 테스트

Cypress를 사용해 실제 브라우저에서 “유저 플로우”를 검증합니다.  

```js
// cypress/integration/notification_flow.spec.js
import 'cypress-file-upload';

describe('게시글→댓글·좋아요→알림 E2E', () => {
  before(() => {
    // 테스트용 유저·데이터 초기화 스크립트 호출
    cy.exec('npm run db:reset');
  });

  it('유저1이 사진 포함 게시글 업로드 후, 유저2가 댓글·좋아요를 남기고 유저1이 알림을 확인한다', () => {
    // --- 유저1 로그인 & 게시글 작성 ---
    cy.visit('/login');
    cy.get('[data-cy=kakao-login]').click(); // 테스트용 스텁
    cy.get('[data-cy=title]').type('멋진 풍경');
    cy.get('[data-cy=content]').type('여행 중이에요');
    cy.get('[data-cy=file-input]').attachFile('scenery.jpg');
    cy.get('[data-cy=submit-post]').click();
    cy.contains('.post-item', '멋진 풍경').should('exist');

    // 포스트 ID 뽑아두기
    cy.get('.post-item').first().invoke('attr', 'data-id').as('postId');

    // --- 유저2 로그인 & 댓글 작성 & 좋아요 ---
    cy.get('[data-cy=logout]').click();
    cy.visit('/login');
    cy.get('[data-cy=kakao-login]').click(); // 다른 유저 스텁
    cy.get('@postId').then(id => {
      cy.visit(`/posts/${id}`);
      cy.get('[data-cy=comment-input]').type('와우, 멋져요!');
      cy.get('[data-cy=submit-comment]').click();
      cy.get('[data-cy=like-btn]').click();
    });

    // --- 유저1 알림 확인 ---
    cy.get('[data-cy=logout]').click();
    cy.visit('/login');
    cy.get('[data-cy=kakao-login]').click(); // 유저1로 스텁
    cy.get('[data-cy=notification-icon]').click();
    cy.contains('.notification-item', '댓글').should('exist');
    cy.contains('.notification-item', '좋아요').should('exist');
  });
});
