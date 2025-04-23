# 4단계: Docker 컨테이너화 배포 설계

## 필요성 (Why)

- **환경 일관성 보장**
개발 · 스테이징 · 프로덕션 모든 환경에서 동일한 Docker 이미지를 사용해, “내 컴퓨터에선 되는데 서버에선 안 돼” 문제를 완전히 제거합니다.
- **배포 속도 대폭 개선**
기존 수작업 배포(≈15분) → `docker pull` + `docker run` 방식(≈2분)으로 신규 호스트 프로비저닝과 롤링 업데이트 시간을 단축합니다.
- **의존성 관리 용이성**
Node.js, Python, CUDA 등 런타임을 Dockerfile에 고정해, 라이브러리 충돌·보안 패치 누락 위험을 제거합니다.
- **GPU 추론 서비스 컨테이너화**
GCP GPU VM 위에서 `nvidia/cuda` 베이스 이미지로 자체 모델 컨테이너를 실행해, 드라이버 설치나 환경 차이 없이 일관된 성능을 보장합니다.
- **운영·비용 효율화**
컨테이너 헬스체크 + ASG 자동 교체 → 장애 시 자동 복구
Nginx 레이어 제거, NAT 인스턴스 사용 등 불필요한 컴포넌트 축소로 월 수십 USD 절감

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
## 3. 컨테이너 구조 다이어그램
```mermaid
flowchart TB
    subgraph AWS_Cloud["AWS Cloud"]
        subgraph Public_Subnet["Public Subnet"]
            ALB["ALB (80/443)"]
            NAT["NAT Instance (t3.micro)"]
        end
        subgraph Private_Subnet["Private Subnet"]
            FE["Frontend Container (ASG)"]
            BE["Backend Container (ASG)"]
            RDS["RDS MySQL\nPrimary/Secondary"]
            S3["S3 Bucket"]
        end
        Internet["Users"]
        Internet --> ALB
        ALB --> FE
        ALB --> BE
        FE --> S3
        BE --> RDS
        BE --> NAT
        NAT --> IGW["Internet Gateway"]
    end

    subgraph GCP_Cloud["GCP Cloud"]
        GPU["GPU VM\nModel Inference"]
    end

    IGW --> GPU
```
Dockerfile 예시 (Backend)
```text
dockerfile
복사편집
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