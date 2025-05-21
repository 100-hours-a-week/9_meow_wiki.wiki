# 프론트엔드 개발 표준 및 구조 설계

1. [폴더 구조](#1.-폴더-구조)
2. [코드 컨벤션](#2.-코드-컨벤션)
3. [GitHub 전략](#3.-GitHub-전략)
4. [코드 포맷팅(Lint) 설정](#4.-코드-포맷팅(Lint)-설정)
5. [테스트 전략](#5.-테스트-전략)

# 1. 폴더 구조

```
src/
├── app/                        # 애플리케이션 관련 컴포넌트
│   ├── not-found/              # 404 페이지
│   ├── create/                 # 게시글 생성 페이지  
│   ├── detail/[postId]/        # 게시글 상세 페이지
│   ├── login/                  # 로그인 페이지
│   ├── redirect/               # 리다이렉트 페이지
│   ├── signup/                 # 회원가입 페이지
│   └── MainPage.tsx            # 메인 페이지
│
├── components/                 # 컴포넌트
│   ├── common/                 # 공통 컴포넌트
│   │   ├── Header.tsx          # 헤더 컴포넌트
│   │   ├── NavigationBar.tsx   # 네비게이션 바
│   │   └── index.tsx           # 공통 컴포넌트 내보내기
│   │
│   ├── pages/                  # 페이지별 컴포넌트
│   │   ├── Login/              # 로그인 관련 컴포넌트
│   │   ├── MemberForm/         # 회원 관련 폼 컴포넌트
│   │   │   └── validation/     # 회원 가입 관련 유효성 검사
│   │   ├── PostDetail/         # 게시글 상세 컴포넌트
│   │   ├── PostForm/           # 게시글 폼 컴포넌트
│   │   │   └── validation/     # 게시글 작성 관련 유효성 검사
│   │   └── index.tsx           # 페이지 컴포넌트 내보내기
│   │
│   └── ui/                     # UI 컴포넌트 (shadcn에서 불러온 공통(?) 컴포넌트)
│
├── api/                        # API 관련 코드
│   ├── instance/               # API 인스턴스 설정
│   ├── queries/                # React Query 쿼리 옵션 모음
│   ├── login.ts                # 로그인 API
│   ├── post.ts                 # 게시글 API
│   ├── signup.ts               # 회원가입 API
│   └── types.ts                # API 타입 정의
│
├── hooks/                      # 커스텀 훅
│   └── common/                 # 공통 커스텀 훅
│
├── lib/                        # 유틸리티 라이브러리
│
├── store/                      # 상태 관리
│
├── types/                      # 타입 정의
│
├── utils/                      # 유틸리티 함수
│
├── App.tsx                     # 앱 컴포넌트
├── main.tsx                    # 진입점
├── vite-env.d.ts               # Vite 환경 타입
└── index.css                   # 글로벌 스타일
```

- 역할별로 나눔
- 최상위
    - `App.tsx` : 앱 컴포넌트 (React)
    - `main.tsx` : 진입점
    - `vite-env.d.ts` : vite 설정
    - `index.css` : 글로벌 스타일
- `app` : 페이지 컴포넌트
- `components` : 컴포넌트
    - `common` : 공통 컴포넌트
    - `pages` : 페이지 별 컴포넌트
    - `ui` : shadcn에서 불러온 공통 컴포넌트
- `api` : API 관련 코드
    - `instance` : API 인스턴스 설정
    - `queries` : tanstack query 옵션
- `hooks` : 커스텀 훅
- `lib` : 유틸 라이브러리
- `store` : 상태 관리
- `types` : 공통으로 쓰이는 타입들
- `utils` : 유틸리티 함수

# 2. 코드 컨벤션

## 2.1 네이밍

- 폴더/파일 : `kebab-case`
- 컴포넌트 : `PascalCase`
- 타입/인터페이스 : `PascalCase`
    - 타입이면 앞에 `T` 붙이고 인터페이스면 앞에 `I` 붙임
        ex. `TAnimal`, `IPostCard`
- 일반 함수 : `camelCase`
- 상수 : `SNAKE_CASE`

## 2.2 함수형

- 컴포넌트 : 그냥 함수
    ```tsx
    export default function ExampleComponent() {
    	return null;
    }
    ```
    
- 일반 함수 : 화살표 함수
    ```tsx
    export const handleClick = () => {
    	// 클릭시 실행
    }
    ```

# 3. GitHub 전략

## 3.1 팀 내 브랜치 전략

![image](https://github.com/user-attachments/assets/e21152b0-7cb9-4226-a4a7-d0cb0c9f5248)

- `main`(master)
    - `hotfix` : main이나 release에서 급하게 고쳐야 하는 부분
    - `develop` : main에서 뽑음
        - `release` : develop에서 릴리즈 때마다 뽑고 main에 넣음
        - `feature` : 기능 구현, 리팩터링, 버그 픽스 등

## 3.2 브랜치 네이밍 컨벤션

- 기본적으로 브랜치는 이슈에서 create branch
  ![image](https://github.com/user-attachments/assets/ec4ca168-6d4f-4934-8084-134799a369a8)
    ⇒ 이슈 이름으로 브랜치 이름 생성됨
    (이슈 이름은 이슈 템플릿으로 지정됨 `FE:[feat]-ConfirmModal_컴포넌트_구현`)
    

## 3.3 Commit 컨벤션

### 3.3.1 commit 제목

- `prefix: commit message` 이런식으로 prefix 사용
- prefix 종류
    - `feat` : 기능 구현, 추가
    - `docs` : 주석이나 문서 관련
    - `style` : css 관련
    - `fix` : 버그 수정
    - `refactor` : 코드 수정 (기능과 관련 X)
    - `test` : 테스트 코드 관련

### 3.3.2 commit 내용

- 코드 수정 또는 추가의 이유를 간단하게 작성
- 개조식으로 작성
- 불필요한 경우 제목만 작성

## 3.4 PR 컨벤션

### 3.4.1 PR 제목

- commit 제목 컨벤션과 동일

### 3.4.2 PR 템플릿

```
## 🚀 작업 내용

## ✨ 작업 상세 설명

## 📌 관련 이슈
- 이슈 번호

### 🔥 문제 상황 (선택)

### 💦 해결 방법 (선택)

## 💬 추후 수정해야 하는 부분 및 기타 논의 사항 (선택)

## 📄 REFERENCE (선택)

## 📢 리뷰 요구 사항 (선택)
```

# 4. 코드 포맷팅(Lint) 설정

## 4.1 ESLint

- 무시하는 디렉토리 : `dist`
- 적용 파일 : `['**/*.{ts,tsx}']`
- 상속 받는 규칙 : `js.configs.recommended` , `tseslint.configs.recommended`

## 4.2 Prettier

```json
{
  "printWidth": 80,
  "tabWidth": 2,
  "trailingComma": "all"
}
```

- 한 줄에 최대 80자
- tab 은 항상 2칸
- 줄 바꿈의 경우 마지막에 콤마 찍음

# 5. 테스트 전략

## 5.1 Unit Test

- `jest`, `React Testing Library` 활용
- `MSW` 로 API 호출 모킹
- 테스트 대상 :
    - 순수 함수
    - UI 컴포넌트
    - 상태 관리 로직

## 5.2 Integration Test

- `React Testing Library` 활용
- `MSW`로 API 모킹
- 테스트 대상 :
    - UI 요소의 접근성과 상호작용 검증
    - 상태 변화와 렌더링 결과 확인

## 5.3 E2E Test

- `Cypress`, `Playwright` 활용
- 테스트 대상 :
    - 사용자의 실제 시나리오 시뮬레이션