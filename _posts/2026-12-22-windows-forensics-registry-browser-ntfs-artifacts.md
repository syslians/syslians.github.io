---
layout: post
title: "Windows 포렌식 — 레지스트리·브라우저·NTFS 아티팩트 분석"
date: 2026-12-22 00:00:00 +0900
categories:
  - Security
  - Windows-Forensics
  - Registry
  - Browser
  - NTFS
tags:
  - windows-forensics
  - registry
  - browser-forensics
  - ntfs
  - mft
  - recycle-bin
  - thumbnail-cache
  - event-log
  - rega
slug: 2026-12-22-windows-forensics-registry-browser-ntfs-artifacts
permalink: /posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/
---

## 개요

Windows 포렌식은 운영체제와 응용프로그램이 동작하는 과정에서 생성·갱신하는 아티팩트(Artifact)를 수집하고 해석해 시스템 상태와 사용자 행위를 재구성하는 분석 분야다.

파일 유출이나 불법 다운로드 의심, 문서 열람·수정, 외부 저장매체 연결, 프로그램 실행, 웹 활동 등의 정황을 확인할 때 여러 아티팩트를 교차 분석한다. 단일 흔적만으로 행위를 단정하기보다 시간 정보, 경로, 사용자 계정, 다른 아티팩트의 결과를 함께 비교해야 한다.

### 분석 범위

- 레지스트리, 웹 브라우저, NTFS $MFT 및 $LogFile, 휴지통
- 프리패치, 웹 로그, ShellBag, Jump List, LNK(바로가기) 파일
- 메모리, 작업 스케줄러, 이벤트 로그, 썸네일, 아이콘 캐시, 서비스

> 제공된 강의자료는 레지스트리, 브라우저, \$MFT, 휴지통, 썸네일, 아이콘 캐시, 이벤트 로그를 중심으로 설명한다. 프리패치·ShellBag·Jump List·LNK·메모리·스케줄러·서비스는 분석 범위에 열거되어 있지만 상세 절차는 포함되어 있지 않다.

## 1. 레지스트리 분석

### 1.1 레지스트리의 역할

레지스트리는 Windows 운영체제와 응용프로그램의 설정 및 상태 정보를 저장하는 계층형 데이터베이스다. 부팅, 로그인, 서비스 및 응용프로그램 실행, 사용자 행위와 관련된 정보가 하이브(Hive) 파일에 저장된다.

레지스트리 편집기는 실행 창에서 다음 명령으로 실행한다.

```txt
regedit
```

### 1.2 Root Key 구성

![Windows 포렌식 실습 이미지 01](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/01.png)

| Root Key | 주요 내용 |
| --- | --- |
| HKEY\_CLASSES\_ROOT (HKCR) | 파일 연결 및 COM 정보 |
| HKEY\_CURRENT\_USER (HKCU) | 현재 로그인한 사용자 설정 |
| HKEY\_LOCAL\_MACHINE (HKLM) | 시스템 전체 하드웨어·소프트웨어 설정 |
| HKEY\_USERS (HKU) | 사용자별 프로파일 정보 |
| HKEY\_CURRENT\_CONFIG (HKCC) | 현재 부팅 세션에서 사용되는 하드웨어 프로파일 |

### 1.3 주요 하이브 파일

시스템 하이브는 일반적으로 다음 위치에서 확인한다.

```txt
C:\Windows\System32\config
```

![Windows 포렌식 실습 이미지 02](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/02.png)

| 하이브 | 강의자료에 기재된 의미 |
| --- | --- |
| SAM | 로컬 계정 및 그룹 정보 |
| SECURITY | 보안 정책 및 권한 관련 정보 |
| SOFTWARE | 시스템 전역 소프트웨어 구성 정보 |
| SYSTEM | 시스템 부팅 및 전역 구성 정보 |
| NTUSER.DAT | 사용자 프로파일 정보 |

사용자 프로파일의 NTUSER.DAT는 사용자별 경로에 존재한다.

```txt
C:\Users\admin
C:\Windows\System32\config\systemprofile
C:\Windows\ServiceProfiles\LocalService
C:\Windows\ServiceProfiles\NetworkService
```

![Windows 포렌식 실습 이미지 03](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/03.png)

![Windows 포렌식 실습 이미지 04](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/04.png)

![Windows 포렌식 실습 이미지 05](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/05.png)

실행 중인 레지스트리 하이브는 운영체제에서 사용 중일 수 있으므로 원본을 변경하지 않도록 디스크 이미지 또는 적절한 수집 절차를 이용한다.

연결된 하이브 목록은 다음 키에서 확인할 수 있다.

```txt
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\hivelist
```

![Windows 포렌식 실습 이미지 06](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/06.png)

### 1.4 시스템 및 계정 정보 확인

