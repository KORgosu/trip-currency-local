# EKS Ingress 설정 트러블슈팅 (2025-10-13)

## 목차
1. [초기 문제 상황](#초기-문제-상황)
2. [해결 방법 결정: Ingress 선택](#해결-방법-결정-ingress-선택)
3. [트러블슈팅 과정](#트러블슈팅-과정)
4. [최종 해결 방안](#최종-해결-방안)
5. [배운 점](#배운-점)

---

## 초기 문제 상황

### 증상
- EKS 클러스터에 모든 서비스가 정상 배포됨
- Frontend는 LoadBalancer로 외부 접근 가능
- Backend 서비스들은 NodePort 타입
- 브라우저에서 Frontend 접속 시 **502 Bad Gateway 오류** 발생

### 원인 분석
```
프론트엔드: SPA (Single Page Application)
- 브라우저에서 실행
- ConfigMap의 내부 DNS 이름으로 API 호출 시도
  CURRENCY_SERVICE_URL: http://service-currency:8000
  HISTORY_SERVICE_URL: http://service-history:8000
  RANKING_SERVICE_URL: http://service-ranking:8000

문제: 브라우저는 Kubernetes 내부 DNS를 해석할 수 없음
→ service-currency:8000을 찾을 수 없어 502 오류 발생
```

### 검증
```bash
# 클러스터 내부에서는 정상 작동
kubectl exec -n trip-service-prod service-frontend-xxx -- curl http://service-currency:8000/health
# {"data":{"status":"healthy"...}} ✅

# 브라우저에서는 접근 불가
# ERR_NAME_NOT_RESOLVED ❌
```

---

## 해결 방법 결정: Ingress 선택

# 목표 아키텍처
┌─────────────────────────────────────────────────────┐
│              Route 53 (Global DNS)                  │
│           app.trip-service.com                      │
│                                                     │
│  Weighted Routing: 50% Local, 50% EKS              │
│  Health Checks: 양쪽 Ingress 모니터링                │
└───────────────┬─────────────────────────────────────┘
                │
     ┌──────────┴──────────┐
     │                     │
   50% 로컬            50% EKS
     │                     │
     ↓                     ↓

┌────────────────────┐  ┌────────────────────┐
│  로컬 클러스터      │  │  EKS 클러스터       │
│                    │  │                    │
│  ┌──────────────┐  │  │  ┌──────────────┐  │
│  │   Ingress    │  │  │  │   Ingress    │  │
│  │  (MetalLB)   │  │  │  │  (AWS ALB)   │  │
│  └──────┬───────┘  │  │  └──────┬───────┘  │
│         │          │  │         │          │
│    라우팅 규칙       │  │    라우팅 규칙      │
│         │          │  │         │          │
│  ┌──────┴───────┐  │  │  ┌──────┴───────┐  │
│  │ /            │  │  │  │ /            │  │
│  │ /api/v1/*    │  │  │  │ /api/v1/*    │  │
│  └──────┬───────┘  │  │  └──────┬───────┘  │
│         │          │  │         │          │
│  ┌──────▼───────┐  │  │  ┌──────▼───────┐  │
│  │  Services    │  │  │  │  Services    │  │
│  │ (ClusterIP)  │  │  │  │ (ClusterIP)  │  │
│  │              │  │  │  │              │  │
│  │ - Frontend   │  │  │  │ - Frontend   │  │
│  │ - Currency   │  │  │  │ - Currency   │  │
│  │ - History    │  │  │  │ - History    │  │
│  │ - Ranking    │  │  │  │ - Ranking    │  │
│  └──────────────┘  │  │  └──────────────┘  │
└────────────────────┘  └────────────────────┘

### 옵션 1: 각 서비스를 LoadBalancer로 변경 ❌
**단점:**
- 3개의 LoadBalancer 생성 = 높은 비용
- 각 서비스마다 별도 URL 관리 필요
- Route 53 설정 복잡

### 옵션 2: Ingress 사용 ✅
**장점:**
- 단일 ALB로 모든 서비스 제공
- 경로 기반 라우팅 (/api/v1/currencies, /api/v1/history 등)
- 비용 효율적
- Route 53 설정 간편 (단일 엔드포인트)

**결정:** AWS Load Balancer Controller를 활용한 ALB Ingress 사용

---

## 트러블슈팅 과정

### 문제 1: IAM 권한 부족 - DescribeListenerAttributes

#### 오류 메시지
```
AccessDenied: User: arn:aws:sts::716773066105:assumed-role/AmazonEKSLoadBalancerControllerRole
is not authorized to perform: elasticloadbalancing:DescribeListenerAttributes
```

#### 원인
IAM 정책이 v2.6.0으로 오래되어 필요한 권한이 누락됨

#### 해결
```bash
# 1. 최신 정책 다운로드 (v2.11.0)
curl -o iam_policy_new.json https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.11.0/docs/install/iam_policy.json

# 2. 기존 정책 버전 삭제
aws iam delete-policy-version --policy-arn arn:aws:iam::716773066105:policy/AWSLoadBalancerControllerIAMPolicy --version-id v1

# 3. 새 정책 버전 생성
aws iam create-policy-version --policy-arn arn:aws:iam::716773066105:policy/AWSLoadBalancerControllerIAMPolicy \
  --policy-document file://iam_policy_new.json --set-as-default

# 4. Load Balancer Controller 재시작
kubectl rollout restart deployment aws-load-balancer-controller -n kube-system
```

### 문제 2: LoadBalancer가 Internal로 생성됨

#### 증상
```bash
$ aws elbv2 describe-load-balancers
Scheme: internal  # ❌ 외부 접근 불가
```

#### 원인
Service annotation에 `internet-facing` 설정 누락

#### 해결
```bash
kubectl annotate service service-frontend -n trip-service-prod \
  service.beta.kubernetes.io/aws-load-balancer-scheme=internet-facing \
  --overwrite
```

### 문제 3: IAM 권한 부족 - SetRulePriorities

#### 오류 메시지
```
FailedDeployModel: AccessDenied: User is not authorized to perform:
elasticloadbalancing:SetRulePriorities
```

#### 원인
공식 AWS Load Balancer Controller IAM 정책(v2.11.0)에도 `SetRulePriorities` 권한이 누락됨

#### 해결
```bash
# 1. 정책 파일 수정
# iam_policy_latest.json에 SetRulePriorities 추가
{
  "Effect": "Allow",
  "Action": [
    "elasticloadbalancing:SetWebAcl",
    "elasticloadbalancing:ModifyListener",
    "elasticloadbalancing:AddListenerCertificates",
    "elasticloadbalancing:RemoveListenerCertificates",
    "elasticloadbalancing:ModifyRule",
    "elasticloadbalancing:SetRulePriorities"  # 추가
  ],
  "Resource": "*"
}

# 2. 정책 업데이트
aws iam create-policy-version \
  --policy-arn arn:aws:iam::716773066105:policy/AWSLoadBalancerControllerIAMPolicy \
  --policy-document file://iam_policy_latest.json \
  --set-as-default

# 3. Controller 재시작
kubectl rollout restart deployment aws-load-balancer-controller -n kube-system
```

#### 결과
```bash
kubectl describe ingress trip-service-ingress -n trip-service-prod
Events:
  Normal  SuccessfullyReconciled  Successfully reconciled ✅
```

### 문제 4: API 경로 매칭 오류

#### 증상
```bash
$ curl http://ALB_URL/api/v1/currencies
{"detail":"Not Found"}  # 404 오류
```

#### 원인 분석
처음에는 Ingress 경로를 `/currencies`로 설정했으나, 백엔드 서비스의 실제 경로는 `/api/v1/currencies`

**백엔드 FastAPI 라우팅:**
```python
# service-currency/main.py
"""
API 엔드포인트:
- GET /api/v1/currencies/latest
- GET /api/v1/currencies/multiple
- GET /api/v1/currencies/{currency_code}
"""
```

**프론트엔드 API 호출:**
```javascript
// frontend/src/services/api.js
const API_BASE_URL = '/api/v1/currencies';
const RANKING_API_BASE_URL = '/api/v1/rankings';
const HISTORY_API_BASE_URL = '/api/v1/history';
```

#### 해결
Ingress 경로를 백엔드의 실제 경로와 일치시킴

```yaml
# k8s/overlays/eks/ingress.yaml
spec:
  rules:
  - http:
      paths:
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

      - path: /health
        pathType: Prefix
        backend:
          service:
            name: service-currency
            port:
              number: 8000

      - path: /
        pathType: Prefix
        backend:
          service:
            name: service-frontend
            port:
              number: 80
```

#### 검증
```bash
$ curl -s "http://trip-service-alb-1833853365.ap-northeast-2.elb.amazonaws.com/api/v1/currencies/latest"
{
  "data": {
    "base": "KRW",
    "timestamp": 1760336039,
    "rates": {
      "USD": 1424.5014,
      "JPY": 9.2593,
      ...
    }
  },
  "success": true
} ✅
```

---

## 최종 해결 방안

### 아키텍처
```
브라우저
    ↓
Application Load Balancer (ALB)
    ├─ / → service-frontend:80
    ├─ /api/v1/currencies → service-currency:8000
    ├─ /api/v1/history → service-history:8000
    ├─ /api/v1/rankings → service-ranking:8000
    └─ /health → service-currency:8000
```

### 최종 Ingress 설정

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: trip-service-ingress
  namespace: trip-service-prod
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/load-balancer-name: trip-service-alb
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}]'
    alb.ingress.kubernetes.io/healthcheck-path: /health
    alb.ingress.kubernetes.io/backend-protocol: HTTP
spec:
  ingressClassName: alb
  rules:
  - http:
      paths:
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
      - path: /health
        pathType: Prefix
        backend:
          service:
            name: service-currency
            port:
              number: 8000
      - path: /
        pathType: Prefix
        backend:
          service:
            name: service-frontend
            port:
              number: 80
```

### IAM 정책 최종 버전

필수 권한 목록:
- `elasticloadbalancing:DescribeListenerAttributes`
- `elasticloadbalancing:SetRulePriorities`
- 기타 표준 AWS Load Balancer Controller 권한

**정책 버전:** v4 (수동으로 SetRulePriorities 추가)

### 결과 확인

```bash
# 1. Ingress 상태
$ kubectl get ingress -n trip-service-prod
NAME                   CLASS   HOSTS   ADDRESS                                                        PORTS   AGE
trip-service-ingress   alb     *       trip-service-alb-1833853365.ap-northeast-2.elb.amazonaws.com   80      15m

# 2. ALB 상태
$ aws elbv2 describe-load-balancers --query "LoadBalancers[?LoadBalancerName=='trip-service-alb']"
State: active
Scheme: internet-facing ✅

# 3. Target Groups
$ aws elbv2 describe-target-groups
- k8s-tripserv-servicec (Currency)
- k8s-tripserv-servicef (Frontend)
- k8s-tripserv-serviceh (History)
- k8s-tripserv-servicer (Ranking)

# 4. API 테스트
$ curl "http://trip-service-alb-1833853365.ap-northeast-2.elb.amazonaws.com/health"
{"data":{"status":"healthy","service":"service-currency"...}} ✅

$ curl "http://trip-service-alb-1833853365.ap-northeast-2.elb.amazonaws.com/api/v1/currencies/latest"
{"data":{"base":"KRW","rates":{...}}} ✅
```

---

## 배운 점

### 1. SPA의 API 호출 패턴 이해
- SPA는 브라우저에서 실행되므로 Kubernetes 내부 DNS를 사용할 수 없음
- 모든 백엔드 API는 브라우저에서 접근 가능한 URL이어야 함
- Ingress를 통한 단일 진입점이 가장 효율적

### 2. AWS Load Balancer Controller IAM 정책 주의사항
- 공식 정책(v2.11.0)에도 누락된 권한이 있을 수 있음
- `SetRulePriorities` 권한은 다중 경로 라우팅 시 필수
- IAM 정책 업데이트 후 반드시 Pod 재시작 필요

### 3. Ingress 경로 설정 원칙
- 백엔드 서비스의 실제 라우팅 구조를 정확히 파악
- PathType: Prefix vs Exact 차이 이해
- 경로 우선순위: 더 구체적인 경로를 먼저 정의

### 4. 트러블슈팅 접근 방법
1. 클러스터 내부와 외부에서 각각 테스트
2. IAM 권한 오류는 CloudWatch Logs 또는 kubectl events로 확인
3. 단계별로 검증 (Service → Ingress → ALB → Target Group)

### 5. 비용 최적화
- 여러 Service를 LoadBalancer로 만들지 말고 Ingress 사용
- 단일 ALB로 모든 서비스 제공 = 월 $16 절약

---

## 로컬 클러스터 Ingress 설정

### 문제 5: Overlay 구조 파악

#### 상황
- 사용자가 "로컬 클러스터도 prod overlay를 사용한다"고 알림
- 처음에는 `dev` overlay가 로컬용인 줄 알았음
- 실제 구조:
  - `prod` overlay → **로컬 클러스터** (Docker Hub, nginx Ingress)
  - `eks` overlay → **EKS 클러스터** (ECR, ALB Ingress)
  - `dev` overlay → 개발 환경

#### 발견
```bash
k8s/overlays/
├── prod/     → 로컬 클러스터 운영 환경
│   ├── ingress-patch.yaml (구식, 도메인별 분리)
│   └── kustomization.yaml
├── eks/      → AWS EKS 클러스터
│   ├── ingress.yaml (ALB, 최신)
│   └── kustomization.yaml
└── dev/      → 개발 환경
    ├── ingress.yaml (nginx)
    └── kustomization.yaml
```

#### 문제점
1. `prod/kustomization.yaml`에 `ingress-patch.yaml`이 resources에 포함되지 않음
2. `prod/ingress-patch.yaml`이 구식 설정:
   - 도메인별 분리 (trip-service.com, api.trip-service.com, history.trip-service.com)
   - EKS와 경로 구조가 다름

### 문제 6: 서비스 타입 변경 미반영

#### 증상
GitOps 레포지토리에 base 서비스들의 ClusterIP 변경이 반영되지 않음

#### 해결
```bash
# 1. base 서비스들을 ClusterIP로 변경
k8s/base/services/*/service.yaml
- Frontend: LoadBalancer → ClusterIP
- Currency: NodePort → ClusterIP
- History: NodePort → ClusterIP
- Ranking: NodePort → ClusterIP

# 2. prod overlay에 새로운 Ingress 추가
# k8s/overlays/prod/ingress.yaml (EKS와 동일한 경로 구조)
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: trip-service-ingress
  namespace: trip-service-prod
  annotations:
    nginx.ingress.kubernetes.io/cors-allow-origin: "*"
    nginx.ingress.kubernetes.io/cors-allow-methods: "GET, POST, PUT, DELETE, OPTIONS"
    nginx.ingress.kubernetes.io/cors-allow-headers: "Content-Type, Authorization"
spec:
  ingressClassName: nginx
  rules:
  - http:
      paths:
      - path: /api/v1/currencies
        pathType: Prefix
        backend:
          service:
            name: service-currency
            port:
              number: 8000
      # ... (history, rankings, health, frontend)

# 3. kustomization.yaml 업데이트
resources:
- ../../base
- ingress.yaml  # 추가
```

#### GitOps Push
```bash
# 애플리케이션 레포
git add k8s/overlays/prod/
git commit -m "feat: Update prod overlay Ingress for local cluster"
git push

# GitOps 레포
cp k8s/overlays/prod/* ../trip-currency-local-gitops/k8s/overlays/prod/
cd ../trip-currency-local-gitops
git add k8s/overlays/prod/
git commit -m "feat: Add nginx Ingress for prod overlay (local cluster)"
git push
```

#### 충돌 해결
Jenkins가 계속 이미지 태그를 업데이트하여 충돌 발생
```bash
# GitOps 레포에서 반복적인 충돌
# prod-59 → prod-60 → latest

# 해결: 원격 버전 선택
git pull --rebase
git checkout --theirs k8s/overlays/prod/kustomization.yaml
git add k8s/overlays/prod/kustomization.yaml
git rebase --continue
git push
```

### 문제 7: nginx-ingress-controller 미설치

#### 증상
로컬 클러스터에서 `kubectl get pods -n ingress-nginx` 실행 시 namespace 없음

#### 해결
```bash
# Helm으로 설치 (사용자가 수행)
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
helm install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx --create-namespace
```

#### 확인
```bash
# Pod 상태
$ kubectl get pods -n ingress-nginx
NAME                                        READY   STATUS    RESTARTS   AGE
ingress-nginx-controller-7d8cffd99c-f5hdp   1/1     Running   0          53s

# Service 및 MetalLB External IP
$ kubectl get svc -n ingress-nginx
NAME                                 TYPE           CLUSTER-IP      EXTERNAL-IP       PORT(S)
ingress-nginx-controller             LoadBalancer   10.106.151.85   192.168.200.200   80:30152/TCP,443:31210/TCP
ingress-nginx-controller-admission   ClusterIP      10.97.105.255   <none>            443/TCP

# Ingress 상태
$ kubectl get ingress -n trip-service-prod
NAME                   CLASS   HOSTS   ADDRESS           PORTS   AGE
trip-service-ingress   nginx   *       192.168.200.200   80      18d

# Ingress 상세 정보
$ kubectl describe ingress trip-service-ingress -n trip-service-prod
Rules:
  Host        Path  Backends
  ----        ----  --------
  *
              /api/v1/currencies   service-currency:8000 (10.244.0.249:8000,10.244.0.254:8000,10.244.0.3:8000)
              /api/v1/history      service-history:8000 (10.244.0.250:8000,10.244.0.2:8000,10.244.0.4:8000)
              /api/v1/rankings     service-ranking:8000 (10.244.0.251:8000,10.244.0.5:8000,10.244.0.6:8000)
              /health              service-currency:8000 (...)
              /                    service-frontend:80 (...)
```

### 문제 8: rewrite-target으로 인한 404 오류

#### 증상
```bash
# 프론트엔드는 접속 가능
http://192.168.200.200 ✅

# API는 404 오류
curl http://192.168.200.200/health
{"detail":"Not Found"} ❌

curl http://192.168.200.200/api/v1/currencies/latest
{"detail":"Not Found"} ❌
```

#### 원인 분석
nginx `rewrite-target: /` annotation이 경로를 잘못 변환:

```
요청: http://192.168.200.200/api/v1/currencies/latest
  ↓ nginx rewrite-target: /
백엔드로 전달: http://service-currency:8000/latest ❌

실제 백엔드 경로: /api/v1/currencies/latest ✅
```

백엔드 서비스는 `/api/v1/*` 경로를 기대하는데, nginx가 경로를 `/`로 변환해버림

#### 해결
`rewrite-target` annotation 제거:

```yaml
# k8s/overlays/prod/ingress.yaml
metadata:
  annotations:
    # nginx.ingress.kubernetes.io/rewrite-target: /  # 제거
    nginx.ingress.kubernetes.io/cors-allow-origin: "*"
    nginx.ingress.kubernetes.io/cors-allow-methods: "GET, POST, PUT, DELETE, OPTIONS"
    nginx.ingress.kubernetes.io/cors-allow-headers: "Content-Type, Authorization"
```

#### Push 및 ArgoCD 동기화
```bash
# 애플리케이션 레포
git add k8s/overlays/prod/ingress.yaml
git commit -m "fix: Remove rewrite-target annotation from prod Ingress"
git push

# GitOps 레포
cp k8s/overlays/prod/ingress.yaml ../trip-currency-local-gitops/k8s/overlays/prod/
cd ../trip-currency-local-gitops
git add k8s/overlays/prod/ingress.yaml
git commit -m "fix: Remove rewrite-target annotation from prod Ingress"
git push

# 로컬 클러스터에서 ArgoCD 동기화 대기 (1-3분)
# 또는 수동 동기화
argocd app sync trip-service-prod
```

#### 검증 결과
```bash
# Ingress 업데이트 확인
$ kubectl describe ingress trip-service-ingress -n trip-service-prod | grep rewrite
# (출력 없음) ✅ rewrite-target이 제거됨

# Health API 테스트
$ curl http://192.168.200.200/health
{
  "data": {
    "status": "healthy",
    "service": "service-currency",
    "version": "1.0.0",
    "timestamp": "2025-10-13T07:12:39.986576Z",
    "checks": {
      "database": "healthy",
      "redis": "healthy",
      "kafka": "healthy"
    }
  },
  "success": true
} ✅

# Currency API 테스트
$ curl http://192.168.200.200/api/v1/currencies/latest
{
  "data": {
    "base": "KRW",
    "timestamp": 1760339570,
    "rates": {
      "USD": 1424.5014,
      "JPY": 9.2593,
      "EUR": 1642.0361,
      ...
    },
    "source": "redis_cache",
    "cache_hit": true,
    "total_currencies": 10
  },
  "success": true
} ✅
```

**결과:** rewrite-target 제거 후 모든 API가 정상 작동!

---

## 최종 아키텍처

### 전체 구조
```
                  Route 53 (Global DNS)
                  app.trip-service.com
                  Weighted Routing: 50:50
                           │
          ┌────────────────┴────────────────┐
          │                                 │
       50% 로컬                          50% EKS
          │                                 │
          ↓                                 ↓
┌─────────────────────┐         ┌─────────────────────┐
│  로컬 클러스터        │         │  EKS 클러스터        │
│  (운영 PC)          │         │  (AWS Cloud)        │
│                     │         │                     │
│  Ingress            │         │  Ingress            │
│  192.168.200.200    │         │  ALB (AWS)          │
│  (MetalLB)          │         │  internet-facing    │
│  nginx class        │         │  alb class          │
│                     │         │                     │
│  Services:          │         │  Services:          │
│  - ClusterIP        │         │  - ClusterIP        │
│  - Frontend x3      │         │  - Frontend x3      │
│  - Currency x3      │         │  - Currency x10     │
│  - History x3       │         │  - History x8       │
│  - Ranking x3       │         │  - Ranking x2       │
│                     │         │                     │
│  Images:            │         │  Images:            │
│  - Docker Hub       │         │  - ECR              │
│  - korgosu/*:latest │         │  - 716773066105.dkr │
│                     │         │    .ecr.../*:latest │
└─────────────────────┘         └─────────────────────┘

GitOps Repository: trip-currency-local-gitops
├── k8s/base/           (공통 베이스)
│   ├── services/       (모두 ClusterIP)
│   └── deployments/
│
├── k8s/overlays/prod/  (로컬 클러스터)
│   ├── ingress.yaml    (nginx)
│   └── kustomization.yaml (Docker Hub)
│
└── k8s/overlays/eks/   (EKS 클러스터)
    ├── ingress.yaml    (ALB)
    └── kustomization.yaml (ECR)
```

### 환경별 차이점

| 항목 | 로컬 클러스터 | EKS 클러스터 |
|------|--------------|-------------|
| **Overlay** | `k8s/overlays/prod` | `k8s/overlays/eks` |
| **Namespace** | trip-service-prod | trip-service-prod |
| **kubectl Context** | (운영 PC) | eks-prod |
| **Ingress Class** | nginx | alb |
| **LoadBalancer** | MetalLB | AWS ALB |
| **External IP** | 192.168.200.200 | trip-service-alb-1833853365.ap-northeast-2.elb.amazonaws.com |
| **이미지 저장소** | Docker Hub | AWS ECR (Account: 716773066105) |
| **이미지 형식** | korgosu/service-*:latest | 716773066105.dkr.ecr.ap-northeast-2.amazonaws.com/service-*:latest |
| **배포 방식** | ArgoCD (GitOps) | kubectl apply -k overlays/eks |
| **Health Check 경로** | http://192.168.200.200/health | http://trip-service-alb-***.elb.amazonaws.com/health |

### EKS 클러스터 overlay 사용 확인

```bash
# 1. 현재 컨텍스트 확인
$ kubectl config current-context
eks-prod ✅

# 2. Ingress Class 확인
$ kubectl get ingress -n trip-service-prod
NAME                   CLASS   HOSTS   ADDRESS
trip-service-ingress   alb     *       trip-service-alb-1833853365... ✅

# 3. 이미지 확인 (ECR 사용)
$ kubectl get deployment service-frontend -n trip-service-prod -o jsonpath='{.spec.template.spec.containers[0].image}'
716773066105.dkr.ecr.ap-northeast-2.amazonaws.com/service-frontend:latest ✅

$ kubectl get deployment service-currency -n trip-service-prod -o jsonpath='{.spec.template.spec.containers[0].image}'
716773066105.dkr.ecr.ap-northeast-2.amazonaws.com/service-currency:latest ✅
```

**결론:** EKS 클러스터는 `overlays/eks` 설정을 정확히 사용하고 있음!

### 공통 라우팅 규칙
양쪽 클러스터 모두 동일한 API 경로 사용:
```
/ → service-frontend:80
/api/v1/currencies → service-currency:8000
/api/v1/history → service-history:8000
/api/v1/rankings → service-ranking:8000
/health → service-currency:8000
```

---

## 완료된 단계

1. ✅ EKS 클러스터 Ingress 설정 완료
2. ✅ 로컬 클러스터 overlay 구조 파악 및 수정
3. ✅ base 서비스들을 ClusterIP로 변경
4. ✅ prod overlay Ingress 생성 (nginx)
5. ✅ GitOps 레포지토리 업데이트
6. ✅ nginx-ingress-controller 설치 (로컬)
7. ✅ MetalLB External IP 할당 확인 (192.168.200.200)
8. ✅ rewrite-target 이슈 발견 및 수정
9. ✅ 로컬 클러스터 API 접속 테스트 완료
10. ⏳ Route 53 Health Check 생성
11. ⏳ Route 53 Active-Active 라우팅 (50:50) 설정

**접속 URL (정상 작동):**
- EKS: `http://trip-service-alb-1833853365.ap-northeast-2.elb.amazonaws.com`
- 로컬: `http://192.168.200.200`

**양쪽 클러스터 모두 동일한 API 경로로 접근 가능:**
- 프론트엔드: `/`
- Health Check: `/health`
- Currency API: `/api/v1/currencies/latest`
- History API: `/api/v1/history/*`
- Ranking API: `/api/v1/rankings/*`

---

## 추가 배운 점

### 6. Overlay 구조 설계
- 환경별로 명확한 overlay 분리 필요
- overlay 이름과 실제 사용처가 다를 수 있음 (prod ≠ production cloud)
- 프로젝트 초기에 overlay 구조를 문서화하는 것이 중요

### 7. nginx Ingress와 ALB Ingress 차이
- nginx: `rewrite-target`, `use-regex` 등 nginx 전용 annotation
- ALB: `target-type`, `scheme` 등 AWS 전용 annotation
- PathType: ALB는 Prefix만 지원, nginx는 ImplementationSpecific 사용 가능

### 8. GitOps와 CI/CD 통합
- Jenkins가 지속적으로 이미지 태그 업데이트
- GitOps 레포 충돌 시 원격 버전(최신 이미지)을 선택하는 것이 안전
- ArgoCD 자동 동기화 간격 고려 필요 (보통 3분)

### 9. rewrite-target 주의사항
- rewrite-target은 경로를 변환하므로 신중하게 사용
- 백엔드가 `/api/v1/*` 경로를 기대한다면 rewrite 불필요
- 프론트엔드와 백엔드가 동일한 경로 구조를 사용하는 것이 좋음

---

## 참고 자료

- [AWS Load Balancer Controller 공식 문서](https://kubernetes-sigs.github.io/aws-load-balancer-controller/)
- [ALB Ingress Annotations](https://kubernetes-sigs.github.io/aws-load-balancer-controller/v2.11/guide/ingress/annotations/)
- [nginx Ingress Controller 공식 문서](https://kubernetes.github.io/ingress-nginx/)
- [nginx Ingress Annotations](https://kubernetes.github.io/ingress-nginx/user-guide/nginx-configuration/annotations/)
- [MetalLB 공식 문서](https://metallb.universe.tf/)
- [IAM Policy 최신 버전](https://github.com/kubernetes-sigs/aws-load-balancer-controller/blob/main/docs/install/iam_policy.json)
