---
layout: post
title: "Thin Provisioning vs Thick Provisioning: VMware와 Kubernetes 디스크 운영"
date: 2026-12-30
categories: ["DevOps", "Cloud", "가상화", "Linux"]
tags: ["VMware Fusion", "VMDK", "Thin Provisioning", "Thick Provisioning", "Kubernetes", "DiskPressure", "LVM", "Storage"]
notion_source: "https://app.notion.com/p/443aa16a5aa481a38aa7cb69de638265"
---

가상 머신을 생성할 때 설정하는 가상 디스크 용량과 호스트 컴퓨터가 실제로 사용하는 저장 공간은 반드시 같지 않다. VMware의 대표적인 디스크 할당 방식인 **Thin Provisioning**과 **Thick Provisioning**은 물리 저장 공간을 언제 확보하는지에 따라 구분된다.

이번 글은 VMware Fusion 기반 Kubernetes 3노드 실습에서 확인한 디스크 용량 부족, Worker 노드의 가상 디스크 확장, Ubuntu LVM 및 파일시스템 확장 과정을 바탕으로 두 방식을 비교한다.

핵심 차이는 다음과 같다.

- **Thin Provisioning**: 가상 디스크의 최대 용량을 먼저 설정하고, 호스트의 물리 공간은 데이터가 기록되는 만큼 점진적으로 사용한다.
- **Thick Provisioning**: 가상 디스크 생성 시 설정한 전체 용량을 호스트의 물리 저장 공간에서 미리 확보한다.

이 차이는 초기 저장 공간 사용량뿐 아니라 VM 생성 시간, 공간 고갈 위험, 용량 계획, 최초 쓰기 성능 등에 영향을 준다.

![Thin Provisioning과 Thick Provisioning의 저장 공간 할당 비교](/assets/images/posts/thin-provisioning-vs-thick-provisioning-vmware-kubernetes/provisioning-overview.png)

## 1. Provisioning과 가상 디스크 구조

Provisioning은 시스템이나 애플리케이션이 사용할 자원을 준비하고 할당하는 과정이다. 스토리지 Provisioning은 VM이나 애플리케이션이 사용할 디스크 또는 볼륨을 구성하는 작업을 의미한다.

VMware 가상 머신에서 게스트 운영체제는 가상 디스크를 실제 블록 디바이스처럼 인식한다. 반면 호스트에서는 VMDK(Virtual Machine Disk) 파일을 비롯한 가상 디스크 객체를 통해 저장 공간을 관리한다.

```text
Ubuntu Guest OS
  └─ ext4 Filesystem
      └─ LVM Logical Volume
          └─ LVM Physical Volume
              └─ Partition
                  └─ Virtual Disk (/dev/sda)
                      └─ VMware Virtual Disk (VMDK)
                          └─ macOS Host Filesystem
                              └─ Physical SSD
```

디스크 용량을 확인할 때는 계층을 구분해야 한다.

| 계층 | 확인 대상 | 의미 |
|---|---|---|
| Host | macOS의 `df -h /` | Mac SSD의 실제 여유 공간 |
| Hypervisor | VMDK 파일 및 가상 디스크 설정 | VM에 제공한 논리 용량과 호스트 점유량 |
| Guest Block Device | `lsblk` | Ubuntu가 인식하는 디스크 및 파티션 |
| LVM | `pvs`, `vgs`, `lvs` | PV, VG, LV의 용량 |
| Filesystem | `df -hT` | 마운트된 파일시스템의 크기와 사용량 |

게스트 OS가 60GB 디스크를 인식한다고 해서 호스트 SSD에서도 처음부터 60GB를 사용하고 있다는 뜻은 아니다. 반대로 게스트 파일시스템에 여유 공간이 남아 있더라도 호스트의 실제 공간이 부족하면 추가 쓰기가 실패할 수 있다.

## 2. Thin Provisioning

### 2.1 개념

