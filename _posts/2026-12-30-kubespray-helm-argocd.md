---
layout: post
title: "Kubespray Kubernetes에 Helm 설치 및 Argo CD 구축"
date: 2026-12-30
categories: ["Cloud", "Kubernetes", "DevOps"]
tags: ["Kubespray", "Kubernetes", "Helm", "Argo CD", "GitOps", "VMware Fusion", "Cilium", "Hubble"]
notion_source: "https://app.notion.com/p/446aa16a5aa481a38aa7cb69de638265"
---

> VMware Fusion에서 Kubespray로 구성한 3노드 Kubernetes 클러스터에 Helm을 설치하고 Argo CD Helm Chart 배포를 시도한 과정을 정리했다. 설치 명령뿐 아니라 실제 Helm release가 `failed`로 남았던 상태와 UI 접속 전에 확인해야 할 조건도 구분했다.

## 01. 구축 목적과 구성

Kubespray로 구성한 Kubernetes 클러스터에 Helm을 설치하고, Helm Chart를 이용해 Argo CD를 배포한다.

Argo CD는 Git 저장소에 선언된 Kubernetes manifest와 클러스터의 실제 상태를 비교하고, 설정에 따라 선언 상태로 동기화하는 GitOps CD 도구다. 애플리케이션 소스 빌드·테스트와 배포 manifest 관리를 분리하면 CI는 이미지 생성에 집중하고 CD는 Git 저장소의 변경을 감시하는 구조를 만들 수 있다.

이번 실습은 기존 Cilium 및 Hubble 구성을 변경하지 않고 `argocd` namespace에 Argo CD를 별도로 배치하는 것을 목표로 한다.

| 항목 | 구성 |
| --- | --- |
| 가상화 | VMware Fusion |
| Kubernetes 배포 | Kubespray + Ansible |
| 노드 | controlplane 1대 + worker 2대 |
| 컨테이너 런타임 | containerd |
| CNI | Cilium |
| 관측 | Hubble |
| Argo CD 설치 방식 | Helm Chart |
| Namespace | argocd |

실습 당시 기록한 노드 주소는 다음과 같다. VM 네트워크를 변경했다면 현재 주소를 다시 확인해야 한다.

| 노드 | IP |
| --- | --- |
| controlplane | 172.16.175.131 |
| worker1 | 172.16.175.132 |
| worker2 | 172.16.175.133 |

## 02. Kubernetes context 확인

Helm은 Kubernetes API에 연결해 Chart를 설치하므로, Helm을 실행하는 머신의 kubeconfig가 대상 클러스터를 가리켜야 한다.

```bash
kubectl config current-context
kubectl cluster-info
kubectl get nodes -o wide
```

![Kubespray 3노드 클러스터 상태](/assets/images/posts/2026-12-30-kubespray-helm-argocd/01-cluster-status.png)

Kubespray controlplane에서는 관리자 kubeconfig를 명시할 수 있다.

```bash
export KUBECONFIG=/etc/kubernetes/admin.conf
```

Helm 명령 자체가 실행되는지보다 Helm이 의도한 Kubernetes API endpoint와 인증 정보를 사용하는지 확인하는 것이 중요하다.

## 03. Helm 설치

Helm 3 설치 스크립트를 내려받고 실행한다.

```bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh
helm version
```

실습 기록에서는 `v3.22.2`가 출력됐다.

![controlplane에서 Helm 설치 결과 확인](/assets/images/posts/2026-12-30-kubespray-helm-argocd/02-helm-install.png) 설치 스크립트는 공식 Helm 저장소에서 가져온다. 운영 환경에서는 설치 시점에 따라 달라지는 최신 버전을 무조건 사용하기보다 조직의 소프트웨어 정책에 맞춰 버전을 고정하고 검증하는 편이 안전하다.

## 04. Argo CD namespace 및 Helm repository 준비

Argo CD 전용 namespace를 생성한다.

```bash
kubectl create namespace argocd
```

공식 Argo Helm Chart 저장소를 등록하고 index를 갱신한다.

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm repo list
helm search repo argo/argo-cd
```

저장소 등록 및 갱신 결과:

![Argo Helm repository 등록 및 업데이트](/assets/images/posts/2026-12-30-kubespray-helm-argocd/03-helm-repo-update.png)

등록된 저장소:

![Helm repository 목록](/assets/images/posts/2026-12-30-kubespray-helm-argocd/04-helm-repo-list.png)

검색된 Argo CD Chart와 버전:

![Argo CD Helm Chart 검색 결과](/assets/images/posts/2026-12-30-kubespray-helm-argocd/05-argocd-chart-search.png)

## 05. Argo CD 설치 시도

`argocd` namespace에 Argo CD Chart를 설치한다.

```bash
helm install argocd argo/argo-cd \
  --namespace argocd
