# 4단계: Docker 컨테이너화 배포 설계

## 필요성 (Why)

- **환경 일관성 보장**
게시글, 댓글, 채팅에 서로 다른 모델이 사용되므로, 각 모델의 환경을 일관되게 유지하기 위해 컨테이너화가 필요합니다.
- **배포 속도 대폭 개선**
가용성이 높아야 하는 커뮤니티 서비스이므로 기존 수작업 배포에 걸리던 시간을 단축해 사용자 경험을 향상합니다.
- **의존성 관리 용이성**
Node.js, Python, CUDA 등 런타임을 Dockerfile에 고정해, 라이브러리 충돌·보안 패치 누락 위험을 제거합니다.
- **GPU 추론 서비스 컨테이너화**
GCP GPU VM 위에서 `nvidia/cuda` 베이스 이미지로 자체 모델 컨테이너를 실행해, 드라이버 설치나 환경 차이 없이 일관된 성능을 보장합니다.
- **로그·모니터링 일원화**  
모든 컨테이너 로그를 CloudWatch Logs, Prometheus, EFK 등으로 중앙 집중  
이미지 레벨에서 Healthcheck, Readiness probe 설정으로 비정상 컨테이너 자동 교체


---

## 1. Docker 도입 결정 및 범위

- **컨테이너화 대상**
    1. **Frontend** (React SPA)
    2. **Backend** (FastAPI)
    3. **Model Inference Service** (GCP GPU VM 상의 Docker 컨테이너)
- **도입 이유**
    - 서비스가 Node.js, Python, GPU 복합 스택이므로, Docker로 환경 격리 및 배포 일관성을 확보해야 합니다.
    - 컨테이너 이미지를 표준화해 신규 인스턴스 배포 시 환경 검증 비용을 제로로 만듭니다.
- **예상 변화**
    - 신규 서버 프로비저닝 시 AMI 패치·런타임 설치 불필요
    - GitHub Actions → ECR → `docker pull` → ASG 롤링 업데이트 자동화

---

## 2. 컨테이너 배포 전략 설계

1. **이미지 빌드 & 태깅**
    - GitHub Actions CI에서 커밋 SHA 기반 태그 (`:<git-sha>`)로 각 서비스별 이미지 빌드
2. **레지스트리**
    - AWS ECR: `123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/community/<service>:<tag>`
3. **배포 방식**
    - 기존 **Rolling Update**방식 유지
    - **Prod**: EC2 Auto Scaling Group 내 각 인스턴스가 `docker pull` → `docker run`
    - **Dev**: Docker Compose 로 로컬·CI 테스트 환경 구축
4. **네트워크 & 스케일링**
    - **Public Subnet**: ALB(80/443), NAT 인스턴스(t3.micro)
    - **Private Subnet**: Frontend ASG, Backend ASG, RDS, S3 Endpoint
    - **Auto Scaling**
        - Frontend ASG: min=1, max=4 (CPU > 50%)
        - Backend ASG: min=2, max=6 (CPU > 70% / Latency > 200ms)
5. **개발 vs 운영 차이**
    - 로컬: `docker-compose.dev.yml` 사용
    - 운영: ECS/EKS 전환까지 EC2+ASG로 임시 운영

## 2.1  파이프라인
```mermaid
flowchart LR
    A["개발자 커밋"] --> B["CI: 빌드 & 테스트"]
    B --> C["Integration Tests (Dev 환경)"]
    C --> D["Dev 배포 (자동)"]
    D --> E["수동 승인"]
    E --> F["Prod 배포 (Rolling Update)"]
    F --> G["스모크 테스트"]

```
1. **CI(빌드·테스트)**
    - 커밋/PR → GitHub Actions 실행 → Docker 이미지 빌드·테스트
2. **Integration Tests**
    - Dev 환경(단일 EC2 + Docker Compose)에 배포 후 통합 테스트
3. **Dev 배포**
    - `dev` 브랜치 머지 시 자동으로 Dev 서버에 새 이미지 배포
4. **수동 승인**
    - 운영 안정성 확보를 위해 프로덕션 배포 전 수동 승인(PR 승인)
5. **Prod 배포**
    - `main` 브랜치 머지/Tag 시 ASG Rolling Update로 새 컨테이너 배포
