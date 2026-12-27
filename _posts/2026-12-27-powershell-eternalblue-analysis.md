---
layout: post
title: "Metasploit 기반 Windows 7 PowerShell 역방향 셸과 EternalBlue(MS17-010) 분석"
date: 2026-12-27 10:00:00 +0900
categories: [Network, Reversing, OS]
tags: [Windows 7, PowerShell, Reverse TCP, Metasploit, EternalBlue, MS17-010, SMBv1, Persistence]
---

## 1. 실습 개요

이번 실습에서는 원격 시스템의 통신 경로를 구성하는 **Reverse TCP(역방향 TCP 연결)**와 **PowerShell 기반 역방향 셸(Reverse Shell)**의 동작 원리를 확인하고, Windows SMBv1 서비스의 보안 취약점인 **EternalBlue(MS17-010)**를 별도의 실습 경로로 살펴본다.

**Reverse TCP**는 대상 시스템이 외부의 특정 IP 주소와 포트로 TCP 연결을 먼저 요청하는 방식이다. 대상에서 공격자 측 리스너로 연결이 시작되므로, 외부에서 대상 시스템으로 직접 접속하는 일반적인 연결과 방향이 다르다.

**PowerShell 역방향 셸**은 Windows에 기본 탑재된 PowerShell을 이용해 TCP 연결을 구성하고, 연결된 스트림과 명령 셸의 표준 입출력을 중계하는 방식이다. 이번 기록에서는 PowerShell이 TCP 통신을 담당하고 자식 `cmd.exe`가 실제 명령 처리를 수행하는 구조를 확인했다.

**EternalBlue(MS17-010)**는 Windows SMBv1 구현의 취약점을 악용해 원격 코드 실행을 유발할 수 있는 공격 기법이다. MS17-010은 관련 취약점을 해결하기 위해 배포된 보안 업데이트이며, 대표적인 취약점으로 CVE-2017-0144가 알려져 있다. 이는 PowerShell 역방향 셸 자체가 아니라, 취약한 SMB 서비스를 초기 침투 경로로 삼는 별도의 취약점 악용 경로다.

이번 문서에서는 다운로드 및 실행 흔적, 레지스트리 Run 키를 이용한 지속성, Reverse TCP 세션, EternalBlue 실습 기록을 구분해 정리한다.

## 2. 실습 환경

| 구분 | 관찰된 값 |
| --- | --- |
| 공격/리스너 시스템 | Kali Linux |
| Kali 주소 | 192.168.2.50 |
| 대상 시스템 | Windows 7 Ultimate |
| 대상 주소 | 192.168.2.181 |
| 역방향 TCP 포트 | 4444 |
| 대상 OS 빌드 | 7601, Service Pack 1 |
| 주요 도구 | Metasploit, Regshot, Process Explorer, Wireshark, SysAnalyzer, HFS |

## 3. 전체 실습 흐름

![Windows 7 악성코드 실습 흐름 분석](/assets/images/posts/2026-12-27-powershell-eternalblue-analysis/lab-flow.svg)

위 도식은 Notion 실습 기록에 등장하는 세 가지 흐름을 구분한 것이다.

1. PowerShell 배치 파일을 통한 파일 다운로드 및 실행, Run 키 등록과 재부팅 후 실행 확인
2. PowerShell을 이용한 Reverse TCP 연결과 원격 명령 셸 세션
3. SMBv1 MS17-010(EternalBlue) 취약점에 대한 별도 실습

## 4. PowerShell을 이용한 파일 다운로드 및 실행

### 4.1 다운로드 동작

첫 번째 배치 파일 기록에서는 PowerShell의 `System.Net.WebClient`를 이용해 배포 서버에서 실행 파일을 요청하고, 대상 시스템의 `C:\putty.exe` 경로에 저장한 뒤 실행하는 동작을 확인했다.

- 요청 서버: `192.168.2.182`
- 요청 파일: `updater.exe`
- 대상 저장 경로: `C:\putty.exe`

파일 이름은 정상 프로그램인 PuTTY를 연상시키지만, 이름만으로 실제 파일의 정체나 안전성을 판단해서는 안 된다. 분석 시에는 해시, 디지털 서명, PE 메타데이터와 파일 생성 시각을 함께 확인해야 한다.

### 4.2 프로세스 및 네트워크 흔적

