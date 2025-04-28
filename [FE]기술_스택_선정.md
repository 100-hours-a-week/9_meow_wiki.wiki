# 프론트엔드 기술 스택 선정과 그 이유
> 미야옹 서비스의 프론트엔드 기술 스택 선정과 그 이유입니다.<br/>
> [👉🏻자세한 내용 확인하러 가기(노션)!](https://jessiesaying.notion.site/ver-2-1db2494b69ef80729e41d44540cccaee?pvs=4)

## JS vs. TS
> ✅ [TypeScript 5.8.3](https://www.typescriptlang.org/)

### 비교
|| JavaScript | TypeScript |
| -- | -- | -- |
타입 방식 | 동적 타입 언어 <br/>- 미리 타입을 지정하지 않아도 됨 | 정적 타입 언어 <br/>- 미리 타입을 지정하지 않거나, 타입이 틀린 경우 컴파일 에러 |
| 코드의 길이 | 코드가 비교적 짧을 수 있다.<br/>(타입을 정하기 위한 코드가 없기 때문) | 코드가 비교적 길어지고 복잡해진다.<br/>(타입을 지정하기 위한 코드 필요) |
| 러닝커브 | 비교적 낮음 | 비교적 높음 |
| 에러 감지 시점 | 예상 못한 오류를 **런타임**에서 발견 | 예상 못한 오류를 **컴파일**단계에서 미리 파악 |
| 유지보수 및 확장성 | 유지보수 비교적 어려움<br/>(타입을 개발자가 추론해야 함) | 유지보수 비교적 쉬움<br/>(미리 타입이 지정되어 있기 때문) |

### 선정 이유
- **타입 추론**
    - 어떤 변수의 타입을 추론해주고, 결정된 타입은 고정됨.
    - 여기서 벗어난 경우 **컴파일 에러**를 발생시키기 때문에, **예상치 못한 변수의 재할당**을 방지할 수 있음.
    
- **컴포넌트의 명세**
    - 컴포넌트의 prop들을 타입/인터페이스로 미리 정의해두면, **컴포넌트를 재사용**할 때 prop의 명세를 명확히 알 수 있음
    - 컴포넌트끼리는 그 명세(prop)를 통해서만 통신하기 때문에 **각 컴포넌트의 독립성**을 보장할 수 있음
    
- **유지보수**    
    - 개발자가 직접 타입을 추론할 필요 없이, 코드로 작성되어 있는 타입을 보면서 유지보수할 수 있음
    - TypeScript를 사용함으로써 불필요한 리소스를 낭비하지 않을 수 있음

<details>
<summary>버전 선정 이유</summary>
<div markdown="1">

- 버전 마이그레이션 부담 감소
    - 낮은 버전을 사용하게 되면 호환성 문제로 인해 추후 높은 버전으로 마이그레이션 하게 되는 경우가 허다합니다. 처음부터 최신 버전을 쓰면서 호환성 문제를 맞춰부면 마이그레이션에 대한 부담이 줄어들 수 있습니다.
- [switch문을 작성할 때 검사 대상 값에 리터럴 타입 있는지 감지](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-0.html#exhaustive-switchcase-completions)
- [성능 향상](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-0.html#speed-memory-and-package-size-optimizations)
    - 4.9 버전과 5.0 버전을 비교했을 때, 실행과 설치가 더욱 빨라졌습니다. npm package size도 눈에 띄게 줄었습니다.

</div>
</details>

## 프레임워크
> MVP : ✅ [React 19.1.0](https://ko.legacy.reactjs.org/) <br/>
> ver.2 이후 : ✅ [React 19.1.0](https://ko.legacy.reactjs.org/) + [Next.js 15.3.0](https://nextjs.org/)

### 비교

|  | React | Next.js | Vue.js | Angular|
| -- | -- | -- | -- | -- |
정의 | 컴포넌트 기반의 CSR 프레임워크 | React 기반의 SSR 프레임워크 | MVVM(Model-View-ViewModel) 기반 프레임워크 | 타입스크립트 기반 프레임워크
점유율 (순위) | 1 | 2 | 3 | 4
장점 | - 높은 점유율과 장기적인 인기로 생태계 풍부<br/>- 가상 DOM 사용하여 불필요한 렌더링 최소화<br/>- 컴포넌트 기반으로 재사용성 높음 | - React를 기반으로 하기 때문에, React의 풍부한 생태계 공유<br/>- SSR 지원으로 초기 로딩 속도가 빠르고 React의 아쉬운 SEO 보완<br/>- 자동 코드 분할로 페이지 단위로 필요한 코드만 불러와서 성능이 좋음<br/>- 파일 기반 라우팅<br/>- Image 최적화 | - 파일크기가 매우 작음<br/>- 성능 최적화 잘 되어 있어 초기 로딩 속도 빠름<br/>- [데이터 바인딩과 반응성 시스템으로 UI와 모델의 동기화를 자동으로 처리](https://www.notion.so/1d52494b69ef800f90d6f344b4f55913?pvs=21) | - 포괄적인 솔루션 제공 (라이브러리 불필요)<br/>- 타입스크립트 기반의 프레임워크로 코드 안정성 높음 |
| 단점 | - 지속적인 업데이트 (장점이자 단점..) | - 복잡한 설정<br/>- 빌드 시간이 도래 걸릴 수 있음 | - 대규모 프로젝트에선 복잡성 증가 | - 점유율 낮음<br/>- 초기 로딩 속도 오래 걸림(SPA) |
| 유연성 | ✅높음 | ✅높음 |  | ❌낮음 |
| 러닝커브 | ❌높음 | ❌매우 높음 | ✅낮음 | ❌높음 |
| 나의 개발 경험 | ✅유(3회) | ✅유(4회) | ❌무 | ❌무 |

### 선정 이유
- **Vue.js & Angular 소거**    
    - Vue.js : 프로젝트가 확장되면서 **복잡성이 증대**할 것으로 보이고, 이 때문에 이후에 React나 NextJS로 마이그레이션을 하게 된다면 **리소스가 굉장히 많이 들 것으로 예상**됨
    
    - Angular : 초기 로딩 속도가 낮으며 다양한 라이브러리를 결합해서 사용할 수 없다는 **치명적인 단점** 때문에 사용하지 않기로 결정

- **MVP → 2차배포 → 3차 배포 → 4차 배포로 진행되는 프로젝트**
    - 처음엔 매우 작은 형태에서 시작하여 점점 확장되는 프로젝트의 특성상, 초기에는 React로 빠르게 개발하고 규모가 커지면서 NextJS로 마이그레이션 하는 것을 고려
    - 특히 NextJS는 기본적으로 React에 기반을 두고 있기 때문에 마이그레이션 자체는 큰 무리가 없을 것으로 판단
    - 또한 React와 Vite(빌드 툴)를 함께 사용했을 때 빠른 개발이 가능하다는 장점이 있어, <br/>MVP 단계에서는 `React + Vite`로 빠르게 개발하고, ver.2부터 `Next.js`를 활용하여 SEO/SSR의 장점을 경험해보고자 함

### React 선정 이유
- **컴포넌트 기반 개발**
    - 재사용 가능한 컴포넌트를 기반으로 웹 페이지를 제작할 수 있음
    - 코드의 중복을 막고, 추상화를 가능하게 하여 가독성을 높임
- **virtual DOM을 통한 렌더링 비용 절약**
    - React는 virtual DOM을 활용하여 DOM 전체를 변경할 필요 없이, 변경된 컴포넌트만 다시 렌더링해주는 기능을 제공 <br/>
    ⇒ 렌더링 시간이 단축되어 사용자는 웹 페이지를 더욱 간편하게 이동할 수 있음
- **추후 Next.js로 마이그레이션 가능**
    - Next.js는 SSR을 제공하는 강력한 프레임워크
    - 이후 프로젝트 규모가 커지면서 페이지가 증가하고, SEO가 중요해지면서 Next.js로 마이그레이션을 고려하고 있기 때문에 Next.js의 기반이 되는 React를 선정하게 됨

<details>
<summary>버전 선정 이유</summary>
<div markdown="1">

- **새로운 컴파일러로 코드 더욱 단축**
    - `useCallback`, `useMemo` 같은 API를 사용할 필요가 없어져 코드가 간단해짐
        
- **use 훅으로 비동기적으로 다양한 자원 로드할 수 있음**
    - 이를 통해 `useEffect`와 `useContext`를 최소화 할 수 있을 것이라고 기대
    - `useEffect`와 `useContext`의 `deps`가 너무 많아지게 되면 의도치 않은 리렌더링이 발생하곤 하는데, 이를 막을 수 있을 것으로 예상됨       
    - 하지만 아직 `TypeScript`가 완전한 타입 지원은 하지 않는 실험적 기능이기 때문에, 수동적으로 타입을 보완하며 조심스럽게 사용해 볼 예정
        
- **forwardRef 사용 안해도 됨**
    - 자식 컴포넌트에서 ref를 사용하기 위해서는 forwardRef를 사용해야 했는데, 이제는 이를 사용하지 않고도 ref 속성을 바로 사용할 수 있음
        
- **useFormStatus**
    - 폼이 제출 완료되었는지, 제출중인지 추적할 수 있게 됨<br/>
    회원가입이나 마이프로필 편집 시에 유용하게 사용 할 수 있을 것
        
- **낙관적 업데이트**
    - `useOptimistic` 훅은 좋아요 같은 UI를 즉시 업데이트하는 낙관적 업데이트에 유용
- **리소스 사전 로딩**
    - `preload`, `preinit` API를 활용해서 리소스 사전 로딩으로 성능 최적화가 가능       
    - 우리 서비스는 귀여운 컨셉추얼 SNS이기 때문에 폰트도 특별한 리소스를 사용할 예정이고, 아이콘이나 사진들이 많이 들어갈 예정<br/>
    ⇒ 리소스 사전 로딩을 통해서 사용자 경험을 향상시킬 수 있을 것으로 기대

</div>
</details>

### Next.js 선정 이유
- **폴더 구조 기반 라우팅**
    - 개발하기 편함
- **SSR / SEO**
    
    - Next.js는 SSR을 기본적으로 지원하여 **모든 페이지를 사전 렌더링**함 
    - 서버에서 각 페이지에서 HTML을 미리 생성해서 클라이언트로 전송해주기 때문에 **SEO에 유리**    
    - 커뮤니티 서비스의 특성상 검색엔진에 자주 노출될 수록 사용자 유입이 빠르기 때문에 Next.js를 선택
    
- **Image 최적화**
    
    - Next.js에서는 Image 최적화를 도와줌
    - 기본 제공하는 `<Image>` 태그를 잘 활용하면 이미지 로드시의 부하를 줄이고 빠르게 사용자에게 보여줄 수 있음
    - 우리 서비스는 게시글에 이미지를 올릴 수 있고, 추후에는 미스코리냥 대회를 통해 사진 기반의 대회를 기획중이기 때문에 Image 최적화는 상당히 매력적인 장점
        <details>
        <summary>최적화 방식</summary>
        <div markdown="1">

        - webp 형식으로 변환 (config에서 avif 형식도 설정할 수 있음) ⇒ 사이즈가 작아서 전달 속도가 빠름
        - lazy loading
        - 반응형 이미지 리사이징 자동 지원
        - 이미지 캐싱 지원

        </div>
        </details>

- **React 기반 ⇒ 컴포넌트의 장점 활용 가능**
    
    - Next.js는 위의 장점들 외에도 React를 기반으로 한다는 아주 큰 장점이 존재
    - React처럼 컴포넌트를 활용하여 재사용함으로 효율성을 높일 수 있고, React와 결합하는 tanstack-query, 스타일 라이브러리 등의 라이브러리와도 유연하게 결합
    - 이미 거대해진 React의 생태계를 활용하면서 추가로 코드 스플리팅, SEO, 이미지 최적화 등의 장점까지 누릴 수 있기 때문에 Next.js 프레임워크를 사용하기로 결정

<details>
<summary>버전 선정 이유</summary>
<div markdown="1">

- Image 최적화 과정에서 Hydration 불필요 (13버전 이후)
    - 기존에는 `next/image`의 `<Image>`가 lazy loading 될 때 intersection observer를 사용하여 구현되어 있었음
    - 13버전 이후로는 img 태그의 기본 property인 loading으로 구현 방법을 변경하여 JS 사용량이 줄어들어 hydration이 불필요해짐
- React 19와 호환
- 데이터 요청이 필요없는 컴포넌트를 비동기로 처리 ⇒ 초기 로드 속도를 높임
- 기본 캐싱 설정 해제 됨
    - GET 요청 및 클라이언트 내비게이션의 기본 캐싱 설정이 해제되었습니다. Tanstack Query같은 라이브러리의 캐싱 기능과 중복되지 않음!
- [`<Form>` 컴포넌트](https://nextjs.org/blog/next-15#form-component)
    - form 요소를 확장한 최적화 컴포넌트로, 제출 경로를 프리패칭 하고 제출 데이터를 쿼리 스트링으로 보존 <br/>
    회원가입/마이프로필 편집에서 활용해 볼 수 있을 듯
- Turbopack Dev 안정화
    - 매우 빠른 개발 환경과 반응 속도를 지원하는 Turbopack이 안정화됨<br/>
    vite → webpack으로 넘어가면서 발생할 역체감을 해결해 줄 수도 있겠다는 기대
- 정적 라우트 표시기
    - 개발 중에 경로가 사전 렌더링 되는지 여부를 화면에 표시해줌. 이를 통해 SSR 이 잘 동작하는지 확인 가능

</div>
</details>


## 스타일 라이브러리
> ✅ [tailwindCSS 4.0](https://tailwindcss.com/)

### 비교
|  | CSS-in-CSS | CSS-in-JS | 유틸리티 기반 |
| --- | --- | --- | --- |
| ex. | 전통적인 `.css`, `SCSS`, 또는 `CSS Modules` | `styled-components`, `emotion` | `Tailwind CSS` |
| 장점 | - **가장 기본적이고 익숙한 방식**<br/>- **퍼포먼스가 빠름** (런타임 부담 없음)<br/>- **분리된 파일**이라 유지보수가 편함 | - **컴포넌트와 스타일이 한 파일에** → 컴포넌트 별로 스타일 나눌 수 있음<br/>- **props 기반 동적 스타일링** 가능<br/>- **자동 클래스 네이밍** → 충돌 없음 | - **빠른 스타일링** → 클래스 조합만으로 UI 완성<br/>- **디자인 일관성 보장** → 디자인 시스템 내장<br/>- **퍼포먼스 최적화 잘됨** → PurgeCSS로 미사용 클래스 제거<br/>- 클래스 이름만 보면 어떤 스타일인지 명확 |
| 단점 | - 전역 클래스 충돌 가능성 있음 (CSS Modules 쓰면 방지 가능)<br/>- 동적 스타일 적용이 번거롭고 JS와 연결 불편<br/>- 컴포넌트 기반 구조에선 코드 분산으로 관리 어려움 | - JS 런타임에 스타일을 생성 → **성능 이슈** 가능<br/>- **초기 세팅이 필요함** (Next.js에선 Babel 플러그인 설정 등) | - **HTML에 className이 길어짐**<br/>→ `<div class="flex items-center justify-between text-gray-700 text-sm">`<br/>- **스타일 커스터마이징은 설정 파일에서** 따로 해야 함<br/>- **로직 기반 조건부 스타일링**은 직접 class 조작해야 해서 JS 코드가 지저분해질 수 있음 |

### 선정 이유
- **SSR의 장점을 해치지 않음**
    - CSS-in-JS의 경우, 해당 컴포넌트들은 **클라이언트 컴포넌트**로 설정해줘야 함
    - 규모가 커질 수록 `"use client"`를 남발하게 되고, 점점 Next.js를 쓴 의미가 퇴색되는 경험을 해봄
    - tailwind CSS는 정적 CSS를 사전에 동적으로 빌드해서 제공하기 때문에 Next.js와 궁합이 좋음
- **검증된 성능**
    - Next.js 프레임워크에서 권장하는 만큼, 많은 개발자들이 Next.js + tailwindCSS의 조합을 사용하면서 어느정도 검증 되었다고 생각함
    - 특히 빌드 과정에서 Purge 기능으로 최적화를 해주기 때문에, 실제 사용된 클래스만 남기니까 렌더링 속도도 빠르고 최적화가 잘됨
- **디자인의 일관성**
    - tailwindCSS에서 기본 제공해주는 디자인 시스템을 활용하면 디자인이 어느 정도 일관성을 갖출 수 있을 것으로 예상됨
    - 또한 디자인에 대한 고민 할 시간을 줄이고 비즈니스 로직과 성능 최적화에 더 신경 쓸 수 있을 것임
- **shadcn**
    - 디자이너가 없는 프로젝트의 특성상, 컴포넌트들끼리 완벽하게 디자인적으로 일관성을 갖기는 어려움. 또한 핵심 로직에 집중할 시간을 벌기 위해서 **`shadcn`을 활용해보고자** 함
    - shadcn은 tailwindCSS로 된 코드 조각들이기 때문에 tailwindCSS를 선택하게 되었습니다.
- **한계 극복**
    - tailwindCSS를 사용하면서 가장 한계점이라고 생각했던 부분은 바로 컴포넌트 파일에 class 이름이 너무 길어지고 가독성이 안 좋아진다는 것.
    - 이번 프로젝트를 통해서는 구조화를 해보면서 해당 단점을 보완해가며 진행해보고 싶음

<details>
<summary>버전 선정 이유</summary>
<div markdown="1">

- 고성능 엔진
    - v 4.0의 엔진은 아키텍처와 속도 개선되었다고 합니다.
- CSS 설정 간단해짐
- Vite 와의 통합 간소화
- 최신 CSS 기술들 지원
    - 기존에 CSS를 직접 작성해야 했던 한계를 극복하여, 최신 CSS 기술들(컨테이너 쿼리, 3D, starting-style 등)을 tailwindCSS에서 자체적으로 활용할 수 있을  것으로 기대합니다.

</div>
</details>


## 전역 상태 관리 라이브러리
> ✅ [zustand 5.0.3](https://zustand-demo.pmnd.rs/)

### 비교

|  | [redux](https://redux.js.org/) | [zustand](https://zustand-demo.pmnd.rs/) | [jotai](https://github.com/pmndrs/jotai) | [recoil](https://github.com/facebookexperimental/Recoil#readme) |
| --- | --- | --- | --- | --- |
| 점유 순위 | 1 | 2 | 3 | 4 |
| 러닝 커브 | 높음 | 낮음 | 낮음 | 중간 |
| SSR | 가능 | 가능 | 가능 | 어려움 |
| size | 283KB | 87.1KB | 487KB | 2.20MB |

### 선정 이유
- **익숙하다**
    - MVP는 빠르게 개발해야 하기 때문에, 익숙한 라이브러리를 고르는 것도 중요하다고 생각함
- **redux로 마이그레이션이 쉽다**
    - zustand와 redux는 flux 패턴으로 되어있어서 유사한 점이 있음
    - 만약 zustand로 부족함을 느끼고 redux로 추후 마이그레이션 하고 싶어져도 마이그레이션 부담이 적음
- **전역 상태로 관리할 요소**
    - 로그인 회원 정보 / 메인 페이지의 게시글 필터 조건 / modal 오픈 여부 / 사용자의 알림 개수 / 이벤트? 등
    - MVP 단계에서는 관리할 요소가 그렇게 많지 않기 때문에 `zustand`를 사용하고 필요성이 느껴지면 `redux`로 마이그레이션 고려

<details>
<summary>버전 선정 이유</summary>
<div markdown="1">

- 호환
    - React 18 이상과 호환
    - TypeScript 4.5 이상과 호환
- 번들 사이즈 줄어듦
    - 절반 이상으로 줄어들어 좋습니다…

</div>
</details>

## API 요청(데이터 패칭) 라이브러리
> ✅ [TanStack Query 5.56.2](https://tanstack.com/query/latest)

### 비교

|  | tanstack query | SWR | redux toolkit query |
| --- | --- | --- | --- |
| 궁합/조합 | zustand와 궁합이 좋음 | Next.js와 궁합이 좋음 | redux와 궁합이 좋음 |
| 캐싱 | 매우 강력 | 기본 제공 | 기본 제공 |
| useQuery | ✅기본 제공 | ✅있음 (useSWR) | ✅있음 (useGetXXXQuery) |
| useMutation | ✅별도 훅으로 제공 | ❌ 직접 fetch 후 mutate | ✅있음(useAddXXXMutation) |
| useInfiniteQuery | ✅강력하게 제공 | ⚠️별도 플러그인 or 커스텀 구현 | ⚠️직접 pagination 매핑 필요 |
| Query 상태 (isLoading, isFetching 등) | ✅세분화된 상태 제공 | ⚠️일부 제공 (isLoading 없음) | ✅기본 포함 |

### 선정 이유
- **다른 라이브러리에서 제공하지 않는 기능들을 다수 보유**
    - 로딩, 리패치, 에러, 무한 스크롤 등을 기본 제공하여 직접 구현하지 않아도 되어 불필요한 리소스를 낭비하지 않을 수 있음
    - 특히 useInfiniteQuery<br/>
    커뮤니티 서비스 특성상 무한 스크롤이 많이 필요할 것으로 예상되는데, 가장 쉽게 사용할 수 있는 라이브러리는 Tanstack Query임


<details>
<summary>버전 선정 이유</summary>
<div markdown="1">

- 5버전 부터 `useQuery`를 비롯한 함수들은 옵션들이 정의된 객체를 파라미터로 전달받아 실행
    - before
        ```js
        useQuery(queryKey, queryFn, options);
        useQuery(queryKey, options);
        useQuery(options);
        ```
    - after
        ```js
        useQuery({ queryKey, queryFn, ...options });
        ```
    
- `suspense` 안정화
    - `useSuspenseQuery`, `useSuspenseInfiniteQuery`, `useSuspenseQueries` 안정화되어 `suspense` 기능을 활용해볼 수 있을 듯<br/>
    데이터 로드 되기 전에 사용자에게 suspense UI 보여줌으로서 사용자 경험을 높일 수 있을 것이라고 생각

</div>
</details>

## IDE
> VSCode
### 선정 이유
- **생산성 향상**
    
    이미 손에 익어 익숙한 IDE 이기 때문에, 생산성이 높을 것으로 예상됩니다.
    
- **강력한 플러그인 생태계**
    
    다양한 플러그인을 지원하여 개발 속도를 더욱 높여 줍니다.

## 빌드 툴
> MVP : ✅ [Vite 6.3.1](https://ko.vite.dev/)<br/>
> ver.2 이후 : ✅ [Webpack](https://webpack.kr/) or [Turbopack](https://nextjs-ko.org/docs/architecture/turbopack)

### 비교
|  | Webpack | Turbopack | Vite |
| --- | --- | --- | --- |
| 설명 | Next.js에 탑재된 전통 빌드 툴 | Next.js의 새로운 공식 빌드 엔진 (아직 베타) | 최신형 초고속 빌드 도구 |
| Next.js와 호환성/안정성 | 기본 사용 | 실험적 적용 가능 (최근 안정화) | 직접 사용 불가 |
| 속도 | 중간 | 매우 빠름 | 매우 빠름 |
| 장점 | - 풍부한 생태계<br/>- 예제가 많아서 검색만으로 문제 해결이 쉬움<br/>- 유연한 설정 제공<br/>- 트리 쉐이킹 | - Next.js와 궁합(?)이 좋음<br/>- 빠름 | - 빠름<br/>- 초기 설정이나 기본 사용이 쉬움<br/>- 빠른 프로토타이핑에 적합 |
| 단점 | - 설정이 복잡함<br/>- 속도가 느림 | - 아직 초기 | - Next에서 사용 X |

### 선정 이유

- 초기 설정과 사용이 쉬움
    - 빠르게 MVP를 개발해야 하는 초기 단계에서는 Vite로 빠르게 개발할 수 있을 것이라고 생각
- 빠른 속도
    - 아직 사용해보지 못한(webpack만 사용해봄) Vite를 경험해보면서 빠른 속도의 개발과 빌드를 기대

## Package Manager
> ✅ [npm](https://nodejs.org/ko) 

### 비교
|  | npm | yarn |
| --- | --- | --- |
| 설명 | Node Packge Manager | 페이스북에서 만든 자바스크립트 패키지 매니저 |
| 특징 | - Node.js의 기본 패키지 관리자<br/>- 현재 단점을 많이 보완해서 performance 차이가 그리 크지 않음<br/>- 접근성, 점유율 높음 | - 패키지를 설치할 때 병렬로 처리, 캐시 ⇒ performance와 speed 증가<br/>- 안정성, 보안성 |

### 선정 이유
- 접근성이 좋음, 높은 점유율
    - 아직 패키지 매니저에 대한 이해도가 높지 않기 때문에, 작은 문제가 생겼을 때 당황할 확률이 높음. 풍부한 생태계를 가진 npm을 사용하면 디버깅 또는 해결이 빠른 시간 안에 될 것으로 예상

## Test
> [Jest](https://jestjs.io/) + [React Testing Library(RTL)](https://testing-library.com/)

### 필요한 이유
- CI 과정에서 Unit Test → Integration Test → E2E Test 진행 예정
    - Cloud 파트와 논의 결과 CI 단계에서 Test를 진행하기로 결정        
        이는 배포되기 전, 어디에서 어떤 문제가 발생했는지 미리 발견할 수 있어 배포의 안정성을 높임
- 협업
    - 내가 하나의 기능을 개발할 때, 테스트를 먼저 작성해두면 팀원들이 어디까지 진행되었는지를 바로 확인할 수 있음

### 선정 이유

- 단위 테스트는 Jest, 행위 테스트는 RTL
    - 간단한 함수에 관한 테스트는 Jest를 통해서 진행하고, Jest를 기반으로 하고 React에서 권장하는 RTL을 통해 행위 테스트를 진행하려고 합니다.