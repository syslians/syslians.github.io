---
layout: post
title: "VMware Fusion에서 Kubespray로 Kubernetes 3노드 클러스터 구축하기"
date: 2026-12-30
categories:
  - DevOps
  - Kubernetes
  - 가상화
tags:
  - VMware Fusion
  - Kubespray
  - Ansible
  - Ubuntu
  - containerd
  - Cilium
  - etcd
  - DiskPressure
---

## 1. 프로젝트 개요

이번 실습에서는 Intel MacBook Pro의 VMware Fusion 위에 Ubuntu Server 가상 머신 3대를 구성하고, Kubespray와 Ansible로 Kubernetes 클러스터를 구축했다.

목표는 Kubernetes 설치 자체뿐 아니라 VMware 가상화, 게스트 OS 네트워크와 스토리지, SSH 기반 원격 자동화, etcd, CNI까지 이어지는 운영 흐름을 직접 확인하는 것이다.

이 글은 실제 구축 기록과 장애 분석을 함께 정리한다. 완료가 확인된 작업과 후속 검증이 필요한 작업을 구분하며, 모든 구성 요소가 최종 운영 상태까지 완료됐다고 표현하지 않는다.

## 2. 실습 환경과 아키텍처

### 2.1 호스트 및 소프트웨어

| 항목 | 구성 |
| --- | --- |
| Host | 2018 Intel MacBook Pro 15,1 |
| CPU | Intel Core i7-8750H, 6코어 |
| Memory | 16GB |
| Storage | 256GB SSD |
| Hypervisor | VMware Fusion |
| Guest OS | Ubuntu Server 26.04.1 LTS |
| Kubespray | v2.32.0 |
| Kubernetes | v1.36.4 |
| Container Runtime | containerd 2.3.5 |
| Python 가상환경 | .venv313 / Python 3.13.18 |
| Ansible | 12.3.0 / ansible-core 2.19.15 |

별도 Ansible 관리 VM을 추가하지 않고 Control Plane 노드에서 Kubespray를 실행한다. 로컬 장비의 메모리와 저장 공간이 제한적이기 때문이다.

### 2.2 노드 구성

| 노드 | IP 주소 | 역할 |
| --- | --- | --- |
| controlplane | 172.16.175.131 | Control Plane, Ansible Controller, etcd |
| worker1 | 172.16.175.132 | Worker, etcd |
| worker2 | 172.16.175.133 | Worker, etcd |

세 노드는 VMware Fusion의 vmnet8 NAT 네트워크에 연결했다.

| 네트워크 항목 | 값 |
| --- | --- |
| Subnet | 172.16.175.0/24 |
| NAT Gateway | 172.16.175.2 |
| Host Adapter | 172.16.175.1 |
| DHCP 범위 | 172.16.175.128–172.16.175.254 |
| DNS | 172.16.175.2 |
| Guest NIC | ens33 |

IP 주소는 실습 당시 확인한 값이다. DHCP 임대 갱신이나 VM 복제 이후 주소가 달라질 수 있으므로 Kubespray 배포 전 DHCP 예약 또는 고정 IP로 확정해야 한다.

### 2.3 논리 구성

```text
                 macOS Host
          Intel MacBook Pro / 16GB RAM
                       |
                VMware Fusion
                       |
                 vmnet8 NAT
              172.16.175.0/24
                       |
        +--------------+--------------+
        |              |              |
  controlplane      worker1        worker2
  .131              .132           .133
  Control Plane     Worker         Worker
  Ansible           etcd           etcd
  etcd              kubelet        kubelet
        |              |              |
        +--------------+--------------+
                 Kubernetes
             containerd / Cilium
                  (목표 구성)
```

etcd는 세 노드에 분산하는 3멤버 구성을 사용했다. 다만 Kubernetes Control Plane 프로세스가 한 노드에만 있으므로, 이 구성이 API Server까지 포함한 완전한 Control Plane HA를 의미하지는 않는다.

## 3. VMware Fusion에서 Ubuntu VM 준비

### 3.1 VM 저장 경로

```bash
mkdir -p "$HOME/Virtual Machines.localized/K8s-Lab/ISO"
mkdir -p "$HOME/Virtual Machines.localized/K8s-Lab/VMs"
open "$HOME/Virtual Machines.localized/K8s-Lab"
```

### 3.2 가상 머신 생성과 Thin Provisioning

Ubuntu Server AMD64 ISO로 VM을 생성하고 UEFI 부팅을 선택했다. 서버 실습에 필요한 vCPU, 메모리, 가상 디스크를 할당하고 네트워크 어댑터는 NAT로 설정했다.

가상 디스크는 Thin Provisioning으로 구성했다. Thin Provisioning은 최대 가상 디스크 크기를 지정하되, 호스트 저장 공간은 게스트에서 데이터가 실제 기록되는 만큼 점진적으로 사용하는 방식이다.

VMware 설정에서 Pre-allocate disk space 또는 Allocate all disk space now 항목이 있다면 비활성화한다. Split into multiple files는 디스크 할당 방식과 별개의 옵션이다.

