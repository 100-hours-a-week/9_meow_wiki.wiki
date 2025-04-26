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

**회원가입 API**

- **URL**: `/users`
- **Method**: `POST`

#### ✅ 요청 예시
```json
{
  "email": "test@startupcode.kr",
  "password": "test1234",
  "nickname": "startup",
  "animal_type": "cat",
  "profile_image_url": "https://image.kr/img.jpg"
}
```

#### 📥 요청 파라미터

| 필드명              | 타입     | 필수 | 설명                     |
|---------------------|----------|------|--------------------------|
| email               | String   | ✅   | 사용자 이메일             |
| password            | String   | ✅   | 비밀번호                  |
| nickname            | String   | ✅   | 닉네임                    |
| animal_type         | String   | ✅   | 동물 타입                 |
| profile_image_url   | String   | ❌   | 프로필 이미지 URL         |

#### 📤 응답 예시

- **201 Created**
```json
{
  "message": "register_success",
  "data": {
    "user_id": 1
  }
}
```

- **400 Bad Request**
```json
{
  "message": "invalid_request",
  "data": null
}
```

- **409 Conflict**
```json
{
  "message": "duplicate_nickname",
  "data": null
}
```

- **500 Internal Server Error**
```json
{
  "message": "internal_server_error",
  "data": null
}
```

#### 목적과 설계근거
이 API는 신규 사용자가 시스템에 가입할 수 있도록 합니다. 사용자 이메일, 비밀번호, 닉네임, 동물 타입을 필수로 받고, 프로필 이미지 URL을 선택적으로 받을 수 있습니다. 이메일과 비밀번호는 기본적인 사용자 인증 정보를 제공하며, 닉네임과 동물 타입은 사용자 프로필을 구체화하는 데 사용됩니다. 프로필 이미지는 사용자가 선택할 수 있는 항목으로, 기본적인 프로필 설정을 마친 후 사용자에게 더 개인적인 경험을 제공하기 위한 부분입니다.

**카카오 로그인 - 인가 URL 요청**

- **URL**: `/auth/url`
- **Method**: `GET`

#### ✅ 응답 예시
```text
https://kauth.kakao.com/oauth/authorize?response_type=code&client_id=${REST_API_KEY}&redirect_uri=${REDIRECT_URI}
```

#### 목적과 설계근거
이 API는 카카오 OAuth 로그인 플로우에서 인가 요청 URL을 프론트가 직접 만들지 않고 백엔드에서 생성하여 전달함으로써, 클라이언트에 중요한 설정 값(예: REST API KEY, 리다이렉트 URI 등)이 노출되지 않도록 보호할 수 있습니다.

---

**카카오 로그인 - 사용자 인증 요청 (Redirect)**

- **URL**: 
```
https://kauth.kakao.com/oauth/authorize
?response_type=code
&client_id=${REST_API_KEY}
&redirect_uri=${REDIRECT_URI}
```
- **Method**: `GET`

#### 📤 응답 예시 (302 Redirect)
```text
Location: ${REDIRECT_URI}?code=${AUTHORIZE_CODE}
```

#### 💡 목적
사용자가 카카오 계정을 통해 로그인할 수 있도록 카카오 인증 페이지로 리다이렉트하는 기능을 합니다. 인증이 완료되면, 카카오는 인가 코드 (Authorization Code)를 애플리케이션의 redirect_uri로 전달합니다. 이는 이후 액세스 토큰 발급 요청의 기반이 되며, OAuth 2.0 인증 플로우 중 첫 번째 단계에 해당합니다.

---

**카카오 로그인 - 토큰 요청**

- **URL**: `https://kauth.kakao.com/oauth/token`
- **Method**: `POST`

#### ✅ 요청 예시 (x-www-form-urlencoded)
```json
{
  "grant_type": "authorization_code",
  "client_id": "clientId",
  "code": "code"
}
```

#### 📤 응답 예시 (200 OK)
```json
{
  "token_type": "bearer",
  "access_token": "${ACCESS_TOKEN}",
  "expires_in": 43199,
  "refresh_token": "${REFRESH_TOKEN}",
  "refresh_token_expires_in": 5184000
}
```

- **400 Bad Request**
```json
{ "error": "invalid_request" }
```

- **401 Unauthorized**
```json
{ "error": "unauthorized_client" }
```

- **500 Internal Server Error**
```json
{ "error": "server_error" }
```