Process Explorer에서는 배치 파일 실행 이후의 프로세스 동작을 관찰했다. Wireshark 기록에는 원격 서버에 대한 HTTP 요청과 파일 다운로드 과정이 나타나며, SysAnalyzer의 `debug.log`와 `dirwatch.log`는 실행 및 파일 시스템 변경을 교차 확인하는 자료로 사용했다.

| 관찰 지점 | 확인 내용 | 분석 의미 |
| --- | --- | --- |
| Wireshark | HTTP GET 요청 및 응답 | 파일 다운로드 통신 |
| SysAnalyzer debug.log | 다운로드 파일 실행 흔적 | 프로세스 실행 행위 |
| SysAnalyzer dirwatch.log | `C:\putty.exe` 생성 흔적 | 파일 시스템 변경 |
| Process Explorer | `putty.exe` 프로세스 | 실행 상태 및 프로세스 관계 |

## 5. Regshot을 이용한 레지스트리 변경 분석

두 번째 배치 파일 실행 전후로 Regshot 스냅샷을 비교해 레지스트리 변경 사항을 확인했다. 실습 기록에서는 다음 Run 경로에 `Malservice` 값이 생성된 것을 확인했다.

```text
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
```

해당 값은 로그인 시 PowerShell과 COM 기반 실행 경로를 거쳐 `C:\putty.exe`를 실행하도록 구성되어 있었다. Windows의 Run 키는 사용자 로그온 과정에서 등록된 프로그램을 실행하는 자동 시작 위치다.

