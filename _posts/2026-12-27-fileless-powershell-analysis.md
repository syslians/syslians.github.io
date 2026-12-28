---
layout: post
title: "파일리스 파워쉘 악성코드 분석"
date: 2026-12-27 10:30:00 +0900
categories: [Reversing, Network, OS]
tags: [Windows 7, PowerShell, Fileless, Reverse TCP, Poweliks, SysAnalyzer, Registry, Persistence]
---

## 1. 실습 개요

이번 실습에서는 PowerShell을 이용한 악성 행위 중 파일 다운로드와 자동 실행, Run 레지스트리 지속성, Reverse TCP 통신, Poweliks 계열의 파일리스 실행 특성을 구분해 관찰한다.

분석 대상은 Windows 7이며, Kali Linux를 네트워크 분석 및 리스너 시스템으로 사용한다. SysAnalyzer와 레지스트리 모니터링 도구를 통해 실행 전후의 시스템 변화를 비교하고, HTTP 요청·레지스트리 변경·프로세스 및 네트워크 흔적을 근거로 행위를 정리한다.

> **분석 범위 및 안전성:** 이 글은 격리된 실습 환경에서 관찰한 행위와 증거를 기록한다. 공개 게시물에서는 역방향 셸, 원격 페이로드 실행, Poweliks 지속성 등록에 직접 사용할 수 있는 명령과 스크립트 본문을 재현하지 않는다. 원본 화면에 포함된 실행 명령과 스크립트 본문은 이미지에서도 비식별·비공개 처리했다. 필요한 부분은 동작 설명과 관찰 지표로 대체했다.

## 2. 실습 환경

| 구분 | 환경 / 값 |
| --- | --- |
| 분석 대상 | Windows 7 |
| 공격·분석 시스템 | Kali Linux |
| 파일 제공 서버 | 192.168.2.182 |
| 다운로드 대상 | http://192.168.2.182/updater.exe |
| 분석 도구 | SysAnalyzer, Regedit, Process Explorer, RegMonitor 등 |
| 네트워크 | 격리된 실습 네트워크 |

## 3. PowerShell-4.bat — Startup 폴더 자동 실행

### 3.1 행위 개요

PowerShell-4.bat은 원격 서버의 실행 파일을 요청하고, 응답 파일을 Windows 사용자 Startup 폴더에 Security.exe라는 이름으로 저장하도록 구성된 실습 샘플이다. Startup 폴더에 실행 파일이 생성되면 사용자가 로그인할 때 해당 파일이 자동 실행될 수 있으므로, 다운로드 행위와 자동 시작 등록을 함께 확인해야 한다.

| 항목 | 관찰 대상 |
| --- | --- |
| 샘플 | PowerShell-4.bat |
| 요청 URL | http://192.168.2.182/updater.exe |
| 저장 파일명 | Security.exe |
| 저장 위치 | %APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup\ |
| 지속성 방식 | Startup 폴더 기반 자동 실행 |

![PowerShell-4 Startup 폴더 분석 화면](/assets/images/posts/2026-12-27-fileless-powershell-analysis/01-startup-folder-source.svg)

### 3.2 확인할 증거

- HTTP 요청 및 응답에서 다운로드가 실제로 완료되었는지 확인한다.
- Startup 폴더에 Security.exe가 생성되었는지, 파일 생성 시각과 해시가 무엇인지 기록한다.
- 로그인 전후 프로세스 목록을 비교해 자동 실행 여부를 검증한다.
- 파일명만으로 정상 프로그램 또는 악성 파일 여부를 판단하지 않는다.

## 4. PowerShell-5.bat — Run 레지스트리 지속성

### 4.1 행위 개요

PowerShell-5.bat은 파일 다운로드 행위와 함께 Windows Run 레지스트리 위치에 자동 실행 항목을 등록하는 실습 샘플이다. 원문에 기록된 값 이름은 MailService이다.

| 항목 | 값 |
| --- | --- |
| 샘플 | PowerShell-5.bat |
| 등록 위치 | HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run |
| 값 이름 | MailService |
| 값 데이터 | 원본 실습 화면에서 확인한 실제 데이터 기준으로 기록 |
| 목적 | 사용자 로그온 시 등록된 명령 실행 |

![PowerShell-5 Run 레지스트리 분석 화면](/assets/images/posts/2026-12-27-fileless-powershell-analysis/02-run-registry-source.svg)

### 4.2 분석 포인트

Run 키 등록은 정상 소프트웨어에서도 사용될 수 있으므로, 키의 존재만으로 악성 여부를 확정하지 않는다. 값 데이터가 가리키는 실행 파일의 위치, 서명, 해시, 프로세스 생성 관계와 등록 시점을 함께 확인해야 한다.

## 5. PowerShell-6.bat — 파일리스 Reverse TCP 행위

