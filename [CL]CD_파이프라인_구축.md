
# Continuous Deployment 설계 문서

## 1. 개요

본 문서는 GitHub Actions 기반의 **자동 배포 파이프라인(CD)** 설계와 도입 배경, 구성 방식을 상세히 설명합니다.  
지속적인 실험과 반복 개선이 필수적인 **LLM 기반 기능**의 특성에 대응하기 위해, **신속하고 신뢰할 수 있는 배포 자동화 체계**를 구축하는 것이 핵심 목적입니다.

---

## 2. CD 도입 배경

### 2.1. LLM 기반 서비스의 구조적 특징

대규모 언어 모델(LLM)을 활용한 서비스는 기존의 소프트웨어와 달리, 다음과 같은 특성을 가집니다:

- **결과 품질이 모델 자체보다 프롬프트 설계와 튜닝에 의해 크게 좌우됨**
- **사용자 반응 기반의 빠른 반복 실험이 필요함**
- **정량적인 테스트보다 정성적인 검증이 더 중요함**

따라서 `프롬프트 수정 → 실 사용자 실험 → 개선 반복` 이라는 사이클이 **빠르게 반복**되어야 하며, 이를 뒷받침할 수 있는 **경량 자동 배포 환경**이 요구됩니다.

### 2.2. 수동 배포의 한계

과거에는 수동으로 EC2에 접속해 git pull 및 서비스 재시작 등의 방식으로 배포했을 때 발생 가능 한 문제점:

- 빌드 누락, 잘못된 브랜치 배포 등 **사소하지만 치명적인 실수 발생**
- 반복 업무에 따른 **생산성 저하** 및 **속도 지연**
- 사람마다 배포 방식이 달라 **결과 재현성 부족**

이러한 문제를 해결하기 위해 **GitHub Actions 기반의 자동 배포 파이프라인**을 도입하게 되었습니다.

---

## 3. GitHub Actions 기반 CD 구성 이유

### 3.1. GitHub 중심 협업 구조와의 통합성

- 모든 코드 변경은 GitHub에서 PR 기반으로 관리되며, Actions는 이 흐름에 자연스럽게 통합됩니다.
- 별도의 CI/CD 플랫폼 도입 없이 **GitHub 내부 기능만으로 구성 가능**하여 학습 비용이 낮고, 유지보수가 용이합니다.

### 3.2. 명확한 트리거와 자동 흐름

- 예: `main` 브랜치에 PR 병합 → 자동으로 CI/CD 수행
- PR 승인과 배포가 연결되어 있어 **변경 이력과 배포 내역이 일관성 있게 기록**됩니다.

### 3.3. 유지보수 최소화, 설정 간소화

- Jenkins, GitLab 등과 달리 **서버/러너 인프라 운영이 필요 없음**
- 단일 또는 소수의 `.yml` 파일로도 **프로덕션 수준의 자동 배포**를 실현 가능

---

## 4. CD 적용 범위 및 방식 결정

### 적용 환경
- **스테이징 환경**: CI 성공 시 자동 배포 (Continuous Deployment 방식)
- **운영 환경**: CI 성공 후 승인(Merge 또는 Tag 생성) 시 배포 (Continuous Delivery 방식)

### 배포 전략: Rolling Update

#### 선택 이유
- 단일 EC2 인스턴스를 기반으로 운영되고 있어 무중단 트래픽 전환 전략(Blue-Green, Canary)은 과도한 복잡성
- 서비스가 프론트엔드, 백엔드, AI API로 분리되어 있어 각각 독립적으로 Rolling 방식 적용 가능
- 간단하고 신속한 배포가 가능하며, 롤백도 용이함

#### 향후 확장 가능성
- Docker 기반으로 전환 후 Blue-Green 또는 Canary 방식으로 진화 가능
- 트래픽 라우팅 기능이 포함된 인프라 구축 시 무중단 배포로 확장 가능

---

## 5. 브랜치 전략

본 프로젝트는 **`git-flow` 브랜치 전략**을 채택하여 다음과 같이 관리됩니다:

| 브랜치 | 용도 |
|--------|------|
| **main** | 운영 환경에서 사용하는 안정된 버전. 태깅(Tag)을 통해 배포 버전 식별 |
| **release** | 운영 배포 직전 상태. QA 및 마무리 작업 수행 후 main으로 병합 |
| **dev** | 통합 개발 브랜치. feature 브랜치에서 개발 후 이곳으로 병합 |
| **feature/*** | 신규 기능 또는 개선 작업을 위한 개별 브랜치. dev에서 분기 |
| **hotfix/*** | 운영 중 긴급 수정 필요 시 사용. main에서 분기하여 수정 후 main과 dev에 병합 |

### 브랜치 흐름 예시

```text
feature → dev → release → main
                  ↑        ↓
                  QA     운영 배포 (tag)
```

### 병합 정책 및 보호 설정 제안

- `main` 및 `release`: **직접 커밋 금지**, **Pull Request 및 리뷰 필수**
- `feature/*`, `hotfix/*`: 자유롭게 작업 가능하나, dev 또는 main 병합 시 PR 필수
- GitHub Actions 배포 파이프라인은 다음과 같이 트리거됨:
  - `main` → 운영 배포
  - `release` → 릴리즈 QA 환경 배포 (선택적)
  - `dev` → 스테이징 배포

---

## 6. CD 파이프라인 구조

### 6.1. 전체 흐름

```text
[1] Pull Request 병합 (main 브랜치)
      ↓
[2] CI 단계 (Build & Test)
      ↓
[3] CD 단계
      - EC2 접속
      - 최신 코드 반영
      - 빌드 및 서비스 재시작
      ↓
[4] 배포 검증
      - 헬스 체크 및 테스트 트래픽
      ↓
[5] 롤백
```

```mermaid
flowchart LR
  subgraph GH["GitHub Actions"]
    GH1["CI 빌드 및 테스트 완료"]:::action
  end

  subgraph EC2["EC2: ~/scripts"]
    GH1 --> E1{"배포 대상 선택"}:::decision
    E1 -->|frontend| F1["deploy-frontend.sh<br/>(Rolling)"]:::frontend
    E1 -->|backend| B1["deploy-backend.sh<br/>(Rolling)"]:::backend
    E1 -->|ai| A1["deploy-ai.sh<br/>(PM2 Reload)"]:::ai
  end

  subgraph VerifyRollback["배포 검증 & 롤백"]
    F1 & B1 & A1 --> V1["10초 대기 후 헬스체크"]:::process
    V1 --> V2{"HTTP 200?"}:::decision
    V2 -->|Yes| S1["✅ 배포 성공"]:::success
    V2 -->|No| R1["🔄 자동 롤백 실행"]:::rollback
    R1 --> R2["❗️ 롤백 완료 알림"]:::alert
  end

  %% 노드 스타일 정의
  classDef action   fill:#E3F2FD,stroke:#90CAF9,stroke-width:2px,rx:5,ry:5;
  classDef decision fill:#FFF3E0,stroke:#FFB74D,stroke-width:2px,shape:diamond;
  classDef process  fill:#E8F5E9,stroke:#A5D6A7,stroke-width:2px,rx:5,ry:5;
  classDef frontend fill:#F3E5F5,stroke:#CE93D8,stroke-width:2px,rx:5,ry:5;
  classDef backend  fill:#E1F5FE,stroke:#81D4FA,stroke-width:2px,rx:5,ry:5;
  classDef ai       fill:#FFFDE7,stroke:#FFF176,stroke-width:2px,rx:5,ry:5;
  classDef success  fill:#C8E6C9,stroke:#38E3C,stroke-width:2px,rx:5,ry:5;
  classDef rollback fill:#FFEBEE,stroke:#E53935,stroke-width:2px,rx:5,ry:5;
  classDef alert    fill:#FFF8E1,stroke:#FDD835,stroke-width:2px,rx:5,ry:5;

  %% 결정 노드 모양 설정
  style E1 shape:diamond
  style V2 shape:diamond

```


`.github/workflows/cd.yml`
```yml
name: Deploy to EC2

on:
  push:
    branches:
      - main
  workflow_dispatch:
    inputs:
      target:
        description: '배포 대상 (frontend | backend | ai)'
        required: true
        default: 'frontend'
        type: choice
        options:
          - frontend
          - backend
          - ai

jobs:
  deploy:
    name: Deploy via SSH
    runs-on: ubuntu-latest

    steps:
      - name: Checkout this repo
        uses: actions/checkout@v3

      - name: Set up SSH agent
        uses: webfactory/ssh-agent@v0.8.0
        with:
          ssh-private-key: ${{ secrets.EC2_SSH_KEY }}

      - name: Deploy to EC2 via SSH
        run: |
          ssh -o StrictHostKeyChecking=no ubuntu@${{ secrets.EC2_HOST }} << EOF
            cd ~/scripts
            bash deploy.sh --target ${{ github.event.inputs.target || 'frontend' }}
          EOF
```

### 6.2. 배포 디스패처 스크립트 (`deploy.sh`)

```bash
#!/bin/bash

if [ "$1" != "--target" ] || [ -z "$2" ]; then
  echo "❌ 사용법: ./deploy.sh --target [frontend|backend|ai]"
  exit 1
fi

TARGET="$2"
SCRIPT_PATH="$(dirname "$0")/deploy-$TARGET.sh"

if [ ! -f "$SCRIPT_PATH" ]; then
  echo "❌ 배포 스크립트가 존재하지 않습니다: $SCRIPT_PATH"
  exit 1
fi

echo "🚀 [$TARGET] 배포 스크립트를 실행합니다..."
bash "$SCRIPT_PATH"
```

### 6.3. 프론트엔드 배포 스크립트 (`deploy-frontend.sh`)

```bash
#!/bin/bash

echo "👉 프론트엔드 Rolling 배포 시작"
FRONTEND_DIR="/home/ubuntu/apps/frontend"
FRONTEND_REPO="frontend git repo 주소" # 수정 필요
DEPLOY_PATH="/var/www"
NEW_BUILD_DIR="$DEPLOY_PATH/html-next"
CURRENT_LINK="$DEPLOY_PATH/html"

if [ ! -d "$FRONTEND_DIR/.git" ]; then
  git clone $FRONTEND_REPO $FRONTEND_DIR
fi

cd $FRONTEND_DIR
git reset --hard
git pull origin main
npm install
npm run build
npm run export

# 새로운 빌드 디렉토리 준비
sudo rm -rf "$NEW_BUILD_DIR"
sudo mkdir -p "$NEW_BUILD_DIR"
sudo cp -r out/* "$NEW_BUILD_DIR"

# 헬스체크: 예를 들어 index.html 존재 여부
if [ ! -f "$NEW_BUILD_DIR/index.html" ]; then
  echo "❌ 새 빌드 유효성 검사 실패"
  exit 1
fi

# 심볼릭 링크 스위칭 (무중단 적용)
sudo ln -sfn "$NEW_BUILD_DIR" "$CURRENT_LINK"
sudo systemctl reload nginx

echo "✅ 프론트엔드 Rolling 배포 완료"
```

### 6.4. 백엔드 배포 스크립트 (`deploy-backend.sh`)

```bash
#!/bin/bash

echo "👉 백엔드 Rolling 배포 시작"
BACKEND_DIR="/home/ubuntu/apps/backend"
BACKEND_REPO="backend git repo 주소" # 수정 필요
JAR_NAME="app.jar"
TEMP_PORT=9090
MAIN_PORT=8080

if [ ! -d "$BACKEND_DIR/.git" ]; then
  git clone $BACKEND_REPO $BACKEND_DIR
fi

cd $BACKEND_DIR
git reset --hard
git pull origin main
./gradlew build -x test

cp build/libs/*.jar $JAR_NAME

# 임시 포트에서 실행 (기존 서비스 영향 없음)
nohup java -jar $JAR_NAME --server.port=$TEMP_PORT > /home/ubuntu/logs/backend-temp.log 2>&1 &

echo "⏳ 헬스체크 중..."
sleep 10
HEALTH=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:$TEMP_PORT/actuator/health)

if [ "$HEALTH" != "200" ]; then
  echo "❌ 새 인스턴스 헬스체크 실패. 배포 중단."
  pkill -f "server.port=$TEMP_PORT"
  exit 1
fi

# 기존 프로세스 종료 및 새 포트로 실행
pkill -f "server.port=$MAIN_PORT"
nohup java -jar $JAR_NAME --server.port=$MAIN_PORT > /home/ubuntu/logs/backend.log 2>&1 &

# 임시 포트 종료
pkill -f "server.port=$TEMP_PORT"

echo "✅ 백엔드 Rolling 배포 완료"
```

### 6.5. AI 서버 배포 스크립트 (`deploy-ai.sh`)

```bash
#!/bin/bash

echo "👉 AI 서버 Rolling 배포 시작"
AI_DIR="/home/ubuntu/apps/ai-server"
AI_REPO="ai git repo 주소" # 수정 필요
APP_NAME="ai-server"
ENTRY="app.main:app"

if [ ! -d "$AI_DIR/.git" ]; then
  git clone $AI_REPO $AI_DIR
fi

cd $AI_DIR
git reset --hard
git pull origin main
pip install -r requirements.txt

# pm2 무중단 재시작
pm2 start uvicorn --name $APP_NAME --interpreter=python3 --   -m $ENTRY --host 0.0.0.0 --port 8000 --log-level info

pm2 reload $APP_NAME --update-env

echo "✅ AI 서버 Rolling 배포 완료"
```

---

## 7. 배포 검증 및 롤백 전략

### 7.1. 배포 검증

#### 스테이징 환경
- **CI 성공 시 자동 배포**
- `/health` 엔드포인트 및 테스트 API 호출로 간단한 검증
- 실패 시 로그 기록 및 수동 알림  
  *(향후 자동 알림 연동 예정)*

#### 운영 환경
- **승인 기반 수동 배포**
- 주요 API 응답 정상 여부, 서버 로그 확인
- 향후 **블루-그린** 또는 **카나리 배포** 방식 확장 예정

### 7.2. 롤백 전략

| 전략 | 스테이징 | 운영 |
|------|----------|------|
| **수동 롤백** | Git 커밋 기준 복구 | 이전 JAR/Docker 이미지 복구 |
| **자동 롤백** | N/A | 빅뱅 배포 스크립트 내에서 헬스 체크 실패 시 자동 복원 |
| **버전 기준** | 커밋 SHA | 버전 태그 (ex. `v1.2.3`) |

---

## 8. 향후 계획

- **자동 롤백 범위 확장**
  - 현재는 운영 환경의 빅뱅 배포 스크립트에 한정되어 있음
  - 향후 서비스 단위 CD 파이프라인에도 동일한 자동 복구 메커니즘을 적용
- **Slack/Discord 등과의 알림 연동**
- **스테이징 환경에 대한 자동화 테스트 기반 롤백 정책 수립**

