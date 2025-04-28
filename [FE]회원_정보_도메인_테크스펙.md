# **배경 (Background)**

- 프로젝트의 도메인 (커뮤니티/이벤트/실시간 채팅) 중 **회원 정보 관련 도메인**의 개발 계획
- 로그인, 회원가입, 회원정보 수정, 팔로우/팔로잉 관련 내용 포함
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
    - `/login` : 사용자별 데이터가 중요하므로 SSR
    - `/signup` : 로그인 상태에 따라 접근 제어가 필요하므로 SSR이 안전
    - `/mypage/notification`, `/mypage/edit`, `/mypage/edit/profile` : SSR
    - `/mypage`, `/member/{memberId}` : 실시간성이 중요하지 않기 때문에 SSG/ISR로 기본 정보 불러옴 + CSR로 무한 스크롤의 추가 데이터는 클라이언트 사이드에서 불러옴

## **주요 페이지 (Pages) 구조**

### `/login` 로그인 페이지 (ver.1)

- **주요 기능**: 로그인
- **사용 컴포넌트**:
    - `LoginButton` (카카오 로그인 버튼)
- **데이터 로딩 시점**:
    - 로그인 버튼 클릭시 `GET /auth/url`
- **라우팅**:
    - `LoginButton` 클릭 → 카카오 로그인 url 받아와서 사용자를 해당 url로 이동시키기 `GET /auth/url`

### `/signup` 회원가입 페이지 (ver.1)

- **주요 기능**: 프로필 이미지 설정, 닉네임 설정, 동물 설정
- **사용 컴포넌트**:
    - `ProfileImageSelection` (프로필 이미지 설정)
    - `NicknameInput` (닉네임 설정)
    - `SelectAnimalType` (동물 설정)
    - `Button` (완료 버튼)
- **데이터 로딩 시점**:
    - 페이지 진입 시 token
    - 닉네임 중복 버튼 클릭시 `GET /users/check-nickname?nickname={nickname}`
    - 완료 버튼 클릭시 `POST /users`
- **라우팅**:
    - 회원가입 완료 시 → 로그인 이전에 사용자가 있던 페이지

### `/mypage` 마이 페이지 (ver.2)

- **주요 기능**: 작성한 게시글 목록 조회, 대회 참가 이력 조회, 사용자 간단 정보 조회, 게시글 수/팔로워 수/팔로잉 수 조회
- **사용 컴포넌트**:
    - `MemberInfoSummary` (회원 간단 정보 - 프로필 이미지, 닉네임, 동물)
    - `ProfileSummary` (회원 간단 정보 - 게시글 수, 팔로워 수, 팔로잉 수)
    - `ProfileTab` (게시글 목록과 대회 이력을 오가는 탭)
    - `PostCard` (게시글)
    - `ContestCard` (대회 이력)
    - `Button` (프로필 편집 버튼, 프로필 링크 공유 버튼)
- **데이터 로딩 시점**:
    - 페이지 진입 시
        - 사용자의 간단 정보 불러옴 `GET /users/profile?userid={user_id}`
        - 사용자의 게시글 목록 불러옴 `GET/posts/?userid={user_id}?page={page}&size=10` (무한 스크롤)
    - 대회 이력 탭 클릭 시
        - 사용자의 대회 이력 목록 불러옴 `GET /users/events?userid={user_id}?page={page}&size=6` (무한 스크롤)
    - 사용자 게시글의 옵션 버튼을 통해 삭제하기 클릭시
        - 게시글 삭제 `DELETE /posts/{post_id}`
- **라우팅**:
    - 팔로워 수 클릭시 → 팔로워 목록 페이지 `/member/{memberId}/follower`
    - 팔로잉 수 클릭시 → 팔로잉 목록 페이지 `/member/{memberId}/following`
    - 사용자 게시글 하나 클릭시 → 게시글 상세 보기 페이지 `/detail/{postId}`
    - 대회 이력 하나 클릭시 → 대회 이력 페이지 `/event/{eventId}`
    - 게시글 옵션 버튼을 통해 수정하기 클릭시 → 게시글 수정 페이지 `edit/{postId}`

### `/mypage/notification` 알림 목록 페이지 (ver.2)

- **주요 기능**: 사용자가 받은 알림 목록 조회
- **사용 컴포넌트**:
    - `NotificationItem`
