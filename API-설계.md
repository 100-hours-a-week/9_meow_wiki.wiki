# 테이블 정의서



## USERS 테이블 컬럼 목록

| 컬럼명              | 데이터 타입         | 제약 조건                                            | PK/FK | 설명                                       |
|---------------------|----------------------|------------------------------------------------------|--------|--------------------------------------------|
| id                  | `bigint`             | `PRIMARY KEY`, `AUTO_INCREMENT`                     | PK     | 사용자 고유 식별자                         |
| email               | `varchar(30)`        | `NOT NULL`                               |        | 로그인 및 식별용 이메일                    |
| nickname            | `varchar(10)`        | `NOT NULL`                                           |        | 사용자 닉네임                              |
| animal_type         | `enum('cat')`        | `NOT NULL`, `DEFAULT 'cat'`                         |        | 동물 캐릭터 타입 (기본값: 고양이)         |
| profile_image_url   | `text`               |                                                      |        | 프로필 이미지 URL                          |
| created_at          | `timestamp`          | `DEFAULT CURRENT_TIMESTAMP`                         |        | 계정 생성 시각                             |
| updated_at          | `timestamp`          | `DEFAULT CURRENT_TIMESTAMP`, `ON UPDATE CURRENT_TIMESTAMP` |        | 계정 정보 최종 수정 시각                  |

---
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
