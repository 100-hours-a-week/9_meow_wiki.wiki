링크: https://docs.google.com/spreadsheets/d/1XyWOzuJGba3DY0ZR_srussWm0S-7m48GwihMA-Tg-64/edit?gid=0#gid=0

<details><summary><h2>로그인 및 회원가입 API</h2></summary>

**회원가입 API**

- **URL**: `/users/signup`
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

- **URL**: `/auth/kakao/url`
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
  `post_id`는 RESTful URI 경로의 식별자로 사용되며, 해당 게시물 하나의 정보를 정확하게 조회하기 위한 용도로 사용됩니다. 상세 조회에서는 `transformed_content`와 `original content`, 사용자 정보, 통계 수치, 이미지 등을 모두 포함시켜 정보 완성도를 높였습니다.

---
물론입니다! 요청하신 형식에 맞춰 아래 항목들도 동일한 스타일로 정리해드렸습니다. 복사해서 바로 쓰기 좋게 구성했습니다.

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

아래와 같은 형식으로 요청하신 API 명세를 작성했습니다.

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

