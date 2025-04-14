# 테이블 정의서



## USERS 테이블 
### 컬럼 목록

| 컬럼명              | 데이터 타입         | 제약 조건                                            | PK/FK | 설명                                       |
|---------------------|----------------------|------------------------------------------------------|--------|--------------------------------------------|
| id                  | `bigint`             | `PRIMARY KEY`, `AUTO_INCREMENT`                     | PK     | 사용자 고유 식별자                         |
| email               | `varchar(30)`        | `NOT NULL`                               |        | 로그인 및 식별용 이메일                    |
| nickname            | `varchar(10)`        | `NOT NULL`                                           |        | 사용자 닉네임                              |
| animal_type         | `enum('cat')`        | `NOT NULL`, `DEFAULT 'cat'`                         |        | 동물 캐릭터 타입 (기본값: 고양이)         |
| profile_image_url   | `text`               |                                                      |        | 프로필 이미지 URL                          |
| created_at          | `timestamp`          | `DEFAULT CURRENT_TIMESTAMP`                         |        | 계정 생성 시각                             |
| updated_at          | `timestamp`          | `DEFAULT CURRENT_TIMESTAMP`, `ON UPDATE CURRENT_TIMESTAMP` |        | 계정 정보 최종 수정 시각                  |

### 설명  
사용자 정보를 저장하는 테이블로, 이메일, 닉네임, 동물 타입, 프로필 이미지 등을 관리합니다.  
다른 테이블(게시글, 댓글, 채팅 등)의 외래 키로 참조되며, 서비스 전반에 걸쳐 사용자 식별의 기준이 됩니다.


### 설계 근거
- `email`은 카카오 로그인에 사용되는 이메일을 가져와 자동으로 입력됩니다.
- 'nickname'은 UI/UX 상의 레이아웃 깨짐 방지 및 커뮤니티 정체성을 고려하여 10자로 제한하였습니다.
- `animal_type`은 enum 타입으로 지정하여 잘못된 입력을 방지하고, 서비스 기획에 따라 고양이를 기본값으로 설정했습니다. 추후 강아지, 토끼 등 다른 타입을 enum에 추가하면 쉽게 확장 가능합니다.
- `profile_image_url`은 텍스트 타입으로 설정하여 다양한 길이의 URL을 수용할 수 있도록 했습니다.
- `created_at`과 `updated_at`은 관리 편의성과 로그 기록 목적을 위해 자동 갱신되도록 설정했습니다.

###  기능적 역할
- 'user_id'는 대부분의 테이블에서 FK로 참조됩니다.
- `animal_type`은 사용자 캐릭터 선택 기능을 위한 필드이며, 추후 enum 값 확장을 통해 다양한 동물 캐릭터를 지원할 수 있습니다.
- `profile_image_url`은 외부 저장소(S3 등)와 연동하여 사용합니다.
---

## Posts 테이블 


### 컬럼 목록

| 컬럼명          | 데이터 타입                              | 제약 조건                                                        | PK/FK | 설명                                     |
|------------------|------------------------------------------|------------------------------------------------------------------|--------|------------------------------------------|
| id               | `bigint`                                 | `PRIMARY KEY`, `AUTO_INCREMENT`                                 | PK     | 게시글 고유 식별자                       |
| user_id          | `bigint`                                 | `NOT NULL`, `FOREIGN KEY` → `users.id`                          | FK     | 게시글 작성자 식별자                     |
| title            | `varchar(20)`                            | `NOT NULL`                                                       |        | 게시글 제목                              |
| content          | `varchar(200)`                           | `NOT NULL`                                                       |        | 게시글 내용 원본(본문 )         |
| fixed_content    | `text`                                   | `NOT NULL`                                                       |        | AI로 말투에 따라 변환된 게시글 내용(수정본)  |
| post_type        | `enum('냥', '행복', '호기심', '슬픔', '까칠', '화남')` | `NOT NULL`                                                       |        | 감정 기반 게시글 유형                   |
| image_url        | `text`                                   |                                                                  |        | 게시글에 첨부된 이미지 URL               |
| like_count       | `int`                                    | `DEFAULT 0`                                                      |        | 게시글 좋아요 수                         |
| comment_count    | `int`                                    | `DEFAULT 0`                                                      |        | 게시글 댓글 수                           |
| view_count       | `int`                                    | `DEFAULT 0`                                                      |        | 게시글 조회 수                           |
| created_at       | `timestamp`                              | `DEFAULT CURRENT_TIMESTAMP`                                     |        | 게시글 생성 시각                         |
| updated_at       | `timestamp`                              | `DEFAULT CURRENT_TIMESTAMP`, `ON UPDATE CURRENT_TIMESTAMP`       |        | 게시글 최종 수정 시각                    |


