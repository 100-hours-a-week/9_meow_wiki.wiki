# **배경 (Background)**

- 프로젝트 전체에서 공통으로 사용되는 컴포넌트에 대한 설계
- 해당 컴포넌트에 포함되는 라우팅, props, 스타일 계획

---

# **목표가 아닌 것 (Non-goals) (Optional)**

>   
> **🤔 이 섹션은 왜 필요한가요?**
> 
> - 프로젝트의 범위를 명확히 합니다. "이번에는 여기까지 한다"를 정의하여, 관련 있지만 이번 범위에 포함되지 않는 내용을 명시합니다.
> - 프로젝트가 불필요하게 커지는 것을 방지하고, 핵심 목표에 집중하도록 돕습니다.

**이번 프로젝트에서 다루지 않는 내용:**

- **페이지** : 도메인 별 페이지는 도메인 별 테크스펙 문서에 작성됩니다. 전체 프로젝트에서 활용되는 공통 컴포넌트에 대한 내용만 포함되며, 개별 페이지는 포함되지 않습니다.

---

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

>   
> **🤔 이 섹션은 왜 필요한가요?**
> 
> - 프론트엔드 구현을 위한 구체적인 기술 계획과 구조를 설명합니다.
> - 사용할 프레임워크, 상태 관리 전략, 컴포넌트 구조, API 연동 방식, 성능 최적화 방안 등을 명시하여 개발의 방향성을 제시하고 코드의 일관성을 유지합니다.


## **아키텍처 개요 (Architecture Overview)**

- **프레임워크/라이브러리:** React (v19) + Vite (v6) 개발 편의성 고려
- **상태 관리 (State Management):** Zustand 간단한 사용성 ⇒ 개발 속도 향상
- **UI 컴포넌트:** `shadcn/ui` 기본 UI, 커스텀 가능, 의존성 불필요 ⇒ 빠른 개발 가능성
- **스타일링:** `tailwindCSS` shadcn과의 호환성, 빠른 개발, 기복적인 디자인 시스템 제공

## **주요 컴포넌트 구조**

> 주요 컴포넌트의 구조를 설명합니다.
> 

### `Header` : 상단에 떠 있는 컴포넌트

