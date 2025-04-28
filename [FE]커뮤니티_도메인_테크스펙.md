# **배경 (Background)**

- 프로젝트의 도메인(커뮤니티/이벤트/실시간 채팅) 중 **커뮤니티 도메인**의 개발 계획
- 게시글, 댓글 관련 내용 포함
- 도메인에서 다루는 데이터 구조와 어떻게 상태(전역, 로컬, 서버, 캐시…)를 관리할지 정의
- 호출하는 백엔드 API를 정리하고 호출 시점을 명시해서 정리

---

# **목표가 아닌 것 (Non-goals) (Optional)**

> **🤔 이 섹션은 왜 필요한가요?**
> 
> - 프로젝트의 범위를 명확히 합니다. "이번에는 여기까지 한다"를 정의하여, 관련 있지만 이번 범위에 포함되지 않는 내용을 명시합니다.
> - 프로젝트가 불필요하게 커지는 것을 방지하고, 핵심 목표에 집중하도록 돕습니다.

**이번 프로젝트에서 다루지 않는 내용:**

---

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

> **🤔 이 섹션은 왜 필요한가요?**
> 
> - 프론트엔드 구현을 위한 구체적인 기술 계획과 구조를 설명합니다.
> - 사용할 프레임워크, 상태 관리 전략, 컴포넌트 구조, API 연동 방식, 성능 최적화 방안 등을 명시하여 개발의 방향성을 제시하고 코드의 일관성을 유지합니다.

## **아키텍처 개요 (Architecture Overview)**