Thin Provisioning은 가상 디스크의 최대 용량을 먼저 설정하고, 호스트의 물리 저장 공간은 데이터가 기록되는 시점에 필요한 만큼 점진적으로 할당하는 방식이다.

VMware Fusion에서는 이와 대응되는 디스크 형태를 **Sparse Virtual Disk**라고 표현한다. 게스트 OS는 설정된 최대 용량을 디스크 크기로 인식하지만, 호스트의 가상 디스크 파일은 데이터가 기록되면서 커진다.

예를 들어 최대 60GB인 가상 디스크에 게스트 데이터가 약 8GB 기록되었다고 가정해 보자.

| 항목 | 예시 |
|---|---:|
| 가상 디스크 최대 용량 | 60GB |
| 게스트에 기록된 데이터 | 약 8GB |
| 호스트 실제 점유량 | 데이터 및 메타데이터 등에 따라 증가 |
| 추가 사용 가능 논리 용량 | 최대 용량 범위 내 |

실제 VMDK 점유량은 파일시스템 메타데이터, 스냅샷, 디스크 형식, 할당 단위 등에 영향을 받으므로 게스트 데이터 사용량과 정확하게 일치하지 않는다.

### 2.2 동작 과정

```text
1. 최대 60GB 가상 디스크 생성
             |
             v
2. Ubuntu는 60GB 블록 디바이스로 인식
             |
             v
3. 파일 생성 및 패키지·컨테이너 이미지 기록
             |
             v
4. 기록에 필요한 블록만 호스트 저장 공간 사용
             |
             v
5. 데이터가 증가하면서 Sparse VMDK도 증가
```

Thin 방식에서는 VM에 논리적으로 제공한 용량과 호스트의 실제 사용량이 분리된다.

### 2.3 장점

**저장 공간 효율성**

실제로 사용하지 않는 디스크 영역을 처음부터 모두 확보할 필요가 없다. SSD 용량이 제한적인 개인 개발 환경에서 여러 VM을 운영할 때 유리하다.

**빠른 초기 생성**

전체 디스크 공간을 미리 할당하고 초기화하지 않으므로 일반적으로 초기 생성이 빠르다.

**유연한 용량 계획**

실제 사용량이 적은 VM에 넉넉한 논리 용량을 제공하면서 초기 호스트 공간 소비를 줄일 수 있다.

### 2.4 단점과 운영 위험

Thin Provisioning에서 가장 주의해야 할 문제는 **Overprovisioning**이다. 이는 호스트가 실제로 보유한 물리 저장 공간보다 큰 논리적 디스크 용량을 VM들에 제공하는 상황을 의미한다.

예를 들어 Mac에 실제 여유 공간이 40GB 남아 있고, VM 세 대에 각각 최대 60GB 가상 디스크를 제공했다면 논리적 용량의 합계는 180GB가 된다.

```text
macOS Host
+----------------------------------+
| Available Physical Space: 40GB   |
+----------------------------------+

Virtual Machines
+----------------------------------+
| Control Plane : 60GB             |
| Worker 1      : 60GB             |
| Worker 2      : 60GB             |
+----------------------------------+

Total Logical Capacity: 180GB
Host Available Space:    40GB
```

초기에는 각 VM의 실제 사용량이 적어 문제가 없을 수 있다. 그러나 컨테이너 이미지 다운로드, 로그 증가, 임시 데이터 생성 등이 계속되면 호스트의 물리 공간이 먼저 고갈될 수 있다.

게스트 OS에서는 파일시스템에 여유 공간이 남아 있어도 호스트가 VMDK에 추가 데이터를 기록하지 못하면 VM의 쓰기 작업이 실패하거나 VM이 일시 중지되는 등 문제가 발생할 수 있다.

그 밖에 고려할 사항은 다음과 같다.

