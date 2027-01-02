---
layout: post
title: "Kubernetes 1.36 + Cilium 환경에서 gRPC 서비스 구성과 트래픽 흐름 분석"
date: 2027-01-02
categories: ["DevOps","Cloud","Network"]
tags: ["Kubernetes","Kubespray","Cilium","gRPC","HTTP/2","Protocol Buffers","Hubble","Containerd","NetworkPolicy"]
notion_source: "https://app.notion.com/p/446aa16a5aa4816da44bd1b49015fdd0"
---
> 문서 기준: 2027-01-02 KST. 이 글은 VMware Fusion 기반 3노드 Kubespray 클러스터에서 gRPC 서비스의 설계, 컨테이너 빌드, Kubernetes 배포 및 Health Checking 검증 과정을 정리한다. 2027-01-02 기준 gRPC Health 서버 이미지의 로컬 빌드·3개 노드 이미지 로드·Kubernetes 실행과 worker 노드 간 Health RPC 호출까지 확인했다. Hubble의 grpc-lab Flow 시각화, REST API 및 성능 비교, GitHub Actions·GHCR·Argo CD 기반 자동 빌드/배포 파이프라인은 아직 후속 작업이며, 확인된 결과와 미완료 항목을 마지막 절에 구분해 기록한다.



## 1. 현재 Kubernetes 실습 환경

현재 실습 환경은 Intel MacBook Pro의 VMware Fusion 위에 Ubuntu VM 3대를 구성하고, Kubespray와 Ansible로 Kubernetes를 배포한 구조다.

| 구분 | 현재 환경 |
| --- | --- |
| 가상화 | VMware Fusion |
| 가상 네트워크 | vmnet8 NAT, 172.16.175.0/24 |
| NAT Gateway | 172.16.175.2 |
| Control Plane | controlplane / 172.16.175.131 |
| Worker 1 | worker1 / 172.16.175.132 |
| Worker 2 | worker2 / 172.16.175.133 |
| 게스트 OS | Ubuntu 26.04.1 LTS |
| Kubernetes | v1.36.4 |
| 배포 도구 | Kubespray v2.32.0 / Ansible |
| 컨테이너 런타임 | containerd 2.3.5 |
| CNI | Cilium |
| Service CIDR | 10.233.0.0/18 (Inventory 설정 기준) |
| Pod CIDR | 10.233.64.0/18 (Inventory 설정 기준) |
| kube-proxy 모드 | IPVS (Inventory 설정 기준, 실제 데이터 경로는 별도 확인) |
| 관측 | Hubble 및 DNS / Drop / TCP / Flow 지표 설정 |

노드와 런타임 정보는 구축·장애 분석 문서의 마지막 확인값을 기준으로 했다. 실제 실습 직전에는 다음 명령으로 현재 상태를 다시 확인한다.

```bash
kubectl version
kubectl get nodes -o wide
kubectl get pods -n kube-system -o wide
kubectl get svc -A
cilium status --verbose
```

![Notion 이미지 1]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/01-abe04732.png' | relative_url }})

## 2. gRPC란 무엇인가?

gRPC는 클라이언트가 원격 서버의 메서드를 로컬 함수를 호출하듯 실행할 수 있도록 만든 RPC(Remote Procedure Call) 프레임워크다. 기본적으로 Protocol Buffers를 인터페이스 정의 언어(IDL)와 메시지 직렬화 형식으로 사용하고, HTTP/2 기반 전송을 지원한다.

일반적인 REST API가 URL과 HTTP 메서드를 중심으로 리소스에 접근한다면, gRPC는 `Service`와 `RPC Method`를 계약으로 정의한다.

