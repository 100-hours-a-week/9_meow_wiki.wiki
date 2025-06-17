# **배경 (Background)**

- 프로젝트의 도메인(커뮤니티/이벤트/실시간 채팅) 중 이벤트 **도메인**의 개발 계획
    - 이벤트 평소 페이지, 투표 페이지, 대회 이력 페이지, 신청 페이지 포함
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
- **UI 컴포넌트:** shadcn/ui 커스텀 하여 사용
- **스타일링:** tailwindCSS - shadcn의 기반이 되는 스타일링 라이브러리
- **폼(Form) 관리:** 자체 구현 - 간단한 form이라서 상태관리가 복잡하지 않음, 오히려 다른 방식으로 구현하는 것이 오버 엔지니어링일 가능성 높음
- **데이터 페칭(Data Fetching):** TanStack Query - 무한 스크롤, useMutation 등 다양한 편의 기능 제공

## 주요 페이지(Pages) 구조

### `/event` : 이벤트 메인 페이지

- **주요 기능**: 역대 이벤트를 간단하게 보여줌, 이벤트 신청 또는 투표 페이지로 이동 가능, 과거 이벤트 상세 페이지로 이동 가능
- **사용 컴포넌트**:
    - `EventTimer` (이벤트 신청/투표 카운트 다운)
    - `EventHistoryCard` (역대 이벤트 내역)
- **데이터 로딩 시점**:
    - 페이지 진입 시
        - 지금이 이벤트의 어떤 기간인지 조회 - **신청 기간**인지 **투표 기간**인지 **아무 기간**도 아닌지
            - 신청 기간인 경우 신청받은 최근 사진 3장 조회 `GET`
        - 역대 이벤트 랭킹 간단 조회 `GET /event-posts/rankings`
- **라우팅**:
    - 신청 버튼 클릭시 → 이벤트 신청 페이지 `event/apply` 이동
    - 투표 버튼 클릭시 → 이벤트 투표 페이지 `event/poll` 이동
    - 과거의 특정 이벤트 클릭시 → 특정 이벤트의 순위 페이지 `event/{eventId}` 이동

### `/event/apply` : 이벤트 신청 페이지

- **주요 기능**: 이벤트에 신청하기 위한 페이지
- **사용 컴포넌트**:
    - `EventApplyForm`
- **데이터 로딩 시점**:
    - 사용자가 이미 신청했는지 조회
        - 이미 신청한 사용자라면 ”이미 신청 완료했다냥” 이라는 문구 보여주고, 다시 `/event` 페이지로
- **라우팅**:
    - 제출 후에 이벤트 메인 페이지 `/event`

### `/event/poll` : 이벤트 투표 페이지

- **주요 기능**: 이벤트 투표 기간에 사용자들이 투표할 수 있음
- **사용 컴포넌트**:
    - `EventTop3` (실시간 상위 3위)
    - `EventPostCard` (이벤트 사진들)
- **데이터 로딩 시점**:
    - 이벤트 게시글 조회 `GET /event-posts?page=1&size=9`
    - 현재 이벤트 TOP3 실시간으로 보여줌 (SSE)
    - 이벤트 투표 수 실시간으로 보여줌 (SSE)
    - 이벤트 투표 수 대로 정렬은 GET 요청 보낼 때만
- **라우팅**:
    - `UserItem` 누르면 `member/{memberId}`로 이동

### `/event/{eventId}` : 특정 이벤트 결과 페이지

- **주요 기능**: 과거 특정 이벤트의 결과, 이력을 볼 수 있는 페이지
- **사용 컴포넌트**:
    - `EventTop3` (상위 3개)
    - `EventPostCard` (이벤트 사진들)
- **데이터 로딩 시점**:
    - 페이지 진입 시
        - 주차별 이벤트 게시물 조회 `GET /event-posts?rank_week={rank_week}`
- **라우팅**:
    - `UserItem` 누르면 `member/{memberId}`로 이동


## **주요 컴포넌트 (Components) 구조**
### `EventPostFooter` : 이벤트 게시글의 아랫부분

> **역할** : 이벤트 게시글의 작성자와 투표 수를 보여준다.
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)

- **Props & Interface**
    
    ```tsx
    interface IEventPostFooter {
    	postId: number;
    	profileImageUrl?: string;
    	nickname: string;
    	likeCount: number;
    	rank: "1st" | "2nd" | "3rd" | "none";
    }
    ```
    
    - **`postId` (required)** : 해당 게시글의 id 값
    - `profileImageUrl` (optional) : 작성자의 프로필 사진
    - `nickname` (required) : 작성자의 닉네임
    - **`likeCount` (required)** : 투표 개수
- **내부 컴포넌트**
    - `UserItem` - sm 사이즈
- **내부 상태 & 이벤트**
    - 투표버튼 클릭 시 POST 요청
    - `UserItem` 클릭시 회원 프로필로 이동