### 설명  
사용자가 작성한  게시글을 저장하는 테이블입니다.
사용자가 게시글을 입력하고 게시하면 AI서버에서 자동으로 말투 변환되어 변환된 글이 커뮤니티에 표시됩니다.    
게시글에는 제목, 본문 내용, 이미지, 게시글 감정 유형(post_type), 좋아요 수, 댓글 수, 조회 수 등이 포함됩니다.
사용자(user_id)와 연관되어 있어, 어떤 사용자가 작성했는지 식별할 수 있습니다.

### 기능적 역할
- 감정 기반의 커뮤니티 게시글을 저장합니다.
- `post_type`은 감정 표현으로 사용자들이 게시글을 작성할 때 해당되는 감정을 선택하도록 합니다.
- 'post_type'에 따라 'content'가 AI 서버를 거쳐 말투 변환되어 반환되면 'fixed_content'에 저장됩니다.
- `user_id`를 통해 사용자와 연결되며, 게시글 목록 조회 시 필터링 기능으로도 활용됩니다.
- `like_count`, `comment_count`, `view_count`는 각각 게시물에 대한 좋아요 개수, 댓글 개수, 조회수 입니다.

### 설계 근거
- `post_type`을 `ENUM`으로 정의함으로써 AI측과 협의된 감정 카테고리만 허용합니다.
- 향후 감정 유형이 추가될 경우, ENUM 필드의 수정을 통해 추가할 수 있습니다.
- 'title' 컬럼은 UI/UX를 고려하여 20자로 제한하였습니다.
- 'content' 컬럼은 반환 속도와 효율적인 데이터 전송을 고려하여 200자로 제한하였습니다.
- 'image_url'은  외부 저장소(S3 등)와 연동하여 사용합니다.
---

## post_likes 테이블
### 컬럼 목록

| 컬럼 이름     | 데이터 타입  | 제약 조건                        | 설명                               |
|---------------|--------------|-----------------------------------|------------------------------------|
| id            | bigint       | PK, 자동 증가                     | 좋아요 레코드의 고유 ID            |
| user_id       | bigint       | NOT NULL, FK (users.id)           | 좋아요를 누른 사용자 ID          |
| post_id       | bigint       | NOT NULL, FK (posts.id)           | 좋아요를 받은 게시글 ID          |
| created_at    | timestamp    | DEFAULT: CURRENT_TIMESTAMP        | 좋아요가 눌린 시간                |

### 설명  
이 테이블은 사용자가 게시글에 대해 좋아요를 눌렀다는 정보를 저장합니다. 
### 설명
이 테이블은 사용자가 게시글에 대해 좋아요를 눌렀다는 정보를 저장합니다.  
`user_id`는 `users` 테이블의 `id`를 참조하는 외래 키이며, `post_id`는 `posts` 테이블의 `id`를 참조하는 외래 키입니다.  
`post_id`와 `user_id`가 결합되어 한 사용자가 특정 게시글에 좋아요를 눌렀음을 나타냅니다.  
`id`를 단일 기본키로 두되, **`user_id` + `post_id`** 조합에 대해 유니크 제약(UNIQUE INDEX)을 걸어 복합키처럼 동작하게 하여, 같은 사용자가 같은 게시글에 여러 번 좋아요를 누를 수 없도록 합니다.

### 기능적 역할  
- 사용자가 게시글에 좋아요를 누른 정보를 저장하며, 이를 기반으로 좋아요 수를 카운트할 수 있습니다.
- 한 게시글에 대해 사용자는 한 번만 좋아요를 누를 수 있습니다.

### 설계 근거
- 좋아요 기능을 효율적으로 구현하기 위해 `post_likes` 테이블을 별도로 두어 게시글의 좋아요 수를 별도로 관리합니다.
- `created_at` 컬럼을 통해 좋아요가 눌린 시간을 기록함으로써, 이후 개발될 알람 기능에 사용할 수 있다.
- `user_id`와 `post_id`의 조합이 유니크하도록 설정하여, 사용자가 동일 게시글에 대해 여러 번 좋아요를 누를 수 없도록 합니다.
---

## comments 테이블 

### 컬럼 목록