Thin Provisioning을 사용해도 호스트 SSD가 가득 차는 위험이 없어지는 것은 아니다. VM 내부의 파일시스템 사용량뿐 아니라 macOS의 여유 공간, 스냅샷, 로그, ISO 파일을 함께 확인해야 한다.

### 3.3 호스트와 NAT 네트워크 확인

macOS에서 네트워크 및 저장 공간을 확인한다.

```bash
ifconfig
netstat -rn
df -h /
```

VMware Fusion의 vmnet8 설정에서 서브넷, NAT Gateway, DHCP 범위를 확인하고 각 Ubuntu VM이 동일한 가상 네트워크에 연결됐는지 검증한다.

## 4. Ubuntu 노드 네트워크와 SSH 구성

### 4.1 네트워크 기본 점검

각 노드에서 주소, 라우팅, DNS를 확인한다.

```bash
ip -br address
ip route
getent hosts archive.ubuntu.com
ping -c 3 172.16.175.2
```

Control Plane에서 Worker 간 통신을 확인한다.

```bash
ping -c 3 172.16.175.132
ping -c 3 172.16.175.133
nc -vz 172.16.175.132 22
nc -vz 172.16.175.133 22
```

### 4.2 고정 IP 적용 중 DHCP 주소 중복

Worker1의 목표 주소는 172.16.175.132였지만 Netplan 적용 후 DHCP 주소 172.16.175.134가 함께 남는 문제가 발생했다.

확인한 구성 문제는 다음과 같다.

- 실제 NIC 이름은 ens33이었지만 기존 Netplan 설정은 ens160을 참조했다.
- NetworkManager와 systemd-networkd가 동시에 활성화돼 있었다.
- Netplan 파일이 여러 개 존재해 설정 병합 결과를 확인해야 했다.
- NetworkManager 프로파일에는 수동 IP가 지정돼 있었지만 런타임 주소에는 DHCP 주소도 남아 있었다.

진단 명령:

```bash
ip -br addr
nmcli connection show
nmcli -f GENERAL.STATE,GENERAL.CONNECTION,IP4.ADDRESS,IP4.GATEWAY device show ens33
systemctl is-active NetworkManager
systemctl is-active systemd-networkd
```

런타임에서 DHCP 주소를 삭제하는 것만으로는 근본 해결이 되지 않는다. 실제 NIC 이름, Netplan 설정, renderer, NetworkManager 프로파일, systemd-networkd 활성화 상태를 함께 정리해야 한다.

### 4.3 시간 동기화와 SSH 서버

모든 노드에서 시간대를 설정한다.

```bash
sudo timedatectl set-timezone Asia/Seoul
sudo timedatectl set-ntp true
timedatectl
```

Worker에는 SSH 서버를 설치하고 활성화한다.

```bash
sudo apt update
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
sudo systemctl status ssh --no-pager
sudo ss -tlnp | grep ':22'
```

### 4.4 VM 복제 시 Host Key와 machine-id

VM 복제 후 각 노드의 machine-id와 SSH Host Key가 고유한지 확인한다.

```bash
cat /etc/machine-id
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Host Key 중복이 확인되면 각 VM 콘솔에서 개별적으로 재생성한다.

```bash
sudo rm -f /etc/ssh/ssh_host_*
sudo ssh-keygen -A
sudo systemctl restart ssh
```

machine-id도 중복이 확인된 경우에만 노드별로 재생성한다.

```bash
sudo rm -f /etc/machine-id
sudo systemd-machine-id-setup
```

### 4.5 Ansible 전용 SSH 키

Control Plane의 kim 계정에서 전용 Ed25519 키를 생성한다.

```bash
ssh-keygen -t ed25519 \\
  -C "kubespray-lab" \\
  -f ~/.ssh/kubespray_ed25519
```

Worker에 공개키를 배포한다.

```bash
ssh-copy-id -i ~/.ssh/kubespray_ed25519.pub kim@172.16.175.132
ssh-copy-id -i ~/.ssh/kubespray_ed25519.pub kim@172.16.175.133
```

Control Plane 자신도 Ansible 관리 대상이므로 공개키를 자신의 authorized_keys에 등록한다.

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
cat ~/.ssh/kubespray_ed25519.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

전체 노드 SSH 접속을 확인한다.

```bash
for host in 172.16.175.131 172.16.175.132 172.16.175.133; do
  echo "===== $host ====="
  ssh -i ~/.ssh/kubespray_ed25519 \\
    -o IdentitiesOnly=yes \\
    -o BatchMode=yes \\
    kim@"$host" hostname
done
```

SSH 별칭을 사용한다면 ~/.ssh/config에 Worker 주소, 계정, IdentityFile을 지정할 수 있다. 설정 파일은 kim 계정 소유로 두고 ~/.ssh는 700, 개인키와 config는 600 권한을 적용한다.

## 5. Kubespray 실행 환경 구성

### 5.1 필수 도구

Control Plane에 Python, venv, pip, Git, SSH 클라이언트를 설치한다.

```bash
sudo apt update
sudo apt install -y \\
  python3 python3-venv python3-pip \\
  git openssh-client sshpass curl wget