- **사용 예시 (Usage)**
    
    ```tsx
    import EventPostFooter from '@/components/pages/event/PostFooter';
    
    function Post() {
      return (
        <div>
          <PostFooter 
    	      postId={13}
    	      profileImagUrl="....com"
    	      nickname="haha"
    	      likeCount={15}
    	      rank="1st"
          />
        </div>
      );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - 투표 눌렀는데 실패한 경우 toast 알림 주면 좋을 것 같은데… (고민중)
- **스타일링**
    - `UserItem` 의 사이즈 `sm` 만들기

### `EventPostCard` : 이벤트 게시글

> **역할** : 이벤트 게시글을 보여준다.
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)

- **Props & Interface**
    
    ```tsx
    interface IEventPostCard {
    	postImageUrl: string;
    	postId: number;
    	profileImageUrl?: string;
    	nickname: string;
    	likeCount: number;
    	rank: "1st" | "2nd" | "3rd" | "none";
    }
    ```
    
- **내부 상태 & 이벤트**
    - 내부 컴포넌트 : `EventPostCardFooter`
    - rank에 따라서 뱃지 다르게 붙여줌
- **사용 예시 (Usage)**
    
    ```tsx
    import EventPostCard from '@/components/pages/event/PostCard';
    
    function PostList() {
      
      return (
        <div>
        {posts.map((post) => {
    	    <EventPostCard
    		    postImageUrl="....com"
    				postId={13}
    	      profileImagUrl="....com"
    	      nickname="haha"
    	      likeCount={15}
    	      rank="1st"
          />
        })
        </div>
      );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
- **스타일링**

### `EventHistoryCard` : 역대 이벤트 결과

> **역할** : 포디움에 들어가는 아이템, 클릭시 해당 이벤트의 이력이나 사용자의 회원 페이지로 이동됨
> 
> 
> **디자인 시안** : [[피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
> ![image.png](attachment:ce644e43-9183-4483-918f-580c9e7a76ba:image.png)
> 
- **Props & Interface**
    
    ```tsx
    interface IEventHistoryCard {
    	title: string;
    	subject: string;
    	timestamp: Date;
    	imageUrls: string[];
    }
    ```
    
    - **`title` (required)** : 미스코리냥 제목
    - `subject` (required) : 주제
    - **`timestamp` (required)** : 발표 날짜
    - **`imageUrls` (required)** : 진, 선, 미 순서대로 이미지 url
- **내부 상태 & 이벤트**
    - 영역 아무데나 클릭시 `event/{eventId}` 이동
- **사용 예시 (Usage)**
    
    ```tsx
    import EventHistoryCard from '@/components/pages/event/HistoryCard';
    
    function EventMainPage() {
      
      return (
        <div>
        {events.map((event) => {
    	    <EventHistoryCard
    		    title="제 5회 미스코리냥"
    		    subject="꿀잠 모먼트"
    		    timestamp="2025-06-16"
    		    imageUrls={[".com", ".com", ".com"]}
          />
        })
        </div>
      );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - 없음
- **스타일링**
    - 특이사항 없음

### `EventTimer` : 카운트 다운

> **역할** : 이벤트 신청 기간, 투표 기간 카운트 다운
> 
> 
> **디자인 시안** : [[피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)
> 
> ![image.png](attachment:7c05a346-8b95-45f7-8a5b-f93aaf9e8bb3:image.png)
> 
- **Props & Interface**
    
    ```tsx
    interface IEventTimer {
    	title: string;
    	endTimestamp: Date;
    	buttonText?: string;
    	onButtonClick?: () => void;
    }
    ```
    
    - **`title` (required)** : 타이머의 제목
    - `endTimestamp` (required) : 타이머 시간
    - `buttonText` (optional) : 버튼에 들어갈 글자
    - `onButtonClick` (optional) : 버튼 클릭시 동작
- **내부 상태 & 이벤트**
    - 버튼 클릭시 `onButtonClick()` 실행
    - `endTimestamp` 가지고, 현재 시간과 비교해서 몇시간, 몇분, 몇초 남았는지 표시
        - timer 유틸 함수 필요
    - 카운트다운 끝나면 해당 페이지 refresh?
        - 투표 페이지에서는 시작 전에 timer가 보이다가 시작하면 timer가 사라지고 top3가 보여야 함
        - 하지만 refresh 하고 나면 token이 날아감… (token 고도화 이후에)

- **사용 예시 (Usage)**
    
    ```tsx
    import EventTimer from '@/components/pages/event/Timer';
    
    function EventMainPage() {
      
      return (
        <div>
    	    <EventTimer 
    		    title="신청 마감까지 남은 시간"
    		    endTimestamp={new Date(2025-06017)}
    		    buttonText="신청하러 가기"
    		    onButtonClick={() => navigate("/event/apply")}
    	    />
        </div>
      );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - `buttonText` prop 없으면 버튼 자체가 없도록
- **스타일링**
    - 특이사항 없음

### `EventTop3` : 상위 3위까지 보여줌

> **역할** : 이벤트 신청 기간, 투표 기간 카운트 다운
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)

- **Props & Interface**
    
    ```tsx
    interface IEventTop3 {
    	1st: IEventPostCard;
    	2nd?: IEventPostCard;
    	3rd?: IEventPostCard;
    }
    ```
    
    - `1st` (required) : 1등 정보
    - `2nd` (optional) : 2등 정보 (없을 수도 있으니까…)
    - `3rd` (optional) : 3등 정보 (없을 수도 있으니까…)
- 내부 컴포넌트
    - `EventPostCard`
- **내부 상태 & 이벤트**
    - `UserItem` 클릭시 회원 페이지로 이동
    - 투표 페이지에서는 SSE로 top3를 실시간 업데이트 시켜줌 (아마 부모 컴포넌트에서 해야할듯?)
- **사용 예시 (Usage)**
    
    ```tsx
    import EventTop3 from '@/components/pages/event/Top3';
    
    function EventMainPage() {
      
      return (
        <div>
    	    <EventTop3
    		1st={
    		  postImageUrl="....com"
    		  postId={13}
    		  profileImagUrl="....com"
    		  nickname="haha"
    		  likeCount={15}
    		  rank="1st"
    	      }
    	    />
        </div>
      );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
- **스타일링**
    - 특이사항 없음

### `EventApplyForm` : 이벤트 신청 폼

> **역할** : 이벤트 신청 기간, 투표 기간 카운트 다운
> 
> **디자인 시안** : [피그마 링크](https://www.figma.com/design/w7l8x6CSHno2l5Wa6rOfs6/9%EC%A1%B0-%EA%B8%B0%ED%9A%8D-%ED%94%BC%EA%B7%B8%EB%A7%88?node-id=12036-1699)

- **Props & Interface**
    
    ```tsx
    interface IEventApplyForm {
    }
    ```
    
    - 없음
- 내부 컴포넌트
    - `EventPostCard`
- **내부 상태 & 이벤트**
    - `SelectedImage`
        - 사용자가 선택한 이미지
        - `input`의 `onChange` 시에 `setSelectedImage`로 업데이트
        - `useImagePreview` 커스텀 훅 사용
- **사용 예시 (Usage)**
    
    ```tsx
    import EventApplyForm from '@/components/pages/event/ApplyForm';
    
    function EventApplyPage() {
      
      return (
        <div>
    	    <EventApplyForm />
        </div>
      );
    }
    ```
    
- **에러 처리 / 엣지 케이스**
    - 이미지 선택되어있지 않다면 제출 버튼 disable
    - 이미지 용량 10MB 이상이거나, 파일 확장자 맞지 않으면 alert 띄움
        - S3에 안올라가는 확장자 : gif는 되는데 막아야함, heic, webp는 안 올라감
- **스타일링**
    - 특이사항 없음
## 컴포넌트 관계

```mermaid
flowchart TD
  EventMainPage:::page
  EventPollPage:::page
  EventHistoryPage:::page

  EventPostCard:::form
  EventTimer:::form
  EventHistoryCard:::form
  EventTop3:::form
  
  EventPostFooter:::input
  
  linkStyle default stroke:#333,stroke-width:2px

	EventMainPage --> EventPostCard
	EventMainPage --> EventTimer
	EventMainPage --> EventHistoryCard
	
	EventHistoryCard --> EventPostCard
	
	EventTop3 --> EventPostCard
	EventPostCard --> EventPostFooter
	
	EventHistoryPage --> EventTop3
	EventHistoryPage --> EventPostCard
	  
  EventPollPage --> EventPostCard
  EventPollPage --> EventTop3
  classDef page fill:#E0F2FE,stroke:#0284C7,stroke-width:2px;
  classDef form fill:#DDF,stroke:#339,stroke-width:2px;
  classDef input fill:#FDE68A,stroke:#DAA520,stroke-width:1.5px;
```

```mermaid
flowchart TD
  EventApplyPage:::page

	EventApplyForm:::form
  linkStyle default stroke:#333,stroke-width:2px
	
	EventApplyPage --> EventApplyForm

  classDef page fill:#E0F2FE,stroke:#0284C7,stroke-width:2px;
  classDef form fill:#DDF,stroke:#339,stroke-width:2px;
  classDef input fill:#FDE68A,stroke:#DAA520,stroke-width:1.5px;
```

## **API 연동 (API Integration)**

- **호출할 백엔드 API 목록**
    - `GET` (지금이 무슨 기간인지 조회)
    - `GET`  (신청한 최근 사진 3장)
    - `GET /event-posts/rankings` (역대 이벤트 간단 조회)
    - `GET` (사용자가 이미 신청했는지 조회)
    - `POST` (이벤트 신청)
    - `GET /event-posts` (신청한 사진들 조회)
    - `GET /top3` (top3 보여줌)
    - `GET /event-posts?rank_week={rank_week}` (과거 특정 이벤트 결과 조회)
- **API 호출 처리**
    - API 로딩 중인 경우 skeleton 표시
    - 실패한 경우 에러 메시지 표시

## **폼 처리 및 유효성 검증 (Forms & Validation)**

- 상태 Local State로 관리
    - `selectedImage` 하나만 있음 ⇒ 복잡성 낮음

## **라우팅 (Routing)**

- react-router-dom의 Browser Router 사용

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
        - 카운트 다운 함수
        - 기타 컴포넌트는 React Testing Library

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