- **데이터 로딩 시점**:
    - 페이지 진입 시
        - 사용자의 알림 목록 불러옴 `GET /notifications`
- **라우팅**:
    - 내 게시글에 좋아요/댓글 관련 알림 클릭시 → 해당 게시글 상세 보기 페이지 `/detail/{postId}`
    - 나를 팔로우한다는 알림 클릭시 → 나를 팔로우한 회원 페이지 `/member/{memberId}`
    - 미스코리냥 선발 완료되었다는 알림 클릭시 → 대회 이력 페이지 `/event/{eventId}`

### `/mypage/edit` 회원 정보 수정 페이지 (ver.2)

- **주요 기능**: 사용자의 회원 정보 수정
- **사용 컴포넌트**:
    - `ProfileImageSelection` (프로필 이미지 설정)
    - (ver.3) `AISelectButton` (AI가 프로필 이미지 골라줌)
    - `NicknameInput` (닉네임 설정)
    - `Button` (취소/완료 버튼)
    - `WithdrawButton` (회원 탈퇴 버튼)
- **데이터 로딩 시점**:
    - 전역 상태로 갖고 있는 회원 정보 (프로필 이미지, 닉네임) 불러오기
    - 완료 버튼 클릭시
        - 회원 정보 수정 `PATCH /users`
    - 탈퇴하기 버튼 클릭시
        - 회원 탈퇴 `DELETE /users`
- **라우팅**:
    - 회원 정보 수정 완료시 → 마이 페이지 `/mypage`
    - AI가 프로필 이미지 골라주는 버튼 `AISelectButton` 클릭시 → `/mypage/edit/profile`

### `/mypage/edit/profile` 프로필 이미지 선정 페이지(모달) (ver.3)

- **주요 기능**: 사용자의 사진을 바탕으로 닮은 고양이 이미지를 AI가 선별해줌
- **사용 컴포넌트**:
    - `ProfileImageSelection` (프로필 이미지 선택)
    - `Button` (취소/완료 버튼)
- **데이터 로딩 시점**:
    - 사용자가 사진을 넣으면
        - 닮은 이미지 3장 불러옴 `POST {AI_SERVER_URL} /image`
- **라우팅**:
    - 완료 버튼 누르면
        - 고른 사진이 프로필 이미지가 되고 (전역 상태 업데이트) 모달 닫힘 (`/mypage/edit`으로 이동)
    - 취소 버튼 누르면 → 모달 닫힘 (`/mypage/edit`으로 이동)

### `/member/{memberId}` 회원 페이지 (ver.2)

- **주요 기능**: 특정 회원이 작성한 게시글 목록 조회, 대회 참가 이력 조회, 사용자 간단 정보 조회, 게시글 수/팔로워 수/팔로잉 수 조회
- **사용 컴포넌트**:
    - `MemberInfoSummary` (회원 간단 정보 - 프로필 이미지, 닉네임, 동물)
    - `ProfileSummary` (회원 간단 정보 - 게시글 수, 팔로워 수, 팔로잉 수)
    - `ProfileTab` (게시글 목록과 대회 이력을 오가는 탭)
    - `PostCard` (게시글)
    - `ContestCard` (대회 이력)
    - `Button` (팔로우 버튼, 프로필 링크 공유 버튼)
- **데이터 로딩 시점**:
    - 페이지 진입 시
        - 사용자의 간단 정보 불러옴 `GET /users/{user_id}/profile`
        - 사용자의 게시글 목록 불러옴 `GET /posts/{user_id}?page={page}&size=10` (무한 스크롤)
    - 대회 이력 탭 클릭 시
        - 사용자의 대회 이력 목록 불러옴 `GET /users/{user_id}/events?page={page}&size=6` (무한 스크롤)
- **라우팅**:
    - 팔로워 수 클릭시 → 팔로워 목록 페이지 `/member/{memberId}/follower`
    - 팔로잉 수 클릭시 → 팔로잉 목록 페이지 `/member/{memberId}/following`
    - 사용자 게시글 하나 클릭시 → 게시글 상세 보기 페이지 `/detail/{postId}`
    - 대회 이력 하나 클릭시 → 대회 이력 페이지 `/event/{eventId}`
    - 게시글 옵션 버튼을 통해 수정하기 클릭시 → 게시글 수정 페이지 `edit/{postId}`