| 확인 대상 | 레지스트리 경로 | 확인 가능한 정보 |
| --- | --- | --- |
| Windows 버전 및 설치 정보 | HKLM\\SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion | OS 버전, 설치 정보, 컴퓨터 관련 정보 |
| 설치 프로그램 | HKLM\\SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\Uninstall | 프로그램 이름, 버전, 게시자, 설치 경로 및 날짜 |
| 컴퓨터 이름 | HKLM\\SYSTEM\\ControlSet001\\Control\\ComputerName | 컴퓨터 이름 |
| 사용자 SID | HKLM\\SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion\\ProfileList | 사용자 프로파일과 SID 연결 |
| 사용자 홈 디렉터리 | HKCU\\Software\\Microsoft\\Windows\\CurrentVersion\\Explorer\\Shell Folders | 사용자 폴더 경로 |
| 마지막 로그인 사용자 관련 정보 | HKLM\\SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion\\Winlogon | Winlogon 설정 및 사용자 관련 값 |
| 시스템 종료 관련 정보 | HKLM\\SYSTEM\\ControlSet001\\Control\\Windows | 시스템 종료 관련 값 |
| 시간대 | HKLM\\SYSTEM\\ControlSet001\\Control\\TimeZoneInformation | 시간대 설정 |
| 이벤트 로그 설정 | HKLM\\SYSTEM\\ControlSet001\\Services\\EventLog | 이벤트 로그 구성 |

HKLM\\SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion

![Windows 포렌식 실습 이미지 07](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/07.png)

(Windows 버전 및 설치 정보)HKLM\\SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\Uninstall

(사용자 SID)HKLM\\SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion\\ProfileList

![Windows 포렌식 실습 이미지 08](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/08.png)

사용자 홈 디렉토리(HKCU\\Software\\Microsoft\\Windows\\CurrentVersion\\Explorer\\Shell Folders)

![Windows 포렌식 실습 이미지 09](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/09.png)

(마지막 로그인 사용자 관련 정보)HKLM\\SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion\\Winlogon

![Windows 포렌식 실습 이미지 10](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/10.png)

(시간대)HKLM\\SYSTEM\\ControlSet001\\Control\\TimeZoneInformation

![Windows 포렌식 실습 이미지 11](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/11.png)

시스템 종료 관련 정보

![Windows 포렌식 실습 이미지 12](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/12.png)

이벤트 로그 설정

![Windows 포렌식 실습 이미지 13](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/13.png)

### 1.5 사용자 행위 및 최근 사용 흔적

| 분석 대상 | 레지스트리 경로 | 해석 포인트 |
| --- | --- | --- |
| 응용프로그램 실행 흔적 | HKCU\\Software\\Microsoft\\Windows\\CurrentVersion\\Explorer\\UserAssist | 실행한 프로그램 관련 기록. 일부 값은 ROT13으로 인코딩됨 |
| 그림판 최근 파일 | HKCU\\Software\\Microsoft\\Windows\\CurrentVersion\\Applets\\Paint\\Recent File List | 최근 열어본 파일 목록 |
| 워드패드 최근 파일 | HKCU\\Software\\Microsoft\\Windows\\CurrentVersion\\Applets\\Wordpad\\Recent File List | 최근 열어본 파일 목록 |
| Office 최근 파일 | HKCU\\Software\\Microsoft\\Office\\14.0\{Excel,PowerPoint,Word\}\\File MRU | Office 문서 사용 흔적. 버전에 따라 번호가 다름 |
| 한글 최근 파일 | HKCU\\Software\\HNC\\Hwp\\10.0\\HwpFrame\\RecentFile | 한글 문서 사용 흔적 |
| 곰플레이어 | HKCU\\Software\\GRETECH\\GomPlayer\\OPTION | 마지막 접근 폴더 및 파일 관련 정보 |
| Adobe Reader | HKCU\\Software\\Adobe\\Acrobat Reader\\11.0\\AVGeneral\\cRecentFiles | 최근 열어본 PDF |
| 탐색기 검색어 | HKCU\\Software\\Microsoft\\Windows\\CurrentVersion\\Explorer\\WordWheelQuery | 탐색기 검색어 |
| 최근 문서 | HKCU\\Software\\Microsoft\\Windows\\CurrentVersion\\Explorer\\RecentDocs | 최근 열어본 파일 |
| 실행창 명령 | HKCU\\Software\\Microsoft\\Windows\\CurrentVersion\\Explorer\\RunMRU | 실행창에 입력한 명령 |
| 주소창 입력 경로 | HKCU\\Software\\Microsoft\\Windows\\CurrentVersion\\Explorer\\TypedPaths | 탐색기 주소창에 입력한 경로 |
| 열기·저장 대화상자 | HKCU\\Software\\Microsoft\\Windows\\CurrentVersion\\Explorer\\ComDlg32\\OpenSavePidlMRU | 파일 열기·저장 흔적 |
| 마지막 방문 프로그램 | HKCU\\Software\\Microsoft\\Windows\\CurrentVersion\\Explorer\\ComDlg32\\LastVisitedPidlMRU | 파일 대화상자에서 사용한 프로그램 관련 흔적 |
| 프로그램 창 제목 캐시 | HKCU\\Software\\Classes\\Local Settings\\Software\\Microsoft\\Windows\\Shell\\MuiCache | 실행 파일 및 표시 이름 관련 정보 |
| 알림 영역 아이콘 | HKCU\\Software\\Classes\\Local Settings\\Software\\Microsoft\\Windows\\CurrentVersion\\TrayNotify | 알림 영역 아이콘 정보 |
| 작업표시줄 고정 항목 | HKCU\\Software\\Microsoft\\Windows\\CurrentVersion\\Explorer\\Taskband | 고정된 프로그램 관련 정보 |

