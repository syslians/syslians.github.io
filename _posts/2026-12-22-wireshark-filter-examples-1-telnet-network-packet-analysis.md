---
layout: post
title: "01_와이어샤크 필터 예제-1 — Telnet 및 네트워크 패킷 분석"
date: 2026-12-22 00:00:00 +0900
categories:
  - network
  - wireshark
  - packet-analysis
tags:
  - telnet
  - tls
  - ftp
  - packet-capture
slug: 2026-12-22-wireshark-filter-examples-1-telnet-network-packet-analysis
permalink: /posts/2026-12-22-wireshark-filter-examples-1-telnet-network-packet-analysis/
---

이번 실습에서는 Wireshark를 이용해 PCAP 파일에 기록된 네트워크 통신을 확인하고, 프로토콜별 Display Filter와 Follow TCP Stream 기능으로 통신 내용을 분석한다.

- 분석 파일: `01_와이어샤크 필터 예제-1.pcap`
- 분석 도구: Wireshark
- 주요 관찰 대상: Ethernet, ARP, IPv4/IPv6, TCP, UDP, ICMP, HTTP, HTTPS/TLS, Telnet
- 핵심 실습: Telnet 세션의 TCP 연결 수립, 인증 과정, 원격 명령 실행 및 응답 확인

> **분석 범위 주의:** 이 PCAP에서 확인된 통신 주소는 `172.16.5.254`와 `172.16.5.252`이다. 별도로 제시된 패킷 분석 과제의 `192.168.20.x` 주소와는 다르므로 서로 다른 캡처 자료로 구분한다.

## 1. PCAP 기본 정보

| 항목 | 확인 결과 |
| --- | --- |
| 전체 패킷 | 2,670 |
| 링크 계층 | Ethernet |
| IPv4 패킷 | 1,556 |
| ARP 패킷 | 552 |
| IPv6 프레임 | 471 |
| TCP 패킷 | 613 |
| UDP 패킷 | 927 |
| ICMP 패킷 | 16 |

위 수치는 캡처 파일에서 확인한 프로토콜별 패킷 수다. 프로토콜별 개수는 계층 간 중복 집계 여부와 표시 필터 기준에 따라 전체 패킷 수와 단순 합산이 일치하지 않을 수 있다.

## 2. 주요 통신 시스템

| 출발지 | 목적지 | 관찰 내용 |
| --- | --- | --- |
| 172.16.5.254 | 172.16.5.252 | Telnet |
| 172.16.5.254 | 121.78.58.15 | TCP 30060 |
| 172.16.5.254 | 외부 웹 서버 | HTTP 통신 |
| 172.16.5.254 | 외부 서버 | HTTPS 통신 |

Telnet 세션에서 확인한 연결 정보는 다음과 같다.

- 클라이언트: `172.16.5.254:2005`
- 서버: `172.16.5.252:23`
- 서비스: Telnet

## 3. Wireshark Display Filter

아래 필터를 사용하면 프로토콜 또는 주소 기준으로 패킷을 좁혀 볼 수 있다.

| 분석 대상 | Display Filter |
| --- | --- |
| 클라이언트 출발 패킷 | `ip.src == 172.16.5.254` |
| Telnet 서버 목적 패킷 | `ip.dst == 172.16.5.252` |
| Telnet 프로토콜 | `telnet` |
| TCP 23번 포트 | `tcp.port == 23` |
| HTTP | `http` |
| TLS | `tls` |
| DNS | `dns` |
| ARP | `arp` |
| IPv6 | `ipv6` |
| SYN 플래그 설정 | `tcp.flags.syn == 1` |
| 최초 SYN 패킷 | `tcp.flags.syn == 1 && tcp.flags.ack == 0` |

## 4. Telnet 세션 분석

### 4.1 TCP 연결 확인

Telnet은 TCP 23번 포트를 사용하는 원격 터미널 프로토콜이다. 클라이언트는 임시 포트인 2005번을 사용해 서버의 23번 포트로 연결했다.

TCP 연결 수립은 다음 3-Way Handshake 순서로 확인한다.

1. 클라이언트에서 서버로 SYN 전송
2. 서버에서 클라이언트로 SYN + ACK 응답
3. 클라이언트에서 서버로 ACK 전송

Wireshark 필터:

```javascript
ip.addr == 172.16.5.254 && ip.addr == 172.16.5.252 && tcp.port == 23
```

![Notion 실습 캡처 01](/assets/images/posts/2026-12-22-wireshark-filter-examples-1-telnet-network-packet-analysis/01-c1b58f3c.png)

최초 SYN만 확인하려면 다음 필터를 사용한다.