| 컬럼명       | 데이터 타입    | 제약조건                                                              | PK/FK | 설명                     |
|--------------|----------------|------------------------------------------------------------------------|--------|--------------------------|
| id           | bigint          | PRIMARY KEY, AUTO_INCREMENT                                           | PK     | 댓글의 고유 식별자       |
| user_id      | bigint          | NOT NULL, FOREIGN KEY → users(id)                                     | FK     | 댓글 작성자 ID           |
| post_id      | bigint          | NOT NULL, FOREIGN KEY → posts(id)                                     | FK     | 댓글이 달린 게시글 ID    |
| content      | varchar(30)     | NOT NULL                                                              |        | 댓글 본문 (최대 30자)    |
| created_at   | timestamp       | DEFAULT CURRENT_TIMESTAMP                                             |        | 댓글 작성 시간           |
| updated_at   | timestamp       | DEFAULT CURRENT_TIMESTAMP, ON UPDATE CURRENT_TIMESTAMP                |        | 댓글 수정 시간           |

---
### 테이블 설명
**comments** 테이블은 게시글에 작성된 사용자 댓글 정보를 저장하는 테이블입니다.  
각 댓글은 **users* 테이블의 **user_id**와 **posts** 테이블의 **post_id**를 외래 키로 참조합니다.
작성 시각(`created_at`)과 수정 시각(`updated_at`)을 기록하여 댓글 히스토리를 추적할 수 있도록 설계되었습니다.
### 설계 근거 

- 댓글 본문 **content**는  UI/UX를 고려하여 `varchar(30)`으로 제한했습니다. 
- 댓글은 게시글 단위로 연결되므로 **post_id**를 외래 키로 두어 삭제 연동 및 조회 효율성을 고려했습니다.
- 향후 대댓글(댓글에 대한 댓글) 기능이 필요할 경우 `parent_comment_id` 컬럼을 추가하는 방식으로 확장이 가능합니다.
---

## event_posts 테이블 

### 컬럼 목록

| 컬럼명        | 데이터 타입    | 제약조건                                                              | PK/FK | 설명                           |
|---------------|----------------|------------------------------------------------------------------------|--------|--------------------------------|
| id            | bigint         | PRIMARY KEY, AUTO_INCREMENT                                           | PK     | 이벤트 게시글 고유 식별자       |
| user_id       | bigint         | NOT NULL, FOREIGN KEY → users(id)                                     | FK     | 게시글 작성자 ID               |
| image_url     | text           | NOT NULL                                                              |        | 이벤트 게시글 이미지 URL        |
| like_count    | int            | DEFAULT 0                                                             |        | 이벤트 게시글의 좋아요 수       |
| rank_week     | int            | NOT NULL                                                              |        | 이벤트 게시글이 속한 주차       |
| created_at    | timestamp      | DEFAULT CURRENT_TIMESTAMP                                             |        | 게시글 생성 시간               |



### 테이블 설명
`event_posts` 테이블은 이벤트 참여용 게시글을 저장하는 테이블입니다. 여기서 이벤트는 좋아요 수를 기반으로 한 랭킹 이벤트 기능입니다.
이 테이블은 주로 이벤트에 관련된 콘텐츠를 게시하며, 사용자가 이벤트에 참여하거나 조회할 수 있도록 제공합니다.  
이벤트 게시글은 `users` 테이블의 `user_id`를 외래 키로 참조하여 게시글 작성자를 연결하고, `like_count`는 해당 게시글에 대한 좋아요 수를 기록합니다.  
또한 이벤트 게시글의 이미지 URL을 저장하며, 게시글의 생성시간을 기록합니다.

### 설계 근거

- **`image_url`** 필드는 이벤트 게시글에 표시할 이미지를 저장하는 필드로, 이벤트의 시각적 콘텐츠를 전달하기 위해 사용됩니다.
- **`like_count`** 필드는 이벤트 게시글에 대한 좋아요 수를 기록하며 이를 기반으로 랭킹을 보여주며 기본값은 0으로 설정됩니다.
- 게시글 작성자 정보를 저장하는 `user_id`는 `users` 테이블의 `id`를 참조하는 외래 키로 연결되어 있습니다.
- **`rank_week`** 필드는 이벤트가 주차별로 이루어질 것이라 주차별로 게시물의 랭킹을 따로 두기 위하여 설정하였습니다.
- 추후 Redis를 이용하여 랭킹 기능을 개발할 것이라 추가적인 수정이 필요할 수도 있습니다.
- 또한 지금은 부하를 위해 비로그인한 사용자도 좋아요를 누를 수 있으며, 사용자 모두 여러번 좋아요를 누를 수 있게 설계하여 별도의 event_post_like 테이블을 두어 관리하지 않지만 만약 사용자 당 1번씩만 좋아요를 누를 수 있게 수정할려면 추가 테이블을 두는 것을 고려하였습니다.

---
