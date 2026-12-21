---
layout: post
title: "네트워크 포렌식 CTF - DNS 은닉 데이터 추출과 GPG 복호화"
date: 2026-12-21
permalink: /posts/network-forensics-ctf-file-extraction/
categories: ["cyber-security", "Network", "Forensics"]
tags: ["Network Forensics", "Wireshark", "DNS", "Base32", "GPG", "HxD", "CTF"]
notion_source: "https://app.notion.com/p/43daa16a5aa4819e9116dfb25e585e25"
---

이번 실습에서는 PCAP 파일의 DNS 질의와 응답에 분산되어 은닉된 데이터를 추출하고, Base32 디코딩과 HxD 구간 분리를 거쳐 GPG 암호화 파일 및 키를 복원한다. 복원한 키를 GPG에 등록한 뒤 암호화된 DOCX 파일을 복호화하는 과정을 정리한다.

> 현재 Notion 원본 페이지에서 확인되는 DNS 실습 내용을 기준으로 작성했다. USB HID 및 FTP 실습은 원본 페이지에서 확인되지 않아 포함하지 않았다.

## 1. 실습 개요

| 구분 | 내용 |
| --- | --- |
| 분석 대상 | `dns.pcap` |
| 분석 도구 | Wireshark, tshark, SIFT3, HxD, GPG |
| 데이터 은닉 위치 | DNS Query(`dns.qry.name`), DNS CNAME(`dns.cname`) |
| 인코딩 | Base32 |
| 복원 대상 | `secret.docx.gpg`, `public.key`, `private.key` |
| 최종 산출물 | 복호화된 `secret.docx` |

## 2. DNS 패킷에서 은닉 데이터 확인

### 2.1 PCAP 파일 열기

`dns.pcap`을 Wireshark로 열어 DNS 트래픽을 확인한다. 원본 실습에서는 61번 패킷 부근부터 패킷 크기가 증가하는 현상이 관찰되었다. DNS Query와 DNS CNAME 필드에 일반적인 도메인 질의와 다른 문자열이 포함되어 있는지 살펴본다.

![Wireshark DNS 패킷](/assets/images/posts/network-forensics-ctf-file-extraction/01.png)

### 2.2 tshark로 DNS 필드 추출

SIFT3 환경에서 tshark를 이용해 DNS Query와 CNAME 값을 추출하고, 중복 항목을 제거해 `dns.txt`에 저장한다.

```bash
cd "Desktop/network forensic-1"

tshark -r dns.pcap -Tfields -e dns.qry.name \
  | awk '!a[$0]++' > dns.txt

tshark -r dns.pcap -Tfields -e dns.cname \
  | awk '!a[$0]++' >> dns.txt
```

![tshark DNS Query 및 CNAME 추출](/assets/images/posts/network-forensics-ctf-file-extraction/02.png)

추출된 문자열은 알파벳 A~Z와 숫자 2~7을 주로 사용한다. 이는 Base32 인코딩 문자열의 특징과 일치한다. DNS 필드에 분산된 값을 순서에 맞게 연결해 원래 데이터를 복원해야 한다.

![Base32 문자열 확인](/assets/images/posts/network-forensics-ctf-file-extraction/03.png)

### 2.3 Base32 디코딩

추출한 Base32 문자열을 디코딩해 원본 데이터 형태를 확인한다. 디코딩 결과에는 파일 경계를 표시하는 `START_OF_FILE`, `END_OF_FILE` 문자열과 GPG 관련 데이터가 포함되어 있다.

![Base32 디코딩 결과](/assets/images/posts/network-forensics-ctf-file-extraction/04.png)

텍스트 편집기에서 디코딩 결과를 살펴보면 파일 경계 식별자와 GPG 데이터가 나타나는 것을 확인할 수 있다.

![디코딩 데이터의 파일 경계](/assets/images/posts/network-forensics-ctf-file-extraction/05.png)

![은닉 데이터 확인](/assets/images/posts/network-forensics-ctf-file-extraction/06.png)

## 3. HxD로 GPG 암호화 파일 구간 추출

디코딩된 데이터에서 `START_OF_FILE`과 `END_OF_FILE` 사이의 실제 파일 데이터를 분리한다.

1. `dns_decoded.txt`를 HxD로 연다.
2. `Ctrl+F`를 눌러 검색 형식을 Text-string, 문자 집합을 ASCII로 설정한다.
3. `START_OF_FILE`을 검색해 시작 위치를 확인한다.
4. `END_OF_FILE`을 검색해 종료 위치를 확인한다.
5. 시작 식별자 다음의 바이너리 데이터부터 종료 식별자 직전까지 선택한다.
6. 선택한 데이터를 새 파일로 복사해 `secret.docx.gpg`로 저장한다.

![HxD에서 GPG 데이터 구간 확인](/assets/images/posts/network-forensics-ctf-file-extraction/07.png)

![HxD 데이터 구간 선택](/assets/images/posts/network-forensics-ctf-file-extraction/08.png)

## 4. 공개키와 비밀키 추출

