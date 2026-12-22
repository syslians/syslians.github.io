---
layout: post
title: "데프콘 문제 풀이 — ROUND 1~5: IRC 채팅 및 네트워크 포렌식"
date: 2026-12-22 00:00:00 +0900
categories: ["CTF", "Network"]
tags: ["CTF", "IRC", "Wireshark", "TCP Stream", "URL Decoding", "Network Forensics"]
permalink: /posts/2026-12-22-defcon-round1-5-irc-network-forensics/
notion_source: "https://app.notion.com/p/03_-ROUND-1-2-3-4-5-IRC-43daa16a5aa48130a975c7d954672ce6"
---

## 실습 개요

이번 문제는 PCAP 파일에 기록된 IRC(Internet Relay Chat) 통신을 분석하고, 채팅 메시지에 포함된 URL 인코딩 문자열을 디코딩해 만남이 예정된 요일을 찾는 네트워크 포렌식 실습이다.

| 항목 | 내용 |
| --- | --- |
| 문제 | 만남이 예정된 요일은 무엇입니까? |
| Hint | `i like chat` |
| 입력 파일 | `round1.pcap` |
| 분석 도구 | Wireshark, URL Decoder |
| 핵심 기술 | IRC 분석, TCP Stream 추적, URL 디코딩 |

> 분석 결과: TCP Stream에서 확인한 IRC 메시지의 HTML 숫자 문자 참조를 디코딩하면 만남을 제안한 요일은 Wednesday이며, 시간은 2pm이다.

---

## 1. 문제 접근 및 분석 방향

Hint인 `i like chat`은 네트워크 채팅에 사용되는 IRC 프로토콜을 살펴보라는 단서로 볼 수 있다.

분석 흐름은 다음과 같다.

```txt
round1.pcap
    ↓
Wireshark로 패킷 열기
    ↓
IRC 프로토콜 확인
    ↓
Display Filter: irc
    ↓
Follow TCP Stream
    ↓
채팅 메시지 추출
    ↓
URL 인코딩 문자열 디코딩
    ↓
대화 내용에서 약속한 요일 확인
```

## 2. Wireshark에서 IRC 패킷 확인

> 원본 첨부 파일: **01_와이어샤크_필터_예제-1.pcap** — [Notion 원본 페이지에서 확인](https://app.notion.com/p/03_-ROUND-1-2-3-4-5-IRC-43daa16a5aa48130a975c7d954672ce6)

### 2-1. PCAP 파일 열기

Wireshark를 실행하고 `round1.pcap` 파일을 연다.

패킷 목록에서 7번 패킷을 확인하면 IRC 프로토콜이 표시되는 것을 확인할 수 있다.

### 2-2. IRC 패킷 필터링

상단 Display Filter에 다음 필터를 입력한다.

```javascript
irc
```

![실습 화면 01](/assets/images/posts/2026-12-22-defcon-round1-5-irc-network-forensics/01.png)

## 3. TCP Stream으로 채팅 내용 재구성

IRC 패킷 중 하나를 선택하고 마우스 오른쪽 버튼을 클릭한다.

1. `Follow` 메뉴를 선택한다.
2. `TCP Stream`을 클릭한다.
3. 양방향으로 송수신된 TCP 데이터를 확인한다.
4. 대화 내용과 인코딩된 문자열이 포함된 부분을 찾아 복사한다.

![실습 화면 02](/assets/images/posts/2026-12-22-defcon-round1-5-irc-network-forensics/02.png)

TCP Stream은 하나의 TCP 연결에서 오간 데이터를 순서에 맞게 재구성해 보여준다. 개별 패킷을 따로 확인하는 것보다 여러 패킷에 나뉘어 전송된 채팅 메시지를 파악하기 쉽다.

| 사용자 | 원문 | 해석 |
| --- | --- | --- |
| Greg | Hi Greg :) | 안녕, Greg :) |
| D34thM3rch4nt | Hi Betty | 안녕, Betty |
| D34thM3rch4nt | what day do you want to meet up? | 무슨 요일에 만날까? |
| Betty | How does Wednesday sound? | 수요일은 어때? |
| D34thM3rch4nt | Great :) what time? | 좋아 :) 몇 시에? |
| Betty | ah 2pm | 아, 오후 2시 |
| D34thM3rch4nt | Ok, I can't wait! | 좋아, 정말 기대돼! |

정답: 수요일

### IRC 메시지에서 확인할 항목