```

### 5.2 Kubespray 버전 고정

Kubespray 릴리스마다 지원 Kubernetes 버전과 Ansible 의존성이 달라진다. 시스템의 최신 Ansible을 그대로 사용하지 말고, 선택한 Kubespray 태그의 requirements.txt를 기준으로 가상환경을 구성한다.

```bash
mkdir -p ~/lab
cd ~/lab

git clone https://github.com/kubernetes-sigs/kubespray.git
cd kubespray
git checkout v2.32.0

python3.13 -m venv .venv313
source .venv313/bin/activate

python -m pip install --upgrade pip
python -m pip install -r requirements.txt

python --version
ansible --version
ansible-playbook --version
```

이번 환경에서 사용한 실행 조합은 Python 3.13.18, Ansible 12.3.0, ansible-core 2.19.15다.

가상환경을 활성화하지 않고 시스템 Python의 Ansible을 실행하면 서로 다른 버전의 Ansible과 설정 파일 경로가 섞일 수 있다. Kubespray 실행 전 현재 경로를 확인한다.

```bash
which python
which ansible
ansible --version
```

## 6. Inventory 구성

### 6.1 샘플 Inventory 복사

```bash
cd ~/lab/kubespray
cp -rfp inventory/sample inventory/mycluster
```

### 6.2 hosts.yaml

Control Plane 1대와 Worker 2대를 등록하고, etcd 그룹에는 세 노드를 모두 포함한다.

```yaml
all:
  hosts:
    controlplane:
      ansible_host: 172.16.175.131
      ip: 172.16.175.131
      access_ip: 172.16.175.131
      etcd_member_name: etcd1
    worker1:
      ansible_host: 172.16.175.132
      ip: 172.16.175.132
      access_ip: 172.16.175.132
      etcd_member_name: etcd2
    worker2:
      ansible_host: 172.16.175.133
      ip: 172.16.175.133
      access_ip: 172.16.175.133
      etcd_member_name: etcd3

  vars:
    ansible_user: kim
    ansible_python_interpreter: /usr/bin/python3
    ansible_ssh_private_key_file: /home/kim/.ssh/kubespray_ed25519
    ansible_become: true
    ansible_become_method: sudo

  children:
    kube_control_plane:
      hosts:
        controlplane:
    kube_node:
      hosts:
        worker1:
        worker2:
    etcd:
      hosts:
        controlplane:
        worker1:
        worker2:
    k8s_cluster:
      children:
        kube_control_plane:
        kube_node:
    calico_rr:
      hosts: {}
```

etcd 그룹과 Kubernetes Worker 그룹의 역할은 다르다. Worker가 etcd 그룹에도 포함될 수 있지만, Worker가 Control Plane이 되는 것은 아니다.

### 6.3 Inventory와 Ansible 연결 확인

```bash
ansible-inventory -i inventory/mycluster/hosts.yaml --graph

ansible-inventory \\
  -i inventory/mycluster/hosts.yaml \\
  --list > /tmp/inventory-check.json

ansible all \\
  -i inventory/mycluster/hosts.yaml \\
  -m ping
```

세 노드 모두 SUCCESS와 pong을 반환해야 한다. 실패한 노드가 있으면 Kubernetes 배포 전에 SSH 인증, sudo, Python 인터프리터, 라우팅을 해결한다.

실습에서는 Ansible 계정의 sudo 정책도 확인했다. NOPASSWD를 사용할 경우 권한 범위를 이해하고 운영 환경에서는 최소 권한 정책을 적용한다.

```bash
echo 'kim ALL=(ALL:ALL) NOPASSWD: ALL' | \\
  sudo tee /etc/sudoers.d/90-kubespray

sudo chmod 440 /etc/sudoers.d/90-kubespray
sudo visudo -cf /etc/sudoers.d/90-kubespray
```

## 7. Kubernetes와 Cilium 설정

### 7.1 네트워크 대역

| 설정 | 값 |
| --- | --- |
| Service CIDR | 10.233.0.0/18 |
| Pod CIDR | 10.233.64.0/18 |
| kube-proxy mode | ipvs |
| Container Manager | containerd |
| Network Plugin | Cilium |

Service CIDR과 Pod CIDR은 VMware NAT 네트워크 및 다른 사설 네트워크와 겹치지 않도록 설계한다.

### 7.2 Cilium과 Hubble

Kubespray Inventory에서 Kubernetes 네트워크와 Cilium 설정을 관리한다.

```yaml
container_manager: containerd
kube_network_plugin: cilium
kube_proxy_mode: ipvs
kube_service_addresses: 10.233.0.0/18
kube_pods_subnet: 10.233.64.0/18
```

Hubble은 네트워크 흐름을 관찰하기 위한 구성 요소다. 실습에서는 Hubble, UI, Relay와 DNS·Drop·TCP·Flow 지표를 활성화하도록 설정했다.

```yaml
cilium_enable_hubble: true
cilium_enable_hubble_ui: true
cilium_hubble_install: true

cilium_hubble_metrics:
  - dns
  - drop
  - tcp
  - flow
