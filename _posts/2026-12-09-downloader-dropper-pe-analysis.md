---
layout: post
title: "Downloader & Dropper 악성코드 분석 보고서 — Windows XP·7 기반 PE 및 행위 분석 (2026-12-09)"
date: 2026-12-09
categories: ["cyber-security", "OS", "Network"]
notion_source: "https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923"
---

# 0. 분석 결과 요약 (Executive Summary)

**문서 유형:** 악성코드 정적·동적 분석 보고서  \|  **개편일:** 2026-12-11  \|  **상태:** 정적 분석 진행, 동적 증거 보완 필요

| 분석 대상 | 확인된 주요 증거 | 분류 및 한계 |
| --- | --- | --- |
| downloader.exe | 다운로드 관련 Import, HTTP URL 및 로컬 파일 경로 문자열 | Downloader 유형과 부합; 실행 결과 미검증 |
| dropper.exe | 리소스 관련 Import, BIN 내 중첩 PE 구조 | Dropper 유형과 부합; 파일 생성 및 실행 미검증 |
| updater.exe / test.exe | Downloader에 포함된 파일명 및 경로 단서 | 별도 바이너리 미확보; 동일성 미검증 |

# 1. 분석 개요 및 환경

Downloader는 추가 데이터를 공격자의 C&C 서버에서 추가 파일을 획득하는 역할을 하고, Dropper는 이미 자체 파일에 포함된 데이터 등을 로컬에 생성하는 역할을 한다. 이번 문서에서는 실습 시나리오의 공격자 역할 HTTP 서버를 **가상의 관찰 대상**으로 표현한다. Dropper는 본질적으로 네트워크가 필수적이지 않으며 두 샘플이 동일 공격 체인의 일부라는 증거는 없다.