#### 목적과 설계근거
이 API는 카카오 로그인 요청을 통해 전달받은 인가 코드를 이용하여, 액세스 토큰 및 리프레시 토큰을 발급받기 위한 목적입니다. OAuth 2.0 표준 프로세스의 2단계에 해당하며, 인가 코드를 액세스 토큰으로 교환하는 흐름입니다. `grant_type`은 고정적으로 `"authorization_code"`를 사용하며, `client_id`는 카카오 디벨로퍼스에서 발급받은 REST API 키입니다.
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
  "data": [
    {
      "id": 101,
      "userId": 1,
      "username": "냔옹",
      "profile_url": "https://example.com/image.jpg",
      "title": "화창한 날씨",
      "transformed_content": "기분이 좋다냥",
      "emotion": "행복",
      "post_type": "고양이",
      "image_url": "https://example.com/image.jpg",
      "like_count": 23,
      "comment_count": 5,
      "view_count": 102,
      "is_liked": true,
      "created_at": "2025-04-15T09:00:00Z",
      "updated_at": "2025-04-15T11:00:00Z"
    }
  ]
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  이 API는 모든 게시물을 조회하는 기능을 제공합니다. 사용자는 최신 게시글을 타임라인처럼 확인할 수 있으며, 커뮤니티 전체의 흐름을 쉽게 파악할 수 있습니다.

- **설계 근거**:  
  GET 메서드를 통해 서버로부터 데이터를 조회하며, 무한 스크롤 UI에 대응하기 위해 `page` 기반 페이징 방식을 채택했습니다. 클라이언트는 처음 요청 시 `page=0`부터 시작하여, 이후 스크롤 시점마다 page 값을 증가시키며 데이터를 추가로 요청합니다. 콘텐츠 미리보기를 위해 `content`는 100자까지만 반환되며, 각 게시물에는 id, user 정보, 제목, 감정, 좋아요 수, 댓글 수, 조회 수, 생성일시 등이 포함됩니다.

---

##  2. 게시물 동물별 조회

### ✅ 요청 메서드 및 URL
```
GET /posts?post_type={post_type}&page={page}&size=10
```

---

### 📥 요청 예시 (쿼리 파라미터)
```http
GET /posts?post_type=고양이&page=0&size=10
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "message": "get_posts_success",
  "data": [
    {
      "id": 101,
      "userId": 1,
      "username": "냔옹",
      "profile_url": "https://example.com/image.jpg",
      "title": "화창한 날씨",
      "transformed_content": "기분이 좋다냥",
      "emotion": "행복",
      "post_type": "고양이",
      "image_url": "https://example.com/image.jpg",
      "like_count": 23,
      "comment_count": 5,
      "view_count": 102,
      "is_liked": true,
      "created_at": "2025-04-15T09:00:00Z",
      "updated_at": "2025-04-15T11:00:00Z"
    }
  ]
}
```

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

### 📥 요청 예시
```http
GET /posts/101
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "message": "get_posts_success",
  "data": {
    "id": 101,
    "userId": 1,
    "username": "냔옹",
    "profile_url": "https://example.com/image.jpg",
    "title": "화창한 날씨",
    "content": "기분이 좋아",
    "transformed_content": "기분이 좋다냥",
    "emotion": "행복",
    "post_type": "고양이",
    "image_url": "https://example.com/image.jpg",
    "like_count": 23,
    "comment_count": 5,
    "view_count": 102,
    "is_liked": true,
    "created_at": "2025-04-15T09:00:00Z",
    "updated_at": "2025-04-15T11:00:00Z"
  }
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  사용자가 특정 게시물의 세부 내용을 확인할 수 있도록 상세 정보를 제공합니다. 커뮤니티에서 관심 있는 게시물에 대한 이해를 돕고, 이후 댓글 작성, 좋아요 등의 인터랙션으로 이어지게 합니다.

- **설계 근거**:  
  이 API는 특정 게시물의 상세 정보를 조회하는 기능을 제공합니다. 사용자가 선택한 게시물의 상세 내용을 보기 위해 필요한 모든 정보를 제공합니다.post_id는 게시물의 고유 식별자로, URI 경로에서 변수로 사용되어 해당 게시물의 세부 정보를 조회하는 데 사용됩니다.게시물의 상세 정보에는 게시물 ID, 제목, 내용, 작성자 정보(userId), 감정(emotion), 동물 타입(post_type), 좋아요 수, 댓글 수, 조회 수, 작성/수정 일시 등의 정보가 포함되어야 합니다. 이때 게시물 내용인 content는 미리보기로 
보여지므로 100자만 불러오도록 설계하였습니다.


---

## 4. 게시물 댓글 상세 조회

### ✅ 요청 메서드 및 URL
```
GET /posts/{post_id}/comments?page={page}&size=20
```

---

### 📥 요청 예시
```http
GET /posts/101/comments?page=0&size=20
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "message": "get_comments_success",
  "data": [
    {
      "id": 101,
      "username": "냔옹",
      "profile_url": "https://example.com/image.jpg",
      "content": "기분이 좋아"
    }
  ]
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  특정 게시물에 작성된 댓글들을 조회하는 기능을 제공합니다. 댓글을 통해 사용자 간의 의견 교류를 활성화하고, 커뮤니티 참여도를 높입니다.