```

실제 변수 이름과 지원 여부는 체크아웃한 Kubespray v2.32.0의 defaults 및 role 템플릿을 기준으로 확인한다. 다른 버전의 예제를 그대로 복사하면 변수 이름이 바뀌었거나 더 이상 사용되지 않는 옵션이 남을 수 있다.

### 7.3 보안 및 운영 옵션

Inventory에서 검토한 운영 설정은 다음과 같다.

- etcd에 저장되는 Kubernetes Secret 암호화
- Kubernetes Audit 활성화
- 익명 접근 정책 검토
- NodeLocal DNSCache
- kubelet Graceful Shutdown
- MemoryPressure 및 DiskPressure 관찰

보안 옵션은 값을 지정하는 것으로 끝나지 않는다. 실제 API Server 실행 인자, 암호화 설정, 헬스 체크 응답을 배포 후 확인해야 한다.

### 7.4 배포 전 검증

```bash
ansible-inventory \\
  -i inventory/mycluster/hosts.yaml \\
  --host controlplane --yaml

ansible-playbook \\
  -i inventory/mycluster/hosts.yaml \\
  --syntax-check \\
  cluster.yml
```

Cilium Hubble 설정은 Ansible 변수가 Helm values 템플릿에 적용된 최종 결과까지 확인해야 한다. 렌더링 성공은 Cilium Pod의 실제 배포 성공을 의미하지 않는다.

## 8. Kubespray 배포

사전 점검이 완료되면 Control Plane에서 전체 Playbook을 실행한다.

```bash
cd ~/lab/kubespray
source .venv313/bin/activate

ansible-playbook \\
  -i inventory/mycluster/hosts.yaml \\
  cluster.yml \\
  -b -v
```

실행 로그를 파일로 보관하려면 다음과 같이 실행한다.

```bash
set -o pipefail

ansible-playbook \\
  -i inventory/mycluster/hosts.yaml \\
  cluster.yml \\
  -b -v 2>&1 | tee ~/kubespray-deploy.log
```

배포 중 실패가 발생하면 마지막 오류만 보고 원인을 단정하지 않는다. 실패한 Task, 대상 Host, Role, 관련 서비스 로그를 기준으로 원인을 좁힌다.

Ansible의 멱등성은 현재 상태와 선언된 목표 상태를 비교해 필요한 변경을 적용하는 성질이다. 재실행이 항상 안전하다는 뜻은 아니다. 디스크, etcd, 인증서, CNI처럼 상태에 영향이 큰 작업은 재실행 전에 변경 범위와 현재 상태를 확인한다.

## 9. 배포 중 디스크 부족과 DiskPressure

### 9.1 증상

실습 중 Worker2에서 DiskPressure=True가 확인됐다.

| 항목 | 관찰 결과 |
| --- | --- |
| Node Condition | DiskPressure=True |
| Reason | KubeletHasDiskPressure |
| Taint | node.kubernetes.io/disk-pressure:NoSchedule |
| Root filesystem | 약 9.8GB |
| 사용량 | 약 8.2GB |
| 사용률 | 약 88~89% |

확인 명령:

```bash
kubectl get nodes
kubectl describe node worker2

df -hT /
df -ih /
lsblk
pvs
vgs
lvs
```

DiskPressure는 파일시스템 용량뿐 아니라 inode, imagefs 등 kubelet이 관찰하는 디스크 자원과 연관될 수 있다. df -h뿐 아니라 df -i, kubelet 이벤트, containerd 이미지 저장소도 함께 확인한다.

### 9.2 VMware 가상 디스크와 게스트 파일시스템은 별도 계층

VMware Fusion에서 가상 디스크 최대 크기를 60GB로 늘려도 Ubuntu의 루트 파일시스템이 자동으로 60GB가 되는 것은 아니다.

```text
VMware virtual disk
        |
        v
/dev/sda                 60G
        |
        v
/dev/sda3                LVM PV partition
        |
        v
ubuntu-vg                Volume Group
        |
        v
ubuntu-lv                Logical Volume
        |
        v
ext4                     /
```

### 9.3 파티션과 LVM 확장

먼저 실제 장치와 LVM 구성을 확인한다.

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
pvs
vgs
lvs -o lv_name,vg_name,lv_size,devices
df -hT /
```

실습 환경에서 /dev/sda3가 LVM 파티션인 것을 확인한 뒤 다음 순서로 확장했다.

```bash
sudo apt update
sudo apt install -y cloud-guest-utils

# 1. 세 번째 파티션 확장
sudo growpart /dev/sda 3

# 2. LVM Physical Volume 확장
sudo pvresize /dev/sda3

# 3. Root LV와 파일시스템 확장
sudo lvextend -r -l +100%FREE \\
  /dev/mapper/ubuntu--vg-ubuntu--lv
```

결과를 검증한다.

```bash
lsblk
pvs
vgs
lvs
df -hT /
```

실습 결과 /dev/sda는 60GB, /dev/sda3는 약 57.3GB, Root LV와 ext4 파일시스템은 약 57GB로 확장됐다.

이 명령은 해당 실습 VM의 파티션과 LVM 구조를 전제로 한다. 다른 시스템에서는 장치 이름과 LV 경로를 반드시 확인한 뒤 실행해야 한다.

