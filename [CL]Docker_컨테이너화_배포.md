## 4단계: Docker 컨테이너화 배포 설계

---

### 필요성 (Why)

우리 커뮤니티 서비스는 **프론트엔드**(React/Vue), **백엔드**(FastAPI), 그리고 **GPU 기반 자체 모델 추론 서버**로 이루어져 있습니다. 이들 구성 요소를 **두 개의 클라우드**에 분산 배치함에 따라(프론트·백·DB는 AWS, 모델 서버는 GCP) Docker 컨테이너화가 더욱 필수적입니다:

- **환경 일관성 확보**
    - AWS와 GCP의 런타임 차이를 컨테이너가 추상화해, “로컬·스테이징·프로덕션” 어디서나 동일한 이미지로 구동됩니다.
    - 게시글용, 채팅용, 댓글용 등 여러  버전의 AI 모델을 사용하므로 컨테이너화를 통해 일관된 실행 환경을 유지해야 합니다.
- **배포 속도 단축 & 무중단 전환**
    - AWS EC2(Front/Back)와 GCP GPU VM(모델)에서 모두 `docker pull` → `docker run`으로 2–3분 내 재배포 가능
    - 롤링 업데이트를 통해 다운타임 없이 단계별 교체 지원
- **의존성·라이브러리 격리**
    - Node.js, Python, CUDA 드라이버 등 복잡한 의존성을 이미지별로 관리해 충돌 위험 제거
- **클라우드 간 통신 표준화**
    - VPC 피어링 또는 VPN 설정으로 AWS↔GCP 네트워크를 프라이빗 Docker 네트워크처럼 연결
- **GPU 모델 배포 단순화**
    - `nvidia/cuda` 베이스 이미지로 GPU 드라이버 요구사항을 컨테이너에 캡슐화, GCP VM 세팅 자동화

---

### 설계 과제

1. **Docker 도입 범위 결정**
    - **AWS**
        - **Frontend**: `node:16-alpine`
        - **Backend‑Core**: `python:3.9-slim`
        - **DB**: GCP Cloud SQL 대신 **AWS RDS(MySQL)** 완전 관리형(컨테이너 제외)
    - **GCP**
        - **Model Inference Service**: `nvidia/cuda:11.7-runtime` (GPU VM 전용)
    - **효과**: 이미지 공용화로 배포 오류 제로, 신규 VM 프로비저닝 시 1분 내 서비스 준비
2. **컨테이너 빌드 & 배포 전략**
    - **빌드 & 태깅**
        - GitHub Actions matrix로 `frontend`, `backend-core`, `model` 각 Dockerfile 빌드
        - 태그: `service:<git-sha>`, `model:<model-version>-<git-sha>`
        - Registry: **GitHub Container Registry**(cross‑cloud pull 용이)
    - **런타임**
        - **AWS EC2** (t3.small ×2): Front/Back 컨테이너, `-restart=always`
        - **GCP Compute Engine GPU VM** (T4 ×1): 모델 컨테이너 `-gpus all`
        - **네트워크**: AWS VPC ↔ GCP VPC 피어링 후 컨테이너 간 프라이빗 통신
    - **개발 vs 운영**
        - 로컬: `docker-compose.dev.yml` (3개 서비스 + RDS proxy)
        - 운영: `deploy-multi-cloud.sh` 스크립트로 AWS/GCP 동시 배포 & 헬스 체크
3. **시스템 구성도 & 기술 명세**
```mermaid
flowchart LR
  subgraph AWS_Cloud
    RDS["RDS MySQL"]:::db
    FR["Frontend<br/>Node.js"]:::fe
    BC["Backend‑Core<br/>Python 3.9"]:::be
  end
  subgraph GCP_Cloud
    MI["Model Inference<br/>FastAPI + GPU"]:::mi
  end
  RDS --> BC
  FR --> BC
  BC --> MI
  FR --> MI

  classDef db fill:#ffe0b2,stroke:#e65100,stroke-width:3px,color:#000;
  classDef fe fill:#bbdefb,stroke:#0d47a1,stroke-width:3px,color:#000;
  classDef be fill:#c8e6c9,stroke:#1b5e20,stroke-width:3px,color:#000;
  classDef mi fill:#f8bbd0,stroke:#880e4f,stroke-width:3px,color:#000;
```