그림판 최근 파일(HKCU\\Software\\Microsoft\\Windows\\CurrentVersion\\Applets\\Paint\\Recent File List)

![Windows 포렌식 실습 이미지 14](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/14.png)

(워드패드 최근파일)HKCU\\Software\\Microsoft\\Windows\\CurrentVersion\\Applets\\Wordpad\\Recent File List

![Windows 포렌식 실습 이미지 15](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/15.png)

(office 최근 파일)컴퓨터\\HKEY\_CURRENT\_USER\\SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\Applets\\Wordpad\\Recent File List

![Windows 포렌식 실습 이미지 16](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/16.png)

(한글 최근 파일)HKCU\\Software\\HNC\\Hwp\\10.0\\HwpFrame\\RecentFile

![Windows 포렌식 실습 이미지 17](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/17.png)

(탐색기 검색어)HKCU\\Software\\Microsoft\\Windows\\CurrentVersion\\Explorer\\WordWheelQuery

![Windows 포렌식 실습 이미지 18](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/18.png)

(최근 문서)HKCU\\Software\\Microsoft\\Windows\\CurrentVersion\\Explorer\\RecentDocs

![Windows 포렌식 실습 이미지 19](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/19.png)

(실행창 명령 win + r)HKCU\\Software\\Microsoft\\Windows\\CurrentVersion\\Explorer\\RunMRU

![Windows 포렌식 실습 이미지 20](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/20.png)

(주소창입력경로)HKCU\\Software\\Microsoft\\Windows\\CurrentVersion\\Explorer\\TypedPaths

![Windows 포렌식 실습 이미지 21](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/21.png)

(마지막 방문 프로그램)HKCU\\Software\\Microsoft\\Windows\\CurrentVersion\\Explorer\\ComDlg32\\LastVisitedPidlMRU

![Windows 포렌식 실습 이미지 22](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/22.png)

(프로그램 창 제목 캐시)컴퓨터\\HKEY\_CURRENT\_USER\\SOFTWARE\\Classes\\Local Settings\\Software\\Microsoft\\Windows\\Shell\\MuiCache

![Windows 포렌식 실습 이미지 23](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/23.png)

(작업표시줄 고정 항목)컴퓨터\\HKEY\_CURRENT\_USER\\SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\Explorer\\Taskband

![Windows 포렌식 실습 이미지 24](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/24.png)

### 1.6 USB 및 외부 시스템 연결 흔적

