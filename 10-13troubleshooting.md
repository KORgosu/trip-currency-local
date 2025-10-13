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

## 다음 단계

1. ✅ EKS 클러스터 Ingress 설정 완료
2. ⏳ 로컬 클러스터 외부 접근 설정
3. ⏳ Route 53 Health Check 생성
4. ⏳ Route 53 Active-Active 라우팅 (50:50) 설정

**EKS 접속 URL:**
```
http://trip-service-alb-1833853365.ap-northeast-2.elb.amazonaws.com
```

---

## 참고 자료

- [AWS Load Balancer Controller 공식 문서](https://kubernetes-sigs.github.io/aws-load-balancer-controller/)
- [ALB Ingress Annotations](https://kubernetes-sigs.github.io/aws-load-balancer-controller/v2.11/guide/ingress/annotations/)
- [IAM Policy 최신 버전](https://github.com/kubernetes-sigs/aws-load-balancer-controller/blob/main/docs/install/iam_policy.json)