```

설치 결과는 Helm release와 Kubernetes 리소스를 함께 확인해야 한다.

```bash
helm list -n argocd
helm status argocd -n argocd
kubectl get pods -n argocd -o wide
kubectl get svc -n argocd
kubectl get events -n argocd --sort-by=.lastTimestamp
```

Pod가 생성된 직후에는 이미지 다운로드나 초기화 과정으로 인해 잠시 `ContainerCreating` 또는 `Pending` 상태일 수 있다. 정상적인 생성 과정인지 확인하려면 상태 변화를 관찰한다.

```bash
kubectl get pods -n argocd -w
```

설치가 실패한 경우 namespace를 바로 삭제하거나 재설치하기보다 Helm 상태, 이벤트, 생성된 Job과 리소스를 먼저 확인한다.

```bash
helm history argocd -n argocd
helm get all argocd -n argocd
kubectl get all -n argocd
kubectl get jobs,pods,deployments,statefulsets,services -n argocd
kubectl describe pods -n argocd
```

### 5.1. 실습 중 확인된 실패 상태

실습 중 `helm list -n argocd`에서 Release 상태가 `failed`로 표시된 시점이 있었다. 다만 이후 캡처에서는 Kubernetes 리소스가 실제로 생성되고 Ready 상태에 도달한 것이 확인된다. 따라서 Helm release 상태와 런타임 리소스 상태를 별도로 기록한다.

| 항목 | 확인 결과 |
| --- | --- |
| Release | argocd |
| Namespace | argocd |
| Revision | 1 |
| Helm 상태 | failed |
| Chart | argo-cd-10.20.15 |
| App Version | v3.6.7 |
| Redis secret-init Job | Completed |
| 런타임 상태 | 후속 캡처에서 구성요소 Pod 7개 모두 1/1 Running |
| Deployment / StatefulSet | Deployment 6개 1/1, StatefulSet 1개 1/1 Ready |
| Service | `argocd-server` 등 Service 생성 확인 |

![Argo CD 구성요소 Pod, Service 및 Workload 상태](/assets/images/posts/2026-12-30-kubespray-helm-argocd/06-argocd-workloads-services.png)

이 결과는 `helm list`의 `failed` 상태와 Kubernetes 리소스의 실제 실행 상태가 서로 일치하지 않았음을 보여준다. 스크린샷만으로 Helm 실패 원인을 단정할 수는 없다. 운영 환경에서는 `helm status`, `helm get hooks`, namespace 이벤트 및 Job 로그를 함께 확인해야 한다. 반대로 Pod가 모두 Running이라고 해도 Helm release의 상태가 자동으로 정상화되는 것은 아니다.

## 06. Argo CD 웹 UI 접근과 포트 포워딩

Argo CD Server Service와 Pod가 준비된 뒤에는 controlplane VM에서 포트 포워딩을 실행해 Mac 호스트에서 UI에 접근할 수 있다. 실습 화면에서 사용한 로컬 포트는 `8080`이다.

controlplane VM에서 실행하는 예시는 다음과 같다.

```bash
kubectl port-forward --address 0.0.0.0 \
  svc/argocd-server \
  -n argocd 8080:443
