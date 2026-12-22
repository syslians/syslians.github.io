---
layout: post
title: "Nmap 스캔 실습 — Kali Linux와 Windows 7 Wireshark 분석"
date: 2026-12-22 00:00:00 +0900
categories: ["Network", "Linux"]
tags: ["Nmap", "Kali Linux", "Windows 7", "Wireshark", "TCP", "UDP", "Port Scanning"]
permalink: /posts/2026-12-22-nmap-scan-kali-windows7-wireshark/
notion_source: "https://app.notion.com/p/04_Nmap-Kali-Linux-Windows-7-Wireshark-43eaa16a5aa481e79cd1ff08a6870007"
---

# 1. 실습 개요

Kali Linux에서 Nmap을 사용해 Windows 7 시스템의 TCP·UDP 포트 상태와 호스트 활성 여부를 확인한다. Windows 7에서는 Wireshark로 스캔 패킷을 캡처하여 TCP Flag, 응답 패킷, ICMP 메시지 및 ARP 동작을 분석한다.

## 실습 환경

<table header-row="true">
<tr>
<td>
구분
</td>
<td>
운영체제
</td>
<td>
IP 주소
</td>
<td>
역할
</td>
</tr>
<tr>
<td>
공격자(스캐너)
</td>
<td>
Kali Linux
</td>
<td>
192.168.2.50/24 
</td>
<td>
Nmap 스캔 실행
</td>
</tr>
<tr>
<td>
대상 시스템
</td>
<td>
Windows 7
</td>
<td>
192.168.2.181/24 
</td>
<td>
Wireshark 패킷 캡처
</td>
</tr>
</table>

- 두 시스템은 동일한 L2 네트워크에 연결되어 있어야 한다.
- 실제 서브넷 마스크가 /24가 아니라면 아래 명령의 네트워크 범위를 실제 환경에 맞게 수정한다.
- 본 실습은 본인이 관리하는 격리된 실습 네트워크에서만 수행한다.
- Windows 7은 지원이 종료된 운영체제이므로 외부 인터넷에 노출하지 않는다.

## 1.1 사전 점검

### Kali Linux

```bash
ip -br addr
ip route
ping -c 4 192.168.2.181
```

![실습 화면 01](/assets/images/posts/2026-12-22-nmap-scan-kali-windows7-wireshark/01.png)

Kali의 인터페이스에 192.168.2.50/24가 설정되어 있는지 확인한다. 기본 경로와 대상 호스트로의 통신 여부도 확인한다.

### Windows 7

명령 프롬프트에서 실행한다.

![실습 화면 02](/assets/images/posts/2026-12-22-nmap-scan-kali-windows7-wireshark/02.png)

```shell
ipconfig /all
```

IP 주소가 192.168.2.181이고 Kali와 동일한 서브넷인지 확인한다.

수신 대기 중인 TCP·UDP 포트 확인. 80번 웹 포트가 열려있다. 

![실습 화면 03](/assets/images/posts/2026-12-22-nmap-scan-kali-windows7-wireshark/03.png)

- 

### Wireshark 캡처 준비

1. Windows 7에서 Wireshark를 실행한다.
2. 192.168.2.181이 연결된 네트워크 어댑터를 선택한다.
3. 캡처를 시작한다.
4. Kali에서 각 Nmap 명령을 실행한다.
5. 스캔이 끝난 뒤 캡처를 중지하고 필요한 패킷을 확인한다.

기본 캡처 필터는 비워 두고 전체 트래픽을 수집하는 것을 권장한다. 아래에 제시하는 값은 캡처 후 사용하는 디스플레이 필터다.

# 2. Nmap 기본 정보

Nmap(Network Mapper)은 네트워크 호스트 탐색과 포트 스캔, 서비스 및 버전 확인, 운영체제 추정, NSE 스크립트 기반 점검 기능을 제공하는 도구다.