```javascript
ip.src == 172.16.5.254 && ip.dst == 172.16.5.252 && tcp.flags.syn == 1 && tcp.flags.ack == 0
```

![Notion 실습 캡처 02](/assets/images/posts/2026-12-22-wireshark-filter-examples-1-telnet-network-packet-analysis/02-52c17cb3.png)

### 4.2 서버 접속 안내 메시지

Telnet 서버는 다음 접속 안내 문구를 전송했다.

```txt
### Welcome to Soldesk IT Academy Cisco Traning ###

- IPT_RAS(252) : 172.16.5.252
- Administrator : Kim Jung Woo
- E-Mail : kim10322@soldesk.com
- Cafe : cafe.naver.com/itwillcis
```

![Notion 실습 캡처 03](/assets/images/posts/2026-12-22-wireshark-filter-examples-1-telnet-network-packet-analysis/03-9efe34c7.png)

### 4.3 로그인 시도

패킷 페이로드에서 다음 두 차례의 인증 시도가 확인됐다.

| 시도 | ID | Password | 결과 |
| --- | --- | --- | --- |
| 1차 | admin | cisco | Login invalid |
| 2차 | stu | stu | 로그인 성공 |

![Notion 실습 캡처 04](/assets/images/posts/2026-12-22-wireshark-filter-examples-1-telnet-network-packet-analysis/04-1ba3d668.png)

두 번째 인증 이후 서버에서 `IPT_RAS(252)#` 프롬프트가 나타났다.

### 4.4 실행 명령과 응답

확인된 명령은 다음과 같다.

```txt
show ip route
exit
```

`show ip route` 명령의 응답에서 다음 라우팅 정보가 관찰됐다. 이를 통해 cisco router에 telnte으로 접속했다는것을 확인할 수 있다.

```txt
C       13.13.13.13 is directly connected, Loopback0
S*   0.0.0.0/0 [1/0] via 172.16.0.1
```

![Notion 실습 캡처 05](/assets/images/posts/2026-12-22-wireshark-filter-examples-1-telnet-network-packet-analysis/05-cc17a4b9.png)

해석:

- `C`: Connected Route
- `S*`: Static Default Route
- 기본 경로: `0.0.0.0/0`
- 다음 홉: `172.16.0.1`
- Loopback0 주소: `13.13.13.13`

Telnet은 통신 내용을 암호화하지 않는다. 따라서 이 캡처처럼 패킷을 확보하면 인증정보와 원격 명령이 평문으로 노출될 수 있다.

### 실습 2

Naver에서 검색한 문자열은 무엇인가?

![Notion 실습 캡처 06](/assets/images/posts/2026-12-22-wireshark-filter-examples-1-telnet-network-packet-analysis/06-dd4cd20b.png)

## 6. 실습 결과 요약

- `172.16.5.254:2005`에서 `172.16.5.252:23`으로 Telnet 연결이 확인됐다.
- 첫 번째 인증(`admin / cisco`)은 실패했다.
- 두 번째 인증(`stu / stu`)은 성공했다.
- 로그인 후 `show ip route` 명령을 실행했다.
- 라우팅 응답에서 Loopback0와 기본 경로 정보를 확인했다.
- `exit` 명령으로 세션을 종료하는 흐름을 확인했다.

## 7. 추가 확인이 필요한 항목

이 문서는 현재 확인된 PCAP 분석 내용만 정리했다. 다음 항목은 별도의 패킷 번호·필드 근거를 확인한 뒤 보완한다.

- TCP 3-Way Handshake 각 패킷의 실제 패킷 번호, Sequence Number, Acknowledgment Number
- HTTP 요청의 URL 및 Host 헤더와 실제 요청 내용
- TLS 버전, Cipher Suite, 인증서 및 Handshake 메시지의 패킷별 세부 정보
- 각 프로토콜별 패킷을 별도 PCAP으로 추출한 결과

---

## 8. `172.16.5.254 `와`65.54.225.254` SSL/TLS Handshake 분석

- 사용자 시스템: `172.16.5.254`
- 서버: `65.54.225.254`
- 목적: SSL/TLS Handshake 및 암호화된 데이터 확인

![Notion 실습 캡처 07](/assets/images/posts/2026-12-22-wireshark-filter-examples-1-telnet-network-packet-analysis/07-56559a3c.png)

![Notion 실습 캡처 08](/assets/images/posts/2026-12-22-wireshark-filter-examples-1-telnet-network-packet-analysis/08-6882f9bb.png)

1. Client Hello: 클라이언트가 지원하는 TLS 버전과 암호화 방식 전달
2. Server Hello: 서버가 사용할 TLS 버전과 암호화 방식 선택
3. Certificate: 서버 인증서 전달
4. Key Exchange: 암호화 통신에 사용할 키를 합의
5. Application Data: 암호화된 실제 데이터 전송

