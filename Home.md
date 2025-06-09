# 동물 시점 SNS 서비스 '미야옹'

### 프로젝트 기간: 2025.03.28 ~ 2025.08.01 <br>
### [서비스 바로가기](https://www.meowng.com/)

##  목차
> - [프로젝트 소개](#프로젝트-소개)
> - [주요 기능](#주요-기능)
> - [팀원 소개](#팀원-소개)
> - [기술 스택](#기술-스택)
> - [개발 일정](#개발-일정)
> - [아키텍처 구조](#아키텍처-구조)
> - [API 명세서](#api-명세서)


<br>

## 프로젝트 소개
- **이름**: "미야옹" 
- **목표**: 선택한 동물의 시점으로 소통하고 콘텐츠를 공유하면서, 다른 사용자들과 상호작용할 수 있는 컨셉츄얼 SNS 서비스 개발

<br>

## 주요 기능
- 사용자가 입력한 텍스트의 말투를 강아지, 고양이 어투로 바꾸어 줌 (성격 선택)
- 사용자의 사진을 입력하면 닮은 고양이, 강아지의 사진으로 프로필을 추천해줌.
- 최고의 고양이(참가자 중)를 선발하는 주기적인 투표 이벤트 주최.
- 실시간 채팅 화면을 구성하여 다양한 동물의 말투로 다같이 대화 할수 있음. 

<br>

## 팀원 소개

| 이름 | 영어 이름 | 역할 | GitHub 아이디 |
|------|-----------|------|------------|
| 서재석 | 👑 Haebo | 인공지능 | [haebo9](https://github.com/haebo9) |
| 김송희 | Sophie | 인공지능 | [sophiness](https://github.com/sophiness) |
| 박정민 | Timmy | 인공지능 | [jungmin827](https://github.com/jungmin827) |
| 이지예 | Jessie | 풀스택(프론트엔드) | [jiyeeeah](https://github.com/jiyeeeah) |
| 곽동윤 | Steve | 풀스택(백엔드) | [dyk000825](https://github.com/dyk000825) |
| 김형진 | Terea | 클라우드 | [kimhyungjin1125](https://github.com/kimhyungjin1125) |
| 신다혜 | Hannah | 클라우드 | [hyehae](https://github.com/hyehae) |

<br>

## 기술 스택

| 분야 | 핵심 기술 스택                                      |
| ---- | ------------------------------------------------- |
| FE   | TypeScript, NextJS, Zustand, tailwindCSS |
| BE   | Java, REST API, FAST API, (MySQL/MongoDB/Redis/Kafka) |
| AI   | Python, FastAPI, Langchain, RAG, Gemini API, PyTorch, Hunging Face |
| CL   | AWS, GCP, Terraform, Docker, Kubernetes, Jenkins, ArgoCD, GitHub Actions |

<br>

## 개발 일정

| 배포 버전  | 기간 | 주요 작업 | 배포 환경 | 
|----------|------|-----------|-----------|
| MVP | 04/01 ~ 05/12 | - 게시글 화면 개발 <br/> - 고양이/강아지 말투 변환 기능 개발 | 빅뱅 배포 | 
| Ver2| 05/13 ~ 06/16 | - 댓글 말투 변환 기능 <br/> - 이벤트 기능 추가 <br/> - 팔로잉/팔로우 기능 <br/> - 게시글 추가/삭제 | 도커 기반 CI/CD 배포(git actions) | 
| Ver3| 06/17 ~ 07/07 | - 실시간 채팅 기능, <br/> - 프로필 이미지 추천 기능 <br/> - 이벤트 기능| 쿠버네티스 + Jenkins + ArgoCD + terraform 배포 | 
| Ver4| 07/08 ~ 07/31 | - 서비스 모니터링 | EKS + terraform 기반 배포 | 
+ MVP : AWS(BE,FE,AI) - gemini api LLM model 
+ Ver2~4 : AWS(BE,FE) + GCP(AI) - FineTuned sLLM model
<br>

## 아키텍처 구조
> (이미지 혹은 도식 첨부)

<br>

## API 명세서
- [Google Sheet](https://docs.google.com/spreadsheets/d/1XyWOzuJGba3DY0ZR_srussWm0S-7m48GwihMA-Tg-64/edit?usp=sharing)

<br>