링크: https://docs.google.com/spreadsheets/d/1XyWOzuJGba3DY0ZR_srussWm0S-7m48GwihMA-Tg-64/edit?gid=0#gid=0

<details><summary><h2>RESTFUL API Best Practice</h2></summary>


## 📌 1. 리소스(Resource)란?

REST에서 **리소스**란 URI로 표현할 수 있는 모든 개념을 의미합니다.  
예: 사용자(users), 게시물(posts), 댓글(comments), 좋아요(likes), 이벤트 게시물(event-posts)

- URI는 **무엇**(resource)을 식별하고,
- HTTP 메서드는 **어떻게**(action)를 수행할지를 나타냅니다.

---

## ✅ 1.1 단일 리소스와 컬렉션 리소스

```http
GET /posts             # 게시물 컬렉션 조회
GET /posts/{postId}    # 특정 게시물 조회
```

---

## ✅ 1.2 서브 리소스 표현 (계층 구조)

```http
GET /posts/{postId}/comments        # 게시물의 댓글 목록
POST /posts/{postId}/comments       # 게시물에 댓글 추가
```

---

## 📌 2. 설계 Best Practices

### ✅ 2.1 리소스는 **명사**로 표현할 것

```http
권장
GET /posts
POST /event-posts

비권장
GET /getAllPosts
POST /chats/enter
POST /chats/exit
```

---

### ✅ 2.1.1 리소스 유형에 따른 명명 규칙

| 유형 | 설명 | 명명 규칙 | 실제 예시 |
|------|------|------------|------------|
| Document | 단일 객체 | 단수형 | \`/posts/{postId}\` |
| Collection | 서버가 관리하는 목록 | 복수형 | \`/posts\`, \`/comments\` |
| Store | 특정 객체의 하위 목록 | 복수형 | \`/users/{id}/follows\`, \`/posts/{postId}/comments\` |

---

### ✅ 2.2 일관성 있는 URI 설계

####  2.2.1 슬래시(`/`)로 계층 표현

```http
GET /posts/{postId}/comments        # 특정 게시물의 댓글
POST /users/{userId}/follows        # 팔로우 요청
```

####  2.2.2 URI 끝에 슬래시 `/` 사용하지 않기

```http
잘못된 예시
GET /posts/
GET /posts/{id}/comments/

올바른 예시
GET /posts
GET /posts/{id}/comments
```

####  2.2.3 하이픈(`-`)으로 가독성 향상

```http
GET /event-posts                  # 올바른 예시
GET /eventposts                   # 가독성 떨어짐
```

#### 2.2.4 언더스코어(_)는 사용하지 않음  
→ 일부 화면에서 보이지 않거나 URL 파싱에 문제가 생길 수 있음

####  2.2.5 URI는 소문자만 사용

```http
# 권장
GET /posts

# 비권장
GET /Posts
```

---

### ✅ 2.3 파일 확장자 사용 금지

```http
# 비권장
GET /posts.json

# 권장
GET /posts
Accept: application/json
```

---

### ✅ 2.4 CRUD 동작은 HTTP 메서드로 표현

| 동작 | 메서드 | URI | 설명 |
|------|--------|-----|------|
| 조회 | GET    | \`/posts\` | 게시물 전체 조회 |
| 생성 | POST   | \`/posts\` | 게시물 생성 |
| 상세 조회 | GET | \`/posts/{postId}\` | 특정 게시물 조회 |
| 수정 | PUT/PATCH | \`/posts/{postId}\` | 게시물 수정 |
| 삭제 | DELETE | \`/posts/{postId}\` | 게시물 삭제 |

---

### ✅ 2.5 필터링/정렬/페이지네이션은 쿼리 파라미터 사용

```http
GET /posts?animal=cat&page=2&size=10&sort=like_count,desc
```

---

## 📌 3. URI에 동사를 넣지 말 것

```http
# 비권장
POST /changePostTone
POST /likeEventPost

# 권장
POST /posts/{postId}/tone
POST /event-posts/{eventPostId}/likes
```

---

## 📌 4. 특별한 동작은 명확한 리소스로 표현

```http

# 이벤트 게시물 좋아요
POST /event-posts/{eventPostId}/likes
```

</details>


<details><summary><h2>로그인 및 회원가입 API</h2></summary>

## 1. 회원가입
### ✅ 요청 메서드 및 URL
```
POST /users
```

---

### 📥 요청 예시 (JSON)
```json
{
  "kakaoId": "1234123413",
  "nickname": "startup",
  "animalType": "cat",
  "profileImage": ""
}
```

---

### 📤 응답 예시 (200 Created)
```json
{
  "userId": 1234567875
}
```

---

### ❌ 응답 예시 (400 Bad Request)
```json
{
  "message": "invalid_request",
  "data": null
}
```

---

### ❌ 응답 예시 (409 Conflict)
```json
{
  "message": "duplicate_nickname",
  "data": null
}
```

---

### ❌ 응답 예시 (500 Internal Server Error)
```json
{
  "message": "internal_server_error",
  "data": null
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  카카오 소셜 로그인 후 최초 회원가입 시 사용자 정보를 등록합니다.

- **설계 근거**:  
  - `kakaoId`, `nickname`, `animalType`은 필수 항목으로 유효성 검증을 합니다.  
  - 닉네임 중복 시 409 Conflict를 반환하여 사용자에게 명확한 피드백을 제공합니다.  
  - 선택 필드인 `profileImage`는 사용자가 프로필 이미지를 설정할 경우 사용됩니다.
 

---
## 2.카카오 로그인 - 인가 URL 생성
### ✅ 요청 메서드 및 URL
```
GET /auth/url
```

---

### 📥 요청 예시
```http
GET /auth/url
```

---

### 📤 응답 예시 (200 OK)
```text
https://kauth.kakao.com/oauth/authorize?response_type=code&client_id=${REST_API_KEY}&redirect_uri=${REDIRECT_URI}
```

---

### ❌ 응답 예시 (500 Internal Server Error)
```json
{
  "message": "internal_server_error",
  "data": null
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  프론트엔드에서 카카오 로그인 인가(authorization) 요청을 시작할 수 있도록  
  카카오 OAuth 인가 URL을 제공합니다.

- **설계 근거**:  
  클라이언트는 이 URL을 통해 카카오 로그인 페이지로 리다이렉션되어  
  인증 코드(authorization code)를 획득하며, 이후 백엔드로 전달해 토큰 발급 절차를 진행합니다.

---

## 3. 카카오 로그인 - 사용자 인증 요청 (Redirect)
### ✅ 요청 메서드 및 URL
```
GET https://kauth.kakao.com/oauth/authorize?response_type=code&client_id=faf26a5a6001ba7f6b3cd14f9fbc1d26&redirect_uri=${REDIRECT_URI}
```

---

### 📥 요청 설명
- 사용자가 카카오 로그인 창을 통해 로그인 시도
- 로그인 성공 시 `redirect_uri`로 인가 코드(`code`)를 전달받음
- 현재 기본 `redirect_uri`:  
  ```
  http://localhost:5173/redirect
  ```
- 필요시 변경 가능

---

### 📤 응답 예시 (302 Found, 리다이렉트)
```
HTTP/1.1 302 Found
Content-Length: 0
Location: ${REDIRECT_URI}?code=${AUTHORIZE_CODE}
```

---

### ❌ 에러 응답 예시
- 400 Bad Request  
```json
{ "error": "invalid_request" }
```
- 401 Unauthorized  
```json
{ "error": "unauthorized_client" }
```
- 500 Internal Server Error  
```json
{ "error": "server_error" }
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  카카오 OAuth 인가 요청을 통해 사용자로부터 인증 권한을 획득하고,  
  인가 코드를 받아 이후 토큰 교환 과정으로 진행하기 위함입니다.

- **설계 근거**:  
  OAuth 2.0 인가 코드 그랜트 방식에 따른 표준 로그인 플로우이며,  
  인가 코드는 클라이언트가 아닌 서버에서 안전하게 처리하도록 설계되어 있습니다.


---
## 4. 카카오 토큰 요청 (Callback)
### ✅ 요청 메서드 및 URL
```
GET /auth/kakao/callback?code={code}
```

---

### 📥 요청 예시 (Query Parameter)
```
GET /auth/kakao/callback?code=AUTHORIZATION_CODE
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "kakaoId": 123456,
  "is_member": true
}
```

---

### ❌ 에러 응답 예시

- 400 Bad Request  
```json
{ "error": "invalid_request" }
```

- 401 Unauthorized  
```json
{ "error": "unauthorized_client" }
```

- 500 Internal Server Error  
```json
{ "error": "server_error" }
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  카카오 로그인 인가 코드(`code`)를 이용해 카카오로부터 액세스 토큰을 요청하고,  
  이를 통해 사용자의 `kakaoId`를 획득하며, 회원가입 여부를 확인합니다.

- **설계 근거**:  
  OAuth 2.0 인가 코드 흐름에 따라 인가 코드를 토큰으로 교환하며,  
  회원 여부에 따라 신규 가입 또는 로그인 처리를 진행합니다.


---
## 5. 로그인
### ✅ 요청 메서드 및 URL
```
POST /auth/login
```

---

### 📥 요청 예시 (JSON)
```json
{
  "kakaoId": 123456
}
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "accessToken": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiIzIiwiaWF0IjoxNzQ2NjEwOTU1LCJleHAiOjE3NDY2MTE4NTV9.mXW3pS"
}
```

- 응답 헤더에는 `Set-Cookie` 형식으로 **refreshToken**이 포함되어 전달됩니다.

---

### ❌ 에러 응답 예시

- 400 Bad Request  
```json
{ "error": "invalid_request" }
```

- 401 Unauthorized  
```json
{ "error": "unauthorized_client" }
```

- 500 Internal Server Error  
```json
{ "error": "server_error" }
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  카카오 ID를 기반으로 자체 JWT 액세스 토큰을 발급하여 인증 및 세션 관리를 수행합니다.