- 최초로 기록하는 블록에 공간을 할당하고 초기화하는 비용이 발생할 수 있다.
- 게스트에서 파일을 삭제해도 VMDK 파일의 호스트 점유량이 자동으로 줄어들지는 않는다.
- 스냅샷은 별도의 저장 공간을 소비할 수 있다.
- 호스트의 실제 여유 공간과 VM의 최대 성장 가능 용량을 함께 모니터링해야 한다.
- Thin 방식이 항상 성능이 낮은 것은 아니다. 실제 성능은 저장 장치, 캐시, 파일시스템, 워크로드와 최초 블록 쓰기 여부 등에 영향을 받는다.

## 3. Thick Provisioning

### 3.1 개념

Thick Provisioning은 가상 디스크를 생성할 때 설정한 전체 용량을 호스트 물리 저장 공간에서 미리 확보하는 방식이다.

60GB 가상 디스크를 Thick 방식으로 생성했다면 게스트에서 실제로 8GB만 사용하더라도 해당 디스크를 위해 기본적으로 60GB를 확보한다.

| 항목 | 예시 |
|---|---:|
| 가상 디스크 용량 | 60GB |
| 게스트 데이터 사용량 | 8GB |
| 호스트 사전 확보 공간 | 약 60GB |
| 게스트의 미사용 논리 공간 | 약 52GB |

### 3.2 장점

**물리 공간 사전 확보**

VM 생성 시 필요한 공간을 미리 확보하므로 여러 Thin 디스크가 동시에 호스트 공간을 요구하는 상황을 줄인다.

**명확한 용량 계획**

VM별로 확보한 저장 공간을 예측하고 관리하기 쉽다.

**최초 쓰기 동작의 예측 가능성**

디스크 형식에 따라 생성 단계에서 블록 초기화까지 수행할 수 있으므로 최초 블록 쓰기 시 발생하는 초기화 비용을 줄일 수 있다.

단, Thick Provisioning이 물리 SSD 장애나 파일시스템 손상까지 방지하는 것은 아니다.

### 3.3 단점

- 실제 사용하지 않는 공간까지 미리 확보하므로 저장 공간 효율이 낮아질 수 있다.
- 전체 공간을 할당하거나 초기화하므로 VM 생성 시간이 더 걸릴 수 있다.
- 호스트의 여유 공간이 부족하면 VM 생성이나 디스크 확장이 어려워진다.
- 여러 개발용 VM을 운영할 때 초기 스토리지 소비량이 커진다.

### 3.4 Thick Provisioning의 세부 유형

VMware vSphere에서는 Thick Provisioning을 대표적으로 Lazy Zeroed Thick과 Eager Zeroed Thick으로 구분한다.

| 유형 | 생성 시 전체 공간 확보 | 생성 시 블록 0 초기화 | 특징 |
|---|---|---|---|
| Lazy Zeroed Thick | 예 | 아니요 | 최초 블록 쓰기 시 초기화 비용이 발생할 수 있음 |
| Eager Zeroed Thick | 예 | 예 | 생성 시 초기화까지 수행하며 생성 시간이 더 걸릴 수 있음 |

이 구분은 VMware vSphere의 가상 디스크 형식에 관한 것이다. VMware Fusion의 `Pre-allocate disk space` 옵션과 용어 및 세부 동작을 완전히 동일한 체계로 간주해서는 안 된다.

## 4. Thin Provisioning과 Thick Provisioning 비교

| 비교 항목 | Thin Provisioning | Thick Provisioning |
|---|---|---|
| 물리 공간 할당 | 데이터 기록에 따라 점진적 할당 | 생성 시 전체 용량 확보 |
| 초기 호스트 공간 사용 | 상대적으로 적음 | 설정한 용량만큼 큼 |
| 가상 디스크 생성 | 일반적으로 빠름 | 할당 및 초기화에 따라 더 오래 걸릴 수 있음 |
| 저장 공간 효율 | 높음 | 상대적으로 낮음 |
| 용량 예측 | 실제 사용량 모니터링 필요 | VM별 확보량 예측이 쉬움 |
| Overprovisioning | 가능 | 일반적으로 물리 공간을 초과한 예약은 하지 않음 |
| 호스트 공간 고갈 위험 | 지속적인 계획과 모니터링 필요 | 사전 확보로 위험을 줄임 |
| 최초 쓰기 비용 | 블록 할당 및 초기화 비용이 발생할 수 있음 | 디스크 형식에 따라 다름 |
| 대표적 활용 | 개발 및 테스트, 로컬 VM 랩 | 공간 예약이 중요한 환경 |

