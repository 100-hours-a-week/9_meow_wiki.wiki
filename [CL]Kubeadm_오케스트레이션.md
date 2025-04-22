# 5단계: Kubeadm 오케스트레이션

---

## 필요성 (Why)

### 왜 Kubeadm인가?
- **유연한 제어**  
  - 클러스터 구성(네트워크, 스토리지, 인증 등)을 세밀하게 커스터마이징 가능  
  - 클라우드 벤더 종속을 최소화하면서 온프레/프라이빗 클라우드 모두 지원  
- **표준 준수**  
  - CNCF 인증 Kubernetes 배포판과 동일한 API 및 동작 보장  
  - Helm, Prometheus, Argo CD 등 에코시스템과 호환  
- **팀 역량 활용**  
  - 운영팀이 Kubernetes 내부 구조와 관리 절차에 익숙할 때 최적  
  - 자동화보다 수동 제어가 필요한 정책·보안 요건 충족 가능  

| 비교 항목 | AWS ELB + Auto Scaling | Minikube | Kubeadm ✅ |
|---|---|---|---|
| 목적 & 운영 환경 | 퍼블릭 클라우드(EC2) 인스턴스 자동 증감 | 로컬 개발·테스트용 단일 노드 쿠버네티스 | 온프레/프라이빗·퍼블릭 클라우드용 멀티 노드|
| 스케일링 단위 | EC2 인스턴스 단위 | 단일 VM/노드 | Pod(컨테이너) 단위|
| 고가용성(HA) | 인스턴스 장애 시 신규 인스턴스 시작 | 지원하지 않음 | 마스터 HA(3개 이상), 워커 장애 시 자동 복구|
| 무중단 배포 | 별도 스크립트·CI 필요 | 지원하지 않음 | Deployment 리소스로 Rolling Update·롤백 지원|
| 셀프 힐링 | 인스턴스 단위 재기동 | 지원하지 않음 | Liveness/Readiness Probe로 Pod 자동 재생성|
| 환경 일관성 & 코드화 | AMI·UserData 스크립트 관리 복잡 | 단일 노드/로컬만 | YAML/Helm 차트로 “GitOps” 선언적 관리|
| 네트워크 정책 & 보안 | 보안 그룹·NACL 수준 | 없음 | CNI 네트워크 정책, RBAC, PodSecurityPolicy|
| 생태계 연계 | CloudWatch, ELB, SNS 등 AWS 서비스 | 제한적 | Helm, Argo CD, Prometheus, Istio 등 CNCF 에코시스템|
| 프로덕션 적합성 | 인프라 자동화에 최적 | 개발·테스트 전용 | 대규모 프로덕션 클러스터 운영 가능|

---

## 설계 과제

1. **Kubeadm 도입 필요성 평가**  
   - 현재 단일 노드 Docker 환경:  
     - 최대 동시 연결 1,000TPS 한계 → 2,000TPS 요구 예상  
     - 부하 분산ㆍ장애 복구 기능 미흡  
   - 멀티 노드 Kubernetes 도입 시 기대 효과:  
     - 수평 확장(Horizontal Scaling) → 트래픽 급증 시 Pod 자동 증설  
     - Rolling Update → 서비스 중단 없이 버전 교체  
     - Self‑Healing → 실패한 Pod 자동 재스케줄링  

2. **Kubeadm 클러스터 설계**  
   - **마스터 노드 수 (예시: 3개)**  
     - 이유: API Server HA 구현(odd number quorum), 스토어(etcd) 안정성 확보  
     - 장애 시에도 전체 클러스터 관리 기능 지속 유지  
   - **워커 노드 수 (예시: 2~4개)**  
     - 이유: 최소 2개로 노드 장애 허용(1대 다운돼도 서비스 유지)  
     - 최대 트래픽/리소스 요구량 고려해 4대로 확장 가능하도록 설계  
   - **네트워크 & CNI**  
     - Calico 선택 이유: BGP 기반 고성능 네트워킹, 정책(Policy) 엔진 강점  
     - Pod CIDR: 192.168.0.0/16 (대형 클러스터 확장 대비)  
   - **스케일링 정책**  
     - HPA + Metrics Server: CPU 70% 초과 시 자동 Replica 증가  
     - ReplicaSet(고정 수량) vs Deployment(버전 관리) 조합  
   - **배포 자동화**  
     - Helm Chart: 환경별 values 파일로 일관된 배포  
     - Argo CD: GitOps 워크플로우로 선언적 상태 관리  
   - **운영 정책**  
     - Pod Disruption Budget: 최소 1/3 이상 가용 유지  
     - 리소스 Requests/Limits: 과다 리소스 요청 방지  
     - Liveness/Readiness Probe: 서비스 상태 기반 트래픽 흐름 제어  

3. **구성도 및 기술 명세**  
   - **아키텍처 다이어그램**  
     - Master(3)──LoadBalancer──Worker(2~4)  
     - Pod 네트워크, Service Mesh(옵션) 포함  
   - **주요 매개변수**  
     | 항목                  | 값 / 예시                                     |
     |-----------------------|-----------------------------------------------|
     | `kubeadm init` 옵션   | `--control-plane-endpoint=lb.example.com:6443` <br> `--upload-certs` |
     | etcd 토폴로지         | External/Stacked Etcd (3개 Master와 co-located) |
     | CNI 플러그인          | Calico v3.25                                  |
     | Pod CIDR              | 192.168.0.0/16                                |
     | Service CIDR          | 10.96.0.0/12                                  |
     | 인증(RBAC)            | ClusterRoleBinding, ServiceAccount 기반 제어    |
   - **설정 파일 예시**  
     ```yaml
     # kubeadm-config.yaml
     apiVersion: kubeadm.k8s.io/v1beta3
     kind: ClusterConfiguration
     controlPlaneEndpoint: "lb.example.com:6443"
     network:
       podSubnet: "192.168.0.0/16"
       serviceSubnet: "10.96.0.0/12"
     etcd:
       local:
         serverCertSANs:
         - "lb.example.com"
         peerCertSANs:
         - "lb.example.com"
     ---
     apiVersion: kubeadm.k8s.io/v1beta3
     kind: InitConfiguration
     nodeRegistration:
       name: master-01
       criSocket: /var/run/dockershim.sock
     ```
   - **Deployment 예시**  
     ```yaml
     apiVersion: apps/v1
     kind: Deployment
     metadata:
       name: backend
     spec:
       replicas: 3
       selector:
         matchLabels: { app: backend }
       template:
         metadata:
           labels: { app: backend }
         spec:
           containers:
           - name: backend
             image: registry.example.com/backend:2.0
             resources:
               requests: { cpu: "200m", memory: "256Mi" }
               limits:   { cpu: "1",    memory: "1Gi"   }
             readinessProbe:
               httpGet: { path: /ready, port: 8080 }
               initialDelaySeconds: 10
               periodSeconds: 5
     ```

---

## 제출 항목

1. **Kubeadm 클러스터 아키텍처 다이어그램**  
2. **오케스트레이션 설계 설명**  
   - Kubeadm 선택 이유, 마스터/워커 노드 수 및 근거 포함  
3. **구체적인 설정 명세**  
4. **추가 자료 (선택)**  
   - 장애 페일오버, 롤링 업데이트 등 시나리오 예시  
