## 1. 배포 방식 정의

현재 프로젝트는 **BigBang 배포 방식**을 사용합니다.

이는 모든 애플리케이션 컴포넌트를 한 번에 배포하는 방식으로, 프론트엔드(React), 백엔드(Spring Boot), AI 서버(FastAPI)가 동시에 하나의 EC2 인스턴스 내에서 구동됩니다.

각 컴포넌트는 GitHub에서 `git pull`로 가져와 실행됩니다.


## 2. BigBang 배포 사용 이유와 한계

### 사용 이유

**1. 일관된 사용자 경험 유지**

- 프론트엔드, 백엔드, AI API는 모두 긴밀하게 연결되어 있어, 하나라도 버전이 다르면 UI와 기능 동작에 불일치가 발생할 수 있습니다.
- BigBang 방식으로 동시에 배포함으로써, **사용자는 항상 동기화된 기능을 경험**할 수 있습니다.

**2. 빠른 기능 업데이트 전달**

- 초기에는 사용자의 피드백을 빠르게 반영해야 합니다.
- 여러 서비스를 나눠 배포하는 것보다, 한 번에 배포함으로써 **배포 시간과 전달 속도를 최소화**할 수 있습니다.

**3. 복잡한 인프라 관리 불필요**

- 단일 EC2 인스턴스 안에서 모든 서비스가 돌아가므로, 다중 인프라 관리 및 모니터링에 드는 운영 부담이 줄어듭니다.
- 이후 확장을 위해 초기 비용을 줄여야 하는 본 팀에 적합한 구조입니다.

### 한계점

**1. 전체 서비스 중단 리스크**

- 하나의 모듈에서 오류가 발생해도 전체 서비스가 중단될 수 있습니다.
- 예시: AI 모델 서버(FastAPI)에서 부하가 발생하면 프론트엔드까지 영향 → **모든 사용자 접속 불가**
- **정량적 추정**: 배포 시간 평균 5-10분 → 주 2회 배포 기준, 월간 약 40-80분 다운타임 발생 가능

**2. 운영 안정성 저하**

- 배포 중 오류 발생 시, 빠르게 롤백이 어렵고 **전체 시스템의 중단 범위가 커짐**

**3. 반복 테스트 비용 증가**

- 전체를 한 번에 배포하므로, 사소한 기능 수정에도 전체 통합 테스트가 요구됨

**4. 장애 원인 분석 난이도 상승**

- 모든 컴포넌트를 동시에 변경하기 때문에, 특정 기능 오류 발생 시 원인 파악이 어려움
- 예: 로그인 오류 → FE 상태관리? BE 인증 API? DB 연결 문제? → **트러블슈팅 속도 저하**


## 배포 프로세스 설계

### 사용 도구

- GitHub: FE, BE, AI 코드 저장소

    ```
    FTP를 이용한 배포도 가능하지만 커뮤니티 서비스 특성 상 다운 타임을 최소화 하는 것이 중요합니다.
    따라서 에러 발생 시 빠른 롤백이 가능하도록 깃허브를 사용합니다. 또한 지속적인 기능 추가, 개선을 위해 버전 관리가 필요하므로 깃허브를 선택했습니다.
    
    AI의 경우 여러 개발자가 함께 개발해야 하므로 SVN같은 중앙관리 시스템보다 분산관리 시스템인 git이 적합합니다.
    ```

- EC2: 단일 인스턴스 서버 (`t3.large`)
    
    ```
    리소스 사양 선택 이유
    
    본 서비스는 프론트엔드(React), 백엔드(Spring Boot), AI 서버(FastAPI) 등 주요 구성 요소가 모두 단일 EC2 인스턴스 내에서 구동되는 구조를 갖고 있습니다. 
    각 컴포넌트는 개별적으로도 일정 수준 이상의 CPU 및 메모리 자원을 요구합니다.
    
    이를 고려하여, 다음과 같은 기준에 따라 인스턴스 사양을 결정하였습니다.
    - vCPU 2개, RAM 8GB 수준의 안정적인 컴퓨팅 리소스를 제공
    - 3개 이상의 서버 애플리케이션을 동시에 실행해도 리소스 부족 없이 처리 가능
    - 추론 서버(AI API)의 메모리 사용량과, Spring Boot의 JVM 실행 환경 등을 감안할 때, 중간급 이상의 인스턴스가 필요
    - 과도한 스펙 대비 비용은 줄이되, 서비스 안정성을 우선하여 t3.large를 선택
    
    또한, t3 계열은 버스트 성능 기반의 인스턴스로, 기본 사용량을 넘는 트래픽 처리에도 유연하게 대응할 수 있다는 장점이 있습니다.
    ```
    