IRC에서는 다음과 같은 명령어가 사용된다.

| 명령어 | 의미 |
| --- | --- |
| `NICK` | 닉네임 설정 |
| `USER` | 사용자 정보 등록 |
| `JOIN` | 채널 참여 |
| `PRIVMSG` | 사용자 또는 채널에 메시지 전송 |
| `PART` | 채널 나가기 |
| `QUIT` | 연결 종료 |

특히 `PRIVMSG`는 실제 대화 내용이 포함될 수 있으므로 우선적으로 살펴본다.

### URL 인코딩 예시

| 인코딩 문자열 | 디코딩 결과 |
| --- | --- |
| `%20` | 공백 |
| `%3A` | `: ` |
| `%3F` | `?` |
| `%2F` | `/` |
| `%26` | `&` |

예를 들어 다음 문자열은,

```txt
We%20will%20meet%20on%20Friday
```

디코딩하면 다음과 같이 바뀐다.

```txt
We will meet on Friday
```

## 5. IRC 프로토콜 이해

IRC(Internet Relay Chat)는 인터넷을 통해 실시간 채팅을 할 수 있도록 설계된 응용 계층 프로토콜이며 오래되었다고 한다.

일반적으로 IRC 클라이언트는 IRC 서버에 연결한 뒤 닉네임을 설정하고 채널에 참여하거나 다른 사용자에게 메시지를 전송한다.

이번 문제에서는 패킷의 목적지나 포트만 확인하는 데 그치지 않고, TCP 연결 안에 포함된 애플리케이션 계층의 메시지를 재구성해 대화의 맥락을 확인하는 것이 중요하다.

## 6. 최종 결과

- 확인 대상: TCP Stream에서 추출한 IRC 채팅 메시지
- 확인 방법: URL 인코딩 문자열 디코딩
- 최종 정답: **Wednesday (수요일)**
- 약속 시간: **2:00 PM (오후 2시)**

대화에서 한 사용자가 수요일에 만나는 것이 어떠냐고 제안했고, 상대방은 좋다고 답한 뒤 시간을 물었다. 이어 오후 2시라는 답변과 기다리겠다는 응답이 확인된다.

---

## Round2

- 사용 도구 : Wireshark, NetworkMiner, TrueCrypt
- 문제 : 어떤 도시에서 만납니까?
- hint : Message + File Carving + .tc
- Wireshark에서 'irc' 검색, 'betty', 'greg' 문자열 검색

1. 'round2.pcap' 파일을 Wireshark로 오픈한다.

- Filter: irc
- irc 패켓 선택 -> 마우스 우클릭 -> 'Follow TCP Stream' 클릭 -> DCC SEND 내용 확인
  
  DCC SEND : 전송 프로토콜
r3nd3zv0us : 파일 이름
2887582002 : IP 주소
1024 : 포트 번호
819200 : 파일 크기
  

  ![실습 화면 03](/assets/images/posts/2026-12-22-defcon-round1-5-irc-network-forensics/03.png)
- Filter: tcp.port == 1024
- 6794 패켓 선택 -> 마우스 우클릭 -> 'Follow TCP Stream' 클릭 ->
-> Entire conversation -> '172.29.1.50:1024 -> 172.29.1.55:1024 (819200 bytes)' 선택 -> Save As -> '[round2.tc](http://round2.tc/)' 이름으로 저장

\[참고\] Truecrypt 파일 확인 방법