- 공식 사이트: [https://nmap.org](https://nmap.org)
- 도움말: `nmap -h`
- 상세 매뉴얼: `man nmap`

Kali에서 버전 확인:

```bash
nmap --version
nmap -h
```

# 3. TCP Connect 스캔 (-sT)

## 3.1 개념

TCP Connect 스캔은 운영체제의 TCP 연결 기능을 이용해 대상 포트에 실제 연결을 시도하는 방식이다. TCP 3-Way Handshake가 완료되므로 SYN 스캔보다 연결 흔적이 명확하게 남을 수 있다.

### 포트가 Open인 경우

```txt
Kali (192.168.2.50)                 Windows 7 (192.168.2.181)
       |                                         |
       | ------------ SYN --------------------> |
       | <--------- SYN, ACK ------------------ |
       | ------------ ACK --------------------> |
       |                                         |
       | 연결 종료 패킷 전송 ------------------> |
```

연결이 성립한 뒤 연결 종료 과정이 이어진다. 실제 종료 패킷은 운영체제와 소켓 처리 상황에 따라 FIN 또는 RST 등이 관찰될 수 있다.

### 포트가 Closed인 경우

```txt
Kali (192.168.2.50)                 Windows 7 (192.168.2.181)
       |                                         |
       | ------------ SYN --------------------> |
       | <--------- RST, ACK ------------------ |
       |                                         |
```

대상 포트에서 연결을 받아 주는 서비스가 없으면 일반적으로 RST, ACK 응답이 돌아온다.

## 3.2 실습

모든 포트를 대상으로 Connect Scan을 한다.

```c++
sudo nmap -sT -p 80 -n 192.168.2.181
```

![실습 화면 04](/assets/images/posts/2026-12-22-nmap-scan-kali-windows7-wireshark/04.png)

## 3.3 Wireshark 에서 마지막 ACK만 분석

```c++
ip.src == 192.168.2.50 &&
ip.dst == 192.168.2.181 &&
tcp.flags.ack == 1 &&
tcp.flags.syn == 0 &&
tcp.flags.reset == 0 &&
tcp.len == 0
```

![실습 화면 05](/assets/images/posts/2026-12-22-nmap-scan-kali-windows7-wireshark/05.png)

열려있는 포트에 대해 3way handshake 까지 수행하는것을 확인할 수 있다.

# 4. TCP SYN / Half-Open 스캔 (-sS)

## 4.1 개념

SYN 스캔은 TCP 연결을 시작하는 SYN 패킷을 전송한 뒤 응답을 확인하고, 연결이 완성되기 전에 RST를 보내 연결을 종료하는 방식이다.

### 포트가 Open인 경우

```txt
Kali (192.168.2.50)                 Windows 7 (192.168.2.181)
       |                                         |
       | ------------ SYN --------------------> |
       | <--------- SYN, ACK ------------------ |
       | ------------ RST --------------------> |
       |                                         |
```

### 포트가 Closed인 경우

```txt
Kali (192.168.2.50)                 Windows 7 (192.168.2.181)
       |                                         |
       | ------------ SYN --------------------> |
       | <--------- RST, ACK ------------------ |
       |                                         |
```

## 4.2 실습

전체 포트를 대상으로 syn scan

먼저 Windows 7에서 실제 LISTENING 상태인 TCP 포트를 확인한다.  **전체 TCP 포트 1\~65535**를 스캔하려면 다음 명령어를 사용한다 

Kali에서 실행 TCP Syn Scan

```bash
sudo nmap -sS -p- -n -T4 192.168.2.181
```

![실습 화면 06](/assets/images/posts/2026-12-22-nmap-scan-kali-windows7-wireshark/06.png)

| 옵션 | 의미 |
| --- | --- |
| `-sS` | TCP SYN 스캔 |
| `-sT` | TCP Connect 스캔 |
| `-p-` | TCP 포트 1\~65535 전체 |
| `-sV` | 서비스 및 버전 탐지 |
| `-n` | DNS 역방향 조회 비활성화 |
| `-T4` | 스캔 속도 프로파일 |
| `-oN` | 결과를 일반 텍스트 파일로 저장 |

## 3.3 WIndow7에서 Wireshark 분석

SYN 패킷만 확인:

```javascript
ip.src == 192.168.2.50 && tcp.flags.syn == 1 && tcp.flags.ack == 0
```

![실습 화면 07](/assets/images/posts/2026-12-22-nmap-scan-kali-windows7-wireshark/07.png)

FIN 패킷만 확인

```javascript
ip.src == 192.168.2.181 && tcp.flags.reset == 1
```

![실습 화면 08](/assets/images/posts/2026-12-22-nmap-scan-kali-windows7-wireshark/08.png)

# 5. TCP FIN 스캔 (-sF)

## 5.1 개념

TCP FIN 스캔은 FIN Flag만 설정한 세그먼트를 전송하고 대상의 응답을 관찰한다.

RFC에 정의된 TCP 동작을 따르는 시스템에서는 다음과 같이 해석할 수 있다.

- Open 포트: 일반적으로 응답이 없을 수 있다.
- Closed 포트: RST 응답이 돌아올 수 있다.

단, 응답이 없다는 사실만으로 Open이라고 확정할 수는 없다. 방화벽에서 패킷을 차단해도 응답이 없을 수 있다.

## 5.2 실습

```bash
sudo nmap -sF -p- -n -T4 192.168.2.181
```

![실습 화면 09](/assets/images/posts/2026-12-22-nmap-scan-kali-windows7-wireshark/09.png)

## 5.3 Wireshark 분석

```javascript
ip.src == 192.168.2.50 && ip.dst == 192.168.2.181 && tcp.flags.fin == 1
```

![실습 화면 10](/assets/images/posts/2026-12-22-nmap-scan-kali-windows7-wireshark/10.png)

대상의 RST 응답:

```javascript
ip.src == 192.168.2.181 && tcp.flags.reset == 1
```

![실습 화면 11](/assets/images/posts/2026-12-22-nmap-scan-kali-windows7-wireshark/11.png)

Windows 7의 TCP/IP 스택은 FIN/NULL/X-Mas 스캔에 대해 RFC에서 기대하는 방식과 다르게 응답할 수 있다. 따라서 Windows 7에서는 이 세 스캔으로 Open과 Closed를 안정적으로 구분할 수 없으며, Nmap 결과가 `open|filtered` 또는 예상과 다른 상태로 나타날 수 있다. 이 점을 실습 결과에 기록한다.

# 6. TCP NULL 스캔 (-sN)

## 6.1 개념

TCP Flag를 하나도 설정하지 않은 TCP 세그먼트를 전송하는 방식이다.

- RFC 동작을 따르는 대상의 Open 포트: 응답이 없을 수 있다.
- Closed 포트: RST 응답이 돌아올 수 있다.
- 필터링 여부와 대상 운영체제에 따라 결과가 달라진다.

## 6.2 실습

```bash
sudo nmap -sN -n -p- 192.168.2.181
```

## 6.3 Wireshark 분석

```javascript
ip.src == 192.168.2.50 && ip.dst == 192.168.2.181 && tcp.flags == 0
```

![실습 화면 12](/assets/images/posts/2026-12-22-nmap-scan-kali-windows7-wireshark/12.png)

![실습 화면 13](/assets/images/posts/2026-12-22-nmap-scan-kali-windows7-wireshark/13.png)

패킷 상세 정보에서 TCP Flags가 모두 0인지 확인한다.

# 7. TCP X-Mas 스캔 (-sX)

## 7.1 개념

TCP FIN, PSH, URG Flag를 동시에 설정해 전송하는 방식이다. 여러 Flag가 켜진 모습이 크리스마스 트리처럼 보인다는 의미에서 X-Mas 스캔이라고 부른다.

- FIN = 1
- PSH = 1
- URG = 1

## 7.2 실습

```bash
sudo nmap -sX -n -p- -T4 192.168.2.181
```

![실습 화면 14](/assets/images/posts/2026-12-22-nmap-scan-kali-windows7-wireshark/14.png)

## 7.3 Wireshark 분석

```javascript
ip.src == 192.168.2.50 && ip.dst == 192.168.2.181 && tcp.flags.fin == 1 && tcp.flags.push == 1 && tcp.flags.urg == 1
```

![실습 화면 15](/assets/images/posts/2026-12-22-nmap-scan-kali-windows7-wireshark/15.png)

패킷 상세 정보에서 FIN, PSH, URG 세 Flag가 설정되어 있는지 확인한다.

> 주의: FIN, NULL, X-Mas 스캔의 전형적인 Open/Closed 판정 규칙은 모든 운영체제에 동일하게 적용되지 않는다. Windows 7은 이 스캔 유형에서 RFC 기반 예상과 다른 RST 응답을 보낼 수 있으므로, 패킷을 직접 확인하고 운영체제 의존성을 기록한다.

# 8. UDP 스캔 (-sU)

## 8.1 개념

UDP 스캔은 TCP와 달리 연결 설정 과정이 없다. UDP 데이터그램을 대상 포트로 전송하고 응답 또는 ICMP 오류 메시지를 관찰한다.

### UDP 포트가 Open인 경우

```txt
Kali (192.168.2.50)                 Windows 7 (192.168.2.181)
       |                                         |
       | ------------ UDP --------------------> |
       | <------ UDP 서비스 응답 --------------- |
       |                                         |
```

서비스가 요청에 응답하면 Open 상태로 판단할 수 있다. 다만 애플리케이션이 응답하지 않는 경우도 있다.

### UDP 포트가 Closed인 경우

```txt
Kali (192.168.2.50)                 Windows 7 (192.168.2.181)
       |                                         |
       | ------------ UDP --------------------> |
       | <--- ICMP Destination Unreachable ----- |
       |      Type 3, Code 3 (Port Unreachable)  |
```

응답이 없으면 Nmap은 일반적으로 `open|filtered`로 표시할 수 있다. 방화벽이 차단했거나 서비스가 응답하지 않는 경우를 구분하기 어렵기 때문이다.

## 8.2 실습

먼저 Windows 7에서 UDP 수신 대기 포트를 확인한다.

```shell
netstat -ano -p udp
```

![실습 화면 16](/assets/images/posts/2026-12-22-nmap-scan-kali-windows7-wireshark/16.png)

UDP 137(NetBIOS Name Service)이 실제로 사용 중인지 확인한 뒤 스캔한다.

```bash
sudo nmap -sU -n -p 137 192.168.2.181
```

![실습 화면 17](/assets/images/posts/2026-12-22-nmap-scan-kali-windows7-wireshark/17.png)

닫힌 포트 예시

```bash
sudo nmap -sU -n -p 65001 192.168.2.181
```

![실습 화면 18](/assets/images/posts/2026-12-22-nmap-scan-kali-windows7-wireshark/18.png)

실제 UDP 포트 상태는 서비스와 방화벽 설정에 따라 달라진다. 137번 포트가 사용 중이지 않으면 확인된 다른 UDP 수신 포트로 변경한다.

## 8.3 Wireshark 분석

UDP 패킷:

```javascript
ip.addr == 192.168.2.50 && ip.addr == 192.168.2.181 && udp
```

![실습 화면 19](/assets/images/posts/2026-12-22-nmap-scan-kali-windows7-wireshark/19.png)

ICMP Destination Unreachable:

```javascript
ip.src == 192.168.2.181 && icmp.type == 3
```

![실습 화면 20](/assets/images/posts/2026-12-22-nmap-scan-kali-windows7-wireshark/20.png)

Port Unreachable만 확인:

```javascript
ip.src == 192.168.2.181 && icmp.type == 3 && icmp.code == 3
```

![실습 화면 21](/assets/images/posts/2026-12-22-nmap-scan-kali-windows7-wireshark/21.png)

ICMP 패킷의 내부에 포함된 원본 IP 헤더와 UDP 헤더를 펼쳐 원래 요청한 목적지 포트가 무엇인지 확인한다.

# 9. Ping / ARP 스캔 (-sn)

## 9.1 개념

동일한 이더넷 네트워크에서 ARP 요청과 응답을 이용해 대상 호스트가 활성 상태인지 확인한다.

Kali에서 대상 IP의 MAC 주소를 알아내기 위해 ARP Request를 브로드캐스트한다.

### 시스템이 활성 상태인 경우

```txt
Kali (192.168.2.50)                 Windows 7 (192.168.2.181)
       |                                         |
       | -------- ARP Request ----------------> |
       |      Who has 192.168.2.181?             |
       | <------- ARP Reply ------------------- |
       |      192.168.2.181 is at MAC ...        |
```

### 시스템이 응답하지 않는 경우

```txt
Kali (192.168.2.50)                 Windows 7 (192.168.2.181)
       |                                         |
       | -------- ARP Request ----------------> |
       |                                         |
       |       응답 없음 / 재시도                 |
```

ARP는 동일한 L2 브로드캐스트 도메인에서 사용하는 프로토콜이다. 라우터를 넘어 다른 네트워크의 호스트를 직접 ARP로 탐색할 수는 없다.

## 9.2 실습

같은 네트워크의 전체 대역 탐색:

```bash
sudo nmap -sn -PR 192.168.2.0/24
```

- `-sn`: 포트 스캔 없이 호스트 탐색만 수행
- `-PR`: ARP Ping 사용

![실습 화면 22](/assets/images/posts/2026-12-22-nmap-scan-kali-windows7-wireshark/22.png)

## 9.3 Wireshark 분석

ARP 요청:

```javascript
arp.opcode == 1 && arp.dst.proto_ipv4 == 192.168.2.181
```

![실습 화면 23](/assets/images/posts/2026-12-22-nmap-scan-kali-windows7-wireshark/23.png)

ARP 응답:

```javascript
arp.opcode == 2 && arp.src.proto_ipv4 == 192.168.2.181
```

![실습 화면 24](/assets/images/posts/2026-12-22-nmap-scan-kali-windows7-wireshark/24.png)

Ethernet II 헤더의 Destination이 브로드캐스트 주소인지, ARP Reply의 Sender MAC Address가 무엇인지 확인한다.

# 10. 스캔 결과 비교

| 스캔 종류 | Nmap 옵션 | 주요 관찰 패킷 | 일반적인 판정 단서 |
| --- | --- | --- | --- |
| TCP Connect | -sT | SYN, SYN/ACK, ACK, 종료 | 연결 성공 또는 RST |
| TCP SYN | -sS | SYN, SYN/ACK, RST | SYN/ACK이면 Open 단서 |
| TCP FIN | -sF | FIN, RST 또는 무응답 | 운영체제 의존 |
| TCP NULL | -sN | Flag 없는 TCP, RST 또는 무응답 | 운영체제 의존 |
| TCP X-Mas | -sX | FIN+PSH+URG, RST 또는 무응답 | 운영체제 의존 |
| UDP | -sU | UDP, ICMP 오류 | 서비스 응답 또는 Port Unreachable |
| ARP 탐색 | -sn -PR | ARP Request/Reply | ARP 응답으로 활성 호스트 확인 |

## 10.1 Nmap 결과 상태의 의미

- `open`: 대상 포트에서 서비스가 연결 또는 요청을 받아들이는 것으로 확인됨
- `closed`: 대상 시스템에 도달했지만 해당 포트에서 서비스가 대기하지 않는 것으로 확인됨
- `filtered`: 방화벽 등의 필터링으로 포트 상태를 판정하기 어려움
- `open|filtered`: 응답이 없어 Open과 Filtered를 구분할 수 없음
- `closed|filtered`: 특정 스캔 유형에서 Closed와 Filtered를 구분할 수 없음

# 11. 확인 문제

### **1. TCP Connect 스캔과 TCP SYN 스캔은 TCP 연결 과정에서 어떤 차이가 있는가?**

**정답:**

TCP Connect 스캔(`-sT`)은 TCP 3-Way Handshake를 모두 완료하여 실제 연결을 수립한다.

반면 TCP SYN 스캔(`-sS`)은 SYN 패킷을 전송하고 SYN/ACK 응답을 받으면 RST 패킷을 전송하여 연결을 완료하지 않는다.

- TCP Connect: SYN → SYN/ACK → ACK
- TCP SYN: SYN → SYN/ACK → RST

따라서 TCP Connect 스캔은 운영체제의 TCP 연결 기능을 사용하며, SYN 스캔은 연결이 완성되기 전에 탐지를 종료한다.

### **2. TCP SYN 스캔에서 SYN/ACK를 받은 뒤 RST를 전송하는 이유는 무엇인가?**

**정답:**

SYN/ACK 응답을 통해 대상 포트가 열려 있다는 사실을 확인했기 때문이다.

TCP 연결을 완전히 수립할 필요가 없으므로 마지막 ACK 대신 RST 패킷을 전송하여 연결 시도를 중단한다.

이를 통해 실제 TCP 연결을 완성하지 않고도 포트 상태를 확인할 수 있다.

### **3. FIN, NULL, X-Mas 스캔에서 응답이 없다는 사실만으로 Open이라고 단정할 수 없는 이유는 무엇인가?**

**정답:**

응답이 없는 원인이 포트가 열려 있기 때문인지, 방화벽이나 네트워크 장비가 패킷을 차단했기 때문인지 구분할 수 없기 때문이다.

- Open: 일반적으로 응답하지 않음
- Filtered: 방화벽 등에 의해 차단되어 응답하지 않을 수 있음
- Closed: 일반적으로 RST 응답

따라서 응답이 없으면 Nmap은 `open|filtered`로 판단하며, 추가적인 탐지를 통해 상태를 확인해야 한다.

### **4. Windows 7에서 FIN, NULL, X-Mas 스캔 결과가 일반적인 RFC 기반 예상과 다를 수 있는 이유는 무엇인가?**

**정답:**

RFC 793에서 정의한 TCP 동작과 실제 운영체제의 TCP/IP 스택 구현 및 방화벽 처리 방식에 차이가 있을 수 있기 때문이다.

FIN, NULL, X-Mas 스캔은 일반적으로 다음과 같은 RFC 기반 동작을 이용한다.

- Closed 포트: RST 응답
- Open 포트: 응답 없음

그러나 Windows 7의 TCP/IP 스택이나 Windows 방화벽, 보안 프로그램, 네트워크 필터링 장치가 비정상 플래그 패킷을 다르게 처리할 수 있다.

따라서 RFC 기반 예상 결과만으로 포트 상태를 확정해서는 안 된다.

### **5. UDP 스캔에서 ICMP Type 3, Code 3이 의미하는 것은 무엇인가?**

**정답:**

ICMP Type 3, Code 3은 **Destination Unreachable - Port Unreachable**을 의미한다.

UDP 패킷이 대상 시스템에 도착했지만 해당 목적지 UDP 포트에서 수신할 서비스가 없을 때 반환되는 오류 메시지다.

- ICMP Type 3: Destination Unreachable
- ICMP Code 3: Port Unreachable
- Nmap 결과: `closed`

즉, UDP 포트가 닫혀 있다는 것을 확인할 수 있는 응답이다.

### **6. UDP 스캔에서 응답이 없는 경우 Nmap이 open\|filtered로 판단할 수 있는 이유는 무엇인가?**

**정답:**

UDP는 TCP와 달리 연결 수립 과정이 없으며, 서비스에 따라 요청 패킷에 응답하지 않을 수도 있기 때문이다.

응답이 없는 경우 다음 두 가지 가능성을 구분하기 어렵다.

1. UDP 포트가 열려 있지만 서비스가 요청에 응답하지 않는 경우
2. 방화벽이나 네트워크 장비가 UDP 패킷을 차단한 경우

따라서 Nmap은 포트가 열려 있는지 필터링된 상태인지 확정할 수 없어 `open|filtered`로 표시한다.

### **7. ARP 스캔과 ICMP Ping 스캔은 어떤 차이가 있는가?**

**정답:**

ARP 스캔은 같은 로컬 네트워크에서 ARP Request를 전송하고 ARP Reply를 받아 호스트의 존재 여부를 확인한다.

ICMP Ping 스캔은 ICMP Echo Request를 전송하고 ICMP Echo Reply를 받아 호스트의 응답 여부를 확인한다.

# 12. 참고 자료

- Nmap 공식 사이트: [https://nmap.org](https://nmap.org)
- Nmap Reference Guide: [https://nmap.org/book/man.html](https://nmap.org/book/man.html)
- Nmap Port Scanning Techniques: [https://nmap.org/book/man-port-scanning-techniques.html](https://nmap.org/book/man-port-scanning-techniques.html)
- Wireshark Display Filter Reference: [https://www.wireshark.org/docs/dfref/](https://www.wireshark.org/docs/dfref/)

> 실습 결과는 실제 Windows 7의 서비스 및 방화벽 설정에 따라 달라질 수 있다. 교재에 제시된 패킷 흐름은 프로토콜의 일반적인 동작을 설명하기 위한 기준이며, 최종 보고서는 직접 캡처한 패킷을 근거로 작성한다.