### 9.4 확장 후 Kubernetes 상태 확인

```bash
df -hT /
df -ih /
free -h
uptime

kubectl get nodes -o wide
kubectl describe nodes
kubectl get pods -A -o wide
kubectl get events -A --sort-by=.lastTimestamp
```

OS의 파일시스템이 확장됐는지와 Kubernetes의 DiskPressure 및 taint가 해소됐는지는 별도로 검증한다.

## 10. etcd Quorum과 API Server 연결 장애

디스크 확장을 위해 Worker VM을 종료한 뒤 kubectl이 API Server에 연결되지 않는 현상이 발생했다. 로그에는 etcd endpoint 연결 실패와 timeout이 나타났고, 이후 6443 connection refused가 관찰됐다.

이 현상은 DiskPressure와 같은 원인으로 단정하면 안 된다. 당시 etcd는 Control Plane과 두 Worker, 총 3개 멤버로 구성돼 있었다.

3멤버 etcd는 정상적인 합의 처리를 위해 2멤버 이상의 과반수가 필요하다. 두 Worker가 동시에 중단되면 Control Plane 한 멤버만 남아 quorum을 잃을 수 있고, API Server도 정상적으로 동작하지 못할 수 있다.

따라서 etcd가 배치된 Worker를 종료할 때는 멤버 상태와 quorum을 확인하고 한 노드씩 순차적으로 작업해야 한다.

etcd 상태 확인 예시:

```bash
ETCDCTL_API=3 etcdctl \\
  --endpoints=https://127.0.0.1:2379 \\
  --cacert=/etc/ssl/etcd/ssl/ca.pem \\
  --cert=/etc/ssl/etcd/ssl/admin-controlplane.pem \\
  --key=/etc/ssl/etcd/ssl/admin-controlplane-key.pem \\
  endpoint health

ETCDCTL_API=3 etcdctl \\
  --endpoints=https://127.0.0.1:2379 \\
  --cacert=/etc/ssl/etcd/ssl/ca.pem \\
  --cert=/etc/ssl/etcd/ssl/admin-controlplane.pem \\
  --key=/etc/ssl/etcd/ssl/admin-controlplane-key.pem \\
  member list -w table
```

인증서 파일명과 경로는 실제 배포 결과에 맞춰 확인한다. 위 경로는 구조를 설명하기 위한 예시다.

## 11. API Server Probe 401 장애 분석

### 11.1 증상과 실제 실행 인자 비교

2026-12-27 실습 기록에서 kube-apiserver의 Startup, Readiness, Liveness Probe가 HTTP 401을 반환하며 컨테이너가 반복 재시작하는 현상이 확인됐다.

디스크의 매니페스트와 실제 실행 중인 컨테이너 인자가 서로 달랐다.

- kube-apiserver.yaml: --anonymous-auth=True
- 실제 컨테이너: --anonymous-auth=False

디스크의 YAML만 확인해서는 실제 실행 상태를 알 수 없다는 점이 핵심이었다.

```bash
CID=$(sudo crictl ps -q --name kube-apiserver | head -n 1)

sudo crictl inspect "$CID" | jq -r '
  .info.runtimeSpec.process.args[] |
  select(test("anonymous-auth|authentication-config"))
'
```

### 11.2 원인: Static Pod 경로 안에 남은 백업 파일

원인을 추적하는 과정에서 다음 파일이 /etc/kubernetes/manifests 디렉터리 안에 남아 있는 것을 확인했다.

```text
/etc/kubernetes/manifests/kube-apiserver.yaml
/etc/kubernetes/manifests/kube-apiserver.yaml.bak-20261227-200428
```

kubelet의 filesystem-hosted static Pod provider는 정적 Pod 경로에서 점(.)으로 시작하지 않는 파일을 읽는다. 파일 확장자가 .yaml인지 여부만으로 파일을 제외하지 않는다. 동일한 Pod 이름을 정의하는 파일이 여러 개 있으면 예상하지 못한 결과가 발생할 수 있다.

### 11.3 복구

백업 파일을 삭제하지 않고 정적 Pod 경로 바깥으로 이동했다.

```bash
sudo mkdir -p /root/kubernetes-manifest-backups

sudo mv \\
  /etc/kubernetes/manifests/kube-apiserver.yaml.bak-20261227-200428 \\
  /root/kubernetes-manifest-backups/
```

이후 kubelet이 주 매니페스트를 기준으로 API Server를 다시 생성하도록 기다리고 실제 컨테이너 인자와 Probe 응답을 확인했다.

```bash
CID=$(sudo crictl ps -q --name kube-apiserver | head -n 1)

sudo crictl inspect "$CID" | jq -r '
  .info.runtimeSpec.process.args[] |
  select(test("anonymous-auth|authentication-config"))
'

curl -sk -o /dev/null \\
  -w 'HTTP Status: %{http_code}\\n' \\
  https://172.16.175.131:6443/livez

kubectl get pod -n kube-system kube-apiserver-controlplane
```

복구 기록에서는 실제 실행 인자가 --anonymous-auth=True로 확인됐고 /livez는 HTTP 200을 반환했다. kube-apiserver는 1/1 Running으로 복귀했으며 kube-controller-manager와 kube-scheduler도 정상 상태로 돌아왔다.