```

Mac 호스트 브라우저에서 접속한 주소는 다음과 같다.

```text
https://172.16.175.131:8080
```

`kubectl port-forward`의 왼쪽 값은 로컬 포트이고 오른쪽 값은 Service 포트다. 따라서 `8080:443`으로 포워딩했다면 브라우저도 `8080`으로 접속해야 한다.

![Argo CD 로그인 화면](/assets/images/posts/2026-12-30-kubespray-helm-argocd/07-argocd-login.png)

또한 `--address 0.0.0.0`을 지정하지 않으면 kubectl port-forward는 기본적으로 VM 내부 loopback 주소에 바인딩된다. 이 경우 Mac 호스트에서 VM의 IP 주소로 접근할 수 없다. 실습 중에는 로그인 화면에 이어 Applications 화면도 확인했다. 다만 화면에 `No applications available`이 표시되므로, 이 단계는 Argo CD UI 접근 확인이지 GitOps Application 배포 검증은 아니다.

![Argo CD Applications 화면 - 등록된 Application 없음](/assets/images/posts/2026-12-30-kubespray-helm-argocd/08-argocd-applications.png)

포트 포워딩 프로세스가 실행 중이어야 연결이 유지되며, 터미널에서 `Ctrl+C`를 누르면 종료된다. 자체 서명 인증서를 사용하는 초기 구성에서는 브라우저가 인증서 경고를 표시할 수 있으므로 실습 환경의 접속 대상과 인증서를 확인한다.

## 07. 초기 admin 계정

Argo CD 구성요소가 정상적으로 배포된 경우 초기 admin 비밀번호는 설치 직후 생성되는 Secret에서 확인할 수 있다.

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d
echo
```

| 항목 | 값 |
| --- | --- |
| Username | admin |
| Password | 위 명령으로 조회한 Secret 값 |

초기 비밀번호는 공개 문서나 Git 저장소에 기록하지 않는다. 로그인 후 안전한 비밀번호로 변경하고, 초기 Secret의 보관 및 삭제 여부는 운영 정책에 따라 결정한다.

로그인 화면과 Applications 화면까지 확인했지만, 이 캡처에는 초기 Secret에서 비밀번호를 읽어 로그인하는 과정이나 비밀번호 변경 결과는 포함되어 있지 않다. 실제 환경에서는 조회한 초기 비밀번호를 공개 저장소에 기록하지 않고 로그인 직후 변경한다.

## 08. GitOps 배포 흐름

Argo CD를 구축한 뒤에는 애플리케이션 소스 저장소와 Kubernetes 배포 manifest 저장소를 분리해 관리할 수 있다.

```text
Application Repository
        |
        | GitHub Actions
        v
Build / Test / Container Image
        |
        v
Container Registry
        |
        v
GitOps Repository
        |
        | Argo CD watches Git
        v
Argo CD
        |
        | Sync
        v
Kubernetes Cluster
```

![Git 기반 CI/CD와 Argo CD 동기화 흐름](/assets/images/posts/2026-12-30-kubespray-helm-argocd/09-gitops-workflow.png)

Argo CD Application은 Git 저장소 URL, branch 또는 revision, manifest 경로, 배포 대상 cluster와 namespace를 정의한다.

자동 동기화를 활성화하면 Git 저장소의 선언 상태를 기준으로 Kubernetes 리소스를 동기화할 수 있다. `prune`은 Git에서 제거된 리소스를 클러스터에서도 삭제할 수 있고, `selfHeal`은 클러스터의 수동 변경을 Git 선언 상태로 되돌릴 수 있으므로 적용 범위를 이해한 뒤 활성화해야 한다.

## 09. 검증 체크리스트

```bash
# Helm release 상태
helm list -n argocd
helm status argocd -n argocd

# Argo CD Pod 및 Service
kubectl get pods -n argocd -o wide
kubectl get svc -n argocd

# 실패 원인 확인
kubectl get events -n argocd --sort-by=.lastTimestamp
kubectl get jobs -n argocd
kubectl describe pods -n argocd
```

- [ ] Helm release 상태가 `deployed`인지 확인
- [ ] Argo CD 구성요소 Pod가 모두 Ready인지 확인
- [ ] `argocd-server` Service가 생성됐는지 확인
- [ ] 포트 포워딩의 로컬 포트와 브라우저 접속 포트가 일치하는지 확인
- [x] Argo CD 로그인 화면과 Applications 화면 접근 확인
- [ ] Git repository 등록 및 연결 확인
- [ ] Application 생성, Sync 및 Self-heal 동작 검증

Applications 화면에는 등록된 Application이 없었으므로, GitOps 동기화는 후속 실습 항목으로 남긴다.

## 10. 참고 자료

- [Helm 공식 설치 문서](https://helm.sh/docs/intro/install/)
- [Argo CD 공식 문서](https://argo-cd.readthedocs.io/)
- [Argo Helm Chart](https://github.com/argoproj/argo-helm)
- [Kubespray](https://github.com/kubernetes-sigs/kubespray)

---

원본 Notion: [Kubespray Kubernetes에 Helm 설치 및 Argo CD 구축](https://app.notion.com/p/446aa16a5aa481a38aa7cb69de638265)