1. (Client → Server) Client Hello: 클라이언트가 지원하는 TLS 버전과 암호화 방식 전달

Cipher Suites 필드에 지원 가능한 알고리즘 목록 필드 11개를 전달한다.

![Notion 실습 캡처 09](/assets/images/posts/2026-12-22-wireshark-filter-examples-1-telnet-network-packet-analysis/09-3ac33da7.png)

![Notion 실습 캡처 10](/assets/images/posts/2026-12-22-wireshark-filter-examples-1-telnet-network-packet-analysis/10-ce3c2096.png)

2. (Server → Client) Server Hello: 서버가 사용할 TLS 버전과 암호화 방식 선택

서버에서는 클라이언트에서 전달한 암호화 알고리즘 및 TLS 버젼을 건네받고 선택한 후 클라이언트에 다시 전달한다.

![Notion 실습 캡처 11](/assets/images/posts/2026-12-22-wireshark-filter-examples-1-telnet-network-packet-analysis/11-4fbe66a9.png)

3. (Client → Server) Client Key Exchange, Change Cipher Spec, Encrypted Hanshake Message(클라이언트 인증서 전달 및 키 교환  정보 전달, 협상된 암호 설정 적용

client key exchange  구간에서 패킷에서 secure socket layer를 보면 3개의 tlsv1 record가 저장되어 있다. 암호화 통신에 사용할 키를 합의하는 단계이다.

![Notion 실습 캡처 12](/assets/images/posts/2026-12-22-wireshark-filter-examples-1-telnet-network-packet-analysis/12-b74cf388.png)

4. (Server → Client) Key Exchange: 협상된 암호 설정 적용

이 값은 과제에 제시된 협상 알고리즘이다. 실제 캡처에서 선택된 값인지 여부는 Server Hello의 Cipher Suite 필드에서 확인해야 한다.

![Notion 실습 캡처 13](/assets/images/posts/2026-12-22-wireshark-filter-examples-1-telnet-network-packet-analysis/13-f0373098.png)

5. (Client → Server) Application Data 암호화 후 전송

![Notion 실습 캡처 14](/assets/images/posts/2026-12-22-wireshark-filter-examples-1-telnet-network-packet-analysis/14-64c0cd45.png)

### 1.6 FTP 로그인 및 파일 전송 분석

- 사용자 시스템: `192.168.1.254`
- 서버: `192.168.1.201`
- 확인 대상: FTP ID/PW, 업로드·다운로드 파일명, 전송 내용

![Notion 실습 캡처 15](/assets/images/posts/2026-12-22-wireshark-filter-examples-1-telnet-network-packet-analysis/15-d2f96bb9.png)

```c++
Client                         FTP Server
  |                                |
  |-------- TCP 연결 요청 -------->|
  |<------- TCP 연결 수립 ---------|
  |                                |
  |<------- 220 Service ready ----|
  |                                |
  |-------- USER anonymous ------>|
  |<------- 331 Password required -|
  |                                |
  |-------- PASS password ------->|
  |<------- 230 Login successful --|
  |                                |
  |-------- SYST ---------------->|
  |<------- 215 UNIX Type: L8 -----|
```

분석 절차

1. (Client → Server) FTP 요청
2. (Server → Client) Response Code: Service for new user: 서버가 클라이언트의 접속을 받아들일 준비가 완료 메시지 응답

![Notion 실습 캡처 16](/assets/images/posts/2026-12-22-wireshark-filter-examples-1-telnet-network-packet-analysis/16-6de1b72c.png)

3. (Client → Server) USER anonymous (익명 계정으로 로그인)

![Notion 실습 캡처 17](/assets/images/posts/2026-12-22-wireshark-filter-examples-1-telnet-network-packet-analysis/17-6c1ee0f3.png)

4. (Server → Client) 331 Please Specify the password(패스워드 요청)

![Notion 실습 캡처 18](/assets/images/posts/2026-12-22-wireshark-filter-examples-1-telnet-network-packet-analysis/18-adbc04d4.png)

5. (Client → Server) Password 전송

![Notion 실습 캡처 19](/assets/images/posts/2026-12-22-wireshark-filter-examples-1-telnet-network-packet-analysis/19-e59a9301.png)

6. (Server → Client) Login Successfule(인증 후 인가)

![Notion 실습 캡처 20](/assets/images/posts/2026-12-22-wireshark-filter-examples-1-telnet-network-packet-analysis/20-802ecd7a.png)

---

원본: [Notion 페이지](https://app.notion.com/p/43eaa16a5aa481c9a9f3f230b75ed394)