같은 `dns_decoded.txt` 파일에서 HxD를 이용해 ASCII-armored 형식의 공개키와 비밀키를 각각 추출한다. 아래 주소는 원본 실습 자료에 기재된 오프셋이다. 파일의 내용이나 줄바꿈에 따라 실제 위치가 달라질 수 있으므로, 주소로 이동한 뒤 반드시 경계 문자열을 확인한다.

### 4.1 공개키 추출

- 시작 오프셋: `00001DC0` — `-----BEGIN` 문자열 시작
- 종료 오프셋: `00002490` 부근 — `BLOCK----` 문자열 끝
- 선택한 영역을 복사해 새 HxD 창에 붙여넣고 `public.key`로 저장한다.

![HxD 공개키 영역](/assets/images/posts/network-forensics-ctf-file-extraction/09.png)

### 4.2 비밀키 추출

- 시작 오프셋: `00002490` 부근 — 다음 `-----BEGIN` 문자열 시작
- 종료 오프셋: `00003210` 부근 — `EOF` 경계
- 해당 영역을 별도 파일 `private.key`로 저장한다.

![HxD 비밀키 영역](/assets/images/posts/network-forensics-ctf-file-extraction/10.png)

> HxD의 `Ctrl+G`는 오프셋으로 커서를 이동하는 기능이며, 범위를 자동으로 선택하지 않는다. 실제 시작·종료 문자열을 확인한 후 선택해야 한다. 공개키의 끝과 비밀키의 시작이 같은 오프셋으로 기재되어 있으므로, 경계 문자열이 중복되거나 누락되지 않도록 확인한다.

## 5. GPG 키 등록

추출한 `public.key`, `private.key`, `secret.docx.gpg`를 분석 환경으로 옮긴다. 공개키와 비밀키를 GPG 키 저장소에 등록한다.

```bash
gpg --import public.key
gpg --import private.key
```

![공개키 가져오기](/assets/images/posts/network-forensics-ctf-file-extraction/11.png)

![비밀키 가져오기](/assets/images/posts/network-forensics-ctf-file-extraction/12.png)

키 등록 로그에서 다음 UID 및 키 식별자를 확인했다.

| 항목 | 값 |
| --- | --- |
| UID | `operator from hell <team@kitctf.de>` |
| Primary key ID | `D0D8161F` |
| Subkey ID | `BF30A26A` |

![GPG 공개키 목록](/assets/images/posts/network-forensics-ctf-file-extraction/13.png)

![GPG 비밀키 목록](/assets/images/posts/network-forensics-ctf-file-extraction/14.png)

등록된 키는 다음 명령으로 확인할 수 있다.

```bash
gpg --list-keys
gpg --list-secret-keys
```

## 6. GPG 암호화 파일 복호화

가져온 비밀키를 사용해 `secret.docx.gpg`를 복호화한다.

```bash
gpg --decrypt secret.docx.gpg > secret.docx
```

![GPG 복호화 명령](/assets/images/posts/network-forensics-ctf-file-extraction/15.png)

복호화 후 파일 형식과 생성 여부를 확인한다.

```bash
file secret.docx
ls -lh secret.docx.gpg secret.docx
```

DOCX 문서는 LibreOffice Writer로 열어 내용을 확인할 수 있다.

```bash
libreoffice --writer secret.docx
```

![복호화된 DOCX 확인](/assets/images/posts/network-forensics-ctf-file-extraction/16.png)

![복호화 결과 화면](/assets/images/posts/network-forensics-ctf-file-extraction/17.png)

## 7. 최종 결과

원본 실습 자료에 기록된 최종 Flag는 다음과 같다.

```text
33C3_g00d_d1s3ct1on_sk1llz_h0mie
```

![실습 최종 결과](/assets/images/posts/network-forensics-ctf-file-extraction/18.png)

이 값은 33C3 CTF 2016의 Exfil 문제 공개 풀이에서 확인한 값으로 기록했다. 다만 실제 `secret.docx` 파일 자체를 이 게시물 작성 과정에서 다시 열어 본문을 독립적으로 검증한 것은 아니므로, 실습 결과 보고 시에는 직접 복호화한 문서의 내용과 대조하는 것이 바람직하다.

## 8. 분석 정리

- DNS Query와 CNAME 필드는 일반적인 DNS 요청·응답 외에도 데이터를 은닉해 전달하는 통로로 악용될 수 있다.
- DNS 필드에서 추출한 문자열이 Base32 형태인지 확인하고, 원래 데이터 순서를 보존해 디코딩해야 한다.
- 디코딩 결과에서 파일 경계 식별자를 기준으로 바이너리 데이터를 분리할 수 있다.
- HxD에서 오프셋 이동과 실제 범위 선택은 별개의 작업이다. 오프셋은 파일별로 확인하고 경계 문자열을 기준으로 추출해야 한다.
- GPG 공개키와 비밀키를 등록한 뒤 암호화 파일을 복호화하고, `file` 명령으로 결과 파일 형식을 검증한다.

## 참고 자료

- [원본 Notion 실습 자료](https://app.notion.com/p/43daa16a5aa4819e9116dfb25e585e25)
- [Jekyll 공식 문서 - Posts](https://jekyllrb.com/docs/posts/)
- [CTFtime](https://ctftime.org/)