### `/member/{memberId}/follower` 팔로워 목록 페이지 (ver.2)

- **주요 기능**: 사용자를 팔로우하고 있는 회원들 목록
- **사용 컴포넌트**:
    - `MemberItem` (회원 간단 정보)
- **데이터 로딩 시점**:
    - 페이지 진입 시
        - 사용자의 팔로워 목록 불러옴 `GET /users/followers`
- **라우팅**:
    - 사용자 클릭시 → 회원 페이지 `/member/{memberId}`

### `/member/{memberId}/following` 팔로잉 중인 목록 페이지 (ver.2)

- **주요 기능**: 사용자가 팔로우하고 있는 회원들 목록
- **사용 컴포넌트**:
    - `MemberItem` (회원 간단 정보)
- **데이터 로딩 시점**:
    - 페이지 진입 시
        - 사용자의 팔로워 목록 불러옴 `GET /users/followings`
- **라우팅**:
    - 사용자 클릭시 → 회원 페이지 `/member/{memberId}`

## **주요 컴포넌트 (Components) 구조**

### `LoginButton` : 로그인 버튼

> **역할** : 카카오로 로그인을 위한 버튼
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)

- **Props & Interface**
    
    ```tsx
    interface ILoginButton {
    }
    ```
    
    - props 불필요
- **내부 상태 & 이벤트**
    - 클릭시 `GET /auth/url` 로 받아온 url로 사용자 이동시키기
- **사용 예시 (Usage)**
    
    ```tsx
    import LoginButton from '@/components/LoginButton';
    
    function Page() {
        
    return (
        <div>
            <LoginButton />
        </div>
    );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
- **스타일링**
    - 모서리 둥글게 (`border-radius: 0.75em`)
    - 카카오에서 제공하는 디자인 가이드 참고 ([카카오 디자인 가이드](https://developers.kakao.com/docs/latest/ko/kakaologin/design-guide))

### `SignupForm` : 회원가입 폼

> **역할** : 회원가입을 위한 폼. (프로필 사진, 닉네임, 동물 입력)
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface ISignupForm {
    }
    ```
    
    - props 불필요
- **내부 상태 & 이벤트**
    - `nicknameValue` : input의 value 값을 담아놓은 상태
        - 초기값 : user 전역 상태에 있는 닉네임
        - 업데이트 : `onChange`에 변경되는 value 값
    - `animalType` : 동물 종류
        - 초기값 : 고양이
        - 업데이트 : 라디오 버튼 클릭시 변경
    - 완료 버튼 클릭시 `userSignupStore`의 `profileImage`와 `nickname`, `animalType` 담아서 POST 요청
    - 취소 버튼 클릭시 메인 페이지로 이동
- **사용 예시 (Usage)**
    
    ```tsx
    import SignupForm from '@/components/SignupForm';
    
    function SignupPage() {
    	
        return (
            <div>
                <h2>환영한다냥</h2>
                <SignupForm />
            </div>
        );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - 닉네임 중복 확인을 하고 나면 `userSignupStore`의 `nickname` 상태가 업데이트 되고 완료 버튼이 active 됨 (그 전엔 disable)
        
        ⇒ 현재 `userSignupStore`의 `nickname`과 `nicknameValue`가 같은지에 따라서 완료 버튼 disable/active
        
    - 변경사항 없는데 완료 버튼 누르는 경우 POST 요청 안 가도록

### `MyPageEditForm` : 내 프로필 편집 폼

> **역할** : 내 정보 중 프로필 이미지, 닉네임을 수정할 수 있는 폼.
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface IMyPageEditForm {
    }
    ```
    
    - props 불필요
- **내부 상태 & 이벤트**
    - `profileImage` : 프로필 이미지
        - 초기값 : user 전역 상태에 있는 프로필 이미지 url
        - 업데이트 : 사용자가 프로필 이미지를 입력 시
    - `nicknameValue` : input의 value 값을 담아놓은 상태
        - 초기값 : user 전역 상태에 있는 닉네임
        - 업데이트 : `onChange`에 변경되는 value 값
    - 완료 버튼 클릭시 `userEditStore`의 `profileImage`와 `nickname` 담아서 PATCH 요청
    - 취소 버튼 클릭시 모달을 통해 재확인 → 이전 페이지로 라우팅