6. **스모크 테스트**
    - 헬스체크·주요 페이지 로드 확인, 실패 시 롤백

## 2.2 배포 전략

- **배포 방식**: **Rolling Update**
    - ASG / ECS Deployment에서 기존 컨테이너를 하나씩 교체
    - `minimumHealthyPercent=100%`, `maximumPercent=200%` 설정으로 무중단 보장
- **Dev vs Prod**
    - **Dev**: 단일 EC2 인스턴스 MVP 배포에 사용하던 단일 인스턴스 + docker
    - **Prod**: Multi-AZ ASG + ALB + Auto Scaling + NAT 인스턴스 + MySQL(EC2) + S3 + ECR + GCP GPU

---

## 2.3 환경 구성

### 2.3.1 Dev 환경 (비용 최적화)

- **인프라**
    - **EC2 t3.small** ×1 (Public Subnet, 퍼블릭 IP 할당)
    - **Docker Compose**로 Frontend, Backend 실행
    - **NAT Gateway** 생략 (퍼블릭 IP → 직접 GCP 호출 or EC2로 NAT Gateway 대체)
    - **MySQL(EC2)**: db.t3.micro (Single-AZ), 최소 샘플 데이터
    - **S3**: 로컬 테스트 시 LocalStack S3, 스테이지 시 테스트 전용 버킷
- **네트워크**
    - 보안 그룹:
        - SSH(22) 제한, HTTP(80)·HTTPS(443), API 호출(8000), GCP GPU(8001) 허용
    - VPC Endpoint: S3 (프라이빗 경로)
- **CI/CD (GitHub Actions)**
    - `dev` 브랜치 푸시 시 자동 배포
    - SSH 액션으로 Dev EC2에 컨테이너 재시작
```yaml
# .github/workflows/dev-deploy.yml
name: Dev Build & Deploy

on:
  push:
    branches: [ dev ]

jobs:
  build-test:
    name: Build & Test
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '16'

      - name: Install & Build Frontend
        run: |
          cd frontend
          npm ci
          npm run build

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.9'

      - name: Install & Test Backend
        run: |
          cd backend
          pip install -r requirements.txt
          pytest --maxfail=1 --disable-warnings -q

      - name: Log in to ECR
        run: |
          aws ecr get-login-password --region ap-northeast-2 \
            | docker login --username AWS --password-stdin 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com

      - name: Build & Push Docker images
        run: |
          # Frontend
          docker build -t community/frontend:dev ./frontend
          docker tag community/frontend:dev 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/community/frontend:dev
          docker push 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/community/frontend:dev

          # Backend
          docker build -t community/backend:dev ./backend
          docker tag community/backend:dev 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/community/backend:dev
          docker push 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/community/backend:dev

  deploy-dev:
    name: Deploy to Dev
    needs: build-test
    runs-on: ubuntu-latest
    steps:
      - name: SSH & Deploy
        uses: appleboy/ssh-action@v0.1.6
        with:
          host: ${{ secrets.DEV_HOST }}
          username: ubuntu
          key: ${{ secrets.SSH_KEY }}
          script: |
            # ECR 로그인
            aws ecr get-login-password --region ap-northeast-2 \
              | docker login --username AWS --password-stdin 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com

            # 컨테이너 재시작
            cd ~/deploy
            docker-compose pull
            docker-compose up -d --remove-orphans

```
<h3>Dev 환경 전체 구성 요약</h3>

구성 요소 | Prod (간략) | Dev (업데이트)
-- | -- | --
VPC | Public / Private | Public / Private
NAT | NAT Gateway | NAT EC2 인스턴스 (t3.micro)
ALB | ALB (80/443) | ALB (80/443)
Frontend ASG | EC2+Docker Compose / ECS/EKS 향후 전환 | EC2+Docker Compose (min=1, max=2)
Backend ASG | EC2+Docker Compose / ECS/EKS 향후 전환 | EC2+Docker Compose (min=1, max=2)
MySQL(EC2) | Multi-AZ MySQL | Single-AZ db.t3.micro (샘플 데이터)
S3 | S3 Bucket → VPC Endpoint | S3 Bucket 또는 LocalStack (테스트용)
GCP GPU VM | Public HTTPS endpoint | Public HTTPS endpoint (Backend가 NAT 인스턴스 통해 호출)