kubelet의 fileCheckFrequency 변경은 시도했으나 직접적인 해결 원인으로 확인되지 않았다. 최종 원인은 Static Pod 디렉터리 내부에 남아 있던 백업 매니페스트였다.

## 12. CNI 설치와 최종 상태 검증

API Server가 복구됐다고 Kubernetes 클러스터 전체가 Ready 상태가 되는 것은 아니다. API Server 복구 이후에도 Node Condition에서 다음 상태가 확인됐다.

```text
Ready: False
Reason: KubeletNotReady
Message: NetworkPluginNotReady
         cni plugin not initialized
```

당시 /etc/cni/net.d 디렉터리는 비어 있었고 Cilium·Calico·Flannel 등 CNI Pod도 확인되지 않았다. 따라서 API Server 401은 해결됐지만 CNI 설치와 전체 Worker 등록은 별도 후속 작업으로 남아 있었다.

Cilium을 Kubespray로 설치하도록 구성한 경우에는 Inventory의 CNI 변수를 다시 확인하고, 선택한 릴리스에서 지원하는 network 태그와 실행 범위를 검증해야 한다. 다음은 후속 작업 예시이며 실행 성공을 의미하지 않는다.

```bash
ansible-playbook \\
  -i inventory/mycluster/hosts.yaml \\
  cluster.yml \\
  --limit k8s_cluster \\
  --tags network \\
  --become
```

### 최종 검증 명령

```bash
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl get --raw='/readyz?verbose'

sudo ls -la /etc/cni/net.d/
sudo ls -la /opt/cni/bin/

journalctl -u containerd --since "-10 minutes" --no-pager
journalctl -u kubelet --since "-10 minutes" --no-pager
```

확인 항목:

1. Control Plane과 두 Worker가 모두 Node로 등록되는가?
2. 세 노드가 모두 Ready인가?
3. Cilium agent가 각 노드에서 실행되는가?
4. Cilium operator가 정상 상태인가?
5. Pod 간 통신과 서로 다른 노드 사이의 통신이 되는가?
6. Service ClusterIP와 DNS 질의가 정상 동작하는가?
7. Hubble에서 DNS·Drop·TCP·Flow 이벤트가 관찰되는가?
8. NetworkPolicy 허용 및 차단 동작이 의도대로 적용되는가?

## 13. 2026-12-30 후속 검증: Cilium 데이터 플레인과 NetworkPolicy

초기 장애 복구 기록 이후 클러스터를 다시 점검하고 Cilium 데이터 플레인 검증을 진행했다. 이 절은 2026-12-30에 추가된 실습 기록을 반영한다.

### 13.1 노드와 Cilium 상태

Worker1과 Worker2의 디스크 확장 작업을 순차적으로 진행한 뒤 노드 상태를 확인했다. 각 노드의 Ready Condition과 DiskPressure Condition, taint 및 이벤트를 함께 확인해야 한다. `kubectl get nodes` 출력과 `kubectl describe nodes worker1/worker2` 결과를 기준으로 노드 상태를 확인한다.

Cilium Agent가 정상 실행되는 것을 확인한 뒤 데이터 플레인 통신 테스트로 진행했다. Hubble UI는 Service 포트포워딩으로 접근해 네트워크 흐름 관찰을 준비했다.

### 13.2 서로 다른 노드의 Pod 간 통신

```bash
kubectl create namespace cilium-test
kubectl apply -f cilium-test.yaml
kubectl get pods -n cilium-test -o wide
```

테스트 Pod를 Control Plane과 Worker에 각각 배치했다. Control Plane에는 기본적으로 `NoSchedule` taint가 있으므로 해당 Pod에 다음 toleration을 추가해야 스케줄링할 수 있다.

```yaml
spec:
  tolerations:
  - key: node-role.kubernetes.io/control-plane
    operator: Exists
    effect: NoSchedule
```

Pod가 서로 다른 노드에 배치된 것을 확인한 다음 Pod IP를 대상으로 양방향 ping을 수행했다. 이 테스트는 노드 간 Pod 네트워크 연결을 확인하기 위한 것이다.

### 13.3 ClusterIP 및 DNS 확인

Worker2에 Nginx 테스트 Pod를 배포하고 ClusterIP Service를 생성했다. 다른 노드의 테스트 Pod에서 Service 이름으로 HTTP 요청을 수행해 Nginx 기본 페이지 응답을 확인했다.

```bash
kubectl run web-server \
  -n cilium-test \
  --image=nginx:alpine \
  --labels=app=web-server

kubectl expose pod web-server \
  -n cilium-test \
  --name=web-svc \
  --port=80 \
  --target-port=80

kubectl exec -n cilium-test net-test-1 -- \
  wget -qO- http://web-svc

kubectl exec -n cilium-test net-test-1 -- \
  nslookup web-svc.cilium-test.svc.cluster.local
```

이를 통해 테스트 Pod에서 Service 이름을 해석하고 ClusterIP를 통해 Nginx에 접근하는 흐름을 확인했다.

### 13.4 NetworkPolicy Ingress 허용·차단 검증

