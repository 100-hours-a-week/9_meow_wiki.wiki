<details><summary><h2>커뮤니티 도메인 테크스팩</h2></summary>

# 1.배경 (Background)
커뮤니티 도메인은 게시글 작성, 조회, 수정, 삭제, 댓글 작성 및 관리, 좋아요 기능, 팔로우 기반 피드 등을 담당함.
사용자들이 게시글을 자유롭게 작성하고 상호작용할 수 있도록 지원하며 게시글에 대한 댓글, 좋아요, 팔로우 기반 개인화된 콘텐츠 제공함.
게시글, 댓글의 작성자/작성시간/수정시간 관리 무단 삭제, 비정상적인 수정 등을 방지하는 정책을 제공함.

# 2.설계 및 기술 자료

<details><summary><h2>2.1 ERD</h2></summary>

![image](https://github.com/user-attachments/assets/dd471e0d-22df-4653-8298-4c8f65a43280)

### 커뮤니티 관련 테이블 특징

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
    kakao_id INT NOT NULL UNIQUE,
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
    content VARCHAR(200) NOT NULL,
    emotion VARCHAR(10) NOT NULL,
    post_type VARCHAR(10) NOT NULL,
    transformed_content VARCHAR(400) NOT NULL,
    is_deleted BOOLEAN DEFAULT FALSE,
    like_count INT DEFAULT 0,
    comment_count INT DEFAULT 0,
    thumbnail_url VARCHAR(255),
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
- 단, 로그인한 사용자는 게시물별 `liked`, `myPost` 정보 제공


###  구현 상세

#### 요청 헤더
- 선택: `Authorization: Bearer {access_token}` (로그인한 경우만)

#### 요청 바디
- 없음


### 처리 로직
1. `Query Parameter`에서 `page`, `size` 값을 수신합니다.  
   - 기본값: `page = 0`, `size = 10`  
   - 예: `/posts?page=0&size=10`

2. 게시물 테이블을 `created_at` 기준으로 내림차순 정렬하여 페이징 조회합니다.  
   - 정렬: `Sort.by(Sort.Direction.DESC, "createdAt")`  
   - 필터 조건: `is_deleted = false`  
   - 필터링: `postType`이 전달된 경우, 해당 postType으로 조회

3. 각 게시물에 대해 다음 정보를 포함합니다:  
   - `id`: 게시글 ID  
   - `userId`: 작성자 ID  
   - `username`: 작성자 닉네임  
   - `profileImageUrl`: 작성자 프로필 이미지 URL  
   - `title`: 게시글 제목  
   - `transformedContent`: 게시글 내용 요약 
   - `emotion`: 감정 값  
   - `postType`: 게시글 유형  
   - `thumbnailUrl`: 대표 이미지 경로(첫 번쨰 이미지) 
   - `likeCount`: 좋아요 수  
   - `commentCount`: 댓글 수  
   - `createdAt`: 생성 시각  
   - `updatedAt`: 수정 시각
   - `myPost`: 자신의 게시물인지 여부
   - `liked`: 게시물 좋아요 여부
   


4. 로그인 사용자라면 각 게시물에 대해 `Liked`, `MyPost` 여부를 조회하여 설정합니다.  
   - `postLikeRepository.existsByPostIdAndUserId(postId, userId)`  
   - 비로그인 사용자는 `liked = false` `myPost = false` 처리

5. 결과를 리스트 형태로 `Page<PostSummaryDto>`에 담아 응답합니다.  
   - 응답 구조 예시:
     ```json
     {
       "content": [...],
       "pageNumber": 0,
       "totalPages": 5,
       "totalElements": 42,
       "pageSize": 10,
       "last": false
     }
     ```


---


### 2.  게시물 상세 조회 API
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
1. 요청 URL의 Path Variable로부터 `postId`를 추출합니다.  
   - 예: `/posts/123` → `postId = 123`

2. `HttpServletRequest`의 Authorization 헤더에서 JWT Access Token을 추출합니다.  
   - `Authorization: Bearer <token>`

3. JWT가 존재하면, 내부적으로 사용자 ID를 추출합니다.  
   - `tokenProvider.getUserIdFromToken(token)`  
   - 토큰이 유효하지 않거나 파싱에 실패한 경우 `userId = null`로 설정

4. `postId`에 해당하고 `is_deleted = false`인 게시물을 데이터베이스에서 조회합니다.  
   - 조회 실패 시: `IllegalArgumentException("게시물을 찾을 수 없습니다.")` 발생

5. 조회된 게시물 정보를 `PostDto`로 매핑합니다.  
   - `postMapper.toDto(post, userId)`  
   - 반환되는 `PostDto`에는 다음 항목들이 포함됩니다:
     - 게시글 정보: `id`,  `content`, `emotion`, `post_type`, `created_at`, `updated_at`
     - 이미지 리스트: `image_urls`
     - 작성자 정보: `nickname`, `profile_image_url`
     - 통계 정보: `like_count`, `comment_count`
     - 로그인 사용자의 좋아요 여부와 본인의 게시물 여부: `liked`,`myPost` (userId가 존재할 경우에만 판단)


6. 최종적으로 `PostDto` 객체를 HTTP 200 OK 응답으로 반환합니다.

#### 응답 예시
##### 성공 (200)
```json
{
  "statusCode": "200",
  "data": [
    {
      "id": 101,
       "userId": 1,
       "username": "냔옹",
       "profileImageUrl":"https://example.com/image.jpg",
      "transformedContent": "기분이 좋다냥",
      "emotion": "행복",
      "postType": "고양이",
      "imageUrls": "https://example.com/image.jpg",
      "likeCount": 23,
      "commentCount": 5,
      "createdAt": "2025-04-15T09:00:00Z",
      "updatedAt": "2025-04-15T11:00:00Z",
      "liked": "true",
      "myPost": "true"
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

### 3. 게시물 댓글 상세 조회 API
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
1. 클라이언트로부터 다음 데이터를 수신:
   - Path Variable: `postId` (게시글 ID)
   - Query Parameter: `page`, `size` (기본값: 0페이지, 20개)
   - Authorization 헤더에서 JWT 추출 → `userId` 파싱 (비로그인 사용자일 경우 null)

2. `PageRequest`를 생성하여 `createdAt` 기준 내림차순으로 페이징 처리

3. `commentRepository.findByPostIdAndIsDeletedFalse(postId, pageable)` 실행
   - 해당 게시글의 삭제되지 않은 댓글들을 페이징하여 조회

4. 조회된 `Comment` 리스트를 `CommentResponseDto`로 변환
   - 포함되는 필드:
     - `id`: 댓글 ID
     - `userId`: 작성자 ID
     - `nickname`: 작성자 닉네임
     - `profileImageUrl`: 작성자 프로필 이미지
     - `transformedContent`: 댓글 내용
     - `postType`: 게시물의 동물 타입
     - `createdAt`: 생성 일시
     - `isMyComment`: 현재 로그인한 사용자가 작성한 댓글인지 여부

5. `PageResponse<CommentResponseDto>` 객체로 감싸서 응답 반환
   - 페이징 정보 포함:
     - `pageNumber`, `totalPages`, `totalElements`, `pageSize`, `isLast`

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
      "MyComment": true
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

### 4. 게시물 팔로우만 조회 API
| 항목      | 내용                                                                                       |
|:---------|:------------------------------------------------------------------------------------------|
| **메서드** | GET                                                                                         |
| **URL**    | `/posts/following?page={page}&size=10`                                                     |
| **설명**   | 로그인한 사용자가 팔로우한 사용자가 쓴 게시글만 보여줍니다.                                   |

#### 권한
- 로그인 **필수**

#### 구현 상세

##### 요청 헤더
- `Authorization: Bearer {access_token}` (로그인 필수)

##### 요청 바디
- 없음

#### 처리 로직
1. **Authorization 헤더에서 JWT 추출**
   - `Authorization: Bearer {access_token}`
   - `tokenProvider.extractTokenFromHeader(request)` 로 토큰 추출
   - `tokenProvider.getUserIdFromToken(token)` 으로 `userId` 확인
   - 토큰이 없거나 유효하지 않으면 401 Unauthorized 응답

2. **Pageable 객체 생성**
   - `page`, `size` 파라미터를 기반으로 `PageRequest` 생성
   - 예: `PageRequest.of(page, size, Sort.by(Sort.Direction.DESC, "createdAt"))`

3. **로그인 사용자가 팔로우한 사용자 목록 조회**
   - `followRepository.findFollowedUserIdsByFollowerId(userId)`
   - 반환 타입: `List<Integer> followedUserIds`

4. **팔로우한 사용자들이 작성한 게시글 조회**
   - `postRepository.findByUserIdInAndIsDeletedFalse(followedUserIds, pageable)`
   - 조건:
     - 작성자가 팔로우 대상에 포함
     - 삭제되지 않은 게시글만
     - 최신순 정렬 및 페이징

5. **게시글 리스트를 DTO로 변환**
   - `postMapper.toDto(post, userId)` 활용
   - 각 게시글에 대해 현재 사용자가 좋아요를 눌렀는지, 댓글 수 등 포함

6. **PageResponse<PostDto> 형태로 응답 생성**
   - 콘텐츠 리스트 + 페이지 번호 + 전체 페이지 수 + 전체 요소 수 + 현재 페이지 크기 + 마지막 페이지 여부 포함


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
      "updated_at": "2025-04-15T11:00:00Z",
      "liked": "true",
      "MyPost": "true"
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
### 5. 게시물 작성 API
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
  "content": "기분이 좋아",
  "emotion": "happy",
  "images": "https://example.com/image.jpg"
}
```

#### 처리로직
1. 클라이언트로부터 다음 파라미터를 `multipart/form-data` 형식으로 수신합니다.
   - `content` (String): 원본 본문 내용
   - `emotion` (String): 감정 태그 (예: "sad", "happy" 등)
   - `images` (List<MultipartFile>, optional): 업로드할 이미지들

2. `HttpServletRequest`의 Authorization 헤더에서 JWT를 추출하고, 사용자 ID를 파싱합니다.
   - 없거나 유효하지 않은 경우 예외 처리 또는 인증 실패 처리

3. AI 변환 서비스(`aiContentClient`)를 호출하여  내용이 말투 변환된 `transformedContent` 생성
   - `aiContentClient.transformContent(content, emotion, postType)`

4. 이미지 파일 리스트에서 실제 파일만 필터링합니다.
   - `isEmpty == false && getOriginalFilename() != null` 조건

5. 필터링된 이미지들을 S3에 업로드하고, 반환된 이미지 URL 리스트를 수신합니다.
   - `s3Service.uploadImages(filteredImages)`

6. 이미지가 있을 경우, 첫 번째 이미지를 썸네일로 업로드하여 썸네일 URL을 생성합니다.
   - `s3Service.uploadThumbnail(firstImage)`

7. 사용자 ID로부터 `User` 엔티티를 조회합니다.
   - 존재하지 않으면 `IllegalArgumentException("User not found")` 예외 발생

8. 게시글(Post) 엔티티를 생성하고 DB에 저장합니다.
   - 필드 구성:
     - `user`, `content`, `emotion`, `postType`, `transformedContent`
     - `thumbnailUrl`, `likeCount=0`, `commentCount=0`, `isDeleted=false`
     - `createdAt`, `updatedAt`: 현재 시각 (Asia/Seoul 기준)

9. 게시글에 연결된 이미지들을 `PostImage` 엔티티로 생성하고 저장합니다.
   - 각 이미지에 대해 `imageUrl`, `imageNumber(index)` 부여

10. 생성된 게시글의 ID를 클라이언트에게 HTTP 200 OK 응답으로 반환합니다.
   - `{ "id": 101 }`

#### 응답 예시
##### 성공 (200)
```json
{
  
  {"statusCode": "200",
"data": {"post_id": 1},
"message": "게시글이 성공적으로 생성되었습니다."
}

}
```
##### 실패 (401)
```json
  {"statusCode": "401",
  "data": null,
"message":Authentication failed: JWT signature does not match locally computed signature. JWT validity cannot be asserted and should not be trusted.}

```
##### 실패 (500)
```json
{
  "statusCode": "500",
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
2. `HttpServletRequest`의 Authorization 헤더에서 JWT를 추출하고, 사용자 ID를 파싱합니다.
   - 없거나 유효하지 않은 경우 예외 처리 또는 인증 실패 처리
3. post_id에 해당하는 게시물을 데이터베이스에서 조회합니다.
4. AI 변환 서비스(`aiContentClient`)를 호출하여  내용이 말투 변환된 `transformedContent` 생성
   - `aiContentClient.transformContent(content, emotion, postType)`

5. 이미지 파일 리스트에서 실제 파일만 필터링합니다.
   - `isEmpty == false && getOriginalFilename() != null` 조건

6. 필터링된 이미지들을 S3에 업로드하고, 반환된 이미지 URL 리스트를 수신합니다.
   - `s3Service.uploadImages(filteredImages)`

7. 이미지가 있을 경우, 첫 번째 이미지를 썸네일로 업로드하여 썸네일 URL을 생성합니다.
   - `s3Service.uploadThumbnail(firstImage)`

8. 사용자 ID로부터 `User` 엔티티를 조회합니다.
   - 존재하지 않으면 `IllegalArgumentException("User not found")` 예외 발생

9. 게시글(Post) 엔티티를 생성하고 DB에 저장합니다.
   - 필드 구성:
     - `user`, `content`, `emotion`, `postType`, `transformedContent`
     - `thumbnailUrl`, `likeCount=0`, `commentCount=0`, `isDeleted=false`
     - `createdAt`, `updatedAt`: 현재 시각 (Asia/Seoul 기준)

10. 게시글에 연결된 이미지들을 `PostImage` 엔티티로 생성하고 저장합니다.
   - 각 이미지에 대해 `imageUrl`, `imageNumber(index)` 부여

11. 생성된 게시글의 ID를 클라이언트에게 HTTP 200 OK 응답으로 반환합니다.
   - `{ "id": 101 }`
#### 응답 예시
##### 성공 (200)
```json
{
  
 {
  "statusCode": "200",
  "data": {
    "post_id": 1
  }
}

}
```
##### 실패 (401)
```json

 {"statusCode": "401",
  "data": null}

```
##### 실패 (500)
```json
{
  "statusCode": "500",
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
2. `HttpServletRequest`의 Authorization 헤더에서 JWT를 추출하고, 사용자 ID를 파싱합니다.
   - 없거나 유효하지 않은 경우 예외 처리 또는 인증 실패 처리
3. `post_id`에 해당하는 게시물을 데이터베이스에서 조회합니다.
4. 해당 게시물이 로그인한 사용자의 게시물인지 확인합니다.
5. 게시물을 소프트 딜리트 방식으로 삭제합니다. (`is_deleted` 플래그를 `true`로 업데이트하여 실제 데이터는 DB에 남겨두되 사용자에게는 보이지 않도록 합니다.)
6. 삭제가 완료된 후 성공 메시지와 함께 응답을 반환합니다.

#### 응답 예시
##### 성공 (200)
```json
{
  "statusCode": "200",
  "data": null
}
```
##### 실패 (401)
```json
 {"statusCode": "401",
  "data": null}


```
##### 실패 (500)
```json
{
  "statusCode": "500",
  "data": null
}
```
---
### 8. 댓글 추가 API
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

1. 요청 URL의 Path Variable로부터 `postId`를 추출합니다.  
   - 예: `/posts/123/comments` → `postId = 123`

2. 요청 본문(JSON)에서 `content` 값을 추출합니다.  

3. `HttpServletRequest`의 Authorization 헤더에서 JWT Access Token을 추출합니다.  
   - 없을 경우 → `401 Unauthorized` 응답 (`"token not provided"`)

4. JWT에서 사용자 ID를 추출합니다.  
   - `tokenProvider.getUserIdFromToken(token)`  
   - 실패 시 → `401 Unauthorized` 응답 (`"not valid token."`)

5. 주어진 `postId`에 해당하는 게시글이 존재하며 삭제되지 않았는지 검증합니다.  
   - `postRepository.findByIdAndIsDeletedFalse(postId)`  
   - 없으면 `IllegalArgumentException("Post not found with id: " + postId)` 예외 발생

6. 사용자 ID에 해당하는 사용자가 존재하는지 검증합니다.  
   - `userRepository.findById(userId)`  
   - 없으면 `IllegalArgumentException("User not found with id: " + userId)` 예외 발생
7. AI 변환 서비스(`aiContentClient`)를 호출하여  내용이 말투 변환된 `content` 생성
   - `aiContentClient.transformContent(content, emotion, postType)`

8. `Comment` 엔티티를 생성합니다.  
   - 필드 구성:
     - `post`: 게시글 엔티티
     - `user`: 작성자 유저 엔티티
     - `content`: 댓글 본문
     - `createdAt`: 현재 시간 (`LocalDateTime.now()`)

9. 생성된 댓글을 데이터베이스에 저장합니다.  
   - `commentRepository.save(comment)`

10. 클라이언트에게 HTTP 200 OK 응답을 반환합니다.  

#### 응답 예시
##### 성공 (200)
```json
{
  
 {
  "statusCode": "200",
  "data": {
    "post_id": 1,
    "comment_id": 1
  }
}


}
```
##### 실패 (401)
```json

 {"statusCode": "401",
  "data": null}

```
##### 실패 (500)
```json
{
  "statusCode": "500",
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
2. `HttpServletRequest`의 Authorization 헤더에서 JWT를 추출하고, 사용자 ID를 파싱합니다.
   - 없거나 유효하지 않은 경우 예외 처리 또는 인증 실패 처리
3. `post_id`와 `comment_id`에 해당하는 댓글을 데이터베이스에서 조회합니다.
4. 댓글 작성자와 인증된 사용자가 동일한지 확인합니다.
5. 댓글이 삭제되면 `comment_count`를 감소시키고, `is_deleted` 플래그를 업데이트하여 소프트 딜리트 처리합니다.
6. 삭제가 완료되면 성공 메시지와 함께 `post_id`를 포함한 응답을 반환합니다.

#### 응답 예시
##### 성공 (200)
```json
{
  "statusCode": "200",
  "data": {
    "post_id": 1
  }
}
```
##### 실패 (401)
```json

 {"statusCode": "401",
  "data": null}
```
##### 실패 (500)
```json
{
  "statusCode": "500",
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
1. 클라이언트로부터 다음 데이터를 수신합니다:
   - Path Variable: `postId` (게시글 ID)
   - Request Body: `{ "is_liked": true | false }`
   - Authorization 헤더에서 JWT 추출 → `userId` 파싱

2. 요청 본문에서 `is_liked` 값이 null인 경우 → 400 Bad Request 응답 반환

3. `postId`로 게시글(Post) 엔티티 조회
   - 삭제된 게시글이거나 존재하지 않으면 예외 발생

4. 현재 사용자(userId)가 해당 게시글에 대해 남긴 좋아요(PostLike)가 있는지 조회

5. `is_liked` 값에 따라 다음과 같이 처리:
   - `true`인 경우 (좋아요 요청):
     - 기존에 좋아요가 존재하면 → `isLiked` 값을 `false`로 업데이트 (즉, 좋아요 취소 처리)
     - 존재하지 않으면 → `isLiked = true`로 새로운 PostLike 생성 및 저장

   - `false`인 경우 (좋아요 취소 요청):
     - 기존에 좋아요가 존재하면 → `isLiked` 값을 `true`로 업데이트 (즉, 다시 좋아요 처리)
     - 존재하지 않으면 → `isLiked = true`로 새로운 PostLike 생성 및 저장

6. 처리 완료 후 `"success"` 메시지와 함께 200 OK 응답 반환

#### 응답 예시
##### 성공 (200)
```json
{
  "statusCode": "200",
  "data": null
}
```
##### 실패 (401)
```json

 {"statusCode": "401",
  "data": null}

```
##### 실패 (500)
```json
{
  "statusCode": "500",
  "data": null
}
```
</details>