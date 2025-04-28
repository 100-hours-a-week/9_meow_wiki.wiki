<details><summary><h2>커뮤니티 도메인 테크스팩</h2></summary>

# 1.배경 (Background)
커뮤니티 도메인은 게시글 작성, 조회, 수정, 삭제, 댓글 작성 및 관리, 좋아요 기능, 팔로우 기반 피드 등을 담당함.
사용자들이 게시글을 자유롭게 작성하고 상호작용할 수 있도록 지원하며 게시글에 대한 댓글, 좋아요, 팔로우 기반 개인화된 콘텐츠 제공함.
게시글, 댓글의 작성자/작성시간/수정시간 관리 무단 삭제, 비정상적인 수정 등을 방지하는 정책을 제공함.

# 2.설계 및 기술 자료

<details><summary><h2>2.1 ERD</h2></summary>

![image](https://github.com/user-attachments/assets/37cf84bf-038e-4891-b0e7-5f5f651cf14e)
### 게시글 관련 테이블 특징

| 테이블명         | 설명                                                             | 주요 컬럼                                      | 특징                                                   |
|------------------|------------------------------------------------------------------|------------------------------------------------|--------------------------------------------------------|
| **posts**        | 게시글을 저장하는 테이블                                          | `id`, `user_id`, `title`, `content`, `emotion` | 사용자가 작성한 게시글 정보 저장. 소프트 딜리트, 동물 타입별 필터링 가능 |
| **post_images**  | 게시글에 첨부된 이미지를 저장하는 테이블                          | `id`, `post_id`, `image_url`, `image_number`    | 하나의 게시글에 최대 3장 이미지 첨부. 이미지 순서 관리 |
| **post_likes**   | 게시글에 좋아요를 누른 정보를 저장하는 테이블                    | `id`, `post_id`, `user_id`, `is_liked`          | 사용자와 게시글 간 좋아요 상태 기록. 중복 좋아요 방지   |
| **comments**     | 게시글에 작성된 댓글을 저장하는 테이블                            | `id`, `post_id`, `user_id`, `content`, `is_deleted` | 댓글 내용 및 삭제 상태 저장. 소프트 딜리트 적용         |

### 설명
- **posts** 테이블은 게시글의 주요 정보와 관련된 데이터를 저장합니다. `is_deleted` 컬럼을 사용하여 게시글 삭제 여부를 관리하고, 동물 타입별 필터링 및 감정 기반 필터링을 지원합니다.
- **post_images** 테이블은 게시글에 첨부된 이미지를 관리합니다. 하나의 게시글에 최대 3개의 이미지를 순서대로 저장할 수 있습니다.
- **post_likes** 테이블은 사용자가 게시글에 좋아요를 눌렀을 때의 정보를 저장합니다. 중복 좋아요를 방지합니다.
- **comments** 테이블은 게시글에 작성된 댓글을 관리합니다. 댓글은 소프트 딜리트 방식으로 삭제되고, `content`는 AI 서버를 통해 변환된 데이터를 저장합니다.
### users 테이블
```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(30) NOT NULL UNIQUE,
    nickname VARCHAR(10) NOT NULL,
    animal_type VARCHAR(10) NOT NULL DEFAULT 'cat',
    profile_image_url VARCHAR(255),
    is_deleted BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_is_deleted (is_deleted)
);
```
### posts 테이블
```sql
CREATE TABLE posts (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    title VARCHAR(20) NOT NULL,
    content VARCHAR(200) NOT NULL,
    emotion VARCHAR(10) NOT NULL,
    post_type VARCHAR(10) NOT NULL,
    transformed_content VARCHAR(400) NOT NULL,
    is_deleted BOOLEAN DEFAULT FALSE,
    like_count INT DEFAULT 0,
    comment_count INT DEFAULT 0,
    view_count INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id),
    INDEX idx_post_type (post_type),
    INDEX idx_is_deleted (is_deleted)
);

```
### post_images 테이블
```sql
CREATE TABLE post_images (
    id INT AUTO_INCREMENT PRIMARY KEY,
    post_id INT NOT NULL,
    image_url VARCHAR(255) NOT NULL,
    image_number INT DEFAULT 0,
    FOREIGN KEY (post_id) REFERENCES posts(id)
);

```
### post_likes 테이블
```sql
CREATE TABLE post_likes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    post_id INT NOT NULL,
    user_id INT NOT NULL,
    is_liked BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (post_id) REFERENCES posts(id),
    FOREIGN KEY (user_id) REFERENCES users(id),
    UNIQUE KEY uq_post_user (post_id, user_id)
);

```
### comments 테이블
```sql
CREATE TABLE comments (
    id INT AUTO_INCREMENT PRIMARY KEY,
    post_id INT NOT NULL,
    user_id INT NOT NULL,
    content VARCHAR(100) NOT NULL,
    is_deleted BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (post_id) REFERENCES posts(id),
    FOREIGN KEY (user_id) REFERENCES users(id)
);

```
</details>

<details><summary><h2>2-2. API 명세서</h2></summary>

### 1. 게시물 전체 조회 API

| 항목 | 내용 |
|:----|:-----|
| 메서드 | GET |
| URL | `/posts?page={page}&size=10` |
| 설명 | 전체 게시물을 페이징 방식으로 조회합니다. (무한 스크롤 지원) |


###  권한
- 로그인 **불필수** (비로그인 사용자도 조회 가능)
- 단, 로그인한 사용자는 게시물별 `is_liked` 정보 제공


###  구현 상세

#### 요청 헤더
- 선택: `Authorization: Bearer {access_token}` (로그인한 경우만)

#### 요청 바디
- 없음


### 처리 로직
1. Query Parameter에서 `page`, `size` 값을 수신합니다.
2. 게시물 테이블을 `created_at` 기준 내림차순 정렬하여 페이징 조회합니다.
3. 각 게시물에 대해 다음 정보를 포함합니다:
   - id, userId, username, profile_url, title, transformed_content(100자 이내), emotion, post_type, image_url, like_count, comment_count, view_count, created_at, updated_at
4. 로그인 사용자라면 각 게시물에 대해 `is_liked` 여부 조회하여 설정합니다.
5. 결과를 리스트 형태로 반환합니다.

---

### 2. 게시물 동물별 조회 API

| 항목 | 내용 |
|:----|:-----|
| 메서드 | GET |
| URL | `/posts?post_type={post_type}&page={page}&size=10` |
| 설명 | 특정 동물 유형의 게시물을 필터링하여 페이징 조회합니다. |

###  권한
- 로그인 **불필수** (비로그인 사용자도 조회 가능)
- 단, 로그인한 사용자는 게시물별 `is_liked` 정보 제공


###  구현 상세

#### 요청 헤더
- 선택: `Authorization: Bearer {access_token}` (로그인한 경우만)

#### 요청 바디
- 없음



####  처리 로직
1. Query Parameter에서 `post_type`, `page`, `size` 값을 수신합니다.
2. 주어진 `post_type`을 조건으로 게시물 테이블을 필터링합니다.
3. `created_at` 기준 내림차순 정렬 후 페이징 조회합니다.
4. 각 게시물에 대해 다음 정보를 포함합니다:
   - id, userId, username, profile_url, title, transformed_content(100자 이내), emotion, post_type, image_url, like_count, comment_count, view_count, created_at, updated_at
5. 로그인 사용자라면 각 게시물에 대해 `is_liked` 여부 조회하여 설정합니다.
6. 결과를 리스트 형태로 반환합니다.

---


### 3.  게시물 상세 조회 API
| 항목 | 내용 |
|:----|:-----|
| 메서드 | GET |
| URL | `/posts/{post_id}` |
| 설명 | 특정 게시물의 상세 내용을 조회합니다. (댓글 제외) |


### 권한
- 로그인 **불필수** (비로그인 사용자도 조회 가능)
- 단, 로그인한 사용자는 `is_liked` 정보 제공


### 구현 상세

#### 요청 헤더
- 선택: `Authorization: Bearer {access_token}` (로그인한 경우만)

#### 요청 바디
- 없음


#### 처리 로직
1. Path Variable로 `post_id`를 수신합니다.
2. `post_id`에 해당하는 게시물을 데이터베이스에서 조회합니다.
3. 게시물 상세 정보를 다음과 같이 포함합니다:
   - id, userId, username, profile_url, title, content(전체), transformed_content, emotion, post_type, image_url, like_count, comment_count, view_count, created_at, updated_at
4. 로그인 사용자라면 해당 게시물에 대해 `is_liked` 여부 조회하여 설정합니다.
5. 결과를 단건 형태로 반환합니다.
#### 응답 예시
##### 성공 (200)
```json
{
  "message": "get_posts_success",
  "data": [
    {
      "id": 101,
       "userId": 1,
"username": "냔옹",
"profile_url":"https://example.com/image.jpg",
      "title": "화창한 날씨",
      "content": "기분이 좋아",
      "transformed_content": "기분이 좋다냥",
      "emotion": "행복",
      "post_type": "고양이",
      "image_url": "https://example.com/image.jpg",
      "like_count": 23,
      "comment_count": 5,
      "view_count": 102,
"is_liked":True,
      "created_at": "2025-04-15T09:00:00Z",
      "updated_at": "2025-04-15T11:00:00Z",
 
        
}
```
##### 실패 (500)
```json
{
  "message": "internal_server_error",
  "data": null
}
```
---

### 4. 게시물 댓글 상세 조회 API
| 항목      | 내용                                                                                       |
|:---------|:------------------------------------------------------------------------------------------|
| **메서드** | GET                                                                                         |
| **URL**    | `/posts/{post_id}/comments?page={page}&size=20`                                              |
| **설명**   | 게시물의 댓글 정보를 조회합니다.                                                             |

#### 권한
- 로그인 **불필수** (비로그인 사용자도 조회 가능)

#### 구현 상세

##### 요청 헤더
- 없음

##### 요청 바디
- 없음

#### 처리 로직
1. Path Variable로 `post_id`와 쿼리 파라미터로 `page`, `size`를 수신합니다.
2. `post_id`에 해당하는 게시물의 댓글을 데이터베이스에서 조회합니다.
3. 페이징 처리를 통해 한 번에 불러오는 댓글 수를 20개로 제한하여 데이터를 반환합니다.
4. 댓글 목록을 `message`와 함께 응답합니다.
5. 실패 시 500 오류를 반환합니다.

#### 응답 예시
##### 성공 (200)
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
{
  "message": "internal_server_error",
  "data": null
}
```
##### 실패 (500)
```json
{
  "message": "internal_server_error",
  "data": null
}
```
---

### 5. 게시물 팔로우만 조회 API
| 항목      | 내용                                                                                       |
|:---------|:------------------------------------------------------------------------------------------|
| **메서드** | GET                                                                                         |
| **URL**    | `/posts/following?page={page}&size=10`                                                     |
| **설명**   | 로그인한 사용자가 팔로우한 사용자가 쓴 게시글만 보여줍니다.                                   |

#### 권한
- 로그인 **필수**

#### 구현 상세

##### 요청 헤더
- `Authorization: Bearer {access_token}` (로그인한 경우만)

##### 요청 바디
- 없음

#### 처리 로직
1. Path Variable로 `page`, `size`를 수신합니다.
2. 로그인한 사용자의 토큰을 검증하여 해당 사용자의 팔로우 목록을 조회합니다.
3. 팔로우한 사용자가 작성한 게시물만 필터링하여 반환합니다.
4. 게시물 정보를 `message`와 함께 응답합니다.
5. 실패 시 500 오류를 반환합니다.

#### 응답 예시
##### 성공 (200)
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
##### 실패 (500)
```json
{
  "message": "internal_server_error",
  "data": null
}
```
---
### 6. 게시물 작성 API
| 항목      | 내용                                                                                       |
|:---------|:------------------------------------------------------------------------------------------|
| **메서드** | POST                                                                                       |
| **URL**    | `/posts`                                                                                   |
| **설명**   | 새로운 게시물을 작성합니다.                                                               |

#### 권한
- 로그인 **필수** (토큰 기반 인증이 요구됩니다)

#### 구현 상세

##### 요청 헤더
- 필수: `Authorization: Bearer {access_token}`

##### 요청 바디
```json
{
  "title": "화창한 날씨",
  "content": "기분이 좋아",
  "emotion": "행복",
  "post_type": "고양이",
  "image_url": "https://example.com/image.jpg"
}
```

#### 처리로직
1. 사용자로부터 게시물 작성에 필요한 정보를 요청 바디에서 받습니다.
2. 받은 정보를 바탕으로 새로운 게시물을 생성합니다.
3. 생성된 게시물에 대해 post_id를 반환합니다.
4. 클라이언트는 반환된 post_id를 이용하여 게시물 상세 페이지로 이동하거나 게시물 목록을 갱신할 수 있습니다.

#### 응답 예시
##### 성공 (200)
```json
{
  
  {"message": "post_creation_success",
"data": {"post_id": 1}
}

}
```
##### 실패 (401)
```json
  {"message": "unauthorized",
  "data": null}

```
##### 실패 (500)
```json
{
  "message": "internal_server_error",
  "data": null
}
```
---

### 7. 게시글 수정 API
| 항목      | 내용                                                                                         |
|:---------|:--------------------------------------------------------------------------------------------|
| **메서드** | PUT                                                                                         |
| **URL**    | `/posts/{post_id}`                                                                            |
| **설명**   | 게시물의 내용을 수정합니다.                                                                  |

#### 권한
- 로그인 **필수** (JWT 인증 토큰을 통해 사용자 식별 및 권한 검사)

#### 구현 상세

##### 요청 헤더
- 필수: `Authorization: Bearer {access_token}`

##### 요청 바디
```json
{
  "content": "기분이 안 좋아"
}
```
#### 처리로직
1. Path Variable로 post_id를 수신합니다.
2. 사용자 인증을 위해 JWT 토큰을 검증하여 로그인된 사용자만 해당 게시물을 수정할 수 있도록 합니다.
3. post_id에 해당하는 게시물을 데이터베이스에서 조회합니다.
4. content와 fixed_content를 수정합니다.
5. 게시물 수정 후, 수정된 post_id를 반환합니다.
6. 수정된 게시물의 정보를 클라이언트에게 반환합니다.
#### 응답 예시
##### 성공 (200)
```json
{
  
 {
  "message": "post_recreation_success",
  "data": {
    "post_id": 1
  }
}

}
```
##### 실패 (401)
```json

 {"message": "unauthorized",
  "data": null}

```
##### 실패 (500)
```json
{
  "message": "internal_server_error",
  "data": null
}
```
---
### 8.게시글 삭제 API
| 항목      | 내용                                                                                         |
|:---------|:--------------------------------------------------------------------------------------------|
| **메서드** | DELETE                                                                                       |
| **URL**    | `/posts/{post_id}`                                                                            |
| **설명**   | 게시물을 삭제합니다.                                                                          |

#### 권한
- 로그인 **필수** (JWT 인증 토큰을 통해 사용자 식별 및 권한 검사)

#### 구현 상세

##### 요청 헤더
- 필수: `Authorization: Bearer {access_token}`

##### 요청 바디
- 없음

#### 처리 로직
1. Path Variable로 `post_id`를 수신합니다.
2. 사용자 인증을 위해 JWT 토큰을 검증하여 로그인된 사용자만 해당 게시물을 삭제할 수 있도록 합니다.
3. `post_id`에 해당하는 게시물을 데이터베이스에서 조회합니다.
4. 해당 게시물이 로그인한 사용자의 게시물인지 확인합니다.
5. 게시물을 소프트 딜리트 방식으로 삭제합니다. (`is_deleted` 플래그를 `true`로 업데이트하여 실제 데이터는 DB에 남겨두되 사용자에게는 보이지 않도록 합니다.)
6. 삭제가 완료된 후 성공 메시지와 함께 응답을 반환합니다.

#### 응답 예시
##### 성공 (200)
```json
{
  "message": "post_delete_success",
  "data": null
}
```
##### 실패 (401)
```json
 {"message": "unauthorized",
  "data": null}


```
##### 실패 (500)
```json
{
  "message": "internal_server_error",
  "data": null
}
```
---
### 9. 댓글 추가 API
| 항목      | 내용                                                                                       |
|:---------|:------------------------------------------------------------------------------------------|
| **메서드** | POST                                                                                       |
| **URL**    | `/posts/{post_id}/comments`                                                                  |
| **설명**   | 댓글을 추가합니다.                                                                            |

#### 권한
- 로그인 **필수** (JWT 인증 토큰을 통해 사용자 식별)

#### 구현 상세

##### 요청 헤더
- 필수: `Authorization: Bearer {access_token}`

##### 요청 바디
```json
{
  "content": "기분이 안 좋아"
}
```
#### 처리 로직
1. Path Variable로 post_id를 수신합니다.
2. 사용자 인증을 위해 JWT 토큰을 검증하여 로그인된 사용자만 댓글을 작성할 수 있도록 합니다.
3. 요청 바디에서 댓글 내용(content)을 추출합니다.
4. post_id에 해당하는 게시물이 존재하는지 확인합니다.
5. 게시물에 해당하는 댓글을 데이터베이스에 추가합니다. 이때 댓글 작성자의 user_id는 JWT 토큰에서 추출하여 설정합니다.
6. 댓글이 정상적으로 추가되면 성공 메시지와 함께 댓글 ID 및 해당 게시물 ID를 포함한 응답을 반환합니다.

#### 응답 예시
##### 성공 (200)
```json
{
  
 {
  "message": "comment_creation_success",
  "data": {
    "post_id": 1,
    "comment_id": 1
  }
}


}
```
##### 실패 (401)
```json

 {"message": "unauthorized",
  "data": null}

```
##### 실패 (500)
```json
{
  "message": "internal_server_error",
  "data": null
}
```
---
### 10. 댓글 삭제 API
| 항목      | 내용                                                                                       |
|:---------|:------------------------------------------------------------------------------------------|
| **메서드** | DELETE                                                                                      |
| **URL**    | `/posts/{post_id}/comments/{comment_id}`                                                     |
| **설명**   | 댓글을 삭제합니다.                                                                           |

#### 권한
- 로그인 **필수** (JWT 인증 토큰을 통해 사용자 식별)
- 댓글 작성자 본인만 삭제 가능

#### 구현 상세

##### 요청 헤더
- 필수: `Authorization: Bearer {access_token}`

##### 요청 바디
- 없음

#### 처리 로직
1. Path Variable로 `post_id`와 `comment_id`를 수신합니다.
2. 사용자 인증을 위해 JWT 토큰을 검증하여 로그인된 사용자만 삭제할 수 있도록 합니다.
3. `post_id`와 `comment_id`에 해당하는 댓글을 데이터베이스에서 조회합니다.
4. 댓글 작성자와 인증된 사용자가 동일한지 확인합니다.
5. 댓글이 삭제되면 `comment_count`를 감소시키고, `is_deleted` 플래그를 업데이트하여 소프트 딜리트 처리합니다.
6. 삭제가 완료되면 성공 메시지와 함께 `post_id`를 포함한 응답을 반환합니다.

#### 응답 예시
##### 성공 (200)
```json
{
  "message": "comment_deletion_success",
  "data": {
    "post_id": 1
  }
}
```
##### 실패 (401)
```json

 {"message": "unauthorized",
  "data": null}
```
##### 실패 (500)
```json
{
  "message": "internal_server_error",
  "data": null
}
```
### 11. 일반 게시물 좋아요 API
| 항목      | 내용                                                                                       |
|:---------|:------------------------------------------------------------------------------------------|
| **메서드** | POST                                                                                       |
| **URL**    | `/posts/{post_id}/postlikes`                                                                |
| **설명**   | 게시글의 좋아요를 누릅니다.                                                                  |

#### 권한
- 로그인 **필수** (JWT 인증 토큰을 통해 사용자 식별)

#### 구현 상세

##### 요청 헤더
- 필수: `Authorization: Bearer {access_token}`

##### 요청 바디
- 없음

#### 처리 로직
1. Path Variable로 `post_id`를 수신합니다.
2. 사용자 인증을 위해 JWT 토큰을 검증하여 로그인된 사용자만 좋아요를 누를 수 있도록 합니다.
3. `post_id`에 해당하는 게시물이 존재하는지 확인합니다.
4. 사용자가 이미 해당 게시물에 좋아요를 누른 경우 중복되지 않도록 처리합니다.
5. 게시물에 대한 좋아요를 추가하고, `like_count`를 증가시킵니다.
6. 좋아요 추가가 완료되면 성공 메시지를 반환합니다.

#### 응답 예시
##### 성공 (200)
```json
{
  "message": "post_like_success",
  "data": null
}
```
##### 실패 (401)
```json

 {"message": "unauthorized",
  "data": null}

```
##### 실패 (500)
```json
{
  "message": "internal_server_error",
  "data": null
}
```
</details>