### 5.1 통신 구조

이 샘플은 PowerShell 스크립트가 원격 스크립트 리소스를 가져와 실행하는 형태와, 대상 시스템에서 외부 리스너 방향으로 TCP 연결을 시작하는 Reverse TCP 구조를 분석하기 위한 실습이다.

Reverse TCP는 대상 시스템이 리스너 측으로 먼저 연결을 요청한다. 따라서 방화벽 및 네트워크 로그에서는 외부에서 대상 시스템으로 들어오는 연결만 찾는 것이 아니라, 대상에서 리스너로 나가는 연결도 확인해야 한다.

| 구성 요소 | 역할 |
| --- | --- |
| Windows 7 | 연결을 시작하는 분석 대상 |
| PowerShell | 스크립트 실행 및 통신 관련 프로세스 |
| Kali Linux | 연결 대기 및 세션 관찰 시스템 |
| TCP | 대상에서 리스너 방향으로 생성되는 연결 |

### 5.2 리스너 상태 확인

Kali 측에서는 실습용 리스너가 연결을 기다리는 상태인지 확인한다. 공개 문서에는 세션을 생성하거나 원격 명령을 실행하는 구체적인 핸들러 설정 및 페이로드 명령은 포함하지 않는다.

![Kali 측 Reverse TCP 리스너 화면](/assets/images/posts/2026-12-27-fileless-powershell-analysis/03-reverse-tcp-listener-source.svg)

### 5.3 연결 결과 확인

Windows 7에서 샘플 실행 이후 Kali 측에 TCP 연결이 나타나는지 확인한다. 연결이 관찰되면 시각, 출발지·목적지 주소와 포트, 연결을 생성한 프로세스 정보를 함께 기록한다.

![Reverse TCP 연결 관찰 화면](/assets/images/posts/2026-12-27-fileless-powershell-analysis/04-reverse-tcp-session-source.svg)

파일리스라는 표현은 실행 파일이 디스크에 남지 않는다는 의미로 사용되지만, 스크립트 파일 다운로드나 로그·임시 파일까지 전혀 생성되지 않는다는 뜻은 아니다. 실제 분석에서는 디스크 아티팩트와 메모리 내 실행 흔적을 각각 확인해야 한다.

## 6. PowerShell-7.bat — Poweliks 계열 파일리스 행위 분석

### 6.1 분석 개요

Poweliks는 일반적인 실행 파일 대신 레지스트리에 저장된 데이터와 스크립트 실행 경로를 이용해 동작하는 파일리스 악성코드 계열로 알려져 있다. 이 실습에서는 PowerShell-7.bat 실행 전후의 HTTP 통신과 레지스트리 변경을 SysAnalyzer로 관찰하고, Run 경로에 저장된 데이터의 형식과 실행 흐름을 확인한다.

단, 레지스트리에 스크립트 형태의 데이터가 존재한다는 사실만으로 해당 샘플을 Poweliks로 확정할 수는 없다. 데이터의 구조, 실행 방식, 후속 행위가 함께 확인되어야 한다.

### 6.2 HTTP 요청 및 응답 확인

SysAnalyzer의 HTTP 로그에서 원격 스크립트 리소스에 대한 요청과 응답을 확인한다. 요청 성공 여부, 응답 크기, 응답 시각, 대상 프로세스를 기록하고, 다운로드한 스크립트의 실제 내용은 격리된 분석 환경에서 별도로 보관한다.

![SysAnalyzer HTTP 로그](/assets/images/posts/2026-12-27-fileless-powershell-analysis/05-poweliks-http-log-source.svg)

관찰 결과는 원격 리소스 요청과 응답이 발생했다는 네트워크 증거다. 이 기록만으로 응답 스크립트가 모두 실행되었거나 특정 페이로드가 성공했다고 단정해서는 안 된다.

### 6.3 레지스트리 변경 확인

RegMonitor에서 실행 전후 레지스트리 변경 내역을 비교한다. 원문 실습 기록에는 다음 Run 경로에서 새 값이 설정되는 현상이 기록되어 있다.

**HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Run**

![RegMonitor 레지스트리 변경 화면](/assets/images/posts/2026-12-27-fileless-powershell-analysis/06-poweliks-registry-monitor-source.svg)

값 이름이 비정상 문자 또는 예상하지 못한 형태로 표시될 수 있으므로, 화면에 보이는 문자열을 임의로 보정하지 말고 원본 레지스트리 데이터와 값 형식을 보존해야 한다.

### 6.4 Run 항목 및 저장 데이터 확인

샘플을 다시 실행한 뒤 Run 경로에 항목이 등록되었는지 확인하고, 값 이름·형식·데이터 길이·수정 시각을 기록한다. 해당 데이터가 인코딩된 스크립트인지 판단하려면 원본 바이트와 인코딩 방식을 확인해야 한다.