### 4.1 공간 할당 차이

60GB 가상 디스크에 8GB의 데이터가 기록되었다고 가정한다.

**Thin Provisioning**

```text
가상 디스크 최대 용량: 60GB

+----------------------------------------+
| [########]............................. |
+----------------------------------------+

기록 데이터와 메타데이터 등에 따라
호스트의 실제 점유량이 증가한다.
```

**Thick Provisioning**

```text
가상 디스크 용량: 60GB

+----------------------------------------+
| [########][##########################] |
+----------------------------------------+

전체 용량을 호스트에서 미리 확보한다.
```

위 그림은 개념도다. 실제 VMDK 점유량은 스냅샷, 메타데이터, 디스크 포맷 및 파일시스템 동작에 따라 달라질 수 있다.

## 5. VMware Fusion에서 디스크 할당 방식 확인하기

이번 실습은 Intel MacBook Pro의 VMware Fusion에서 Ubuntu VM 세 대를 운영하는 환경이다. 호스트 SSD 용량이 제한적이므로 초기 설계에서는 Thin 방식에 해당하는 Sparse Virtual Disk를 우선 고려했다.

VMware Fusion에서는 버전에 따라 표시가 조금씩 다를 수 있지만, 디스크 설정의 **Pre-allocate disk space** 옵션을 통해 사전 할당 여부를 확인할 수 있다.

![VMware Fusion의 Pre-allocate disk space 설정 화면](/assets/images/posts/thin-provisioning-vs-thick-provisioning-vmware-kubernetes/fusion-preallocate-setting.png)

### 5.1 Sparse Virtual Disk 구성

일반적으로 **Pre-allocate disk space** 옵션을 해제하면 Sparse 방식으로 구성된다.

1. 가상 머신을 정상 종료한다.
2. VMware Fusion에서 해당 VM의 Settings를 연다.
3. Hard Disk 설정을 선택한다.
4. Advanced 옵션을 확인한다.
5. Pre-allocate disk space가 선택되어 있지 않은지 확인한다.

### 5.2 Pre-allocated Virtual Disk 구성

반대로 **Pre-allocate disk space**를 활성화하면 가상 디스크의 전체 공간을 미리 확보하는 방식으로 구성된다.

이 경우 가상 디스크 최대 용량에 해당하는 호스트 여유 공간이 필요하다. 사전 할당 작업은 시간이 걸릴 수 있고, 디스크 축소나 공간 회수 절차에도 제약이 생길 수 있으므로 변경 전에 백업과 여유 공간을 확인해야 한다.

### 5.3 함께 혼동하기 쉬운 옵션

**Split disk into multiple files**는 가상 디스크를 여러 파일로 나누어 저장하는 옵션이다. Thin/Thick 여부를 결정하는 옵션과는 별개다.

즉, 디스크를 여러 파일로 나누었다고 해서 Thin Provisioning이 되는 것은 아니다.

## 6. Kubernetes 노드에서 디스크 용량이 중요한 이유

Kubernetes Worker 노드는 컨테이너 실행과 Pod 관리를 위해 로컬 디스크를 지속적으로 사용한다.

대표적인 경로는 다음과 같다.

| 경로 | 용도 |
|---|---|
| `/var/lib/containerd` | 컨테이너 이미지, 레이어 및 런타임 데이터 |
| `/var/lib/kubelet` | Pod 및 볼륨 관련 데이터 |
| `/var/log` | 시스템 및 서비스 로그 |
| `/var/log/pods` | Pod 로그 |
| `/var/log/containers` | 컨테이너 로그 접근 경로 |