<!-- notionvc: 96194784-89f3-4427-af81-69c3e5934a83 -->

### 2.3.2 Prod 환경

- **인프라**
    - **VPC**: Public/Private 분리
    - **ALB** (80/443) + **NAT 인스턴스**(t3.micro)
    - **Private Subnet**: ASG (Frontend 1–4, Backend 2–6), RDS Multi-AZ, S3, VPC Endpoint
    - **GCP GPU VM** (Model Inference, T4), 퍼블릭 HTTPS 엔드포인트
    - **Auto Scaling** frontend, backend 각각 auto scaling
- **네트워크 & 보안**
    - ALB → Frontend 타겟 그룹
    - Frontend -> alb -> Backend (분리된 auto scaling group) 
    - Backend → NAT → Internet → GCP GPU
    - 보안 그룹: 최소 권한 원칙
- **배포**
    - GitHub Actions CD: `main` 브랜치 머지 시 ECR 푸시 → ASG Rolling Update
    - CloudWatch Alarm 실패 시 자동 롤백 스크립트 실행
- **단일 alb 보안사항 및 대처방안**
* 원인: 비용 문제로 alb를 하나만 사용. frontend, backend 각각 auto scaling하여 효율화하기 위해 auto scaling group을 모두 public alb에 연결 
* 문제: 내부 ALB 없이 Public ALB만 사용할 경우 -> backend 경로가 사용자에게 노출되어 보안 위험 발생
* 해결: Backend Security Group에서 Inbound를 alb로만 허용. JWT를 사용해 사용자 인증(이미 구현되어있음). WAF + CloudWatch를 사용해 비정상 접근, 입력 감지.

| 컴포넌트         | 설명                                                                 |
| --------------- | -------------------------------------------------------------------- |
| **ALB**           | Internet-facing, Listener(80/443)                                    |
| **Target Group**  | tg-frontend → Frontend ASG<br>tg-backend → Backend ASG               |
| **ASG-Frontend**  | Frontend 서버 풀<br>스케일링 지표: RPS, CPU, 메모리 등               |
| **ASG-Backend**   | Backend 서버 풀<br>스케일링 지표: 레이턴시, 큐 길이, CPU 등          |
| **SGalb**         | Inbound: 0.0.0.0/0 → 80, 443                                         |
| **SGfe (FE EC2)** | Inbound: SGalb → 80, 443                                             |
| **SGbe (BE EC2)** | Inbound: SGalb → 80, 443<br>또는 SGfe → 80, 443                       |
| **Subnet**        | Front/Back EC2 모두 Private Subnet (퍼블릭 IP 없음)                  |

3.1 ALB → Target Group → ASG
ALB Listener(80/443)

Path-based Rule