- [http://www.cyber-forensics.ch/how-to-find-truecrypt-containers](http://www.cyber-forensics.ch/how-to-find-truecrypt-containers)
- 확인 방법 : Truecrypt 파일은 시그니처가 없으며, HxD로 512바이트 배수로 되어있는지 확인
- HxD -> Extra -> Open disk image -> '[round2.tc](http://round2.tc/)' 선택 -> 512 (Hard disks/Floppy disks) 선택 -> 512byte 단위 섹터 확인

![실습 화면 04](/assets/images/posts/2026-12-22-defcon-round1-5-irc-network-forensics/04.png)

- 또는 파일의 크기인 '819,200'를 512로 나누기하여 나머지가 없는지 확인한다.

![실습 화면 05](/assets/images/posts/2026-12-22-defcon-round1-5-irc-network-forensics/05.png)

![실습 화면 06](/assets/images/posts/2026-12-22-defcon-round1-5-irc-network-forensics/06.png)

1. '[round2.tc](http://round2.tc/)' 파일을 TrueCrypt로 오픈한다.

- TrueCrypt를 설치하고 실행한다.
- K: 볼륨 선택 -> 'Select File' 버튼 클릭 -> '[round2.tc](http://round2.tc/)' 지정

![실습 화면 07](/assets/images/posts/2026-12-22-defcon-round1-5-irc-network-forensics/07.png)

 -> 'Mount' 버튼 클릭
-> Password : ???

2. 'round2.pcap' 파일을 NetworkMiner로 오픈한다.

- Messages -> 첫번째 메세지 클릭 -> 메세지 내용 및 'S3cr3tVV34p0n' 패스워드 확인

![실습 화면 08](/assets/images/posts/2026-12-22-defcon-round1-5-irc-network-forensics/08.png)

Hi Greg,

```txt
I am so sorry I no-showed.  I wanted to make sure you didn't bring any friends :)  We can try and meet up again though!  Here is the password for where you should meet me: S3cr3tVV34p0n
```

Can't wait for you to get here!
Betty

- 두번째 메세지 확인

Hi Betty,
I've got the password, I'll be there
Greg

- 세번째 메세지 확인 -> DCC SEND r3nd3zv0us 2887582002 1024 819200

1. TrueCrypt에서 패스워드를 입력한다.

- Password : S3cr3tVV34p0n -> 'OK' 버튼 클릭 -> 해당 드라이브 더블 클릭 -> 내용 확인
- 확인이 완료되었다면, 'Dismount'를 실시한다.

![실습 화면 09](/assets/images/posts/2026-12-22-defcon-round1-5-irc-network-forensics/09.png)

3. ROUND3

- 사용 도구 : Wireshark, HxD
- 문제 : 그레고리가 베티를 만나지 않는다면 무엇 때문에 죽을까요?
- hint : NO TLS + File Carving

1. 'round3.pcap' 파일을 Wireshark로 오픈한다.

- File -> Export Objects -> HTTP -> Content Type : mms-message 관련 패켓 390번 클릭 -> 'Cancel' 버튼 클릭
- Filter : mp4

![실습 화면 10](/assets/images/posts/2026-12-22-defcon-round1-5-irc-network-forensics/10.png)

390	132.012	10.92.182.35	66.209.11.32	MP4	838

1. 390번 패켓의 Protocol이 MP4인것을 확인할 수 있며, 이를 추출하도록 한다.

![실습 화면 11](/assets/images/posts/2026-12-22-defcon-round1-5-irc-network-forensics/11.png)

- 마우스 우클릭 -> Follow TCP Stream -> Entire conversation -> '10.92.182.35:44161 -> 66.209.11.32:80 (140462 bytes)' 선택 -> Save As -> 'round3.mp4' 이름으로 저장 -> Wireshark 종료

1. 'round3.mp4' 파일을 HxD로 오픈한다.

- MP4 시그니처(00 00 00 18 66 74 79 70)를 제외한 나머지 앞부분 HTTP 관련 내용을 삭제하고 저장한다.

![실습 화면 12](/assets/images/posts/2026-12-22-defcon-round1-5-irc-network-forensics/12.png)

![실습 화면 13](/assets/images/posts/2026-12-22-defcon-round1-5-irc-network-forensics/13.png)

1. 'round3.mp4' 파일을 실행하여 동영상 내용을 확인한다.

\[참고\] MMS(Multimedia Messaging Service)

- 글자 위주의 단문 메세지 서비스(SMS)에서 발전하여, 사진, 동영상, 사운드 등의 멀티미디어 메세지를 생성하여 보내는 서비스

```txt
	시그니처						푸터
```

\[참고\] bmp 구조

구글 검색 -> 영문 wikipedia -> bmp format 검색 -> Example 1 or 2 참고

\[Example 1\]
[https://en.wikipedia.org/wiki/BMP\_file\_format#:\~:text=bits/pixel encoding-,Example 1,-\[edit\]](https://en.wikipedia.org/wiki/BMP_file_format#:~:text=bits/pixel%20encoding-,Example%201,-%5Bedit%5D)

\[Example 2\]
[https://en.wikipedia.org/wiki/BMP\_file\_format#:\~:text=bits/pixel encoding-,Example 2,-\[edit\]](https://en.wikipedia.org/wiki/BMP_file_format#:~:text=bits/pixel%20encoding-,Example%202,-%5Bedit%5D)