이 행위는 MITRE ATT&CK의 [T1547.001 – Registry Run Keys / Startup Folder](https://attack.mitre.org/techniques/T1547/001/)와 연관된다.

Regshot 결과를 해석할 때는 실습 도구 자체가 생성한 항목과 대상 행위가 생성한 항목을 구분해야 한다. 예를 들어 기록에 나타난 `LEGACY_PROCEXP152`는 Process Explorer 관련 드라이버 흔적일 수 있으므로, 악성 행위로 단정하지 않고 별도 검증 대상으로 분류한다.

## 6. 재부팅 이후 지속성 확인

Windows를 재시작한 뒤 Process Explorer에서 `putty.exe`가 다시 실행된 것을 관찰했다. 이는 Run 키에 등록된 자동 실행 설정과 일치하는 결과다.

다만 재부팅 이후 프로세스가 나타났다는 사실만으로 모든 실행 인과관계가 입증되는 것은 아니다. 확정적인 분석을 위해서는 다음 항목을 함께 대조해야 한다.

- Run 키의 값 이름, 데이터, 마지막 수정 시각
- 프로세스 생성 시각, PID, PPID 및 전체 명령줄
- `C:\putty.exe`의 SHA-256 해시와 디지털 서명
- 재부팅 전후 Regshot 비교 결과

## 7. PowerShell Reverse TCP 역방향 셸

### 7.1 통신 구조

실습 기록의 PowerShell 스크립트는 `System.Net.Sockets.TcpClient`를 이용해 Kali의 리스너에 TCP 연결을 요청한다. 연결 이후 PowerShell은 `cmd.exe`를 자식 프로세스로 시작하고, 표준 입력과 표준 출력을 TCP 스트림과 연결해 명령과 결과를 중계한다.

| 구성 요소 | 역할 |
| --- | --- |
| Windows 7 | 역방향 연결을 시작하는 대상 |
| PowerShell | TCP 연결 및 스트림 입출력 중계 |
| `cmd.exe` | 실제 명령 실행 |
| Kali Linux | Metasploit 리스너 |
| `192.168.2.50:4444` | 연결 대상 주소와 포트 |

### 7.2 세션 확인

Kali 측 Metasploit 핸들러는 대상의 연결을 기다리고, Windows 7에서 배치 파일이 실행된 뒤 역방향 TCP 세션이 수립되는 것을 확인했다.

중요한 점은 연결 방향이다. 이 실습에서는 Windows 7이 Kali의 `192.168.2.50:4444`로 연결을 시작한다. 따라서 네트워크 분석에서는 대상에서 외부로 향하는 TCP 연결과 해당 연결의 프로세스 연관성을 확인해야 한다.

PowerShell 실행 행위는 MITRE ATT&CK의 [T1059.001 – PowerShell](https://attack.mitre.org/techniques/T1059/001/)과 관련된다.

## 8. SMB 취약점 MS17-010(EternalBlue) 별도 실습

### 8.1 취약점 개요

EternalBlue는 Windows SMBv1의 취약점을 악용해 원격 코드 실행을 유발할 수 있는 공격 기법이다. SMB(Server Message Block)는 네트워크를 통한 파일 및 프린터 공유 등에 사용되는 프로토콜이다. MS17-010 보안 업데이트는 SMBv1의 여러 취약점을 해결하기 위해 배포되었다.

대표적인 관련 취약점인 CVE-2017-0144는 인증되지 않은 원격 공격자가 특수하게 조작된 SMB 패킷을 통해 취약한 시스템에서 코드를 실행할 수 있는 취약점으로 알려져 있다.

EternalBlue는 2017년 공개된 뒤 WannaCry 랜섬웨어 확산과 연관되며 널리 알려졌다. 취약점 악용 경로와 이후 실행되는 페이로드 또는 원격 셸은 서로 구분해서 분석해야 한다.

### 8.2 실습 기록과 관찰 범위

Notion 원본에는 Kali Linux의 Metasploit에서 MS17-010 관련 실습 모듈을 사용하고 Windows 7 대상에 대해 취약점 악용을 시도한 화면이 기록되어 있다. 이후 별도 화면에서는 세션 및 후속 PowerShell 실행, `putty.exe` 프로세스, Run 키 등록과 재부팅 이후 실행 여부를 관찰했다.

이 구간은 앞서 다룬 PowerShell Reverse TCP 준비 과정과 구분해야 한다. EternalBlue는 SMBv1 취약점을 이용하는 침투 경로이고, Reverse TCP는 대상에서 리스너로 연결을 생성하는 통신 방식이다. 하나가 다른 하나를 의미하지 않는다.

## 9. 보안 관점의 탐지 포인트

| 관찰 지점 | 확인할 흔적 | 분석 의미 |
| --- | --- | --- |
| 레지스트리 | HKLM의 CurrentVersion\Run, 값 이름 Malservice | 로그인 자동 실행 지속성 |
| 파일 시스템 | `C:\putty.exe` | 실행 파일 생성·배치 여부 |
| 프로세스 | `cmd.exe`, `powershell.exe`, `putty.exe` | 비정상적인 부모-자식 프로세스 관계 |
| PowerShell | 숨김 실행 및 프로필 미로드 옵션 | 비대화형 스크립트 실행 가능성 |
| 네트워크 | 대상에서 `192.168.2.50:4444`로 향하는 TCP 연결 | 역방향 셸 통신 흔적 |
| SMB | SMBv1 사용 여부 및 MS17-010 패치 상태 | 취약한 서비스 노출 여부 |
| 재부팅 이후 | 로그인 뒤 `putty.exe` 재등장 | Run 키 기반 지속성 여부 |

실제 침해사고 분석에서는 프로세스 명칭만으로 악성 여부를 판단하지 않는다. 프로세스 경로, 해시, 서명, 명령줄, 부모 프로세스, 네트워크 연결과 레지스트리 변경을 함께 수집해야 한다.

## 10. 정리

이번 실습에서 확인한 핵심은 다음과 같다.

1. **파일 다운로드 및 실행:** PowerShell이 원격 서버에서 파일을 받아 `C:\putty.exe`로 저장하고 실행하는 흐름을 관찰했다.
2. **레지스트리 기반 지속성:** HKLM Run 키의 `Malservice` 값이 로그인 시 실행되도록 등록된 것을 Regshot과 레지스트리 편집기에서 확인했다.
3. **재부팅 이후 실행:** 재시작 후 Process Explorer에서 `putty.exe`가 다시 나타나는 것을 관찰했다.
4. **PowerShell Reverse TCP:** Windows 7에서 시작된 TCP 연결이 Kali의 리스너로 수립되고, PowerShell이 `cmd.exe`의 표준 입출력을 중계하는 구조를 확인했다.
5. **EternalBlue:** SMBv1의 MS17-010 취약점 악용 실습을 별도 경로로 구분했다.

이번 자료가 직접 보여주는 것은 파일 다운로드·프로세스 실행·레지스트리 자동 실행·역방향 TCP 세션 및 SMB 취약점 실습 기록이다. 다른 프로세스의 메모리에 코드를 삽입하는 전형적인 프로세스 인젝션이 수행됐다는 증거는 이 기록만으로 확인할 수 없다.
