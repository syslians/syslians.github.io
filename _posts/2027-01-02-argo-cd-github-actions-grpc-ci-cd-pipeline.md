---
layout: post
title: "Argo CD + GitHub Actions 빌드 파이프라인 구축 및 테스트"
date: 2027-01-02
categories: ["Cloud", "Kubernetes", "DevOps"]
tags: ["Kubernetes", "Argo CD", "GitHub Actions", "GitOps", "gRPC", "GHCR", "Hubble"]
notion_source: "https://app.notion.com/p/449aa16a5aa481838651f5a3b191d5ef"
---

## 1. 문서 목적

이 문서는 `grpc-k8s-benchmark` 프로젝트에 GitHub Actions 기반 CI, GitHub Container Registry(GHCR), Argo CD 기반 GitOps CD를 연결하기 위한 구축 및 검증 절차를 정리한다.

목표는 애플리케이션 코드를 GitHub에 Push하면 자동으로 테스트하고 컨테이너 이미지를 빌드·배포한 다음, GitOps 저장소의 이미지 버전을 갱신해 Argo CD가 Kubernetes에 반영하도록 만드는 것이다.

> 2027-01-02 확인 기준으로 GitHub Application Repository `callmelyrik-a11y/grpc-k8s-benchmark`는 Public으로 생성되어 있다. GitHub CLI 인증, 로컬 `main` 브랜치 초기화, `origin` 원격 연결, `.gitignore` 생성 및 로컬 바이너리 제외, `go test ./...` 통과까지 확인했다. 다만 첫 Commit/Push, GitHub Actions 실행, GHCR 이미지 Push, GitOps Repository 생성, Argo CD Application 등록은 아직 확인되지 않았다. 워크플로 파일과 README는 작성 명령이 제시된 상태이며 실제 파일 생성 여부는 후속 확인이 필요하다.

## 2. 현재 실습 환경 및 확인된 기반