- **설계 근거**:  
  페이징 파라미터(`page`, `size`)를 통해 한 번에 많은 댓글을 불러오지 않고 점진적으로 로딩할 수 있어 클라이언트와 서버 리소스를 절약합니다. 무한 스크롤 방식의 UX에도 적합한 구조입니다.

---

## 5. 팔로우한 사용자의 게시글 조회

### ✅ 요청 메서드 및 URL
```
GET /posts/following?page={page}&size=10
```

---

### 📥 요청 예시
```http
GET /posts/following?page=0&size=10
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "message": "get_posts_success",
  "data": [
    {
      "id": 101,
      "userId": 1,
      "username": "냔옹",
      "profile_url": "https://example.com/image.jpg",
      "title": "화창한 날씨",
      "content": "기분이 좋아",
      "fixed_content": "기분이 좋다냥",
      "emotion": "행복",
      "post_type": "고양이",
      "image_url": "https://example.com/image.jpg",
      "like_count": 23,
      "comment_count": 5,
      "view_count": 102,
      "is_liked": true,
      "created_at": "2025-04-15T09:00:00Z",
      "updated_at": "2025-04-15T11:00:00Z"
    }
  ]
}
```

---

### 💡 목적 및 설계 근거

- **목적**:  
  로그인한 사용자가 팔로우한 사용자들의 게시글만 필터링해서 보여주는 기능입니다. 사용자의 관심 기반으로 콘텐츠를 선별하여 더 개인화된 피드를 제공합니다.

- **설계 근거**:  
  토큰 인증을 통해 현재 로그인한 사용자를 식별하고, 해당 사용자의 팔로우 목록을 기준으로 게시글을 필터링합니다. 페이징 처리로 목록을 효율적으로 불러옵니다.

---

## 6. 게시물 작성

### ✅ 요청 메서드 및 URL
```
POST /posts
```

---