- **프레임워크/라이브러리:**
    - ver.1 : React (v18) + Vite - 개발 편의성 고려
    - ver.2~ : Next.js (v13) - 라우팅 편의성 및 SSR 고려
    - 자세한 내용은 [위키](https://github.com/100-hours-a-week/9_meow_wiki/wiki/%5BFE%5D%EA%B8%B0%EC%88%A0_%EC%8A%A4%ED%83%9D_%EC%84%A0%EC%A0%95#%ED%94%84%EB%A0%88%EC%9E%84%EC%9B%8C%ED%81%AC) 참고
- **상태 관리 (State Management):** Zustand - Redux보다 쉬운 사용성 & 추후 Redux로 마이그레이션 고려
    - 자세한 내용은 [위키](https://github.com/100-hours-a-week/9_meow_wiki/wiki/%5BFE%5D%EA%B8%B0%EC%88%A0_%EC%8A%A4%ED%83%9D_%EC%84%A0%EC%A0%95#%EC%A0%84%EC%97%AD-%EC%83%81%ED%83%9C-%EA%B4%80%EB%A6%AC-%EB%9D%BC%EC%9D%B4%EB%B8%8C%EB%9F%AC%EB%A6%AC) 참고
- **UI 컴포넌트:** shadcn/ui 커스텀 하여 사용
- **스타일링:** tailwindCSS - shadcn의 기반이 되는 스타일링 라이브러리 / Next.js와 궁합
- **폼(Form) 관리:** 자체 구현
- **데이터 페칭(Data Fetching):** TanStack Query - 무한 스크롤, useMutation 등 다양한 편의 기능 제공
- **SSR / ISR / SSG 적용 범위**
    - `/` : GET 요청을 3개 해야해서 ISR로 점진적 정적 재생성, 이후 무한 스크롤 호출은 CSR
    - `/detail/{postId}` : 게시글 상세보기는 실시간성이 크게 중요하지 않기 때문에 SSR/ISR 댓글 무한스크롤은 어차피 CSR로 따로 추가로 불러오면 됨.
    - `/create` : 사전 데이터 불필요함. ⇒ 작성 도중 데이터는 store에만 저장, 완료 시 API 호출 (CSR)
    - `/edit/{postId}` : 수정 진입 시 게시글 GET 요청과 권한 확인을 위해 SSR

## 주요 페이지(Pages) 구조

### `/` : 메인 페이지

- **주요 기능**: 게시글 조회(강아지/고양이/팔로우하는 친구들만 모아 볼 수 있다.), 이벤트 배너를 통한 홍보, 명예의전냥(이벤트 우승 사진들)
- **사용 컴포넌트**:
    - `Banner` (이벤트/홍보 배너)
    - `Podium` (명예의 전냥)
    - `FilterLabel` (게시글을 필터링 해주는 탭)
    - `PostCard` (게시글)
- **데이터 로딩 시점**:
    - 페이지 진입 시
        - Banner 불러오기 `GET /banners`
        - Podium 불러오기 `GET /event-posts/rankings/weekly-banner`
        - 게시글 목록 불러오기 `GET /posts?page={page}&size=10`
    - FilterLabel 클릭시
        - 필터링 된 게시글 목록 불러오기<br/>
            동물 별 : `GET /posts?post_type={post_type}?page={page}&size=10` <br/>
            팔로우 : `GET /posts/following?page={page}&size=10`
            
- **라우팅**:
    - Banner 클릭시 → event 페이지로 이동 (or 버전 업데이트에 따라 유도하고 싶은 페이지로 이동)
    - 팔로잉 수 클릭시 → 팔로잉 목록 페이지 `/member/{memberId}/following`
    - 사용자 게시글 하나 클릭시 → 게시글 상세 보기 페이지 `/detail/{postId}`
    - 대회 이력 하나 클릭시 → 대회 이력 페이지 `/event/{eventId}`
    - 게시글 옵션 버튼을 통해 수정하기 클릭시 → 게시글 수정 페이지 `edit/{postId}`

### `/detail/{postId}` : 게시글 상세 페이지

- **주요 기능**: 게시글의 상세 정보 조회
- **사용 컴포넌트**:
    - `PostHeader` (게시글 상단)
    - `ImageCarousel` (이미지 탐색)
    - `PostFooter` (좋아요, 댓글 수, 공유하기)
    - `PostContent` (게시글 내용, 작성 시간, 감정)
    - `CommentItem` (댓글 한 개 아이템)
    - `CommentInput` (댓글 작성 input)
- **데이터 로딩 시점**:
    - 페이지 진입 시
        - 게시글 상세 조회 `GET /posts/{post_id}`
        - 게시물 댓글 상세 조회 `GET /posts/{post_id}/comments?page={page}&size=20`
    - 댓글 입력 `POST /posts/{post_id}/comments`
- **라우팅**:
    - `CommentItem`에서 다른 사용자 클릭시 `/member/{memberId}`로 이동

### `/create` : 게시글 작성 페이지

- **주요 기능**: 새로운 게시글을 작성
- **사용 컴포넌트**:
    - `ImageInput` (사진 추가)
    - `PostContentInput` (게시글 내용 작성)
    - `SelectEmotion` (감정 선택)
    - `Button` (취소, 완료 버튼)
- **데이터 로딩 시점**: 없음
    - 게시글 작성 완료 시 `POST /posts`
- **라우팅**:
    - 완료 버튼 클릭시 → 메인 페이지로 라우팅

### `/edit/{postId}` : 게시글 수정 페이지

- **주요 기능**: 게시글을 수정할 수 있는 페이지
- **사용 컴포넌트**:
    - `ImageInput` (사진 추가)
    - `PostContentInput` (게시글 내용 작성)
    - `SelectEmotion` (감정 선택)
    - `Button` (취소, 완료 버튼)
- **데이터 로딩 시점**:
    - 페이지 진입 시
        - 기존 게시글 정보 `GET /posts/{postId}/edit`
- **라우팅**:
    - 완료 버튼 클릭시 → `PATCH /posts/{post_id}`

## **주요 컴포넌트 (Components) 구조**

### `Banner` : 이벤트나 서비스 업데이트 홍보용 배너

> **역할** : 메인 화면 상단에서 이벤트를 홍보하거나 업데이트 된 기능들을 유도하는 배너
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface IBanner {
    	bannerImage: string;
    	onClick?: () => void;	
    }
    ```
    
    - **`bannerImage` (required)** : 배너에 보여지는 이미지
    - `onClick` (optional) : 배너 클릭시 일어나는 이벤트
- **내부 상태 & 이벤트**
    - 배너 클릭시 `onClick` 호출
- **사용 예시 (Usage)**
    
    ```tsx
    import Banner from '@/components/Banner';
    
    function MyPageEditForm() {
    	
        return (
            <div>
                {banners.map((banner) =>
                    <Banner 
                    bannerImage={banner.image}
                    onClick={() => router.push(`/event/${banner.id}`}
                    />
                )}
            </div>
        );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - 배너 종류에 따라서 라우팅을 다르게 해줘야 함
    - 배너가 하나만 있는 경우에는 캐러셀의 버튼이 안 보이도록
    - 배너가 없는 경우에는 화면에서 안 보이도록
- **스타일링**
    - [shadcn의 캐러셀 컴포넌트](https://ui.shadcn.com/docs/components/carousel) 기반으로 제작 예정

### `PodiumItem` : 이벤트 결과 포디움에 들어가는 아이템

> **역할** : 포디움에 들어가는 아이템, 클릭시 해당 이벤트의 이력이나 사용자의 회원 페이지로 이동됨
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface IPodiumItem {
    	image: string;
    	profileImage?: string;
    	nickname: string;
    	animalType: "고양이" | "강아지";
    }
    ```
    
    - **`image` (required)** : 우승한 사진 url
    - `profileImage` (optional) : 사용자의 프로필 사진
    - **`nickname` (required)** : 사용자의 닉네임
    - **`animalType` (required)** : 사용자의 동물 종류
- **내부 상태 & 이벤트**
    - 사진 부분 클릭시 해당 이벤트로 이동함 (`/events/{event_id}`)
    - 사용자 정보 부분은 `UserItem`으로, 클릭시 회원 페이지로 이동
- **사용 예시 (Usage)**
    
    ```tsx
    import PodiumItem from '@/components/PodiumItem';
    
    function MyPageEditForm() {
    	
        return (
            <div>
                <PodiumItem
                    image={image}
                    profileImage={profileImage}
                    nickname={nickname}
                    animalType={animalType}
                />
            </div>
        );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - `profileImage` 없는 경우 기본 이미지 띄움 (`UserItem` 안에서 처리될 예정)
- **스타일링**
    - 특이사항 없음

### `Podium` : 이벤트 결과를 띄워줌

> **역할** : 이전 주 미스코리냥 대회의 결과 1, 2, 3등의 사진을 띄워주는 포디움
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface IPodium {
    	podiumList: IPodiumItem[];
    }
    ```
    
    - **`podiumList` (required)** : 명예의 전냥에 올라갈 3개 사진/사용자의 정보
- **내부 상태 & 이벤트**
    - 하위 컴포넌트인 `PodiumItem`에서 처리됨
- **사용 예시 (Usage)**
    
    ```tsx
    import Podium from '@/components/Podium';
    
    function MainPage() {
    	
      return (
        <div>
    	    <Podium
    		    podiumList={podiumList}
    	    />	   
        </div>
      );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - 1, 2, 3등만 불러오도록 명확히 해야 함 = 리스트가 4개 이상일 수 없음
- **스타일링**
    - 특이사항 없음

### `FilterLabel` : 게시글의 필터

> **역할** : 게시글을 필터링(고양이 게시글만, 강아지 게시글만, 팔로우한 친구들의 게시글만) 해 주는 기능
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface IFilterLabel {
    	labels: string[];
    }
    ```
    
    - **`labels` (required)** : 라벨 종류
- **내부 상태 & 이벤트**
    - 라벨 하나 클릭 할 때마다 게시글 `GET` 요청
    - `selectedLabel`
        - 초기값 : 전체 (`labels[0]`)
        - 업데이트 : label 선택(클릭)할 때 마다
- **사용 예시 (Usage)**
    
    ```tsx
    import FilterLabel from '@/components/FilterLabel';
    
    function MainPage() {
    	
        return (
            <div>
                <FilterLabel
                    labels={["전체", "냥", "멍", "칭구"]}
                />	   
            </div>
        );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - labels 안에 아무것도 없으면 이 컴포넌트 자체를 안보여줌
- **스타일링**
    - [shadcn의 badge](https://ui.shadcn.com/docs/components/badge) 활용
    - 특이사항 없음

### `ImageCarousel` : 게시글의 이미지 탐색하는 캐러셀 컴포넌트

> **역할** : 게시글의 이미지를 탐색할 수 있는 캐러셀 컴포넌트, 좌우 버튼을 통해 탐색할 수 있음
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface IImageCarousel {
    	images: string[];
    }
    ```
    
    - **`images` (required)** : 이미지 배열
- **내부 상태 & 이벤트**
    - 좌/우 버튼 클릭시 이미지 이동 (ex. 왼쪽에 있던 이미지가 중앙으로 옴)
- **사용 예시 (Usage)**
    
    ```tsx
    import ImageCarousel from '@/components/ImageCarousel';
    
    function PostDetailPage() {
    	
      return (
        <div>
    	    <ImageCarousel
    		    images={["url.com", "url.com"]}
    	    />	   
        </div>
      );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - 첫번째 사진이나 마지막 사진은 좌 또는 우 버튼 disable
- **스타일링**
    - shadcn 캐러셀 컴포넌트 : [https://ui.shadcn.com/docs/components/carousel](https://ui.shadcn.com/docs/components/carousel)
        
        활용 예정
        

### `CommentItem` : 댓글 컴포넌트

> **역할** : 댓글 하나를 보여주는 컴포넌트, 닉네임 클릭시 회원 페이지로 이동
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface ICommentItem {
    	userInfo: IUserItem;
    	timestamp: Date;
    	content: string;
    }
    ```
    
    - **`userInfo` (required)** : 작성자의 인포 (하위 컴포넌트인 `UserItem`에게 데이터를 주기 위한 것)
    - **`timestamp` (required)** : 작성 시기
    - **`content` (required)** : 댓글 내용
- **내부 상태 & 이벤트**
    - `userInfo`는 내부 컴포넌트인 `UserItem`으로 내려줌
- **사용 예시 (Usage)**
    
    ```tsx
    import CommentItem from '@/components/CommentItem';
    
    function PostDetailPage() {
    	
        return (
            <div>
                {comments.map((comment) => {
                    const userInfo = {
                            userId: comment.userId;
                            profileImage: comment.userProfileImage;
                            nickname: comment.userNickname;
                            animalType: comment.userAnimalType;
                        }
                    <CommentItem 
                        userInfo={userInfo}
                        timestamp={comment.created_at}
                        content={comment.content}
                    />
                    }); 
                }
            </div>
        );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - 없음
- **스타일링**
    - 특이사항 없음

### `CommentInput` : 댓글 입력 컴포넌트

> **역할** : 댓글을 작성할 수 있는 textArea 컴포넌트
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface ICommentInput {
    }
    ```
    
    - props 불필요
- **내부 상태 & 이벤트**
    - `value`
        - 초기값 : 빈 string
        - 업데이트 : textArea의 `onChange`
    - 작성 완료 버튼 누르면 `POST` 요청으로 댓글 등록
    - `onChange`시에 유효성 검사하는 함수 실행
- **사용 예시 (Usage)**
    
    ```tsx
    import CommentInput from '@/components/CommentInput';
    
    function PostDetailPage() {
    	
        return (
            <div>
                <CommentInput />
            </div>
        );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - 유효성 검사에 통과하지 못하면 작성 버튼 disabled, helper text 빨간색 (80/50)
        - 1자 이상, 50자 이하
- **스타일링**
    - 화면 하단에 fixed
    - [shadcn의 textarea](https://ui.shadcn.com/docs/components/textarea) 활용

### `CreatePostForm` : 게시글 작성 폼

> **역할** : 새로운 게시글 작성을 위한 폼
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface ICreatePostForm {
    }
    ```
    
    - props 불필요
- **하위 컴포넌트**
    - `ImageInput` (사진 추가)
    - `PostContentInput` (내용 작성)
    - `SelectEmotion` (감정 선택)
- **내부 상태 & 이벤트**
    - `createPostStore`에서 가져온 값 하위 컴포넌트로 뿌려줌
    - 취소 버튼 누르면 `createPostStore`의 값을 초기화
    - 완료 버튼 누르면 `createPostStore`의 값을 가지고 게시글 `POST` 요청
    - `isCompleteButtonAllowed` 완료 버튼 disable 할지
        - 초기값 : `true`
        - 하위 컴포넌트에서 업데이트
- **사용 예시 (Usage)**
    
    ```tsx
    import CreatePostForm from '@/components/CreatePostForm';
    
    function CreatePostPage() {
    	
      return (
        <div>
    	    <CreatePostForm />
        </div>
      );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - content가 유효성에 어긋나면 완료 버튼 disable (`setCompleteButtonAllowed` 를 하위로 내려줌)
- **스타일링**
    - 특이사항 없음

### `EditPostForm` : 게시글 수정 폼

> **역할** : 게시글 수정을 위한 폼
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface IEditPostForm {
    }
    ```
    
    - props 불필요
- **하위 컴포넌트**
    - `ImageInput` (사진 추가)
    - `PostContentInput` (내용 작성)
    - `SelectEmotion` (감정 선택)
- **내부 상태 & 이벤트**
    - `editPostStore`에서 가져온 값 하위 컴포넌트로 뿌려줌
    - 취소 버튼 누르면 `editPostStore`의 값을 초기화
    - 완료 버튼 누르면 `editPostStore`의 값을 가지고 게시글 수정 `PUT` 요청
    - `isCompleteButtonAllowed` 완료 버튼 disable 할지
        - 초기값 : `true`
        - 하위 컴포넌트에서 업데이트
- **사용 예시 (Usage)**
    
    ```tsx
    import EditPostForm from '@/components/EditPostForm';
    
    function EditPostPage() {
    	
      return (
        <div>
    	    <EditPostForm />
        </div>
      );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - content가 유효성에 어긋나면 완료 버튼 disable (`setCompleteButtonAllowed` 를 하위로 내려줌)
- **스타일링**
    - 특이사항 없음

### `ImageInput` : 게시글 사진 입력

> **역할** : 게시글에서 사진을 입력할 수 있다.
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface IImageInput {
    	images: (string | File)[];
    	addImage: (image: File) => void;
    	removeImage: (index: number) => void;
    }
    ```
    
    - `images` : 사진 배열
    - `addImage` : 사진을 추가하는 action
    - `removeImage` : 사진을 삭제하는 action
- **내부 상태 & 이벤트**
    - `images` (`createPostStore` / `editPostStore`)
        - 업데이트 : 사진 추가하면 배열에 추가, 삭제 버튼 누르면 해당 사진 배열에서 제거
        - 제한 : 배열 길이는 3 이하
        - 이 이미지들이 사진 추가 버튼 옆에 나열되는 것
    - 사진 옆의 삭제 버튼을 누르면 사진이 사라짐
    - 사진 추가 버튼을 누르면 파일을 선택해서 넣을 수 있음
- **사용 예시 (Usage)**
    
    ```tsx
    import ImageInput from '@/components/ImageInput';
    
    function CreatePostPage() {
    
    	const {images, addImage, removeImage} = createPostStore();
    	
        return (
            <div>
                <ImageInput 
                    images={images}
                    addImage={addImage}
                    removeImage={removeImage}
                />
            </div>
        );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - image 형식의 파일만 전달 받을 수 있음
    - 이미지가 3장이 꽉 차면 사진 추가 버튼은 아예 사라짐
    - helper text(ex. 2/3)로 몇장 추가 되어있는지 보여주기
- **스타일링**
    - 각 네모 border-radius: 0.75em;
    - 사진은 정방형으로 잘라서 보여짐

### `PostContentInput` : 게시글 내용 작성

> **역할** : 게시글의 내용을 입력한다.
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface IPostContentInput {
    	content: string;
    	setContent: (value: string) => void;
    	setCompleteButtonAllowed?: (val: boolean) => void
    }
    ```
    
    - `content` : 내용
    - `setContent` : 내용 업데이트를 위한 action
    - `setCompleteButtonAllowed` : 완료 버튼의 disable/active 여부 결정하기 위한 함수
- **내부 상태 & 이벤트**
    - `content` (`createPostStore` / `editPostStore`)
        - 업데이트 : textArea의 `onChange`
    - `onChange` 시에 유효성 검사 함수 실행
        - 이 때 `setCompleteButtonAllowed` 실행
- **사용 예시 (Usage)**
    
    ```tsx
    import PostContentInput from '@/components/PostContentInput';
    
    function EditPostForm() {
    	const {content, setContent} = editPostStore();
    	const [isCompleteButtonAllowed, setCompleteButtonAllowed] = useState(true);
        return (
            <div>
                <PostContentInput
                    content={content}
                    setContent={setContent}
                    setCompleteButtonAllowed={setCompleteButtonAllowed}
                />
            </div>
        );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - 최소 1자 ~ 최대 200자 ⇒ 아닌 경우 게시글 완료 버튼 disable (`setCompleteButtonAllowed`)
- **스타일링**
    - border-radius: 0.75em;

### `SelectEmotion` : 게시글의 감정 선택

> **역할** : 게시글의 내용을 입력한다.
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    type TEmotion = "선택없음" | "☺️행복" | "🧐호기심" | "😭슬픔" | "🫤까칠" | "🤬화남";
    interface ISelectEmotion {
    	emotion: TEmotion;
    	setEmotion: (emotion: TEmotion) => void;
    }
    ```
    
    - `emotion` : 기존의 감정
    - `setEmotion` : 감정 업데이트하는 action
- **내부 상태 & 이벤트**
    - `emotion` (`createPostStore` / `editPostStore`)
        - 업데이트 : radio group의 `onChange` 시에 `setEmotion`
- **사용 예시 (Usage)**
    
    ```tsx
    import SelectEmotion from '@/components/SelectEmotion';
    
    function EditPostForm() {
    	const {emotion, setEmotion} = editPostStore();
        return (
            <div>
                <SelectEmotion emotion={emotion} setEmotion={setEmotion} />
            </div>
        );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - 없음, 없도록 해야함. radio 버튼 하나만 선택할 수 있도록
- **스타일링**
    - [shadcn의 radio group](https://ui.shadcn.com/docs/components/radio-group) 활용
    - border-radius: 0.75em;

## 컴포넌트 관계

```mermaid
flowchart TD
  MainPage:::page

  Banner:::form
  Podium:::form
  FilterLabel:::form
  PostCard:::form
  
  PodiumItem:::input
  
  linkStyle default stroke:#333,stroke-width:2px

	MainPage --> Banner
	MainPage --> Podium
	MainPage --> FilterLabel
	MainPage --> PostCard
	
	Podium --> PodiumItem
  
  classDef page fill:#E0F2FE,stroke:#0284C7,stroke-width:2px;
  classDef form fill:#DDF,stroke:#339,stroke-width:2px;
  classDef input fill:#FDE68A,stroke:#DAA520,stroke-width:1.5px;
```

```mermaid
flowchart TD
  PostDetailPage:::page

  ImageCarousel:::form
  CommentItem:::form
  CommentInput:::form
  
  linkStyle default stroke:#333,stroke-width:2px

	PostDetailPage --> ImageCarousel
	PostDetailPage --> CommentItem
	PostDetailPage --> CommentInput
  
  classDef page fill:#E0F2FE,stroke:#0284C7,stroke-width:2px;
  classDef form fill:#DDF,stroke:#339,stroke-width:2px;
```

```mermaid
flowchart TD
	CreatePostPage:::page
	EditPostPage:::page
	
  CreatePostForm:::form
	EditPostForm:::form 
	
  ImageInput:::input
  PostContentInput:::input
  SelectEmotion:::input
  
  linkStyle default stroke:#333,stroke-width:2px

	CreatePostPage --> CreatePostForm
	EditPostPage --> EditPostForm
  CreatePostForm --> ImageInput
  CreatePostForm --> PostContentInput
  CreatePostForm --> SelectEmotion
  EditPostForm --> ImageInput
  EditPostForm --> PostContentInput
	EditPostForm --> SelectEmotion
  
  classDef page fill:#E0F2FE,stroke:#0284C7,stroke-width:2px;
  classDef form fill:#DDF,stroke:#339,stroke-width:2px;
  classDef input fill:#FDE68A,stroke:#DAA520,stroke-width:1.5px;
```

## **상태 관리 전략 (State Management Strategy)**

- **Global State (Zustand Stores):**
    - `createPostStore` : 게시글 작성 중 상태
        - `images`
        - `content`
        - `emotion`
    - `editPostStore` : 수정하는 게시글의 상태
        - `images`
        - `content`
        - `emotion`
- **Local State**
    - 완료 버튼이 disable 되어야 하는지 등 컴포넌트 내부에서만 사용되는 상태들

## **API 연동 (API Integration)**

- **호출할 백엔드 API 목록**
    - `GET /banners` (배너 불러오기)
    - `GET /event-posts/rankings/weekly-banner` (Podium 불러오기)
    - `GET /posts?page={page}&size=10` (게시글 목록 불러오기)
    - 필터링 된 게시글 목록 불러오기
        
        동물 별 : `GET /posts?post_type={post_type}?page={page}&size=10` 
        
        팔로우 : `GET /posts/following?page={page}&size=10`
        
    - `GET /posts/{post_id}` (게시글 상세 조회)
    - `GET /posts/{post_id}/comments?page={page}&size=20` (게시물 댓글 상세 조회)
    - `POST /posts/{post_id}/comments` (댓글 입력)
    - `POST /posts` (게시글 작성)
    - `GET /posts/{postId}/edit` (게시글 수정을 위한 정보 조회)
    - `PATCH /posts/{post_id}` (게시글 수정)
- **API 호출 처리**
    - API 로딩 중인 경우 “로딩 중”이라는 표시
    - 실패한 경우 에러 메시지 표시

## **폼 처리 및 유효성 검증 (Forms & Validation)**

- 상태 Global State로 관리
    - onChange마다 유효성 검증
    - 제출은 Global State에 있는 것 담아서

## **라우팅 (Routing)**

- `react-router-dom`의 Browser Router 사용
    - Next.js로 마이그레이션 후에는 File-based Routing 사용 예정
    - 이를 고려하여 폴더 구조를 라우터 기반으로 제작 예정

---

# **이외 고려사항들 (Other Considerations) (Optional)**

<aside>
💡

**🤔 이 섹션은 왜 필요한가요?**

- 프론트엔드 개발 시 특별히 신경 써야 할 비기능적 요구사항이나 협업 관련 내용을 다룹니다.
- 테스트 전략, UI 일관성 유지 방안, 에러 처리 정책, 로깅/모니터링 계획 등을 포함할 수 있습니다.
</aside>

- **테스트 전략:**
    - **Unit Test:**
        - 유효성 검사 등 주요 함수
        - Form 컴포넌트 React Testing Library

---

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

> **🤔 이 섹션은 왜 필요한가요?**
> 
> - 프론트엔드 개발 중 발생하는 기술적/정책적 질문이나 다른 팀(백엔드, 기획, 디자인)과의 협의가 필요한 사항을 명시합니다.
> - 구현 전에 불확실한 부분을 해소하고 의사결정을 돕습니다.

---

# **용어 정의 (Glossary) (Optional)**

> **🤔 이 섹션은 왜 필요한가요?**
> 