[분석 이미지 1 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#ea8a9cd3b6a042a7b1546824c1c64538)

\[Downloader의 동작 분석결과 행위 도식화\]

그림 1. Downloader와 Dropper의 분석결과 행위 도식화

## 1.1. 분석 환경 및 증거 보존

<table>

<tr>

<td>
구분
</td>

<td>
구성
</td>

</tr>
<tr>

<td>
분석 VMware
</td>

<td>
Windows XP — 레거시 Win32 환경
</td>

</tr>
<tr>

<td>
분석 VMware
</td>

<td>
Windows 7 — 비교 관찰
</td>

</tr>
<tr>

<td>
분석망
</td>

<td>
외부 인터넷 및 호스트·운영 LAN 접근이 차단된 전용 vmnet8 
</td>

</tr>
<tr>

<td>
정적 도구
</td>

<td>
Exeinfo PE, PEview, HashCalc, Dependency Walker, Resource Hacker, PeStudio, IDA
</td>

</tr>
<tr>

<td>
관찰 도구
</td>

<td>
Procmon, Process Explorer, SysAnalyzer, Wireshark, OllyDbg, LordPE
</td>

</tr>
<tr>

<td>
증거 수집
</td>

<td>
원본 보존, 작업 사본, 시각/OS/도구 버전 기록, 로그 및 스크린샷
</td>

</tr>

</table>

악성 샘플의 실제 활성화·배포 대신 격리된 기존 분석 로그 또는 정상적인 모의 프로그램의 결과를 사용한다. Windows XP/7은 지원이 종료된 레거시 OS이므로 운영 네트워크와 분리한다.

[분석 이미지 2 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#9a9b5842a93d4f57aae98cea639a16f4)

\[sandbox vmware windowsXP\]

[분석 이미지 3 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#65e90d5624f74bc3ab398fceaac493fe)

\[sandbox vmware windows7\]

## 1.2. 무결성 검증 기준

해시 비교는 파일의 무결성(Integrity)을 검증하고 데이터의 동일성을 확인하기 위한 방법이다. 다만 비교할 기준 해시값이 존재하지 않는 경우, 단일 해시값만으로는 파일의 변조 여부나 악성 여부를 판단할 수 없다. 따라서 정확한 판단을 위해서는 신뢰할 수 있는 원본 파일의 해시값과 비교하거나 추가적인 정적·동적 분석을 수행해야 한다.

## 1.3. 분석 대상 구분

| 대상 | 구분 | 증거 상태 |
| --- | --- | --- |
| downloader.exe | 분석 대상 PE | 정적 증적 보유 |
| downloader-.exe | 패킹 비교본 | 기존 캡처 기준 |
| updater.exe / test.exe | Downloader의 URL 및 로컬 경로에 등장하는 파일명 | 별도 파일 및 동일성 미검증 |
| dropper.exe | 독립 분석 대상 PE | 정적 증적 보유 |
| dropper-.exe | 패킹 비교본 | 기존 캡처 기준 |
| BIN 내부 PE / notepad.exe 문자열 | Dropper 내부 구성 요소 후보 | PE 구조 확인, 파일 동일성 및 실제 생성 미검증 |

---

# 2. Downloader 상세 분석 — downloader.exe

## 2.1. 파일 정보 및 무결성

[분석 이미지 4 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#a966fbe4d73742d28cb010ac1ec639f7)

\[downloader hashcalc로 계산한 해시값\]

<table>

<tr>

<td>
FIle
</td>

<td>
downloader.exe
</td>

</tr>
<tr>

<td>
MD5
</td>

<td>
1699d20eb9ab8549447fd9616d28a31b
</td>

</tr>
<tr>

<td>
SHA1
</td>

<td>
ee013d33369d41c5444816e34f932b929841bab7
</td>

</tr>
<tr>

<td>
SHA256
</td>

<td>
ee013d33369d41c5444816e34f932b929841bab7
</td>

</tr>
<tr>

<td>
SHA512
</td>

<td>
548c85c91a002c0c5e148ac527f9f93938fdfa9462b99a36c6530940d9b3a46b244e0536a44706769b74df66f02b60342ca080e47b6ec05cb01f4bcb08bc85c1
</td>

</tr>

</table>

## 2.2. 기초 정적 분석

### 2.2.1. Exeinfo PE — 제작 환경과 패킹 여부

Exeinfo PE를 이용하여 Downloader 분석본의 실행 파일 형식, 개발 환경 및 패킹 여부를 확인하였다. 분석 결과,기존 캡처에는 UPX 패킹 판정이 기록되어 있으며, 원본과 패킹 비교본의 파일명은 추가 확인이 필요하다. **Microsoft Visual C++ 9.0 (Visual Studio 2008)** 계열의 개발 도구 단서가 있는 32비트 Windows Console 실행 파일임을 확인할 수 있다.

[분석 이미지 5 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#6f451abf51d3423ebbd642bdf0d85597)

\[exeinfo로 확인한 downloader.exe의 메타 정보\]

<table>

<tr>

<td>
제작 도구
</td>

<td>
MSVC 9.x 계열 
</td>

</tr>
<tr>

<td>
프로그램 언어
</td>

<td>
C/C++ 계열 가능성, 미확정
</td>

</tr>
<tr>

<td>
플랫폼
</td>

<td>
x86 Manifest
</td>

</tr>
<tr>

<td>
패킹 여부
</td>

<td>
upx로 패킹
</td>

</tr>

</table>

### 2.2.2. PEview — 패킹 비교본의 PE Signature

[분석 이미지 6 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#2ca157c19b924e4abc0feef62860d7c7)

\[peviewer로 downloader-.exe Singature확인\]

| 분석 항목 | 확인 결과 |
| --- | --- |
| Header | IMAGE\_NT\_HEADERS |
| pFile | `0x000000E0` |
| Signature | `0x00004550` |
| 실제 바이트 | `50 45 00 00` |
| ASCII | `PE\0\0` |
| 식별 상수 | IMAGE\_NT\_SIGNATURE |
| 크기 | 4 Bytes |

PE Signature는 `50 45 00 00`이며, 리틀 엔디언 DWORD 값은 `0x00004550`이다. DOS의 MZ 시그니처(`4D 5A`)와 구분한다.

### 2.2.3. PEview — IMAGE\_FILE\_HEADER

[분석 이미지 7 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#1e2d479dbce947c2991e67c5cb817796)

\[downloader-.exe파일의 PE 구조\]

| pFile | 필드 | 값 | 설명 |
| --- | --- | --- | --- |
| `0xE4` | Machine | `0x014C` | Intel x86 아키텍처 |
| `0xE6` | Number of Sections | `0x0003` | 3개의 섹션으로 구성 |
| `0xE8` | Time Date Stamp | `0x670F49A2` | 2024-10-16 05:05:38 UTC |
| `0xEC` | Pointer to Symbol Table | `0x00000000` | COFF 심볼 테이블 없음 |
| `0xF0` | Number of Symbols | `0x00000000` | COFF 심볼 개수 0 |
| `0xF4` | Size of Optional Header | `0x00E0` | 224 Bytes |
| `0xF6` | Characteristics | `0x0103` | 32비트 실행 이미지 |

\[downloader-.exe파일의  IMAGE\_FILE\_HEADER 정보\]

PEview를 이용하여 패킹된 downloader.exe 실행 파일의 `IMAGE_FILE_HEADER`를 분석하였다. Machine 값은 `0x014C`로 Intel x86 기반의 32비트 실행 파일임을 확인할 수 있으며, Number of Sections는 `0x0003`으로 `UPX0`, `UPX1`, `.rsrc` 총 3개의 섹션으로 구성되어 있다.

TimeDateStamp는 `0x670F49A2`로, 2024년 10월 16일 05:05:38(UTC)을 나타낸다. **4바이트 필드**로 구성되며, 일반적으로 **링커(Linker)가 실행 이미지를 생성한 시점**을 나타낸다.

해당 값은 헤더 조작이나 빌드 방식에 따라 실제 제작 시각과 다를 수 있으므로 악성코드의 제작 시점을 추정하는 참고 지표정도로 활용한다.

또한 파일시스템의 생성 시각(Creation Time)은 파일 복사 및 다운로드 과정에서 변경될 수 있으므로, PE 헤더의 TimeDateStamp와 구분하여 기록하고 교차 검증한다.

Pointer to Symbol Table과 Number of Symbols는 모두 `0x00000000`으로, COFF 심볼 테이블이 존재하지 않음을 확인하였다. Size of Optional Header는 `0xE0(224 Bytes)`로 일반적인 PE32 실행 파일의 Optional Header 크기와 일치한다.

### 2.2.4. PEview — 섹션 및 패킹 비교

원본 PE 파일은 `.text`, `.rdata`, `.data`, `.rsrc` 총 4개의 섹션으로 구성되나, 패킹을 하게되면 `UPX0`, `UPX1`, `.rsrc` 총 3개의 섹션으로 재구성된다. 이에 따라 **IMAGE\_FILE\_HEADER**의 **Number of Sections** 값도 `0x0004`에서 `0x0003` 인것을 확인할 수 있다.

[분석 이미지 8 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#a75a54e8102347418a4c603c1f9fd7b5)

\[원본 PE 구조와 UPX 패팅 PE 구조\]

<p />

UPX 계열의 일반적인 구조에서 UPX0는 실행 시 원본 코드와 데이터가 복원되는 메모리 영역이며, UPX1은 압축된 데이터와 압축 해제에 필요한 Stub 코드가 위치하는 영역이다.

패킹된 상태이기 때문에 원본 **.text**, **.rdata**, **.data** 섹션이 UPX0, UPX1 섹션을 중심으로 압축되어 있다.

### 2.2.5. Dependency Walker — DLL 및 Import 비교

패킹된 상태에서는 원본 실행 코드와 데이터가 압축되어 있어 문자열, **DLL **및 **API **정보, 함수 호출 관계, 프로그램의 제어 흐름 등을 정확하게 파악하기 어렵다. 또한 Entry Point가 원본 프로그램의 진입점이 아닌 **압축 해제 Stub**을 가리키므로 정적 분석에 제한이 발생한다.

[분석 이미지 9 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#ff64cbc73c6c462dbb12cc7c855e85b7)

\[downloader-.exe 파일의  kernel32.DLL\]

[분석 이미지 10 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#f841764a28714e0e8d635e82abe394d2)

\[downloader-.exe 파일의  MSVCR90.DLL\]

[분석 이미지 11 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#0237ca2caf9347ceb8719a94fd17854d)

\[downloader-.exe 파일의  URLMON.DLL\]

패킹된 비교본에서는 원본 Import와 코드 가시성이 달라질 수 있다. 기존 비교 캡처를 아래에 보존한다.

[분석 이미지 12 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#16dc77fc918944589df67825965f5058)

\[downloader-.exe 실행 파일 언패킹\]

### 2.2.6. IAT 분석

PEview를 이용하여 `downloader.exe`의 `.rdata` 섹션에 위치한 Import Address Table(IAT)을 분석한다.

[분석 이미지 13 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#d16a046ab695482989841e4f583bad39)

[분석 이미지 14 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#797c4f2c7c254532be9ff3cf9fefbb2d)

\[downloader.exe 실행 파일의 SECTION .rdata.IMPORT Address Table\]

<p />

| DLL | API | pFile | RVA | VA | 기능 |
| --- | --- | --- | --- | --- | --- |
| KERNEL32.dll | LoadLibraryW | `0xE00` | `0x2000` | `0x00402000` | DLL 모듈 로드 |
| KERNEL32.dll | WinExec | `0xE04` | `0x2004` | `0x00402004` | 프로그램 실행 |
| KERNEL32.dll | GetCurrentProcessId | `0xE08` | `0x2008` | `0x00402008` | 현재 프로세스 ID 반환 |
| KERNEL32.dll | GetCurrentThreadId | `0xE0C` | `0x200C` | `0x0040200C` | 현재 스레드 ID 반환 |
| KERNEL32.dll | GetTickCount | `0xE10` | `0x2010` | `0x00402010` | 시스템 시작 이후 경과 시간 반환 |
| KERNEL32.dll | QueryPerformanceCounter | `0xE14` | `0x2014` | `0x00402014` | 고해상도 성능 카운터 조회 |
| KERNEL32.dll | IsDebuggerPresent | `0xE18` | `0x2018` | `0x00402018` | 디버거 연결 여부 확인 |
| URLMON.dll | **URLDownloadToFileW** | `0xEAC` | `0x20AC` | `0x004020AC` | 지정된 URL의 데이터를 다운로드하여 로컬 파일로 저장 |

Import Address Table(IAT)을 분석한 결과, `KERNEL32.dll`의 `LoadLibraryW`, `WinExec`와 `URLMON.dll`의 `URLDownloadToFileW` 등 외부 DLL 및 API 참조 정보를 확인하였다.

확인된 API는 DLL 로드, URL을 통한 파일 다운로드, 프로그램 실행 기능을 제공한다. 각 IAT 엔트리는 32비트 실행 파일의 특성에 따라 4바이트 단위로 구성되어 있으며, pFile, RVA, VA를 통해 디스크 파일과 가상 메모리 간의 주소 관계를 확인하였다.

정적 Import 정보만으로는 실제 API 호출 여부, 호출 순서, 전달 인자 및 실행 결과를 확인할 수 없으므로, 해당 사항은 이후 고급 정적 분석 및 동적 분석을 통해 검증한다.

이러한 Import 정보는 악성코드의 예상 행위를 파악하기 위한 기초 정적 분석 지표로 활용할 수 있으며, 패킹 전후의 DLL 및 API 정보와 비교하여 정적 분석 가시성의 변화를 확인할 수 있다.

VA는 IAT 엔트리의 예상 배치 주소이며 API 본체의 시작 주소가 아니다.

### 2.2.7. Strings 및 PeStudio

downloader.exe 파일을 `strings`를이용하여 `downloader.exe` 내부에 존재하는 문자열을 추출한 결과, DLL 모듈명, URL 주소 및 로컬 실행 파일 경로가 확인되었다

[분석 이미지 15 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#7ffd4e1f1352410b80402bf328ed55d3)

[분석 이미지 16 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#381b59e09232466daabadc61bce88aec)

\[출력 재지정으로 확인한 downloader.exe실행파일의 문자열\]

| 추출 문자열 | 분류 | 분석 내용 |
| --- | --- | --- |
| C:\\Program Files\\test.exe | 파일 경로 | 로컬 실행 파일의 절대 경로 |
| [http://192.168.2.181/updater.exe](http://192.168.2.181/updater.exe) | URL | 사설 IP 주소를 사용하는 HTTP 리소스 경로 |

Strings를 이용한 문자열 분석에서는 `urlmon.dll`, `http://192.168.2.181/updater.exe`, `C:\Program Files\test.exe`가 확인되었다.

<p />

<p />

확인된 API의 기능과 추출된 문자열을 종합하면, downloader는 외부 DLL을 로드하고 HTTP를 통해 원격 서버의 실행 파일을 다운로드한 후, 지정된 로컬 경로에 저장하여 실행하는 기능이 존재할 가능성이 있다. 이러한 특성은 Downloader 유형의 악성코드가 수행하는 일반적인 행위와 부합한다.

다만 기초 정적 분석만으로는 API의 실제 호출 순서, 전달 인자, 네트워크 통신 여부, 파일 생성 및 실행 여부를 확정할 수 없다. 따라서 해당 사항은 고급 정적 분석과 동적 분석을 통해 검증하며, 실제 실행 결과 및 생성된 파일의 경로에 대한 증적은 동적 분석 항목에 기술한다.

## 2.3. 고급 정적 분석

### 2.3.3. IDA — 정적 코드 구조

IDA를 이용하여 `downloader.exe`의 `main()` 함수 내부 어셈블리 코드를 분석하였다.

기초 정적 분석에서는 IAT 및 Strings를 통해 예상 행위를 파악하였다면, 이번 고급 정적 분석에서는 **실제 코드에 존재하는 API 호출 순서와 전달 인자**를 확인할 수 있다.

[분석 이미지 17 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#2651d4567b2042a9a5b8cfa03642a2e1)

\[IDA로 확인한 downloader.exe의 main함수\]

[분석 이미지 18 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#8a3aed65a937452a86285c1a84509ae5)

\[IDA로 확인한 downloader.exe의 main함수와 api 함수들의 주소\]

<p />

IDA를 이용하여 downloader.exe의 main 함수 내부 어셈블리 코드를 분석한 결과, LoadLibraryW, URLDownloadToFileW, WinExec 함수가 순차적으로 호출되는 코드가 확인되었다.

기초 정적 분석에서 확인한 DLL 모듈명, URL 주소 및 로컬 실행 파일 경로가 해당 함수의 전달 인자로 참조되는 것을 확인할 수 있다. 

또한 URLDownloadToFileW의 반환값이 EAX 레지스터를 통해 지역 변수에 저장되지만, downloader.exe 코드 범위에서는 반환값에 대한 별도의 검증 및 조건 분기 없이 후속 함수 호출이 이루어지는 구조가 확인되었다.

이러한 코드 구조는 Downloader 유형의 기능적 특성과 부합한다. 실제 네트워크 통신, 파일 생성 및 프로세스 실행 결과는 동적 분석 항목에서 별도로 검증한다

### 2.3.1. PeStudio 정적 결과 검토

[분석 이미지 19 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#905c1c371d884746bc2ebd169b57f614)

\[pestudio로 downloader.exe실행파일의 문자열 정보\]

<p />

\[pestudio로 downloader.exe실행파일의 함수 정보\]

[분석 이미지 20 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#14a00ea4f49a4dba848ce0394788572d)

<p />

\[pestudio로 downloader.exe실행파일의 DLL 정보\]

[분석 이미지 21 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#fb6f15d1dbcb4317a6dce8bbb6210d3c)

<p />

PeStudio의 헤더, Imports, Strings, Indicators, Sections 결과를 앞선 PEstudio와 비교한다. 의심 점수와 API 이름은 단독으로 판정 근거가 되지 않는다. 

### .

<p />

## 2.4. 기초 동적 분석 — 파일·프로세스·네트워크

dowonloader를 실행 후 sysanalyzer를 통해 동적 로드 정보를 확인한다.

[분석 이미지 22 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#07088537060d4a839243800df6e4b053)

\[downloader 실행 결과\]

<p />

[분석 이미지 23 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#5301cebdb9b64725a2b6e4c2457c6ba3)

\[sysanalyzer api.log 로그1\]

[분석 이미지 24 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#32a96bc1fcf64a7a94e67f228682046f)

\[sysanalyzer api.log 로그2\]

<p />

[분석 이미지 25 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#532c11c779464068951aaf0e2c0a80b0)

\[sysanalyzer http.log 로그2\]

<p />

C:\\Program Files 경로에 test.exe라는 파일을 만들고 수정한것을 확인할 수 있다.

[분석 이미지 26 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#97cce76f135a46b4bb7c87a555368ed3)

\[sysanalyzer dirwatch 로그\]

동적 분석을 통해 API 호출 로그를 확인한 결과, HttpOpenRequestW, socket, connect, send, recv 등 HTTP 통신 및 소켓 처리 관련 함수 호출이 확인되었다.

HttpOpenRequestW의 인자에서 GET 메서드와 /updater.exe 요청 경로가 확인되었으며, connect 함수의 인자에서 목적지 IP 192.168.2.181 및 목적지 포트 80이 확인되었다.

이는 앞서 기초 정적 분석에서 추출한 URL 문자열 및 고급 정적 분석에서 확인한 다운로드 관련 API 호출 정보와 일치한다

<p />

<p />

[분석 이미지 27 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#5ae3e691450442ea92926a7b0edcecef)

\[C:\\ProgramFiles 경로에서 test.exe 파일 확인 \]

<p />

[분석 이미지 28 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#6f13cd29b05a456dacebd9ec89c9af27)

\[test.exe 파일의 내용 확인\]

<p />

동적 분석 이후 Windows 탐색기를 통해 `C:\Program Files` 디렉터리를 확인한 결과, `test.exe` 파일이 존재하는 것을 확인하였다.

해당 파일의 경로는 기초 정적 분석에서 추출한 문자열, 고급 정적 분석에서 확인한 API 전달 인자 및 SysAnalyzer의 다운로드 호출 로그와 일치한다.

또한 HTTP 통신 분석에서 확인된 Content-Length는 7,680 Bytes이며, Windows 탐색기에 표시된 파일 크기는 8 KB로 확인되었다.

정적 분석과 동적 분석 결과를 종합하면, Downloader의 원격 파일 다운로드 및 로컬 파일 저장 행위를 뒷받침하는 증적이 확인되었다. 다만 원격 파일과 로컬 파일의 데이터 동일성은 해시값 비교를 통한 추가 검증이 필요하다.

## 2.5. 고급 동적 분석

<p />

<h3>
Downloader 메모리 배치도 
</h3>

[분석 이미지 29 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#a8503858956945f7906e7a593af9dd8c)

OllyDbg를 이용하여 `downloader.exe`의 초기 실행 지점(Entry Point)과 CPU 레지스터, 스택 및 메모리 상태를 확인한다. 

[분석 이미지 30 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#792611d9b10148e2afeb89a4c56f52e8)

\[Ollydbg로 downloade.exe의 address entry point(004012B7)\]

<p />

### **1. Entry Point 확인**

| 분석 항목 | 확인 결과 |
| --- | --- |
| 분석 도구 | OllyDbg |
| 분석 아키텍처 | x86 (32bit) |
| 분석 모듈 | download |
| 현재 스레드 | Main Thread |
| ImageBase | `0x00400000` (기준값) |
| Entry Point VA | `0x004012B7` |
| 현재 EIP | `0x004012B7` |
| 현재 명령어 | `CALL download.00401738` |

앞서 PE 분석에서 확인한 Entry Point RVA와 OllyDbg에서 확인한 EIP의 주소 관계는 다음과 같다.

```txt
ImageBase       0x00400000
Entry Point RVA 0x000012B7
                ----------
Entry Point VA  0x004012B7
```

<p />

OllyDbg를 이용하여 Downloader의 초기 실행 지점 및 CPU 레지스터 상태를 확인한다.

현재 EIP는 `0x004012B7`이며, 기초 정적 분석에서 확인한 Entry Point RVA `0x12B7`에 ImageBase `0x00400000`을 적용한 주소와 일치한다.

앞서 IDA에서 확인했던 main 함수의 주소인 00401800에 break point를 걸어서 main함수의 진입점을 확인한다.

[분석 이미지 31 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#5e77d53819ca460c99a9ce6cd73fa772)

\[Ollydbg에서 main 함수 호출지점(401800) 확인\]

<p />

00401809 주소에서 eax를 확인하여 urlmon.dll의 주소(1A400000)를 반환받은것을 확인한다.

[분석 이미지 32 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#e1a7feccfc7f4b6f9b16b810b7d20fc2)

\[Ollydbg에서 urlmon.dll의 반환 값 확인\]

<p />

00401804 주소에서 urlmon.dll을 인자값으로 push하고, LoadLibraryW 함수를 호출한다. 

[분석 이미지 33 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#b9142bde19344e0285d213e6784a8474)

\[Ollydbg에서 LoadLibraryW 함수 호출지점 확인\]

<p />

<p />

<p />

00401813, 00401818 에서 urlmon.dll의 인자들을 스택에 push하는것을 확인한다.

<p />

[분석 이미지 34 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#22b6c68df32249f18372217aa3c1c200)

\[Ollydbg에서 LoadLibraryw의 인자값들을 스택이 push 하는것을 확인\]

<p />

이후 다음 명령어 CALL에서 urlmon.URLDownloadTofilew를 호출하고 eax에서 0을 반환받은것을 확인한다. 이는 정상적으로 다운로드가 되었다는 의미이다. 단, `S_OK`가 반환되더라도 실제 파일 생성에 실패할 수 있으므로 파일 시스템 관찰 결과와 교차 검증해야 한다.

[분석 이미지 35 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#215e4009467f4cdd89261a7b92829a6d)

 \[URLDownloadTofilew의 반환값 확인(0이면 다운로드 시작 성공)\]

<p />

** URLDownloadToFileW 반환값**

| 반환값 (HEX) | 상수 | 의미 |
| --- | --- | --- |
| `0x00000000` | **S\_OK** | 다운로드 시작 성공 |
| `0x8007000E` | E\_OUTOFMEMORY | 메모리 부족 또는 잘못된 버퍼 길이 |
| `0x800C0008` | INET\_E\_DOWNLOAD\_FAILURE | 유효하지 않은 리소스 또는 콜백 인터페이스 |

<p />

 아래 C:\\Programfiles에서 test.exe가 다운로드 되었는지 확인한다. 

<p />

[분석 이미지 36 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#2ab9d1319f1c4b80b533abe69ef36b15)

 \[URLDownloadTofilew의 실행 결과 확인\]

<p />

 WinExec의 인자값인 실행경로를 인자값을 스택에 push 한다. 

[분석 이미지 37 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#3f243d0551974ddb9184ba095297349c)

\[URLDownloadTofilew의 실행 결과 확인\]

<p />

이후 WinExec(”C:\\Program Files\\test.exe”)가 호출되면 경로에있는 test.exe 실행파일이 실행된다. EAX의 값이 `00000021`이라면, **16진수 **`0x21`**, 즉 10진수 33이므로 프로그램 실행 요청이 성공했다는 의미이다.**`WinExec`는 반환값이 **10진수 31을 초과하면 성공**으로 판단한다.

[분석 이미지 38 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#a0bd38edf18e4228a21535fb87ba452e)

\[ WinExec(”C:\\Program Files\\test.exe”) 의 실행 결과\]

<p />

<p />

### **WinExec 반환값**

| 16진수 (HEX) | 10진수 (DEC) | 의미 |
| --- | --- | --- |
| `0x00` | 0 | 메모리 또는 시스템 리소스 부족 |
| `0x02` | 2 | 파일을 찾을 수 없음 |
| `0x03` | 3 | 경로를 찾을 수 없음 |
| `0x0B` | 11 | 잘못된 실행 파일 형식 |
| `0x1F` | 31 | 성공 판정 기준값 |
| `0x20` | 32 | 성공 |
| `0x21` | **33** | **성공 — 현재 관찰값** |

<p />

## 2.6. **Downloader 최종 악성코드 분석 결과**

**종합 분석 결과**

`downloader.exe`에 대한 기초 정적 분석, 고급 정적 분석, 기초 동적 분석 및 고급 동적 분석 결과, 외부 서버로부터 실행 파일을 다운로드하고 로컬 시스템에 저장한 후 실행하는 **Downloader 유형의 악성코드 행위**를 확인하였다.

<table>

<tr>

<td>
분석 항목
</td>

<td>
분석 결과
</td>

</tr>
<tr>

<td>
분석 대상
</td>

<td>
`downloader.exe`
</td>

</tr>
<tr>

<td>
악성코드 유형
</td>

<td>
Downloader
</td>

</tr>
<tr>

<td>
파일 형식
</td>

<td>
PE32 Executable
</td>

</tr>
<tr>

<td>
아키텍처
</td>

<td>
x86 (32bit)
</td>

</tr>
<tr>

<td>
ImageBase
</td>

<td>
`0x00400000`
</td>

</tr>
<tr>

<td>
Entry Point
</td>

<td>
`0x004012B7`
</td>

</tr>
<tr>

<td>
main 함수
</td>

<td>
`0x00401800` 
</td>

</tr>
<tr>

<td>
주요 DLL
</td>

<td>
KERNEL32.dll, URLMON.dll
</td>

</tr>
<tr>

<td>
주요 기능
</td>

<td>
원격 파일 다운로드 및 실행
</td>

</tr>
<tr>

<td>
통신 프로토콜
</td>

<td>
HTTP/1.1
</td>

</tr>
<tr>

<td>
목적지 IP
</td>

<td>
`192.168.2.181`
</td>

</tr>
<tr>

<td>
목적지 Port
</td>

<td>
TCP 80
</td>

</tr>
<tr>

<td>
다운로드 대상
</td>

<td>
`updater.exe`
</td>

</tr>
<tr>

<td>
로컬 저장 경로
</td>

<td>
`C:\Program Files\test.exe`
</td>

</tr>
<tr>

<td>
HTTP 응답 상태
</td>

<td>
`200 OK`
</td>

</tr>
<tr>

<td>
HTTP 응답 본문 크기
</td>

<td>
7,680 Bytes
</td>

</tr>
<tr>

<td>
파일 존재 여부
</td>

<td>
확인
</td>

</tr>
<tr>

<td>
프로그램 실행 요청
</td>

<td>
성공 반환값 확인
</td>

</tr>

</table>

## **2. 실제 사용된 API**

IDA의 main 함수와 동적 분석에서 실제 호출이 확인된 핵심 함수를 기준으로 분류하였다.

| DLL | API | 주요 기능 | 관찰 결과 |
| --- | --- | --- | --- |
| KERNEL32.dll | `LoadLibraryW` | DLL 로드 | URLMON.dll 로드 호출 |
| URLMON.dll | `URLDownloadToFileW` | 원격 리소스 다운로드 | `S_OK (0x0)` |
| KERNEL32.dll | `WinExec` | 프로그램 실행 | `0x21 (33)` |
| KERNEL32.dll | `CreateProcessInternalW` | 내부 프로세스 생성 처리 | 프로세스 핸들 확인 |

`CreateProcessInternalW`는 main 함수에서 직접 호출한 API가 아니라 WinExec 실행 과정에서 동적 분석 도구를 통해 확인된 내부 호출이다.

<p />

**주요 행위 흐름**

[분석 이미지 39 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#ea8a9cd3b6a042a7b1546824c1c64538)

## **침해지표 (IOC)**

| 분류 | IOC |
| --- | --- |
| 파일명 | `downloader.exe` |
| 원격 파일명 | `updater.exe` |
| 로컬 파일명 | `test.exe` |
| 파일 경로 | `C:\Program Files\test.exe` |
| IPv4 | `192.168.2.181` |
| URL | `http://192.168.2.181/updater.exe` |
| Destination Port | `80/TCP` |
| HTTP Method | `GET` |
| SHA-256 | 8f8c47484b3327ab8bed914234958879d9e08505a2df5102c2aa847949e74c91 |

<p />

---

# 3. Dropper 상세 분석 — dropper.exe

<p />

### Dropper.exe 동작 구조

리소스 영역의 내장 실행 파일 추출후 임시 경로에서 실행

[분석 이미지 40 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#acdeed0383fd4c0c85d2df2d9ec113a2)

\[Dropper.exe의 내부 PE 페이로드 추출 및 임시 경로 실행 구조\]

## 3.1. 파일 정보 및 무결성

[분석 이미지 41 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#a4769616fd34431b9e0b36e0292efb95)

\[dropper hashcalc로 계산한 해시값\]

<table>

<tr>

<td>
FIle
</td>

<td>
dropper.exe
</td>

</tr>
<tr>

<td>
MD5
</td>

<td>
629ace0a547f52b6f969c7de981f1495
</td>

</tr>
<tr>

<td>
SHA1
</td>

<td>
629ace0a547f52b6f969c7de981f1495
</td>

</tr>
<tr>

<td>
SHA256
</td>

<td>
29997ba0e8b93d061a6f44b67c28cb1285100e7b4bd1d9861e03ce382f37418a
</td>

</tr>
<tr>

<td>
SHA512
</td>

<td>
594c7c3fd06c96443eda0f238282f275785370f681558989307a230e02d2e143f4b2b14ae3653dcadfd8c34474742b4c5e3673624e19638774e56b7aeab780cd
</td>

</tr>

</table>

## 3.2. 기초 정적 분석

### 3.2.1. Exeinfo PE — 제작 환경과 패킹 여부

[분석 이미지 42 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#c7dfd1440d9743c1b1290554d2d96a46)

\[exeinfo로 확인한 dropper.exe의 메타 정보\]

<table>

<tr>

<td>
제작 도구
</td>

<td>
MSVC 9.x 계열 
</td>

</tr>
<tr>

<td>
프로그램 언어
</td>

<td>
C/C++ 계열 
</td>

</tr>
<tr>

<td>
플랫폼
</td>

<td>
x86 Manifest
</td>

</tr>
<tr>

<td>
패킹 여부
</td>

<td>
upx로 패킹
</td>

</tr>

</table>

Exeinfo PE를 이용하여 dropper 분석본의 실행 파일 형식, 개발 환경 및 패킹 여부를 확인한다. 분석 결과,UPX로 패킹되어 있는것을 확인할 수 있으며 원본과 패킹 비교본의 파일명은 추가 확인이 필요하다. Microsoft Visual C++ 9.0 (Visual Studio 2008) 계열의 개발 도구 단서가 있는 32비트 Windows Console 실행 파일임을 확인할 수 있다.

### 3.2.2. PEview — 패킹된 dropper.exe의 PE Signature

[분석 이미지 43 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#30c4fe59a5af40fea34bb7d8953c9de7)

\[peviewer로 dropper-.exe Singature\]

| 분석 항목 | 확인 결과 |
| --- | --- |
| 파일명 | `dropper-.exe` |
| Header | `IMAGE_NT_HEADERS` |
| pFile (파일 오프셋) | `0x000000E8` |
| Signature | `0x00004550` |
| 실제 저장 바이트 | `50 45 00 00` |
| ASCII | `PE\0\0` |
| 식별 상수 | `IMAGE_NT_SIGNATURE` |
| Signature 크기 | 4 Bytes |
| 섹션 개수 | 3개 |
| 섹션 구성 | `UPX0`, `UPX1`, `.rsrc` |

<p />

### 3.2.3. PEview — IMAGE\_FILE\_HEADER

[분석 이미지 44 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#cbffb6e9461e4aa0983922dd1c20ba81)

\[dropper-.exe파일의 IMAGE\_FILE\_HEADER \]

| pFile | 필드 | 값 | 설명 |
| --- | --- | --- | --- |
| `0xFC` | Machine | `0x014C` | Intel x86 아키텍처 |
| `0xFE` | Number of Sections | `0x0003` | 3개의 섹션으로 구성 |
| `0x100` | Time Date Stamp | `0x5D315F22` | 2019-07-19 06:11:46 UTC |
| `0x104` | Pointer to Symbol Table | `0x00000000` | COFF 심볼 테이블 없음 |
| `0x108` | Number of Symbols | `0x00000000` | COFF 심볼 개수 0 |
| `0x10C` | Size of Optional Header | `0x00E0` | 224 Bytes |
| `0x10E` | Characteristics | `0x0103` | 32비트 실행 이미지 |

PEview를 통해 패킹된 `dropper-.exe`의 IMAGE\_FILE\_HEADER를 분석한 결과, Intel x86 아키텍처 기반의 32비트 Windows 실행 파일이며 `UPX0`, `UPX1`, `.rsrc` 총 3개의 섹션으로 구성되어 있음을 확인할 수 있다.

TimeDateStamp는 2019년 7월 19일 06:11:46(UTC)로 기록되어 있으며, Optional Header의 크기는 `0xE0(224 Bytes)`이다. Characteristics 값은 `0x0103`으로, 재배치 정보가 제거된 32비트 실행 이미지임을 확인할 수 있다

### 3.2.5. Dependency Walker — DLL 및 Import 비교

downloader와 마찬가지로 패킹된 상태에서는 원본 실행 코드와 데이터가 압축되어 있어 문자열, **DLL** 및 **API** 정보, 함수 호출 관계, 프로그램의 제어 흐름 등을 정확하게 파악하기 어렵기 때문에 언패킹 과정이 필요하다.

[분석 이미지 45 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#d7177076aebf4863b0c0ca7051620535)

\[dropper-.exe 파일의  kernel32.DLL\]

<p />

[분석 이미지 46 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#c3e62d714a2e4181bccea802e39802d2)

\[dropper-.exe 파일의  MSVCR90.DLL\]

<p />

[분석 이미지 47 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#bf2922c7b3a745c3828a844d2a8ad84d)

\[dropper-.exe 파일의  URLMON.DLL\]

<p />

### upx 언패킹

[분석 이미지 48 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#774299c32a214a34ae5da8ff2be1d6a4)

\[dropper-.exe 실행 파일 언패킹\]

### 3.2.6. IAT 분석

[분석 이미지 49 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#52ad01a04f734b56912bc1aa90e2e43e)

\[PEview에서 확인한 Dropper의 Import Address Table 화면\]

[분석 이미지 50 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#3e5d30c7213c4e67b6746767c90023f4)

\[dropper.exe 실행 파일의 SECTION .rdata.IMPORT Address Table\]

<p />

| DLL | API | pFile\* | RVA | VA\* | 기능 |
| --- | --- | --- | --- | --- | --- |
| KERNEL32.dll | SetFilePointer | `0xE00` | `0x2000` | `0x00402000` | 파일 포인터 위치 변경 |
| KERNEL32.dll | **FindResourceW** | `0xE04` | `0x2004` | `0x00402004` | 모듈 내부의 지정된 리소스 검색 |
| KERNEL32.dll | **LoadResource** | `0xE08` | `0x2008` | `0x00402008` | 리소스 데이터 핸들 획득 |
| KERNEL32.dll | **CreateProcessW** | `0xE0C` | `0x200C` | `0x0040200C` | 새로운 프로세스 및 스레드 생성 |
| KERNEL32.dll | **WriteFile** | `0xE10` | `0x2010` | `0x00402010` | 파일 또는 I/O 장치에 데이터 기록 |
| KERNEL32.dll | **SizeofResource** | `0xE14` | `0x2014` | `0x00402014` | 리소스 데이터 크기 반환 |
| KERNEL32.dll | **CreateFileW** | `0xE18` | `0x2018` | `0x00402018` | 파일 생성 또는 열기 |
| KERNEL32.dll | GetTempPathW | `0xE1C` | `0x201C` | `0x0040201C` | 임시 디렉터리 경로 반환 |
| KERNEL32.dll | **LockResource** | `0xE20` | `0x2020` | `0x00402020` | 리소스 데이터의 메모리 포인터 반환 |
| KERNEL32.dll | CloseHandle | `0xE24` | `0x2024` | `0x00402024` | 객체 핸들 해제 |
| KERNEL32.dll | GetSystemTimeAsFileTime | `0xE28` | `0x2028` | `0x00402028` | 현재 시스템 시간 조회 |
| KERNEL32.dll | GetCurrentProcessId | `0xE2C` | `0x202C` | `0x0040202C` | 현재 프로세스 ID 반환 |
| KERNEL32.dll | GetCurrentThreadId | `0xE30` | `0x2030` | `0x00402030` | 현재 스레드 ID 반환 |
| KERNEL32.dll | QueryPerformanceCounter | `0xE34` | `0x2034` | `0x00402034` | 고해상도 성능 카운터 조회 |
| KERNEL32.dll | IsDebuggerPresent | `0xE38` | `0x2038` | `0x00402038` | 디버거 연결 여부 확인 |
| KERNEL32.dll | SetUnhandledExceptionFilter | `0xE3C` | `0x203C` | `0x0040203C` | 최상위 예외 처리기 설정 |
| KERNEL32.dll | UnhandledExceptionFilter | `0xE40` | `0x2040` | `0x00402040` | 처리되지 않은 예외 처리 |
| KERNEL32.dll | GetCurrentProcess | `0xE44` | `0x2044` | `0x00402044` | 현재 프로세스의 의사 핸들 반환 |
| KERNEL32.dll | TerminateProcess | `0xE48` | `0x2048` | `0x00402048` | 지정된 프로세스 종료 |
| KERNEL32.dll | GetStartupInfoA | `0xE4C` | `0x204C` | `0x0040204C` | 프로세스 시작 정보 조회 |
| KERNEL32.dll | InterlockedCompareExchange | `0xE50` | `0x2050` | `0x00402050` | 원자적 비교 및 교환 |
| KERNEL32.dll | Sleep | `0xE54` | `0x2054` | `0x00402054` | 스레드 실행 일시 중지 |
| KERNEL32.dll | InterlockedExchange | `0xE58` | `0x2058` | `0x00402058` | 원자적 값 교환 |
| KERNEL32.dll | GetTickCount | `0xE5C` | `0x205C` | `0x0040205C` | 시스템 시작 이후 경과 시간 반환 |
| USER32.dll | MessageBoxW | `0xED8` | `0x20D8` | `0x004020D8` | 메시지 대화상자 출력 |
| USER32.dll | wsprintfW | `0xEDC` | `0x20DC` | `0x004020DC` | 지정된 형식으로 문자열 생성 |

분석 결과, KERNEL32.dll의 리소스 검색 및 접근 관련 API인 `FindResourceW`, `LoadResource`, `SizeofResource`, `LockResource`와 파일 처리 관련 API인 `CreateFileW`, `SetFilePointer`, `WriteFile`, `CloseHandle`이 확인되었다. 또한 프로세스 생성 기능을 제공하는 `CreateProcessW`와 USER32.dll의 문자열 처리 및 메시지 출력 관련 API가 확인되었다.

정적 Import 정보만으로는 실제 API 호출 순서, 전달 인자, 리소스 데이터의 내용 및 파일 생성 여부를 확정할 수 없으므로 이후 고급 정적 분석과 동적 분석을 통해 검증한다.

 

### 3.2.7. Strings 및 PeStudio

[분석 이미지 51 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#0e9d971a28744812ac1ba10bbe8bc6a8)

\[Strings 도구로 추출한 dropper.exe 내부 문자열\]

[분석 이미지 52 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#0ff6f480939f4d258ee08ea0b476b69f)

\[출력 재지정으로 확인한 dropper.exe실행파일의 문자열\]

[분석 이미지 53 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#849cc97816e140e48adadb53e3857666)

\[pestudio로 dropper.exe실행파일의 문자열 분석\]

| 추출 문자열 | 분류 | 기능 및 정의 |
| --- | --- | --- |
| `comdlg32.dll` | 공용 대화상자 | 파일 열기, 저장, 글꼴 선택 등의 대화상자 제공 |
| `SHELL32.dll` | Windows Shell | 파일 관리, Shell 객체 및 시스템 경로 관련 기능 제공 |
| `WINSPOOL.DRV` | 인쇄 시스템 | 프린터 관리 및 인쇄 작업 처리 |
| `COMCTL32.dll` | 공용 컨트롤 | 리스트, 트리, 상태 표시줄 등 GUI 컨트롤 제공 |
| `msvcrt.dll` | C Runtime Library | 문자열 처리, 메모리 관리, 표준 입출력 기능 제공 |
| `ADVAPI32.dll` | Advanced Windows API | 레지스트리, 접근 권한, 보안 토큰 및 시스템 서비스 관리 |
| `KERNEL32.dll` | Windows System API | 프로세스, 스레드, 메모리 및 파일 관리 |
| `NTDLL.DLL` | Windows Native API | Native API, 런타임 지원 및 커널 시스템 서비스 호출 인터페이스 제공 |
| `GDI32.dll` | Graphics Device Interface | 그래픽, 텍스트, 글꼴 및 이미지 출력 처리 |
| `USER32.dll` | User Interface API | 윈도우 생성, 메시지 처리 및 사용자 입력 관리 |

dropper.exe의 Strings 분석 결과, `ADVAPI32.dll`, `SHELL32.dll`, `GDI32.dll`, `WINSPOOL.DRV` 등 앞서 확인한 Import Table에 나타나지 않은 DLL 문자열이 확인되었다.

Strings는 실행 파일 전체 영역을 대상으로 문자열을 추출하는 반면, Import Table은 해당 PE 파일의 정적 Import 정보를 나타낸다.

따라서 확인된 DLL 문자열은 Dropper 자체의 Import 정보가 아닌 SECTION.rsrc내부에 포함된 별도의 바이너리 데이터에서 추출되었을 가능성이 있다.

앞서 확인된 `BIN`, MS-DOS Stub 메시지, PE Section 관련 문자열 및 리소스 접근 API를 종합하면, 내부에 별도의 PE 파일이 리소스 형태로 포함되어 있을 가능성이 있다. 다음 절의 리소스 분석에서 중첩 PE 구조가 확인되었다. 개별 DLL의 실제 소속은 미검증이다.

IAT에서 확인된 FindResourceW, LoadResource, SizeofResource, LockResource, CreateFileW, WriteFile, CreateProcessW 함수와 리소스 분석 결과를 종합하면, 내부에 포함된 PE 데이터를 파일로 저장하고 실행하는 기능이 존재할 가능성이 있다.

| 문자열 | 근거로 볼 수 있는 내용 |
| --- | --- |
| BIN | 사용자 정의 리소스 유형 또는 관련 문자열 가능성 |
| FindResourceW, LoadResource, SizeofResource, LockResource | 리소스 조회 및 접근 관련 API 이름 |
| GetTempPathW, CreateFileW, WriteFile | 임시 경로 및 파일 생성/쓰기 관련 이름 |
| CreateProcessW | 프로세스 생성 관련 이름 |
| @%s\\notepad.exe | Notepad 파일명 및 형식 문자열 단서 |
| Warning, Install Fail hFile, Install Fail hResData | 오류 메시지 단서 |
| 반복 DOS 스텁 문구 | 별도 PE 이미지 존재 가능성 |
| notepad.pdb, NOTEPAD.EXE, Software\\Microsoft\\Notepad | Notepad 관련 내장 데이터 가능성 |

<p />

<p />

### 3.2.8. PEview — .rsrc 중첩 PE 분석

PEview를 이용하여 dropper.exe의 `.rsrc` 섹션을 분석한 결과, 리소스 유형이 BIN이며 리소스 ID가 `0x0065`인 바이너리 데이터가 확인되었다.

해당 리소스 데이터의 시작 주소인 `0x004040A8`에서 MZ 시그니처(`4D 5A`)가 확인되었으며, 이후 DOS Stub 메시지, Rich 시그니처 및 PE 시그니처(`50 45 00 00`)가 확인되었다.

내부 PE 헤더의 Machine 및 Optional Header Magic 필드를 분석한 결과, 해당 리소스에는 3개의 섹션으로 구성된 32비트 x86 PE 구조가 포함되어 있음을 확인하였다.

이를 통해 실행 파일 내부에 별도의 PE 바이너리가 중첩되어 있음을 확인하였다. 이러한 구조적 특성은 내부에 포함된 바이너리를 추출하는 Dropper 유형의 특징과 유사하다.

다만 내부 PE의 전체 구조 및 Import 정보, 실제 파일 생성 경로와 실행 여부는 추가 분석을 통해 검증한다.

[분석 이미지 54 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#edf1286b09e8401c9983240335d4af19)

\[PEview에서 확인한 .rsrc 영역의 BIN 리소스 구조\]

[분석 이미지 55 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#ad39fcfb323e41d785a8a65bab63df33)

\[BIN 리소스 내부에 포함된 중첩 PE 헤더 확인\]

<p />

BIN의 계층 구조

```c++
dropper.exe
│
└── .rsrc
    │
    └── BIN
        │
        └── 0065
            │
            └── 0412
                │
                └── Resource Data
                    │
                    └── Embedded PE
```

<p />

<p />

Dropper로 의심되는 .rsrc의 PE 파일을 a.exe 파일로 추출한다. 

[분석 이미지 56 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#47b378b1465049c7b5b519e0180aae37)

\[BIN 리소스에서 내부 PE 파일을 a.exe로 추출하는 화면\]

[분석 이미지 57 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#8592b27ab92944a2882e29677f27ef56)

\[추출된 a.exe 파일 확인\]

<p />

a.exe를 실행하면 메모장이 실행되는것을 확인한다.

[분석 이미지 58 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#a9fb4759c31148eabc5ae0b2b4efcf1a)

\[추출한 a.exe 실행 후 메모장 실행 결과\]

### Dropper PE 파일 구조

[분석 이미지 59 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#36b410a4e70b409e9094a5cc5ee24d00)

\[내부에 포함된 PE 파일의 구조 확인\]

<h2>
3.3 기초 동적 분석 - dropper.exe SysAnalyzer 
</h2>

dropper.exe 파일을 sysanalyzer로 open하고 start를 누른다.

SysAnalyzer를 이용한 동적 분석 결과, 사용자 임시 디렉터리에 위치한 notepad.exe를 대상으로 CreateProcessInternalW 함수가 호출되었으며, 프로세스 핸들 및 후속 API 모니터링 관련 기록이 확인되었다. 또한 기존 프로세스의 ExitProcess 호출이 확인되었다.

<p />

[분석 이미지 60 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#f622dff5ea9646a9acc1cf6a5e18878f)

\[SysAnalyzer를 이용한 dropper.exe 동적 분석 결과\]

<p />

dropper.exe가 실행되면 메모장이 실행된다.

[분석 이미지 61 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#f954d5cb40a14dc5a18ce05db93e4361)

\[dropper.exe 실행 후 메모장 프로세스 실행 화면\]

<p />

ReportViewer의 api.log를 확인하면 아래와 같이 사용자 프로필 하위 C:\\`Local S~\Temp\notepad.exe ` 를 CreateProcessInterenalW로 실행한다. 

[분석 이미지 62 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#56ba90fabbd5488d899857757eec4990)

\[SysAnalyzer ReportViewer의 CreateProcessInternalW 호출 기록\]

[분석 이미지 63 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#9b510e103203411aac3c1b69f21b6728)

\[임시 경로의 notepad.exe 실행 관련 API 로그\]

dirwatch.log를 통해 C:\\`Local S~\Temp\notepad.exe ` 를 실행하였기 때문에 디렉토리 내용이 Modified로 표시된다. 

C:\\`Local S~\Temp\` 하위 경로에서 notepad.exe가 생성되었는지 확인한다.

[분석 이미지 64 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#3bd1de3da44d4f41ab55a05b1f429572)

\[dirwatch.log에서 임시 디렉터리 변경 사항 확인\]

<p />

## 3.3.1 SysAnalyzer api.log

해당 결과는 기초 정적 분석에서 확인한 notepad.exe 문자열, 리소스 관련 API 및 프로세스 생성 관련 Import 정보와 연관된다.

앞서 .rsrc 섹션에서 확인한 중첩 PE 바이너리 정보를 종합하면, 내장 실행 파일을 로컬 시스템에 추출하고 실행하는 Dropper 유형의 행위일 가능성이 높다.

다만 내장 PE와 임시 디렉터리의 notepad.exe 간 데이터 동일성 및 실제 파일 생성·기록 행위는 추가 증적을 통해 검증해야 한다.

DLL Injection, WriteProcessMemory, CreateRemoteThread 및 API Hooking 관련 로그 중 SysAnalyzer의 모니터링 과정에서 발생한 이벤트는 분석 대상의 악성 행위와 구분하였다.

<p />

[분석 이미지 65 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#643279647fa9445b827795edd05150e6)

\[SysAnalyzer API 모니터링 로그\]

<p />

[분석 이미지 66 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#d808c5a4d2cc4edc82fe3e6ba6bf6bcd)

\[SysAnalyzer의 API 계측 및 프로세스 모니터링 로그\]

<p />

앞전에 dropper에서 추출한 a.exe 파일과 temp 디렉토리를 hashcalc로 대조해보면 같은파일이라는 것을 확인할 수 있다.

[분석 이미지 67 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#eba2338344ed4b8b814473a62d638f08)

\[추출한 a.exe와 임시 디렉터리 notepad.exe의 HashCalc 해시 비교\]

<p />

## 3.4 고급 동적 분석 - dropper.exe IDA

### WinMain함수(00401A70)

IDA Pro에서 dropper.exe를 분석한다. WinMain함수의 주소 00401A70을 확인한다.

IDA Pro를 이용한 WinMain 함수 분석 결과, 현재 실행 모듈의 핸들을 전역 변수 `hModule`에 저장한 이후 내부 함수 `sub_401860`을 호출하는 구조가 확인되었다.

기초 정적 분석에서 확인한 `.rsrc` 영역의 중첩 PE 바이너리 및 리소스 관련 API와 연관될 가능성이 있다. 해당주소를 더블클릭해서 함수 선언부로 이동한다.

<p />

**내부 함수 ****`sub_401860`**

이번 IDA 화면에서는 앞서 WinMain에서 호출한 `sub_401860` 내부의 코드가 확인되었다.

**임시 디렉터리 경로 확인, 파일명 구성, **`.rsrc`** 내부 리소스 검색 및 로드 관련 코드가 확인되었다는 점이 핵심이다.** 앞서 IAT에서만 확인했던 리소스 관련 API가 실제 프로그램 코드에서 참조되고 있음을 확인할 수 있다.

[분석 이미지 68 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#325d1c79968343d29bf4247abee8a69d)

\[IDA에서 확인한 sub\_401860 내부 함수 코드\]

[분석 이미지 69 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#50fd51830d7d48189ab9b7d6b79702c2)

\[IDA에서 확인한 WinMain과 sub\_401860 호출 관계\]

[분석 이미지 70 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#e24e8d323a864ffab33e2d024511dabf)

\[WinMain에서 내부 Dropper 함수로 진입하는 코드\]

<p />

**WinMain **sub\_401860 호출

1. **스택 프레임 생성**

EBP 설정 · 지역 변수 0x6B0 확보

2. **GetTempPathW**

임시 디렉터리 경로(C:\\Local\\\~\\temp)를 Buffer에 저장

3. **wsprintfW**

Buffer + notepad.exe → CommandLine(C:\\Local\\\~\\temp\\notepad.exe)

4. **FindResourceW**

현재 모듈에서 BIN / ID 101 검색

HRSRC 반환 → hResInfo 저장

5. **SizeofResource**

리소스 데이터 크기 조회

6. **LoadResource**

리소스 데이터 로드 관련 핸들 반환

7. **반환값 및 크기 검사**

hResData == 0 또는 크기 == 0 검사

8. **LoadResource 반환값에 따라 jz 명령어로 분기.**

실패시 0, 성공시 0이 아닌 값을 반환한다. 현재는 성공이므로 0이 아닌값을 반환하고, jz는 0일때 분기하므로 분기하지 않고 다음 명령어를 실행한다.

[분석 이미지 71 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#defc67cdf9db448883abdecc311d15ad)

\[OllyDbg에서 리소스 로드 결과 및 분기 조건 확인\]

`LockResource`는 앞에서 `LoadResource`로 얻은 리소스 핸들을 전달받아 **리소스 데이터가 위치한 메모리 주소를 반환하는 함수다. **

<p />

- LPVOID LockResource()

```c++
LPVOID LockResource(
    HGLOBAL hResData
);
```

| 항목 | 설명 |
| --- | --- |
| 함수명 | `LockResource` |
| 인자 | `hResData` |
| 인자 자료형 | `HGLOBAL` |
| 반환 자료형 | `LPVOID` |
| 반환값 | 리소스 데이터의 메모리 주소 |
| 실패 시 | `NULL` |

- **HANDLE CreateFileW()**

```c++
HANDLE CreateFileW(
    LPCWSTR lpFileName,
    DWORD dwDesiredAccess,
    DWORD dwShareMode,
    LPSECURITY_ATTRIBUTES lpSecurityAttributes,
    DWORD dwCreationDisposition,
    DWORD dwFlagsAndAttributes,
    HANDLE hTemplateFile
);
```

IDA에 나타난 PUSH 순서는 역순이므로 실제 인자는 다음과 같이 대응한다

| 인자 | 전달값 | 16진수 해석 | 의미 |
| --- | --- | --- | --- |
| lpFileName | `&CommandLine` | 주소 | 생성할 파일 경로 |
| dwDesiredAccess | `40000000h` | 1,073,741,824 | GENERIC\_WRITE |
| dwShareMode | `2` | 2 | FILE\_SHARE\_WRITE |
| lpSecurityAttributes | `0` | 0 | 기본 보안 속성 |
| dwCreationDisposition | `2` | 2 | CREATE\_ALWAYS |
| dwFlagsAndAttributes | `80h` | 128 | FILE\_ATTRIBUTE\_NORMAL |
| hTemplateFile | `0` | 0 | 템플릿 미사용 |

현재 Dropper 코드에서는 LockResource 반환 주소를 `lpBuffer`에 저장한 다음, `CreateFileW`를 호출해 임시 디렉터리에 파일을 생성하거나 열고 있다.

9. `LockResource`로 리소스 데이터의 메모리 주소를 얻어 `lpBuffer`에 저장한다.
10. `CreateFileW`로 임시 경로(C:\\Local\\\~\\temp)에 `notepad.exe`라는 파일을 생성하거나 연다. 이 함수가 성공하면 반환값은 0이 아니다. 따라서 jz loc\_401A2C에 의해 분기하지않고 다음 코드를 진행한다.

<p />

[분석 이미지 72 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#e8e30a39a53a44b88177256d1040c513)

\[LockResource 반환 포인터와 리소스 데이터 접근 코드\]

[분석 이미지 73 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#f9e5420d42a94485a59d06f8aeaf52a5)

\[CreateFileW 호출 전후의 파일 생성 관련 코드\]

11. WriteFile로 **리소스 데이터 파일에 기록**
12. CloseHandle로 핸들 정리

<p />

**WriteFile 함수 원형**

```txt
BOOL WINAPI WriteFile(
    HANDLE       hFile, 	 // 데이터를 기록할 파일 핸들
    LPCVOID      lpBuffer, // 기록할 데이터가 저장된 메모리 주소
    DWORD        nNumberOfBytesToWrite, // 	기록할 데이터의 바이트 수
    LPDWORD      lpNumberOfBytesWritten, // 실제 기록된 바이트 수를 저장할 변수의 주소
    LPOVERLAPPED lpOverlapped //	비동기 I/O에 사용하는 구조체 포인터
); 

호출 결과
- EAX = 1: API 호출 성공
- EAX = 0: API 호출 실패
- NumberOfBytesWritten: 실제 기록된 바이트 수
```

<p />

**CloseHandle 함수 원형**

```c++
BOOL WINAPI CloseHandle(
    HANDLE hObject // 닫을 객체의 핸들
);
```

<p />

[분석 이미지 74 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#ebea7cefa2694c17999b14099a9e2362)

\[WriteFile 및 파일 핸들 정리 관련 코드\]

<p />

13. ** **memset으로 STARTUPINFO 구조체 초기화

**memset 함수 원형**

```txt
void *memset(
    void *dest, // 초기화 시작 주소
    int value,  // 	채울 값
    size_t count // 초기화할 크기 0x40 64바이트
);
```

<p />

<ol start="14">
- 
CreateProcessW로 프로세스 생성하여 temp디렉토리에 완성된 notepad.exe 파일을 실행한다

- 
실행 후 401A40 주소로 무조건 점프 

CreateProcessW 함수 원형

```c++
BOOL WINAPI CreateProcessW(
    LPCWSTR lpApplicationName, // 	실행 파일 별도 지정 안 함
    LPWSTR lpCommandLine,      // 명령줄 문자열
    LPSECURITY_ATTRIBUTES lpProcessAttributes, // 기본 프로세스 보안 속성
    LPSECURITY_ATTRIBUTES lpThreadAttributes,  // 	기본 스레드 보안 속성
    BOOL bInheritHandles,    // 	핸들 상속 비활성화
    DWORD dwCreationFlags,   // 	기본 생성 옵션
    LPVOID lpEnvironment,    // 	부모 환경 블록 사용
    LPCWSTR lpCurrentDirectory, // 	부모 현재 디렉터리 사용
    LPSTARTUPINFOW lpStartupInfo, // 	프로세스 시작 설정
    LPPROCESS_INFORMATION lpProcessInformation // 	생성 결과 저장
);
```

<p />

401A40 주소에서 401A56주소로 점프 후 스택을 정리하고 메인함수로 복귀한다

[분석 이미지 75 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#490062b6e3654c948eea6c15832b66c0)

\[CreateProcessW 호출 이후 함수 복귀 흐름\]

<p />

### 실행흐름 요약

[분석 이미지 76 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#7ac8a5b9526c41178d39b811c27ae780)

\[IDA에서 확인한 Dropper 실행 흐름 요약\]

IDA Pro를 이용한 WinMain 함수 분석 결과, 현재 실행 모듈의 핸들을 전역 변수 `hModule`에 저장한 이후 내부 함수 `sub_401860`을 호출하는 구조가 확인되었다.

기초 정적 분석에서 확인한 `.rsrc` 영역의 중첩 PE 바이너리 및 리소스 관련 API와 연관될 가능성이 있으나, 현재 WinMain 함수에서는 직접적인 리소스 접근, 파일 생성 및 프로세스 생성 코드가 확인되지 않았다.

따라서 WinMain은 초기 모듈 정보 설정 및 내부 함수 호출을 담당하는 진입 함수로 분류하며, 실제 Dropper 기능의 구현 여부는 별도의 내부 함수 분석 결과를 통해 판단한다.

<p />

## 3.5. 고급 동적 분석

dropper.exe를 Ollydbg로 오픈하여 고급 동적 분석을 진행한다.

1. WinMain함수 (00401A70) 로 브레이크 포인트를 잡고 F9로 점프한다.

- 401A7B 주소에서 F7을 눌러 dropper 관련 코드 영역 주소인 00401860으로 이동한다.

[분석 이미지 77 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#27928f48174b4b348e292ae99b9bf119)

\[OllyDbg에서 WinMain 진입점에 브레이크포인트 설정\]

<p />

dropper 코드 행위 분석 (00401860)

- 004018AD에서 GetTempPathW 함수를 사용하여 temp 디렉토리를 찾는다.

[분석 이미지 78 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#26eee6fb72fe42d4bd7ccfdf216286bd)

\[GetTempPathW 호출 지점 확인\]

<p />

GetTempPathw에 넘길 인자값이 push 되어 있는지 확인하고 Buffer 의 주소와 BufferSize를 확인한다.

```c++
DWORD GetTempPathW(
    DWORD  nBufferLength,<------ EBP-6B8
    LPWSTR lpBuffer      <------ EBP-6B4
);
```

[분석 이미지 79 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#2ff696a0fb11479798cce3c4151afd3e)

\[GetTempPathW 호출 전 스택의 버퍼 인자 확인\]

<p />

실행 후 eax에 반환된 값을 확인한다. 1E 는 10진수로 30이다. GetTempPathW는 버퍼에 기록된 경로 문자열의 길이를 나타내며, 일반적으로 **널 종료 문자(**`\0`**)를 제외한 문자 수를 의미한다**. 

`GetTempPathW`는 Wide Character를 사용하므로 일반적인 ASCII 문자열과 달리 문자당 2바이트를 사용하므로

- 경로 문자열: 30자 × 2바이트 = 60바이트
- 널 종료 문자: 2바이트
- 총 필요 공간: 62바이트 (`0x3E`)

[분석 이미지 80 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#4712ed79b9f54a86a62d4674e46e7d47)

\[GetTempPathW 반환값 0x1E 확인\]

<p />

<p />

0012F8E8이 버퍼의 시작 주소이니 3E를 더하면 0012 F926이니 인덱스 -1 주소인 0012 F925가 버퍼의 끝 경계이다. 즉, 0012F8E8 \~ 0012F925가 임시 경로를 저장하는 메모리 주소의 범위이다. 

[분석 이미지 81 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#ccb2dfaa57f44e069c256399849604c2)

\[임시 경로 버퍼의 메모리 범위 확인\]

<p />

<p />

이후 Memory 주소창에서 Buffer의 시작 주소인 0012F8E8 주소에서 경로 문자열과 버퍼 크기를 확인한다..

[분석 이미지 82 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#ca6de3e5fe1c42a7a847019059b06a64)

\[메모리 덤프에서 임시 디렉터리 경로 확인\]

<p />

004018C0 주소에서 wprintfW를 실행하기전에 인자값들 확인한다.

[분석 이미지 83 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#fb9fa9311ee84474968e560ff76346cd)

\[wsprintfW 호출 전 스택 인자 확인\]

<p />

04018C0 주소에서 wprintfW 함수를 이용하여 하나의 문자열로 결합하여 버퍼에 저장한다.

[분석 이미지 84 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#483a8900f6444360859bbbf3ffaa975c)

\[wsprintfW 실행 후 경로 문자열 구성 확인\]

<p />

해당 함수를 실행하기전에 스택에서 인자값들을 확인한다.

[분석 이미지 85 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#804864675d744f98898e7f9b899d70aa)

\[경로 문자열 결합에 사용되는 스택 인자 확인\]

<p />

메모리 창에서 0012FB00주소를 검색해 경로문자열이 들어갔는지 확인한다.

[분석 이미지 86 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#510019835fdb45c7b4140b8f5a48fed9)

\[메모리 주소 0012FB00에서 완성된 실행 경로 확인\]

<p />

004018D6 주소에서 FindResourceW를 활용해 리소스 영역에서 BIN(0x65)를 검색한다

[분석 이미지 87 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#b8703270e21c4de987b38f7d10fc31fd)

\[FindResourceW 호출 지점과 BIN 리소스 검색 코드\]

해당 함수를 실행하기 앞서 인자값들이 스택에 push 되었는지 확인한다. 

[분석 이미지 88 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#a3e051e24d0f4c2d8a1cacd7f7195d96)

\[FindResourceW 호출 전 스택 인자 확인\]

<p />

FindResourceW의 반환값이 저장된 eax를 확인한다. 리턴값은 BIN의 RVA 주소 정보이다.

[분석 이미지 89 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#da361b4447f646999b9a9e3708a370fa)

\[FindResourceW 반환값 HRSRC 확인\]

반환값은 BIN의 리소스가 저장된 VA이다. 이를  통해 RVA를 구해낸다.

| 구분 | 값 |
| --- | --- |
| EAX에 저장된 값 (VA) | `0x00404050` |
| ImageBase | `0x00400000` |
| 변환된 RVA | `0x00004050` |

<p />

dropper.exe를 peviewer로 열어 확인한 후 .rsrc 섹션의 IMAGE\_RESOURCE\_DATA\_ENTRY 를 확인하여 VA를 확인한다. 동적분석 결과와 같은것을 확인할 수 있다.

[분석 이미지 90 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#25a90635586b4283ae006ebf9fd615a2)

\[PEview의 IMAGE\_RESOURCE\_DATA\_ENTRY에서 리소스 위치 확인\]

<p />

004018F0에서 SizeofResource를 이용하여 BIN 0x64(101)의 리소스 크기를 계산한다.

[분석 이미지 91 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#eb1c4a70b43643758bc762594a62079f)

\[SizeofResource 호출 전 스택 인자 확인\]

<p />

해당 함수를 실행하기 전에 스택에 push된 인자값들을 확인한다.

[분석 이미지 92 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#129c2b46677b4a42bbbf8676b9d3889f)

\[SizeofResource 반환값 0x10800 확인\]

<p />

레지스터 창에서 반환된 값을 eax에서 확인한다. 00010800은 bin 리소스의 크기이다. 10진수로 67584이며 이는 Bin 리소스가 67584byte라는것을 의미한다. 

[분석 이미지 93 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#a26d4411529a46b9bf82b62be820e8b0)

\[LoadResource 호출 지점 확인\]

<p />

0040190A 에서 LoadResource 함수를 통해 BIN 0x65(101)의 리소스를 메모리에 로드한다. 

[분석 이미지 94 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#1e56e415b7aa4b4e962fb99f2f1c3f92)

\[LoadResource 호출 전 스택 인자 확인\]

<p />

LoadResource의 인자값들이 스택에 push 되었는지 확인하고 함수를 실행한다 

[분석 이미지 95 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#f605027bfee24d9b81260b125f8eba02)

\[LoadResource 반환값 및 내부 PE의 MZ 시그니처 확인\]

<p />

레지스터 창에서 eax에 저장된 반환값을 확인한다. 004040A8은 BIN 0x64(101)의 주소이다. ASCII 코멘트를 보면 MZ 시그니쳐라는것을 확인할 수 있다.

[분석 이미지 96 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#80c1edd2a38b49f1a0545a91e17ca77d)

\[PEview에서 BIN 리소스의 데이터 위치 확인\]

<p />

PEviewer로 BIN의 VA를 확인한다.

[분석 이미지 97 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#f71cec504f2e48f7875028f9b433c516)

\[LockResource 호출 전 스택 인자 확인\]

<p />

LockResource를 호출하여 리소스의 주소를 검색한다. 실행하기전 스택에 push된 인자를 확인한다.

[분석 이미지 98 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#98bddbe8510a427eb3c76bbb720ea9ce)

\[LockResource 반환 포인터 확인\]

<p />

레지스터에서 eax를 확인하여 반환값을 확인한다. 004040A8은 BIN의 리소스 주소이다. 

[분석 이미지 99 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#dd74cdeca56345858268cc51e58bba56)

\[CreateFileW 호출 전 notepad.exe 생성 경로 인자 확인\]

<p />

함수를 실행하기 이전에 스택들에 인자값들을 확인한다. 이 함수는 임시 경로에 notepad.exe를 실행할것이다.

[분석 이미지 100 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#18d4bc1734104b7ba0781fe6e1ffcde6)

\[임시 디렉터리에 생성된 notepad.exe의 초기 파일 상태 확인\]

<p />

임시경로에 notepad.exe를 생성한것을 확인할 수 있다. 현재 크기는 0바이트이다.

[분석 이미지 101 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#4050e67b89f14eb5b6cfd106811de38c)

\[WriteFile 호출을 통한 리소스 데이터 기록 코드\]

<p />

<p />

004019BD 주소에서 WriteFIle을 이용하여 004040A8에 로드되어 있는 리소스 내용을 temp 디렉토리에 생성된 notepad.exe 파일에 쓰기한다. 

[분석 이미지 102 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#98ba780f257b4b4fa7de7899a5fb7e87)

\[WriteFile 호출 후 파일 경로 문자열 확인\]

<p />

0012F8E4에 경로 문자열이 들어간것을 확인한다.

[분석 이미지 103 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#89623105185241e1a2eb0c1029830386)

\[CloseHandle 호출을 통한 파일 핸들 종료\]

<p />

004019CA에서 CloseHandle을 해제하면 notepad.exe 파일이 완성된다.

[분석 이미지 104 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#7b90537552b548f29084eb6b25655a5a)

\[리소스 기록 완료 후 notepad.exe 파일 크기 확인\]

<p />

C:\\Document\\Locals\\temp 경로에 notepad.exe 파일에 쓰기가 완료되어 66.0kb가 된것을 확인한다

[분석 이미지 105 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#5435b8a9818642e19a981be6d1b76ccc)

\[CreateProcessW 호출 전 프로세스 생성 인자 확인\]

<p />

완성된 notepad.exe를 00401A24 주소에서 Process를 생성해 실행한다. 실행하기전 CreateProcessW에서 스택에 push된 인자값들을 확인한다

[분석 이미지 106 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#ecff13641cfe4dc9968f5648d61aba92)

\[CreateProcessW 호출 후 notepad.exe 실행 결과\]

<p />

최종적으로 notepad.exe가 실행된다. 

[분석 이미지 107 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#8cbfdadf60b54eaf87988b4e18bd7c83)

\[메시지 박스 분기 건너뛰기 및 함수 종료 흐름\]

<p />

이후 MessageBox 관련 코드들은 실행하지 않고 JMP로 건너뛴다. 00401A68 주소에서 RETN을 실행하고 dropper 관련함수는 종료되고 WinMain함수로 복귀한다.

[분석 이미지 108 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#de8b309c21064223abd6cb811234a3db)

\[Dropper 내부 함수의 RETN 및 WinMain 복귀 흐름\]

<p />

RETN이 실행되면 00401A80 주소로 복귀하고 XOR EAX,EAX를 실행하여 EAX값을 초기화한다. 00401A83 주소에서 RETN을 하게되면 WinMain함수는 종료하게 된다.

[분석 이미지 109 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#3c5150c0aeb242e8877b7b24af0bb987)

\[WinMain의 반환값 초기화 및 종료 코드\]

<p />

최종 Drooper 코드 정리

[분석 이미지 110 — Notion 원본에서 확인](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923#acdeed0383fd4c0c85d2df2d9ec113a2)

<p />

## 3.6. 분석 소견

## **1. Dropper 분석 결과**

| 분석 항목 | 분석 결과 |
| --- | --- |
| 분석 대상 | `dropper.exe` |
| 악성코드 유형 | Dropper |
| 파일 형식 | PE32 Executable |
| 아키텍처 | x86 (32bit) |
| ImageBase | `0x00400000` |
| Entry Point | `0x0040131A` |
| 주요 함수 | `WinMain`, `sub_401860` |
| 주요 DLL | KERNEL32.dll, USER32.dll |
| 주요 기능 | 내부 PE 리소스 접근 및 임시 디렉터리 파일 생성, 프로세스 실행 |
| 리소스 섹션 | `.rsrc` |
| 리소스 유형 | `BIN` |
| Resource ID | `0x65` (101) |
| Language ID | `0x0412` (Korean) |
| 내부 PE 시작 주소 | `0x004040A8` |
| 내부 PE 형식 | PE32 (x86) |
| 임시 경로 | `C:\DOCUME~1\멀웨어\LOCALS~1\Temp\` |
| 임시 파일명 | `notepad.exe` |
| 프로세스 생성 API | `CreateProcessInternalW` 호출 로그 확인 |
| 프로세스 핸들 | `0x53C` |
| 파일 추출 성공 여부 | 추가 검증 필요 |
| 내부 PE와 추출 파일 동일성 | 해시 비교 필요 |
| 프로세스 실행 성공 여부 | API 반환값 추가 확인 필요 |

## **2. 주요 API 및 실제 동작**

| DLL | API | 주요 기능 | 관찰 결과 |
| --- | --- | --- | --- |
| KERNEL32.dll | `FindResourceW` | 리소스 검색 | IAT에서 확인 |
| KERNEL32.dll | `SizeofResource` | 리소스 크기 확인 | IAT에서 확인 |
| KERNEL32.dll | `LoadResource` | 리소스 로드 | IAT에서 확인 |
| KERNEL32.dll | `LockResource` | 리소스 데이터 접근 | IAT에서 확인 |
| KERNEL32.dll | `GetTempPathW` | 임시 디렉터리 경로 확인 | 반환값 `0x1E`, 경로 확인 |
| KERNEL32.dll | `CreateFileW` | 파일 생성 및 열기 | IAT에서 확인 |
| KERNEL32.dll | `WriteFile` | 파일 데이터 기록 | IAT에서 확인 |
| KERNEL32.dll | `SetFilePointer` | 파일 포인터 이동 | IAT에서 확인 |
| KERNEL32.dll | `CloseHandle` | 핸들 종료 | IAT에서 확인 |
| KERNEL32.dll | `CreateProcessW` | 새로운 프로세스 생성 | SysAnalyzer에서 `CreateProcessInternalW` 호출 기록 확인 |
| USER32.dll | `MessageBoxW` | 메시지 박스 출력 | IAT에서 확인 |
| USER32.dll | `wsprintfW` | 문자열 포맷팅 | IAT에서 확인 |

<p />

## **3. 침해지표(IOC)**

| 분류 | IOC |
| --- | --- |
| 파일명 | `dropper.exe` |
| 내부 페이로드 유형 | `BIN` |
| Resource ID | `0x65` |
| Language ID | `0x0412` |
| 내부 PE 시그니처 | `MZ`, `PE` |
| 내부 PE 시작 주소 | `0x004040A8` |
| 임시 디렉터리 | `C:\DOCUME~1\멀웨어\LOCALS~1\Temp\` |
| 생성 대상 파일명 | `notepad.exe` |
| 실행 대상 경로 | `...\Temp\notepad.exe` |
| 프로세스 생성 API | `CreateProcessInternalW` |
| 프로세스 핸들 | `0x53C` |
| MD5 | `629ace0a547f52b6f969c7de981f1495` |
| SHA-1 | `cfa4f246e052fb756b8a3eadd307a0b2c779deab` |

---

---

원본: [Notion 분석 보고서](https://app.notion.com/p/431aa16a5aa4817a9b5dd9342e201923)

이미지 110개는 원본 Notion 페이지의 해당 블록 링크로 연결했습니다. 이미지 파일 자체는 GitHub 저장소로 이전하지 않았습니다.