![Run 레지스트리 항목 확인](/assets/images/posts/2026-12-27-fileless-powershell-analysis/07-poweliks-run-entry-source.svg)

![레지스트리에 저장된 스크립트 데이터 확인](/assets/images/posts/2026-12-27-fileless-powershell-analysis/08-poweliks-script-value-source.svg)

원문에는 레지스트리 값에서 데이터를 읽어 디코딩한 뒤 스크립트 실행으로 이어지는 형태가 관찰되어 있다. 공개 게시물에서는 해당 실행 로더와 페이로드를 복원할 수 있는 코드는 제외하고, 분석 시 확인해야 할 구조만 정리한다.

- 레지스트리 값의 이름과 형식(REG_SZ, REG_EXPAND_SZ 등)
- 데이터 길이와 인코딩 특성
- Base64 등 인코딩 여부와 디코딩 후 데이터의 문자 인코딩
- PowerShell 프로세스의 명령줄 및 부모 프로세스
- 재부팅 또는 로그온 이후 동일 항목이 다시 실행되는지 여부

## 7. 샘플별 행위 비교

| 샘플 | 핵심 행위 | 지속성 / 실행 지점 | 주요 증거 |
| --- | --- | --- | --- |
| PowerShell-4.bat | 실행 파일 다운로드 | Startup 폴더 | HTTP 로그, 파일 생성, 로그인 후 프로세스 |
| PowerShell-5.bat | 다운로드 및 Run 값 등록 | HKLM Run / MailService | 레지스트리 전후 비교, 값 데이터, 프로세스 |
| PowerShell-6.bat | PowerShell 기반 Reverse TCP 통신 | 네트워크 세션 | 리스너 상태, TCP 연결, 프로세스 연관성 |
| PowerShell-7.bat | 원격 스크립트 요청 및 레지스트리 데이터 기반 실행 | HKLM Run 경로 | HTTP 로그, RegMonitor, 레지스트리 데이터 |

## 8. IOC 및 탐지 관점

| 구분 | 관찰 지표 | 분석 시 주의점 |
| --- | --- | --- |
| 네트워크 | 192.168.2.182에 대한 HTTP 요청 | 실습 서버 주소이므로 실제 환경의 IOC와 구분 |
| 파일 | Startup 경로의 Security.exe | 파일명 대신 해시·서명·경로를 함께 확인 |
| 레지스트리 | HKLM Run의 MailService 또는 비정상 값 | 등록 주체와 값 데이터를 확인 |
| 프로세스 | PowerShell 실행 및 후속 프로세스 | 부모·자식 관계와 명령줄을 확인 |
| 네트워크 세션 | 대상에서 리스너로 향하는 TCP 연결 | 시간대와 프로세스 소켓 정보를 상호 대조 |
| 스크립트 데이터 | 레지스트리 내 인코딩된 데이터 | 인코딩 자체가 악성의 증거는 아님 |

## 9. 분석 결론

이번 실습에서는 PowerShell을 이용한 파일 다운로드와 Startup 폴더 자동 실행, Run 레지스트리 기반 지속성, Reverse TCP 통신, 레지스트리 데이터 기반 파일리스 실행 특성을 각각 구분해 살펴보았다.

핵심은 **실행 방식 하나만으로 악성 여부를 판단하지 않고 여러 증거를 연결하는 것**이다. HTTP 요청은 원격 리소스 접근을, 파일 생성 기록은 디스크 변경을, Run 키는 자동 실행 설정을, TCP 연결은 네트워크 통신을 보여준다. SysAnalyzer와 레지스트리 모니터링 결과를 프로세스·파일·네트워크 로그와 대조해야 행위의 전체 흐름을 설명할 수 있다.

Poweliks 계열 여부 역시 레지스트리 기반 저장 방식만으로 단정하지 않는다. 스크립트 데이터의 구조와 실행 흐름, 지속성, 후속 행위를 함께 확인한 뒤 결론을 내려야 한다.

## 10. 원본 및 참고 자료

원문에서 확인되는 PowerShell 다운로드·Startup 자동 실행, Run 키 등록, Reverse TCP 및 Poweliks 분석 항목을 각 절에 반영했다. 공개 배포본에서는 재현 가능한 다운로드 실행·원격 셸·지속성 등록·스크립트 로더 코드를 마스킹하고, 행위 설명과 관찰 증거는 유지한다.


- [원본 Notion 분석 문서](https://app.notion.com/p/443aa16a5aa4816cb000f2ebe80b64df)
- [MITRE ATT&CK – PowerShell (T1059.001)](https://attack.mitre.org/techniques/T1059/001/)
- [MITRE ATT&CK – Registry Run Keys / Startup Folder (T1547.001)](https://attack.mitre.org/techniques/T1547/001/)