| 분석 대상 | 위치 |
| --- | --- |
| USB 저장장치 식별 정보 | HKLM\\SYSTEM\\ControlSet001\\Enum\\USBSTOR |
| 장치 설치 기록 | C:\\Windows\\inf\\[setupapi.dev](http://setupapi.dev).log |
| 장치 클래스 | HKLM\\SYSTEM\\CurrentControlSet\\Control\\DeviceClasses |
| 마운트된 볼륨 정보 | HKLM\\SYSTEM\\MountedDevices |
| 원격 데스크톱 접속 대상 관련 정보 | HKU\<SID>\\Software\\Microsoft\\Terminal Server Client\\Default |
| 네트워크 카드 | HKLM\\SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion\\NetworkCards |
| TCP/IP 인터페이스 | HKLM\\SYSTEM\\ControlSet001\\Services\\Tcpip\\Parameters\\Interfaces |
| 무선 네트워크 프로파일 | HKLM\\SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion\\NetworkList\\Profiles |

(마운트된 볼륨 정보)컴퓨터\\HKEY\_LOCAL\_MACHINE\\SYSTEM\\MountedDevices

![Windows 포렌식 실습 이미지 25](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/25.png)

USB 흔적은 레지스트리만으로 결론 내리지 않고 장치 설치 로그, 볼륨 정보, 파일시스템 흔적 등과 함께 비교한다. 원격 데스크톱 관련 키는 접속 대상 정보의 단서가 될 수 있지만 실제 접속 성공 여부는 이벤트 로그 등 별도 증거로 확인해야 한다.

### 1.7 자동 실행 관련 흔적

악성코드 지속성 또는 사용자가 등록한 자동 실행 프로그램을 조사할 때 다음 위치를 확인한다.

```txt
HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\shell
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
HKLM\SOFTWARE\Wow6432Node\Microsoft\Windows\CurrentVersion\Run
HKCU\Software\Microsoft\Windows\CurrentVersion\Run

C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Startup
C:\Users\<User>\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup
```

명령 프롬프트 실행 시 자동으로 시작되는 소프트웨어와 관련해서는 다음 키도 자료에 제시되어 있다.

```txt
HKLM\SOFTWARE\Microsoft\Command Processor
```

![Windows 포렌식 실습 이미지 26](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/26.png)

서비스 및 드라이버 목록은 다음 위치에서 확인한다.

```txt
HKLM\SYSTEM\ControlSet001\Services
```

(윈도우 로그온시 올라타는 파일들)HKLM\\SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\Run

![Windows 포렌식 실습 이미지 27](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/27.png)

### 1.8 ROT13으로 인코딩된 UserAssist 값

UserAssist의 일부 실행 흔적이 ROT13으로 인코딩되어 있음을 보여준다. ROT13은 알파벳을 13자리 이동시키는 단순 치환 방식이다.

```txt
HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\UserAssist\{F4E57C4B-2036-45F0-A9AB-443BCFE33D9F}\Count
```

예를들어 다음과 같은 문자열:

![Windows 포렌식 실습 이미지 28](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/28.png)

| 인코딩된 문자열 | 디코딩 결과 |
| --- | --- |
| `P:\Hfref\Choyvp\Orfxgbc\JvaFPC.yax` | `C:\Users\Public\Desktop\WinSCP.lnk` |
| `P:\Hfref\Choyvp\Orfxgbc\...` | `C:\Users\Public\Desktop\...` |
| `HygenlAP Ercngre.yax` | `UltrayNC Repeater.lnk` |
| `HygenlAP Freire.yax` | `UltrayNC Servers.lnk` |
| `HygenlAP Ivrrje.yax` | `UltrayNC Viewer.lnk` |
| `Pyvraq1.yax` | `Client1.lnk` |

이를 통해 Wireshark 바로가기 파일과 관련된 실행 흔적을 확인하는 예시다. 실제 분석에서는 원본 값, 디코딩 값, 사용자 SID, 시간 정보 등을 함께 기록한다.

### 1.9 레지스트리 분석 도구

- **REGA**: 레지스트리 하이브를 불러와 주요 사용자·시스템 활동 정보를 확인하는 도구
- **LastActivityView**: 시스템 활동과 실행 관련 흔적을 시간 순서로 살펴보는 도구

## 2. 웹 브라우저 포렌식

### 2.1 수집 가능한 정보

| 아티팩트 | 의미 |
| --- | --- |
| Cache | 방문 페이지에서 내려받아 로컬에 저장한 리소스 |
| History | 방문한 웹사이트 주소와 방문 기록 |
| Cookie | 웹사이트가 브라우저에 저장한 사용자·세션 관련 데이터 |
| Download | 브라우저를 통해 내려받은 파일 관련 기록 |

이 정보는 방문 사이트, 다운로드 정황, 웹 이용 시점 등을 재구성하는 데 활용할 수 있다. 캐시나 쿠키의 존재만으로 사용자의 의도나 실제 행위를 단정해서는 안 된다.

### 2.2 Internet Explorer

강의자료는 IE 9 이하와 IE 10 이상을 구분한다. IE 9 이하에서는 캐시·기록·쿠키·다운로드 정보가 여러 파일에 나뉘어 저장되며, IE 10 이상에서는 WebCache 데이터베이스 중심으로 관리되는 것으로 설명한다.

| 구분 | 자료에 기재된 위치 |
| --- | --- |
| IE 9 이하 Cache | AppData\\Local\\Microsoft\\Windows\\Temporary Internet Files\\[Content.IE](http://Content.IE)5\\ |
| IE 9 이하 History | AppData\\Local\\Microsoft\\Windows\\[History.IE](http://History.IE)5\\ |
| IE 9 이하 Cookie | AppData\\Roaming\\Microsoft\\Windows\\Cookies\\ |
| IE 9 이하 Download | AppData\\Roaming\\Microsoft\\Windows\\IEDownloadHistory\\ |
| IE 10 이상 | AppData\\Local\\Microsoft\\Windows\\WebCache\\WebCacheV\*.dat |

### 2.3 Microsoft Edge

강의자료의 Edge 항목은 Windows 10 환경의 WebCache 구조를 설명하며 다음 위치를 제시한다.

```txt
C:\Windows\System32\config\systemprofile\AppData\Local\Microsoft\Windows\WebCache
```

자료에서는 WebCacheV01.dat를 통해 Cache, History, Cookie, Download 관련 정보를 관리한다고 설명한다. Edge 버전과 구현에 따라 저장 구조가 달라질 수 있으므로 실제 대상에서 파일과 프로파일 경로를 확인해야 한다.

### 2.4 Firefox

Firefox는 프로파일별로 데이터를 저장하며, 자료에서는 SQLite 형식의 데이터베이스를 주요 분석 대상으로 제시한다.

| 아티팩트 | 자료에 기재된 위치 |
| --- | --- |
| Cache | AppData\\Local\\Mozilla\\Firefox\\Profiles\<Profile>\\Cache\\ |
| History | AppData\\Roaming\\Mozilla\\Firefox\\Profiles\<Profile>\\places.sqlite |
| Cookie | AppData\\Roaming\\Mozilla\\Firefox\\Profiles\<Profile>\\cookies.sqlite |
| Download | places.sqlite |

프로파일 디렉터리 이름은 설치 환경에 따라 다르므로 실제 사용자 프로파일을 먼저 확인한다.

### 2.5 Chrome

Chrome의 기본 프로파일 경로 예시는 다음과 같다. 여러 프로파일을 사용하는 환경에서는 Default 대신 Profile 번호 디렉터리가 사용될 수 있다.

| 아티팩트 | 위치 |
| --- | --- |
| Cache | AppData\\Local\\Google\\Chrome\\User Data\\Default\\Cache\\Cache\_Data\\ |
| History | AppData\\Local\\Google\\Chrome\\User Data\\Default\\History |
| Cookie | AppData\\Local\\Google\\Chrome\\User Data\\Default\\Network\\Cookies |
| Download 기록 | AppData\\Local\\Google\\Chrome\\User Data\\Default\\History |
| 입력 URL 관련 | AppData\\Local\\Google\\Chrome\\User Data\\Default\\Shortcuts |
| 새 탭 관련 | AppData\\Local\\Google\\Chrome\\User Data\\Default\\Top Sites |

Cache

![Windows 포렌식 실습 이미지 29](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/29.png)

C:\\Users\\User\\AppData\\Local\\Google\\Chrome\\User Data\\Default 에서 HIstroy파일을 찾는다.

![Windows 포렌식 실습 이미지 30](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/30.png)

DB Browser를 통해 해당 내용들을 확인한다.

혹은 그냥 chrome://history/로 검색

![Windows 포렌식 실습 이미지 31](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/31.png)

chrome://downloads/

![Windows 포렌식 실습 이미지 32](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/32.png)

chrome://settings/content/all 로 사이트 별 쿠키 설정 확인 

![Windows 포렌식 실습 이미지 33](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/33.png)

## 3. 휴지통(\$Recycle.Bin) 분석

### 4.1 휴지통의 구조

휴지통(`$Recycle.Bin`)은 Windows에서 사용자가 파일이나 폴더를 삭제했을 때 해당 항목을 관리하는 디렉터리다. 휴지통을 통해 삭제된 파일의 원래 이름, 원래 경로, 삭제 시점 및 파일 크기 등의 정보를 확인할 수 있다.

Windows Vista 이후 버전에서는 휴지통 내부에 사용자별 SID 디렉터리가 생성되며, 삭제된 파일은 일반적으로 `$I` 파일과 `$R` 파일 쌍으로 관리된다.

![Windows 포렌식 실습 이미지 34](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/34.png)

Windows에서 일반적인 파일 삭제는 즉시 데이터 영역을 덮어쓰는 방식이 아니라 휴지통으로 이동하는 동작일 수 있다. 휴지통은 사용자 SID별 하위 디렉터리를 사용한다.

![Windows 포렌식 실습 이미지 35](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/35.png)

### 4.2 $R 및 $I 파일

Windows 7 이후 휴지통에서 삭제된 항목은 일반적으로 짝을 이루는 메타데이터 파일과 데이터 파일로 나타난다.

- **\$R로 시작하는 파일**: 삭제된 원본 데이터에 해당한다.

![Windows 포렌식 실습 이미지 36](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/36.png)

- **\$I로 시작하는 파일**: 원본 경로, 파일 크기, 삭제 시간 등 메타데이터를 보관한다.

![Windows 포렌식 실습 이미지 37](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/37.png)

### 4.3 \$I 분석 예시

자료에 제시된 파일은 \$INS7GYR.db이며, 예시 값은 다음과 같다.

| 항목 | 확인 값 |
| --- | --- |
| 파일 크기 | 0x08F000 = 585,728 Byte |
| 삭제 시간 바이트 | 01 D1 5C 61 BA B9 15 90 |
| 자료에 기재된 변환 시간 | 2016-02-01 04:58:18 +0900 |
| 원본 경로 예시 | C:\\Users\\Charlotte\\AppData\\Roaming\\Skype... |

이 사례는 삭제된 파일의 데이터뿐 아니라 삭제 시점과 원래 위치에 대한 단서도 휴지통 메타데이터에서 얻을 수 있음을 보여준다.

## 5. 썸네일 캐시(Thumbnail Cache)

Windows 탐색기는 폴더 미리보기와 파일 썸네일을 빠르게 표시하기 위해 미리보기 이미지를 캐시에 저장한다. 원본 파일이 삭제된 뒤에도 캐시가 남아 있을 수 있으므로, 썸네일은 과거에 존재했던 이미지나 문서의 단서가 될 수 있다.

강의자료에서 제시한 Windows 7 이후의 대표 경로:

```txt
C:\Users\<User>\AppData\Local\Microsoft\Windows\Explorer
```

주요 파일:

```txt
thumbcache_*.db
```

자료는 JPEG, BMP, GIF, TIFF, DOCX, PPTX, PDF 등의 미리보기 흔적을 예로 든다. 분석 도구로 **ThumbCache Viewer**를 소개하며, 썸네일 데이터뿐 아니라 iconcache 계열 파일도 확인할 수 있다고 설명한다.

## 6. 아이콘 캐시(IconCache)

아이콘 캐시는 프로그램 및 파일 아이콘을 빠르게 표시하기 위해 저장하는 데이터다. 강의자료에서는 다음과 같은 분석 단서를 제시한다.

- 외부 저장장치 및 광학 드라이브 사용 흔적
- 안티 포렌식 도구 사용 정황
- 악성코드 또는 프로그램 실행 관련 흔적
- 프로그램이 삭제된 뒤에도 남아 있을 수 있는 아이콘 정보

자료에 기재된 경로:

```txt
C:\Users\<User>\AppData\Local
C:\Users\<User>\AppData\Local\Microsoft\Windows\Explorer
```

분석 도구는 **IconCacheViewer v1.0.1**이며, IconCache.db 파일을 확인하는 예시가 제시되어 있다. 아이콘 캐시만으로 프로그램 실행을 확정하지 말고 Prefetch, UserAssist, 이벤트 로그 등 다른 흔적과 교차 검증해야 한다.

## 7. Windows 이벤트 로그

이벤트 로그는 운영체제와 응용프로그램에서 발생한 이벤트를 시간 정보와 함께 기록한다. 강의자료는 다음 로그 범주를 소개한다.

- Application
- Security
- Setup
- System

기본 저장 위치:

```txt
C:\Windows\System32\winevt\Logs
```

이벤트 로그는 계정 로그인, 시스템 시작·종료, 서비스 및 응용프로그램 동작 등 사건 타임라인을 구성할 때 활용한다. 로그의 시간대와 이벤트 생성 주체를 확인하고, 관련 레지스트리·파일시스템 흔적과 비교해 해석한다.

## 8. 분석 시 유의사항

1. **원본 보존**: 원본 디스크와 하이브, 데이터베이스를 직접 수정하지 않는다. 가능한 경우 이미징 후 작업 복사본에서 분석한다.
2. **시간대 확인**: 레지스트리·파일시스템·브라우저·이벤트 로그의 시간 기준이 다를 수 있으므로 UTC와 로컬 시간대 변환을 명확히 기록한다.
3. **운영체제 및 프로그램 버전 확인**: 레지스트리 키와 브라우저 저장 경로는 Windows 및 브라우저 버전에 따라 달라진다.
4. **사용자 SID 매핑**: 사용자별 흔적은 SID와 프로파일 디렉터리를 연결해 해석한다.
5. **교차 검증**: 단일 아티팩트만으로 실행·접속·삭제 행위를 확정하지 않는다.
6. **수집 범위 기록**: 수집한 파일 경로, 해시값, 도구 버전, 분석 시각, 추출 방법을 함께 기록한다.

## 9. 실습 자료 이미지 배치

아래 위치에 PDF의 해당 페이지 캡처를 첨부하면 본문 설명과 시각 자료를 연결할 수 있다. Notion에서 각 항목 아래에 이미지 블록으로 추가한다.

| 본문 위치 | 원본 PDF 페이지 | 권장 캡션 |
| --- | --- | --- |
| 레지스트리 Root Key 구성 | 4 | Windows Registry의 다섯 Root Key |
| 하이브 수집 | 6 | hivelist에서 연결된 하이브 경로 확인 |
| ROT13 디코딩 | 17 | UserAssist 값의 ROT13 인코딩과 복원 결과 |
| REGA | 18 | REGA 레지스트리 분석 화면 |
| LastActivityView | 19 | 시스템 활동 흔적의 시간순 표시 |
| IE WebCache | 22 | IE 버전에 따른 브라우저 아티팩트 저장 위치 |
| IE10Analyzer | 24 | WebCache 데이터 분석 도구 |
| Chrome 아티팩트 | 26 | Chrome 프로파일 내 Cache·History·Cookie 경로 |
| SQLite Browser | 27 | Chrome History 데이터베이스 조회 |
| $MFT 및 $LogFile | 29 | FTK Imager에서 NTFS 메타데이터 파일 확인 |
| 사용자별 휴지통 | 32 | \$Recycle.Bin의 SID별 디렉터리 |
| \$I 메타데이터 구조 | 33 | 삭제 시간·파일 크기·원본 경로 필드 |
| \$I 실제 분석 사례 | 34 | Hex 값에서 삭제 시간과 원본 경로 확인 |
| 썸네일 캐시 | 36–37 | ThumbCache 파일 및 분석 도구 |
| 아이콘 캐시 | 39–40 | IconCache 파일과 IconCacheViewer |
| 이벤트 로그 | 42 | Windows 이벤트 로그 저장 위치 |

## 참고 자료

- 원본: 윈도우 포렌식.pdf (총 42페이지, 제공된 강의자료)
- 본문은 원본의 구성과 핵심 경로·도구를 기준으로 정리했다. 원본에서 오래된 Windows 및 브라우저 버전을 기준으로 제시한 경로는 최신 환경에 그대로 적용되지 않을 수 있다.

---

## 10. 레지스트리 분석 실습

### 10.1 레지스트리 분석 예제 1 — REGA로 현재 시스템 분석

**사용 도구:** REGA

**실습 절차**

1. REGA를 실행한다.
2. `파일 → 레지스트리 분석`을 선택한다.
3. 시간대를 `서울`로 설정한다.
4. 분석 항목을 선택한다.
5. 결과 저장 위치로 `실습-1` 폴더를 지정한다.
6. 분석을 시작하고 결과를 확인한다.

![Windows 포렌식 실습 이미지 38](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/38.png)

> **\[PLACEHOLDER — REGA 실행 및 분석 설정 화면\]**

REGA의 분석 메뉴, 시간대(서울), 분석 항목 및 결과 저장 폴더 설정 화면을 첨부한다.

#### 분석 질문 및 결과 기록

| 번호 | 분석 질문 | 결과 입력 |
| --- | --- | --- |
| 1 | 시스템 사용자 계정은 무엇이며 최근 로그인 날짜·시간은? | \[PLACEHOLDER: 계정 / 로그인 시각\] |
| 2 | Windows 버전, 제품 ID, 설치 날짜·시간은? | \[PLACEHOLDER: 버전 / 제품 ID / 설치 시각\] |
| 3 | 컴퓨터 이름은? (힌트: computername) | \[PLACEHOLDER: 컴퓨터 이름\] |
| 4 | 시스템 타임존은? (힌트: timezone) | \[PLACEHOLDER: 타임존\] |
| 5 | 탐색기에서 검색한 키워드는? | \[PLACEHOLDER: 검색 키워드 목록\] |
| 6 | IP 주소, 서브넷 마스크, 기본 게이트웨이는? | \[PLACEHOLDER: 네트워크 설정\] |
| 7 | DNS 서버와 DHCP 서버 IP 주소는? | \[PLACEHOLDER: DNS / DHCP 주소\] |
| 8 | 시스템 기본 브라우저는? | \[PLACEHOLDER: 브라우저 및 실행 명령\] |
| 9 | 브라우저 기본 메인 페이지는? | \[PLACEHOLDER: 시작 페이지 URL\] |
| 10 | 사용자가 IE에 입력한 URL 주소는? | \[PLACEHOLDER: URL 목록\] |
| 11 | 최근 실행한 파일은? | \[PLACEHOLDER: 파일명 / 경로 / 관련 시각\] |
| 12 | 최근 실행한 한글·MS Office·PDF 문서는? | \[PLACEHOLDER: 문서명 / 경로 / 프로그램\] |
| 13 | 최근 설치된 응용프로그램은? | \[PLACEHOLDER: 프로그램명 / 설치 정보\] |
| 14 | Windows 실행(Win+R)에서 실행한 명령어는? | \[PLACEHOLDER: 명령어 목록\] |
| 15 | ShellBag에서 확인되는 접근 폴더는? | \[PLACEHOLDER: 폴더 경로 및 확인 내용\] |
| 16 | 위 질문별로 확인한 레지스트리 키를 정리한다. | \[PLACEHOLDER: 레지스트리 키 정리표\] |

1. 시스템 사용자 계정은 무엇이며 최근에 로그인한 날짜/시간은 어떻게 되는가?

![Windows 포렌식 실습 이미지 39](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/39.png)

2. 시스템 윈도우 버전, 제품 ID, 설치 날짜/시간은 어떻게 되는가?

![Windows 포렌식 실습 이미지 40](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/40.png)

3. 컴퓨터 이름은 무엇인가?

![Windows 포렌식 실습 이미지 41](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/41.png)

4. 시스템의 타임존은 무엇인가?

![Windows 포렌식 실습 이미지 42](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/42.png)

⑤ 탐색기에서 검색한 키워드들은 무엇인가?

![Windows 포렌식 실습 이미지 43](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/43.png)

⑥ 시스템 IP 주소, 서브넷 마스크, 기본 게이트웨이 IP 주소는 어떻게 되는가?

⑦ DNS 서버, DHCP 서버 IP 주소는 어떻게 되는가?

![Windows 포렌식 실습 이미지 44](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/44.png)

⑧ 시스템의 기본 브라우저는 무엇인가?

![Windows 포렌식 실습 이미지 45](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/45.png)

⑨ 브라우저 기본 메인 페이지는 무엇인가?

\[힌트\] HKEY\_USERS\\NTUSER\\Software\\Microsoft\\Internet Explorer\\Main

![Windows 포렌식 실습 이미지 46](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/46.png)

⑩ 시스템 사용자가 IE에 입력한 URL 주소는 무엇이며 몇개인가?

⑪ 최근에 실행한 파일은 무엇인가?

![Windows 포렌식 실습 이미지 47](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/47.png)

⑫ 최근에 실행한 문서 관련 파일(한글, MS 오피스, PDF)은 무엇인가?

![Windows 포렌식 실습 이미지 48](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/48.png)

![Windows 포렌식 실습 이미지 49](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/49.png)

PDF는 'HKEY\_CURRENT\_USER\\Software\\Adobe\\Acrobat Reader\\11.0\\AVGeneral\\cRecentFiles'으로 이동해서 확인

⑬ 최근에 설치된 응용프로그램은 무엇인가?

![Windows 포렌식 실습 이미지 50](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/50.png)

⑭ 윈도우 '실행'에서 실행한 명령어는 무엇인가?

![Windows 포렌식 실습 이미지 51](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/51.png)

⑮ ShellBag 정보를 확인하여 접근한 폴더 내용을 확인한다.

![Windows 포렌식 실습 이미지 52](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/52.png)

### 10.2 레지스트리 분석 예제 2 — 하이브 파일 수집 후 분석

#### 수집 절차

1. REGA를 실행한다.
2. `파일 → 레지스트리 파일 수집`을 선택한다.
3. `현재 시스템 레지스트리 수집`을 선택한다.
4. 저장 폴더로 `실습-2`를 지정하고 확인한다.
5. 수집 완료 후 `실습-2` 폴더에서 하이브 파일이 생성되었는지 확인한다.
6. 수집한 하이브 파일을 REGA에서 불러와 분석한다.

![Windows 포렌식 실습 이미지 53](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/53.png)

① 시스템 사용자 계정은 무엇이며 최근에 로그인한 날짜/시간은 어떻게 되는가?

![Windows 포렌식 실습 이미지 54](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/54.png)

Administrator, SID 500, 최근 로그인한 날짜 2020-10-16 11:44:55

② 시스템 윈도우 버전, 제품 ID, 설치 날짜/시간은 어떻게 되는가?

![Windows 포렌식 실습 이미지 55](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/55.png)

WIndows 10 Pro, Product-ID 00331-10000-00001-AA-158

설치 날짜 202-10-16 11:45:55 Fri 

③ 컴퓨터 이름은 무엇인가?

![Windows 포렌식 실습 이미지 56](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/56.png)

mnmsrvc

④ 시스템의 타임존은 무엇인가?

![Windows 포렌식 실습 이미지 57](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/57.png)

korea Standard Time

⑤ 탐색기에서 검색한 키워드들은 무엇인가?

![Windows 포렌식 실습 이미지 58](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/58.png)

⑥ 시스템 IP 주소, 서브넷 마스크, 기본 게이트웨이 IP 주소는 어떻게 되는가?

```c++
SYSTEM
 └─ ControlSet001
     └─ Services
         └─ Tcpip
             └─ Parameters
                 └─ Interfaces
```

![Windows 포렌식 실습 이미지 59](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/59.png)

시스템 IP: 192.168.10.50

subnet IP: 255.255.255.0

Default Gateway: 192.168.10.1

⑦ DNS 서버, DHCP 서버 IP 주소는 어떻게 되는가?

DNS Server: 168.126.63.1, 2

DHCP Server IP:  192.168.10.1

⑧ 시스템의 기본 브라우저는 무엇인가?

ChromeHTML

![Windows 포렌식 실습 이미지 60](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/60.png)

⑨ 브라우저 기본 메인 페이지는 무엇인가?

HKEY\_CURRENT\_USER\\Software\\Microsoft\\Internet Explorer\\Main

![Windows 포렌식 실습 이미지 61](/assets/images/posts/2026-12-22-windows-forensics-registry-browser-ntfs-artifacts/61.png)

###