네트워크 요청으로 보내기 위해 Protobuf를 직렬화(Serialization) 및 역직렬화(Deserialization)하는 작업은 JSON 형태의 직렬화/역직렬화 보다 빠르다. 또한 gRPC의 네트워크 속도가 HTTP POST/GET 속도보다 빠르다. 특히 POST 요청 시 많은 차이를 보인다. 자세한 내용은 [Mobile gRPC Benchmarks ](https://github.com/david-cao/gRPCBenchmarks)문서를 참고한다.

![Notion 이미지 2]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/02-7233da6c.png' | relative_url }})

예를 들어 다음과 같이 서비스 계약을 선언한다.

```proto
syntax = "proto3";

package demo.v1;

option go_package = "example.com/grpc-greeter/gen/demo/v1;demov1";

service Greeter {
  rpc SayHello(HelloRequest) returns (HelloReply);
}

message HelloRequest {
  string name = 1;
}

message HelloReply {
  string message = 1;
}
```

`protoc`와 언어별 gRPC 플러그인으로 이 정의를 컴파일하면 클라이언트 Stub과 서버 인터페이스를 생성할 수 있다. 서버와 클라이언트가 서로 다른 언어로 구현되어도 같은 `.proto` 계약을 공유할 수 있다는 것이 큰 장점이다.

### RPC 호출 유형

| 유형 | 동작 | 사용 예 |
| --- | --- | --- |
| Unary | 요청 1회 → 응답 1회 | 사용자 조회, 설정 조회 |
| Server Streaming | 요청 1회 → 서버 응답 여러 건 | 로그·이벤트 구독 |
| Client Streaming | 클라이언트 메시지 여러 건 → 서버 응답 1회 | 파일 조각 업로드, 집계 |
| Bidirectional Streaming | 양쪽이 스트림으로 메시지 교환 | 실시간 상태 동기화, 양방향 제어 |

gRPC는 JSON을 HTTP로 전달하는 방식이 아니다. HTTP/2 스트림과 프레임을 사용하고, 메시지는 Protobuf 등으로 직렬화된다. 따라서 일반적인 HTTP/1.1 REST 백엔드와 동일한 방식으로 Ingress나 프록시를 구성하면 프로토콜 협상 또는 업스트림 연결 단계에서 문제가 발생할 수 있다.

## 3. 현재 클러스터에서의 gRPC 트래픽 흐름

이번 실습에서는 클러스터 내부 마이크로서비스 간 통신을 우선 대상으로 한다. 외부 공개는 내부 통신이 검증된 후 Ingress-NGINX를 통해 확장하는 순서가 적절하다.

```txt
[gRPC Client Pod]
       |
       | DNS: grpc-server.grpc-lab.svc.cluster.local:50051
       v
[Kubernetes Service: grpc-server]
       |
       | Service VIP → EndpointSlice
       v
[Cilium / Kubernetes Service datapath]
       |
       +-----------------------+
       |                       |
       v                       v
[grpc-server Pod #1]   [grpc-server Pod #2]
       |                       |
       +------ gRPC 응답 -------+
```

### 호출 과정

1. 클라이언트는 `grpc-server.grpc-lab.svc.cluster.local` 이름으로 서버를 찾는다.
2. CoreDNS가 해당 Service의 ClusterIP를 반환한다.
3. 클라이언트는 TCP 50051 포트로 HTTP/2 연결을 만든다.
4. Kubernetes Service의 EndpointSlice에는 준비 상태인 서버 Pod IP와 포트가 반영된다.
5. 실제 Service 데이터 경로(IPVS 또는 Cilium의 eBPF Service 처리 등)가 연결을 선택된 Endpoint로 전달한다.
6. 서버는 HTTP/2 스트림에서 RPC 메서드와 Protobuf 메시지를 처리하고 응답한다.

여기서 중요한 것은 **Service는 안정적인 서비스 이름과 가상 IP를 제공하고, 실제 Pod 주소 목록은 EndpointSlice가 관리한다**는 점이다. Pod가 재생성되더라도 클라이언트가 Pod IP를 직접 관리할 필요가 없다.

### gRPC와 Kubernetes Service의 로드밸런싱 차이

![Notion 이미지 3]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/03-262589cc.png' | relative_url }})

gRPC는 HTTP/2 연결과 Channel을 재사용하는 경우가 많다. 하나의 TCP 연결 안에 여러 RPC가 HTTP/2 Stream으로 전달될 수 있다.

따라서 ClusterIP Service가 새 TCP 연결을 특정 Pod로 전달했다고 해서, 그 연결 안의 모든 RPC가 매번 다른 Pod로 분산되는 것은 아니다. 장시간 유지되는 하나의 gRPC Channel은 선택된 백엔드와 계속 통신할 수 있다.

| 구분 | 분산이 일어나는 단위 |
| --- | --- |
| 일반적인 Kubernetes Service 전달 | TCP 연결 / Flow |
| 하나의 재사용 gRPC Channel | 같은 HTTP/2 연결 안의 여러 RPC |
| gRPC Client-side Load Balancing | 클라이언트가 인식한 Backend 주소와 정책에 따라 RPC별 선택 가능 |

백엔드별 RPC 분산이 중요하다면 다음 방법을 검토한다.

- gRPC Client-side Load Balancing: DNS Resolver가 복수 Endpoint를 인식하도록 구성하고, 언어별 지원 범위에 맞춰 `round_robin` 등을 설정한다.
- Headless Service: ClusterIP 대신 Pod Endpoint 주소를 DNS 응답으로 제공해 클라이언트가 백엔드를 직접 인식하게 한다.
- Proxy 기반 로드밸런싱: gRPC 요청을 이해하는 프록시 또는 서비스 메시를 앞에 둔다.

## 4. gRPC 애플리케이션 배포 설계

실습 Namespace는 기존 워크로드와 분리해 `grpc-lab`으로 구성한다. 프로토콜 성능 비교의 기준선은 서버 Deployment 1개 Replica로 고정하고, 클라이언트는 Service DNS 이름으로 접근한다. 이후 Replica를 2개 이상으로 늘리는 테스트는 별도의 Service 및 gRPC Client-side Load Balancing 실험으로 분리한다.

### 4.1 배포 매니페스트


아래의 `ghcr.io/callmelyrik-a11y/grpc-k8s-benchmark:v0.1.0`은 직접 빌드해 Registry에 Push한 애플리케이션 이미지로 교체해야 한다. 


```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: grpc-lab
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: grpc-server
  namespace: grpc-lab
  labels:
    app: grpc-server
spec:
  replicas: 1
  selector:
    matchLabels:
      app: grpc-server
  template:
    metadata:
      labels:
        app: grpc-server
    spec:
      containers:
        - name: grpc-server
          image: ghcr.io/callmelyrik-a11y/grpc-k8s-benchmark:v0.1.0
          imagePullPolicy: IfNotPresent
          ports:
            - name: grpc
              containerPort: 50051
              protocol: TCP
          startupProbe:
            grpc:
              port: 50051
              service: startup
            periodSeconds: 5
            failureThreshold: 30
          readinessProbe:
            grpc:
              port: 50051
              service: readiness
            periodSeconds: 5
            timeoutSeconds: 2
          livenessProbe:
            grpc:
              port: 50051
              service: liveness
            periodSeconds: 10
            timeoutSeconds: 2
            failureThreshold: 3
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 256Mi
---
apiVersion: v1
kind: Service
metadata:
  name: grpc-server
  namespace: grpc-lab
spec:
  type: ClusterIP
  selector:
    app: grpc-server
  ports:
    - name: grpc
      protocol: TCP
      port: 50051
      targetPort: grpc
      appProtocol: kubernetes.io/h2c
```

`appProtocol: kubernetes.io/h2c`는 평문 HTTP/2를 사용한다는 구현체용 힌트다. 이 값 자체가 애플리케이션을 HTTP/2로 바꾸거나 TLS를 활성화하는 것은 아니다. 서버가 실제로 HTTP/2 기반 gRPC를 제공해야 한다.

서버는 Pod IP에서 요청을 받을 수 있도록 `0.0.0.0:50051`에 바인딩해야 한다. `127.0.0.1`에만 바인딩하면 다른 Pod나 kubelet이 Pod IP로 연결하는 방식의 접근·Probe가 실패할 수 있다.



### 이미지 빌드 환경 구축



- grpcurl 설치

```py
cd /tmp

wget https://github.com/fullstorydev/grpcurl/releases/download/v1.9.4/grpcurl_1.9.4_linux_amd64.tar.gz

```

![Notion 이미지 4]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/04-d688f998.png' | relative_url }})



```py
tar -xzf grpcurl_1.9.4_linux_x86_64.tar.gz
```

![Notion 이미지 5]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/05-96319460.png' | relative_url }})





grpcurl 버젼 확인

```py
sudo install -m 755 grpcurl /usr/local/bin/grpcurl
grpcurl -version

grpcurl v1.9.4
```





- go 설치

```py
cd /tmp

wget https://go.dev/dl/go1.26.12.linux-amd64.tar.gz

sudo tar -C /usr/local -xzf go1.26.12.linux-amd64.tar.gz

echo 'export PATH=$PATH:/usr/local/go/bin:$HOME/go/bin' >> ~/.profile

source ~/.profile

go version
```

![Notion 이미지 6]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/06-d8fe92fc.png' | relative_url }})



- go 모듈 생성

```py
cd ~/test-grpc

go mod init github.com/callmelyrik-a11y/grpc-k8s-benchmark

go get google.golang.org/grpc

go mod tidy
```



- protoc 설치

```py
sudo apt-get update
sudo apt-get install -y protobuf-compiler

protoc --version
```

![Notion 이미지 7]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/07-d1451c02.png' | relative_url }})



- **containerd 빌드 환경 확인**

```py
sudo systemctl status containerd --no-pager
```



![Notion 이미지 8]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/08-ba991997.png' | relative_url }})



- **BuildKit 설치**

```py
cd /tmp

wget https://github.com/moby/buildkit/releases/download/v0.20.2/buildkit-v0.20.2.linux-amd64.tar.gz

sudo tar -xzf buildkit-v0.20.2.linux-amd64.tar.gz -C /usr/local
```

![Notion 이미지 9]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/09-9f1d2a94.png' | relative_url }})





buildkitd —version



![Notion 이미지 10]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/10-1d1a915f.png' | relative_url }})



- **BuildKit systemd 서비스 구성**

```txt
sudo tee /etc/systemd/system/buildkit.service > /dev/null <<'EOF'
[Unit]
Description=BuildKit
Documentation=https://github.com/moby/buildkit
After=containerd.service
Requires=containerd.service

[Service]
Type=simple
ExecStart=/usr/local/bin/buildkitd --addr unix:///run/buildkit/buildkitd.sock --oci-worker=false --containerd-worker=true --containerd-worker-namespace=k8s.io
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF
```



- 서비스 시작

```py
sudo systemctl daemon-reload
sudo systemctl enable --now buildkit
```



- 정상 작동 확인

```py
sudo systemctl status buildkit --no-pager

sudo buildctl debug workers
```

![Notion 이미지 11]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/11-cda9d6b8.png' | relative_url }})



```txt
cd /test-grpc

kubectl apply --dry-run=client -f grpc.yaml
kubectl diff -f grpc.yaml
```

![Notion 이미지 12]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/12-0e34961c.png' | relative_url }})

### 4.2 gRPC Health Checking 서버 코드 작성

공식 gRPC Health Checking 서버를 구현하자. 기존 Kubernetes Probe가 호출하는 `startup`, `readiness`, `liveness` 서비스를 모두 등록

```py
cd ~/test-grpc
mkdir -p cmd/server
```



- 서버 코드 작성

```py
cat > cmd/server/main.go <<'EOF'
package main

import (
	"context"
	"log"
	"net"
	"os"
	"os/signal"
	"syscall"

	"google.golang.org/grpc"
	"google.golang.org/grpc/health"
	healthpb "google.golang.org/grpc/health/grpc_health_v1"
)

const port = ":50051"

func main() {
	lis, err := net.Listen("tcp", port)
	if err != nil {
		log.Fatalf("failed to listen: %v", err)
	}

	server := grpc.NewServer()
	healthServer := health.NewServer()

	healthpb.RegisterHealthServer(server, healthServer)

	services := []string{"", "startup", "readiness", "liveness"}

	for _, service := range services {
		healthServer.SetServingStatus(
			service,
			healthpb.HealthCheckResponse_SERVING,
		)
	}

	log.Printf("gRPC Health Checking server listening on %s", port)

	ctx, stop := signal.NotifyContext(
		context.Background(),
		os.Interrupt,
		syscall.SIGTERM,
	)
	defer stop()

	go func() {
		<-ctx.Done()

		log.Println("Shutting down: marking services NOT_SERVING")

		for _, service := range services {
			healthServer.SetServingStatus(
				service,
				healthpb.HealthCheckResponse_NOT_SERVING,
			)
		}

		server.GracefulStop()
	}()

	if err := server.Serve(lis); err != nil {
		log.Fatalf("gRPC server failed: %v", err)
	}
}
EOF
```



- 의존성 정리 및 컴파일

```py
go mod tidy
go build -o grpc-server ./cmd/server
```

![Notion 이미지 13]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/13-ea5b9816.png' | relative_url }})





### 4.3 Containerfile 작성



** 4.3.1 Containerfile 생성**

`~/test-grpc/Containerfile`에 다음 내용을 작성한다.

```txt
FROM golang:1.26 AS builder

WORKDIR /src

COPY go.mod go.sum ./
RUN go mod download

COPY cmd/ ./cmd/

RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
    go build -trimpath -ldflags="-s -w" \
    -o /out/grpc-server ./cmd/server

FROM scratch

COPY --from=builder /out/grpc-server /grpc-server

USER 65532:65532

EXPOSE 50051

ENTRYPOINT ["/grpc-server"]
```



**4.3.2 Containerfile 생성**

앞서 설치한 Buildkit을 활용하여 이미지를 빌드한다

```py
sudo nerdctl \
  --namespace k8s.io \
  build \
  --buildkit-host unix:///run/buildkit/buildkitd.sock \
  --platform linux/amd64 \
  -t grpc-k8s-benchmark:v0.1.0 \
  -f Containerfile .
```

![Notion 이미지 14]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/14-2839e38b.png' | relative_url }})




이미지 빌드까지 성공했는지 확인



```py
kim@controlplane:~/test-grpc$ sudo nerdctl --nsmespace k8d.io images | grep grpc-k8s-benchmark
FATA[0000] unknown flag: --nsmespace
kim@controlplane:~/test-grpc$ sudo nerdctl --namespace k8s.io images | grep grpc-k8s-benchmark
grpc-k8s-benchmark                                     v0.1.0                                                         d459d78d2482    42 seconds ago    linux/amd64    10.43MB    4.171MB
```



**현재는 로컬 레지스트리가 없기때문에 controlplane에서 빌드한 이미지를 worker1, worker2에도 전달해야 한다. **Kubernetes Pod가 어느 노드에 배치되더라도 이미지를 사용할 수 있도록 하기위함이다.





**4.3.3 **이미지 아키이브 파일 생성

```py
sudo nerdctl --namespace k8s.io save \
  -o /tmp/grpc-k8s-benchmark-v0.1.0.tar \
  grpc-k8s-benchmark:v0.1.0
```



![Notion 이미지 15]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/15-ff8f1d86.png' | relative_url }})



**4.3.4 worker1,2 노드로 전송**

![Notion 이미지 16]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/16-4c6965a8.png' | relative_url }})



**4.3.5 worker1, worker2에서 이미지 Load**

```py
sudo nerdctl --namespace k8s.io load \
  -i /tmp/grpc-k8s-benchmark-v0.1.0.tar
```

이후 확인

```py
sudo nerdctl --namespace k8s.io images | grep grpc-k8s-benchmark
```

![Notion 이미지 17]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/17-4e3dc7cd.png' | relative_url }})



worker2

![Notion 이미지 18]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/18-6489d84e.png' | relative_url }})





이제 **Kubernetes Deployment가 실제로 로컬 이미지를 사용하도록 변경하고 gRPC Health Checking을 검증한다.**

이미지는 세 노드에 직접 로드했으므로 GHCR에서 이미지를 내려받을 필요가 없다. 따라서 로컬 레지스트리`docker.io/library/grpc-k8s-benchmark:v0.1.0` 로 경로를 수정하고, `imagePullPolicy: Never`로 설정해서 로컬 이미지 사용을 명확히 한다.





![Notion 이미지 19]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/19-14aa41a6.png' | relative_url }})

yaml 파일 적용

![Notion 이미지 20]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/20-46a8416d.png' | relative_url }})

![Notion 이미지 21]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/21-01d2762c.png' | relative_url }})

### 4.4 grpc healthcheck Test

1. gRPC Health Check 실제 요청
2. Kubernetes Probe 및 Service 확인
3. Hubble에서 gRPC TCP 흐름 관찰



배포 상태 최종 확인

```py
kim@controlplane:~/test-grpc$ kubectl get pods -n grpc-lab -o wide
kubectl get svc,endpoints -n grpc-lab
kubectl describe deployment grpc-server -n grpc-lab
NAME                          READY   STATUS    RESTARTS   AGE     IP             NODE      NOMINATED NODE   READINESS GATES
grpc-server-849d57887-w64nk   1/1     Running   0          7m14s   10.233.65.12   worker1   <none>           <none>
Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice
NAME                  TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)     AGE
service/grpc-server   ClusterIP   10.233.18.73   <none>        50051/TCP   22h

NAME                    ENDPOINTS            AGE
endpoints/grpc-server   10.233.65.12:50051   22h
Name:                   grpc-server
Namespace:              grpc-lab
CreationTimestamp:      Fri, 01 Jan 2027 16:49:05 +0900
Labels:                 app=grpc-server
Annotations:            deployment.kubernetes.io/revision: 3
Selector:               app=grpc-server
Replicas:               1 desired | 1 updated | 1 total | 1 available | 0 unavailable
StrategyType:           RollingUpdate
MinReadySeconds:        0
RollingUpdateStrategy:  25% max unavailable, 25% max surge
Pod Template:
  Labels:  app=grpc-server
  Containers:
   grpc-server:
    Image:      docker.io/library/grpc-k8s-benchmark:v0.1.0
    Port:       50051/TCP (grpc)
    Host Port:  0/TCP (grpc)
    Limits:
      cpu:     500m
      memory:  256Mi
    Requests:
      cpu:         100m
      memory:      128Mi
    Liveness:      grpc <pod>:50051 liveness delay=0s timeout=2s period=10s #success=1 #failure=3
    Readiness:     grpc <pod>:50051 readiness delay=0s timeout=2s period=5s #success=1 #failure=3
    Startup:       grpc <pod>:50051 startup delay=0s timeout=1s period=5s #success=1 #failure=30
    Environment:   <none>
    Mounts:        <none>
  Volumes:         <none>
  Node-Selectors:  <none>
  Tolerations:     <none>
Conditions:
  Type           Status  Reason
  ----           ------  ------
  Available      True    MinimumReplicasAvailable
  Progressing    True    NewReplicaSetAvailable
OldReplicaSets:  grpc-server-5646df56dc (0/0 replicas created), grpc-server-85675cd494 (0/0 replicas created)
NewReplicaSet:   grpc-server-849d57887 (1/1 replicas created)
Events:
  Type    Reason             Age    From                   Message
  ----    ------             ----   ----                   -------
  Normal  ScalingReplicaSet  13m    deployment-controller  Scaled up replica set grpc-server-85675cd494 from 0 to 1
  Normal  ScalingReplicaSet  7m14s  deployment-controller  Scaled down replica set grpc-server-5646df56dc from 1 to 0
  Normal  ScalingReplicaSet  7m14s  deployment-controller  Scaled up replica set grpc-server-849d57887 from 0 to 1
  Normal  ScalingReplicaSet  6m45s  deployment-controller  Scaled down replica set grpc-server-85675cd494 from 1 to 0
kim@controlplane:~/test-grpc$
```



**4.5  gRPC Health Check 실제 요청을 위해 별도 클라이언트 pod 생성**

```txt
cd ~/test-grpc
mkdir -p cmd/healthcheck
```



### 4.6 grpc client pod container 수정

"grpc-server.grpc-lab.svc.cluster.local:50051",

```py
package main

import (
	"context"
	"log"
	"time"

	"google.golang.org/grpc"
	"google.golang.org/grpc/credentials/insecure"
	healthpb "google.golang.org/grpc/health/grpc_health_v1"
)

func main() {
	// gRPC 서버에 연결한다.
	// localhost:50051은 kubectl port-forward로 연결한 로컬 포트다.
	// insecure.NewCredentials()는 TLS를 사용하지 않는 평문 연결을 의미한다.
	conn, err := grpc.NewClient(
		"grpc-server.grpc-lab.svc.cluster.local:50051",
		grpc.WithTransportCredentials(insecure.NewCredentials()),
	)
	if err != nil {
		log.Fatalf("gRPC connection creation failed: %v", err)
	}
	defer conn.Close()

	// gRPC 표준 Health Checking API 클라이언트를 생성한다.
	client := healthpb.NewHealthClient(conn)

	// 서버에서 등록한 Health 서비스들을 순서대로 검사한다.
	// 빈 문자열("")은 서버 전체의 기본 Health 상태를 확인한다.
	services := []string{
		"",
		"startup",
		"readiness",
		"liveness",
	}

	for _, service := range services {
		// 각 Health Check 요청에 최대 3초의 제한 시간을 설정한다.
		ctx, cancel := context.WithTimeout(
			context.Background(),
			3*time.Second,
		)

		// 지정한 서비스의 Health 상태를 요청한다.
		resp, err := client.Check(ctx, &healthpb.HealthCheckRequest{
			Service: service,
		})

		// 요청이 끝났으므로 Context 리소스를 해제한다.
		cancel()

		// RPC 요청 자체가 실패하면 오류를 출력하고 프로그램을 종료한다.
		if err != nil {
			log.Fatalf("service=%q health check failed: %v", service, err)
		}

		// 서버가 반환한 Health 상태를 출력한다.
		// SERVING: 서비스가 정상적으로 요청을 처리할 수 있음.
		// NOT_SERVING: 서비스가 요청을 처리할 수 없는 상태.
		log.Printf("service=%q status=%s", service, resp.Status)
	}
}
```



### 4.7 클라이언트 전용 Containerfile 수정

```py
# Go 1.26 공식 이미지를 빌드 환경으로 사용한다.
# 이 단계에서는 Go 컴파일러와 의존성 패키지가 필요하다.
FROM golang:1.26 AS builder

# 컨테이너 내부의 작업 디렉터리를 /src로 설정한다.
WORKDIR /src

# Go 모듈 설정과 의존성 잠금 파일을 현재 디렉터리로 복사한다.
COPY go.mod go.sum ./

# go.mod와 go.sum에 명시된 의존성 패키지를 다운로드한다.
RUN go mod download

# gRPC Health Check 클라이언트 소스 코드만 복사한다.
COPY cmd/healthcheck/ ./cmd/healthcheck/

# Linux AMD64 환경에서 정적 실행 파일을 빌드한다.
# CGO_ENABLED=0: C 라이브러리 의존성을 제거한다.
# GOOS=linux: Linux 실행 파일을 생성한다.
# GOARCH=amd64: AMD64 아키텍처를 대상으로 한다.
# -trimpath: 빌드 경로 정보를 제거한다.
# -ldflags="-s -w": 디버그 심볼과 DWARF 정보를 제거해 크기를 줄인다.
RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
    go build -trimpath -ldflags="-s -w" \
    -o /out/grpc-healthcheck ./cmd/healthcheck

# 두 번째 단계에서는 실행에 필요한 최소 환경만 구성한다.
# scratch는 파일이 없는 빈 베이스 이미지다.
FROM scratch

# 빌드 단계에서 생성한 실행 파일만 복사한다.
COPY --from=builder /out/grpc-healthcheck /grpc-healthcheck

# root가 아닌 UID/GID 65532로 실행한다.
# 컨테이너 권한을 최소화하기 위한 설정이다.
USER 65532:65532

# 컨테이너가 시작되면 Health Check 클라이언트를 실행한다.
ENTRYPOINT ["/grpc-healthcheck"]
```



### 4.8 클라이언트 이미지 재빌드

```py
sudo nerdctl --namespace k8s.io build \
  --buildkit-host unix:///run/buildkit/buildkitd.sock \
  --platform linux/amd64 \
  -t grpc-healthcheck:v0.1.0 \
  -f Containerfile.client .
```

![Notion 이미지 22]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/22-6874e585.png' | relative_url }})



클라이언트 이미지 생성 확인

![Notion 이미지 23]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/23-fe060068.png' | relative_url }})



클라이언트가 Service DNS를 사용하고 있는지 확인

```py
kim@controlplane:~/test-grpc$ grep -n -A 5 'grpc.NewClient' cmd/healthcheck/main.go
14:     conn, err := grpc.NewClient(
15-             "grpc-server.grpc-lab.svc.cluster.local:50051",
16-             grpc.WithTransportCredentials(insecure.NewCredentials()),
17-     )
18-     if err != nil {
19-             log.Fatal(err)
```



이제 이전처럼 worker1,2로 이미지를 전송해야 한다.



이미지르 tar 파일로 아카이빙

![Notion 이미지 24]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/24-9fd209c4.png' | relative_url }})

worker1,2로 tar 파일 전송

```py
 scp /tmp/grpc-healthcheck-v0.1.0.tar \
 kim@172.16.175.132:/tmp/
 
 scp /tmp/grpc-healthcheck-v0.1.0.tar \
 kim@172.16.175.133:/tmp/


```

![Notion 이미지 25]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/25-1c8b348f.png' | relative_url }})

** **

worker1에서 확인

![Notion 이미지 26]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/26-0ff32708.png' | relative_url }})



worker2에서 확인

![Notion 이미지 27]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/27-5a8b998d.png' | relative_url }})



각 노드에서 이미지 파일 로드

```py
sudo nerdctl --namespace k8s.io load \
  -i /tmp/grpc-healthcheck-v0.1.0.tar
```

![Notion 이미지 28]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/28-0f01aab7.png' | relative_url }})

![Notion 이미지 29]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/29-918c80da.png' | relative_url }})





각 노드에서 이미지 확인

![Notion 이미지 30]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/30-356430bd.png' | relative_url }})

![Notion 이미지 31]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/31-c35ac8d0.png' | relative_url }})





컨트롤 플레인에서 클라이언트 pod 생성

```txt
kubectl run grpc-client \
  -n grpc-lab \
  --image=docker.io/library/grpc-healthcheck:v0.1.0 \
  --image-pull-policy=Never \
  --restart=Never
```



결과 확인

```py
kubectl get pods -n grpc-lab -o wide
```

![Notion 이미지 32]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/32-ccc47c17.png' | relative_url }})



```py
k logs -n grpc-lab grpc-client
```

![Notion 이미지 33]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/33-c049f1f9.png' | relative_url }})

healthcheck에 모두 성공한것을 확인



현재 worker1의 grpc-cllient에서 worker2에 있는 grpc-server에 service를 통해 통신이 되는 구조이다.

![Notion 이미지 34]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/34-61c30636.png' | relative_url }})



### Hubble ui에서 확인

![Notion 이미지 35]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/35-68d429cc.png' | relative_url }})





Flow details에서 상세 내용을 확인한다.



![Notion 이미지 36]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/36-fbf8fe8d.png' | relative_url }})


![Notion 이미지 37]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/37-fc8fcf53.png' | relative_url }})





source,destination pod,ip,port, label, tcp flag등을 확인할 수 있다.





## 5. Cilium Network Policy로 gRPC 통신 제어

gRPC는 일반적인 TCP 위에서 HTTP/2 프레임을 전달하므로, 기본 네트워크 정책에서는 서버 포트 `TCP/50051`을 기준으로 접근을 제한할 수 있다.

예를 들어 `grpc-client` 라벨이 있는 Pod만 `grpc-server`로 접근하도록 Kubernetes NetworkPolicy를 적용한다.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-grpc-client
  namespace: grpc-lab
spec:
  podSelector:
    matchLabels:
      app: grpc-server
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: grpc-client
      ports:
        - protocol: TCP
          port: 50051                                                                           11,13         All
```

이 정책은 같은 Namespace의 `app=grpc-client` Pod에서 `app=grpc-server` Pod의 TCP 50051 포트로 들어오는 연결을 허용한다. 선택된 서버 Pod에 다른 Ingress 정책이 함께 적용되는 경우에는 정책이 허용하는 전체 트래픽을 함께 검토해야 한다.

적용과 확인

```py
k apply -f MyNetworkPolicy.yaml
```

![Notion 이미지 38]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/38-3130e98e.png' | relative_url }})

```py
kubectl get networkpolicy -n grpc-lab
```

![Notion 이미지 39]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/39-962070bf.png' | relative_url }})





```py
kubectl describe networkpolicy allow-grpc-client -n grpc-lab
```

![Notion 이미지 40]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/40-b6b8dc58.png' | relative_url }})

```bash
kubectl get pods -n grpc-lab --show-labels
```

![Notion 이미지 41]({{ '/assets/images/posts/2027-01-02-kubernetes-1-36-cilium-grpc-traffic-flow/41-ca7ba9e2.png' | relative_url }})


이 정책은 Kubernetes 표준 NetworkPolicy 리소스다. Cilium이 실제 CNI로 동작하는 환경에서는 Cilium Agent가 해당 정책을 데이터 플레인에 반영한다. 




또한 Hubble의 기본 가시성은 L3/L4 흐름 중심이다. RPC 메서드명, 요청 메시지, 응답 코드까지 자동으로 모두 보여준다고 가정하면 안 된다. Cilium L7 Proxy와 L7 정책을 적용하면 L7 가시성을 추가할 수 있지만, L7 정책은 단순 관측 설정이 아니라 실제 허용·차단 동작에도 영향을 준다. gRPC 메서드 단위의 지연 시간과 오류율은 애플리케이션 계측 및 OpenTelemetry 기반 Tracing/Metrics와 함께 확인하는 것이 적절하다.

## 6. 배포와 검증 순서

### 6.1 적용 전 클러스터 확인

```bash
kubectl get nodes -o wide
kubectl get pods -n kube-system -o wide
cilium status --verbose
```

Cilium Agent가 정상인지, 모든 노드가 Ready인지 확인하고 실습을 시작한다.

### 6.2 Namespace·Deployment·Service 적용

매니페스트에서 이미지 경로를 실제 빌드 이미지로 변경한 후 적용한다.

```bash
kubectl apply -f grpc-server.yaml

kubectl rollout status deployment/grpc-server   -n grpc-lab   --timeout=180s

kubectl get pods -n grpc-lab -o wide
kubectl get svc grpc-server -n grpc-lab
kubectl get endpointslice -n grpc-lab   -l kubernetes.io/service-name=grpc-server   -o wide
```

EndpointSlice에 Ready 상태의 서버 Pod 주소가 등록되는지 확인한다. Pod가 Running이어도 Readiness Probe가 실패하면 Service의 정상 Endpoint로 사용되지 않을 수 있다.

### 6.3 Service DNS 조회

임시 BusyBox Pod에서 Service DNS가 해석되는지 확인한다.

```bash
kubectl run dns-check   --namespace grpc-lab   --image=busybox:1.36   --restart=Never   --rm -it   -- nslookup grpc-server.grpc-lab.svc.cluster.local
```

기대하는 이름은 다음과 같다.

`grpc-server.grpc-lab.svc.cluster.local`

실제 ClusterIP는 고정값으로 가정하지 않고 Service 조회 결과를 사용한다.

### 6.4 로컬에서 RPC 호출 확인

macOS에 `grpcurl`이 설치되어 있고 서버가 위의 `Greeter` 계약을 구현했다는 전제에서 테스트한다.

```bash
brew install grpcurl

kubectl port-forward   -n grpc-lab   svc/grpc-server   50051:50051
```

다른 터미널에서 로컬 `.proto` 파일을 지정해 호출한다.

```bash
grpcurl   -plaintext   -proto ./proto/greeter.proto   -d '{"name":"Kubespray"}'   127.0.0.1:50051   demo.v1.Greeter/SayHello
```

이 명령은 로컬 포트 포워딩을 이용한 RPC 확인이다. 클러스터 내부 Pod 간 DNS, Cilium NetworkPolicy, 노드 간 패킷 전달까지 검증한 것은 아니다. 해당 경로는 별도 gRPC Client Pod를 배포해 Service DNS를 통해 호출해야 한다.

## 참고 자료

- [gRPC Introduction](https://grpc.io/docs/what-is-grpc/introduction/)
- [gRPC Core Concepts](https://grpc.io/docs/what-is-grpc/core-concepts/)
- [gRPC Performance Best Practices](https://grpc.io/docs/guides/performance/)
- [gRPC Custom Name Resolution](https://grpc.io/docs/guides/custom-name-resolution/)
- [Kubernetes Service](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Kubernetes Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [Cilium Layer 7 Protocol Visibility](https://docs.cilium.io/en/stable/observability/visibility/)
- [Cilium Hubble](https://docs.cilium.io/en/stable/gettingstarted/hubble_intro/)
- [Ingress-NGINX gRPC Example](https://kubernetes.github.io/ingress-nginx/examples/grpc/)

관련 구축 문서: [Mac VMware Fusion 기반 Kubernetes 3노드 구축](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)

## 7. gRPC와 REST 성능 비교 실험 설계

앞서 소개한 Protobuf 직렬화 성능과 gRPC 통신 성능은 현재 Kubernetes 환경에서 직접 측정한다. 실험은 **직렬화 자체의 비용**과 **네트워크를 포함한 RPC 전체 비용**을 분리해서 테스트를 진행한다.

### 

### 7.2 실험 A — Protobuf와 JSON 직렬화·역직렬화

네트워크를 제외하고 동일한 의미의 데이터 객체를 두 형식으로 직렬화한다.

| 항목 | Protobuf | JSON |
| --- | --- | --- |
| 직렬화 | `proto.Marshal` | `json.Marshal` |
| 역직렬화 | `proto.Unmarshal` | `json.Unmarshal` |
| 입력 데이터 | 동일한 필드와 값 | 동일한 필드와 값 |
| 비교 대상 | CPU 시간, 할당 메모리, 결과 크기 | CPU 시간, 할당 메모리, 결과 크기 |

Payload는 단일 숫자·문자열 중심의 작은 데이터, 중첩 객체와 반복 필드가 포함된 데이터, 바이트 필드를 포함한 큰 데이터로 구성한다. 크기 구간은 100B, 1KiB, 10KiB, 100KiB를 기준으로 생성하되 실제 직렬화 결과 바이트 수도 별도로 기록한다.

측정 지표:

- Serialize / Deserialize ns/op 및 ops/sec
- B/op, allocs/op 등 메모리 할당
- 직렬화 결과의 실제 바이트 수
- Payload 크기별 처리량 변화

같은 값을 표현하더라도 JSON과 Protobuf의 스키마·타입 매핑 비용이 완전히 같지는 않다. JSON 객체 생성 비용, Protobuf 객체 생성 비용, 데이터 생성 비용은 측정 구간에서 제외하고 직렬화 함수의 비용을 분리한다. 별도의 End-to-End 실험에서는 역직렬화와 애플리케이션 처리까지 포함한다.

### 7.3 실험 B — HTTP JSON과 gRPC 전체 통신 성능

HTTP POST와 gRPC Unary를 비교하되, 프로토콜과 직렬화 방식의 영향을 구분할 수 있도록 다음 조합을 사용한다.

| 구분 | HTTP 버전 | 데이터 형식 | 의미 |
| --- | --- | --- | --- |
| A | HTTP/1.1 | JSON | 일반적인 REST JSON POST 기준 |
| B | HTTP/2 | JSON | HTTP/2 전송 효과를 분리해 확인 |
| C | HTTP/2 | Protobuf / gRPC Unary | gRPC 기본 비교 대상 |
| D (선택) | HTTP/1.1 | Protobuf | Protobuf 전송 효과를 보조적으로 분리 |

모든 요청은 동일한 의미의 작업을 수행하고 서버는 동등한 응답 데이터를 반환한다. HTTP REST 요청은 POST로 통일한다. GET은 요청 본문 없이 리소스를 조회하는 별도 사용 사례이므로 gRPC RPC 요청과 직접 비교하지 않는다.

**연결 재사용 조건을 반드시 통일한다.**

- Warm connection 측정: HTTP Client의 Keep-Alive 연결과 gRPC Channel을 재사용한다.
- Cold connection 측정: 연결 생성 및 TLS/HTTP2 협상 시간을 포함하되 별도 결과로 분리한다.
- HTTP/2 JSON과 gRPC 모두 HTTP/2를 사용해 Multiplexing 효과를 비교한다.
- 첫 실험에서는 TLS와 압축 조건을 동일하게 맞춘다. 압축을 비활성화한 기준 실험 후 gzip 및 gRPC 메시지 압축을 별도 실험한다.
- 클라이언트와 서버의 언어·런타임·CPU 자원·요청 데이터·동시성 조건을 통일한다.

### 10.4 Kubernetes에서의 실행 위치와 네트워크 경로

기본 측정은 Ingress-NGINX를 거치지 않는 클러스터 내부 East-West 통신으로 시작한다.

```txt
worker1
  [benchmark-client Pod]
          |
          | ClusterIP / TCP
          v
     [Cilium datapath]
          |
          v
worker2
  [benchmark-server Pod]
```

- 클라이언트는 worker1, 서버는 worker2에 배치해 노드 간 통신을 측정한다.
- 기본 비교에서는 서버 Replica를 1개로 고정해 같은 Backend를 대상으로 테스트한다. Service의 Endpoint 선택 차이가 프로토콜 성능에 섞이지 않도록 하기 위함이다.
- 클라이언트와 서버 Pod의 CPU·Memory Requests/Limits, Node 배치를 동일하게 유지한다.
- `kubectl port-forward`는 데이터 경로에 추가적인 터널링이 들어가므로 본 성능 측정 경로로 사용하지 않는다.
- 실험 전후에 노드 CPU·메모리 압박과 다른 워크로드의 영향을 확인한다.

현재 로컬 VM 자원이 제한적이므로 동시성 1 → 4 → 8부터 시작한다. 각 조건은 10\~15초 Warm-up 후 30\~60초 측정하고, 적어도 5회 반복한다. 서버와 클라이언트가 같은 VM의 CPU 자원을 과도하게 점유하지 않도록 주의한다.

### 10.5 측정 지표와 기록 양식

| 지표 | 의미 |
| --- | --- |
| p50 / p95 / p99 Latency | 요청 응답 시간 분포 |
| Throughput (RPS) | 초당 성공한 요청 수 |
| Payload Throughput | 초당 전송된 유효 데이터량 |
| Request / Response Bytes | 요청·응답의 직렬화 크기 및 전송량 |
| CPU Usage | 클라이언트와 서버 CPU 사용량 |
| Memory Usage | 프로세스 및 Pod 메모리 사용량 |
| Error Rate | 실패·Timeout·재시도 비율 |

각 결과에는 언어·라이브러리 버전, 노드 배치, Pod Requests/Limits, Payload 크기, 동시성, TLS·압축·연결 재사용 여부를 함께 기록한다. 평균값만 제시하지 말고 p50/p95/p99와 반복 측정 편차를 함께 기록한다.



### 12. 다음 단계 — GitHub Actions와 Argo CD 기반 빌드 파이프라인

현재까지는 gRPC Health 서버를 직접 빌드하고 로컬 이미지로 Kubernetes에 배포해 서비스 상태를 확인했다. 다음 단계에서는 이미지 TAR를 노드마다 복사하는 방식을 제거하고 GitHub Actions가 서버·클라이언트 이미지를 빌드해 GHCR에 Push하도록 개선한다. GitOps Repository에는 이미지의 불변 commit SHA 태그를 기록하고, Argo CD가 해당 저장소를 감시해 Kubernetes에 동기화하도록 구성할 예정이다.

이 과정에서는 GitHub Actions가 테스트·이미지 빌드·GHCR Push 및 GitOps 이미지 버전 갱신을 담당하고, Argo CD가 실제 클러스터 배포와 Sync 상태 관리를 담당하도록 역할을 분리한다. 아직 구축 전인 단계이므로 파이프라인의 성공 여부는 후속 테스트 문서의 검증 결과로 갱신한다.

세부 구성, Workflow 권한, GHCR 인증, GitOps 매니페스트, Argo CD Application, 롤아웃 및 롤백 테스트 절차는 후속 문서인 [Argo CD + GitHub Actions 빌드 파이프라인 구축 및 테스트](https://app.notion.com/p/449aa16a5aa481838651f5a3b191d5ef)에서 진행한다.

[Argo CD + GitHub Actions 빌드 파이프라인 구축 및 테스트](https://app.notion.com/p/449aa16a5aa481838651f5a3b191d5ef)

[OpenTelemetry 기반 gRPC 분산 추적(Tracing) 실습 가이드](https://app.notion.com/p/449aa16a5aa4815cbf37fc3198a7815c)

원본: [Notion 페이지](https://app.notion.com/p/446aa16a5aa4816da44bd1b49015fdd0)