- nginx: 리버스 프록시, React 라우팅

    ```
    리버스 프록시는 백엔드 서버, 데이터 베이스를 운영하는 상황에서 보안상 매우 권장되는 기술으로, 빅뱅 배포에 도입하였습니다.

    1. 도메인 관리 및 라우팅: 하나의 도메인으로 여러 백엔드 서비스(React, Spring Boot, FastAPI 등)를 구분해 요청을 분배할 수 있으므로, 복잡한 도메인 관리와 URL 라우팅을 효과적으로 수행할 수 있습니다.
    2. 보안 강화: SSL 종료(HTTPS 인증서 관리)와 같은 보안 기능을 중앙에서 처리할 수 있어, 각 백엔드 서버가 개별적으로 보안 설정을 관리할 필요가 줄어듭니다.
    3. 부하 분산 및 안정성: 트래픽이 많은 경우 여러 서버로 부하를 분산시키거나, 장애 발생 시 트래픽을 즉시 다른 서버로 우회할 수 있어 서비스 안정성을 높일 수 있습니다.
    4. 캐싱 및 압축: 정적 리소스의 캐싱, 응답 압축 등을 리버스 프록시에서 처리하여 백엔드 서버의 부담을 줄일 수 있습니다.
    ```
- uvicorn: FastAPI 실행 서버
- MySQL: 데이터베이스
- S3 bucket: 사진 등 정적 파일 저장.

### 배포 개요

| 항목 | 내용 |
| --- | --- |
| 배포 주기 | 수동 배포 (주 1~2회 또는 주요 기능 릴리스 시점) |
| 담당자 역할 | - A: 배포 운영 및 서버 상태 확인<br>- B: 테스트 및 배포 후 Smoke Test 수행 |
| 배포 시점 | 업무일 기준 오전 9시 또는 오후 6시 (출근 및 퇴근 시간) |

### 절차 및 담당자 역할 분담

1. **배포 사전 준비 (A)**
    - GitHub FE, BE, AI 레포지토리 브랜치 상태 확인 (`main`, `dev`)
    - 변경 이력 정리 및 커밋 메시지 확인
    - EC2 인스턴스 상태 점검 (CPU, 메모리, 디스크)
    - 인프라 구축 및 도메인/SSL 설정
    - 환경 변수 및 설정 파일 구성
2. **코드 반영 및 재시작 (A)**
    - EC2에 SSH 접속
    - `git pull` 명령을 통해 최신 코드 반영
    - 프론트엔드, 백엔드, AI 서버 각각 재시작
    - nginx 설정 리로드 (필요 시)
    - 데이터베이스 초기화
3. **배포 후 점검 및 테스트 (B)**
    - 프론트엔드 UI 확인 (홈, 로그인, 주요 기능 흐름)
    - API 응답 테스트 (CRUD, 인증/인가)
    - AI API 요청 응답 확인 (예측/분류 기능 등)
    - 예상 시나리오 기반 Smoke Test 수행
4. **배포 완료 및 디스코드 공지 (A)**
    - 배포 완료 보고 (버전, 커밋, 점검 결과 포함)
    - 이슈 발생 시 롤백 계획 안내

### 체크리스트

| 항목 | 담당자 | 확인여부 |
|------|--------|----------|
| GitHub FE/BE/AI 브랜치 상태 확인 | A | ⭕️ / ❌ |
| EC2 인스턴스 SSH 접속 확인 | A | ⭕️ / ❌ |
| S3 연결 확인 | A | ⭕️ / ❌ |
| `git pull`로 소스 최신화 | A | ⭕️ / ❌ |
| 서비스 재시작 (Next.js, Spring Boot, FastAPI) | A | ⭕️ / ❌ |
| DB 연결 확인 | A | ⭕️ / ❌ |
| nginx 라우팅 정상 여부 테스트 | B | ⭕️ / ❌ |
| Smoke Test: 메인 페이지 및 API 응답 확인 | B | ⭕️ / ❌ |
| 배포 결과 보고 및 이슈 공유 | A | ⭕️ / ❌ |


### 다운타임 계획

- 예상 시간: 약 5~10분
- 사전 안내: 배포 하루 전 사용자 팝업 또는 공지 배너
- 롤백 전략: 배포 전 프론트엔드 정적 파일, 백엔드 JAR 파일, AI 서버 코드(`server.py`)를 `~/rollback` 경로에 자동 백업하고,  
  헬스체크 실패 시 이를 이용해 **자동 롤백** 처리 (`deploy.sh` 내부에서 실행)

### `deploy.sh`

루트에 통합 스크립트를 두고, 수동으로 실행 (`~/meow/deploy.sh`)
```
<ec2 인스턴스 SSH 접속>
cd ~/meow
./deploy.sh
```