- **사용 예시 (Usage)**
    
    ```tsx
    import MyPageEditForm from '@/components/MyPageEditForm';
    
    function MyPage() {
    	function handleSubmit(newProfile) {
    		mutate(newProfile);
    		userStore.setNewProfile(newProfile);
    	}
    	
      return (
        <div>
    	    <MyPageEditForm />
        </div>
      );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - 닉네임 중복 확인을 하고 나면 `userEditStore`의 `nickname` 상태 업데이트
        
        ⇒ 현재 `userEditStore`의 `nickname` 과 `nicknameValue`가 같은지에 따라서 완료 버튼 disable/active
        
    - 변경사항 없는데 완료 버튼 누르는 경우 POST 요청 안 가도록

### `ProfileImageSelection` : 프로필 이미지를 선택할 수 있는 버튼

> **역할** : 이미지를 선택할 수 있는 버튼
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface IProfileImageSelection {
        profileImage?: string | File;
        setProfileImage?: (file: File) => void;
    }
    ```
    
    - `profileImage` (optional) : 현재 프로필 이미지, 부모 컴포넌트로부터 받는 상태
    - `setProfileImage` (optional) : 프로필 이미지 업데이트를 위한 액션, 부모 컴포넌트로부터 받는 setState
- **내부 상태 & 이벤트**
    - 클릭시 파일을 입력할 수 있음 → 업로드 하면 `setProfileImage(file)` 호출
- **사용 예시 (Usage)**
    
    ```tsx
    import ProfileImageSelection from '@/components/ProfileImageSelection';
    
    function MyPageEditForm() {
        const [profileImage, setProfileImage] = useState(userStore.profileImg);
    	
        return (
            <div>
                <ProfileImageSelection 
                    profileImage={profileImage}
                    setProfileImage={setProfileImage}
                />
            </div>
        );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - 사진 파일 형식이 아닌 경우 `image` 업데이트 안되고, helper text로 형식 지켜달라는 문구 표시
- **스타일링**
    - 동그란 형태
    - `profileImage`가 없는 경우에는 갈색 배경에 크림색 `+`
    - `profileImage`가 있는 경우, 동그라미 안에 넣어서 미리보기 보여줌

### `AISelectButton` : AI가 골라주는 프로필 이미지를 선택할 수 있는 버튼

> **역할** : AI가 골라주는 프로필 이미지를 선택할 수 있도록 유도한다. 클릭시 AI가 골라주는 페이지로 이동
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface IAISelectButton {
    }
    ```
    
    - props 불필요
- **내부 상태 & 이벤트**
    - 클릭시 `/mypage/edit/profile` 페이지로 라우트
- **사용 예시 (Usage)**
    
    ```tsx
    import AISelectButton from '@/components/mypage/AISelectButton';
    
    function MyPageEditForm() {
        return (
        <div>
            <AISelectButton />
        </div>
        );
    }
    ```
    
- **스타일링**
    - static 이미지 (로고 흐림 효과)
    - 그 위에 물음표
    - border 1px orange-950

### `NicknameInput` : 닉네임 입력하는 컴포넌트