/api/* → tg-backend

/* → tg-frontend

각 Target Group에 해당 ASG 자동 등록/제거

3.2 Security Group

SGalb

```yaml
Inbound:
  - Source: 0.0.0.0/0
    Port: 80, 443
```
SGfe
```yaml
Inbound:
  - Source: SGalb
    Port: 80, 443
```
SGbe (선택 1)
```yaml
Inbound:
  - Source: SGalb
    Port: 80, 443
```
SGbe (선택 2)
```yaml
Inbound:
  - Source: SGfe
    Port: 80, 443
```
<h2>2.4 모니터링 방안</h2>

종류 | 수집 대상 | 도구 | 알림 설정
-- | -- | -- | --
접속 로그 | ALB Access Logs → S3 | S3, Athena | Athena 쿼리 기반 Slack 알림
애플리케이션 로그 | Docker 컨테이너 stdout/stderr → CloudWatch Logs | CloudWatch Logs | Metric Filter(ErrorCount > 0) → SNS → Slack
메트릭 | CPU, Memory, RPS, Latency | CloudWatch | Alarm(CPU>70%, 5XX>1%) → SNS → PagerDuty
스모크 체크 | /health, 주요 페이지(200 OK) | GitHub Actions | 배포 워크플로우 실패 시 알림
트레이싱 | API Latency | X-Ray / OpenTelemetry | 오류 발생 시 Slack 알림


<p><strong>로그 분석</strong>: CloudWatch Logs Insights, Athena for S3</p>
<!-- notionvc: e3f955dc-29f2-429f-9cb2-51e0b4ae7e36 -->

```mermaid
sequenceDiagram
  participant DevLocal as 개발자 로컬
  participant GitHub as GitHub
  participant DevCI as Dev CI/CD
  participant DevHost as Dev EC2
  participant QA as QA/개발자
  participant PullReq as Pull Request
  participant ProdCI as Prod CI/CD
  participant ProdHost as Prod EC2
  participant Smoke as 스모크 테스트
  participant Mon as 모니터링/알림

  DevLocal->>GitHub: 코드 커밋 & 푸시(dev 브랜치)
  GitHub->>DevCI: Dev-Frontend/Backend/AI 워크플로우 실행
  DevCI->>ECR: `community/*:dev` 이미지 빌드 & 푸시
  DevCI->>DevHost: SSH → `docker-compose pull && up -d`
  DevHost-->>QA: Dev 환경 반영 완료 (http://dev.example.com)
  QA->>DevHost: 통합 테스트 & 버그 리포트
  QA-->>DevLocal: 수정 요구, Dev 환경 재검증

  DevLocal->>PullReq: dev → main PR 생성
  PullReq-->>QA: 코드 리뷰 & 승인
  PullReq-->>GitHub: PR 머지(main 브랜치 업데이트)

  GitHub->>ProdCI: Prod-Frontend/Backend/AI 워크플로우 실행
  ProdCI->>ECR: `community/*:prod` 이미지 빌드 & 푸시
  ProdCI->>ProdHost: SSH (또는 ASG 롤링 업데이트) 실행
  ProdHost-->>Smoke: Prod 환경 반영 완료 (https://prod.example.com)
  Smoke->>ProdHost: `/health`, 주요 API 호출
  Smoke-->>Mon: 결과 보고 (Pass/Fail)
  Mon-->>ProdCI: 실패 시 롤백 트리거
```
## 3. 클라우드 구조 다이어그램
<img width="848" alt="image" src="https://github.com/user-attachments/assets/fcc88590-3a49-44a5-b8da-afe0d8aeb891" />





Dockerfile 예시 (Backend)
```text
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
HEALTHCHECK --interval=30s --timeout=5s \
  CMD curl -f http://localhost:8000/health || exit 1
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]

```

## 5. Docker Compose 예시
```YAML
versn: '3.8'
services:
  frontend:
    image: 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/community/frontend:latest
    ports:
      - "3000:80"
    environment:
      - REACT_APP_API_URL=https://dev.example.com/api

  backend:
    image: 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/community/backend:latest
    ports:
      - "8000:8000"
    environment:
      - DB_HOST=dev-db.example.com
      - DB_USER=dev
      - DB_PASS=secret


```

배포 스크립트 예시
```Shell
#!/bin/bash
set -e
AWS_REGION=ap-northeast-2
ECR_URL=123456789012.dkr.ecr.$AWS_REGION.amazonaws.com

aws ecr get-login-password --region $AWS_REGION \
  | docker login --username AWS --password-stdin $ECR_URL

for svc in frontend backend; do
  IMAGE="$ECR_URL/community/$svc:latest"
  docker pull $IMAGE
  docker stop community-$svc || true
  docker rm community-$svc  || true
  docker run -d --name community-$svc \
    -e $(grep -v '^#' .env.$svc | xargs) \
    $IMAGE
done


```
## 6. 롤백 전략
```yaml
rollback:
    if: failure()                      # smoke-test 실패 시
    needs: smoke-test
    runs-on: ubuntu-latest
    steps:
      - name: Rollback to Previous Version
        uses: appleboy/ssh-action@v0.1.6
        with:
          host: ${{ secrets.PROD_HOST }}
          username: ubuntu
          key: ${{ secrets.SSH_KEY }}
          script: |
            cd ~/deploy
            PREV=$(cat previous_version.txt)
            echo "Rolling back to $PREV"
            docker-compose pull
            docker-compose up -d community-frontend=$PREV community-backend=$PREV
```
## 6.2 수동 롤백
```bash
#!/bin/bash
# ~/deploy/rollback.sh

# 이전 버전 태그 읽기
PREV_TAG=$(cat previous_version.txt)

# 컨테이너 롤백
docker-compose pull
docker-compose up -d community-frontend=$PREV_TAG community-backend=$PREV_TAG

echo "Rolled back to $PREV_TAG"

```