```
#!/bin/bash

set -e

echo "📁 설정 파일 존재 여부 확인"
[ -f ~/meow/9_meow_be/src/main/resources/application.yml ] && echo "✔ backend 설정 OK"
[ -f ~/meow/9_meow_ai/.env ] && echo "✔ AI 서버 설정 OK"


echo "📦 백업 경로 설정"

TIMESTAMP=$(date +%Y%m%d_%H%M%S)
BACKUP_ROOT=~/backup/$TIMESTAMP
mkdir -p "$BACKUP_ROOT"

# main 브랜치 pull
# echo "📥 Git Pull 실행"
# cd ~/9_meow_fe && git pull origin main
# cd ~/9_meow_be && git pull origin main
# cd ~/9_meow_ai && git pull origin main

# 기존 디렉터리 삭제 후 다시 클론
cd ~/meow/
rm -rf ~/meow/9_meow_fe
rm -rf ~/meow/9_meow_be
rm -rf ~/meow/9_meow_ai
git clone https://github.com/100-hours-a-week/9_meow_fe.git
git clone https://github.com/100-hours-a-week/9_meow_be.git
git clone https://github.com/100-hours-a-week/9_meow_ai.git

# release 브랜치 체크아웃 후 pull
echo "📥 Git Pull 실행"
cd ~/meow/9_meow_fe \
  && git fetch origin \
  && git checkout release \
  && git pull origin release

cd ~/meow/9_meow_be \
  && git fetch origin \
  && git checkout release \
  && git pull origin release

cd ~/meow/9_meow_ai \
  && git fetch origin \
  && git checkout release \
  && git pull origin release

echo "🗃 기존 파일 백업 시작 → $BACKUP_ROOT"

# 1) 프론트엔드 백업 (html 파일이 있을 때만)
sudo mkdir -p "$BACKUP_ROOT/9_meow_fe"
if [ -d /var/www/html ] && [ "$(ls -A /var/www/html)" ]; then
  sudo cp -a /var/www/html/. "$BACKUP_ROOT/9_meow_fe/"
else
  echo "⚠️ /var/www/html 이 비어있거나 없어서 프론트엔드 백업을 건너뜁니다."
fi

# 2) 백엔드 JAR 백업 (app.jar 있을 때만)
sudo mkdir -p "$BACKUP_ROOT/9_meow_be"
if [ -f ~/app/app.jar ]; then
  cp ~/app/app.jar "$BACKUP_ROOT/9_meow_be/app.jar"
else
  echo "⚠️ ~/app/app.jar 이 없어 백엔드 JAR 백업을 건너뜁니다."
fi

# 3) FastAPI 전체 백업 (ai 디렉터리 있을 때만)
sudo mkdir -p "$BACKUP_ROOT/9_meow_ai"
if [ -d ~/app/ai ]; then
  sudo cp -a ~/app/ai/. "$BACKUP_ROOT/9_meow_ai/"
else
  echo "⚠️ ~/app/ai 디렉터리가 없어 FastAPI 백업을 건너뜁니다."
fi

echo "📦 React 프론트엔드 빌드 및 배포"
cd ~/meow/9_meow_fe
npm install
npm run build
sudo rsync -a --delete build/ /var/www/html/

echo "⚙️ Spring Boot 빌드 및 재시작"
cd ~/meow/9_meow_be
chmod +x gradlew
./gradlew clean build
pkill -f 'java -jar' || true
cp build/libs/meow-be-*.jar ~/app/app.jar #.jar 파일 이름 형식 확인 필요
nohup java -jar ~/app/app.jar > ~/logs/backend.log 2>&1 &

echo "⚙️ FastAPI (uvicorn) 재시작"
cd ~/meow/9_meow_ai
if [ ! -d ~/app/ai/venv ]; then
  python3 -m venv ~/app/ai/venv
fi
source ~/app/ai/venv/bin/activate
sudo rsync -a --delete . ~/app/ai/
pip install --upgrade pip
pip install --no-cache-dir -r ~/app/ai/requirements.txt
pkill -f 'uvicorn' || true
cd ~/app/ai
nohup ~/app/ai/venv/bin/uvicorn main:app --host 0.0.0.0 --port 8000 \
  --reload >> ~/logs/ai.log 2>&1 &

echo "🔁 Nginx 리로드"
sudo nginx -t && sudo systemctl reload nginx

echo "⏳ 10초 대기 후 헬스체크 시작..."
sleep 10

HEALTH=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:8080/healthcheck)

if [ "$HEALTH" != "200" ]; then
  echo "❌ 헬스체크 실패! 롤백 시작"

  echo "🔁 백엔드 롤백"
  if [ -f "$BACKUP_ROOT/9_meow_be/app.jar" ]; then
    pkill -f 'java -jar'
    cp "$BACKUP_ROOT/9_meow_be/app.jar" ~/app/app.jar
    nohup java -jar ~/app/app.jar > ~/logs/app_rollback.log 2>&1 &
  else
    echo "⚠️ 백엔드 백업이 없어 롤백 JAR 복원을 건너뜁니다."
  fi

  echo "🔁 프론트엔드 롤백"
  if [ -d "$BACKUP_ROOT/9_meow_fe" ] && [ "$(ls -A "$BACKUP_ROOT/9_meow_fe")" ]; then
    sudo rm -rf /var/www/html/*
    sudo cp -a "$BACKUP_ROOT/9_meow_fe/." /var/www/html/
  else
    echo "⚠️ 프론트엔드 백업이 없어 롤백을 건너뜁니다."
  fi

  echo "🔁 FastAPI 롤백"
  if [ -d "$BACKUP_ROOT/9_meow_ai" ]; then
    pkill -f 'uvicorn'
    sudo rm -rf ~/app/ai
    cp -a "$BACKUP_ROOT/9_meow_ai/." ~/app/ai/
    source ~/app/ai/venv/bin/activate
    nohup ~/app/ai/venv/bin/uvicorn main:app --host 0.0.0.0 --port 8000 > ~/logs/ai_rollback.log 2>&1 &
  else
    echo "⚠️ FastAPI 백업이 없어 롤백을 건너뜁니다."
  fi

  echo "🚨 롤백 완료"
  exit 1
else
  echo "✅ 배포 성공"
fi

```