### 📥 요청 예시
```json
{
  "title": "화창한 날씨",
  "content": "기분이 좋아",
  "emotion": "행복",
  "post_type": "고양이",
  "image_url": "https://example.com/image.jpg"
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

### 💡 목적 및 설계 근거

- **목적**:  
  사용자가 새로운 게시물을 작성할 수 있도록 하는 기능입니다. 글 작성 후 다른 사용자의 피드에 게시되며, 감정 표현과 이미지 포함 등 다양한 방식으로 자신을 표현할 수 있습니다.

- **설계 근거**:  
  필수 필드와 선택 필드를 명확히 구분하여 유연한 데이터 입력을 허용합니다. 사용자 인증을 기반으로 하여 보안성과 개인화된 콘텐츠 제공을 함께 고려했습니다.


---

## 7. 게시글 말투 변환 (AI 연동)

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

### 💡 목적 및 설계 근거

- **목적**:  
  사용자가 입력한 게시글 내용을 AI 서버에서 해당 동물의 말투와 감정 상태에 맞게 자동 변환하여, 캐릭터화된 말투로 표현된 콘텐츠를 제공합니다.

- **설계 근거**:  
  감정(emotion)과 동물 유형(post_type)을 기반으로 변환된 문장을 통해 몰입도 높은 사용자 경험을 유도합니다. 콘텐츠 캐릭터화로 커뮤니티 특성 강화 및 일관된 사용자 경험을 설계합니다.

---

## 8. 게시글 수정

### 요청 메서드 및 URL
```
PUT /posts/{post_id}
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
  "message": "post_recreation_success",
  "data": {
    "post_id": 1
  }
}
```

### 목적 및 설계 근거

- **목적**:  
  사용자가 작성한 게시글의 내용을 수정하는 기능입니다. 게시물의 고유 특성을 반영한 AI 말투도 함께 관리할 수 있도록 설계되어 있습니다.

- **설계 근거**:  
  사용자는 자신의 게시물만 수정할 수 있어야 하므로, JWT 인증 토큰을 통해 사용자 식별 및 권한 검사를 수행합니다.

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


## 1. 이벤트 게시물 역대 이벤트 랭킹 조회 (1~3등만)

### ✅ 요청 메서드 및 URL
```
GET /event-posts/rankings
```

---

### 📥 요청 예시 (쿼리 파라미터)
```http
GET /event-posts/rankings?type=weekly-banner
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "message": "success",
  "data": [
    {
      "id": 101,
      "user_id": 1,
      "image_url": "https://example.com/image.jpg",
      "like_count": 152,
      "rank": 1,
      "rank_week": 202516,
      "created_at": "2025-04-08T09:00:00Z"
    },
    {
      "id": 103,
      "user_id": 2,
      "image_url": "https://example.com/image2.jpg",
      "like_count": 147,
      "rank": 2,
      "rank_week": 202516,
      "created_at": "2025-04-07T10:30:00Z"
    },
    {
      "id": 110,
      "user_id": 4,
      "image_url": "https://example.com/image3.jpg",
      "like_count": 130,
      "rank": 3,
      "rank_week": 202516,
      "created_at": "2025-04-06T12:15:00Z"
    }
  ]
}
```

---

### 💡 목적 및 설계 근거

- **목적**: 이벤트 페이지에 표시될 지금껏 진행된 모든 주차별 이벤트 게시물 랭킹을 조회하여, 1등부터 3등까지의 정보를 제공합니다. 
  - `type=weekly-banner`: 지난주 이벤트 Top 3를 보여주며, 메인 페이지 배너로 사용됩니다.
  - `type=weekly-history`: 전체 주차별 이벤트 Top 3를 보여주며, 이벤트 페이지에서 사용할 수 있습니다.

- **설계 근거**: URL 경로는 일관되게 유지하고, `type` 파라미터로 랭킹 종류를 구분하여 응답을 제공합니다. `weekly-banner`는 지난주 Top 3를, `weekly-history`는 역대 주차별 Top 3를 반환합니다.

---

## 2. 이벤트 게시물 생성

### ✅ 요청 메서드 및 URL
```
POST /event-posts
```

---

### 📥 요청 예시 (Body)
```json
{
  "image_url": "https://example.com/image.jpg"
}
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "message": "event_post_created",
  "data": {
    "event_post_id": 42
  }
}
```

---

### 💡 목적 및 설계 근거

- **목적**: 사용자가 이벤트 게시물을 생성할 수 있도록 하며, `image_url`을 필수로 받습니다.
- **설계 근거**: 이벤트 게시물은 `event-posts` 테이블에 따로 관리되며, 이를 통해 이벤트 참여자만의 게시물 랭킹 및 통계를 집계할 수 있습니다. 인증이 필요하여 JWT 토큰을 통한 사용자 인증을 요구합니다.

---

## 3. 이벤트 게시물 좋아요

### ✅ 요청 메서드 및 URL
```
POST /event-posts/{event_post_id}/likes
```

---

### 📥 요청 예시 (Body)
```json
{}
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "message": "event_posts_likes_success",
  "data": null
}
```

---

### 💡 목적 및 설계 근거

- **목적**: 이벤트 게시물에 좋아요를 누르기 위한 기능입니다.
- **설계 근거**: 좋아요를 눌렀을 때 서버 리소스가 변경되므로 POST 방식으로 처리됩니다. 인증된 사용자뿐만 아니라 비회원도 좋아요를 누를 수 있습니다.

---

## 4. 주차별 이벤트 게시물 조회

### ✅ 요청 메서드 및 URL
```
GET /event-posts?rank_week={rank_week}
```

---

### 📥 요청 예시 (쿼리 파라미터)
```http
GET /event-posts?rank_week=202516
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "message": "success",
  "data": {
    "page": 1,
    "size": 10,
    "event_posts": [
      {
        "id": 42,
        "user_id": 1,
        "rank": 1,
        "image_url": "https://example.com/image1.jpg",
        "like_count": 150,
        "created_at": "2025-04-17T10:32:00Z"
      },
      {
        "id": 43,
        "user_id": 2,
        "rank": 2,
        "image_url": "https://example.com/image2.jpg",
        "like_count": 120,
        "created_at": "2025-04-16T12:15:00Z"
      },
      {
        "id": 44,
        "user_id": 3,
        "rank": 3,
        "image_url": "https://example.com/image3.jpg",
        "like_count": 100,
        "created_at": "2025-04-15T14:20:00Z"
      }
    ]
  }
}
```

---

### 💡 목적 및 설계 근거

- **목적**: 주차별로 이벤트 게시물 랭킹을 조회하여 사용자가 과거 이벤트 히스토리를 확인할 수 있도록 합니다.
- **설계 근거**: `rank_week` 파라미터를 사용하여 특정 주차의 이벤트 게시물을 랭킹 순으로 조회하며, `page`와 `size` 파라미터로 무한 스크롤을 지원합니다.

---

## 5. 현재 진행중인 이벤트 게시물 조회

### ✅ 요청 메서드 및 URL
```
GET /event-posts?page=1&size=9
```

---

### 📥 요청 예시 (쿼리 파라미터)
```http
GET /event-posts?page=1&size=9
```

---

### 📤 응답 예시 (200 OK)
```json
{
  "message": "success",
  "data": {
    "page": 1,
    "size": 10,
    "event_posts": [
      {
        "id": 42,
        "user_id": 1,
        "image_url": "https://example.com/image1.jpg",
        "like_count": 150,
        "created_at": "2025-04-17T10:32:00Z"
      },
      {
        "id": 43,
        "user_id": 2,
        "image_url": "https://example.com/image2.jpg",
        "like_count": 120,
        "created_at": "2025-04-16T12:15:00Z"
      },
      {
        "id": 44,
        "user_id": 3,
        "image_url": "https://example.com/image3.jpg",
        "like_count": 100,
        "created_at": "2025-04-15T14:20:00Z"
      }
    ]
  }
}
```

---

### 💡 목적 및 설계 근거

- **목적**: 현재 진행 중인 이벤트 게시물을 조회하여 실시간으로 이벤트 참여 작품을 확인할 수 있도록 합니다.
- **설계 근거**: 현재 주차의 게시물만 조회하기 위해 `rank_week` 파라미터 없이 호출되며, 시스템 내부적으로 현재 날짜를 기준으로 필터링됩니다.
</details>

<details><summary><h2>마이페이지 API</h2></summary>

## 1. 해당 유저의 게시물 조회

### ✅ 요청 메서드 및 URL
```
GET /posts/?userid={user_id}&page={page}&size=10
```

### 📥 요청 예시 (쿼리 파라미터)
```http
GET /posts/?userid=1&page=0&size=10
```

### 📤 응답 예시 (200 OK)
```json
{
  "message": "get_posts_success",
  "data": [
    {
      "id": 101,
      "userId": 1,
      "username": "냔옹",
      "profile_url": "https://example.com/image.jpg",
      "title": "화창한 날씨",
      "transformed_content": "기분이 좋다냥",
      "emotion": "행복",
      "post_type": "고양이",
      "image_url": "https://example.com/image.jpg",
      "like_count": 23,
      "comment_count": 5,
      "view_count": 102,
      "created_at": "2025-04-15T09:00:00Z",
      "updated_at": "2025-04-15T11:00:00Z"
    }
  ]
}
```

### 💡 목적 및 설계 근거

- **목적**: 사용자가 마이페이지에서 본인 또는 다른 사용자가 작성한 게시물을 조회할 수 있도록 합니다.
- **설계 근거**: `userid`를 URL 파라미터로 받아 특정 사용자의 게시물만 조회합니다. 게시물은 페이지네이션을 통해 반환되어 무한스크롤 형식으로 표시됩니다. `page`, `size`는 페이징 처리를 위해 사용됩니다.

---

## 2. 마이페이지 사용자 정보 상단 조회

### ✅ 요청 메서드 및 URL
```
GET /users/profile?userid={user_id}
```

### 📥 요청 예시 (쿼리 파라미터)
```http
GET /users/profile?userid=1
```

### 📤 응답 예시 (200 OK)
```json
{
  "nickname": "패션킹",
  "animalType": "강아지",
  "profileImageUrl": "https://...",
  "postCount": 12,
  "followerCount": 103,
  "followingCount": 101,
  "is_following": 1
}
```

### 💡 목적 및 설계 근거

- **목적**: 마이페이지 상단에 사용자 정보(닉네임, 동물 유형, 프로필 이미지 등)를 보여주기 위해 해당 정보를 조회합니다.
- **설계 근거**: 사용자가 마이페이지를 조회할 때, 팔로우 여부(`is_following`)와 같은 정보도 함께 제공하여 UI 상에서 팔로우 버튼 상태를 즉시 반영할 수 있도록 합니다.

---

## 3. 마이페이지 사용자 정보 하단 오른쪽 조회

### ✅ 요청 메서드 및 URL
```
GET /users/events?userid={user_id}&page={page}&size=6
```

### 📥 요청 예시 (쿼리 파라미터)
```http
GET /users/events?userid=1&page=0&size=6
```

### 📤 응답 예시 (200 OK)
```json
{
  "message": "success",
  "data": {
    "page": 1,
    "size": 10,
    "event_posts": [
      {
        "id": 42,
        "user_id": 1,
        "rank": 1,
        "image_url": "https://example.com/image1.jpg",
        "like_count": 150,
        "created_at": "2025-04-17T10:32:00Z"
      },
      {
        "id": 43,
        "user_id": 2,
        "rank": 2,
        "image_url": "https://example.com/image2.jpg",
        "like_count": 120,
        "created_at": "2025-04-16T12:15:00Z"
      }
    ]
  }
}
```

### 💡 목적 및 설계 근거

- **목적**: 마이페이지 하단 오른쪽에 해당 사용자의 이벤트 참여 이력을 보여주기 위해 설계되었습니다.
- **설계 근거**: 이벤트 관련 게시물은 일반 게시물과 구분되므로 이를 별도로 조회하는 API를 제공하며, 페이지네이션을 통해 최근 이벤트부터 최신순으로 제공됩니다.

---

## 4. 팔로잉 리스트 조회

### ✅ 요청 메서드 및 URL
```
GET /users/followings
```

### 📥 요청 예시 (쿼리 파라미터 없음)
```http
GET /users/followings
```

### 📤 응답 예시 (200 OK)
```json
{
  "message": "follows_retrieved_successfully",
  "data": {
    "followings": [
      {
        "user_id": 10,
        "nickname": "옹냥이",
        "animal_type": "고양이",
        "profile_image_url": "https://example.com/profile1.jpg"
      },
      {
        "user_id": 12,
        "nickname": "멍스타",
        "animal_type": "강아지",
        "profile_image_url": "https://example.com/profile2.jpg"
      }
    ]
  }
}
```

### 💡 목적 및 설계 근거

- **목적**: 사용자가 팔로우한 사람들의 목록을 조회하기 위해 설계되었습니다.
- **설계 근거**: 이 API는 인증된 사용자가 팔로우한 사람들의 정보를 조회하는 데 사용되며, `user_id`는 인증된 사용자의 토큰으로 얻을 수 있습니다.

---

## 5. 팔로워 리스트 조회

### ✅ 요청 메서드 및 URL
```
GET /users/followers
```

### 📥 요청 예시 (쿼리 파라미터 없음)
```http
GET /users/followers
```

### 📤 응답 예시 (200 OK)
```json
{
  "message": "follows_retrieved_successfully",
  "data": {
    "followers": [
      {
        "user_id": 10,
        "nickname": "옹냥이",
        "animal_type": "고양이",
        "profile_image_url": "https://example.com/profile1.jpg"
      },
      {
        "user_id": 12,
        "nickname": "멍스타",
        "animal_type": "강아지",
        "profile_image_url": "https://example.com/profile2.jpg"
      }
    ]
  }
}
```

### 💡 목적 및 설계 근거

- **목적**: 사용자를 팔로우한 사람들의 목록을 조회하는 API입니다.
- **설계 근거**: 사용자의 팔로워 목록을 조회하여 프로필 페이지에 표시할 수 있도록 하며, 쿼리 파라미터는 별도로 필요하지 않습니다.

---

## 6. 회원정보 수정

### ✅ 요청 메서드 및 URL
```
PATCH /users
```

### 📥 요청 예시 (본문)
```json
{
  "nickname": "startup",
  "profile_image_url": "https://image.kr/img.jpg"
}
```

### 📤 응답 예시 (200 OK)
```json
{
  "message": "user_update_success",
  "data": null
}
```

### 💡 목적 및 설계 근거

- **목적**: 사용자가 자신의 닉네임과 프로필 사진을 수정할 수 있도록 합니다.
- **설계 근거**: JWT 인증을 통해 사용자만 자신의 정보를 수정할 수 있도록 보안 처리가 중요합니다. 수정할 수 있는 항목은 닉네임과 프로필 사진으로 제한되며, 수정 항목만 요청 본문에 포함됩니다.

---

## 7. 닉네임 중복 확인

### ✅ 요청 메서드 및 URL
```
GET /users/check-nickname?nickname={nickname}
```

### 📥 요청 예시
```http
GET /users/check-nickname?nickname=패션킹
```

### 📤 응답 예시 (200 OK)
```json
{
  "message": "available_nickname",
  "data": null
}
```
OR
```json
{
  "message": "duplicate_nickname",
  "data": null
}
```

### 💡 목적 및 설계 근거

- **목적**: 사용자가 수정하려는 닉네임이 이미 존재하는지 확인하여 중복된 닉네임을 사용하지 않도록 합니다. 이 API는 사용자 프로필에서 닉네임을 수정할 때 유용합니다.
- **설계 근거**: 닉네임 중복 확인은 클라이언트에서 요청된 닉네임이 다른 사용자에게 이미 사용되고 있는지를 확인하기 위해 설계되었습니다. 인증된 사용자가 닉네임을 변경할 때 이를 확인하는 과정이 필요하며, 중복이 발견되면 적절한 메시지를 반환합니다. 인증되지 않은 접근을 방지하기 위해 JWT 인증이 필요합니다.

---

## 8. 닮은 이미지 반환

### ✅ 요청 메서드 및 URL
```
POST {AI_SERVER_URL}/image
```

### 📥 요청 예시
```http
POST /image
Content-Type: application/json

