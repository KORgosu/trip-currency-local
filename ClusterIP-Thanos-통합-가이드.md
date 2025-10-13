# ClusterIP + Thanos 하이브리드 클라우드 모니터링 통합 가이드

이 가이드는 로컬 Kubernetes와 EKS 클러스터를 하이브리드 환경으로 운영하면서, Thanos를 사용한 통합 모니터링 시스템을 구축하는 완전한 가이드입니다.

---

## 📋 목차

1. [개요](#1-개요)
2. [아키텍처](#2-아키텍처)
3. [사전 준비](#3-사전-준비)
4. [로컬 환경 설정](#4-로컬-환경-설정)
5. [Kubernetes 클러스터 설정](#5-kubernetes-클러스터-설정)
6. [EKS 클러스터 설정](#6-eks-클러스터-설정)
7. [Thanos 통합](#7-thanos-통합)
8. [Route 53 설정](#8-route-53-설정)
9. [검증 및 테스트](#9-검증-및-테스트)
10. [트러블슈팅](#10-트러블슈팅)

---

## 1. 개요

### 1-1. 변경 사항 요약

#### ❌ 이전 (NodePort 방식)
```yaml
서비스 타입:
- Frontend: LoadBalancer
- Currency: NodePort 30001
- History: NodePort 30003
- Ranking: NodePort 30002

문제점:
- 브라우저에서 내부 DNS 접근 불가
- 프로덕션 부적합
- 보안 취약
- 모니터링 복잡
```

#### ✅ 변경 후 (ClusterIP + Ingress + Thanos)
```yaml
서비스 타입:
- 모든 서비스: ClusterIP (내부 전용)

외부 접근:
- Ingress로 HTTP 라우팅

모니터링:
- Thanos로 멀티 클러스터 통합
- 로컬 PC에서 통합 대시보드

장점:
- ✅ 보안 강화
- ✅ 비용 절감
- ✅ 통합 모니터링
- ✅ 프로덕션 준비 완료
```

### 1-2. 목표

- [x] 모든 서비스를 ClusterIP로 변경
- [x] Ingress를 통한 외부 접근
- [x] Thanos를 사용한 멀티 클러스터 모니터링
- [x] 완전 무료 구성 (로컬 리소스 활용)
- [x] Route 53을 통한 트래픽 분산

---

## 2. 아키텍처

### 2-1. 전체 아키텍처

```
┌─────────────────────────────────────────────────────────────────┐
│                      Route 53 (Global DNS)                      │
│                   app.trip-service.com                          │
│                                                                 │
│  Weighted Routing: 50% Local, 50% EKS                         │
│  Failover: 자동 장애 조치                                       │
└──────────────┬──────────────────────────────┬──────────────────┘
               │                              │
         50% Local                        50% EKS
               │                              │
               ↓                              ↓
┌──────────────────────────┐     ┌──────────────────────────┐
│   로컬 Kubernetes         │     │   EKS Kubernetes         │
│                          │     │                          │
│  ┌────────────────────┐  │     │  ┌────────────────────┐  │
│  │  Ingress (Nginx)   │  │     │  │  Ingress (Nginx)   │  │
│  │  MetalLB          │  │     │  │  AWS ALB          │  │
│  └────────┬───────────┘  │     │  └────────┬───────────┘  │
│           │              │     │           │              │
│     HTTP Routing         │     │     HTTP Routing         │
│           │              │     │           │              │
│  ┌────────▼───────────┐  │     │  ┌────────▼───────────┐  │
│  │  Services          │  │     │  │  Services          │  │
│  │  (ClusterIP)       │  │     │  │  (ClusterIP)       │  │
│  │                    │  │     │  │                    │  │
│  │  - Frontend        │  │     │  │  - Frontend        │  │
│  │  - Currency        │  │     │  │  - Currency        │  │
│  │  - History         │  │     │  │  - History         │  │
│  │  - Ranking         │  │     │  │  - Ranking         │  │
│  └────────────────────┘  │     │  └────────────────────┘  │
│                          │     │                          │
│  ┌────────────────────┐  │     │  ┌────────────────────┐  │
│  │  Prometheus        │  │     │  │  Prometheus        │  │
│  │  + Thanos Sidecar  │  │     │  │  + Thanos Sidecar  │  │
│  │  (NodePort 30901)  │  │     │  │  (LoadBalancer)    │  │
│  └────────┬───────────┘  │     │  └────────┬───────────┘  │
│           │              │     │           │              │
│      메트릭 수집          │     │      메트릭 수집          │
└───────────┼──────────────┘     └───────────┼──────────────┘
            │                                │
            └────────────┬───────────────────┘
                         │
                         ↓
            ┌────────────────────────┐
            │    로컬 PC (무료)       │
            │                        │
            │  ┌──────────────────┐  │
            │  │  Thanos Query    │  │ ← 통합 쿼리
            │  │  (10902)         │  │
            │  └────────┬─────────┘  │
            │           │            │
            │  ┌────────▼─────────┐  │
            │  │  Grafana         │  │ ← 통합 대시보드
            │  │  (3000)          │  │
            │  └──────────────────┘  │
            │                        │
            │  ┌──────────────────┐  │
            │  │  MinIO (S3)      │  │ ← 장기 저장
            │  │  (9000/9001)     │  │
            │  └──────────────────┘  │
            └────────────────────────┘
```

### 2-2. 트래픽 흐름

#### 사용자 → 애플리케이션
```
1. 사용자 브라우저
   ↓
2. Route 53 (DNS)
   - 50% → 로컬 Ingress IP
   - 50% → EKS Ingress URL
   ↓
3. Ingress Controller
   - /api/v1/currencies → service-currency:8000
   - /api/v1/history → service-history:8000
   - / → service-frontend:80
   ↓
4. ClusterIP Service
   ↓
5. Pod
```

#### 모니터링 → Thanos
```
1. 각 클러스터의 Prometheus
   - 메트릭 수집 (15초 간격)
   - Thanos Sidecar에 전달
   ↓
2. Thanos Sidecar
   - gRPC로 메트릭 제공
   - MinIO에 장기 저장
   ↓
3. 로컬 PC Thanos Query
   - 두 클러스터 메트릭 통합
   ↓
4. Grafana
   - 통합 대시보드 표시
```

---

## 3. 사전 준비

### 3-1. 필수 도구 확인

```powershell
# 버전 확인
kubectl version --client
helm version
docker --version

# 필요한 경우 설치
choco install kubernetes-helm -y
choco install kubernetes-cli -y
```

### 3-2. 클러스터 컨텍스트 확인

```powershell
# 클러스터 목록 확인
kubectl config get-contexts

# 출력 예시:
# CURRENT   NAME                    CLUSTER
# *         kind-trip-service       kind-trip-service
#           arn:aws:eks:...         trip-service-cluster

# 컨텍스트 전환
kubectl config use-context kind-trip-service-local  # 로컬
kubectl config use-context arn:aws:eks:ap-northeast-2:xxxxx:cluster/trip-service-cluster  # EKS
```

### 3-3. Helm 저장소 추가

```powershell
# Prometheus Community Charts
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

# Ingress Nginx
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx

# 업데이트
helm repo update
```

---

## 4. 로컬 환경 설정

### 4-1. MinIO 및 Thanos 시작

```powershell
# monitoring 디렉토리로 이동
cd monitoring

# MinIO, Thanos Query, Thanos Store 시작
docker-compose up -d minio thanos-query thanos-store

# 상태 확인
docker-compose ps

# MinIO 웹 콘솔 접속 (버킷 생성)
# http://localhost:9001
# Username: admin
# Password: password123

# 버킷 "thanos" 생성 (Web UI에서)
```

**MinIO 버킷 생성 (CLI 방식):**

```powershell
# MinIO 클라이언트 설치 (선택사항)
choco install minio-client -y

# MinIO 설정
mc alias set myminio http://localhost:9000 admin password123

# 버킷 생성
mc mb myminio/thanos

# 확인
mc ls myminio
```

### 4-2. Grafana Datasource 확인

```powershell
# Grafana 재시작 (새 설정 적용)
docker-compose restart grafana

# Grafana 접속
# http://localhost:3000
# Username: admin
# Password: admin123

# Configuration → Data Sources에서 Thanos 확인
```

---

## 5. Kubernetes 클러스터 설정 (로컬)

### 5-1. Ingress Controller 설치

```powershell
# 로컬 클러스터로 전환
kubectl config use-context kind-trip-service-local

# Nginx Ingress Controller 설치 (Kind용)
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.9.0/deploy/static/provider/kind/deploy.yaml

# 설치 확인
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=90s

# Ingress Controller Service 확인
kubectl get service -n ingress-nginx
```

### 5-2. Prometheus + Thanos Sidecar 설치

```powershell
# monitoring 네임스페이스 생성
kubectl create namespace monitoring

# Thanos Object Storage Secret 생성
# MinIO 엔드포인트를 로컬 PC IP로 변경
$LOCAL_IP = (Get-NetIPAddress -AddressFamily IPv4 -InterfaceAlias "Ethernet*" | Select-Object -First 1).IPAddress

# Secret YAML 생성
@"
apiVersion: v1
kind: Secret
metadata:
  name: thanos-objstore-config
  namespace: monitoring
type: Opaque
stringData:
  thanos.yaml: |
    type: S3
    config:
      bucket: "thanos"
      endpoint: "${LOCAL_IP}:9000"
      access_key: "admin"
      secret_key: "password123"
      insecure: true
"@ | kubectl apply -f -

# Prometheus + Thanos 설치
helm install prometheus prometheus-community/kube-prometheus-stack \
  -f k8s/base/monitoring/prometheus-thanos-values.yaml \
  -n monitoring

# 설치 확인
kubectl get pods -n monitoring

# Thanos Sidecar Service 배포
kubectl apply -f k8s/base/monitoring/thanos-sidecar-service.yaml
```

### 5-3. 서비스 배포 (ClusterIP)

```powershell
# 애플리케이션 배포
kubectl apply -k k8s/overlays/dev/

# 배포 확인
kubectl get pods -n trip-service-dev
kubectl get services -n trip-service-dev
kubectl get ingress -n trip-service-dev

# 모든 서비스가 ClusterIP인지 확인
kubectl get service -n trip-service-dev -o wide
```

### 5-4. Ingress URL 확인

```powershell
# Ingress LoadBalancer IP 확인 (MetalLB)
kubectl get service ingress-nginx-controller -n ingress-nginx

# 출력 예시:
# NAME                       TYPE           EXTERNAL-IP      PORT(S)
# ingress-nginx-controller   LoadBalancer   192.168.200.10   80:xxxxx/TCP

$LOCAL_INGRESS_IP = kubectl get service ingress-nginx-controller -n ingress-nginx -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
echo "Local Ingress IP: $LOCAL_INGRESS_IP"
```

### 5-5. hosts 파일 설정 (테스트용)

```powershell
# hosts 파일 편집 (관리자 권한 필요)
notepad C:\Windows\System32\drivers\etc\hosts

# 추가:
# 192.168.200.10    local.trip-service.com

# 브라우저 테스트
Start-Process "http://local.trip-service.com"
```

---

## 6. EKS 클러스터 설정

### 6-1. EKS 클러스터로 전환

```powershell
# EKS 클러스터 컨텍스트 전환
kubectl config use-context arn:aws:eks:ap-northeast-2:xxxxx:cluster/trip-service-cluster

# 클러스터 확인
kubectl get nodes
```

### 6-2. Ingress Controller 설치 (EKS)

```powershell
# AWS Load Balancer Controller 설치 (EKS-배포-실습-가이드.md 참고)
# 또는 Nginx Ingress Controller 설치

kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.9.0/deploy/static/provider/aws/deploy.yaml

# 설치 확인
kubectl get pods -n ingress-nginx
kubectl get service -n ingress-nginx
```

### 6-3. Prometheus + Thanos Sidecar 설치 (EKS)

```powershell
# monitoring 네임스페이스 생성
kubectl create namespace monitoring

# Thanos Object Storage Secret 생성
# EKS에서는 로컬 PC MinIO로 접근 (VPN 필요)
# 또는 S3 사용

# S3 사용 (권장)
@"
apiVersion: v1
kind: Secret
metadata:
  name: thanos-objstore-config
  namespace: monitoring
type: Opaque
stringData:
  thanos.yaml: |
    type: S3
    config:
      bucket: "thanos-trip-service"
      endpoint: "s3.ap-northeast-2.amazonaws.com"
      region: "ap-northeast-2"
"@ | kubectl apply -f -

# Prometheus + Thanos 설치
helm install prometheus prometheus-community/kube-prometheus-stack \
  -f k8s/base/monitoring/prometheus-thanos-values.yaml \
  -n monitoring

# Thanos Sidecar Service 배포 (LoadBalancer로)
@"
apiVersion: v1
kind: Service
metadata:
  name: thanos-sidecar
  namespace: monitoring
spec:
  type: LoadBalancer
  ports:
  - name: grpc
    port: 10901
    targetPort: 10901
  - name: http
    port: 10902
    targetPort: 10902
  selector:
    app.kubernetes.io/name: prometheus
    prometheus: kube-prometheus-stack-prometheus
"@ | kubectl apply -f -

# LoadBalancer URL 확인
kubectl get service thanos-sidecar -n monitoring
```

### 6-4. 애플리케이션 배포 (EKS)

```powershell
# Account ID 확인
$AWS_ACCOUNT_ID = aws sts get-caller-identity --query Account --output text

# kustomization.yaml 업데이트
cd k8s/overlays/eks
(Get-Content kustomization.yaml) -replace '\$\{AWS_ACCOUNT_ID\}', $AWS_ACCOUNT_ID | Set-Content kustomization.yaml

# 배포
kubectl apply -k .

# 확인
kubectl get pods -n trip-service-prod
kubectl get services -n trip-service-prod
kubectl get ingress -n trip-service-prod
```

---

## 7. Thanos 통합

### 7-1. Thanos Query 설정 업데이트

```powershell
# 로컬 PC에서

# EKS Thanos Sidecar URL 확인
kubectl config use-context arn:aws:eks:ap-northeast-2:xxxxx:cluster/trip-service-cluster
$EKS_THANOS_URL = kubectl get service thanos-sidecar -n monitoring -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'

echo "EKS Thanos URL: $EKS_THANOS_URL"

# docker-compose.yml 업데이트
cd monitoring

# thanos-query 설정 수정
notepad docker-compose.yml

# 다음 줄의 주석 해제 및 URL 업데이트:
# - '--store=<EKS_THANOS_SIDECAR_URL>:10901'
# 예: - '--store=abc123.elb.amazonaws.com:10901'

# Thanos Query 재시작
docker-compose restart thanos-query

# 로그 확인
docker-compose logs -f thanos-query
```

### 7-2. Grafana에서 확인

```powershell
# Grafana 접속
# http://localhost:3000

# Explore → Thanos 데이터소스 선택

# 쿼리 테스트:
up

# 라벨로 클러스터 구분 확인:
up{cluster="kind-trip-service-local"}
up{cluster="eks-trip-service"}

# 서비스 메트릭 확인:
http_requests_total{service="service-currency"}
```

---

## 8. Route 53 설정

### 8-1. Health Check 생성

```powershell
# 로컬 Ingress Health Check
$LOCAL_HEALTH_CHECK = aws route53 create-health-check `
  --health-check-config IPAddress="$LOCAL_INGRESS_IP",Port=80,Type="HTTP",ResourcePath="/api/v1/currencies/health" `
  --query "HealthCheck.Id" `
  --output text

# EKS Ingress Health Check
$EKS_INGRESS_URL = kubectl get ingress trip-service-ingress -n trip-service-prod -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'

$EKS_HEALTH_CHECK = aws route53 create-health-check `
  --health-check-config FullyQualifiedDomainName="$EKS_INGRESS_URL",Port=80,Type="HTTP",ResourcePath="/api/v1/currencies/health" `
  --query "HealthCheck.Id" `
  --output text

echo "Local Health Check: $LOCAL_HEALTH_CHECK"
echo "EKS Health Check: $EKS_HEALTH_CHECK"
```

### 8-2. 가중치 라우팅 설정

```powershell
$HOSTED_ZONE_ID = "YOUR_HOSTED_ZONE_ID"

# 로컬 클러스터 A 레코드 (50%)
$changeLocal = @{
  Changes = @(
    @{
      Action = "CREATE"
      ResourceRecordSet = @{
        Name = "app.trip-service.com"
        Type = "A"
        SetIdentifier = "Local-Cluster"
        Weight = 50
        HealthCheckId = $LOCAL_HEALTH_CHECK
        TTL = 60
        ResourceRecords = @(
          @{ Value = $LOCAL_INGRESS_IP }
        )
      }
    }
  )
} | ConvertTo-Json -Depth 10

aws route53 change-resource-record-sets `
  --hosted-zone-id $HOSTED_ZONE_ID `
  --change-batch $changeLocal

# EKS 클러스터 CNAME 레코드 (50%)
$changeEKS = @{
  Changes = @(
    @{
      Action = "CREATE"
      ResourceRecordSet = @{
        Name = "app.trip-service.com"
        Type = "CNAME"
        SetIdentifier = "EKS-Cluster"
        Weight = 50
        HealthCheckId = $EKS_HEALTH_CHECK
        TTL = 60
        ResourceRecords = @(
          @{ Value = $EKS_INGRESS_URL }
        )
      }
    }
  )
} | ConvertTo-Json -Depth 10

aws route53 change-resource-record-sets `
  --hosted-zone-id $HOSTED_ZONE_ID `
  --change-batch $changeEKS
```

---

## 9. 검증 및 테스트

### 9-1. 서비스 접근 테스트

```powershell
# DNS 전파 확인
nslookup app.trip-service.com

# 웹 브라우저 테스트
Start-Process "http://app.trip-service.com"

# API 테스트
curl http://app.trip-service.com/api/v1/currencies
curl http://app.trip-service.com/api/v1/history
curl http://app.trip-service.com/api/v1/rankings

# 여러 번 요청하여 로컬/EKS 번갈아 응답하는지 확인
for ($i=1; $i -le 10; $i++) {
    curl http://app.trip-service.com/api/v1/currencies -UseBasicParsing | Select-Object -ExpandProperty Headers
    Start-Sleep -Seconds 1
}
```

### 9-2. Thanos 통합 확인

```powershell
# Thanos Query 접속
Start-Process "http://localhost:10902"

# Stores 확인 (로컬 + EKS 모두 표시되어야 함)
# http://localhost:10902/stores

# Grafana 대시보드 확인
Start-Process "http://localhost:3000"

# Explore에서 쿼리:
sum(up) by (cluster)
# 결과: kind-trip-service-local, eks-trip-service

rate(http_requests_total[5m])
# 두 클러스터 메트릭 통합 표시
```

### 9-3. ClusterIP 확인

```powershell
# 로컬 클러스터
kubectl config use-context kind-trip-service-local
kubectl get services -n trip-service-dev

# 모두 ClusterIP여야 함:
# service-frontend    ClusterIP   10.96.x.x
# service-currency    ClusterIP   10.96.x.x
# service-history     ClusterIP   10.96.x.x
# service-ranking     ClusterIP   10.96.x.x

# EKS 클러스터
kubectl config use-context arn:aws:eks:ap-northeast-2:xxxxx:cluster/trip-service-cluster
kubectl get services -n trip-service-prod

# 모두 ClusterIP여야 함
```

---

## 10. 트러블슈팅

### 10-1. Ingress 접근 불가

**증상:**
```
502 Bad Gateway
Service Unavailable
```

**해결:**
```powershell
# Ingress Controller 상태 확인
kubectl get pods -n ingress-nginx
kubectl logs -n ingress-nginx deployment/ingress-nginx-controller

# 서비스 Endpoint 확인
kubectl get endpoints service-currency -n trip-service-dev

# Ingress 설정 확인
kubectl describe ingress trip-service-ingress -n trip-service-dev

# Pod 상태 확인
kubectl get pods -n trip-service-dev
```

### 10-2. Thanos Query에서 클러스터 안 보임

**증상:**
```
Thanos Query Stores에 클러스터가 표시되지 않음
```

**해결:**
```powershell
# Thanos Sidecar gRPC 포트 확인
kubectl get service thanos-sidecar -n monitoring

# 로컬: NodePort 30901이 열려있는지
# EKS: LoadBalancer가 정상인지

# 로컬에서 테스트
telnet localhost 30901

# Thanos Query 로그 확인
docker-compose logs thanos-query

# Store 주소가 올바른지 확인
docker-compose exec thanos-query /bin/sh
# wget -O- http://host.docker.internal:30901/metrics
```

### 10-3. Grafana에 메트릭 안 보임

**증상:**
```
No data
Query returned empty result
```

**해결:**
```powershell
# Thanos Query 상태 확인
curl http://localhost:10902/api/v1/query?query=up

# Prometheus 직접 확인
curl http://localhost:9090/api/v1/query?query=up

# Grafana Datasource 테스트
# http://localhost:3000/datasources
# Thanos → Test 버튼 클릭

# 시간 범위 확인 (Grafana 우측 상단)
```

### 10-4. MinIO 연결 실패

**증상:**
```
Thanos Store: cannot access bucket
```

**해결:**
```powershell
# MinIO 상태 확인
docker-compose ps minio

# MinIO 로그 확인
docker-compose logs minio

# 버킷 존재 확인
mc ls myminio/thanos

# Secret 설정 확인
kubectl get secret thanos-objstore-config -n monitoring -o yaml
```

---

## 11. 비용 분석

### 11-1. 총 비용

| 항목 | 비용 | 설명 |
|------|------|------|
| **MinIO** | $0 | 로컬 Docker |
| **Thanos Query** | $0 | 로컬 Docker |
| **Grafana** | $0 | 로컬 Docker |
| **로컬 Ingress** | $0 | MetalLB (무료) |
| **EKS Ingress** | $18/월 | AWS ALB 1개 |
| **EKS Prometheus** | $0 | 기존 노드 사용 |
| **Route 53** | $0.50/월 | Hosted Zone |
| **Total** | **$18.50/월** | |

### 11-2. 이전 vs 현재 비교

| 항목 | 이전 (NodePort) | 현재 (ClusterIP + Thanos) | 절감 |
|------|----------------|-------------------------|------|
| EKS LoadBalancer | $72 (4개) | $18 (1개) | -$54 |
| 보안 | 낮음 | 높음 | ✅ |
| 모니터링 | 분산 | 통합 | ✅ |
| 관리 복잡도 | 높음 | 중간 | ✅ |

---

## 12. 다음 단계

### 12-1. 선택사항 개선

- [ ] SSL/TLS 인증서 적용 (Let's Encrypt 또는 ACM)
- [ ] HPA (Horizontal Pod Autoscaler) 설정
- [ ] Network Policy 적용 (보안 강화)
- [ ] Istio 서비스 메시 구축
- [ ] ArgoCD GitOps 배포
- [ ] Velero 백업 설정

### 12-2. 모니터링 강화

- [ ] 커스텀 Grafana 대시보드 생성
- [ ] Alertmanager 알람 규칙 설정
- [ ] Jaeger 분산 추적 설정
- [ ] Loki 로그 수집 설정

### 12-3. 고가용성

- [ ] 클러스터 Autoscaler 설정
- [ ] Pod Disruption Budget 설정
- [ ] Multi-AZ 배포 (EKS)
- [ ] 재해 복구 계획 수립

---

## 13. 참고 자료

- [Kubernetes Ingress 공식 문서](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [Thanos 공식 문서](https://thanos.io/)
- [MinIO 공식 문서](https://min.io/docs/)
- [Prometheus Operator](https://prometheus-operator.dev/)
- [AWS Route 53](https://docs.aws.amazon.com/route53/)

---

## 14. FAQ

### Q1: ClusterIP로 변경하면 개발 시 불편하지 않나요?

**A:** 로컬 개발 시 `kubectl port-forward`를 사용할 수 있습니다:
```powershell
kubectl port-forward service/service-currency 8000:8000 -n trip-service-dev
# http://localhost:8000 접근
```

### Q2: Thanos를 반드시 사용해야 하나요?

**A:** 아니요, 선택사항입니다. 하지만 멀티 클러스터 환경에서는 강력히 권장됩니다:
- 단일 클러스터: Prometheus만으로 충분
- 멀티 클러스터: Thanos 권장

### Q3: MinIO 대신 AWS S3를 사용할 수 있나요?

**A:** 가능합니다! `monitoring/thanos/objstore.yml` 설정을 변경하면 됩니다:
```yaml
type: S3
config:
  bucket: "thanos-trip-service"
  endpoint: "s3.ap-northeast-2.amazonaws.com"
  region: "ap-northeast-2"
```
비용: 월 ~$0.23 (10GB 기준)

### Q4: EKS 비용이 부담스러운데 다른 방법은?

**A:** 두 가지 옵션:
1. **로컬 클러스터 두 개 운영** (완전 무료)
2. **AWS Fargate** 사용 (사용한 만큼만 과금)

### Q5: 프론트엔드 환경 변수는 어떻게 설정하나요?

**A:** 프론트엔드는 Ingress를 통해 같은 도메인을 사용하므로 상대 경로로 설정:
```javascript
// frontend/src/services/api.js
const API_BASE_URL = '';  // 같은 도메인 사용

fetch('/api/v1/currencies')  // OK!
```

---

## 15. 요약

### ✅ 완료한 작업

1. ✅ 모든 서비스를 ClusterIP로 변경
2. ✅ Ingress로 HTTP 라우팅 구성
3. ✅ Thanos 멀티 클러스터 모니터링
4. ✅ MinIO 무료 Object Storage
5. ✅ Route 53 트래픽 분산
6. ✅ 완전 무료 구성 (로컬 활용)

### 📊 결과

- **비용 절감**: $54/월 (75% 감소)
- **보안 강화**: 모든 서비스 내부 전용
- **통합 모니터링**: Thanos로 멀티 클러스터 통합
- **프로덕션 준비**: 완료 ✅

---

**축하합니다! 🎉**

이제 하이브리드 클라우드 환경에서 ClusterIP + Ingress + Thanos로 통합 모니터링 시스템을 구축했습니다!

궁금한 점이 있으면 [트러블슈팅](#10-트러블슈팅) 섹션을 참고하거나, Issue를 생성해주세요.

Happy Monitoring! 🚀

