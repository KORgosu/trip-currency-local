# Active-Active 하이브리드 클라우드 통합 구축 가이드

현재 운영 중인 로컬 쿠버네티스 클러스터에 AWS EKS를 추가하여 Route 53 기반 Active-Active 하이브리드 클라우드 환경을 구축하는 완전한 가이드입니다.

---

## 📋 목차

1. [현재 상태 확인](#1-현재-상태-확인)
2. [아키텍처 개요](#2-아키텍처-개요)
3. [사전 준비 및 계획](#3-사전-준비-및-계획)
4. [Phase 1: 로컬 클러스터 외부 접근 설정](#4-phase-1-로컬-클러스터-외부-접근-설정)
5. [Phase 2: EKS 클러스터 구축](#5-phase-2-eks-클러스터-구축)
6. [Phase 3: Route 53 멀티 클러스터 설정](#6-phase-3-route-53-멀티-클러스터-설정)
7. [Phase 4: 데이터베이스 복제 구성](#7-phase-4-데이터베이스-복제-구성)
8. [Phase 5: GitOps 통합 배포](#8-phase-5-gitops-통합-배포)
9. [Phase 6: 모니터링 및 관찰성](#9-phase-6-모니터링-및-관찰성)
10. [Phase 7: 점진적 트래픽 전환](#10-phase-7-점진적-트래픽-전환)
11. [운영 및 장애 조치](#11-운영-및-장애-조치)
12. [트러블슈팅](#12-트러블슈팅)

---

## 1. 현재 상태 확인

### 1-1. 로컬 환경 점검

```powershell
# 현재 작업 디렉토리 확인
cd C:\mini_project\trip-service-local
pwd

# Kubernetes 클러스터 확인
kubectl cluster-info
kubectl get nodes

# 네임스페이스 확인
kubectl get namespaces

# 현재 실행 중인 서비스 확인
kubectl get all -n trip-service-dev
# 또는
kubectl get all -n default

# 서비스 목록 확인 (어떤 서비스들이 실행 중인지)
kubectl get services -A

# 파드 상태 확인
kubectl get pods -A
```

**체크리스트:**
- [ ] 로컬 쿠버네티스 클러스터 정상 작동
- [ ] Frontend, Currency, History, Ranking 서비스 Running
- [ ] MySQL, MongoDB, Redis, Kafka 정상 작동
- [ ] 서비스 간 통신 정상

### 1-2. Jenkins 파이프라인 확인

```powershell
# ECR 레포지토리 확인
aws ecr describe-repositories --region ap-northeast-2 --query 'repositories[*].repositoryName'

# ECR 이미지 태그 확인
aws ecr list-images --repository-name service-frontend --region ap-northeast-2 --query 'imageIds[*].imageTag'

# Docker Hub 이미지 확인 (로컬에서 사용 중인 이미지)
docker images | Select-String "trip-service"
```

**체크리스트:**
- [ ] Jenkins 파이프라인 정상 작동
- [ ] ECR에 최신 이미지 존재
- [ ] Docker Hub에 최신 이미지 존재
- [ ] 로컬 클러스터가 Docker Hub 이미지 사용 중

### 1-3. 네트워크 환경 확인

```powershell
# 공인 IP 확인 (로컬 환경)
curl ifconfig.me

# 포트 포워딩 상태 확인 (라우터 설정)
# - 웹 브라우저에서 라우터 관리 페이지 접속
# - 192.168.0.1 또는 192.168.1.1

# 로컬 클러스터 외부 접근 테스트
# (현재는 아마도 외부 접근 불가능할 것)
```

**체크리스트:**
- [ ] 공인 IP 확인 완료
- [ ] 라우터 관리 페이지 접근 가능
- [ ] 포트 포워딩 설정 가능 여부 확인

### 1-4. AWS 계정 및 자격증명

```powershell
# AWS 자격증명 확인
aws sts get-caller-identity

# 출력 예시:
# {
#     "UserId": "AIDAXXXXXXXXXXXXXXXXX",
#     "Account": "123456789012",
#     "Arn": "arn:aws:iam::123456789012:user/your-username"
# }

# Account ID 저장
$AWS_ACCOUNT_ID = aws sts get-caller-identity --query Account --output text
echo "AWS Account ID: $AWS_ACCOUNT_ID"

# 환경 변수 설정
$env:AWS_ACCOUNT_ID = $AWS_ACCOUNT_ID
$env:AWS_REGION = "ap-northeast-2"
```

### 1-5. 도메인 준비

```powershell
# Route 53 Hosted Zone 확인
aws route53 list-hosted-zones

# 도메인이 없다면 구매 또는 무료 도메인 사용
# 옵션 1: Route 53에서 도메인 구매 ($12/년)
# 옵션 2: Freenom (무료 도메인) - freenom.com
# 옵션 3: AWS 제공 도메인만 사용 (LoadBalancer URL)
```

**권장 도메인 구조:**
```
 2025teamproject.store
  ├── app.2025teamproject.store      (Active-Active 엔드포인트 - 50:50 분산)
  ├── local.2025teamproject.store    (로컬 클러스터 직접 접근)
  └── cloud.2025teamproject.store    (EKS 클러스터 직접 접근)
```

---

## 2. 아키텍처 개요

### 2-1. 현재 아키텍처 (As-Is)

```
┌─────────────────────────────────────┐
│         사용자                      │
└────────────┬────────────────────────┘
             │
             │ (로컬 접근만 가능)
             │
┌────────────▼────────────────────────┐
│   로컬 Kubernetes 클러스터          │
│   (Docker Desktop / Kind / Minikube)│
│                                     │
│  ┌─────────────────────────────┐   │
│  │ Frontend (Docker Hub)       │   │
│  │ Currency (Docker Hub)       │   │
│  │ History (Docker Hub)        │   │
│  │ Ranking (Docker Hub)        │   │
│  └─────────────────────────────┘   │
│                                     │
│  ┌─────────────────────────────┐   │
│  │ MySQL, MongoDB, Redis       │   │
│  │ Kafka                       │   │
│  └─────────────────────────────┘   │
└─────────────────────────────────────┘
```

### 2-2. 목표 아키텍처 (To-Be)

```
                    ┌─────────────────┐
                    │   Route 53      │
                    │  app.trip-      │
                    │  service.com    │
                    └────────┬────────┘
                             │
                ┌────────────┴────────────┐
                │   Health Check          │
                │   Weighted Routing      │
                │   (50% Local, 50% EKS)  │
                └────────────┬────────────┘
                             │
              ┌──────────────┴──────────────┐
              │                             │
      50% Traffic                   50% Traffic
              │                             │
┌─────────────▼─────────────┐  ┌───────────▼────────────┐
│  로컬 Kubernetes 클러스터  │  │  AWS EKS 클러스터      │
│  (On-Premise)             │  │  (ap-northeast-2)      │
│                           │  │                        │
│  MetalLB / Port Forward   │  │  AWS Load Balancer     │
│  ↓                        │  │  ↓                     │
│  Frontend ────┐           │  │  Frontend ────┐        │
│  Currency ────┤           │  │  Currency ────┤        │
│  History  ────┤(DockerHub)│  │  History  ────┤(ECR)   │
│  Ranking  ────┤           │  │  Ranking  ────┤        │
│  DataIngest───┘           │  │  DataIngest───┘        │
│                           │  │                        │
│  MySQL ────┐              │  │  MySQL ────┐           │
│  MongoDB ──┤ (Replication)│◄─┤  MongoDB ──┤           │
│  Redis ────┤     ◄────────┼──┤  Redis ────┤           │
│  Kafka ────┘              │  │  Kafka ────┘           │
└───────────────────────────┘  └────────────────────────┘
              │                             │
              └──────────┬──────────────────┘
                    Data Sync
         (VPN 또는 Public Endpoint)
```

### 2-3. 트래픽 흐름

```
사용자 요청
    ↓
Route 53 DNS 쿼리 (app.trip-service.com)
    ↓
가중치 라우팅 (Weighted Routing)
    ├─ 50% → 로컬 Public IP (예: 123.45.67.89)
    └─ 50% → EKS LoadBalancer (xxx.elb.amazonaws.com)
    ↓
Kubernetes Service → Pod
    ↓
API 응답
```

### 2-4. 데이터 동기화 흐름

```
로컬 MySQL                    EKS MySQL
    │                            │
    ├──── Master-Master ─────────┤
    │      Replication           │
    │                            │
    │  Write on Local            │
    ├─────────────────────────►  │
    │                            │
    │  Replicate to EKS          │
    │  Write on EKS              │
    │  ◄─────────────────────────┤
    │                            │
    │  Both Read/Write           │
```

---

## 3. 사전 준비 및 계획

### 3-1. 필요한 도구 설치 확인

```powershell
# 이미 설치되어 있는지 확인
kubectl version --client
aws --version
docker --version
helm version

# 추가 설치 필요
# eksctl
choco install eksctl -y

# kubectx (클러스터 전환 도구)
choco install kubectx -y

# k9s (Kubernetes 관리 UI, 선택사항)
choco install k9s -y

# ArgoCD CLI (선택사항, GitOps용)
choco install argocd-cli -y

# 설치 확인
eksctl version
kubectx --version
```

### 3-2. 비용 예측

**AWS EKS 비용 (월 예상):**
```
EKS 클러스터 제어 플레인: $73/월
EC2 노드 (t3.medium x 3):
  - 시간당: $0.0416 x 3 = $0.125
  - 월간: $0.125 x 24 x 30 = $90/월
EBS 볼륨 (gp3 100GB x 3): $30/월
LoadBalancer (NLB): $20/월
데이터 전송 (1TB): $90/월

총 예상 비용: $300~$350/월
```

**비용 절감 방법:**
- Spot Instances 사용 (최대 70% 절감)
- t3.small 노드 사용 (50% 절감)
- Auto Scaling으로 야간 노드 축소

### 3-3. 배포 일정 계획

```
Week 1: 준비 및 로컬 환경 설정
  Day 1-2: 현재 상태 점검 및 백업
  Day 3-4: 로컬 클러스터 외부 접근 설정
  Day 5: 테스트 및 검증

Week 2: EKS 클러스터 구축
  Day 1-2: EKS 클러스터 생성 및 설정
  Day 3-4: ECR 이미지 배포
  Day 5: EKS 서비스 검증

Week 3: 하이브리드 클라우드 통합
  Day 1-2: Route 53 설정 및 Health Check
  Day 3-4: 데이터베이스 복제 구성
  Day 5: 통합 테스트

Week 4: 운영 준비 및 전환
  Day 1-2: 모니터링 및 알람 설정
  Day 3: 점진적 트래픽 전환 (10% → 50%)
  Day 4: 장애 조치 테스트
  Day 5: 프로덕션 전환
```

### 3-4. 백업 및 롤백 계획

```powershell
# 현재 로컬 클러스터 백업
# 1. 네임스페이스 전체 백업
kubectl get all -n trip-service-dev -o yaml > backup-trip-service-dev.yaml

# 2. ConfigMap 및 Secret 백업
kubectl get configmap -n trip-service-dev -o yaml > backup-configmaps.yaml
kubectl get secret -n trip-service-dev -o yaml > backup-secrets.yaml

# 3. PersistentVolumeClaim 백업
kubectl get pvc -n trip-service-dev -o yaml > backup-pvcs.yaml

# 4. 데이터베이스 백업
# MySQL
kubectl exec -it mysql-0 -n trip-service-dev -- mysqldump -u root -p trip_service > backup-mysql.sql

# MongoDB
kubectl exec -it mongodb-0 -n trip-service-dev -- mongodump --out=/backup

# 5. Git 저장소 백업
cd C:\mini_project
git clone https://github.com/YOUR_REPO/trip-currency-local-gitops.git backup-gitops
```

---

## 4. Phase 1: 로컬 클러스터 외부 접근 설정

로컬 쿠버네티스 클러스터를 인터넷에서 접근할 수 있도록 설정합니다.

### 4-1. 현재 클러스터 유형 확인

```powershell
# 클러스터 유형 확인
kubectl cluster-info

# Docker Desktop Kubernetes
# 출력: Kubernetes control plane is running at https://kubernetes.docker.internal:6443

# Kind
# 출력: Kubernetes control plane is running at https://127.0.0.1:xxxxx

# Minikube
# 출력: Kubernetes control plane is running at https://192.168.xx.xx:8443

# 현재 사용 중인 클러스터 컨텍스트 확인
kubectl config current-context
```

### 4-2. 옵션 A: MetalLB 설치 (Kind/Minikube)

Kind 또는 Minikube를 사용하는 경우, MetalLB로 LoadBalancer 타입 서비스 지원:

```powershell
# MetalLB 설치
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.13.12/config/manifests/metallb-native.yaml

# MetalLB가 준비될 때까지 대기
kubectl wait --namespace metallb-system `
  --for=condition=ready pod `
  --selector=app=metallb `
  --timeout=90s

# IP 주소 풀 생성
kubectl apply -f - <<EOF
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: first-pool
  namespace: metallb-system
spec:
  addresses:
  - 192.168.1.240-192.168.1.250
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: example
  namespace: metallb-system
EOF

# 주의: addresses는 로컬 네트워크 대역에 맞게 수정
# ipconfig 명령어로 현재 IP 확인 후 같은 대역의 사용하지 않는 IP 범위 지정
```

### 4-3. 옵션 B: Docker Desktop Kubernetes

Docker Desktop을 사용하는 경우:

```powershell
# LoadBalancer 서비스 생성 시 자동으로 localhost에 바인딩됨
# Frontend 서비스 타입 변경
kubectl patch service service-frontend -n trip-service-dev -p '{
  "spec": {
    "type": "LoadBalancer"
  }
}'

# 외부 IP 확인
kubectl get service service-frontend -n trip-service-dev

# 출력 예시:
# NAME               TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
# service-frontend   LoadBalancer   10.96.123.45    localhost     80:30080/TCP   5m
```

### 4-4. 라우터 포트 포워딩 설정

로컬 클러스터를 인터넷에 노출하려면 라우터에서 포트 포워딩 설정 필요:

```
1. 라우터 관리 페이지 접속
   - 브라우저: http://192.168.0.1 또는 http://192.168.1.1
   - 로그인 (일반적으로 admin/admin 또는 제조사별 기본 비밀번호)

2. 포트 포워딩 설정 찾기
   - 메뉴: "포트 포워딩", "Port Forwarding", "NAT", "가상 서버" 등

3. 포트 포워딩 규칙 추가
   ┌─────────────────────────────────────────────┐
   │ 서비스 이름: trip-service-http              │
   │ 외부 포트: 80                               │
   │ 내부 IP: 192.168.1.100 (PC IP)             │
   │ 내부 포트: 30080 (NodePort)                 │
   │ 프로토콜: TCP                               │
   └─────────────────────────────────────────────┘

   ┌─────────────────────────────────────────────┐
   │ 서비스 이름: trip-service-https             │
   │ 외부 포트: 443                              │
   │ 내부 IP: 192.168.1.100                     │
   │ 내부 포트: 30443                            │
   │ 프로토콜: TCP                               │
   └─────────────────────────────────────────────┘

4. 설정 저장 및 라우터 재시작
```

**PC IP 확인:**
```powershell
ipconfig

# 이더넷 어댑터 또는 Wi-Fi 어댑터의 IPv4 주소 확인
# 예: 192.168.1.100
```

**NodePort 확인:**
```powershell
kubectl get service service-frontend -n trip-service-dev

# PORT(S) 컬럼에서 30080 같은 NodePort 확인
# 80:30080/TCP ← 30080이 NodePort
```

### 4-5. 공인 IP 확인 및 접근 테스트

```powershell
# 공인 IP 확인
$PUBLIC_IP = curl ifconfig.me
echo "공인 IP: $PUBLIC_IP"

# 환경 변수로 저장
$env:LOCAL_PUBLIC_IP = $PUBLIC_IP

# 외부에서 접근 테스트 (모바일 데이터 사용)
# 모바일 핫스팟으로 노트북 연결 후 테스트
curl http://$PUBLIC_IP

# 또는 외부 서비스 이용
curl "http://check-host.net/check-http?host=http://${PUBLIC_IP}"
```

### 4-6. Nginx Ingress Controller 설치 (선택사항, 권장)

여러 서비스를 하나의 IP로 라우팅하려면 Ingress 사용:

```powershell
# Nginx Ingress Controller 설치
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.9.4/deploy/static/provider/cloud/deploy.yaml

# 설치 확인
kubectl get pods -n ingress-nginx
kubectl get service -n ingress-nginx

# Ingress 리소스 생성
kubectl apply -f - <<EOF
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: trip-service-ingress
  namespace: trip-service-dev
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - host: local.trip-service.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: service-frontend
            port:
              number: 80
      - path: /api/v1/currencies
        pathType: Prefix
        backend:
          service:
            name: service-currency
            port:
              number: 8000
      - path: /api/v1/history
        pathType: Prefix
        backend:
          service:
            name: service-history
            port:
              number: 8000
      - path: /api/v1/rankings
        pathType: Prefix
        backend:
          service:
            name: service-ranking
            port:
              number: 8000
EOF

# Ingress 확인
kubectl get ingress -n trip-service-dev
kubectl describe ingress trip-service-ingress -n trip-service-dev
```

### 4-7. Health Check 엔드포인트 확인

```powershell
# Frontend 서비스에 /health 엔드포인트가 있는지 확인
kubectl exec -it $(kubectl get pod -n trip-service-dev -l app=service-frontend -o jsonpath='{.items[0].metadata.name}') -n trip-service-dev -- curl localhost:80/health

# 없다면 추가 필요 (Frontend 애플리케이션 코드 수정)
# 또는 기본 경로(/)를 Health Check로 사용
```

---

## 5. Phase 2: EKS 클러스터 구축

### 5-1. EKS 클러스터 생성

```powershell
# Account ID 확인
$AWS_ACCOUNT_ID = aws sts get-caller-identity --query Account --output text
echo "AWS Account ID: $AWS_ACCOUNT_ID"

# EKS 클러스터 생성 (15-20분 소요)
eksctl create cluster `
  --name trip-service-cluster `
  --region ap-northeast-2 `
  --version 1.32 `
  --nodegroup-name trip-service-nodes `
  --node-type t3.medium `
  --nodes 3 `
  --nodes-min 2 `
  --nodes-max 5 `
  --managed

# 생성 완료 후 kubeconfig 업데이트
aws eks update-kubeconfig `
  --region ap-northeast-2 `
  --name trip-service-cluster

# 클러스터 확인
kubectl get nodes

# 컨텍스트 확인
kubectl config get-contexts

# 출력 예시:
# CURRENT   NAME                           CLUSTER                        AUTHINFO
# *         arn:aws:eks:...:trip-service   arn:aws:eks:...:trip-service   arn:aws:eks:...
#           docker-desktop                 docker-desktop                 docker-desktop
```

### 5-2. 컨텍스트 별칭 설정 (편의성)

```powershell
# 긴 컨텍스트 이름을 짧게 변경
kubectl config rename-context `
  arn:aws:eks:ap-northeast-2:${AWS_ACCOUNT_ID}:cluster/trip-service-cluster `
  eks-prod

kubectl config rename-context docker-desktop local-dev

# 컨텍스트 전환
kubectx eks-prod  # EKS로 전환
kubectx local-dev # 로컬로 전환

# 현재 컨텍스트 확인
kubectx -c
```

### 5-3. AWS Load Balancer Controller 설치

```powershell
# EKS 컨텍스트 확인
kubectx eks-prod

# OIDC Provider 생성
eksctl utils associate-iam-oidc-provider `
  --region ap-northeast-2 `
  --cluster trip-service-cluster `
  --approve

# IAM 정책 다운로드
curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.6.0/docs/install/iam_policy.json

Invoke-WebRequest -Uri "https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.6.0/docs/install/iam_policy.json" -OutFile "iam_policy.json"

# IAM 정책 생성
aws iam create-policy `
  --policy-name AWSLoadBalancerControllerIAMPolicy `
  --policy-document file://iam_policy.json

# ServiceAccount 생성
eksctl create iamserviceaccount `
  --cluster=trip-service-cluster `
  --namespace=kube-system `
  --name=aws-load-balancer-controller `
  --role-name AmazonEKSLoadBalancerControllerRole `
  --attach-policy-arn=arn:aws:iam::${AWS_ACCOUNT_ID}:policy/AWSLoadBalancerControllerIAMPolicy `
  --approve `
  --region ap-northeast-2

# Helm으로 컨트롤러 설치
helm repo add eks https://aws.github.io/eks-charts
helm repo update

helm install aws-load-balancer-controller eks/aws-load-balancer-controller `
  -n kube-system `
  --set clusterName=trip-service-cluster `
  --set serviceAccount.create=false `
  --set serviceAccount.name=aws-load-balancer-controller `
  --set region=ap-northeast-2

# 설치 확인
kubectl get deployment -n kube-system aws-load-balancer-controller
kubectl get pods -n kube-system | Select-String "aws-load-balancer"
```

### 5-4. EBS CSI Driver 설치

```powershell
# ServiceAccount용 IAM Role 생성
eksctl create iamserviceaccount `
  --name ebs-csi-controller-sa `
  --namespace kube-system `
  --cluster trip-service-cluster `
  --region ap-northeast-2 `
  --attach-policy-arn arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy `
  --approve `
  --role-only `
  --role-name AmazonEKS_EBS_CSI_DriverRole

# EBS CSI Driver 애드온 생성
eksctl create addon `
  --name aws-ebs-csi-driver `
  --cluster trip-service-cluster `
  --region ap-northeast-2 `
  --service-account-role-arn arn:aws:iam::${AWS_ACCOUNT_ID}:role/AmazonEKS_EBS_CSI_DriverRole `
  --force

# 설치 확인
kubectl get pods -n kube-system | Select-String "ebs-csi"
```

### 5-5. 네임스페이스 생성

```powershell
# 프로덕션 네임스페이스 생성
kubectl create namespace trip-service-prod

# 네임스페이스 확인
kubectl get namespaces
```

### 5-6. Secrets 생성

```powershell
# 로컬 클러스터에서 Secret 값 가져오기
kubectx local-dev

# Secret 확인
kubectl get secret trip-service-secrets -n trip-service-dev -o yaml

# EKS에 동일한 Secret 생성
kubectx eks-prod

kubectl create secret generic trip-service-secrets `
  --from-literal=mysql-root-password=your-mysql-root-password `
  --from-literal=mysql-password=your-mysql-password `
  --from-literal=mongodb-root-password=your-mongodb-root-password `
  --from-literal=mongodb-password=your-mongodb-password `
  --from-literal=redis-password=your-redis-password `
  -n trip-service-prod

# Secret 확인
kubectl get secrets -n trip-service-prod
```

### 5-7. kustomization.yaml 수정 (ECR 이미지 사용)

```powershell
# 로컬로 전환
kubectx local-dev
cd C:\mini_project\trip-service-local\k8s\overlays\eks

# Account ID로 플레이스홀더 치환
$AWS_ACCOUNT_ID = aws sts get-caller-identity --query Account --output text

# 백업
Copy-Item kustomization.yaml kustomization.yaml.backup

# 플레이스홀더 치환
(Get-Content kustomization.yaml) -replace '\$\{AWS_ACCOUNT_ID\}', $AWS_ACCOUNT_ID | Set-Content kustomization.yaml

# 내용 확인
cat kustomization.yaml
```

**kustomization.yaml 예시:**
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: trip-service-prod

resources:
- ../../base

images:
- name: service-frontend
  newName: 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/service-frontend
  newTag: latest
- name: service-currency
  newName: 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/service-currency
  newTag: latest
- name: service-history
  newName: 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/service-history
  newTag: latest
- name: service-ranking
  newName: 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/service-ranking
  newTag: latest
- name: service-dataingestor
  newName: 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/service-dataingestor
  newTag: latest

patchesStrategicMerge:
- service-frontend-patch.yaml
```

**service-frontend-patch.yaml (LoadBalancer 타입):**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: service-frontend
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
    service.beta.kubernetes.io/aws-load-balancer-cross-zone-load-balancing-enabled: "true"
spec:
  type: LoadBalancer
```

### 5-8. EKS에 애플리케이션 배포

```powershell
# EKS 컨텍스트로 전환
kubectx eks-prod

# Kustomize로 배포
kubectl apply -k C:\mini_project\trip-service-local\k8s\overlays\eks

# 배포 상태 확인
kubectl get all -n trip-service-prod

# 파드 상태 실시간 모니터링
kubectl get pods -n trip-service-prod --watch

# LoadBalancer URL 확인 (생성까지 2-3분 소요)
kubectl get service service-frontend -n trip-service-prod

# 출력 예시:
# NAME               TYPE           CLUSTER-IP      EXTERNAL-IP                                     PORT(S)        AGE
# service-frontend   LoadBalancer   10.100.1.10     xxx.elb.ap-northeast-2.amazonaws.com           80:30080/TCP   5m

#로드밸런서 관련 IAM 오류 발생 시,

Invoke-WebRequest -Uri "https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.6.0/docs/install/iam_policy.json" -OutFile "iam_policy_new.json"

# 기존 정책의 새 버전 생성
aws iam create-policy-version `
  --policy-arn arn:aws:iam::${AWS_ACCOUNT_ID}:policy/AWSLoadBalancerControllerIAMPolicy `
  --policy-document file://iam_policy_new.json `
  --set-as-default

  # Controller Pod 재시작
  kubectl rollout restart deployment aws-load-balancer-controller -n kube-system

  # 재시작 확인
  kubectl get pods -n kube-system | Select-String "aws-load-balancer"

  # 60초 후 서비스 확인
  kubectl get service service-frontend -n trip-service-prod



# LoadBalancer URL 저장
$EKS_LB_URL = kubectl get service service-frontend -n trip-service-prod -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
echo "EKS LoadBalancer URL: $EKS_LB_URL"
$env:EKS_LB_URL = $EKS_LB_URL

# 외부 접근 테스트
curl "http://${EKS_LB_URL}"
curl "http://${EKS_LB_URL}/api/v1/currencies/health"
```

### 5-9. EKS 배포 검증

```powershell
# 모든 파드가 Running 상태인지 확인
kubectl get pods -n trip-service-prod

# 각 서비스 로그 확인
kubectl logs -f deployment/service-frontend -n trip-service-prod
kubectl logs -f deployment/service-currency -n trip-service-prod

# 서비스 간 통신 테스트
kubectl run test-pod --image=curlimages/curl -i --tty --rm -n trip-service-prod -- sh

# 테스트 파드 내에서:
# curl http://service-currency:8000/health
# curl http://service-history:8000/health
# curl http://service-ranking:8000/health
# exit

# Rollout 상태 확인
kubectl rollout status deployment/service-frontend -n trip-service-prod
kubectl rollout status deployment/service-currency -n trip-service-prod
kubectl rollout status deployment/service-history -n trip-service-prod
kubectl rollout status deployment/service-ranking -n trip-service-prod
```

---

## 6. Phase 3: Route 53 멀티 클러스터 설정

### 6-1. Route 53 Hosted Zone 생성

```powershell
# 옵션 A: 기존 도메인이 있는 경우
$DOMAIN_NAME = "trip-service.com"
$HOSTED_ZONE_ID = aws route53 list-hosted-zones `
  --query "HostedZones[?Name=='${DOMAIN_NAME}.'].Id" `
  --output text

# 옵션 B: 새 도메인 구매 및 Hosted Zone 생성
# AWS Console → Route 53 → Register Domain

# 옵션 C: Hosted Zone만 생성 (외부 도메인 사용)
aws route53 create-hosted-zone `
  --name trip-service.com `
  --caller-reference (Get-Date).Ticks `
  --hosted-zone-config Comment="Trip Service Hybrid Cloud"

# Hosted Zone ID 확인
$HOSTED_ZONE_ID = aws route53 list-hosted-zones `
  --query "HostedZones[?Name=='trip-service.com.'].Id" `
  --output text

echo "Hosted Zone ID: $HOSTED_ZONE_ID"
$env:HOSTED_ZONE_ID = $HOSTED_ZONE_ID
```

### 6-2. Health Check 생성

#### 로컬 클러스터 Health Check

```powershell
# 로컬 공인 IP 확인
$LOCAL_PUBLIC_IP = curl ifconfig.me
echo "로컬 공인 IP: $LOCAL_PUBLIC_IP"

# Health Check 생성
$LOCAL_HEALTH_CHECK = aws route53 create-health-check `
  --health-check-config '{
    "IPAddress": "'$LOCAL_PUBLIC_IP'",
    "Port": 80,
    "Type": "HTTP",
    "ResourcePath": "/",
    "RequestInterval": 30,
    "FailureThreshold": 3,
    "MeasureLatency": true
  }' `
  --caller-reference "local-cluster-$(Get-Date -Format 'yyyyMMddHHmmss')" `
  --query "HealthCheck.Id" `
  --output text

echo "로컬 Health Check ID: $LOCAL_HEALTH_CHECK"
$env:LOCAL_HEALTH_CHECK = $LOCAL_HEALTH_CHECK

# Health Check에 태그 추가
aws route53 change-tags-for-resource `
  --resource-type healthcheck `
  --resource-id $LOCAL_HEALTH_CHECK `
  --add-tags Key=Name,Value=local-cluster Key=Environment,Value=production

# Health Check 상태 확인
aws route53 get-health-check-status --health-check-id $LOCAL_HEALTH_CHECK
```

#### EKS 클러스터 Health Check

```powershell
# EKS LoadBalancer URL 확인
kubectx eks-prod
$EKS_LB_URL = kubectl get service service-frontend -n trip-service-prod -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
echo "EKS LoadBalancer URL: $EKS_LB_URL"

# Health Check 생성
$EKS_HEALTH_CHECK = aws route53 create-health-check `
  --health-check-config '{
    "FullyQualifiedDomainName": "'$EKS_LB_URL'",
    "Port": 80,
    "Type": "HTTP",
    "ResourcePath": "/",
    "RequestInterval": 30,
    "FailureThreshold": 3,
    "MeasureLatency": true
  }' `
  --caller-reference "eks-cluster-$(Get-Date -Format 'yyyyMMddHHmmss')" `
  --query "HealthCheck.Id" `
  --output text

echo "EKS Health Check ID: $EKS_HEALTH_CHECK"
$env:EKS_HEALTH_CHECK = $EKS_HEALTH_CHECK

# Health Check에 태그 추가
aws route53 change-tags-for-resource `
  --resource-type healthcheck `
  --resource-id $EKS_HEALTH_CHECK `
  --add-tags Key=Name,Value=eks-cluster Key=Environment,Value=production

# Health Check 상태 확인
aws route53 get-health-check-status --health-check-id $EKS_HEALTH_CHECK
```

### 6-3. CloudWatch 알람 설정

```powershell
# SNS 주제 생성 (알림용)
$SNS_TOPIC_ARN = aws sns create-topic `
  --name trip-service-health-alerts `
  --query "TopicArn" `
  --output text

echo "SNS Topic ARN: $SNS_TOPIC_ARN"

# 이메일 구독 추가
aws sns subscribe `
  --topic-arn $SNS_TOPIC_ARN `
  --protocol email `
  --notification-endpoint your-email@example.com

# 이메일 확인 후 구독 승인 필요

# CloudWatch 알람 생성 (로컬 클러스터)
aws cloudwatch put-metric-alarm `
  --alarm-name "local-cluster-down" `
  --alarm-description "로컬 클러스터 Health Check 실패" `
  --namespace "AWS/Route53" `
  --metric-name HealthCheckStatus `
  --dimensions Name=HealthCheckId,Value=$LOCAL_HEALTH_CHECK `
  --statistic Minimum `
  --period 60 `
  --evaluation-periods 2 `
  --threshold 1 `
  --comparison-operator LessThanThreshold `
  --alarm-actions $SNS_TOPIC_ARN

# CloudWatch 알람 생성 (EKS 클러스터)
aws cloudwatch put-metric-alarm `
  --alarm-name "eks-cluster-down" `
  --alarm-description "EKS 클러스터 Health Check 실패" `
  --namespace "AWS/Route53" `
  --metric-name HealthCheckStatus `
  --dimensions Name=HealthCheckId,Value=$EKS_HEALTH_CHECK `
  --statistic Minimum `
  --period 60 `
  --evaluation-periods 2 `
  --threshold 1 `
  --comparison-operator LessThanThreshold `
  --alarm-actions $SNS_TOPIC_ARN
```

### 6-4. 가중치 기반 라우팅 설정

#### 직접 도메인 레코드 먼저 생성

```powershell
# Hosted Zone ID 확인
$HOSTED_ZONE_ID = $env:HOSTED_ZONE_ID

# 로컬 클러스터 직접 접근 레코드
$changeLocal = @"
{
  "Changes": [{
    "Action": "CREATE",
    "ResourceRecordSet": {
      "Name": "local.trip-service.com",
      "Type": "A",
      "TTL": 60,
      "ResourceRecords": [{"Value": "$LOCAL_PUBLIC_IP"}]
    }
  }]
}
"@

aws route53 change-resource-record-sets `
  --hosted-zone-id $HOSTED_ZONE_ID `
  --change-batch $changeLocal

# EKS 클러스터 직접 접근 레코드 (Alias)
$LB_HOSTED_ZONE_ID = aws elbv2 describe-load-balancers `
  --query "LoadBalancers[?DNSName=='$EKS_LB_URL'].CanonicalHostedZoneId" `
  --output text

$changeEKS = @"
{
  "Changes": [{
    "Action": "CREATE",
    "ResourceRecordSet": {
      "Name": "cloud.trip-service.com",
      "Type": "A",
      "AliasTarget": {
        "HostedZoneId": "$LB_HOSTED_ZONE_ID",
        "DNSName": "$EKS_LB_URL",
        "EvaluateTargetHealth": true
      }
    }
  }]
}
"@

aws route53 change-resource-record-sets `
  --hosted-zone-id $HOSTED_ZONE_ID `
  --change-batch $changeEKS
```

#### Active-Active 가중치 라우팅 (50:50)

```powershell
# 로컬 클러스터 레코드 (가중치 50)
$changeLocalWeighted = @"
{
  "Changes": [{
    "Action": "CREATE",
    "ResourceRecordSet": {
      "Name": "app.trip-service.com",
      "Type": "A",
      "SetIdentifier": "Local-Cluster",
      "Weight": 50,
      "HealthCheckId": "$LOCAL_HEALTH_CHECK",
      "TTL": 60,
      "ResourceRecords": [{"Value": "$LOCAL_PUBLIC_IP"}]
    }
  }]
}
"@

aws route53 change-resource-record-sets `
  --hosted-zone-id $HOSTED_ZONE_ID `
  --change-batch $changeLocalWeighted

# EKS 클러스터 레코드 (가중치 50, Alias)
$changeEKSWeighted = @"
{
  "Changes": [{
    "Action": "CREATE",
    "ResourceRecordSet": {
      "Name": "app.trip-service.com",
      "Type": "A",
      "SetIdentifier": "EKS-Cluster",
      "Weight": 50,
      "HealthCheckId": "$EKS_HEALTH_CHECK",
      "AliasTarget": {
        "HostedZoneId": "$LB_HOSTED_ZONE_ID",
        "DNSName": "$EKS_LB_URL",
        "EvaluateTargetHealth": true
      }
    }
  }]
}
"@

aws route53 change-resource-record-sets `
  --hosted-zone-id $HOSTED_ZONE_ID `
  --change-batch $changeEKSWeighted
```

### 6-5. DNS 전파 확인

```powershell
# DNS 레코드 확인
aws route53 list-resource-record-sets `
  --hosted-zone-id $HOSTED_ZONE_ID `
  --query "ResourceRecordSets[?Name=='app.trip-service.com.']"

# nslookup으로 확인 (여러 번 실행)
for ($i=1; $i -le 10; $i++) {
    Write-Host "Query $i :"
    nslookup app.trip-service.com
    Start-Sleep -Seconds 2
}

# 로컬과 EKS가 번갈아 나오는지 확인
# 가중치가 50:50이므로 대략 반반씩 나와야 함

# dig로 상세 확인 (Git Bash 또는 WSL)
dig app.trip-service.com

# 브라우저에서 접근 테스트
Start-Process "http://app.trip-service.com"
Start-Process "http://local.trip-service.com"
Start-Process "http://cloud.trip-service.com"
```

### 6-6. 쿼리 로깅 활성화 (선택사항)

```powershell
# CloudWatch Logs 그룹 생성
aws logs create-log-group `
  --log-group-name /aws/route53/trip-service.com `
  --region us-east-1

# 로그 그룹 정책 설정 (Route 53이 로그를 쓸 수 있도록)
$LOG_GROUP_ARN = aws logs describe-log-groups `
  --log-group-name-prefix /aws/route53/trip-service.com `
  --region us-east-1 `
  --query "logGroups[0].arn" `
  --output text

$POLICY_DOCUMENT = @"
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"Service": "route53.amazonaws.com"},
    "Action": ["logs:CreateLogStream", "logs:PutLogEvents"],
    "Resource": "$LOG_GROUP_ARN"
  }]
}
"@

aws logs put-resource-policy `
  --policy-name Route53QueryLogging `
  --policy-document $POLICY_DOCUMENT `
  --region us-east-1

# 쿼리 로깅 구성 생성
aws route53 create-query-logging-config `
  --hosted-zone-id $HOSTED_ZONE_ID `
  --cloud-watch-logs-log-group-arn $LOG_GROUP_ARN

# 로그 확인
aws logs tail /aws/route53/trip-service.com --follow --region us-east-1
```

---

## 7. Phase 4: 데이터베이스 복제 구성

### 7-1. 네트워크 연결 확인

```powershell
# 로컬에서 EKS MySQL 접근 테스트
kubectx eks-prod

# MySQL Service를 LoadBalancer로 변경
kubectl patch service mysql -n trip-service-prod -p '{
  "spec": {
    "type": "LoadBalancer"
  }
}'

# MySQL LoadBalancer URL 확인
$EKS_MYSQL_URL = kubectl get service mysql -n trip-service-prod -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
echo "EKS MySQL URL: $EKS_MYSQL_URL"

# 포트 확인
kubectl get service mysql -n trip-service-prod

# 로컬에서 연결 테스트
kubectx local-dev
kubectl run mysql-test --image=mysql:8.0 -i --tty --rm -n trip-service-dev -- bash

# 테스트 파드 내에서:
# mysql -h <EKS_MYSQL_URL> -u root -p
# (패스워드 입력)
# SHOW DATABASES;
# exit
```

**주의:** 프로덕션 환경에서는 VPN 또는 AWS Direct Connect 사용 권장. LoadBalancer는 테스트용.

### 7-2. MySQL Master-Master 복제 설정

#### 로컬 MySQL 설정

```powershell
kubectx local-dev

# MySQL 복제 설정 ConfigMap 생성
kubectl apply -f - <<EOF
apiVersion: v1
kind: ConfigMap
metadata:
  name: mysql-replication-config
  namespace: trip-service-dev
data:
  master.cnf: |
    [mysqld]
    server-id=1
    log-bin=mysql-bin
    binlog-do-db=trip_service
    auto-increment-increment=2
    auto-increment-offset=1
    log-slave-updates=1
    read-only=0
EOF

# MySQL StatefulSet에 ConfigMap 마운트
# k8s/base/mysql/mysql-statefulset.yaml 수정 필요
# volumes 섹션에 추가:
#   - name: mysql-config
#     configMap:
#       name: mysql-replication-config
# volumeMounts 섹션에 추가:
#   - name: mysql-config
#     mountPath: /etc/mysql/conf.d/master.cnf
#     subPath: master.cnf

# MySQL 재시작
kubectl rollout restart statefulset/mysql -n trip-service-dev

# 재시작 완료 대기
kubectl rollout status statefulset/mysql -n trip-service-dev

# MySQL 접속
kubectl exec -it mysql-0 -n trip-service-dev -- mysql -u root -p

# MySQL 내에서 실행:
-- 복제 계정 생성
CREATE USER 'repl'@'%' IDENTIFIED BY 'repl_password_123';
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'%';
FLUSH PRIVILEGES;

-- Master 상태 확인 (File과 Position 기록)
SHOW MASTER STATUS;
-- 출력 예시:
-- +------------------+----------+--------------+------------------+
-- | File             | Position | Binlog_Do_DB | Binlog_Ignore_DB |
-- +------------------+----------+--------------+------------------+
-- | mysql-bin.000001 |      157 | trip_service |                  |
-- +------------------+----------+--------------+------------------+

-- 종료
exit
```

#### EKS MySQL 설정

```powershell
kubectx eks-prod

# MySQL 복제 설정 ConfigMap 생성 (server-id=2)
kubectl apply -f - <<EOF
apiVersion: v1
kind: ConfigMap
metadata:
  name: mysql-replication-config
  namespace: trip-service-prod
data:
  master.cnf: |
    [mysqld]
    server-id=2
    log-bin=mysql-bin
    binlog-do-db=trip_service
    auto-increment-increment=2
    auto-increment-offset=2
    log-slave-updates=1
    read-only=0
EOF

# MySQL 재시작
kubectl rollout restart statefulset/mysql -n trip-service-prod
kubectl rollout status statefulset/mysql -n trip-service-prod

# 로컬 MySQL의 Public 접근 설정
kubectx local-dev
kubectl patch service mysql -n trip-service-dev -p '{
  "spec": {
    "type": "NodePort"
  }
}'

# NodePort 확인
kubectl get service mysql -n trip-service-dev
# PORT(S): 3306:30306/TCP ← 30306이 NodePort

# 로컬 공인 IP 확인
$LOCAL_PUBLIC_IP = curl ifconfig.me

# 라우터에서 포트 30306 포워딩 설정 필요
# 외부 포트 3306 → 내부 IP:30306

# EKS MySQL에서 로컬을 Slave로 설정
kubectx eks-prod
kubectl exec -it mysql-0 -n trip-service-prod -- mysql -u root -p

-- 복제 설정 (로컬 MySQL을 Master로)
CHANGE MASTER TO
  MASTER_HOST='<로컬_공인_IP>',  -- 예: 123.45.67.89
  MASTER_PORT=3306,
  MASTER_USER='repl',
  MASTER_PASSWORD='repl_password_123',
  MASTER_LOG_FILE='mysql-bin.000001',  -- 로컬에서 확인한 File
  MASTER_LOG_POS=157;                  -- 로컬에서 확인한 Position

-- 복제 시작
START SLAVE;

-- 복제 상태 확인
SHOW SLAVE STATUS\G

-- Slave_IO_Running: Yes
-- Slave_SQL_Running: Yes
-- 위 두 항목이 Yes이면 정상

-- 종료
exit
```

#### 양방향 복제 설정 (로컬 → EKS)

```powershell
# EKS MySQL에서 복제 계정 생성
kubectx eks-prod
kubectl exec -it mysql-0 -n trip-service-prod -- mysql -u root -p

-- 복제 계정 생성
CREATE USER 'repl'@'%' IDENTIFIED BY 'repl_password_123';
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'%';
FLUSH PRIVILEGES;

-- Master 상태 확인 (File과 Position 기록)
SHOW MASTER STATUS;
-- 출력 예시:
-- +------------------+----------+--------------+------------------+
-- | File             | Position | Binlog_Do_DB | Binlog_Ignore_DB |
-- +------------------+----------+--------------+------------------+
-- | mysql-bin.000001 |      157 | trip_service |                  |
-- +------------------+----------+--------------+------------------+

exit

# EKS MySQL LoadBalancer URL 확인
$EKS_MYSQL_URL = kubectl get service mysql -n trip-service-prod -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
echo "EKS MySQL URL: $EKS_MYSQL_URL"

# 로컬 MySQL에서 EKS를 Slave로 설정
kubectx local-dev
kubectl exec -it mysql-0 -n trip-service-dev -- mysql -u root -p

-- 복제 설정 (EKS MySQL을 Master로)
CHANGE MASTER TO
  MASTER_HOST='<EKS_MYSQL_URL>',  -- 예: xxx.elb.ap-northeast-2.amazonaws.com
  MASTER_PORT=3306,
  MASTER_USER='repl',
  MASTER_PASSWORD='repl_password_123',
  MASTER_LOG_FILE='mysql-bin.000001',  -- EKS에서 확인한 File
  MASTER_LOG_POS=157;                  -- EKS에서 확인한 Position

-- 복제 시작
START SLAVE;

-- 복제 상태 확인
SHOW SLAVE STATUS\G

exit
```

### 7-3. 복제 테스트

```powershell
# 로컬 MySQL에서 데이터 삽입
kubectx local-dev
kubectl exec -it mysql-0 -n trip-service-dev -- mysql -u root -p trip_service

-- 테스트 테이블 생성
CREATE TABLE IF NOT EXISTS replication_test (
  id INT AUTO_INCREMENT PRIMARY KEY,
  message VARCHAR(255),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 데이터 삽입
INSERT INTO replication_test (message) VALUES ('Test from Local');

-- 확인
SELECT * FROM replication_test;

exit

# EKS MySQL에서 복제 확인
kubectx eks-prod
kubectl exec -it mysql-0 -n trip-service-prod -- mysql -u root -p trip_service

-- 데이터 확인 (로컬에서 삽입한 데이터가 보여야 함)
SELECT * FROM replication_test;

-- EKS에서도 데이터 삽입
INSERT INTO replication_test (message) VALUES ('Test from EKS');

-- 확인
SELECT * FROM replication_test;

exit

# 로컬에서 EKS 데이터 확인
kubectx local-dev
kubectl exec -it mysql-0 -n trip-service-dev -- mysql -u root -p trip_service

-- 데이터 확인 (EKS에서 삽입한 데이터가 보여야 함)
SELECT * FROM replication_test;

exit
```

### 7-4. MongoDB Replica Set 설정 (간소화 버전)

복잡도를 고려하여 MongoDB는 각 클러스터에서 독립적으로 운영하고, 애플리케이션 레벨에서 동기화하는 방식 권장.

**대안 1: 애플리케이션 레벨 이중 쓰기**
- History 서비스가 로컬 MongoDB와 EKS MongoDB에 동시 쓰기

**대안 2: 백그라운드 동기화 작업**
- Cron Job으로 주기적으로 데이터 동기화

**대안 3: 완전한 Replica Set 구성 (고급)**
- VPN 또는 Direct Connect 필요
- 프로덕션 환경에서 권장

### 7-5. Redis 설정 (각 클러스터 독립)

Redis는 캐시 용도이므로 각 클러스터에서 독립적으로 운영 권장.

**이유:**
- 캐시 미스 시 데이터베이스에서 재생성 가능
- 복제 오버헤드 불필요
- 지연 시간 최소화

### 7-6. Kafka 설정 (각 클러스터 독립)

Kafka도 각 클러스터에서 독립적으로 운영하거나, MirrorMaker 2.0으로 복제.

**간단한 방법:** 각 클러스터 독립
**고급 방법:** MirrorMaker 2.0로 토픽 복제

---

## 8. Phase 5: GitOps 통합 배포

### 8-1. GitHub 저장소 구조 정리

```
trip-currency-local-gitops/
├── k8s/
│   ├── base/                    # 공통 리소스
│   │   ├── frontend/
│   │   ├── currency/
│   │   ├── history/
│   │   ├── ranking/
│   │   ├── mysql/
│   │   ├── mongodb/
│   │   └── kustomization.yaml
│   └── overlays/
│       ├── local/               # 로컬 클러스터 (Docker Hub 이미지)
│       │   ├── kustomization.yaml
│       │   └── patches/
│       └── eks/                 # EKS 클러스터 (ECR 이미지)
│           ├── kustomization.yaml
│           └── patches/
└── README.md
```

### 8-2. Jenkins 파이프라인 수정 (GitOps 통합)

**Jenkinsfile 수정:**

```groovy
pipeline {
    agent any

    environment {
        AWS_ACCOUNT_ID = credentials('aws-account-id')
        AWS_REGION = 'ap-northeast-2'
        DOCKER_HUB_CREDENTIALS = credentials('docker-hub-credentials')
        GIT_CREDENTIALS = credentials('github-token')
        GITOPS_REPO = 'https://github.com/YOUR_USERNAME/trip-currency-local-gitops.git'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Images') {
            parallel {
                stage('Frontend') {
                    steps {
                        script {
                            sh '''
                                cd frontend
                                docker build -t service-frontend:${BUILD_NUMBER} .
                            '''
                        }
                    }
                }
                // Currency, History, Ranking도 동일하게
            }
        }

        stage('Push to Docker Hub') {
            steps {
                script {
                    sh '''
                        echo ${DOCKER_HUB_CREDENTIALS_PSW} | docker login -u ${DOCKER_HUB_CREDENTIALS_USR} --password-stdin
                        docker tag service-frontend:${BUILD_NUMBER} ${DOCKER_HUB_CREDENTIALS_USR}/service-frontend:${BUILD_NUMBER}
                        docker tag service-frontend:${BUILD_NUMBER} ${DOCKER_HUB_CREDENTIALS_USR}/service-frontend:latest
                        docker push ${DOCKER_HUB_CREDENTIALS_USR}/service-frontend:${BUILD_NUMBER}
                        docker push ${DOCKER_HUB_CREDENTIALS_USR}/service-frontend:latest
                    '''
                }
            }
        }

        stage('Push to ECR') {
            steps {
                script {
                    sh '''
                        aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com

                        docker tag service-frontend:${BUILD_NUMBER} ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/service-frontend:${BUILD_NUMBER}
                        docker tag service-frontend:${BUILD_NUMBER} ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/service-frontend:latest
                        docker push ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/service-frontend:${BUILD_NUMBER}
                        docker push ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/service-frontend:latest
                    '''
                }
            }
        }

        stage('Update GitOps Repo') {
            steps {
                script {
                    sh '''
                        git clone https://${GIT_CREDENTIALS}@github.com/YOUR_USERNAME/trip-currency-local-gitops.git
                        cd trip-currency-local-gitops

                        # Local overlay 업데이트
                        sed -i "s/newTag: .*/newTag: ${BUILD_NUMBER}/" k8s/overlays/local/kustomization.yaml

                        # EKS overlay 업데이트
                        sed -i "s/newTag: .*/newTag: ${BUILD_NUMBER}/" k8s/overlays/eks/kustomization.yaml

                        git config user.name "Jenkins"
                        git config user.email "jenkins@example.com"
                        git add .
                        git commit -m "Update images to build ${BUILD_NUMBER}"
                        git push origin main
                    '''
                }
            }
        }
    }
}
```

### 8-3. ArgoCD 설치 (로컬)

```powershell
kubectx local-dev

# ArgoCD 네임스페이스 생성
kubectl create namespace argocd

# ArgoCD 설치
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# 설치 확인
kubectl get pods -n argocd --watch

# ArgoCD 초기 비밀번호 확인
$ARGOCD_PASSWORD = kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | ForEach-Object { [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($_)) }
echo "ArgoCD Password: $ARGOCD_PASSWORD"

# ArgoCD 서비스 포트 포워딩
kubectl port-forward svc/argocd-server -n argocd 8080:443

# 브라우저에서 접속: https://localhost:8080
# Username: admin
# Password: (위에서 확인한 비밀번호)
```

### 8-4. ArgoCD 애플리케이션 생성 (로컬)

```powershell
# ArgoCD CLI 로그인
argocd login localhost:8080 --username admin --password $ARGOCD_PASSWORD --insecure

# 로컬 클러스터 애플리케이션 생성
argocd app create trip-service-local `
  --repo https://github.com/YOUR_USERNAME/trip-currency-local-gitops.git `
  --path k8s/overlays/local `
  --dest-server https://kubernetes.default.svc `
  --dest-namespace trip-service-dev `
  --sync-policy automated `
  --auto-prune `
  --self-heal

# 애플리케이션 상태 확인
argocd app get trip-service-local

# 동기화 (필요 시)
argocd app sync trip-service-local
```

### 8-5. ArgoCD 설치 (EKS)

```powershell
kubectx eks-prod

# ArgoCD 설치
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# 설치 확인
kubectl get pods -n argocd --watch

# ArgoCD 초기 비밀번호 확인
$ARGOCD_PASSWORD_EKS = kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | ForEach-Object { [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($_)) }
echo "ArgoCD Password (EKS): $ARGOCD_PASSWORD_EKS"

# ArgoCD 서비스를 LoadBalancer로 변경
kubectl patch service argocd-server -n argocd -p '{
  "spec": {
    "type": "LoadBalancer"
  }
}'

# LoadBalancer URL 확인
$ARGOCD_URL = kubectl get service argocd-server -n argocd -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
echo "ArgoCD URL: https://$ARGOCD_URL"

# ArgoCD CLI 로그인
argocd login $ARGOCD_URL --username admin --password $ARGOCD_PASSWORD_EKS --insecure

# EKS 클러스터 애플리케이션 생성
argocd app create trip-service-eks `
  --repo https://github.com/YOUR_USERNAME/trip-currency-local-gitops.git `
  --path k8s/overlays/eks `
  --dest-server https://kubernetes.default.svc `
  --dest-namespace trip-service-prod `
  --sync-policy automated `
  --auto-prune `
  --self-heal

# 애플리케이션 상태 확인
argocd app get trip-service-eks
```

---

## 9. Phase 6: 모니터링 및 관찰성

### 9-1. Prometheus + Grafana 설치 (로컬)

```powershell
kubectx local-dev

# Helm 저장소 추가
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Prometheus + Grafana 스택 설치
helm install prometheus prometheus-community/kube-prometheus-stack `
  -n monitoring --create-namespace `
  --set prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false

# 설치 확인
kubectl get pods -n monitoring

# Grafana 접속 (포트 포워딩)
kubectl port-forward svc/prometheus-grafana -n monitoring 3000:80

# 브라우저: http://localhost:3000
# Username: admin
# Password: prom-operator
```

### 9-2. Prometheus + Grafana 설치 (EKS)

```powershell
kubectx eks-prod

# Prometheus + Grafana 스택 설치
helm install prometheus prometheus-community/kube-prometheus-stack `
  -n monitoring --create-namespace `
  --set prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false

# Grafana를 LoadBalancer로 노출
kubectl patch service prometheus-grafana -n monitoring -p '{
  "spec": {
    "type": "LoadBalancer"
  }
}'

# Grafana URL 확인
$GRAFANA_URL = kubectl get service prometheus-grafana -n monitoring -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
echo "Grafana URL: http://$GRAFANA_URL"

# 브라우저에서 접속
Start-Process "http://$GRAFANA_URL"
```

### 9-3. ServiceMonitor 생성 (애플리케이션 메트릭 수집)

```yaml
# k8s/base/monitoring/servicemonitor.yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: trip-service-metrics
  namespace: trip-service-dev
spec:
  selector:
    matchLabels:
      app: service-frontend
  endpoints:
  - port: http
    interval: 30s
---
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: trip-service-metrics
  namespace: trip-service-prod
spec:
  selector:
    matchLabels:
      app: service-frontend
  endpoints:
  - port: http
    interval: 30s
```

```powershell
# 로컬에 적용
kubectx local-dev
kubectl apply -f k8s/base/monitoring/servicemonitor.yaml

# EKS에 적용
kubectx eks-prod
kubectl apply -f k8s/base/monitoring/servicemonitor.yaml
```

### 9-4. Grafana 대시보드 추가

```powershell
# Grafana 접속 후 대시보드 Import
# Dashboards → Import → ID 입력

# 추천 대시보드:
# - 15757: Kubernetes / Views / Global
# - 15758: Kubernetes / Views / Namespaces
# - 15759: Kubernetes / Views / Pods
# - 6417: Kubernetes Cluster Monitoring
```

---

## 10. Phase 7: 점진적 트래픽 전환

### 10-1. 초기 트래픽 분산 (10% EKS, 90% Local)

```powershell
# 가중치 변경 (로컬 90%)
$changeLocalWeighted = @"
{
  "Changes": [{
    "Action": "UPSERT",
    "ResourceRecordSet": {
      "Name": "app.trip-service.com",
      "Type": "A",
      "SetIdentifier": "Local-Cluster",
      "Weight": 90,
      "HealthCheckId": "$LOCAL_HEALTH_CHECK",
      "TTL": 60,
      "ResourceRecords": [{"Value": "$LOCAL_PUBLIC_IP"}]
    }
  }]
}
"@

aws route53 change-resource-record-sets `
  --hosted-zone-id $HOSTED_ZONE_ID `
  --change-batch $changeLocalWeighted

# 가중치 변경 (EKS 10%)
$changeEKSWeighted = @"
{
  "Changes": [{
    "Action": "UPSERT",
    "ResourceRecordSet": {
      "Name": "app.trip-service.com",
      "Type": "A",
      "SetIdentifier": "EKS-Cluster",
      "Weight": 10,
      "HealthCheckId": "$EKS_HEALTH_CHECK",
      "AliasTarget": {
        "HostedZoneId": "$LB_HOSTED_ZONE_ID",
        "DNSName": "$EKS_LB_URL",
        "EvaluateTargetHealth": true
      }
    }
  }]
}
"@

aws route53 change-resource-record-sets `
  --hosted-zone-id $HOSTED_ZONE_ID `
  --change-batch $changeEKSWeighted

echo "트래픽 분산: Local 90%, EKS 10%"
```

### 10-2. 모니터링 (30분 관찰)

```powershell
# Grafana에서 확인:
# - 각 클러스터의 CPU/Memory 사용률
# - 응답 시간 (Latency)
# - 에러율
# - 요청 수

# CloudWatch에서 Health Check 상태 확인
aws cloudwatch get-metric-statistics `
  --namespace AWS/Route53 `
  --metric-name HealthCheckStatus `
  --dimensions Name=HealthCheckId,Value=$EKS_HEALTH_CHECK `
  --start-time (Get-Date).AddHours(-1).ToString("yyyy-MM-ddTHH:mm:ss") `
  --end-time (Get-Date).ToString("yyyy-MM-ddTHH:mm:ss") `
  --period 300 `
  --statistics Average

# 로그 확인
kubectx local-dev
kubectl logs -f deployment/service-frontend -n trip-service-dev --tail=50

kubectx eks-prod
kubectl logs -f deployment/service-frontend -n trip-service-prod --tail=50
```

### 10-3. 점진적 증가 (30% → 50%)

```powershell
# 이상 없으면 30%로 증가
# Local 70%, EKS 30%

# 30분 후 문제 없으면 50:50으로 변경
# Local 50%, EKS 50%
```

---

## 11. 운영 및 장애 조치

### 11-1. 장애 조치 시나리오 테스트

#### 시나리오 1: 로컬 클러스터 다운

```powershell
# 로컬 클러스터 중단 시뮬레이션
kubectx local-dev
kubectl scale deployment service-frontend -n trip-service-dev --replicas=0

# Route 53 Health Check 실패 확인 (30-60초 소요)
aws route53 get-health-check-status --health-check-id $LOCAL_HEALTH_CHECK

# 트래픽이 자동으로 EKS로 전환되는지 확인
# app.trip-service.com 접속 시 EKS로만 라우팅

# 복구
kubectl scale deployment service-frontend -n trip-service-dev --replicas=3
```

#### 시나리오 2: EKS 클러스터 다운

```powershell
# EKS 클러스터 중단 시뮬레이션
kubectx eks-prod
kubectl scale deployment service-frontend -n trip-service-prod --replicas=0

# Health Check 실패 확인
aws route53 get-health-check-status --health-check-id $EKS_HEALTH_CHECK

# 트래픽이 로컬로 전환되는지 확인

# 복구
kubectl scale deployment service-frontend -n trip-service-prod --replicas=3
```

### 11-2. 수동 트래픽 전환

```powershell
# 긴급 상황: 로컬로 100% 트래픽 전환
$changeLocalFull = @"
{
  "Changes": [
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "app.trip-service.com",
        "Type": "A",
        "SetIdentifier": "Local-Cluster",
        "Weight": 100,
        "HealthCheckId": "$LOCAL_HEALTH_CHECK",
        "TTL": 60,
        "ResourceRecords": [{"Value": "$LOCAL_PUBLIC_IP"}]
      }
    },
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "app.trip-service.com",
        "Type": "A",
        "SetIdentifier": "EKS-Cluster",
        "Weight": 0,
        "HealthCheckId": "$EKS_HEALTH_CHECK",
        "AliasTarget": {
          "HostedZoneId": "$LB_HOSTED_ZONE_ID",
          "DNSName": "$EKS_LB_URL",
          "EvaluateTargetHealth": true
        }
      }
    }
  ]
}
"@

aws route53 change-resource-record-sets `
  --hosted-zone-id $HOSTED_ZONE_ID `
  --change-batch $changeLocalFull

echo "트래픽 100% 로컬로 전환 완료"
```

### 11-3. 정기 유지보수 작업

```powershell
# 매일 실행할 스크립트
# check-health.ps1

$LOCAL_HEALTH = aws route53 get-health-check-status --health-check-id $env:LOCAL_HEALTH_CHECK --query "HealthCheckObservations[0].StatusReport.Status" --output text
$EKS_HEALTH = aws route53 get-health-check-status --health-check-id $env:EKS_HEALTH_CHECK --query "HealthCheckObservations[0].StatusReport.Status" --output text

Write-Host "Local Cluster Health: $LOCAL_HEALTH"
Write-Host "EKS Cluster Health: $EKS_HEALTH"

# MySQL 복제 지연 확인
kubectx local-dev
$LOCAL_LAG = kubectl exec mysql-0 -n trip-service-dev -- mysql -u root -pYOUR_PASSWORD -e "SHOW SLAVE STATUS\G" | Select-String "Seconds_Behind_Master"

kubectx eks-prod
$EKS_LAG = kubectl exec mysql-0 -n trip-service-prod -- mysql -u root -pYOUR_PASSWORD -e "SHOW SLAVE STATUS\G" | Select-String "Seconds_Behind_Master"

Write-Host "Local MySQL Replication Lag: $LOCAL_LAG"
Write-Host "EKS MySQL Replication Lag: $EKS_LAG"

# Windows Task Scheduler에 등록하여 매일 실행
```

---

## 12. 트러블슈팅

### 12-1. Health Check 실패

**증상:** Route 53 Health Check가 계속 실패

**해결 방법:**
```powershell
# 1. 엔드포인트 직접 확인
curl http://$LOCAL_PUBLIC_IP
curl http://$EKS_LB_URL

# 2. 방화벽/보안 그룹 확인
# 로컬: 라우터 포트 포워딩 확인
# EKS: Security Group에서 80 포트 허용 확인

# 3. Health Check 설정 확인
aws route53 get-health-check --health-check-id $LOCAL_HEALTH_CHECK

# 4. ResourcePath 변경
# "/" 대신 "/health" 사용
```

### 12-2. MySQL 복제 중단

**증상:** SHOW SLAVE STATUS에서 Slave_IO_Running: No

**해결 방법:**
```powershell
kubectl exec -it mysql-0 -n trip-service-dev -- mysql -u root -p

STOP SLAVE;
RESET SLAVE;

# Master 정보 다시 확인
SHOW MASTER STATUS;

# 복제 재설정
CHANGE MASTER TO
  MASTER_HOST='<MASTER_HOST>',
  MASTER_USER='repl',
  MASTER_PASSWORD='repl_password_123',
  MASTER_LOG_FILE='<새로운_파일>',
  MASTER_LOG_POS=<새로운_포지션>;

START SLAVE;
SHOW SLAVE STATUS\G
```

### 12-3. DNS가 업데이트되지 않음

**증상:** nslookup으로 조회 시 이전 IP만 나옴

**해결 방법:**
```powershell
# 1. DNS 캐시 초기화
ipconfig /flushdns

# 2. TTL 확인 (60초로 설정했으므로 1분 대기)

# 3. 다른 DNS 서버로 조회
nslookup app.trip-service.com 8.8.8.8

# 4. Route 53 레코드 확인
aws route53 list-resource-record-sets --hosted-zone-id $HOSTED_ZONE_ID

# 5. 변경사항 전파 상태 확인
aws route53 get-change --id <change-id>
```

### 12-4. ArgoCD 동기화 실패

**증상:** ArgoCD에서 애플리케이션이 OutOfSync 상태

**해결 방법:**
```powershell
# 1. ArgoCD 애플리케이션 상태 확인
argocd app get trip-service-local

# 2. 수동 동기화
argocd app sync trip-service-local

# 3. Hard Refresh
argocd app sync trip-service-local --force

# 4. 로그 확인
kubectl logs -n argocd deployment/argocd-application-controller
```

---

## 부록: 환경 변수 설정 스크립트

```powershell
# setup-env.ps1
# 이 스크립트를 실행하면 모든 환경 변수가 설정됩니다

# AWS 정보
$env:AWS_ACCOUNT_ID = aws sts get-caller-identity --query Account --output text
$env:AWS_REGION = "ap-northeast-2"

# 로컬 클러스터
$env:LOCAL_PUBLIC_IP = curl ifconfig.me

# EKS 클러스터
kubectx eks-prod
$env:EKS_LB_URL = kubectl get service service-frontend -n trip-service-prod -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'

# Route 53
$env:HOSTED_ZONE_ID = aws route53 list-hosted-zones --query "HostedZones[?Name=='trip-service.com.'].Id" --output text
$env:LOCAL_HEALTH_CHECK = "<로컬_HEALTH_CHECK_ID>"
$env:EKS_HEALTH_CHECK = "<EKS_HEALTH_CHECK_ID>"

# 확인
Write-Host "AWS Account ID: $env:AWS_ACCOUNT_ID"
Write-Host "Local Public IP: $env:LOCAL_PUBLIC_IP"
Write-Host "EKS LoadBalancer URL: $env:EKS_LB_URL"
Write-Host "Hosted Zone ID: $env:HOSTED_ZONE_ID"
```

---

## 요약 체크리스트

### Phase 1: 로컬 클러스터 외부 접근
- [ ] MetalLB 또는 LoadBalancer 설정 완료
- [ ] 라우터 포트 포워딩 설정 완료
- [ ] 공인 IP에서 로컬 클러스터 접근 가능
- [ ] Health Check 엔드포인트 동작 확인

### Phase 2: EKS 클러스터 구축
- [ ] EKS 클러스터 생성 완료
- [ ] AWS Load Balancer Controller 설치
- [ ] EBS CSI Driver 설치
- [ ] ECR 이미지로 애플리케이션 배포
- [ ] EKS LoadBalancer URL에서 접근 가능

### Phase 3: Route 53 설정
- [ ] Hosted Zone 생성
- [ ] Health Check 생성 (로컬, EKS)
- [ ] CloudWatch 알람 설정
- [ ] 가중치 라우팅 설정 (50:50)
- [ ] DNS 전파 확인

### Phase 4: 데이터베이스 복제
- [ ] MySQL Master-Master 복제 설정
- [ ] 복제 테스트 성공
- [ ] 복제 지연 모니터링 설정

### Phase 5: GitOps
- [ ] GitHub 저장소 구조 정리
- [ ] Jenkins 파이프라인 GitOps 통합
- [ ] ArgoCD 설치 (로컬, EKS)
- [ ] ArgoCD 애플리케이션 생성
- [ ] 자동 동기화 동작 확인

### Phase 6: 모니터링
- [ ] Prometheus + Grafana 설치
- [ ] ServiceMonitor 생성
- [ ] Grafana 대시보드 구성
- [ ] 알람 설정

### Phase 7: 프로덕션 전환
- [ ] 점진적 트래픽 전환 (10% → 50%)
- [ ] 장애 조치 시나리오 테스트
- [ ] 정기 유지보수 스크립트 작성
- [ ] 운영 문서 작성

---

## 다음 단계

이 가이드를 완료하면 다음을 구현할 수 있습니다:

1. **고급 모니터링**
   - Jaeger 분산 추적
   - ELK Stack 로그 수집
   - Thanos 멀티 클러스터 메트릭 통합

2. **보안 강화**
   - VPN 또는 AWS Direct Connect
   - Istio Service Mesh (mTLS)
   - Network Policy
   - Sealed Secrets

3. **성능 최적화**
   - Horizontal Pod Autoscaler (HPA)
   - Cluster Autoscaler
   - CDN (CloudFront)
   - Caching 전략

4. **재해 복구**
   - Velero 백업 자동화
   - Multi-Region 배포
   - DR 훈련

---

궁금한 점이나 문제가 발생하면 언제든지 문의하세요! 🚀
