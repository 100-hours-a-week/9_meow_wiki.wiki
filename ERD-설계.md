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

## post_likes 테이블



### 컬럼 목록

| 컬럼 이름     | 데이터 타입  | 제약 조건                        | 설명                               |
|---------------|--------------|-----------------------------------|------------------------------------|
| id            | bigint       | PK, 자동 증가                     | 좋아요 레코드의 고유 ID            |
| user_id       | bigint       | NOT NULL, FK (users.id)           | 좋아요를 누른 사용자 ID          |
| post_id       | bigint       | NOT NULL, FK (posts.id)           | 좋아요를 받은 게시글 ID          |
| created_at    | timestamp    | DEFAULT: CURRENT_TIMESTAMP        | 좋아요가 눌린 시간                |

### 설명  
이 테이블은 사용자가 게시글에 대해 좋아요를 눌렀다는 정보를 저장합니다. ;user_id`는 `users` 테이블의 `id`를 참조하는 외래키이며 `post_id`는 `posts` 테이블의 `id`를 참조하는 외래키 입니다. `post_id`와 `user_id`가 결합되어 한 사용자가 특정 게시글에 좋아요를 눌렀음을 나타냅니다. `id`를 단일 기본키로 두되, `user_id` + `post_id` 조합에 대해 유니크 제약(UNIQUE INDEX) 을 걸어 복합키처럼 동작하게 하여, 같은 사용자가 같은 게시글에 여러 번 좋아요를 누를 수 없도록 합니다.

### 기능적 역할  
- 사용자가 게시글에 좋아요를 누른 정보를 저장하며, 이를 기반으로 좋아요 수를 카운트할 수 있습니다.
- 한 게시글에 대해 사용자는 한 번만 좋아요를 누를 수 있습니다.

### 설계 근거
- 좋아요 기능을 효율적으로 구현하기 위해 `post_likes` 테이블을 별도로 두어 게시글의 좋아요 수를 별도로 관리합니다.
- `created_at` 컬럼을 통해 좋아요가 눌린 시간을 기록함으로써, 이후 시간 순으로 좋아요 내역을 추적할 수 있습니다.
- `user_id`와 `post_id`의 조합이 유니크하도록 설정하여, 사용자가 동일 게시글에 대해 여러 번 좋아요를 누를 수 없도록 합니다.