## 3. 구성도 및 명세

### 다이어그램
![temp drawio](https://github.com/user-attachments/assets/365a62b3-e937-4107-abf9-1d71dc29bda4)


### 리소스 상세 명세

| 항목 | 내용 |
| --- | --- |
| EC2 | t3.large (vCPU 2, RAM 8GB) / 약 $39 월 (10시간 × 주 5일 기준) |
| VPC | 퍼블릭 서브넷 사용, 보안그룹으로 포트 제한 관리 |
| React | GitHub FE repo → git pull → nginx 통해 라우팅 |
| Spring Boot | GitHub BE repo → git pull → 내부 API 서버 |
| FastAPI | GitHub AI repo → git pull → uvicorn으로 실행 |
| nginx | 80, 443 포트 수신 후 React 트래픽 라우팅 |
| gunicorn | FastAPI 비동기 처리용 WSGI 서버 |
| MySQL | 내부 데이터베이스로 사용자/로그/세션 저장 |
| S3 bucket | 사진 등 정적 파일 저장 |

```
EC2 인스턴스 운영 조건

- 인스턴스 타입: t3.large (vCPU 4, RAM 16GB)
- 운영 스케줄: 하루 10시간, 주 5일
- 월간 시간: 10시간 × 5일 × 4.33주 ≈ 216.5시간
- 요금: $0.1792 × 216.5시간 ≈ $38.78
```

### 데이터베이스(VPC 구성) 설계와 보안 고려사항

MySQL 데이터베이스 역시 EC2 인스턴스 내에서 실행되며, 해당 인스턴스는 퍼블릭 서브넷에 위치합니다. 이는 보안 상 바람직하지 못한 구조이지만, 다음과 같은 운영 현실을 고려하여 설계하였습니다.

### 불가피한 이유

1. **단일 인스턴스 구조의 제약**
    - 현재 프론트엔드, 백엔드, AI 서버, 데이터베이스 모두 동일한 EC2 인스턴스에서 구동됩니다.
    - 이를 분리하려면 프라이빗 서브넷 구성 및 NAT Gateway 구성이 필요하나, 초기 인프라 규모 및 비용 측면에서 부담이 큽니다.
2. **운영 간소화 및 SSH 접근 필요**
    - 모든 구성 요소를 한 인스턴스에 통합함으로써 SSH를 통한 직접 제어 및 장애 대응이 용이합니다.
    - 데이터베이스 접근도 동일 인스턴스 내에서 이루어지므로, 외부 접속 허용 범위를 제한할 수 있습니다.
3. **보안 대책 적용을 전제로 한 구성**
    - DB 포트(예: 3306)는 외부에 개방하지 않으며, 보안 그룹 및 UFW 등으로 엄격히 제한합니다.

### 향후 개선 계획

서비스가 성장하고 트래픽 및 데이터 중요도가 높아질 경우, 다음과 같은 구조 개선을 고려할 예정입니다:

- 별도 EC2 기반 DB 서버를 프라이빗 서브넷으로 분리
- Web 트래픽만 퍼블릭 서브넷에서 처리하고, 내부 연동은 프라이빗 경로로 구성
- VPC Peering 또는 Transit Gateway 등을 활용한 네트워크 분리 구조 도입

결론적으로, 현재 구성은 보안, 비용, 운영 효율 간의 균형을 고려하여 설정된 임시적인 조치이며, 보안 정책을 엄격히 적용하는 전제를 통해 리스크를 관리하고 있습니다.