서비스 컴포넌트 | 베이스 이미지 | 호스트 | 자원 할당 | 포트 | 시크릿·환경변수
-- | -- | -- | -- | -- | --
Frontend | node:16-alpine | AWS EC2 ×2 | 1 vCPU / 2 GiB | 80 | REACT_APP_API_URL (GitHub Secrets)
Backend‑Core | python:3.9-slim | AWS EC2 ×2 | 2 vCPU / 4 GiB | 8000 | DB_HOST, DB_USER, DB_PASS (GitHub Secrets)
Model Inference | nvidia/cuda:11.7-runtime | GCP GPU VM ×1 | 4 vCPU / 16 GiB + GPU(T4) | 8001 | MODEL_PATH, INFER_CONFIG (GCP Secret Manager)



요소 | 옵션 | 커뮤니티 서비스 관점 | 비용 관점 | 최종 선택
-- | -- | -- | -- | --
DB 운영 | AWS RDS(MySQL) | 관리형 HA·백업·모니터링으로 다운타임 최소화 | 소형 인스턴스 20–30 USD/月, Reserved 할인 적용 가능 | ✔️ AWS RDS
  | Dockerized MySQL on AWS EC2 | 환경 일관성↑, 직접 튜닝·커스터마이징 가능 | HA·백업 직접 구현 필요, 단일 VM 장애 시 서비스 중단 위험 | -- 
이미지 레지스트리 | GitHub Container Registry (GHCR) | AWS/GCP 모두에서 pull 가능, GitHub Actions와 네이티브 연동 지원 | 무료(퍼블릭)·조직 요금제 내 경제적 부담 낮음 | ✔️ GHCR
  | AWS ECR / GCP Artifact Registry | 각 클라우드 네이티브 연동으로 보안·가용성 우수 | ECR 무료 티어 존재, Artifact Registry는 리전별 요금 발생 | -- 
시크릿 관리 | GitHub Secrets | CI/CD 워크플로우에서 cross‑cloud 시크릿 주입 간편 | GitHub 팀 요금제 내 무료 | ✔️ GitHub Secrets
  | AWS Secrets Manager / GCP Secret Manager | 클라우드별 시크릿 분산 관리, KMS 암호화 저장·버전 관리 지원 | 무료 티어(소량) 이용 가능, 과금 시에도 소액 | --
컨테이너 실행 환경 | AWS EC2 + Docker | Front/Back VM 레벨 헬스 체크·롤링 업데이트 간단 구현 | EC2 t3.small 2대 월 40–60 USD | ✔️ AWS EC2
  | GCP GPU VM + Docker | GPU 인스턴스에서 직접 Docker로 모델 추론 성능 확보 | GCP T4 VM 월 200–300 USD | ✔️ GCP GPU VM
  | GKE / GCP A2 / Cloud Run | 자동 스케일링·자동화 배포 지원 | 클러스터 운영 오버헤드·관리 비용 상승, Cloud Run은 GPU 미지원 |  --


<!-- notionvc: e2464c80-c1ad-49b0-9719-85045721c920 -->


<p>AWS에는 Frontend, Backend, RDS를 컨테이너로 배포해 운영 안정성과 비용 효율을 달성</p>
<p>GCP GPU VM에 자체 모델 추론 컨테이너를 배포해 성능과 환경 일관성을 확보</p>
<p>Registry·시크릿은 GitHub 내에서 통합 관리해 멀티클라우드 CI/CD를 단순화</p>
<p>이로써 커뮤니티 서비스의 가용성과 초기 비용 억제라는 두 마리 토끼를 모두 잡을 수 있습니다.</p>
<!-- notionvc: 7bb0bc2c-9945-478b-adc0-19e35f7bb7d2 -->