먼저 `app=web-server` 라벨을 가진 Pod에 Ingress 정책을 적용하고 허용 규칙을 비워 모든 Ingress 트래픽을 차단했다.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-web-ingress
  namespace: cilium-test
spec:
  podSelector:
    matchLabels:
      app: web-server
  policyTypes:
  - Ingress
  ingress: []
```

정책 적용 후 `net-test-1`에서 Service로 요청했을 때 timeout이 발생하는 것을 확인했다. 이후 `net-test-1`만 TCP 80 포트로 접근하도록 허용 규칙을 변경했다.

```yaml
ingress:
- from:
  - podSelector:
      matchLabels:
        app: net-test-1
  ports:
  - protocol: TCP
    port: 80
```

변경 후 `net-test-1`에서는 Nginx 응답을 수신했고, `net-test-2`에서는 요청이 timeout되는 것을 확인했다. 따라서 Pod selector와 포트 조건에 따른 Ingress 허용·차단 동작을 검증했다.

NetworkPolicy 테스트는 정책이 적용된 Pod에 대한 Ingress 통제 결과다. Egress 정책을 별도로 정의하지 않았으므로 Egress까지 차단했다고 해석하면 안 된다.

## 14. 운영 관점에서 얻은 교훈

### 14.1 가상 디스크 확장과 게스트 파일시스템 확장은 다르다

하이퍼바이저에서 가상 디스크 용량을 늘려도 게스트 OS의 파티션, LVM, 파일시스템이 자동으로 늘어나지 않는다. 각 계층을 순서대로 확장하고 검증해야 한다.

### 14.2 DiskPressure와 etcd quorum 장애를 구분한다

DiskPressure는 kubelet이 노드의 디스크 자원 부족을 감지한 상태다. etcd quorum 상실은 분산 합의에 필요한 멤버 수가 부족한 상태다. 같은 시점에 연이어 발생할 수 있지만 동일한 장애는 아니다.

### 14.3 Static Pod 디렉터리는 백업 저장소가 아니다

/etc/kubernetes/manifests에는 kubelet이 읽어야 하는 실제 정적 Pod 매니페스트만 둔다. 백업 파일, 임시 파일, 이전 버전은 별도 디렉터리에 보관한다.

### 14.4 실행 환경과 Inventory 버전을 고정한다

Kubespray, Python, Ansible, Kubernetes 버전 조합을 기록하고 배포할 때 동일한 가상환경과 Inventory를 사용한다. 시스템 Ansible과 프로젝트 가상환경의 Ansible을 혼용하지 않는다.

### 14.5 API Server 정상과 클러스터 정상은 다르다

API Server의 /livez가 200을 반환하더라도 Node Ready, CNI, CoreDNS, Pod 간 통신, Storage, Ingress까지 정상이라는 뜻은 아니다. 계층별 Acceptance Test를 수행해야 한다.

## 15. 구축 진행 상태

2026-12-30까지 확인된 기록을 기준으로 결과를 구분하면 다음과 같다.

| 항목 | 상태 | 근거 |
| --- | --- | --- |
| VMware Fusion VM 3대 생성 | 완료 | Ubuntu VM과 vmnet8 구성 확인 |
| Control Plane → Worker SSH | 확인 | 공개키 인증과 Ansible ping 성공 기록 |
| Kubespray v2.32.0 실행 환경 | 구성 | Python 가상환경 및 Ansible 의존성 고정 |
| 3멤버 etcd Inventory | 구성 | 세 노드 etcd 그룹 등록 |
| DiskPressure 관찰 | 확인 | Worker root filesystem 88~89% 사용 |
| 가상 디스크 및 LVM 확장 | 확인 | 60GB disk, 약 57GB root filesystem |
| API Server Probe 401 | 해결 | 백업 매니페스트 이동 후 /livez HTTP 200 |
| CNI 설치 | 확인 | Cilium Agent 실행 및 데이터 플레인 테스트 진행 |
| 전체 3노드 Ready | 완료 | 2026-12-30 `kubectl get nodes -o wide`에서 controlplane, worker1, worker2 모두 Ready 확인 |
| Pod·Service·DNS 통신 | 확인 | 노드 간 Pod 통신, ClusterIP HTTP 응답, Service DNS 조회 테스트 |
| Cilium 및 Hubble | 확인 | Cilium Agent·Envoy 3/3, Operator 2/2, Hubble Relay·UI 1/1, `cilium status --wait` 정상(ClusterMesh disabled) |\n| NetworkPolicy Ingress | 확인 | `net-test-1` 허용, `net-test-2` 차단을 Hubble flow의 forwarded/dropped 결과로 확인 |

이번 실습은 VMware Fusion VM 생성부터 Kubespray Inventory, Ansible 실행 환경, etcd 구성, 디스크 확장, API Server 장애 분석까지 이어지는 구축 과정을 다뤘다.

Kubernetes 설치는 하나의 명령으로 끝나는 작업이 아니다. 가상화 계층의 자원, 게스트 OS의 네트워크와 스토리지, Ansible의 원격 실행, etcd quorum, kubelet의 Static Pod 관리, CNI 초기화가 서로 연결돼 있다. 각 계층의 상태를 독립적으로 확인하고 실제 로그와 실행 결과를 근거로 다음 단계로 넘어가는 방식이 중요하다.


## 16. 대표 실습 화면

원본 Notion 이미지 101개를 검토해 계정·장치 식별정보가 포함된 화면과 오래된 설정 캡처를 제외했다. 안전성 검토를 통과한 이미지 83개는 저장소의 `assets/images/posts/2026-12-30-vmware-fusion-kubespray-kubernetes-3node/`에 보존했다. 아래에는 설치·자동화·클러스터 검증 흐름을 보여주는 대표 화면을 배치했다.

### 16.1 VMware Fusion 및 Ubuntu 설치

![Kubernetes 3노드 실습 아키텍처](/assets/images/posts/2026-12-30-vmware-fusion-kubespray-kubernetes-3node/notion-001.png)

![VMware Fusion 설치 화면](/assets/images/posts/2026-12-30-vmware-fusion-kubespray-kubernetes-3node/notion-009.png)

![가상 머신 CPU 및 메모리 설정](/assets/images/posts/2026-12-30-vmware-fusion-kubespray-kubernetes-3node/notion-013.png)

![Ubuntu Server 설치 단계](/assets/images/posts/2026-12-30-vmware-fusion-kubespray-kubernetes-3node/notion-019.png)

![Ubuntu 디스크 파티션 구성](/assets/images/posts/2026-12-30-vmware-fusion-kubespray-kubernetes-3node/notion-024.png)

### 16.2 SSH 및 Kubespray 자동화

![SSH 기반 노드 연결 확인](/assets/images/posts/2026-12-30-vmware-fusion-kubespray-kubernetes-3node/notion-043.png)

![Ansible ping으로 3개 노드 연결 확인](/assets/images/posts/2026-12-30-vmware-fusion-kubespray-kubernetes-3node/notion-045.png)

![Kubespray 버전 및 Kubernetes 네트워크 설정 확인](/assets/images/posts/2026-12-30-vmware-fusion-kubespray-kubernetes-3node/notion-060.png)

![Cilium 및 Hubble 기능 활성화 설정](/assets/images/posts/2026-12-30-vmware-fusion-kubespray-kubernetes-3node/notion-054.png)

### 16.3 디스크 복구 및 Kubernetes 상태 검증

![Ubuntu 서버 디스크 확장 및 부팅 정상화 절차](/assets/images/posts/2026-12-30-vmware-fusion-kubespray-kubernetes-3node/notion-074.png)

![3개 Kubernetes 노드 Ready 상태](/assets/images/posts/2026-12-30-vmware-fusion-kubespray-kubernetes-3node/notion-078.png)

![Kubernetes 시스템 Pod 상태](/assets/images/posts/2026-12-30-vmware-fusion-kubespray-kubernetes-3node/notion-086.png)

![Cilium 및 Hubble 구성요소 정상 상태](/assets/images/posts/2026-12-30-vmware-fusion-kubespray-kubernetes-3node/notion-091.png)

### 16.4 Cilium 네트워크 및 정책 검증

![Hubble에서 관찰한 NetworkPolicy 트래픽 흐름](/assets/images/posts/2026-12-30-vmware-fusion-kubespray-kubernetes-3node/notion-093.png)

![테스트 Pod 두 개의 Running 상태](/assets/images/posts/2026-12-30-vmware-fusion-kubespray-kubernetes-3node/notion-096.png)

![net-test-1에서 net-test-2로 Pod 간 ping 성공](/assets/images/posts/2026-12-30-vmware-fusion-kubespray-kubernetes-3node/notion-097.png)

![net-test-2에서 net-test-1로 Pod 간 ping 성공](/assets/images/posts/2026-12-30-vmware-fusion-kubespray-kubernetes-3node/notion-098.png)

![Cluster DNS를 통한 Service 이름 해석](/assets/images/posts/2026-12-30-vmware-fusion-kubespray-kubernetes-3node/notion-100.png)

![NetworkPolicy 리소스 적용 결과](/assets/images/posts/2026-12-30-vmware-fusion-kubespray-kubernetes-3node/notion-101.png)

## 참고 자료

- [Kubespray 공식 저장소](https://github.com/kubernetes-sigs/kubespray)
- [Kubespray v2.32.0](https://github.com/kubernetes-sigs/kubespray/tree/v2.32.0)
- [Kubernetes Components](https://kubernetes.io/docs/concepts/overview/components/)
- [Kubernetes Static Pods](https://kubernetes.io/docs/tasks/configure-pod-container/static-pod/)
- [Kubernetes Container Runtime](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Cilium 공식 문서](https://docs.cilium.io/)
- [원본 Notion: Mac VMware Fusion 기반 Kubernetes 3노드 구축](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)
- [Kubespray 설치 의존관계 및 오류 분석](https://app.notion.com/p/442aa16a5aa48157bb12dfc11b06db4c)
- [Kubespray API Server 401 복구 및 Static Pod 백업 파일 원인 분석](https://app.notion.com/p/443aa16a5aa481b89d7ac326d6938a99)