- **설계 근거**:  
  자체 발급한 JWT 액세스 토큰은 API 요청 시 인증 수단으로 사용되고,  
  refreshToken은 쿠키로 전달하여 클라이언트가 토큰 갱신을 할 수 있도록 합니다.


---
## 6. Access 토큰 재발급
### ✅ 요청 메서드 및 URL
```
POST /auth/refresh
```

---

### 📥 요청 설명
- 클라이언트는 HttpOnly 쿠키에 담긴 `refreshToken`을 함께 전송합니다.
- 서버는 해당 `refreshToken`을 검증 후, 유효하면 새로운 `accessToken`을 발급합니다.

---

### 📤 응답 예시 (200 OK)
```json
{
  "accessToken": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiIzIiwiaWF0IjoxNzQ2NjEwOTU1LCJleHAiOjE3NDY2MTE4NTV9.mXW3pS"
}
```

---

### ❌ 에러 응답 예시

- 401 Unauthorized (쿠키에 Refresh Token이 없을 경우)
```json
{
  "message": "Refresh Token이 쿠키에 없습니다"
}
```

- 401 Unauthorized (유효하지 않은 Refresh Token)
```json
{
  "message": "유효하지 않은 Refresh Token"
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  클라이언트가 만료된 Access Token 대신 Refresh Token으로 새로운 Access Token을 안전하게 재발급 받을 수 있도록 합니다.

- **설계 근거**:  
  Refresh Token을 HttpOnly 쿠키로 관리하여 XSS 공격을 방지하며,  
  토큰 재발급 요청 시 토큰의 유효성을 반드시 검증하여 보안을 강화합니다.


---
</details>

<details><summary><h2>게시글 API</h2></summary>

##  1. 게시물 전체 조회

### ✅ 요청 메서드 및 URL
```
GET /posts?page={page}&size=10
```

---

### 📥 요청 예시 (쿼리 파라미터)
```http
GET /posts?page=0&size=10
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "message": "get_posts_success",
  "data": {
    "content": [
      {
        "id": 165,
        "userId": 1,
        "nickname": "MeowUser",
        "profileImageUrl": "http://example.com/profile.jpg",
        "transformedContent": "냐하! 내 게시글에 좋아요 눌렀는지 확인하는 용도냥! ❤️ 다들 좋아요 눌러줬으면 좋겠다옹! ✨/ᐠ ˊᗜˋマ 🐾",
        "emotion": "happy",
        "postType": "cat",
        "thumbnailUrl": null,
        "commentCount": 0,
        "likeCount": 1,
        "createdAt": "2025-05-09 11:04:04",
        "updatedAt": "2025-05-09 11:04:04",
        "liked": true
      }
    ],
    "currentPage": 0,
    "totalPages": 17,
    "totalElements": 162,
    "pageSize": 10,
    "last": false
  }
}
```

---

### ❌ 응답 예시 (500 Internal Server Error)
```json
{
  "message": "internal_server_error",
  "data": null
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  사용자가 전체 게시물을 시간순으로 탐색할 수 있도록 하여 관심 있는 콘텐츠를 자유롭게 탐색할 수 있게 합니다.

- **설계 근거**:  
  모든 게시물을 조회하되, 성능을 고려하여 `page`와 `size`를 통한 **페이지네이션 방식**을 적용하였습니다. 프론트엔드는 무한 스크롤 또는 페이지네이션 UI로 구현할 수 있으며, 게시물 요약 정보만 제공하여 응답 성능을 높였습니다.

---

##  2. 게시물 동물별 조회

### ✅ 요청 메서드 및 URL
```
GET /posts?postType={postType}&page={page}&size=10
```

---

### 📥 요청 예시 (쿼리 파라미터)
```http
GET /posts?postType=cat&page=0&size=10
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "message": "get_posts_success",
  "data": {
    "content": [
      {
        "id": 165,
        "userId": 1,
        "nickname": "MeowUser",
        "profileImageUrl": "http://example.com/profile.jpg",
        "transformedContent": "냐하! 내 게시글에 좋아요 눌렀는지 확인하는 용도냥! ❤️ 다들 좋아요 눌러줬으면 좋겠다옹! ✨/ᐠ ˊᗜˋマ 🐾",
        "emotion": "happy",
        "postType": "cat",
        "thumbnailUrl": null,
        "commentCount": 0,
        "likeCount": 1,
        "createdAt": "2025-05-09 11:04:04",
        "updatedAt": "2025-05-09 11:04:04",
        "liked": true
      }
    ],
    "currentPage": 0,
    "totalPages": 17,
    "totalElements": 162,
    "pageSize": 10,
    "last": false
  }
}
```

---

### ❌ 응답 예시 (500 Internal Server Error)
```json
{
  "message": "internal_server_error",
  "data": null
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  사용자가 고양이, 강아지 등 특정 동물 유형의 게시물만 필터링하여 탐색할 수 있도록 합니다.

- **설계 근거**:  
  `postType` 쿼리 파라미터를 통해 원하는 동물 유형만 조회할 수 있도록 하여 **개인화된 탐색 경험**을 제공합니다. 전체 조회와 동일하게 `page`, `size` 기반의 페이징 로직을 사용하여 클라이언트에서 무한 스크롤 구현이 용이합니다.

---

### 💡 목적 및 설계 근거

- **목적**:  
  사용자가 특정 동물 유형(예: 고양이, 강아지 등)에 대한 게시물만 조회할 수 있도록 하여 관심 있는 콘텐츠만 선별적으로 탐색할 수 있게 합니다.

- **설계 근거**:  
  `post_type` 파라미터를 통해 동물 유형 필터링을 구현하고, 전체 조회와 동일한 페이징 로직을 유지하여 일관된 사용자 경험을 제공합니다. 동물별 조회 역시 무한 스크롤 UI를 위해 `page`, `size` 기반 페이징 방식을 사용하며, 게시물 주요 정보는 미리보기 형식으로 반환됩니다.

---

##  3. 게시물 상세 조회

### ✅ 요청 메서드 및 URL
```
GET /posts/{post_id}
```

---

### 📥 요청 예시 (경로 변수)
```http
GET /posts/165
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "message": "get_post_detail_success",
  "data": {
    "id": 165,
    "userId": 1,
    "nickname": "MeowUser",
    "profileImageUrl": "http://example.com/profile.jpg",
    "transformedContent": "냐하! 내 게시글에 좋아요 눌렀는지 확인하는 용도냥! ❤️ 다들 좋아요 눌러줬으면 좋겠다옹! ✨/ᐠ ˊᗜˋマ 🐾",
    "emotion": "happy",
    "postType": "cat",
    "thumbnailUrl": null,
    "commentCount": 0,
    "likeCount": 1,
    "createdAt": "2025-05-09 11:04:04",
    "updatedAt": "2025-05-09 11:04:04",
    "liked": true
  }
}
```

---

### ❌ 응답 예시 (500 Internal Server Error)
```json
{
  "message": "internal_server_error",
  "data": null
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  사용자가 특정 게시물의 상세 정보를 조회하여, 게시물 내용을 더 깊이 이해하거나 공유 및 상호작용할 수 있도록 합니다. (※ 댓글은 제외)

- **설계 근거**:  
  게시물 미리보기 목록에서 특정 게시물을 클릭하면 상세 정보를 바로 요청할 수 있도록 RESTful한 URL 설계를 따릅니다. 댓글은 별도의 API에서 조회하도록 하여 응답 페이로드의 무게를 줄였습니다.


---

## 4. 게시물 댓글 상세 조회

### ✅ 요청 메서드 및 URL
```
GET /posts/{post_id}/comments?page={page}&size=20
```

---

### 📥 요청 예시 (경로 + 쿼리 파라미터)
```http
GET /posts/165/comments?page=0&size=20
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "message": "get_post_comments_success",
  "data": {
    "content": [
      {
        "id": 16,
        "userId": 1,
        "nickname": "MeowUser",
        "profileImageUrl": "http://example.com/profile.jpg",
        "transformedContent": "냐하! 내 게시글에 좋아요 눌렀는지 확인하는 용도냥! ❤️ 다들 좋아요 눌러줬으면 좋겠다옹! ✨/ᐠ ˊᗜˋマ 🐾",
        "postType": "cat",
        "createdAt": "2025-05-09 11:04:04"
      }
    ],
    "currentPage": 0,
    "totalPages": 17,
    "totalElements": 162,
    "pageSize": 20,
    "last": false
  }
}
```

---

### ❌ 응답 예시 (500 Internal Server Error)
```json
{
  "message": "internal_server_error",
  "data": null
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  사용자가 특정 게시물에 작성된 댓글 목록을 확인할 수 있도록 하여, 게시물에 대한 소통과 피드백을 유도합니다.

- **설계 근거**:  
  `/posts/{post_id}/comments` 형태로 RESTful하게 설계하여 특정 게시물의 댓글만 조회할 수 있도록 하였고, `page`, `size` 기반 페이징을 통해 댓글 수가 많아도 성능 문제 없이 조회가 가능합니다.

---

## 5. 게시글 작성

### ✅ 요청 메서드 및 URL
```
POST /posts
```

---

### 📥 요청 예시 (Request Body)
```json
{
  "content": "기분이 좋아",
  "emotion": "happy",
  "imageUrls": []
}
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "message": "post_creation_success",
  "data": {
    "post_id": 1
  }
}
```

---

### ❌ 응답 예시 (401 Unauthorized)
```json
{
  "statusCode": 401,
  "message": "unauthorized",
  "data": null
}
```

---

### ❌ 응답 예시 (500 Internal Server Error)
```json
{
  "message": "internal_server_error",
  "data": null
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  사용자가 새로운 게시물을 작성할 수 있도록 하여, 감정 표현과 이미지 첨부가 가능한 풍부한 콘텐츠를 생성할 수 있게 합니다.

- **설계 근거**:  
  게시물 작성 시 `emotion`과 `post_type`은 필수 입력값으로 하여 감정 상태와 게시물 유형을 명확히 구분합니다. 이미지 첨부는 선택 사항이며, 감정 타입은 사전에 정의된 값(happy, normal, curious, sad, grumpy, angry) 중 하나를 사용하도록 하여 통일성을 유지합니다. 인증된 사용자만 작성 가능하도록 401 Unauthorized 응답을 처리합니다.


---

## 6.  게시글 말투 변환 (AI 연동)

### ✅ 요청 메서드 및 URL
```
POST {AI_SERVER_URL}/generate/post
```

---

### 📥 요청 예시
```json
{
  "content": "기분이 좋아",
  "emotion": "행복",
  "post_type": "고양이"
}
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "message": "post_creation_success",
  "data": {
    "fixed_content": "기분이 좋다냥"
  }
}
```


---

## 7. 게시글 수정

게시물 수정

### ✅ 요청 메서드 및 URL
```
PUT /posts/{post_id}
```

---

### 📥 요청 예시 (Request Body)
```json
{
  "content": "기분이 안 좋아",
  "emotion": "happy",
  "imageUrls": []
}
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "post_id": 1
}
```

---

### ❌ 응답 예시 (401 Unauthorized)
```json
{
  "statusCode": 401,
  "message": "unauthorized",
  "data": null
}
```

---

### ❌ 응답 예시 (500 Internal Server Error)
```json
{
  "statusCode": 500,
  "message": "internal_server_error",
  "data": null
}
```
---

### 💡 목적 및 설계 근거

- **목적**:  
  사용자가 기존 게시물의 내용을 수정할 수 있도록 하여, 게시물 내용 및 감정 상태를 최신화할 수 있게 합니다.

- **설계 근거**:  
  게시물 수정 시 `content`와 `emotion`은 필수로 받으며, `imageUrls`는 선택적으로 받아 게시물에 첨부된 이미지를 갱신할 수 있도록 설계했습니다. 인증된 사용자만 수정 가능하도록 401 Unauthorized 에러 처리를 포함하였습니다.

---

## 8. 게시글 수정 정보 조회

### ✅ 요청 메서드 및 URL
```
GET /posts/{postId}/edit
```

---

### 📥 요청 예시 (경로 변수)
```http
GET /posts/101/edit
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "id": 101,
  "username": "냔옹",
  "profileImageUrl": "http://example.com/profile.jpg",
  "content": "기분이 좋다",
  "emotion": "happy",
  "imageUrls": []
}
```

---

### ❌ 응답 예시 (401 Unauthorized)
```json
{
  "statusCode": 401,
  "message": "unauthorized",
  "data": null
}
```

---

### ❌ 응답 예시 (500 Internal Server Error)
```json
{
  "statusCode": 500,
  "message": "internal_server_error",
  "data": null
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  게시글 수정 화면에서 기존 게시글의 내용을 미리 불러와 사용자가 쉽게 수정할 수 있도록 합니다.

- **설계 근거**:  
  `GET /posts/{postId}/edit` 엔드포인트를 별도로 두어, 게시글 수정 시 필요한 최소한의 정보만 반환하도록 하였습니다. 인증된 사용자만 조회 가능하도록 401 Unauthorized 처리를 포함하였습니다.


---

### 9. 게시글 삭제

### 요청 메서드 및 URL
```
DELETE /posts/{post_id}
```

### 요청 예시
```json
{}
```

### 응답 예시 (200 OK)
```json
{
  "message": "post_delete_success",
  "data": null
}
```

### 목적 및 설계 근거

- **목적**:  
  사용자가 작성한 게시글을 삭제합니다. 삭제는 소프트 딜리트 방식으로 처리되어, 실제 데이터는 DB에 남아 있지만 사용자에게 보이지 않게 됩니다.

- **설계 근거**:  
  JWT 토큰을 통해 인증된 사용자가 해당 게시물의 소유자인지 확인 후 삭제 권한을 부여합니다. 이를 통해 타 사용자의 게시물 삭제를 방지합니다.

---

## 10. 댓글 추가

### 요청 메서드 및 URL
```
POST /posts/{post_id}/comments
```

### 요청 예시
```json
{
  "content": "기분이 안 좋아"
}
```

### 응답 예시 (200 OK)
```json
{
  "message": "comment_creation_success",
  "data": {
    "post_id": 1,
    "comment_id": 1
  }
}
```

### 목적 및 설계 근거

- **목적**:  
  특정 게시글에 댓글을 작성하는 기능입니다.

- **설계 근거**:  
  댓글은 게시글에 종속된 자원이므로, URI에 post_id를 포함하여 명확한 관계를 표현합니다. JWT 인증을 통해 작성자의 신원을 확인하고, user_id는 토큰에서 추출합니다.

---

## 11. 댓글 말투 변환 (AI 연동)

### 요청 메서드 및 URL
```
POST {AI_SERVER_URL}/generate/comment
```

### 요청 예시
```json
{
  "text": "오늘도 야근이다..얼른 집가고 싶어!",
  "animal": "고양이"
}
```

### 응답 예시 (200 OK)
```json
{
  "message": "comment_creation_success",
  "data": {
    "text": "오늘도 야근이댜옹.. 집에 갈 수는 있는 걸까냥😿",
    "animal": "고양이"
  }
}
```

### 목적 및 설계 근거

- **목적**:  
  사용자가 작성한 댓글 내용을 받아서, 사용자 프로필에 기반한 동물 캐릭터의 말투로 변환하는 기능입니다.

- **설계 근거**:  
  요청은 간단한 텍스트와 동물 유형을 포함한 JSON 객체로 이루어지며, 응답은 변환된 댓글과 함께 성공적인 메시지를 반환합니다.

---

## 12. 댓글 삭제

### 요청 메서드 및 URL
```
DELETE /posts/{post_id}/comments/{comment_id}
```

### 요청 예시
```json
{}
```

### 응답 예시 (200 OK)
```json
{
  "message": "comment_deletion_success",
  "data": {
    "post_id": 1
  }
}
```

### 목적 및 설계 근거

- **목적**:  
  특정 게시물의 특정 댓글을 삭제하는 기능입니다.

- **설계 근거**:  
  댓글 작성자 본인만 삭제할 수 있도록 JWT 인증이 필요하며, 인증된 사용자 정보와 댓글 작성자의 일치 여부를 서버에서 검증합니다.

---

## 13. 일반 게시물 좋아요

### 요청 메서드 및 URL
```
POST /posts/{post_id}/postlikes
```

### 요청 예시
```json
{}
```

### 응답 예시 (200 OK)
```json
{
  "message": "post_like_success",
  "data": null
}
```

### 목적 및 설계 근거

- **목적**:  
  특정 게시글에 대해 사용자가 좋아요를 누르는 기능입니다.

- **설계 근거**:  
  좋아요를 생성하는 행동이므로 POST로 설계하였으며, 특정 게시글에 대한 좋아요를 의미하므로 URL에 post_id를 포함합니다. 사용자가 같은 게시물에 중복으로 좋아요를 누르지 않도록 합니다.

--- 
</details>

<details><summary><h2>이벤트 게시물 API</h2></summary>


## 1. 이벤트 상태 조회 
### ✅ 요청 메서드 및 URL
```
GET /event-weeks/status
```

---

### 📥 요청 예시
```http
GET /event-weeks/status
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "status": "신청",
  "time": "2025-06-18T23:59:59",
  "week": 2
}
```

---

### ❌ 응답 예시 (500 Internal Server Error)
```json
{
  "message": "internal_server_error",
  "data": null
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  이벤트의 현재 진행 상태(신청, 투표전, 투표중, 투표마감 후 등)와 관련된 주요 시간 정보를 제공하여, 클라이언트가 적절한 UI를 구성할 수 있도록 합니다.

- **설계 근거**:  
  상태별로 `status`와 해당 상태의 종료 또는 시작 시점을 나타내는 `time`을 함께 반환하여, 프론트엔드에서 남은 시간 표시나 상태별 분기 처리를 쉽게 할 수 있도록 설계하였습니다.


---

## 2. 이벤트 주제 조회
### ✅ 요청 메서드 및 URL
```
GET /event-weeks/topic/{week}
```

---

### 📥 요청 예시 (경로 변수)
```http
GET /event-weeks/topic/2
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "topic": "   "
}
```

---

### ❌ 응답 예시 (500 Internal Server Error)
```json
{
  "message": "internal_server_error",
  "data": null
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  특정 주차 이벤트의 주제를 조회하여, 사용자에게 이벤트 내용을 안내하거나 참여를 유도합니다.

- **설계 근거**:  
  주차별 이벤트 주제를 RESTful하게 조회할 수 있도록 경로 변수 `{week}`를 활용하였고, 단순 문자열 형태로 주제를 반환하여 프론트엔드에서 텍스트 표시가 용이하도록 설계하였습니다.


---

## 3. 이벤트 게시물 역대 이벤트랭킹 조회 (1~3등만)

### ✅ 요청 메서드 및 URL
```
GET /event-posts/rankings
```

---

### 📥 요청 예시
```http
GET /event-posts/rankings
```

---

### 📤 응답 예시 (200 OK)
```json
[
  {
    "week": 1,
    "topic": "동물의 극대노 모먼트",
    "endAt": "2025-06-19T14:00:00",
    "imageUrl": [
      "https://ds36vr51hmfa7.cloudfront.net/eba0125c-b9ae-4b22-9302-80c02ceabd2d.jpeg",
      "https://ds36vr51hmfa7.cloudfront.net/2cb815bd-a772-4f5d-8821-0360d27cc782.jpg",
      "https://ds36vr51hmfa7.cloudfront.net/ad6b91e7-23db-4db9-836b-dba5bec8317f.png"
    ]
  },
  {
    "week": 2,
    "topic": "2주차 주제",
    "endAt": "2025-06-24T13:49:59",
    "imageUrl": [
      "https://ds36vr51hmfa7.cloudfront.net/ad6b91e7-23db-4db9-836b-dba5bec8317f.png"
    ]
  }
]
```

---

### ❌ 응답 예시 (500 Internal Server Error)
```json
{
  "statusCode": 500,
  "message": "internal_server_error",
  "data": null
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  지금까지 진행된 모든 주차별 이벤트 게시물 중 1~3등 랭킹만 조회하여 이벤트 페이지에 노출, 사용자 관심과 참여도를 높입니다.

- **설계 근거**:  
  이벤트 게시물 랭킹을 한눈에 보여주기 위해 주차별로 상위 3개 게시물의 이미지 URL과 관련 정보를 배열 형태로 반환합니다. 단순 배열 형식을 사용하여 프론트엔드에서 자유롭게 순서대로 표시할 수 있도록 설계했습니다.

---

## 4. 이벤트 게시물 작성 여부 
### ✅ 요청 메서드 및 URL
```
GET /event-posts/applied
```

---

### 📥 요청 예시
```http
GET /event-posts/applied
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "hasApplied": true
}
```
또는
```json
{
  "hasApplied": false
}
```

---

### ❌ 응답 예시 (401 Unauthorized)
```json
{
  "statusCode": 401,
  "message": "Authentication failed: JWT expired at 2025-05-27T05:30:33Z.",
  "data": null
}
```

---

### ❌ 응답 예시 (500 Internal Server Error)
```json
{
  "statusCode": 500,
  "message": "internal_server_error",
  "data": null
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  사용자가 현재 이벤트에 참여(게시글 작성)했는지 여부를 빠르게 확인하여, 중복 참여 방지 및 UI 제어에 활용합니다.

- **설계 근거**:  
  인증된 사용자만 조회 가능하며, 단순 boolean 값(`hasApplied`)으로 응답해 프론트엔드가 쉽게 참여 여부를 판단하고 적절한 UI 피드백을 줄 수 있도록 설계했습니다.

---

## 5. 이벤트 게시물 생성
### ✅ 요청 메서드 및 URL
```
POST /event-posts
```

---

### 📥 요청 예시 (Request Body)
```json
{
  "imageUrl": "https://example.com/image.jpg"
}
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "message": "이벤트 게시물이 성공적으로 등록되었습니다.",
  "postId": 4
}
```

---

### ❌ 응답 예시 (401 Unauthorized)
```json
{
  "statusCode": 401,
  "message": "Authentication failed: JWT expired at 2025-05-27T05:30:33Z.",
  "data": null
}
```

---

### ❌ 응답 예시 (403 Forbidden)
```json
{
  "statusCode": 403,
  "message": "event_post_limit_exceeded",
  "data": null
}
```

---

### ❌ 응답 예시 (500 Internal Server Error)
```json
{
  "statusCode": 500,
  "message": "internal_server_error",
  "data": null
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  사용자가 이벤트 참여를 위해 이벤트 게시물을 작성할 수 있도록 하여, 이벤트 콘텐츠를 활성화합니다.

- **설계 근거**:  
  `imageUrl`은 필수 값으로 지정해 이벤트 게시물의 핵심 콘텐츠를 보장하며, 인증된 사용자만 작성 가능하도록 401 에러를 처리합니다. 또한, 이벤트 게시물 작성 제한을 초과할 경우 403 Forbidden 에러로 명확히 안내합니다.
---

## 6. 이벤트 게시물 좋아요
### ✅ 요청 메서드 및 URL
```
POST /event-posts/{eventPostId}/likes
```

---

### 📥 요청 예시 (경로 변수)
```http
POST /event-posts/4/likes
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "message": "like_success"
}
```

---

### ❌ 응답 예시 (500 Internal Server Error)
```json
{
  "statusCode": 500,
  "message": "internal_server_error",
  "data": null
}
```

---

### ❌ 응답 예시 (429 Too Many Requests)
```json
{
  "statusCode": 429,
  "message": "Too many Requests",
  "data": null
}
```

---

### ❌ 응답 예시 (503 Service Unavailable)
```json
{
  "statusCode": 503,
  "message": "Service Unavailable",
  "data": null
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  사용자가 마음에 드는 이벤트 게시물에 좋아요를 눌러 상호작용할 수 있게 하며, 투표 기반 순위에 영향을 줄 수 있도록 합니다.

- **설계 근거**:  
  Redis 등 캐시 기반 저장소를 활용하여 높은 트래픽 상황에서도 빠르게 좋아요 처리를 할 수 있도록 하며, 요청 과다 시 429 응답, 서비스 장애 시 503 응답을 통해 클라이언트가 적절히 대응할 수 있도록 설계하였습니다.
---

## 7. 주차별 이벤트 게시물 조회
### ✅ 요청 메서드 및 URL
```
GET /event-posts/{rankWeek}
```

---

### 📥 요청 예시 (경로 변수)
```http
GET /event-posts/2
```

---

### 📤 응답 예시 (200 OK)
```json
[
  {
    "postId": 2,
    "imageUrl": "https://ds36vr51hmfa7.cloudfront.net/eba0125c-b9ae-4b22-9302-80c02ceabd2d.jpeg",
    "nickname": "수정된냥냥이",
    "animalType": "cat",
    "profileImageUrl": null,
    "userId": 16,
    "likeCount": 71
  },
  {
    "postId": 3,
    "imageUrl": "https://ds36vr51hmfa7.cloudfront.net/ad6b91e7-23db-4db9-836b-dba5bec8317f.png",
    "nickname": "수정된냥냥이",
    "animalType": "cat",
    "profileImageUrl": null,
    "userId": 16,
    "likeCount": 41
  },
  {
    "postId": 1,
    "imageUrl": "https://ds36vr51hmfa7.cloudfront.net/ad6b91e7-23db-4db9-836b-dba5bec8317f.png",
    "nickname": "수정된냥냥이",
    "animalType": "cat",
    "profileImageUrl": null,
    "userId": 16,
    "likeCount": 28
  },
  {
    "postId": 5,
    "imageUrl": "https://ds36vr51hmfa7.cloudfront.net/2cb815bd-a772-4f5d-8821-0360d27cc782.jpg",
    "nickname": "냥졔씨",
    "animalType": "cat",
    "profileImageUrl": "https://ds36vr51hmfa7.cloudfront.net/85bffc3d-bfd4-463a-8605-152b91944172.jpeg",
    "userId": 22,
    "likeCount": 5
  },
  {
    "postId": 4,
    "imageUrl": "https://ds36vr51hmfa7.cloudfront.net/eba0125c-b9ae-4b22-9302-80c02ceabd2d.jpeg",
    "nickname": "수정된냥냥이",
    "animalType": "cat",
    "profileImageUrl": null,
    "userId": 16,
    "likeCount": 0
  }
]
```

---

### ❌ 응답 예시 (500 Internal Server Error)
```json
{
  "statusCode": 500,
  "message": "internal_server_error",
  "data": null
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  지난 이벤트 주차별로 등록된 게시물을 랭킹 순으로 조회하여, 사용자가 이전 이벤트 결과를 확인할 수 있도록 합니다.

- **설계 근거**:  
  `rankWeek`를 경로 변수로 받아 해당 주차의 이벤트 데이터를 조회하며, 정렬된 게시물 목록을 배열로 응답합니다. 이미지 URL, 닉네임, 좋아요 수 등의 정보를 포함하여 랭킹 UI에 활용할 수 있도록 설계했습니다.

---

## 8. 현재 진행중인 이벤트 게시물 조회
### ✅ 요청 메서드 및 URL
```
GET /event-posts/all
```

---

### 📥 요청 예시
```http
GET /event-posts/all
```

---

### 📤 응답 예시 (200 OK)
```json
[
  {
    "imageUrl": "https://ds36vr51hmfa7.cloudfront.net/2cb815bd-a772-4f5d-8821-0360d27cc782.jpg",
    "nickname": "냥졔씨",
    "animalType": "cat",
    "likeCount": 5,
    "postId": 5,
    "profileImageUrl": "https://ds36vr51hmfa7.cloudfront.net/85bffc3d-bfd4-463a-8605-152b91944172.jpeg",
    "userId": 22
  },
  {
    "imageUrl": "https://ds36vr51hmfa7.cloudfront.net/eba0125c-b9ae-4b22-9302-80c02ceabd2d.jpeg",
    "nickname": "수정된냥냥이",
    "animalType": "cat",
    "likeCount": 0,
    "postId": 4,
    "profileImageUrl": null,
    "userId": 16
  }
]
```

---

### ❌ 응답 예시 (500 Internal Server Error)
```json
{
  "statusCode": 500,
  "message": "internal_server_error",
  "data": null
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  현재 투표가 진행 중인 이벤트의 게시물들을 클라이언트에 제공하여 실시간 순위 확인 및 사용자 참여를 유도합니다.

- **설계 근거**:  
  Redis 캐시를 활용하여 성능을 최적화하고, 이미지 URL·닉네임·좋아요 수 등의 핵심 정보를 포함하여 클라이언트에서 실시간 이벤트 랭킹 UI에 바로 활용할 수 있도록 구성했습니다.
---

## 9. SSE 상단표시 정보 조회(Top 3 실시간 랭킹)
### ✅ 요청 메서드 및 URL
```
GET /event-posts/sse/top3
```

---

### 📥 요청 예시
```http
GET /event-posts/sse/top3
```

---

### 📤 응답 예시 (200 OK)
```http
event: top3-update
data: [
  {"postId": 4, "ranking": 1, "likeCount": 12},
  {"postId": 2, "ranking": 2, "likeCount": 9},
  {"postId": 7, "ranking": 3, "likeCount": 7}
]
```

---

### ❌ 응답 예시 (500 Internal Server Error)
```json
{
  "statusCode": 500,
  "message": "internal_server_error",
  "data": null
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  이벤트 투표 페이지 상단에 실시간으로 1~3위 게시물을 표시하여 사용자에게 투표 현황을 즉시 보여주고 흥미를 유도합니다.

- **설계 근거**:  
  SSE(Server-Sent Events)를 사용해 `event: top3-update` 형식으로 실시간 데이터 전송을 구현하였고, 각 게시물의 `postId`, 현재 `ranking`, `likeCount`만 간결하게 전달하여 클라이언트의 상단 랭킹 UI에 최적화하였습니다.

---

## 10. SSE 하단 표시 (좋아요 수 실시간 요약)
### ✅ 요청 메서드 및 URL
```
GET /event-posts/sse/summary
```

---

### 📥 요청 예시
```http
GET /event-posts/sse/summary
```

---

### 📤 응답 예시 (200 OK)
```http
event: like-update
data: [
  {"postId": 4, "likeCount": 12},
  {"postId": 2, "likeCount": 9},
  {"postId": 7, "likeCount": 7},
  {"postId": 11, "likeCount": 2}
]
```

---

### ❌ 응답 예시 (500 Internal Server Error)
```json
{
  "statusCode": 500,
  "message": "internal_server_error",
  "data": null
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  이벤트 투표 페이지 하단에 모든 게시물의 좋아요 수를 실시간으로 표시하여 사용자에게 전체 투표 현황을 보여주고, 투표 참여를 유도합니다.

- **설계 근거**:  
  `event: like-update` 이름의 SSE 이벤트로 전체 게시물의 `postId`와 `likeCount` 정보를 주기적으로 전송하여, 클라이언트에서 실시간 그래프나 목록 형태로 출력할 수 있도록 구성했습니다.

---

## 11. 최근 이벤트 게시물 3개 조회
### ✅ 요청 메서드 및 URL
```
GET /event-posts/recent-images
```

---

### 📥 요청 예시
```http
GET /event-posts/recent-images
```

---

### 📤 응답 예시 (200 OK)
```json
[
  "https://ds36vr51hmfa7.cloudfront.net/23972423-82e0-40f5-8793-5395f33484b0.jpeg",
  "https://ds36vr51hmfa7.cloudfront.net/f7168b27-ed1b-4368-8339-6ed5e940ff4f.png",
  "https://ds36vr51hmfa7.cloudfront.net/ef9caee9-716e-4c14-90dc-93456ac15df8.jpg"
]
```

---

### ❌ 응답 예시 (500 Internal Server Error)
```json
{
  "statusCode": 500,
  "message": "internal_server_error",
  "data": null
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  이번 주차 이벤트 게시물 중 최근 업로드된 3개의 이미지를 최신순으로 보여주어 사용자 주목도와 참여 유도.

- **설계 근거**:  
  프론트엔드에서 투표 UI 상단 혹은 갤러리 등에 활용할 수 있도록, 단순한 이미지 URL 배열로 최신 3건만 전달. 실시간성이 요구되지 않기 때문에 정기적인 조회로 충분함.


</details>

<details><summary><h2>회원, 마이페이지 API</h2></summary>

## 1. 회원페이지 - 다른 유저의 게시물 조회

### ✅ 요청 메서드 및 URL
```
GET /posts/user/{userId}?page={page}&size=10
```

---

### 📥 요청 예시
```http
GET /posts/user/1?page=0&size=10
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "content": [
    {
      "id": 165,
      "userId": 1,
      "nickname": "MeowUser",
      "profileImageUrl": "http://example.com/profile.jpg",
      "transformedContent": "냐하! 내 게시글에 좋아요 눌렀는지 확인하는 용도냥! ❤️ 다들 좋아요 눌러줬으면 좋겠다옹! ✨/ᐠ ˊᗜˋマ 🐾",
      "emotion": "happy",
      "postType": "cat",
      "thumbnailUrl": null,
      "commentCount": 0,
      "likeCount": 1,
      "createdAt": "2025-05-09 11:04:04",
      "updatedAt": "2025-05-09 11:04:04",
      "liked": true,
      "myPost": true
    },
    {
      "id": 175,
      "userId": 1,
      "nickname": "MeowUser",
      "profileImageUrl": "http://example.com/profile.jpg",
      "transformedContent": "냐하! 내 게시글에 좋아요 눌렀는지 확인하는 용도냥! ❤️ 다들 좋아요 눌러줬으면 좋겠다옹! ✨/ᐠ ˊᗜˋマ 🐾",
      "emotion": "happy",
      "postType": "cat",
      "thumbnailUrl": null,
      "commentCount": 0,
      "likeCount": 1,
      "createdAt": "2025-05-09 11:04:04",
      "updatedAt": "2025-05-09 11:04:04",
      "liked": true,
      "myPost": true
    }
  ],
  "currentPage": 0,
  "totalPages": 2,
  "totalElements": 18,
  "pageSize": 10,
  "last": false
}
```

---

### ❌ 응답 예시 (500 Internal Server Error)
```json
{
  "statusCode": 500,
  "message": "internal_server_error",
  "data": null
}
```

---

### ❌ 응답 예시 (401 Unauthorized)
```json
{
  "statusCode": 401,
  "message": "Authentication failed: JWT expired at 2025-05-27T05:30:33Z.",
  "data": null
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  다른 사용자의 회원 페이지(프로필)에서 해당 사용자가 작성한 게시글만 필터링해 보여줄 수 있도록 함.

- **설계 근거**:  
  `userId`로 타겟 유저의 게시물만 조회하며, 로그인한 사용자와 비교해 `myPost` 플래그를 포함함으로써 "내 글" 여부도 함께 식별 가능. 일반 게시물 리스트와 동일한 페이징 구조를 유지해 일관된 프론트 동작 보장.


---

## 2. 회원페이지 사용자 정보 상단 조회

### ✅ 요청 메서드 및 URL
```
GET /users/profile/{userId}
```

---

### 📥 요청 예시
```http
GET /users/profile/22
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "nickname": "패션킹",
  "animalType": "cat",
  "profileImageUrl": "https://...",
  "postCount": 12,
  "followerCount": 103,
  "followingCount": 101,
  "following": true,
  "currentUser": true
}
```

---

### ❌ 응답 예시 (500 Internal Server Error)
```json
{
  "statusCode": 500,
  "message": "internal_server_error",
  "data": null
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  회원 페이지 상단에 표시할 유저의 정보를 조회하여 프로필 요약, 팔로우 여부 등을 보여줍니다.

- **설계 근거**:  
  조회 대상 유저의 닉네임, 동물 타입, 프로필 이미지뿐 아니라 작성 게시물 수, 팔로워/팔로잉 수, `following`(팔로우 여부)와 `currentUser`(자기 페이지인지 여부) 정보를 함께 제공해 클라이언트의 조건부 UI 구성에 활용할 수 있도록 설계되었습니다.


---

## 3. 팔로잉 리스트 조회
### ✅ 요청 메서드 및 URL
```
GET /users/{userId}/followings?page={page}&size=20
```

---

### 📥 요청 예시
```http
GET /users/5/followings?page=0&size=20
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "content": [
    {
      "userId": 10,
      "nickname": "옹냥이",
      "postType": "cat",
      "profileImageUrl": "http://example.com/profile.jpg"
    },
    {
      "userId": 10,
      "nickname": "옹냥이",
      "postType": "cat",
      "profileImageUrl": "http://example.com/profile.jpg"
    }
  ],
  "currentPage": 0,
  "totalPages": 17,
  "totalElements": 162,
  "pageSize": 10,
  "last": false
}
```

---

### ❌ 응답 예시 (401 Unauthorized)
```json
{
  "statusCode": 401,
  "message": "Authentication failed: JWT expired at 2025-05-27T05:30:33Z.",
  "data": null
}
```

---

### ❌ 응답 예시 (500 Internal Server Error)
```json
{
  "statusCode": 500,
  "message": "internal_server_error",
  "data": null
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  사용자가 팔로우한 유저 목록을 마이페이지 또는 다른 유저의 프로필에서 조회할 수 있도록 합니다.

- **설계 근거**:  
  `userId`를 기준으로 해당 사용자의 팔로잉 목록을 페이지 단위로 조회하며, `nickname`, `postType`, `profileImageUrl` 정보를 포함해 미리보기 및 이동 UI 구성에 활용합니다.

---

## 4. 팔로워 리스트 조회

### ✅ 요청 메서드 및 URL
```
GET /users/{userId}/followers?page={page}&size=20
```

---

### 📥 요청 예시
```http
GET /users/5/followers?page=0&size=20
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "content": [
    {
      "userId": 10,
      "nickname": "옹냥이",
      "postType": "cat",
      "profileImageUrl": "http://example.com/profile.jpg"
    },
    {
      "userId": 10,
      "nickname": "옹냥이",
      "postType": "cat",
      "profileImageUrl": "http://example.com/profile.jpg"
    }
  ],
  "currentPage": 0,
  "totalPages": 17,
  "totalElements": 162,
  "pageSize": 10,
  "last": false
}
```

---

### ❌ 응답 예시 (401 Unauthorized)
```json
{
  "statusCode": 401,
  "message": "Authentication failed: JWT expired at 2025-05-27T05:30:33Z.",
  "data": null
}
```

---

### ❌ 응답 예시 (500 Internal Server Error)
```json
{
  "statusCode": 500,
  "message": "internal_server_error",
  "data": null
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  특정 사용자를 팔로우하고 있는 유저 목록을 마이페이지 또는 다른 사용자 페이지에서 조회할 수 있도록 합니다.

- **설계 근거**:  
  `userId` 기준으로 팔로워 목록을 페이지네이션하여 조회하며, 각 유저의 `nickname`, `postType`, `profileImageUrl` 정보 포함으로 리스트 및 프로필 접근 UI 구현을 용이하게 합니다.

---

## 5. 팔로잉 리스트 조회
### ✅ 요청 메서드 및 URL
```
GET /users/{userId}/followings?page={page}&size=20
```

---

### 📥 요청 예시
```http
GET /users/5/followings?page=0&size=20
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "content": [
    {
      "userId": 10,
      "nickname": "옹냥이",
      "postType": "cat",
      "profileImageUrl": "http://example.com/profile.jpg"
    },
    {
      "userId": 10,
      "nickname": "옹냥이",
      "postType": "cat",
      "profileImageUrl": "http://example.com/profile.jpg"
    }
  ],
  "currentPage": 0,
  "totalPages": 17,
  "totalElements": 162,
  "pageSize": 10,
  "last": false
}
```

---

### ❌ 응답 예시 (401 Unauthorized)
```json
{
  "statusCode": 401,
  "message": "Authentication failed: JWT expired at 2025-05-27T05:30:33Z.",
  "data": null
}
```

---

### ❌ 응답 예시 (500 Internal Server Error)
```json
{
  "statusCode": 500,
  "message": "internal_server_error",
  "data": null
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  사용자가 팔로우한 유저 목록을 마이페이지 또는 다른 유저의 프로필에서 조회할 수 있도록 합니다.

- **설계 근거**:  
  `userId`를 기준으로 해당 사용자의 팔로잉 목록을 페이지 단위로 조회하며, `nickname`, `postType`, `profileImageUrl` 정보를 포함해 미리보기 및 이동 UI 구성에 활용합니다.


---

## 6. 회원 정보수정 페이지 - 유저 정보 조회
### ✅ 요청 메서드 및 URL
```
GET /users/edit-profile
```

---

### 📥 요청 예시
```http
GET /users/edit-profile
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "nickname": "옹냥이",
  "profileImageUrl": "http://example.com/profile.jpg",
  "postType": "cat"
}
```

---

### ❌ 응답 예시 (401 Unauthorized)
```json
{
  "statusCode": 401,
  "message": "Authentication failed: JWT expired at 2025-05-27T05:30:33Z.",
  "data": null
}
```

---

### ❌ 응답 예시 (500 Internal Server Error)
```json
{
  "statusCode": 500,
  "message": "internal_server_error",
  "data": null
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  회원 정보 수정 페이지에서 유저의 현재 닉네임과 프로필 이미지를 미리 보여줘 편집 편의성을 제공합니다.

- **설계 근거**:  
  로그인한 사용자 본인의 정보를 조회하는 API로, `nickname`, `profileImageUrl`, `postType` 정보만 제공해 최소한의 데이터 전송과 간단한 UI 구성을 지원합니다.


---

## 7. 회원정보 수정
### ✅ 요청 메서드 및 URL
```
PATCH /users
```

---

### 📥 요청 예시
```json
{
  "nickname": "startup",
  "profileImageUrl": "https://image.kr/img.jpg",
  "postType": "cat"
}
```

---

### 📤 응답 예시 (200 OK)
```json
{}
```

---

### ❌ 응답 예시 (401 Unauthorized)
```json
{
  "statusCode": 401,
  "message": "Authentication failed: JWT expired at 2025-05-27T05:30:33Z.",
  "data": null
}
```

---

### ❌ 응답 예시 (409 Conflict)
```json
{
  "statusCode": 409,
  "message": "duplicate_nickname",
  "data": null
}
```

---

### ❌ 응답 예시 (500 Internal Server Error)
```json
{
  "statusCode": 500,
  "message": "internal_server_error",
  "data": null
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  로그인한 사용자가 닉네임, 프로필 이미지, 동물 유형(postType) 등의 회원 정보를 수정할 수 있도록 합니다.

- **설계 근거**:  
  부분 수정 가능하도록 PATCH 메서드를 사용하며, 중복 닉네임 발생 시 409 Conflict 상태로 처리해 사용자에게 명확한 피드백을 제공합니다.



---

## 8. 닉네임 중복 확인
### ✅ 요청 메서드 및 URL
```
GET /users/check-nickname?nickname={nickname}
```

---

### 📥 요청 예시
```http
GET /users/check-nickname?nickname=meowUser
```

---

### 📤 응답 예시 (200 OK)
```json
true
```
또는
```json
false
```

---

### ❌ 응답 예시 (401 Unauthorized)
```json
{
  "statusCode": 401,
  "message": "Authentication failed: JWT expired at 2025-05-27T05:30:33Z.",
  "data": null
}
```

---

### ❌ 응답 예시 (500 Internal Server Error)
```json
{
  "statusCode": 500,
  "message": "internal_server_error",
  "data": null
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  회원가입 또는 닉네임 변경 시 사용자가 입력한 닉네임이 이미 존재하는지 확인해 중복을 방지합니다.

- **설계 근거**:  
  간단한 boolean 응답(true/false)으로 중복 여부를 명확히 전달하며, 인증이 필요한 API로 인증 실패 시 401 상태 반환합니다.


---

</details>

<details><summary><h2>채팅 API</h2></summary>

## 1. 채팅방 정보 조회

### ✅ 요청 메서드 및 URL
```
GET /chat/chatrooms
```

---

### 📥 요청 예시
```http
GET /chat/chatrooms
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "id": 1,
  "title": "동물톡톡"
}
```

---

### ❌ 응답 예시 (401 Unauthorized)
```json
{
  "statusCode": 401,
  "message": "Authentication failed: JWT expired at 2025-05-27T05:30:33Z.",
  "data": null
}
```

---

### ❌ 응답 예시 (500 Internal Server Error)
```json
{
  "statusCode": 500,
  "message": "internal_server_error",
  "data": null
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  채팅방 페이지 진입 시 필요한 채팅방 식별자(`id`)와 사용자에게 표시할 채팅방 이름(`title`) 정보를 제공합니다.

- **설계 근거**:  
  채팅방 관련 기능(메시지 전송, 채팅 내역 조회 등)에서 공통으로 참조할 수 있도록 채팅방 메타 정보를 단일 API로 제공하며, 인증이 필요한 보호된 리소스로 설계됩니다.

---

## 2. 채팅방 메세지 조회
### ✅ 요청 메서드 및 URL
```
GET /chat/{chatroomId}?page={page}&size=10
```

---

### 📥 요청 예시
```http
GET /chat/1?page=0&size=10
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "content": [
    {
      "chatroomId": 1,
      "senderId": "5",
      "senderNickname": "수정된 냥냥이",
      "senderProfileImage": "",
      "animalType": "cat",
      "message": "졸리다냥",
      "timestamp": "2025-07-03T14:45:00"
    }
  ],
  "currentPage": 0,
  "totalPages": 1,
  "totalElements": 1,
  "pageSize": 10,
  "isLast": true
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  채팅방 진입 시 기존 대화 내용을 불러와 사용자 간의 이전 메시지를 확인할 수 있도록 합니다.

- **설계 근거**:  
  페이지네이션(`page`, `size`)을 활용해 무한 스크롤 또는 과거 메시지 조회에 최적화되도록 설계되었으며, 각 메시지는 전송자 정보와 시간 정보를 포함하여 UI 구성에 필요한 요소를 제공합니다.



---

## 3. WebSocket 연결

### ✅ 연결 엔드포인트
```
WebSocket 연결: {server-domain}/ws/chat
```

---

### 📥 연결 요청 시 요구사항
- **헤더 필수**: `Authorization: Bearer {access_token}`
- **인증 방식**:  
  WebSocket 핸드셰이크 과정에서 **Interceptor**가 JWT를 검증하여  
  인증된 사용자 ID를 **WebSocket 세션에 저장**합니다.
- **연결 후**:  
  이후 채팅 메시지를 보낼 때마다 별도로 JWT를 포함할 필요 없음

---


### 💡 목적 및 설계 근거

- **목적**:  
  채팅방 진입 시 WebSocket을 통해 서버와의 실시간 연결을 맺고,  
  이후 사용자 인증된 상태로 메시지를 송수신할 수 있도록 합니다.

- **설계 근거**:  
  최초 연결 시에만 JWT 인증을 수행하고 세션에 사용자 정보를 저장하여,  
  이후 메시지 송수신 시에는 별도 인증이 필요 없도록 처리하여 효율성 및 보안을 동시에 확보합니다.

---

## 4. 메시지 전송 (STOMP)
### ✅ 메시지 전송 (STOMP)
```
SEND /pub/chat.send
```

---

### 📥 전송 메시지 예시
```json
{
  "chatroomId": 1,
  "animalType": "cat",
  "message": "졸리다"
}
```

---

### 📤 수신 채널
```
SUBSCRIBE /sub/chat/room/{chatroomId}
```

---

### 💬 메시지 설명

- **chatroomId**: 메시지를 보낼 채팅방 ID (예: 1)
- **animalType**: 사용자의 동물 유형  
  _(예: `"cat"`, `"dog"`, `"hamster"` — 기타는 추후 확장 예정)_
- **message**: 실제 전송할 채팅 메시지 텍스트

---

### 💡 목적 및 설계 근거

- **목적**:  
  사용자가 WebSocket 연결 이후 특정 채팅방에 메시지를 전송할 수 있도록 합니다.

- **설계 근거**:  
  STOMP 프로토콜 기반으로 `SEND` 명령어를 통해 메시지를 `/pub/chat.send`로 발행하면,  
  서버는 해당 `chatroomId`에 대응하는 구독 채널(`/sub/chat/room/{chatroomId}`)로 메시지를 브로드캐스트합니다.

> 📌 메시지 전송 시 JWT는 필요하지 않습니다.  
> WebSocket 연결 시 인증된 사용자 정보가 세션에 저장되어 있기 때문입니다.
---
## 5. 메시지 수신 (STOMP)
### ✅ 메시지 수신 (STOMP)
```
SUBSCRIBE /sub/chatroom.{chatroomId}
```

---

### 📥 구독 예시
```http
SUBSCRIBE /sub/chatroom.1
```

---

### 📤 수신 메시지 포맷
```json
{
  "chatroomId": 1,
  "senderId": "5",
  "senderNickname": "수정된 냥냥이",
  "senderProfileImage": "",
  "animalType": "cat",
  "message": "졸리다냥",
  "timestamp": "2025-07-03T14:45:00"
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  채팅방에 참여한 사용자가 실시간으로 메시지를 수신받아 화면에 표시할 수 있도록 합니다.

- **설계 근거**:  
  사용자는 채팅방 진입 시 해당 채널(`/sub/chatroom.{chatroomId}`)을 구독함으로써,  
  동일 채팅방의 메시지를 실시간으로 받아볼 수 있습니다.

> ⚠️ 서버는 `SEND /pub/chat.send`로부터 수신된 메시지를 이 채널로 **broadcast**합니다.


---
## 6. 채팅방 인원 수신 (STOMP)
### ✅ 메시지 수신 (STOMP)
```
SUBSCRIBE /sub/chatroom.{chatroomId}.participants
```

---

### 📥 구독 예시
```http
SUBSCRIBE /sub/chatroom.1.participants
```

---

### 📤 수신 메시지 예시
```json
{
  "chatroomId": 1,
  "participantCount": 17
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  채팅방에 현재 접속 중인 실시간 참여자 수를 사용자에게 표시합니다.

- **설계 근거**:  
  채팅방 페이지 진입 시 해당 채널(`/sub/chatroom.{chatroomId}.participants`)을 구독하면,  
  입장/퇴장 시 자동으로 인원 수 업데이트를 실시간으로 받아볼 수 있습니다.

> 💡 이 정보는 화면 상단 또는 UI 요소에 **"현재 참여 중인 인원 수"**를 표시하는 데 사용됩니다.

---
</details>