| 항목 | 현재 확인값 |
| --- | --- |
| 가상화 | VMware Fusion |
| Control Plane | controlplane / 172.16.175.131 |
| Worker 1 | worker1 / 172.16.175.132 |
| Worker 2 | worker2 / 172.16.175.133 |
| Kubernetes | v1.36.4 |
| 컨테이너 런타임 | containerd (버전 별도 확인 필요) |
| 로컬 이미지 빌드 | nerdctl 2.3.5 + BuildKit v0.20.2 (containerd `k8s.io` namespace worker) |
| Go | go1.26.12 linux/amd64 |
| gRPC 의존성 | `google.golang.org/grpc` v1.86.0 |
| Namespace | grpc-lab |
| gRPC 포트 | TCP 50051 |
| gRPC 서버 이미지(로컬) | [docker.io/library/grpc-k8s-benchmark:v0.1.0](http://docker.io/library/grpc-k8s-benchmark:v0.1.0) |
| Health Check 클라이언트 이미지(로컬) | [docker.io/library/grpc-healthcheck:v0.1.0](http://docker.io/library/grpc-healthcheck:v0.1.0) |

BuildKit은 controlplane에서 containerd의 `k8s.io` namespace를 사용하는 worker로 실행하도록 구성했다. 이 구성은 현재 controlplane에서 수동 이미지 빌드에 사용한 것이다. GitHub-hosted Actions Runner를 사용하는 CI에서는 GitHub Actions의 Buildx/BuildKit action이 빌드를 수행하므로 controlplane의 BuildKit Socket을 외부에 노출할 필요가 없다.

## 3. 목표 아키텍처

![Developer부터 GitHub Actions, GHCR, GitOps Repository, Argo CD를 거쳐 Kubernetes gRPC 서비스로 이어지는 CI/CD 아키텍처](/assets/images/posts/2027-01-02-argo-cd-github-actions-grpc-cicd/01-ci-cd-gitops-architecture.png)

각 구성요소의 책임을 분리한다.

| 구성요소 | 책임 |
| --- | --- |
| Application Repository | Go 소스, 테스트, Containerfile, CI Workflow |
| GitHub Actions | 테스트, 이미지 빌드, GHCR Push, GitOps 이미지 버전 갱신 |
| GHCR | 빌드된 컨테이너 이미지 보관 |
| GitOps Repository | Kubernetes Deployment, Service, Kustomize, Argo CD Application 정의 |
| Argo CD | GitOps Repository와 Kubernetes 실제 상태 동기화 |
| Kubernetes | 컨테이너 실행, Probe, Service 라우팅 |
| Hubble | 배포된 Pod 간 네트워크 Flow 관측 |

GitHub Actions에서 Kubernetes API에 직접 `kubectl apply`를 실행하는 방식은 사용하지 않는다. Actions는 이미지와 GitOps 선언을 갱신하고, 클러스터 배포 권한과 동기화는 Argo CD가 담당하도록 한다.

## 4. Repository 구성안

프로젝트 저장소는 애플리케이션과 GitOps 설정을 분리하는 2-Repository 구조로 진행한다.

### 4.1 Application Repository

생성 확인 저장소: [callmelyrik-a11y/grpc-k8s-benchmark](https://github.com/callmelyrik-a11y/grpc-k8s-benchmark) (Public, 2027-01-02 확인)

이 저장소는 Go 코드와 이미지 빌드 Workflow를 보유한다.

```txt
grpc-k8s-benchmark/
├── .github/
│   └── workflows/
│       └── build-push.yml (생성 예정/실제 파일 여부 확인 필요)
├── cmd/
│   ├── server/
│   │   └── main.go
│   └── healthcheck/
│       └── main.go
├── Containerfile
├── Containerfile.client
├── go.mod
└── go.sum
```

현재 작업 디렉터리는 controlplane의 `~/test-grpc`다. 로컬 저장소는 `git init`으로 초기화했고 브랜치는 `main`, 원격은 위 GitHub 저장소의 `origin`으로 연결했다. 아직 최초 Commit/Push는 확인되지 않았다. `.gitignore`에서 `grpc-server` 바이너리가 제외되는 것을 `git check-ignore -v grpc-server`로 확인했다. Kubernetes 선언(`test-grpc.yaml`, `MyNetworkPolicy.yaml`)은 애플리케이션 소스 저장소와 분리해 GitOps 저장소에서 관리한다.

### 4.2 GitOps Repository

권장 이름: `callmelyrik-a11y/grpc-k8s-benchmark-gitops`

이 저장소는 Kubernetes 배포 선언만 관리한다.

```txt
grpc-k8s-benchmark-gitops/
├── apps/
│   └── grpc-k8s-benchmark/
│       ├── base/
│       │   ├── namespace.yaml
│       │   ├── deployment.yaml
│       │   ├── service.yaml
│       │   └── kustomization.yaml
│       └── overlays/
│           └── lab/
│               └── kustomization.yaml
└── argocd/
    └── grpc-k8s-benchmark-application.yaml
```

Application Repository와 GitOps Repository를 분리하면 소스 변경과 운영 배포 선언 변경을 별도로 검토할 수 있고, Argo CD가 감시하는 배포 상태를 명확하게 유지할 수 있다.

## 5. 이미지 이름과 태그 전략

이미지는 서버와 클라이언트의 빌드 컨텍스트/실행 목적을 분리한다.

| 이미지 | Containerfile | 용도 |
| --- | --- | --- |
| `ghcr.io/callmelyrik-a11y/grpc-k8s-benchmark/server` | `Containerfile` | gRPC 서버 |
| `ghcr.io/callmelyrik-a11y/grpc-k8s-benchmark/healthcheck` | `Containerfile.client` | 클러스터 내부 Health Check 클라이언트 |

배포에는 변경되지 않는 commit SHA 태그를 사용한다.

예시:

```txt
ghcr.io/callmelyrik-a11y/grpc-k8s-benchmark/server:<40-char-commit-sha>
ghcr.io/callmelyrik-a11y/grpc-k8s-benchmark/healthcheck:<40-char-commit-sha>
```

`latest`만을 배포 태그로 사용하면 과거 배포 버전과 현재 이미지의 관계를 추적하기 어렵다. GitOps 매니페스트에는 항상 구체적인 SHA 태그를 기록한다. 릴리스 태그(`v0.1.0` 등)는 별도 태그 Push 이벤트에서 추가할 수 있지만, 실습 배포는 우선 SHA 태그를 기준으로 한다.

## 6. GitHub Actions CI 구성

현재 1차 파이프라인은 Go 검증과 서버·클라이언트 이미지의 GHCR Push까지를 범위로 한다. GitOps 저장소 이미지 태그 자동 갱신은 GitOps Repository가 준비된 뒤 별도 단계로 추가한다. 따라서 아래의 GitOps Checkout/Commit은 최종 목표 흐름이며, 현재 작성된 1차 `build-push.yml`에 이미 포함된 기능으로 간주하지 않는다.

### 6.1 Trigger 및 권한 설계

- Pull Request: Go 테스트, 정적 검사, 빌드 검증만 수행한다. GHCR Push 및 GitOps 변경은 하지 않는다.
- `main` Push: 테스트 통과 후 서버·클라이언트 이미지를 빌드하고 GHCR에 Push한다.
- `v*` 태그 Push: 릴리스 버전 태그를 이미지에 추가하는 확장 단계로 둔다.

최소 Workflow 권한은 다음과 같다.

```yaml
permissions:
  contents: read
  packages: write
```

GitOps Repository에 커밋하려면 해당 저장소에 대한 별도 쓰기 권한이 필요하다. 첫 구현에서는 대상 GitOps 저장소 한 곳에만 권한을 제한한 Fine-grained PAT 또는 GitHub App Installation Token을 GitHub Actions Secret으로 등록한다. 가능하면 장기 PAT보다 저장소 범위를 제한한 GitHub App Token을 우선 검토한다.

예시 Secret 이름:

- GHCR Push: 현재 제안한 1차 Workflow에서는 동일 Application Repository의 `GITHUB_TOKEN`과 `packages: write` 권한을 사용하므로 별도 GHCR PAT Secret을 기본값으로 만들지 않는다.
- `GITOPS_TOKEN`: 후속 GitOps 자동 갱신 단계에서만 필요하다. GitOps Repository 한 곳의 Contents 쓰기 권한으로 범위를 제한하고, 실제 값은 GitHub Actions Secret으로만 보관한다. 가능하면 GitHub App Installation Token을 우선 검토한다.

### 6.2 Workflow의 논리적 단계

```txt
[Pull Request]
  Checkout
    → Setup Go
    → go mod download
    → go test ./...
    → go vet ./...
    → 종료 (GHCR Push 없음)

[Push to main]
  Checkout
    → Go 검증 Job 성공 확인
    → Buildx / BuildKit
       ├─ Containerfile        → .../server:<commit-sha>
       └─ Containerfile.client → .../healthcheck:<commit-sha>
    → GHCR Login (GITHUB_TOKEN)
    → Push immutable SHA tags

[후속 GitOps 단계]
  GitOps Repository Checkout
    → Kustomize image tag 갱신
    → GitOps Commit / Push
    → Argo CD 변경 감지 및 Sync
```

서버 이미지와 클라이언트 이미지는 각각의 Containerfile을 사용해 빌드한다. Go 검증 Job이 실패하면 이미지 빌드·Push Job이 실행되지 않도록 `needs: test` 의존관계를 둔다. GitOps Checkout/Commit 단계는 최종 목표 흐름이며, 현재 1차 `build-push.yml`에 포함된 기능으로 확인된 것은 아니다.

### 6.3 Workflow 구현 시 유의사항

1. GitHub-hosted Ubuntu Runner에서 Buildx를 사용하고 `linux/amd64` 플랫폼 이미지를 생성한다. 현재 Kubernetes 노드가 AMD64이기 때문이다.
2. GHCR 로그인에는 `github.actor`와 `GITHUB_TOKEN`을 사용하고 Workflow에 `packages: write` 권한을 명시한다.
3. 이미지에는 commit SHA를 태그로 붙이고, 같은 SHA 태그를 GitOps 매니페스트에 기록한다.
4. Pull Request에서는 외부 기여 코드에 비밀정보가 노출되지 않도록 GHCR 로그인·GitOps 쓰기 단계를 실행하지 않는다.
5. GitOps 변경 작업은 대상 저장소와 브랜치를 명시하고, 토큰은 Actions Secret으로만 주입한다.
6. Workflow가 생성한 GitOps 변경 Commit에는 원본 Application Commit SHA와 이미지 태그를 남겨 추적성을 확보한다.

## 7. GHCR 접근 및 Kubernetes Pull 설정

GHCR 패키지를 Public으로 공개하면 Kubernetes의 Pull Secret 없이 이미지를 가져올 수 있다. Private 패키지로 유지하려면 Kubernetes가 GHCR에 인증할 수 있도록 `read:packages` 권한을 가진 별도 읽기 전용 자격증명을 Secret으로 제공해야 한다.

Private 패키지 사용 시 예시 절차:

```bash
# 토큰 값은 터미널에 출력하거나 Git에 저장하지 않는다.
read -s GHCR_READ_TOKEN

kubectl create secret docker-registry ghcr-pull   --namespace grpc-lab   --docker-server=ghcr.io   --docker-username=<github-username>   --docker-password="$GHCR_READ_TOKEN"

unset GHCR_READ_TOKEN
```

Deployment의 Pod template에 다음 항목을 추가한다.

```yaml
spec:
  imagePullSecrets:
    - name: ghcr-pull
```

실제 저장소 Visibility와 패키지 접근 정책을 정한 후 적용한다. Secret 생성 명령의 토큰은 예시 값으로 대체하지 말고 사용자 환경의 안전한 입력으로 전달한다. Secret manifest를 Git에 커밋하지 않는다.

## 8. GitOps 매니페스트 설계

### 8.1 Base kustomization

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - namespace.yaml
  - deployment.yaml
  - service.yaml

images:
  - name: ghcr.io/callmelyrik-a11y/grpc-k8s-benchmark/server
    newTag: <server-commit-sha>
  - name: ghcr.io/callmelyrik-a11y/grpc-k8s-benchmark/healthcheck
    newTag: <healthcheck-commit-sha>
```

실제 저장소에는 꺾쇠 괄호의 설명 문자열이 아니라 Actions가 Push한 전체 commit SHA를 기록한다. 현재 서버 Deployment가 직접 사용하는 이미지는 `server` 패키지다. Healthcheck 이미지는 클러스터 내부 점검용 Job/Pod 등 해당 워크로드가 GitOps 매니페스트에 포함될 때 참조한다. Kustomize의 `images` 항목에 선언한 이미지 이름은 원본 Deployment/Pod 템플릿의 이미지 이름과 정확히 일치해야 한다.

### 8.2 Deployment 핵심 구성

Deployment는 기존에 성공적으로 검증한 다음 설정을 유지한다.

- Namespace: `grpc-lab`
- Deployment: `grpc-server`
- Replica: 1 (성능 비교 기준선을 위해 우선 1개로 유지)
- Container Port: 50051/TCP
- Startup Probe: gRPC Health service `startup`
- Readiness Probe: gRPC Health service `readiness`
- Liveness Probe: gRPC Health service `liveness`
- CPU Request/Limit: 100m / 500m
- Memory Request/Limit: 128Mi / 256Mi
- Image Pull Policy: SHA처럼 불변 태그를 쓸 경우 `IfNotPresent` 사용 가능

기존 로컬 이미지 참조 `docker.io/library/grpc-k8s-benchmark:v0.1.0`와 `imagePullPolicy: Never`는 CI/GHCR 배포로 전환할 때 GHCR 이미지 전체 경로와 적절한 Pull 정책으로 변경한다.

### 8.3 Service

기존 ClusterIP Service 이름과 포트는 유지한다.

- Service: `grpc-server`
- Namespace: `grpc-lab`
- Port: TCP 50051
- Target Port: named port `grpc`
- Application Protocol hint: `kubernetes.io/h2c`

Service는 클라이언트가 Pod IP 대신 `grpc-server.grpc-lab.svc.cluster.local:50051` DNS 이름으로 접근하도록 유지한다.

## 9. Argo CD Application 구성

Argo CD는 GitOps Repository를 감시하고 `apps/grpc-k8s-benchmark/overlays/lab` 경로를 Kubernetes에 적용한다.

Application의 주요 설정은 다음과 같다.

| 항목 | 값 |
| --- | --- |
| Application Name | `grpc-k8s-benchmark` |
| Namespace | `argocd` |
| Source Repository | `https://github.com/callmelyrik-a11y/grpc-k8s-benchmark-gitops.git` |
| Target Revision | `main` |
| Path | `apps/grpc-k8s-benchmark/overlays/lab` |
| Destination | `https://kubernetes.default.svc` |
| Destination Namespace | `grpc-lab` |

초기 검증은 자동 동기화 없이 수동 Sync로 시작하는 편이 안전하다. Manifest 경로와 이미지 Pull, Probe가 정상임을 확인한 뒤 `automated` Sync 및 `selfHeal`을 켠다. `prune`은 삭제 영향 범위를 확인한 다음 활성화한다.

GitOps Repository가 Private이면 Argo CD에 읽기 전용 Repository Credential 또는 Deploy Key를 등록한다. GitHub Actions의 GitOps 쓰기 토큰과 Argo CD의 Git 읽기 자격증명은 목적과 권한을 분리한다.

## 10. 구축 및 테스트 순서

### 10.1 GitHub Repository 준비

- [ ] Application Repository `grpc-k8s-benchmark` 생성
- [ ] GitOps Repository `grpc-k8s-benchmark-gitops` 생성
- [ ] `~/test-grpc` 프로젝트를 Application Repository에 Push
- [ ] 실행 바이너리, 이미지 TAR, kubeconfig, 토큰이 Git에 포함되지 않았는지 확인
- [ ] GitHub Actions의 GitOps 쓰기 Secret 등록
- [ ] GHCR Package Visibility 및 Kubernetes Pull 정책 결정

### 10.2 CI 검증

Pull Request를 생성하고 다음 항목을 확인한다.

```bash
go test ./...
go vet ./...
go build ./cmd/server
go build ./cmd/healthcheck
```

- [ ] PR에서 Test/Build Job 성공
- [ ] PR Workflow에서 GHCR Push가 실행되지 않음
- [ ] main Push 시 이미지 2개가 SHA 태그로 생성됨
- [ ] GHCR Package 페이지에서 이미지와 태그 확인
- [ ] Workflow 로그에 토큰이나 Secret 값이 노출되지 않음

### 10.3 GitOps 자동 갱신 확인

- [ ] Actions가 GitOps Repository를 Checkout
- [ ] Kustomize 이미지 태그가 새 commit SHA로 변경
- [ ] GitOps Commit이 생성되고 원본 Application Commit과 연결됨
- [ ] GitOps Repository의 해당 경로에서 `kubectl kustomize` 결과가 올바른 이미지 이름을 포함함
- [ ] Actions가 Kubernetes API에 직접 배포하지 않음

### 10.4 Argo CD 동기화 확인

```bash
kubectl get applications -n argocd
kubectl describe application grpc-k8s-benchmark -n argocd
```

목표 상태:

- Sync Status: `Synced`
- Health Status: `Healthy`

초기에는 수동 Sync로 확인한 후 자동 동기화를 활성화한다.

### 10.5 Kubernetes Rollout 확인

```bash
kubectl rollout status deployment/grpc-server -n grpc-lab
kubectl get pods -n grpc-lab -o wide
kubectl get svc,endpointslice -n grpc-lab
kubectl describe deployment grpc-server -n grpc-lab
```

검증 항목:

- [ ] 새 SHA 이미지로 Pod 교체
- [ ] Pod가 `1/1 Running`
- [ ] Startup / Readiness / Liveness gRPC Probe 성공
- [ ] Service EndpointSlice에 Ready Pod IP 등록
- [ ] 이전 Replica가 정상 종료
- [ ] Pod Event에 ImagePullBackOff, ErrImagePull, ErrImageNeverPull이 없음

### 10.6 애플리케이션 Health Check 회귀 테스트

클러스터 내부 Health Check 클라이언트로 다음 네 서비스를 확인한다.

```txt
service=""          status=SERVING
service="startup"   status=SERVING
service="readiness" status=SERVING
service="liveness"  status=SERVING
```

현재 검증된 Health Check는 서버 전체와 세 Probe용 서비스 이름을 모두 `SERVING`으로 등록한 기본 구현이다. 실제 DB 등 외부 의존성까지 검사하는 readiness 로직은 향후 애플리케이션 확장 범위로 남긴다.

### 10.7 Hubble 네트워크 관측

클라이언트 Pod와 서버 Pod 사이에서 실제 gRPC 요청이 발생한 뒤 Hubble UI에서 `grpc-lab` Namespace의 Flow를 확인한다.

- Source: gRPC Client Pod
- Destination: gRPC Server Pod
- Protocol: TCP
- Destination Port: 50051

Hubble UI에 Flow가 나타나지 않는 경우에는 Namespace/시간/검색 필터, Hubble Relay 상태, Cilium Agent 상태를 확인한다. UI에서 전체 노드 Flow가 보인다는 사실만으로 `grpc-lab` 트래픽이 관측되었다고 결론 내리지 않는다.

### 10.8 롤백 테스트

GitOps Repository에서 직전 정상 이미지 SHA로 되돌리는 Commit을 생성한다. Argo CD Sync 후 Deployment의 이미지가 이전 SHA로 복구되고 Pod가 Ready가 되는지 확인한다. 롤백은 Kubernetes 리소스를 수동 편집하지 않고 GitOps Commit 변경으로 수행한다.

## 11. 트러블슈팅 기준

| 현상 | 우선 확인할 내용 |
| --- | --- |
| Actions에서 GHCR Push 실패 | Workflow `packages: write`, Package 권한, 로그인 단계 |
| GHCR 이미지가 생성되지 않음 | Buildx Job 결과, 이미지 태그, 플랫폼 |
| Kubernetes `ImagePullBackOff` | 이미지 경로/태그, 패키지 공개 여부, Pull Secret |
| `ErrImageNeverPull` | 과거 로컬 전용 `imagePullPolicy: Never`가 남아 있는지 |
| Argo CD `app path does not exist` | GitOps Repository에 실제 디렉터리가 Push됐는지, Path 대소문자 |
| Argo CD `Unknown` 또는 `OutOfSync` | Repository 인증, Manifest 생성 오류, Target Revision |
| Pod Readiness 실패 | gRPC 서버 로그, Probe 서비스명, 50051 바인딩 주소 |
| GitOps Push 권한 오류 | Actions Secret 만료, GitHub App/PAT 저장소 범위와 Contents 권한 |
| Hubble Flow 미표시 | 실제 Pod 간 요청 여부, Namespace/시간 필터, Relay/Agent 상태 |

## 12. 보안 및 운영 원칙

- GitHub Actions는 필요한 최소 권한만 사용한다.
- GHCR Push 자격증명은 Workflow Secret 또는 기본 `GITHUB_TOKEN`으로 처리한다.
- Kubernetes Pull Secret은 읽기 전용 `read:packages` 권한으로 별도 관리한다.
- Argo CD에는 GitOps Repository 읽기 권한만 제공한다.
- GitOps 변경 권한은 GitHub Actions의 제한된 Token/App 권한으로 분리한다.
- Kubernetes API kubeconfig를 GitHub Actions Secret에 넣고 직접 배포하는 방식을 기본 구조로 삼지 않는다.
- 불변 SHA 이미지 태그와 Git Commit으로 빌드/배포 이력을 연결한다.
- 배포 전후 Pod, EndpointSlice, Probe, Hubble Flow를 함께 확인한다.

## 13. 완료 기준 및 현재 상태

| 작업 | 상태 (2027-01-02 기준) |
| --- | --- |
| Go gRPC Health 서버 구현 | 완료 |
| Go 모듈 및 gRPC 의존성 설치 | 완료 |
| 서버 바이너리 컴파일 | 완료 |
| BuildKit + containerd 로컬 빌드 구성 | 완료 |
| gRPC 서버 이미지 로컬 빌드 | 완료 |
| 서버 이미지 worker1 노드 로드 | 완료 |
| grpc-lab 서버 Deployment/Service 구동 | 완료 |
| Startup/Readiness/Liveness Probe | 성공 확인 |
| 클러스터 내부 Health Check Client 이미지 빌드 및 노드 로드 | 완료 |
| worker2 Client → worker1 Server 실제 gRPC Health 요청 | 완료 |
| 네 가지 Health API 응답 SERVING | 완료 |
| Hubble에서 grpc-lab Flow 시각화 | 미완료 (UI에서 grpc-lab Flow 미확인) |
| GitHub Application Repository 생성 | 완료 (Public 저장소 확인) |
| GitHub CLI 인증 | 완료 (`callmelyrik-a11y` 계정) |
| 로컬 Git 초기화 및 `main` 브랜치 생성 | 완료 |
| `origin` 원격 저장소 연결 | 완료 |
| `.gitignore` 및 `grpc-server` 바이너리 제외 확인 | 완료 |
| `go test ./...` | 통과 (두 패키지 모두 `[no test files]`; 컴파일·패키지 검증 수준) |
| 최초 Commit / Push | 미완료 |
| GitHub Actions Workflow 파일 생성 | 미확인 (작성 명령 제시, 실제 파일 확인 전) |
| GitHub Actions Workflow 실행 | 미실행 |
| GHCR Push | 미착수 |
| GitOps Repository 생성 및 자동 이미지 갱신 | 미착수 |
| Argo CD Application 등록 및 자동 Sync | 미착수 |
| GitOps 롤백 테스트 | 미착수 |

## 14. 다음 실행 순서

1. Application Repository에 `.gitignore`, Go 소스, Containerfile, `go.mod`, `go.sum`을 선별해 Stage하고 첫 Commit/Push를 완료한다. `test-grpc.yaml`과 `MyNetworkPolicy.yaml`은 애플리케이션 저장소에 포함하지 않는다.
2. `.github/workflows/build-push.yml`의 실제 파일 내용을 확인하고 PR 검증 및 `main` Push Workflow를 실행한다.
3. GHCR에 `server:<commit-sha>`와 `healthcheck:<commit-sha>` 이미지가 생성되는지 확인하고 패키지 공개 여부를 결정한다.
4. GitOps Repository를 생성하고 Namespace, Deployment, Service, NetworkPolicy, Kustomize 파일을 분리해 Push한다.
5. Actions에 제한된 GitOps 쓰기 권한을 부여해 Kustomize 이미지 태그 갱신을 자동화한다.
6. Argo CD Application을 수동 Sync로 검증한 다음 자동 Sync/selfHeal을 단계적으로 활성화한다.
7. 이미지 Pull, gRPC Probe, Health Check, Hubble Flow, Git 기반 롤백을 검증한다.

**최종 목표는 GitHub Actions가 테스트와 이미지 빌드를 수행하고, GHCR에 저장된 불변 이미지 태그를 GitOps Repository에 기록하면 Argo CD가 이를 Kubernetes에 동기화하는 CI/CD + GitOps 파이프라인을 완성하는 것이다.**

## 15. 애플리케이션 소스의 실제 동작

### 15.1 gRPC Server (cmd/server/main.go)

현재 서버는 별도의 비즈니스 RPC보다 Kubernetes Probe와 클라이언트 연결 확인에 초점을 둔 gRPC Health Checking Server다.

- net.Listen("tcp", ":50051")로 모든 Pod 인터페이스에서 TCP 50051 포트를 연다.
- grpc.NewServer()를 생성하고 health.NewServer()를 gRPC 표준 Health 서비스로 등록한다.
- 기본 서비스 이름 ""와 startup, readiness, liveness 네 항목을 초기 상태 SERVING으로 설정한다.
- signal.NotifyContext로 os.Interrupt와 SIGTERM을 수신한다.
- 종료 신호를 받으면 네 서비스 상태를 NOT_SERVING으로 변경한 뒤 GracefulStop()을 호출해 진행 중인 RPC가 정상적으로 끝나도록 한다.

Kubernetes의 native gRPC Probe는 서버가 구현한 표준 `grpc.health.v1.Health/Check`를 호출한다. service 필드가 각 Probe의 목적에 맞게 startup, readiness, liveness로 전달된다.

현재는 세 Probe 상태를 모두 동일하게 SERVING으로 설정한 기본 실습 구현이다. 추후 readiness는 DB·외부 API 등 실제 의존성의 사용 가능 여부를 반영하고, liveness는 프로세스 자체가 복구 불가능한 상태인지 판단하도록 구분할 수 있다.

### 15.2 Health Check Client (cmd/healthcheck/main.go)

클라이언트는 Pod IP에 종속되지 않도록 다음 Kubernetes Service DNS를 사용한다.

```txt
grpc-server.grpc-lab.svc.cluster.local:50051
```

grpc.NewClient로 연결 객체를 만들고 insecure.NewCredentials()를 사용해 TLS 없는 클러스터 내부 gRPC 연결을 구성한다. 각 Health 서비스 호출은 3초 Timeout Context를 사용하며, 다음 네 항목을 순서대로 확인한다.

| Health service | 목적 |
| --- | --- |
| "" | 서버 전체 상태 |
| startup | 초기 기동 완료 여부 |
| readiness | Service 트래픽을 받을 준비 여부 |
| liveness | 프로세스 생존 여부 |

응답이 정상이면 서비스명과 상태를 로그로 남긴다. RPC 오류가 발생하면 log.Fatalf로 비정상 종료한다. 이 프로그램은 한 번 실행하고 종료하는 점검용 클라이언트이므로 Kubernetes Pod 상태가 Completed가 되는 것은 정상적인 동작이다. 지속적인 Hubble Flow 관측이나 주기 점검이 필요하면 반복 호출을 수행하는 별도 모드 또는 CronJob/상시 실행 클라이언트를 추가해야 한다.

insecure.NewCredentials()는 현재 격리된 실습 네트워크의 테스트용 설정이다. 외부 네트워크나 운영 환경에 노출하는 서비스에는 TLS 또는 mTLS 구성을 별도로 적용해야 한다.

## 16. Containerfile 및 이미지 빌드 방식

### 16.1 서버 이미지 (Containerfile)

서버 이미지는 두 단계로 구성된다.

1. Builder: golang:1.26에서 go.mod, go.sum을 복사하고 모듈을 내려받는다. 이후 cmd/를 복사하고 CGO_ENABLED=0, GOOS=linux, GOARCH=amd64 조건으로 정적 실행 파일을 빌드한다.
2. Runtime: scratch를 최종 이미지로 사용하고 실행 파일만 복사한다. USER 65532:65532로 비루트 실행을 강제하며 TCP 50051을 노출한다.

주요 빌드 옵션은 다음과 같다.

```docker
RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
    go build -trimpath -ldflags="-s -w" \
    -o /out/grpc-server ./cmd/server
```

-trimpath는 빌드 경로 정보를 제거하고, -ldflags="-s -w"는 심볼/디버그 정보를 줄여 실행 파일 크기를 줄인다. 최종 scratch 이미지에는 셸이나 디버깅 도구가 없으므로 컨테이너 내부에서 sh, sleep, curl을 실행할 수 있다고 가정하면 안 된다.

### 16.2 Healthcheck 이미지 (Containerfile.client)

클라이언트도 동일한 Go Builder 기반으로 컴파일하고 최종 단계는 scratch, USER 65532:65532를 사용한다. 빌드 대상은 ./cmd/healthcheck이며 결과 실행 파일은 /grpc-healthcheck다. 서버와 클라이언트의 빌드 정의를 분리해 서버 런타임 이미지에 점검용 코드나 도구가 포함되지 않도록 한다.

### 16.3 로컬 BuildKit과 GitHub-hosted BuildKit의 차이

controlplane의 수동 빌드는 nerdctl과 BuildKit daemon을 통해 containerd `k8s.io` namespace worker에서 처리한다. 반면 GitHub Actions의 docker/setup-buildx-action과 docker/build-push-action은 GitHub-hosted Runner의 Buildx/BuildKit을 이용한다.

따라서 GHCR CI를 위해 controlplane의 BuildKit Unix Socket을 인터넷에 노출하거나 GitHub Runner에서 SSH로 접속하게 만들 필요가 없다. 로컬 빌드와 원격 CI 빌드는 같은 Containerfile을 사용하지만 빌드 실행 위치와 이미지 저장 위치가 다르다.

## 17. GitHub 저장소 및 로컬 Git 초기화 확인 기록

### 17.1 원격 저장소

다음 저장소가 GitHub에 존재하는 것을 gh repo view로 확인했다.

- Repository: callmelyrik-a11y/grpc-k8s-benchmark
- URL: [callmelyrik-a11y/grpc-k8s-benchmark](https://github.com/callmelyrik-a11y/grpc-k8s-benchmark)
- Visibility: PUBLIC
- 확인 당시 `defaultBranchRef.name`은 빈 값이었다. 따라서 GitHub 원격에는 아직 기본 브랜치가 생성되지 않은 빈 저장소 상태였다.

GitHub CLI는 callmelyrik-a11y 계정으로 인증된 상태이며 Git 작업 프로토콜은 HTTPS다. 토큰 값은 문서·명령 이력·저장소에 기록하지 않는다.

### 17.2 로컬 저장소 초기화

controlplane의 ~/test-grpc에서 다음 작업을 수행했다.

```bash
cd ~/test-grpc
git init
git branch -M main
git remote add origin https://github.com/callmelyrik-a11y/grpc-k8s-benchmark.git
git remote -v
```

git init 이후 기본 브랜치를 main으로 변경했고, origin의 Fetch/Push URL이 동일한 GitHub 저장소를 가리키는 것을 확인했다. 이 시점에서는 아직 Commit과 Push를 수행하지 않았다.

### 17.3 .gitignore와 검증

현재 .gitignore에는 다음 유형이 포함된다.

- 로컬 컴파일 바이너리: /grpc-server, /grpc-healthcheck
- Go 테스트/커버리지 결과: *.test, *.out, coverage.*
- 환경변수 파일: .env, .env.* (단 .env.example은 예외)
- IDE/OS 파일: .vscode/, .idea/, .DS\_Store
- 임시 산출물: /dist/, /tmp/

다음 명령의 결과로 grpc-server가 Git 제외 대상임을 확인했다.

```bash
git check-ignore -v grpc-server
# .gitignore:2:/grpc-server       grpc-server
```

Go 검증은 다음과 같이 수행했고 두 패키지 모두 오류 없이 종료됐다.

```bash
go test ./...
?       github.com/callmelyrik-a11y/grpc-k8s-benchmark/cmd/healthcheck  [no test files]
?       github.com/callmelyrik-a11y/grpc-k8s-benchmark/cmd/server       [no test files]
```

두 패키지에 테스트 파일이 없다는 출력이므로, 현재 결과는 패키지 컴파일 및 테스트 실행 단계의 통과를 의미한다. 애플리케이션 로직의 단위 테스트 커버리지가 확보되었다는 뜻은 아니다. go vet ./...는 별도 실행 결과가 확인되기 전까지 통과로 기록하지 않는다.

### 17.4 애플리케이션 Repository와 GitOps Repository 분리

Application Repository에는 다음 파일만 선별해 커밋한다.

- Go 소스 cmd/server/main.go, cmd/healthcheck/main.go
- go.mod, go.sum
- Containerfile, Containerfile.client
- .gitignore, `README.md`
- .github/workflows/build-push.yml

test-grpc.yaml과 MyNetworkPolicy.yaml은 애플리케이션 소스 저장소에 포함하지 않고 GitOps Repository로 옮긴다. 로컬 실행 파일, 이미지 TAR, kubeconfig, 토큰 및 기타 Secret도 커밋하지 않는다.

## 18. 1차 GitHub Actions Workflow 예시

다음은 현재 프로젝트에서 사용할 1차 CI 및 GHCR Push 구성 예시다. **이 예시는 문서에 기록한 권장안이며, 원격 저장소에서 Workflow가 실행되어 성공한 결과는 아직 확인되지 않았다.** Workflow 파일명은 .github/workflows/build-push.yml로 통일한다.

```yaml
name: Build and Push gRPC Images

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  test:
    name: Go Test and Vet
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Go
        uses: actions/setup-go@v5
        with:
          go-version: '1.26.12'
          cache: true

      - name: Download dependencies
        run: go mod download

      - name: Run tests
        run: go test ./...

      - name: Run vet
        run: go vet ./...

      - name: Build server
        run: go build ./cmd/server

      - name: Build healthcheck client
        run: go build ./cmd/healthcheck

  build-push:
    name: Build and Push Images
    runs-on: ubuntu-latest
    needs: test
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    permissions:
      contents: read
      packages: write

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push gRPC server
        uses: docker/build-push-action@v6
        with:
          context: .
          file: ./Containerfile
          platforms: linux/amd64
          push: true
          tags: ghcr.io/${{ github.repository }}/server:${{ github.sha }}
          cache-from: type=gha,scope=grpc-server
          cache-to: type=gha,mode=max,scope=grpc-server

      - name: Build and push healthcheck client
        uses: docker/build-push-action@v6
        with:
          context: .
          file: ./Containerfile.client
          platforms: linux/amd64
          push: true
          tags: ghcr.io/${{ github.repository }}/healthcheck:${{ github.sha }}
          cache-from: type=gha,scope=grpc-healthcheck
          cache-to: type=gha,mode=max,scope=grpc-healthcheck
```

위 Workflow는 다음과 같이 동작한다.

1. Pull Request와 main Push에서 Go 검증 Job을 실행한다.
2. go test, go vet, 서버 빌드, Healthcheck 클라이언트 빌드 중 하나라도 실패하면 후속 이미지 Job은 실행되지 않는다.
3. main 브랜치 Push 이벤트에서만 GHCR 빌드/Push Job을 수행한다.
4. 동일한 Git Commit SHA를 두 이미지의 태그로 사용해 소스 Commit과 컨테이너 이미지의 관계를 추적한다.
5. 현재 Kubernetes 노드 아키텍처에 맞춰 linux/amd64를 명시한다.
6. GHCR 인증은 같은 Repository에서 발급되는 GITHUB_TOKEN과 Job 수준 packages: write 권한을 사용한다.

현재 1차 Workflow에는 GitOps Repository Checkout/Commit 단계가 없다. 이 단계는 GitOps Repository를 생성하고 이미지 경로를 확정한 이후 GITOPS_TOKEN 또는 GitHub App Installation Token을 제한된 권한으로 연결해 추가한다.

## 19. GHCR 이미지와 Kubernetes 매니페스트 전환 기준

### 19.1 이미지 경로

현재 제안한 Workflow의 이미지 경로는 다음과 같다.

| 목적 | 이미지 이름 |
| --- | --- |
| gRPC Server | `ghcr.io/callmelyrik-a11y/grpc-k8s-benchmark/server:<commit-sha>` |
| Healthcheck Client | `ghcr.io/callmelyrik-a11y/grpc-k8s-benchmark/healthcheck:<commit-sha>` |

GitHub Repository가 Public이라는 사실만으로 GHCR Package도 Public이라고 단정할 수 없다. 최초 Push 뒤 GHCR Package의 Visibility를 별도로 확인해야 한다. Public Package로 운영하면 익명 Pull이 가능하지만, Private Package로 운영하면 Kubernetes에 read:packages 범위의 Pull 자격증명을 제공해야 한다.

GHCR Push 권한과 Kubernetes Pull 권한은 분리한다.

- GitHub Actions: GITHUB_TOKEN + packages: write
- Kubernetes Node/Pod: 별도 읽기 전용 자격증명 + read:packages
- Argo CD: GitOps Repository를 읽는 권한
- GitHub Actions의 GitOps 갱신 Job: GitOps Repository의 Contents를 쓰는 제한 권한

### 19.2 현재 Kubernetes YAML에서 변경할 점

현재 test-grpc.yaml의 Deployment는 로컬 이미지 `docker.io/library/grpc-k8s-benchmark:v0.1.0`와 imagePullPolicy: Never를 사용한다. GHCR 이미지 전환 시 다음 항목을 수정한다.

- image: `ghcr.io/callmelyrik-a11y/grpc-k8s-benchmark/server:<commit-sha>`
- imagePullPolicy: SHA 기반 불변 태그를 사용할 경우 IfNotPresent를 기본 선택지로 검토
- Private Package라면 Pod template의 imagePullSecrets 또는 해당 Namespace의 ServiceAccount에 Pull Secret 연결
- GitOps에서는 실제 SHA 값을 Kustomize images 항목에 기록하고, latest에 의존하지 않음

현재 Deployment의 gRPC Startup/Readiness/Liveness Probe와 TCP 50051, CPU·Memory requests/limits는 GHCR 이미지로 변경하더라도 유지할 수 있다.

### 19.3 NetworkPolicy

MyNetworkPolicy.yaml은 grpc-lab Namespace에서 app: grpc-server 라벨을 가진 Pod의 Ingress를 대상으로 한다. 같은 Namespace의 app: grpc-client Pod에서 TCP 50051로 들어오는 트래픽만 허용한다.

GitOps Repository로 이동할 때 Namespace, Deployment, Service, NetworkPolicy를 분리된 YAML 또는 Kustomize Base 리소스로 관리한다. 실제 Healthcheck Pod 라벨이 app: grpc-client와 일치하는지 확인해야 NetworkPolicy 규칙이 의도한 트래픽을 허용한다.

## 20. 검증 순서 및 완료 판정

| 단계 | 확인 방법 | 완료 판정 |
| --- | --- | --- |
| Application 첫 Push | git status, git log, git ls-remote origin | main 브랜치 및 커밋이 원격에 존재 |
| CI | GitHub Actions Run | Test/Vet/Build Job 성공 |
| GHCR | Package 페이지와 이미지 태그 | 서버·클라이언트 SHA 태그 생성 |
| GitOps 갱신 | GitOps diff 및 commit | 새 SHA가 선언형 매니페스트에 반영 |
| Argo CD | Application 상태 | Synced 및 Healthy |
| Kubernetes Rollout | kubectl rollout status | 새 Replica Ready, 이전 Replica 정상 종료 |
| Service | Service/EndpointSlice 확인 | Ready Endpoint가 등록 |
| gRPC | Healthcheck Client 로그 | 네 Health 서비스가 SERVING |
| 네트워크 관측 | Hubble UI/CLI 또는 Wireshark | Client → Server TCP 50051 Flow 확인 |
| Rollback | GitOps 이미지 SHA 되돌리기 | 이전 이미지 SHA로 재배포 및 Ready 확인 |

Actions가 Kubernetes API에 직접 kubectl apply를 수행하는 대신 GitOps Commit만 남기고 Argo CD가 실제 Cluster State를 맞추도록 하는 것이 이 프로젝트의 CD 원칙이다. 롤백 역시 Deployment를 수동 편집하지 않고 GitOps Repository의 이미지 SHA를 이전 정상 버전으로 되돌리는 Commit으로 수행한다.
