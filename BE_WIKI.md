# 미야옹 Backend Wiki
### [서비스 바로가기](여기에_서비스_URL_삽입)
[Backend Repository](https://github.com/100-hours-a-week/9_meow_be/)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [ERD](#ERD)
> - [API](#API)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)

<br />

## 개발 일정

| 기간 | 주요 작업 |
|------|-------------|
| 03/31 ~ 04/13 | 경쟁사 분석, 기획 구체화 |
| 04/14 ~ 04/27 | 아키텍쳐 설계, 기술 스택 선정, API 명세서 작성 |
| 04/28 ~ 05/11 | 카카오 로그인 API 연결, 회원가입/게시글 작성/상세보기 기능 구현 |
| 05/12 ~ 05/18 | 댓글 작성 및 좋아요 기능 구현, 팔로우/팔로잉 기능, 카테고리별 게시글 조회 기능 구현 |
| 05/19 ~ 06/01 | 마이 페이지, 프로필 수정, 미스코리냥 신청/투표/컨셉사진 기능, JWT 보안 기능, 회원 탈퇴 기능 |
| 06/02 ~ 06/15 | 채팅 기능 개발 환경 세팅 및 1차 개발 |
| 06/16 ~ 06/22 | 채팅 기능 2차 개발, 미스코리냥 실시간 랭킹 기능 개발 환경 세팅 |
| 06/23 ~ 07/06 | 실시간 랭킹 기능 개발 및 성능 향상, 채팅 기능 성능 향상, 회원 탈퇴 기능 업그레이드 |


<br />

## 컨벤션 룰

### 1. 코드 스타일 가이드
1. EditorConfig 설정

설정 항목 | 값 | 설명
-- | -- | --
charset | utf-8 | 파일의 문자 인코딩 방식을 UTF-8로 지정합니다.
end_of_line | lf | 줄 끝(line ending)을 Unix 스타일(lf)로 지정합니다.
indent_style | space | 들여쓰기를 탭(tab)이 아닌 공백으로 지정합니다.
insert_final_newline | true | 파일의 마지막 줄에 빈 줄을 추가합니다.
trim_trailing_whitespace | true | 각 줄 끝에 불필요한 공백 문자를 자동으로 제거합니다.
max_line_length | 120 | 한 줄에 허용되는 최대 문자 수를 120자로 제한하여 가독성을 높입니다.




### 2. CheckStyle 설정

항목 | 규칙
-- | --
클래스명 | 파스칼 케이스 사용 ex) UserService,KakaoClient
변수명 및 메서드명 | 카멜 케이스 사용 ex) userId, getAccessToken
상수명 | 대문자 + 언더스코어 ex) MAX_SIZE
패키지명 | 모두 소문자, 점(.)으로 구분 ex) com.user.domain
탭 사용 | 공백 2칸(스페이스) 사용
줄 바꿈 | Unix 스타일
최대 라인 길이 | 한줄에 100자까지 허용
제어문 블록 {} | 항상 중괄호 사용
연산자 배치 | 연산자는 앞줄에 위치
import 순서 | 아래 순서로 그룹화 및 빈 줄로 구분:<br>1. `java.*`, `javax.*`<br>2. 외부 라이브러리<br>3. 프로젝트 내부 import 
주석 스타일 | - Javadoc 사용 권장 (`/** ... */`)<br>- 한 줄 주석은 `//`로 시작<br>- 코드 중간에 주석 달지 않기 

### 3. 커밋 메시지 컨벤션
>
<br>

** 커밋 메시지는 type: message 형식을 따르며, 아래의 규칙을 따릅니다. **  

**제목 규칙**

- 제목은 다음 대소문자 스타일 중 하나를 따라야 합니다:
    - sentence-case
    - start-case
    - pascal-case
    - upper-case
    - lower-case
- 제목 끝에 마침표(.)를 사용하지 않습니다.
- 제목은 최소 5자 이상이어야 합니다.
- 제목과 본문을 빈 행으로 구분한다.
- 제목의 첫 글자는 대문자로 작성한다.
- 전체 헤더는 72자를 초과하지 않아야 합니다.
- 어떻게 보다는 무엇과 왜를 설명한다.

타입 | 설명
-- | --
build | 빌드 관련 파일 수정에 대한 커밋
chore | 분류하기 어려운 자잘한 수정에 대한 커밋
docs | 문서 수정에 대한 커밋
feat | 새로운 기능에 대한 커밋
fix | 수정과 관련된 커밋
refactor | 코드 리팩토링에 관한 커밋
style | 코드 의미에 영향을 주지 않는 수정에 대한 커밋
test | 테스트 코드 수정에 관한 커밋
perf | 성능 개선에 관한 커밋

#### 커밋 메시지 형식
<pre><code>type: 제목 (#이슈번호)

본문 (선택 사항)

</code></pre>

예시
<pre><code>feat: 기능 요약 (#이슈번호)

기능에 대한 간단한 설명 추가

</code></pre>

### 4. 추가 규칙
<ul>
<li>PR 제목은 커밋 메시지와 동일한 형식을 유지합니다.</li>
<li>한 번의 PR은 하나의 목적을 가져야 합니다.</li>
<li>코드 리뷰를 거친 후 병합을 수행합니다.</li>
</ul>
<p>이 컨벤션을 준수하여 팀의 코드 품질을 유지하고 원활한 협업을 진행합시다!</p>
<!-- notionvc: template-id-placeholder -->

<br />

## 트러블 슈팅
- [1. 트러블 슈팅 제목](링크)

<br />

## ERD
- https://www.erdcloud.com/d/bRrk5pWa6mXQC9JM2

<br />

## API
https://docs.google.com/spreadsheets/d/1XyWOzuJGba3DY0ZR_srussWm0S-7m48GwihMA-Tg-64/edit?gid=0#gid=0
https://github.com/100-hours-a-week/9_meow_wiki/wiki/%5BBE%5DAPI_%EC%84%A4%EA%B3%84

<br />

## 배포 환경 및 CI/CD 파이프라인
> 관련 구성 및 파이프라인 설명 작성

<br />

## 코드 품질 관리 도구
> 예시 <br>

| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| .editorconfig |  |  |
| Checkstyle |  |  |
| JaCoCo |  |  |
| Java Test Fixtures |  |  |
| SonarQube |  |  |