containerd와 kubelet 데이터가 루트 파일시스템과 같은 디스크를 사용하면 이미지 다운로드, Pod 생성, 로그 증가가 루트 파일시스템의 여유 공간에 영향을 준다.

### 6.1 실습 환경에서 확인한 디스크 사용량

Worker 노드의 초기 루트 파일시스템은 약 9.8GB였고, 확인 당시 약 8.0GB를 사용하고 있었다.

```text
Filesystem
/dev/mapper/ubuntu--vg-ubuntu--lv

Size:  9.8G
Used:  8.0G
Avail: 1.3G
Use%:  87%
```

루트 파일시스템에서 사용할 수 있는 공간이 약 1.3GB에 불과했다. 컨테이너 이미지와 kubelet 데이터가 같은 파일시스템을 사용하는 환경에서는 이미지나 로그가 증가할 때 디스크 압박이 빠르게 발생할 수 있다.

### 6.2 Kubernetes DiskPressure

DiskPressure는 노드의 디스크 관련 자원이 kubelet의 압박 임계값에 도달했음을 나타내는 Node Condition이다.

Kubelet은 다음과 같은 파일시스템 신호를 사용할 수 있다.

| 식별자 | 의미 |
|---|---|
| `nodefs` | 노드의 기본 파일시스템. 로컬 볼륨, 로그, kubelet 데이터 등이 위치할 수 있음 |
| `imagefs` | 컨테이너 이미지 저장에 사용하는 선택적 파일시스템 |
| `containerfs` | 컨테이너 쓰기 레이어 저장에 사용하는 선택적 파일시스템 |

이 식별자들이 반드시 서로 다른 물리 디스크나 마운트 지점을 뜻하는 것은 아니다. 일반적인 구성에서는 두 개 이상의 식별자가 동일한 파일시스템을 가리킬 수 있다. `containerfs` 지원 여부도 Kubernetes 버전과 컨테이너 런타임 구성에 따라 달라진다.

Kubelet은 사용 가능한 바이트뿐 아니라 inode 여유량도 감시한다. 관련 신호가 설정된 임계값에 도달하면 DiskPressure Condition이 설정될 수 있으며, 노드에는 `node.kubernetes.io/disk-pressure` taint가 반영되어 일반적인 Pod 스케줄링이 제한된다. 이후 kubelet은 불필요한 컨테이너 및 이미지를 정리하고, 공간이 충분히 확보되지 않으면 Pod를 Eviction할 수 있다.

따라서 `df -h`만 확인해서는 충분하지 않다.

```bash
# 파일시스템 사용량
df -hT

# inode 사용량
df -ih

# 블록 장치와 마운트 구조
lsblk -f

# containerd 데이터 사용량
sudo du -xhd1 /var/lib/containerd 2>/dev/null

# kubelet 데이터 사용량
sudo du -xhd1 /var/lib/kubelet 2>/dev/null

# Kubernetes 노드 상태
kubectl describe node <node-name>

# DiskPressure 관련 이벤트
kubectl get events -A --sort-by=.lastTimestamp
```

이번 클러스터 구축 과정에서 DiskPressure 상태를 관찰했고 Worker의 루트 파일시스템 여유 공간도 제한적임을 확인했다. 다만 특정 DiskPressure 이벤트의 직접 원인이 해당 루트 디스크였는지, inode 또는 별도 파일시스템의 임계값이었는지는 당시 kubelet 로그와 eviction 통계를 확인해야 한다. 관찰한 두 현상을 동일한 원인으로 단정하지 않는다.

## 7. 가상 디스크 확장과 Ubuntu LVM 확장

VMware Fusion에서 가상 디스크의 최대 용량을 늘리면 하이퍼바이저가 제공하는 블록 장치 크기가 커진다. 그러나 게스트 운영체제의 파티션, LVM, 파일시스템까지 자동으로 확장되는 것은 아니다.