{
  "image_url": "https://image.kr/img.jpg"
}
```

### 📤 응답 예시 (200 OK)
```json
{
  "message": "user_image_success",
  "data": [
    "https://example.com/image1.jpg",
    "https://image.com/meow2.jpg",
    "https://image.com/meow3.jpg"
  ]
}
```

### 💡 목적 및 설계 근거

- **목적**: 사용자가 업로드한 프로필 이미지를 기반으로 AI가 분석하여 가장 닮은 동물 캐릭터 이미지를 반환합니다. 이를 통해 사용자에게 맞춤형 캐릭터 이미지를 제공할 수 있습니다.
- **설계 근거**: 이 API는 프로필 이미지 URL을 서버에 전달하여 AI가 가장 닮은 이미지를 생성해 반환합니다. 이미지 URL을 전달하여 서버의 부하를 줄이고, 외부 이미지 스토리지를 활용하여 효율적인 데이터 흐름을 유지합니다. 클라이언트는 직접 이미지를 업로드하지 않고 URL만 전달합니다. 인증된 사용자가만 이 요청을 할 수 있도록 JWT 인증을 요구합니다.

</details>

<details><summary><h2>채팅 API</h2></summary>

## 1. 채팅 입력

### ✅ 요청 메서드 및 URL
```
POST /chats/{chatroom_id}
```

### 📥 요청 예시
```http
POST /chats/12345
Content-Type: application/json