> **역할** : 닉네임 입력, 닉네임 중복 확인, 유효성 검사
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface INicknameInput {
        nicknameValue: string;
        setNicknameValue: (value: string) => void;
    }
    ```
    
    - **`nicknameValue` (required)** : 사용자의 입력값
    - **`setNicknameValue` (required)** : 사용자의 입력에 따른 액션 nicknameValue를 업데이트
- **내부 상태 & 이벤트**
    - 사용자가 input 에 입력시 (onChange) `setNicknameValue()` 호출
    - `중복 확인 버튼` 클릭시
        - nicknameValue를 `GET /users/check-nickname?nickname={nickname}` 요청에 보냄
        - 중복 아니라고 하면 `userEditStore`의 `setNickname(nicknameValue)`
        - 중복된다고 하면 helper text에 “닉네임이 중복된다냥” 표시
- **사용 예시 (Usage)**
    
    ```tsx
    import NicknameInput from '@/components/mypage/NicknameInput';
    
    function MyPageEditForm() {
    	const [nicknameValue, setNicknameValue] = useState(userStore.nickname);
    	const [currentNickname, setCurrentNickname] = useState(userStore.nickname);
    
        return (
            <div>
                <NicknameInput 
                    nicknameValue={nicknameValue}
                    setNicknameValue={setNicknameValue}
                    currentNickname={currentNickname}
                    setCurrentNickname={setCurrentNickname}
                />
            </div>
        );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - onChange 시에 유효성 검사
        - 닉네임에 공백이 있거나 이모지가 있는 경우, helpertext로 “닉네임은 공백 없이 3~15자로 정해라냥” 표시
        - 유효성 검사 통과 안되면 중복 확인 버튼 diabled 통과 되어야 active
- **스타일링**
    - border 1px orange-950
    - focus-visible 시 outline 설정

### `SelectAnimalType` : 동물 종류를 고르는 컴포넌트

> **역할** : 동물 종류를 고를 수 있다.
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    type TAnimal = "고양이" | "강아지" | "금붕어" | "햄스터" | "까마귀";
    interface ISelectAnimalType {
    	titleText?: string;
    	animals: TAnimal[];
    }
    ```
    
    - `titleText` (optional) : 라디오 버튼 리스트의 제목
    - **`animals` (required)** : 동물 종류
- **내부 상태 & 이벤트**
    - 라디오 버튼은 한개만 선택할 수 있다.
    - 이미 선택된 라디오 버튼을 클릭시 아무 일도 일어나지 않음
    - 동물 선택하면 `userSignupStore` 업데이트됨
- **사용 예시 (Usage)**
    
    ```tsx
    import SelectAnimalType from '@/components/SelectAnimalType';
    
    function SignupForm() {
    	const [animalType, setAnimalType] = useState("고양이");
    
        return (
            <div>
                <SelectAnimalType 
                    animalType={animalType}
                    setAnimalType={setAnimalType}
                />
            </div>
        );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - 엣지 케이스가 없도록 처리
    - 고양이, 강아지 등 동물 종류를 상수로 관리
    - `titleText`가 없는 경우 라디오 버튼만 보여짐 (실시간 채팅에서 사용 됨)
- **스타일링**
    - [shadcn의 radio group](https://ui.shadcn.com/docs/components/radio-group) 활용

### `MemberInfoSummary` : 회원 간단 정보 - 프로필 이미지, 닉네임, 동물

> **역할** : 회원의 프로필 이미지, 닉네임, 동물 정보를 보여준다.
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface IMemberInfoSummary {
    	profileImage?: string;
    	nickname: string;
    	animalType: TAnimal;
    }
    ```
    
    - **`profileImage` (optional)** : 프로필 이미지 url
    - **`nickname` (required)** : 회원의 닉네임
    - **`animalType` (required)** : 동물 종류
- **내부 상태 & 이벤트**
    - 없음
- **사용 예시 (Usage)**
    
    ```tsx
    import MemberInfoSummary from '@/components/member/MemberInfoSummary';
    
    function MemberPage() {
      return (
        <div>
    	    <MemberInfoSummary 
    		    profileImage={user.img}
    				nickname={user.nickname}
    				animalType={user.animalType}
    	    />
        </div>
      );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - 프로필 이미지가 없는 경우 default 이미지로 보여줌
- **스타일링**
    - 특이 사항 없음

### `ProfileSummary` : 회원 간단 정보 - 게시글 수, 팔로워 수, 팔로잉 수

> **역할** : 회원의 게시글 작성 수, 팔로워 수, 팔로잉 수를 보여준다.
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface IProfileSummary {
        postCount: number;
        followerCount: number;
        followingCount: number;
    }
    ```
    
    - **`postCount` (required)** : 게시글 수
    - **`followerCount` (required)** : 팔로워 수
    - **`followingCount` (required)** : 팔로잉 수
- **내부 상태 & 이벤트**
    - 게시글 수, 팔로워 수, 팔로잉 수를 데이터 표기 형식에 맞게 변형 (util 함수로 작성)
        - 999까지는 숫자 그대로 표시 (앞에 0없음 ex. 1, 22, 333)
        - 1,000부터는 1K, 1.3K로 반올림하여 소수점 첫번째 자리까지 표시
        - 1,000,000부터는 1M, 1.5M ...로 표시
    - 팔로워 클릭시 `/member/{memberId}/follower` 로 라우팅
    - 팔로잉 클릭시 `/member/{memberId}/following` 로 라우팅
- **사용 예시 (Usage)**
    
    ```tsx
    import ProfileSummary from '@/components/member/ProfileSummary';
    
    function MemberPage() {
        return (
            <div>
                <ProfileSummary 
                    profileImage={user.img}
                    nickname={user.nickname}
                    animalType={user.animalType}
                />
            </div>
        );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - 게시글 수 눌렀을 때는 아무일도 일어나지 않음
- **스타일링**
    - 특이 사항 없음

### `ProfileTab` : 게시글 목록과 대회 이력을 오고가는 tab 컴포넌트

> **역할** : 마이 페이지/회원 페이지에서 게시글 목록과 대회 이력을 오갈 수 있다.
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface IProfileSummary {
    }
    ```
    
    - props 불필요
- **내부 상태 & 이벤트**
    - selectedTab : 선택 되어있는 tab (`게시글` or `대회 이력`)
        - 초기값 : 게시글
        - 업데이트 : 게시글/대회 이력 클릭시
- **사용 예시 (Usage)**
    
    ```tsx
    import ProfileSummary from '@/components/member/ProfileSummary';
    
    function MemberPage() {
        return (
            <div>
                <ProfileSummary 
                    profileImage={user.img}
                    nickname={user.nickname}
                    animalType={user.animalType}
                />
            </div>
        );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - 게시글이 선택되어있는게 게시글 클릭시 → 아무 일도 일어나지 않음
- **스타일링**
    - 선택된 tab은 색상 진하게 (alpha 값 100%)
    - 선택되지 않은 tab 은 색상 연하게 (alpha 값 30%)

### `ContestCard` : 대회 이력 카드 컴포넌트

> **역할** : 대회 이력을 보여주고, 해당 대회의 순위를 보러 이동할 수 있다.
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface IContestCard {
    	image: string;
    	contestTitle: string;
    	voteCount: number;
    	contestPrize: "진" | "선" | "미" | "참가";
    }
    ```
    
    - **`image` (required)** : 사진 url
    - **`contestTitle` (required)** : 대회 이름
    - **`voteCount` (required)** : 최종 투표 수
    - **`contestPrize` (required)** : 상 이름
- **내부 상태 & 이벤트**
    - 카드 클릭시 `event/{eventId}` 라우팅
- **사용 예시 (Usage)**
    
    ```tsx
    import ContestCard from '@/components/member/ContestCard';
    
    function MemberPage() {
        return (
            <div>
                {contestList.map((contest) => {
                    <ContestCard 
                        image={contest.img}
                        contestTitle={contest.title}
                        voteCount={contest.like_count}
                        contestPrize={contest.prize}
                    />});
                }
            </div>
        );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - 없음
- **스타일링**
    - prize가 “참가”가 아닌 경우 (진, 선, 미) 뱃지를 달아줌
    - hover시에 animation

### `NotificationItem` : 알림 컴포넌트

> **역할** : 알림 목록에 들어가는 Item, 클릭시 관련 페이지로 이동할 수 있다.
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface INotificationItem {
    	notificationType: "post" | "follow" | "event";
    	content: string;
    	id: number;
    }
    ```
    
    - type : 어떤 종류의 알림인지 (게시글 관련, 팔로우 관련, 이벤트 관련)
    - content : 알림 내용
    - id : 알림과 관련된 id 값
- **내부 상태 & 이벤트**
    - Item 하나 클릭시 id값 가지고 라우팅하는 `onClick` 이벤트 발생
        - “post” 의 경우 `/detail/{postId}` 로 라우팅
        - “follow”의 경우 `/member/{memberId}`로 라우팅
        - “event”의 경우 `/event/{eventId}` 로 라우팅
- **사용 예시 (Usage)**
    
    ```tsx
    import NotificationItem from '@/components/NotificationItem';
    
    function NotificationPage() {
      return (
        <div>
    	    {notificationList.map((notification) => 
                <NotificationItem 
                    notificationType={notification.type} 
                    content={notification.conten}
                    id={notification.sender_id}
                />)
            }
        </div>
      );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - 없음
- **스타일링**
    - 특이사항 없음

### `WithdrawButton` : 회원 탈퇴 버튼

> **역할** : 회원에서 탈퇴할 수 있는 버튼입니다. confirmModal을 띄웁니다.
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface IWithdrawButton {
    }
    ```
    
    - props 불필요
- **내부 상태 & 이벤트**
    - 클릭시 confirmModal을 띄움
    - confirm 창을 통해 탈퇴 버튼 클릭시 회원 탈퇴 API 요청 `DELETE /users`
- **사용 예시 (Usage)**
    
    ```tsx
    import WithdrawButton from '@/components/mypage/WithdrawButton';
    
    function MyPage() {
      return (
        <div>
    	    <WithdrawButton />
        </div>
      );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - 없음
- **스타일링**
    - 버튼이지만 text 버튼이라서 배경 없이 text만 있음

### `MemberItem` : 팔로우 리스트, 팔로잉 리스트에 필요한 회원 item 컴포넌트

> **역할** : 팔로우 리스트, 팔로잉 리스트에 들어가는 회원 리스트를 위한 회원 item입니다. 클릭시 해당 회원의 정보 페이지로 이동합니다.
> 
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
- **Props & Interface**
    
    ```tsx
    interface IMemberItem {
    	profileImage: string;
    	nickname: string;
    	animalType: "고양이" | "강아지";
    }
    ```
    
    - `profileImage` : 사용자의 프로필 사진
    - `nickname` : 사용자의 닉네임
    - `animalType` : 사용자의 동물 종류
- **내부 상태 & 이벤트**
    - 클릭시 해당 사용자의 회원 페이지로 이동 `/member/{memberId}`
    - confirm 창을 통해 탈퇴 버튼 클릭시 회원 탈퇴 API 요청 `DELETE /users`
- **사용 예시 (Usage)**
    
    ```tsx
    import MemberItem from '@/components/MemberItem';
    
    function FollowerPage() {
        return (
            <div>
                {members.map((member) => 
                    <MemberItem 
                        profileImage={member.profileImage} 
                        nickname={member.nickname}
                        animalType={member.animalType}
                    />)
                }
            </div>
        );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - 없음
- **스타일링**
    - 특이 사항 없음

## 컴포넌트 관계 (Components Relation)

```mermaid
flowchart TD
  SignupForm[SignupForm]:::form
  MyPageEditForm[MyPageEditForm]:::form

  SelectAnimalType[SelectAnimalType]:::input
  ProfileImageSelection[ProfileImageSelection]:::input
  NicknameInput[NicknameInput]:::input
  AISelectButton[AISelectButton]:::input
  WithdrawButton:::input
  
  linkStyle default stroke:#333,stroke-width:2px

  SignupForm --> SelectAnimalType
  SignupForm --> ProfileImageSelection
  SignupForm --> NicknameInput
  MyPageEditForm --> ProfileImageSelection
  MyPageEditForm --> NicknameInput
  MyPageEditForm --> AISelectButton  
  MyPageEditForm --> WithdrawButton
  
  classDef form fill:#DDF,stroke:#339,stroke-width:2px;
  classDef input fill:#FDE68A,stroke:#DAA520,stroke-width:1.5px;
```

```mermaid
flowchart TD
  MyPage/MemberPage:::page

  MemberInfoSummary:::input
  ProfileSummary:::input
  ProfileTab:::input
  ContestCard:::input
  Button:::input
  
  linkStyle default stroke:#333,stroke-width:2px

  MyPage/MemberPage --> MemberInfoSummary
  MyPage/MemberPage --> ProfileSummary
  MyPage/MemberPage --> ProfileTab
  MyPage/MemberPage --> ContestCard
  MyPage/MemberPage --> Button
    
  classDef page fill:#E0F2FE,stroke:#0284C7,stroke-width:2px;
  classDef input fill:#FDE68A,stroke:#DAA520,stroke-width:1.5px;
```

```mermaid
flowchart TD
  FollowingPage:::page
  FollowerPage:::page
	NotificationPage:::page
  MemberItem:::input
  NotificationItem:::input
  
  linkStyle default stroke:#333,stroke-width:2px

  FollowingPage --> MemberItem
  FollowerPage --> MemberItem
  NotificationPage --> NotificationItem
    
  classDef page fill:#E0F2FE,stroke:#0284C7,stroke-width:2px;
  classDef input fill:#FDE68A,stroke:#DAA520,stroke-width:1.5px;
```

## **상태 관리 전략 (State Management Strategy)**

- **Global State (Zustand Stores):**
    - `userStore` : 로그인 한 사용자의 정보
    - `userSignupStore` : 회원가입을 위한 사용자의 정보
        - (유효성 검사 통과한) 프로필 이미지
        - (유효성 검사 통과하고, 중복 확인까지 끝난) 닉네임
        - 동물 종류 - 기본값은 “고양이”
    - `userEditStore` : 마이페이지 수정 정보
        - (유효성 검사 통과한) 수정된 프로필 이미지
        - (유효성 검사 통과하고, 중복 확인까지 끝난) 수정된 닉네임
- **Local State**
    - 컴포넌트 내부에서 활용되는 상태들 (ex. nicknameValue, selectedTab, selectedAnimalType, etc)

## **API 연동 (API Integration)**

- **호출할 백엔드 API 목록:**
    - `GET /auth/url` : oauth 로그인을 위한 url 조회
    - `GET /users/check-nickname?nickname={nickname}` : 닉네임 중복 여부 조회
    - `POST /users` : 회원가입
    - `GET /users/profile?userid={user_id}` : 사용자 간단 정보 조회
    - `PATCH /users` : 회원 정보 수정
    - `DELETE /users` : 회원 탈퇴
    - `GET/posts/?userid={user_id}?page={page}&size=10` : 특정 사용자가 작성한 게시글 목록 조회
    - `GET /users/events?userid={user_id}?page={page}&size=6` : 특정 사용자의 대회 참가 이력 조회
    - `DELETE /posts/{post_id}` : 게시글 삭제
    - `GET /notifications` : 사용자의 알림 목록 조회
    - `POST {AI_SERVER_URL} /image` : 닮은 고양이 이미지 3장 조회
    - `GET /users/followers` : 사용자의 팔로워 목록 조회
    - `GET /users/followings` : 사용자의 팔로잉 목록 조회
- **API 호출 처리:**
    - API 로딩 중인 경우 “로딩 중”이라는 표시
    - 실패한 경우 에러 메시지 표시

## **라우팅 (Routing)**

- `react-router-dom`의 Browser Router 사용
    - Next.js로 마이그레이션 후에는 File-based Routing 사용 예정
    - 이를 고려하여 폴더 구조를 라우터 기반으로 제작 예정

## **폼 처리 및 유효성 검증 (Forms & Validation)**

- 프로필 이미지 넣을 때 파일 형식 검증 : image만 가능하도록
- 닉네임 입력시 (onChange) 유효성 검증 : 3자 이상, 15자 이하, 공백 포함 X, 이모지 X
- 회원 정보 수정 페이지에서 유효성 검증을 거친 사진/닉네임은 userEditStore에 저장

---

# **이외 고려사항들 (Other Considerations) (Optional)**

> **🤔 이 섹션은 왜 필요한가요?**
> 
> - 프론트엔드 개발 시 특별히 신경 써야 할 비기능적 요구사항이나 협업 관련 내용을 다룹니다.
> - 테스트 전략, UI 일관성 유지 방안, 에러 처리 정책, 로깅/모니터링 계획 등을 포함할 수 있습니다.

- 테스트 전략
    - 폼의 유효성 검사가 잘 동작하는지
        - 유효하지 않은 경우 button disabled되고 helper text띄움
        - 유효성 검사를 모두 거치고 나면 button active되고 helper text는 없어야 함

---

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

> **🤔 이 섹션은 왜 필요한가요?**
> 
> - 프론트엔드 개발 중 발생하는 기술적/정책적 질문이나 다른 팀(백엔드, 기획, 디자인)과의 협의가 필요한 사항을 명시합니다.
> - 구현 전에 불확실한 부분을 해소하고 의사결정을 돕습니다.

- API 명세서
    - 목적과 행위를 명확히 할 필요가 있음
- API 요청 로딩
    - API 요청이 로딩 중인 경우 어떤식으로 사용자에게 보여줄지
- 에러 처리
    - API 요청 실패한 경우 어떤 방식으로 에러를 처리할 것인지

---

# **용어 정의 (Glossary) (Optional)**

> **🤔 이 섹션은 왜 필요한가요?**