전체 확장 과정은 다음과 같다.

```text
VMware Fusion에서 가상 디스크 확장
              |
              v
Ubuntu가 더 큰 블록 장치 인식
              |
              v
Partition 확장
              |
              v
LVM Physical Volume 확장
              |
              v
LVM Logical Volume 확장
              |
              v
ext4 Filesystem 확장
              |
              v
df -h에서 추가 공간 확인
```

### 7.1 실제 확장 전후 비교

이번 실습 기록에서 Worker의 가상 디스크는 60GB로 인식되었다. 기존 루트 파일시스템은 약 10GB 수준이었고, 파티션 및 LVM을 확장한 뒤 약 57.3GB까지 늘어났다.

확장 후 `lsblk` 결과는 다음과 같다.

![Worker 노드에서 확장 후 확인한 lsblk 결과](/assets/images/posts/thin-provisioning-vs-thick-provisioning-vmware-kubernetes/worker-lsblk-after-expansion.png)

파일시스템 결과는 다음과 같다.

```text
Filesystem                        Type  Size  Used Avail Use% Mounted on
/dev/mapper/ubuntu--vg-ubuntu--lv ext4   57G  8.0G   46G  15% /
```

즉, 가상 디스크의 용량만 늘리는 것이 아니라 파티션, LVM PV, LV, ext4 파일시스템까지 확장해야 한다.

### 7.2 실제 사용한 확장 명령

아래 명령은 실습 당시 확인된 장치 구성을 기준으로 한다. 다른 VM에 그대로 적용하지 말고 먼저 `lsblk`와 `pvs`로 장치명과 LVM 구성을 확인해야 한다.

**1단계. 디스크와 파티션 확인**

```bash
lsblk -f
```

**2단계. 파티션 확장**

```bash
sudo growpart /dev/sda 3
```

기존 `/dev/sda3` 파티션의 끝 지점을 확장한다.

**3단계. LVM Physical Volume 확장**

```bash
sudo pvresize /dev/sda3
```

확장된 파티션의 크기를 LVM Physical Volume에 반영한다.

**4단계. Logical Volume과 파일시스템 확장**

```bash
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
```

| 옵션 | 의미 |
|---|---|
| `-r` | LV 확장 후 파일시스템도 함께 확장 |
| `-l` | 익스텐트 단위로 크기 지정 |
| `+100%FREE` | Volume Group의 남은 여유 익스텐트 전체 사용 |

**5단계. 결과 확인**

```bash
lsblk
pvs
vgs
lvs
df -hT /
```

각 계층에서 용량이 정상적으로 증가했는지 확인한다. `lvextend -r`을 사용하면 파일시스템 확장도 함께 수행하므로 별도로 `resize2fs`를 실행할 필요는 없다.

### 7.3 확장 작업 시 주의 사항

- 중요한 데이터와 VM 설정을 백업한다.
- 가상 디스크를 확장하기 전에 VM을 안전하게 종료한다.
- 디스크 장치명과 파티션 번호를 정확하게 확인한다.
- PV, VG, LV 구조와 남은 익스텐트를 확인한다.
- 스냅샷이 존재한다면 디스크 확장 가능 여부를 먼저 확인한다.
- 작업 후 `lsblk`, `pvs`, `vgs`, `lvs`, `df -hT`를 함께 확인한다.
- Kubernetes 노드는 확장 작업 후 Ready 상태와 Pod 상태까지 확인한다.

## 8. Host, Guest, Kubernetes 계층별 디스크 모니터링

Thin Provisioning은 개인 개발 및 테스트용 Kubernetes 환경에서 유용하다. VM마다 충분한 논리적 디스크 용량을 제공하면서 초기 호스트 저장 공간 사용량을 줄일 수 있기 때문이다.

그러나 Kubernetes 워크로드가 증가하면 다음과 같은 데이터가 호스트의 실제 디스크 공간을 소비한다.