> **역할** : 로고를 보여주며 어디서든 메인 페이지로 이동할 수 있으며, 알림 목록으로 이동할 수 있다.
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface IHeader {
    }
    ```
    
    - props 불필요
- **내부 상태 & 이벤트**
    - `isLoggedIn` : 로그인 되었는지 확인
    - `notiCount` : 알림 개수
    - 로고 버튼 클릭시 메인 페이지(`/`)로 라우트
    - 알림 버튼 클릭시 알림 페이지로 라우트
- **사용 예시 (Usage)**
    
    ```tsx
    import Header from '@/components/Header';
    
    function HomePage() {
      return (
        <div>
          <Header />
        </div>
      );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - 로그인 되어있지 않으면 알림 버튼 자체를 안 띄움
- **스타일링**
    - 화면 최상단에 `fixed`로 고정
    - bottom border : 1px

### `NavigationBar` : 화면 최하단에 있으며 페이지를 이동할 수 있는 컴포넌트

> **역할** : 어떤 페이지에서든 최하단에 위치하여 다른 페이지로 이동할 수 있다.
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface INavigationBar {
    }
    ```
    
    - props 불필요
- **내부 상태 & 이벤트**
    - `isLoggedIn` : 로그인 되었는지 확인
    - `profileImg` : 로그인 되어있으면 띄울 프로필 이미지
    - **홈 버튼** 클릭시 ⇒ **메인 페이지(`/`)** 로 라우트
    - **달력 버튼** 클릭시 ⇒ **이벤트 페이지**로 라우트
    - **`+` 버튼** 클릭시 ⇒ **게시글 작성 페이지**로 라우트
    - **채팅 버튼** 클릭시 ⇒ **실시간 채팅 페이지**로 라우트
    - **프로필 버튼** 클릭시 ⇒ **로그인 or 나의 프로필 페이지**로 라우트
- **사용 예시 (Usage)**
    
    ```tsx
    import NavigationBar from '@/components/NavigationBar';
    
    function HomePage() {
      return (
        <div>
          <NavigationBar />
        </div>
      );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - `+` 버튼 클릭시 로그인 안 되어 있으면 로그인 하겠냐는 모달 띄움
    - 로그인 안 되어 있으면 프로필 버튼에 default image 띄움
- **스타일링**
    - 화면 최하단에 `fixed`로 고정

### `ConfirmModal` : 사용자에게 재확인을 받기 위한 모달 컴포넌트

> **역할** : confirm을 위한 모달
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface IModal {
    	questionText: string;
    	cancelText: string;
    	confirmText: string;
    	onConfirm: () => void;
    }
    ```
    
    - **`questionText` (required)** : 모달에 띄울 질문 text
    - **`cancelText` (required)** : 모달을 닫는 (취소하는) 버튼 text
    - **`confirmText` (required)** : confirm을 위한 버튼 text
    - **`onConfirm` (required)** : confirm 시에 발생할 로직
- **내부 상태 & 이벤트**
    - **store(zustand)** 로 모달 열림/닫힘을 제어
    - **cancel 버튼**을 누르면 모달 닫힘
    - **confirm 버튼**을 누르면 **`onConfirm`** 이 수행됨
- **사용 예시 (Usage)**
    
    ```tsx
    import Modal from '@/components/Modal';
    
    function CancelConfirm() {
      const { isModalOpen } =	useModalStore(false);
      const { mutate } = useCancelMutation();
    	
      return (
        <div>
          {isModalOpen && 
            <Modal 
              questionText="정말 취소할거냥?" 
              cancelText="아니다옹..." 
              confirmText="£냥!" 
              onConfirm={() => mutate({ postId })}
            />}
        </div>
      );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - confirm 을 통해 `onConfirm` 액션을 수행했는데 실패한 경우 ⇒ 에러 메시지 & 모달 계속 열어두기
    - 모달 뒤쪽의 페이지에는 event 이루어지지 않도록
- **스타일링**
    - 배경 dimmed 되도록
    - modal 생기고 사라지는 애니메이션
        - 등장 애니메이션 : `scale(0.9) → scale(1.0)` + `opacity 0 → 1`
    - 모서리 둥글게 (`border-radius: 1em`)

### `IconButton`: `NavigationBar` 등에 쓰이는 아이콘 버튼 컴포넌트

> **역할** : 아이콘만 가진 버튼입니다.
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface IIconButton {
      onClick: () => void;
      icon: React.ElementType;
    }
    ```
    
    - **`onClick` (required)** : 버튼 클릭시 이벤트
    - **`icon` (required)** : 버튼 안에 들어가는 icon
- **내부 상태 & 이벤트**
    - 버튼 클릭시 `onClick` 액션 실행됨
- **사용 예시 (Usage)**
    
    ```tsx
    import IconButton from '@/components/Button';
    
    function NavigationBar() {
      return (
        <div>
          <IconButton 
            onClick={() => console.log("클릭됐다냥!")}
            icon={<HomeIcon />}
          />
        </div>
      );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - 없음
- **스타일링**
    - 모서리 둥글게 (`border-radius: 0.25em`)
    - hover / click 시에 더 진한 색상
    - focused 되었을 때 outline 색상 진한 갈색(orange-950)

### `Button`: 프로젝트에 쓰이는 버튼 컴포넌트

> **역할** : 텍스트만 있는 버튼입니다.
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface IButton {
      onClick: () => void;
      text?: string;
      variant?: "primary" | "secondary";
      style?: "solid" | "outlined";
    }
    ```
    
    - **`onClick` (required)** : 버튼 클릭시 이벤트
    - **`text` (optional)** : 버튼 안에 들어가는 text
    - icon (optional) : 버튼 안에 들어가는 icon 컴포넌트
    - **`variant` (optional, 기본값 primary)** : 버튼의 형태(색상)을 지정 (primary는 orange, secondary는 pink)
    - **`style` (optional, 기본값 solid)** : 버튼의 형태(stroke vs. filled)를 지정
- **내부 상태 & 이벤트**
    - 버튼 클릭시 `onClick` 액션 실행됨
- **사용 예시 (Usage)**
    
    ```tsx
    import Button from '@/components/Button';
    
    function Modal() {
      return (
        <div>
          <Button 
            onClick={() => console.log("클릭됐다냥!")}
            text="버튼이다냥"
            variant="secondary"
            style="outlined"
          />
        </div>
      );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - 없음
- **스타일링**
    - 모서리 둥글게 (`border-radius: 0.25em`)
    - hover / click 시에 더 진한 색상
    - focused 되었을 때 outline 색상 진한 갈색(orange-950)

### `PostHeader` : 게시글의 윗부분

> **역할** : 게시글 작성자의 간단 정보를 보여주고, 본인의 게시글인 경우 옵션 버튼을 제공한다.
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface IPostHeader {
      profileImg?: string;
      nickname: string;
      animalType: "고양이" | "강아지";
      userId: number;
    }
    ```
    
    - `profileImg` (optional) : 작성자의 프로필 이미지 url
    - **`nickname` (required)** : 작성자의 닉네임
    - **`animalType` (required)** : 작성자의 동물 종류
    - **`userId` (required)** : 작성자의 `userId`, 사용자의 게시글인지 판단하기 위함
- **내부 상태 & 이벤트**
    - 사용자의 `userId`와 작성자의 `userId` 비교하여 `isMyPost`인지 확인 (사용자가 로그인 안한 경우 `isMyPost`는 `false`)
    - 옵션버튼 클릭시 context menu가 열림
    - context menu의 수정하기 클릭시 수정하기 페이지로 이동, 삭제하기 클릭시 삭제 되묻는 모달 열림
- **사용 예시 (Usage)**
    
    ```tsx
    import PostHeader from '@/components/PostHeader';
    
    function Post() {
      return (
        <div>
          <PostHeader 
            profileImg="url.com" 
            nickname="티미네냥이" 
            animalType="고양이" 
            userId="3" 
          />
        </div>
      );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - 프로필 이미지가 없는 경우 default 이미지(static) 보여줌
    - 사용자가 로그인을 안한 경우, 모든 게시글에서 옵션 버튼 안 보여짐 (= `isMyPost`는 `false`임)
- **스타일링**
    - 특이사항 없음

### `PostFooter` : 게시글의 아랫부분

> **역할** : 게시글의 좋아요 수, 댓글 수를 보여주고, 좋아요 버튼/댓글 버튼/공유 버튼을 제공한다.
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface IPostFooter {
      postId: number;
      didLike: boolean;
      likeCount: number;
      commentCount: number;
    }
    ```
    
    - **`postId` (required)** : 해당 게시글의 id 값
    - **`didLike` (required)** : 사용자가 해당 게시물에 좋아요를 눌렀는지 여부
    - **`likeCount` (required)** : 좋아요 개수
    - **`commentCount` (required)** : 댓글 개수
- **내부 상태 & 이벤트**
    - 좋아요 버튼 눌렀을 때 좋아요 POST 요청
    - 댓글 버튼 눌렀을 때 게시글 상세 보기 페이지로 `/detail/{postId}`
    - 공유 버튼 눌렀을 때 클립보드에 URL 복사 `{도메인}/detail/{postId}`
- **사용 예시 (Usage)**
    
    ```tsx
    import PostFooter from '@/components/PostFooter';
    
    function Post() {
      return (
        <div>
          <PostFooter 
            didLike={true}
            likeCount={15}
            commentCount={3}
          />
        </div>
      );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - 좋아요 버튼 눌렀을 때 로그인 안 되어 있는 경우 (`401 unauthorized` 응답을 받으면 or 토큰이 없으면) 로그인 페이지로 이동
    - 좋아요나 댓글 개수가 0인 경우 표시하지 않음
- **스타일링**
    - 특이사항 없음

### `PostContent` : 게시글 내용 부분

> **역할** : 게시글의 내용과 시간, 감정을 보여준다.
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface IPostContent {
      postId: number;
      thumbnail?: string;
      content: string;
      timestamp: Date;
      emotion: "선택없음" | "☺️행복" | "🧐호기심" | "😭슬픔" | "🫤까칠" | "🤬화남";
    }
    ```
    
    - **`postId` (required)** : 게시글의 id 값
    - **`thumbnail` (optional)** : 게시글의 썸네일
    - **`content` (required)** : 게시글 내용
    - **`timestamp` (required)** : 게시글 작성 시기
    - **`emotion` (required)** : 게시글의 감정
- **내부 상태 & 이벤트**
    - 이 부분 클릭시 게시글 상세 보기 페이지로 `/detail/{postId}`
- **사용 예시 (Usage)**
    
    ```tsx
    import PostFooter from '@/components/PostFooter';
    
    function Post() {
      return (
        <div>
          <PostFooter 
            didLike={true}
            likeCount={15}
            commentCount={3}
          />
        </div>
      );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - `thumbnail` 없는 경우는 글만 보여줌
    - `emotion` 이 “선택없음”인 경우 표시 안 함
- **스타일링**
    - 특이사항 없음

### `PostCard` : 게시글

> **역할** : 게시글을 간단하게 보여준다.
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface IPostCard {
      postInfo: IPostInfo;
    }
    ```
    
- **내부 상태 & 이벤트**
    - **`headerInfo`** : `PostHeader`에 필요한 정보 ⇒ `PostHeader` 컴포넌트로 내려주기
    - **`footerInfo`** : `PostFooter`에 필요한 정보 ⇒ `PostFooter` 컴포넌트로 내려주기
    - 작성 시기 값을 문자열로 변환
    - content, thumbnail 부분 클릭시 게시글 상세 보기 페이지로 이동 `/detail/{postId}`
    - 본인이 작성한 게시글이라면, 옵션 버튼을 통해 context menu를 띄울 수 있음
- **사용 예시 (Usage)**
    
    ```tsx
    import PostCard from '@/components/PostCard';
    
    function PostList() {
      return (
        <div>
          {posts.map((post) => <PostCard postInfo={post}/>)}
        </div>
      );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - 게시글 이미지가 없는 경우에는 안 보여지도록
    - 감정 없는 경우 안 보여지도록
- **스타일링**
    - 특이사항 없음

### `ContextMenu` : 게시글 옵션 버튼 클릭시 나오는 context menu

> **역할** : 게시글 옵션 버튼 클릭시 나오는 context menu로, 게시글 삭제 및 수정이 가능하다.
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface IContextMenu {
    }
    ```
    
    - props 불필요
- **내부 상태 & 이벤트**
    - 수정하기 버튼 → 해당 게시글 수정 페이지로 라우트 (`/edit/{postId}`)
    - 삭제하기 버튼 → 해당 게시글 삭제 다시 물어보는 모달 띄우고 삭제 `DELETE` 요청
- **사용 예시 (Usage)**
    
    ```tsx
    import ContextMenu from '@/components/ContextMenu';
    
    function MemberPage() {
      const [isContextMenuOpen, setContextMenuOpen] = useState(false);
      
      return (
        <div>
          {isContextMenuOpen && <ContextMenu />}
        </div>
      );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - 없음
- **스타일링**
    - z-index 높게
    - relative로 context menu의 위치 지정할 필요 있음
    - [shadcn의 context menu](https://ui.shadcn.com/docs/components/context-menu) or [drop down](https://ui.shadcn.com/docs/components/dropdown-menu) 활용

### `UserItem` : 사용자의 아바타 컴포넌트

> **역할** : 사용자의 아바타 컴포넌트로, 클릭시 해당 사용자의 회원 페이지로 라우팅
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface IUserItem {
    	userId: number;
    	profileImage?: string;
    	nickname: string;
    	animalType: "고양이" | "강아지";
    }
    ```
    
    - **`userId` (required)** : 사용자의 id값
    - `profileImage` (optional) : 사용자의 프로필 사진 url
    - **`nickname` (required)** : 사용자의 닉네임
    - **`animalType` (required)** : 사용자의 동물 종류
- **내부 상태 & 이벤트**
    - 클릭시 `/member/{memberId}`로 라우팅 됨
- **사용 예시 (Usage)**
    
    ```tsx
    import UserItem from '@/components/UserItem';
    
    function FollowerPage() {
      return (
        <div>
          <UserItem 
            userId={user.id} 
            profileImage={user.profileImage} 
            nickname={user.nickname}
            animalType={user.animalType}
          />
        </div>
      );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - `profileImage` 없는 경우 default 이미지 보여줌
- **스타일링**
    - width: fill-content
    - [shadcn의 Avatar 컴포넌트](https://ui.shadcn.com/docs/components/avatar) 활용

## 컴포넌트 관계

```mermaid
graph TD
  ConfirmModal --> Button
```

```mermaid
graph TD
  NavigationBar --> IconButton
```

```mermaid
graph TD
  PostCard --> PostHeader
  PostCard --> PostFooter
  PostCard --> PostContent
  PostCard --> ContextMenu
  PostHeader --> UserItem
```

## **상태 관리 전략 (State Management Strategy)**

- **Global State (Zustand Stores):**
    - `modalStore`: 모달이 열렸는지

## **라우팅 (Routing)**

- `react-router-dom`의 Browser Router 사용
    - Next.js로 마이그레이션 후에는 File-based Routing 사용 예정
    - 이를 고려하여 폴더 구조를 라우터 기반으로 제작 예정
- `NavigationBar` 컴포넌트에서 페이지 이동은 Client-side Navigation(`<Link/>`) 활용
- 게시글 작성 / 마이페이지 버튼은 인가(Authorization) 필요한 페이지
    
    ⇒ 비로그인 시 로그인 페이지로 리다이렉트
    

---

# **이외 고려사항들 (Other Considerations) (Optional)**

> **🤔 이 섹션은 왜 필요한가요?**
> 
> - 프론트엔드 개발 시 특별히 신경 써야 할 비기능적 요구사항이나 협업 관련 내용을 다룹니다.
> - 테스트 전략, UI 일관성 유지 방안, 에러 처리 정책, 로깅/모니터링 계획 등을 포함할 수 있습니다.

- **UI 일관성 유지 방안:**
    - 기본 UI는 `shadcn/ui` 활용하여 코드 불러온 뒤 커스터마이즈

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

> **🤔 이 섹션은 왜 필요한가요?**
> 
> - 프론트엔드 개발 중 발생하는 기술적/정책적 질문이나 다른 팀(백엔드, 기획, 디자인)과의 협의가 필요한 사항을 명시합니다.
> - 구현 전에 불확실한 부분을 해소하고 의사결정을 돕습니다.

---

# **용어 정의 (Glossary) (Optional)**

>   
> **🤔 이 섹션은 왜 필요한가요?**
> 