{
  "animal_type": "고양이",
  "content": "졸리다냥"
}
```

### 📤 응답 예시 (200 OK)
```json
{
  "message": "chat_post_success",
  "data": null
}
```

### 💡 목적 및 설계 근거

- **목적**: 특정 채팅방에 메시지를 전송합니다. 사용자는 `animal_type`과 `content`를 전달하여 채팅을 생성할 수 있습니다. 이 API는 실시간 채팅 시스템에서 채팅 메시지를 전송하는 역할을 합니다.
- **설계 근거**: `/chats/{chatroom_id}` 형식의 계층적 URI를 사용하여 리소스의 소속 관계를 명확하게 표현하고 있습니다. 채팅 메시지 생성은 POST 메서드를 사용하며, 사용자 인증을 위해 JWT 토큰을 통해 인증된 사용자만 메시지를 보낼 수 있습니다.

---

## 2. 채팅 말투 변환

### ✅ 요청 메서드 및 URL
```
POST {AI_SERVER_URL}/generate/chat
```

### 📥 요청 예시
```http
POST /generate/chat
Content-Type: application/json

{
  "text": "수업 지금 끝났다! 지금 뭐하고 있어??!",
  "animal": "고양이"
}
```

### 📤 응답 예시 (200 OK)
```json
{
  "message": "chat_transform_success",
  "data": {
    "content": "수업 지금 끝났댜옹! 냥! 지금 뭐하고 있냐옹??"
  }
}
```

### 💡 목적 및 설계 근거

- **목적**: 사용자가 입력한 일반적인 문장을 동물에 맞는 말투로 변환합니다. 이 기능은 주로 채팅에서 사용할 수 있는 특화된 기능으로, 캐릭터화된 대화의 느낌을 전달하기 위해 사용됩니다.
- **설계 근거**: `generate/chat`와 같은 생성 목적의 URI 구조를 사용하고, AI 서버에서 말투 변환을 처리하도록 설계했습니다. 이를 통해 사용자는 자신의 문장을 원하는 동물의 말투로 쉽게 변환할 수 있습니다. 서버 부하를 줄이고 성능을 높이기 위해 별도의 AI 서버를 활용합니다.

---

## 3. 채팅방 입장

### ✅ 요청 메서드 및 URL
```
POST /chats/participants
```

### 📥 요청 예시
```http
POST /chats/participants
```

### 📤 응답 예시 (200 OK)
```json
{
  "message": "입장 성공",
  "data": {
    "activeUserCount": 14
  }
}
```

### 📤 응답 예시 (403 Forbidden - 채팅방이 가득 찼을 때)
```json
{
  "message": "chatroom_full",
  "data": {
    "activeUserCount": 20
  }
}
```

### 💡 목적 및 설계 근거

- **목적**: 사용자가 채팅방에 입장할 수 있도록 처리합니다. 채팅방의 최대 인원 수는 20명으로 설정되어 있으며, 이를 초과할 경우 입장이 거부됩니다.
- **설계 근거**: 채팅방 입장은 비관적 락을 사용하여 동시성 문제를 방지하고, 여러 사용자가 동시에 입장 요청을 보내더라도 정확하게 `activeUserCount`를 갱신할 수 있도록 합니다. AI 서버 성능에 영향을 미칠 수 있기 때문에 최대 인원 수를 제한하였으며, 추후 AI 성능 향상에 따라 제한이 조정될 수 있습니다.

---

## 4. 채팅방 퇴장

### ✅ 요청 메서드 및 URL
```
DELETE /chats/participants
```

### 📥 요청 예시
```http
DELETE /chats/participants
```

### 📤 응답 예시 (200 OK)
```json
{
  "message": "chatroom_exit_success",
  "data": null
}
```

### 💡 목적 및 설계 근거

- **목적**: 사용자가 채팅방에서 퇴장할 때, 채팅방 인원 수를 갱신하는 역할을 합니다.
- **설계 근거**: 퇴장 시 비관적 락을 사용하여 동시성 문제를 방지하고, 정확하게 사용자 수를 갱신합니다. 퇴장한 후에는 채팅방 인원 수가 1명 감소하며, 이를 실시간으로 반영합니다.

---
</details>

<details><summary><h2>알림 기능 및 배너 API</h2></summary>

## 1. 알림 조회

### ✅ 요청 메서드 및 URL
```
GET /notifications
```

### 📥 요청 예시
```http
GET /notifications
Authorization: Bearer {token}
```

### 📤 응답 예시 (200 OK)
```json
{
  "message": "notifications_success",
  "data": [
    {
      "content": "냥옹님이 회원님의 게시글에 좋아요를 눌렀습니다.", "type": "post", "number" :1, "sender_id":1

    },
    {
      "content": "꼬끼오님이 회원님의 게시글에 댓글을 달았습니다." , "type": "post", "number" :2, "sender_id":1

    }
  ]
}
```

### 💡 목적 및 설계 근거

- **목적**: 사용자가 받은 알림을 조회할 수 있도록 하는 기능입니다. 알림은 주로 좋아요, 댓글, 팔로우 등의 이벤트로 발생하며, 이를 사용자가 쉽게 조회할 수 있도록 합니다.
- **설계 근거**: 이 API는 사용자의 개인화된 데이터를 기반으로 하므로, 요청은 반드시 사용자 인증을 거쳐야 합니다. 인증은 JWT 토큰을 통해 이루어지며, 요청 헤더에 포함된 토큰을 통해 사용자를 인증합니다. GET 메서드를 사용하여 데이터를 조회하는 방식으로 구현되었습니다.

---

## 2. 배너 조회

### ✅ 요청 메서드 및 URL
```
GET /banners
```

### 📥 요청 예시
```http
GET /banners
```

### 📤 응답 예시 (200 OK)
```json
{
  "message": "active_banners_retrieved",
  "data": [
    {
      "id": 1,
      "start_time": "2025-04-15T09:00:00Z",
      "end_time": "2025-04-20T09:00:00Z",
      "content": "지금은 제 1차 미스코리냥 신청기간입니다!",
      "image_url": "https://example.com/image.jpg"
    }
  ]
}
```

### 💡 목적 및 설계 근거

- **목적**: 현재 유효한 배너를 클라이언트에 전달하기 위한 API입니다. 클라이언트는 배너 정보를 요청하여 현재 활성화된 배너만 받아오며, 이를 사용자에게 표시합니다.
- **설계 근거**: 배너는 특정 시간 동안만 유효하므로, 서버는 현재 시각이 배너의 `start_time`과 `end_time` 사이에 있는지 확인하고 유효한 배너만 반환합니다. 배너 정보를 클라이언트에 전달하기 위해 GET 메서드를 사용하여 데이터를 조회합니다.

</details>