1. 컨테이너 이미지와 이미지 레이어
2. Pod의 쓰기 가능한 컨테이너 레이어
3. 컨테이너 및 시스템 로그
4. EmptyDir 등의 임시 볼륨
5. VM 스냅샷과 가상 디스크 메타데이터

따라서 게스트 OS의 파일시스템 여유 공간만 확인해서는 안 된다. 호스트와 게스트, Kubernetes를 함께 확인해야 한다.

### 8.1 macOS Host

```bash
# macOS 파일시스템 여유 공간
df -h /

# VM 디렉터리별 실제 점유량
du -sh ~/Virtual\ Machines.localized/K8s-Lab/VMs/*
```

![macOS 호스트의 디스크 사용량 확인](/assets/images/posts/thin-provisioning-vs-thick-provisioning-vmware-kubernetes/macos-disk-usage.png)

VMware Fusion의 VM 디렉터리 아래에는 VMDK 외에도 설정 파일, 스냅샷, 메모리 상태 파일 등이 있을 수 있다. 따라서 개별 VMDK 크기만으로 VM 전체 점유량을 판단하지 않는다.

![VM별 디렉터리 점유량 확인](/assets/images/posts/thin-provisioning-vs-thick-provisioning-vmware-kubernetes/vm-directory-usage.png)

### 8.2 Ubuntu Guest

```bash
# 파일시스템 사용량
df -hT

# inode 사용량
df -ih

# 블록 장치 및 파티션
lsblk -f
```

### 8.3 Kubernetes

```bash
# 노드 상태
kubectl get nodes

# 노드 상세 상태
kubectl describe nodes

# 최근 이벤트
kubectl get events -A --sort-by=.lastTimestamp
```

![Kubernetes 노드 및 디스크 상태 확인](/assets/images/posts/thin-provisioning-vs-thick-provisioning-vmware-kubernetes/kubernetes-node-storage-check.png)

| 발생 위치 | 주요 확인 대상 |
|---|---|
| macOS Host | 실제 SSD 여유 공간 |
| VMware | VMDK 논리 용량과 실제 점유량 |
| Ubuntu Guest | 파일시스템, inode, LVM |
| Kubernetes | DiskPressure, Eviction, kubelet 이벤트 |

이처럼 계층별로 확인하면 호스트 저장 공간 부족인지, 게스트 파일시스템 부족인지, Kubernetes가 감지한 nodefs 또는 imagefs 압박인지 구분하는 데 도움이 된다.

## 9. 어떤 방식을 선택할 것인가?

두 방식 중 어느 하나가 모든 환경에서 우수한 것은 아니다. 스토리지 사용 패턴과 운영 요구사항에 따라 선택해야 한다.

### Thin Provisioning을 고려할 환경

- 개인 개발 및 테스트용 VM
- Kubernetes 실습 클러스터
- 다수의 VM을 운영하는 로컬 랩
- 초기 호스트 저장 공간이 제한적인 환경
- 실제 사용량에 따라 물리 공간을 확보하고 싶은 환경

단, 호스트 스토리지 사용량을 지속적으로 모니터링하고 공간이 부족해지기 전에 정리 또는 확장할 수 있어야 한다.

### Thick Provisioning을 고려할 환경

- VM별 저장 공간을 사전에 확보해야 하는 환경
- 스토리지 용량을 명확하게 예약해야 하는 환경
- 운영 중 공간 할당 실패 가능성을 줄이고 싶은 환경
- 특정 디스크 형식이나 워크로드 요구사항이 있는 환경

Thick Provisioning을 사용해도 물리 저장 장치의 장애나 파일시스템 손상에 대비하는 백업 및 복구 체계는 별도로 필요하다.

### 이번 실습 환경에서의 판단

이번 프로젝트는 2018 Intel MacBook Pro의 16GB RAM과 256GB SSD 환경에서 VMware Fusion 기반 Kubernetes 3노드를 운영한다.

VM 세 대를 동시에 구동해야 하므로 호스트 저장 공간을 효율적으로 사용하는 것이 중요하다. 따라서 초기 설계에서는 Thin Provisioning에 해당하는 Sparse Virtual Disk를 우선 고려했다.

다만 Thin 방식으로 설정했다고 해서 실제 저장 공간의 제약이 사라지는 것은 아니다. VM별 논리적 디스크 용량, 실제 VMDK 증가량, 스냅샷, macOS 자체 사용 공간까지 고려해야 한다.

또한 containerd 데이터와 kubelet 데이터가 루트 파일시스템을 공유한다면 루트 디스크 자체의 용량을 충분히 확보하거나 별도 데이터 디스크로 분리하는 설계도 검토할 수 있다.

## 10. 마치며

Thin Provisioning과 Thick Provisioning의 본질적인 차이는 **물리 저장 공간을 언제 확보하는가**에 있다. 즉, 미리 확보하는가, 아니면 데이터 기록에 따라 점진적으로 할당하는가의 차이다.

Thin Provisioning은 실제 데이터가 기록될 때 물리 공간을 점진적으로 사용한다. 초기 공간 효율이 높지만 호스트 저장 공간을 지속적으로 관리해야 한다.

Thick Provisioning은 가상 디스크 생성 시 전체 공간을 미리 확보한다. VM별 용량을 예측하기 쉽지만 사용하지 않는 공간까지 차지한다.

이번 Kubernetes 실습에서는 Worker 노드의 루트 파일시스템이 약 9.8GB였고, 약 8GB를 사용해 여유 공간이 제한적임을 확인했다. 이후 가상 디스크를 60GB로 확장하고 파티션, LVM PV, LV, ext4 파일시스템을 순차적으로 확장해 약 57.3GB의 루트 파일시스템을 확보했다.

이 과정에서 확인한 중요한 점은 디스크 확장을 VMware 설정 화면에서 끝낼 수 없다는 것이다. 하이퍼바이저의 가상 디스크, 게스트 OS의 블록 장치, 파티션, LVM, 파일시스템이 순서대로 연결되어야 실제 사용 가능한 공간이 증가한다.

또한 Kubernetes의 DiskPressure는 단순한 디스크 사용률 하나만으로 판단해서는 안 된다. nodefs와 imagefs의 가용 공간, inode, kubelet의 eviction 임계값과 로그를 함께 확인해야 한다.

결국 가상화 환경의 스토리지 운영은 VM에 큰 디스크를 할당하는 문제가 아니다. **논리적 용량과 물리적 용량을 구분하고, 실제 워크로드가 소비하는 저장 공간을 예측하며, 호스트부터 컨테이너 런타임까지 전체 스토리지 계층을 관리하는 운영 문제다.**

## 참고 자료

- [Broadcom - Making a Fusion virtual disk pre-allocated or sparse](https://community.broadcom.com/vmware-cloud-foundation/blogs/jahnin-rajamoni/2026/12/11/making-a-fusion-virtual-disk-pre-allocated-or-sparse)
- [Broadcom - Verifying sufficient disk space for a VMware Fusion virtual machine](https://community.broadcom.com/vmware-cloud-foundation/blogs/jahnin-rajamoni/2026/12/11/verifying-sufficient-disk-space-for-a-vmware-fusion-virtual-machine)
- [VMware Fusion Pro 13 Documentation](https://techdocs2-prod.adobecqms.net/content/dam/broadcom/techdocs/us/en/pdf/vmware/desktop-hypervisors/fusion/vmware-fusion-pro-13.pdf)
- [Kubernetes - Node-pressure Eviction](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/)
- [Kubernetes - Image Filesystem](https://kubernetes.io/blog/2024/01/23/kubernetes-separate-image-filesystem/)
- [Red Hat - Configuring and Managing Logical Volumes](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_and_managing_logical_volumes/)

관련 실습 기록: [Mac VMware Fusion 기반 Kubernetes 3노드 구축](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)
