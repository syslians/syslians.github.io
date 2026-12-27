---
layout: post
title: "DLL Injection과 DLL Hijacking — Lab01-01.exe / Lab01-01.dll 분석"
date: 2026-12-27
categories: ["Reversing"]
tags: ["DLL Injection", "DLL Hijacking", "Reflective DLL Injection", "PE", "Import Directory", "Malware Analysis", "Windows"]
notion_source: "https://app.notion.com/p/443aa16a5aa4813a8cb4ca31f8c89fec"
---

> Notion 실습 기록의 분석 순서와 OllyDbg·PEview·IDA 캡처를 바탕으로 정리했다. 원격 프로세스 주입과 DLL 로딩 경로 악용을 구분하고, Lab01-01에서 확인된 동작을 DLL Hijacking 계열의 Import Directory 변조 및 DLL 대체 방식으로 분류했다.

## 01. 개요

DLL(Dynamic-Link Library)은 여러 프로세스가 공통 기능을 사용하도록 코드와 데이터를 모듈 단위로 제공하는 Windows 라이브러리 형식이다. 정상적인 DLL 로딩은 Windows Loader가 실행 파일의 Import Directory 또는 런타임 로딩 요청을 읽고, 필요한 모듈을 메모리에 적재하는 방식으로 이루어진다.

공격자는 이 로딩 과정에 개입해 다른 프로세스의 주소 공간에서 코드를 실행하거나, 애플리케이션이 의도한 DLL 대신 공격자가 준비한 DLL을 로드하도록 만들 수 있다. 두 행위는 결과적으로 악성 DLL 코드 실행을 유발할 수 있지만, 메모리 주입(Process Injection)과 DLL 의존성·검색 경로 악용(Hijack Execution Flow)은 구분해서 이해해야 한다.

이 글에서는 이글루코퍼레이션의 *악성코드로 알아보는 Reflective DLL Injection*의 개요 → 기법 설명 → 동작 원리 흐름과 Elastic의 프로세스 인젝션 기법별 구성을 참고하되, Lab01-01 실습에서 실제 확인한 PE 구조 변경과 파일 복사 증거에 맞춰 분류한다.

> 핵심 결론
>
> Lab01-01.exe에서 확인된 핵심은 다른 프로세스의 메모리에 DLL을 주입하는 행위가 아니다. 실행 파일을 파일 매핑해 PE Import Directory의 DLL 이름을 \`kernel32.dll\`에서 \`kerne132.dll\`로 바꾸고, \`Lab01-01.dll\`을 \`C:\\Windows\\System32\\kerne132.dll\`로 복사하는 **파일 기반 PE 감염 및 DLL 의존성 이름 변조**다.
>
> 따라서 이 실습을 Reflective DLL Injection 또는 일반적인 CreateRemoteThread 기반 DLL Injection으로 분류하면 안 된다.

## 02. DLL Injection과 DLL 로딩 악용 기법

### 2.1. Classic DLL Injection

Classic DLL Injection은 실행 중인 대상 프로세스의 가상 주소 공간에 DLL 경로를 기록하고, 대상 프로세스 안에서 Windows Loader의 \`LoadLibrary\`가 호출되도록 유도하는 프로세스 인젝션 기법이다.

전형적인 흐름은 다음과 같다.

\[참고: [https://www.elastic.co/blog/ten-process-injection-techniques-technical-survey-common-and-trending-process](https://www.elastic.co/blog/ten-process-injection-techniques-technical-survey-common-and-trending-process)\]

```c++
1. 대상 프로세스 탐색
   CreateToolhelp32Snapshot
          ↓
   Process32First
          ↓
   Process32Next (반복)
          ↓
2. 대상 프로세스 핸들 획득
   OpenProcess
          ↓
3. 대상 프로세스 메모리 할당
   VirtualAllocEx
          ↓
4. DLL 경로 기록
   WriteProcessMemory
          ↓
5. 원격 스레드 실행
   CreateRemoteThread
   NtCreateThreadEx
   RtlCreateUserThread
          ↓
6. 대상 프로세스에서 LoadLibrary 실행
          ↓
7. DLL 로드 및 DllMain 실행
```

![classic-dll-injection-flow.png](assets/images/posts/dll-injection-hijacking-lab01-01/classic-dll-injection-flow.png)

\[참고: [https://www.elastic.co/blog/ten-process-injection-techniques-technical-survey-common-and-trending-process](https://www.elastic.co/blog/ten-process-injection-techniques-technical-survey-common-and-trending-process)\]

대표적인 API는 \`OpenProcess\`, \`VirtualAllocEx\`, \`WriteProcessMemory\`, \`CreateRemoteThread\`, \`LoadLibraryA/W\`다. 단순히 이 API 이름이 Import Table에 존재한다는 것만으로 Classic DLL Injection이라 할 수 없다. 대상 PID, 인자, 반환값, 스레드 시작 주소 및 로드된 모듈을 함께 확인해야 한다.

비교적 간단한 방법으로 DLL을 Injection 시킬 수 있기 때문에 악성코드에서 많이 사용되었으나 CreateRemoteThread로 대상 프로세스의 Injection 된 DLL을 실행할 때 들어가는 lpStartAddress 인자 때문에 쉽게 탐지된다는 단점을 가진다. lpStartAddress 인자에는 GetProcAddress를 통해 얻어온 LoadLibrary(혹은 GetProcAddress) API의 주소가 들어가게 되는데 이 부분을 탐지하게 되면 DLL Injection을 막을 수 있게 된다. 

### 2.2. Reflective DLL Injection

Reflective DLL Injection은 DLL 파일 경로를 원격 프로세스에 전달한 뒤 일반적인 \`LoadLibrary\`에 의존하는 방식과 달리, DLL의 PE 데이터를 대상 프로세스 메모리에 복사하고 로더의 역할을 자체 코드로 수행하는 fileless 방식이다.

일반적인 Reflective Loader가 처리해야 할 주요 작업은 다음과 같다.

1. DOS/NT Header 및 Section 정보를 파싱한다.
2. 이미지에 필요한 메모리를 할당하고 섹션을 배치한다.
3. Import Directory를 처리해 필요한 함수 주소를 연결한다.
4. 선호 ImageBase와 실제 할당 주소가 다르면 Relocation을 적용한다.
5. 필요 시 TLS Callback 등 추가 초기화 항목을 처리한다.
6. DLL의 Entry Point로 실행 흐름을 넘긴다.

```txt
1. 대상 프로세스 탐색
   CreateToolhelp32Snapshot
          ↓
   Process32First
          ↓
   Process32Next (반복)
          ↓
2. 대상 프로세스 핸들 획득
   OpenProcess
          ↓
3. 대상 프로세스 메모리 할당
   VirtualAllocEx
          ↓
4. 대상 프로세스에 Injection할 DLL 데이터 입력
   WriteProcessMemory
          ↓
		Reflective Loader -> 메모리 실행권한 부여(RWX)
    5.메모리에 DLL 매핑
    6. Import Table 새로 만들기
    7. 재배치 및 매핑된 DLL 동작 준비 완료
          ↓
8. CreateRemoteThread로 대상 프로세스의 Injection된 데이터 실행하기
```

![reflective-dll-injection-flow.png](assets/images/posts/dll-injection-hijacking-lab01-01/reflective-dll-injection-flow.png)

\[Reflective DLL Injection 과정(출처 : [giac.org](http://giac.org/))\]

핵심은 **PE 파일을 단순히 메모리에 읽어 놓는 것**과 **PE 이미지를 로더처럼 재배치·초기화해 실행하는 것**은 서로 다르다는 점이다. 

### 2.3. PE Injection / Manual Mapping

PE Injection은 DLL이라는 파일 경로 대신 실행 가능한 PE 이미지 또는 그 데이터를 대상 프로세스 메모리에 배치해 실행하는 프로세스 인젝션 계열이다. 실제 구현에서는 PE 헤더, 섹션, Import, Relocation, Entry Point 등을 처리해야 한다. Reflective DLL Injection은 DLL 자체에 수동 로더를 포함하는 대표적인 접근이며, Manual Mapping은 로더 동작을 수동 구현한다는 관점에서 함께 설명되는 경우가 많다.

| 구분 |  | DLL Injection | Reflective DLL Injection |
| --- | --- | --- | --- |
| 인젝션 | 방법 | 인젝션 하고자 하는 DLL의 경로를 직접 삽입 | 인젝션 하고자 하는 데이터를 메모리에 직접삽입 후 메모리에 매핑(MAPPING) |
|  | 실행 | 스레드(Thread) | 스레드(Thread) |
| 탐지방법 |  | · 레지스트리(AppInIt\_DLLs) 값 체크
· 스레드 함수 내부 인자 값 체크 | · 정상 동작에서 벗어나는 메모리 영역의 권한 체크 (메모리에 로드해야 하기 때문에 임의의 메모리 영역에 RWX권한을 부여) |

### 2.4. 그 밖의 프로세스 인젝션 기법

| 기법 | 핵심 동작 | 구분 포인트 |
| --- | --- | --- |
| Thread Execution Hijacking | 대상 프로세스의 스레드를 중단하고 컨텍스트 또는 실행 흐름을 변경한 뒤 재개 | 원격 스레드를 새로 만들지 않고 기존 스레드를 이용할 수 있음 |
| APC Injection | 대상 스레드의 APC Queue에 실행할 함수를 등록 | 대상 스레드의 alertable 상태 등 실행 조건 확인 필요 |
| Windows Hook Injection | Hook 메커니즘을 이용해 다른 프로세스의 실행 문맥에서 DLL이 로드되도록 유도 | Hook 종류, 대상 스레드 및 모듈 로드 흔적 확인 |
| Process Hollowing | 새 프로세스의 원래 이미지 영역을 대체하거나 변경하고 다른 코드를 실행 | 프로세스 생성, 이미지 언매핑/대체, 컨텍스트 변경을 조사 |
| Module Stomping / DLL Hollowing | 원격 프로세스에 적재된 모듈의 메모리 영역을 덮어써 코드 은닉 | 정상 모듈의 메모리와 디스크 이미지 간 차이를 비교 |

### 2.5. DLL Hijacking 및 DLL 로딩 경로 악용

DLL Hijacking은 다른 프로세스의 메모리에 DLL을 직접 써 넣는 대신, 애플리케이션이 DLL을 찾고 선택하는 과정을 악용해 공격자가 준비한 DLL이 로드되도록 유도하는 실행 흐름 하이재킹 계열이다.

대표적인 유형은 다음과 같다.

| 유형 | 설명 | 확인할 증거 |
| --- | --- | --- |
| DLL Search Order Hijacking | Windows의 DLL 검색 순서상 우선되는 위치에 악성 DLL을 배치 | 모듈 이름, 전체 경로, 검색 순서, 로드된 모듈 경로 |
| DLL Side-loading | 정상 애플리케이션과 함께 배치한 악성 DLL을 해당 애플리케이션이 로드하도록 유도 | 정상 EXE와 DLL의 위치, 서명, 실제 모듈 로드 기록 |
| Phantom DLL Hijacking | 애플리케이션이 존재하지 않는 DLL을 요청하는 점을 악용 | 요청된 모듈 이름, 검색 실패 및 대체 DLL 로드 |
| DLL Redirection / Substitution | 리디렉션 설정 또는 파일·참조 변경을 통해 원래 의존성과 다른 DLL을 연결 | 매니페스트, Import Descriptor, 경로, 파일 변경 내역 |

Windows Loader는 DLL의 전체 경로가 지정되지 않은 경우 애플리케이션 종류와 로딩 조건에 따른 검색 순서를 적용한다. 따라서 DLL이 어디에 존재하는지뿐 아니라, 실행 파일이 어떤 모듈 이름을 요청하고 Loader가 최종적으로 어떤 경로를 선택했는지를 함께 살펴봐야 한다.

## 03. Lab01-01.exe / Lab01-01.dll 분석 개요

### 3.1. 구성 요소별 역할

| 구성 요소 | 원문 분석에서 확인한 역할 |
| --- | --- |
| \`Lab01-01.exe\` | 디렉터리 및 EXE 파일을 탐색하고, PE Import Directory의 DLL 이름을 변경하며, DLL 파일을 시스템 디렉터리에 복사 |
| \`Lab01-01.dll\` | \`DllMain\` 진입점과 뮤텍스·Winsock·명령 처리 관련 코드가 확인된 페이로드 DLL |
| \`kerne132.dll\` | \`Lab01-01.dll\`을 복사해 만든 파일명. \`kernel32.dll\`의 소문자 l 대신 숫자 1을 사용한 이름 |

### 3.2. EXE의 핵심 실행 흐름

원문 OllyDbg 및 PEview 분석에서 다음 흐름이 관찰되었다.

```txt
Lab01-01.exe
   |
   +-- FindFirstFileA / FindNextFileA
   |      |
   |      +-- C:\* 경로부터 디렉터리 재귀 탐색
   |      +-- 기록된 재귀 깊이 제한: 7
   |
   +-- .exe 파일 발견
   |      |
   |      +-- CreateFileA
   |      +-- CreateFileMappingA(PAGE_READWRITE)
   |      +-- MapViewOfFile(FILE_MAP_READ | FILE_MAP_WRITE)
   |      +-- PE Header / Import Directory 분석
   |      +-- "kernel32.dll" 문자열을 "kerne132.dll"로 변경
   |      +-- UnmapViewOfFile / CloseHandle
   |
   +-- CopyFileA
          |
          +-- Lab01-01.dll
          +-- C:\Windows\System32\kerne132.dll
```

여기서 \`MapViewOfFile\`은 파일 내용을 현재 실행 중인 \`Lab01-01.exe\`의 주소 공간에 매핑해 PE 구조를 읽고 수정하는 용도로 관찰되었다. 대상 프로세스를 열고 그 프로세스의 메모리에 쓰는 \`VirtualAllocEx\` / \`WriteProcessMemory\` 방식과는 구별된다.

### 3.3. 예상되는 로딩 연결과 증거의 한계

변경된 실행 파일의 Import Directory가 \`kerne132.dll\`을 참조하고, 해당 이름의 DLL이 \`C:\\Windows\\System32\`에 존재한다면, 이후 그 실행 파일을 로드하는 과정에서 Windows Loader가 해당 의존성을 확인하고 로드할 수 있다. 이것이 샘플이 노리는 것으로 해석되는 연결 구조다.

다만 현재 원문에 저장된 주요 캡처는 DLL 복사와 Import Directory 변경을 입증한다. **수정된 모든 EXE가 실제로 실행되었는지, 각 EXE의 프로세스 안에서 \`kerne132.dll\`이 실제 로드되었는지, 해당 DLL의 \`DllMain\`이 그 실행 파일을 통해 호출되었는지는 모듈 로드 이벤트나 프로세스별 동적 추적을 별도로 확보해야 한다.** 파일 수정 증거와 실제 페이로드 실행 증거를 같은 것으로 취급하지 않는다.

## 04. Lab01-01 실습 증거 분석

### 4.1. DLL 복사 인자 확인 — CopyFileA

![OllyDbg에서 확인한 CopyFileA 인자](assets/images/posts/dll-injection-hijacking-lab01-01/copyfilea-arguments.png)

그림은 \`CopyFileA\` 호출 시 전달되는 파일명을 보여준다.

- 원본 파일: \`Lab01-01.dll\`
- 복사 대상: \`C:\\Windows\\System32\\kerne132.dll\`
- \`FailIfExists\`: \`FALSE\`

즉, DLL 이름을 바꿔 시스템 디렉터리에 배치하는 호출 인자가 확인된다. 이 캡처는 함수 호출 지점의 인자를 보여주는 자료이므로, 복사 성공 여부는 반환값과 실제 파일 존재 여부를 함께 확인해야 한다.

### 4.2. 복사 결과 파일 확인

![System32 경로에 생성된 kerne132.dll](assets/images/posts/dll-injection-hijacking-lab01-01/kerne132-system32.png)

파일 목록에서 \`kerne132.dll\`이 확인된다. 이는 EXE 코드에서 지정한 복사 대상 이름과 일치한다. 이 파일의 원본이 \`Lab01-01.dll\`인지 판단할 때는 파일명만 비교하지 말고 원문에서 수행한 해시 비교 또는 별도 해시 산출 결과를 함께 사용한다.

### 4.3. Import Directory 변경 전·후 비교

![PEview에서 확인한 Import Directory의 DLL 이름 변경](assets/images/posts/dll-injection-hijacking-lab01-01/import-directory-modification.png)

PEview 비교 화면에서 Import Directory의 DLL 이름 항목이 변경 전 \`KERNEL32.dll\`에서 변경 후 \`kerne132.dll\`로 바뀐 것이 보인다. 이 증거는 함수 주소를 담는 IAT 엔트리를 후킹한 것이 아니라, PE Import 구조 안에 기록된 **모듈 이름 참조**를 바꿨다는 점을 보여준다.

이 차이가 분류상 중요하다. IAT Hooking은 주로 Import Address Table의 함수 포인터를 다른 주소로 바꾸는 기법이다. Lab01-01의 본문에서 확인된 변경 대상은 Import Directory의 DLL 이름 필드다.

### 4.4. DLL Export Directory의 Name 항목

![Lab01-01.dll의 Export Directory Name RVA 확인](assets/images/posts/dll-injection-hijacking-lab01-01/export-directory-name.png)

원문 PEview 캡처에서는 \`Lab01-01.dll\`의 Export Directory에 있는 \`Name RVA\`가 가리키는 문자열이 \`kerne132.dll\`로 표시된다. 이는 DLL 내부 Export Directory의 모듈 이름 필드도 바뀐 상태를 확인하는 보조 증거다.

단, Export Directory의 Name 필드 변경은 DLL의 이름 정보에 관한 PE 메타데이터 변경이다. 이 한 항목만으로 Reflective Loader의 구현이나 실제 메모리 수동 로딩을 입증하지는 않는다.

### 4.5. DLL의 진입점과 페이로드 구분

![IDA에서 확인한 Lab01-01.dll의 DllMain](assets/images/posts/dll-injection-hijacking-lab01-01/dllmain-ida.png)

별도로 분석한 \`Lab01-01.dll\`에는 \`DllMain\`이 확인된다. 원문 분석은 프로세스 부착 시점(\`DLL\_PROCESS\_ATTACH\`)의 분기, 뮤텍스 확인 및 생성, 네트워크 초기화와 명령 처리 경로를 다룬다.

이 항목은 **DLL이 로드된 이후 수행할 페이로드 동작**을 설명한다. DLL을 어떤 방식으로 프로세스에 넣거나 로드하게 만들었는지를 설명하는 로딩 기법 분류와는 구별한다.

## 05. Lab01-01의 기법 분류

### 5.1. 분류 결과

| 분류 후보 | 해당 여부 | 판단 근거 |
| --- | --- | --- |
| Classic DLL Injection (T1055.001) | 해당한다고 보기 어려움 | 원격 대상 프로세스에 \`OpenProcess\`, \`VirtualAllocEx\`, \`WriteProcessMemory\`, \`CreateRemoteThread\`로 DLL 경로를 전달하는 흐름이 원문에서 확인되지 않음 |
| Reflective DLL Injection | 해당하지 않음 | 파일 매핑과 PE 구조 수정은 확인되지만, 대상 프로세스 안에서 섹션 수동 매핑·Import 재해결·Relocation·Entry Point 실행을 수행하는 Reflective Loader는 확인되지 않음 |
| PE Injection / Manual Mapping | 해당하지 않음 | 대상 프로세스의 메모리에 PE 이미지를 수동 매핑해 실행한 증거가 없음 |
| DLL Hijacking (상위 분류) | 해당 | Import Directory의 DLL 이름을 변경하고, 변경된 이름으로 페이로드 DLL을 배치하는 동작이 확인됨. 단, Search Order Hijacking이나 Side-loading의 전형적 하위 유형으로 단정하지 않음 |
| DLL Side-loading | 입증되지 않음 | 정상 애플리케이션과 함께 악성 DLL을 배치하고 해당 정상 애플리케이션이 로드하는 증거가 현재 캡처에서 확인되지 않음 |
| IAT Hooking | 해당하지 않음 | IAT 함수 포인터가 아니라 Import Directory의 DLL 이름 항목이 변경됨 |
| 상위 분류: DLL Hijacking | Import Directory의 DLL 이름 변조 및 악성 DLL 대체 | DLL 검색 순서를 악용해 공격자가 준비한 DLL이 먼저 검색되도록 배치 |

### 5.2. 최종 분류

이 실습은 넓은 의미에서 **DLL Hijacking 계열**로 분류할 수 있다. 구체적으로는 실행 파일의 정적 의존성 정보를 변조해 로더가 참조할 DLL 이름을 바꾸고, 그 이름으로 페이로드 DLL을 배치하는 **Import Directory Modification / DLL Replacement** 방식이다.

Lab01-01.exe의 PE Import Directory를 분석하고, 파일 매핑을 이용해 DLL 모듈 이름 참조(\`kernel32.dll\`)를 \`kerne132.dll\`로 변경하는 동작과 페이로드 DLL의 시스템 디렉터리 복사를 확인했다. 이는 전형적인 원격 프로세스 DLL Injection 또는 Reflective DLL Injection이 아니라, 파일 기반 PE 감염 및 DLL 의존성 이름 변조를 통한 로딩 경로 개입으로 분류하는 것이 타당하다.

MITRE ATT&CK에서 DLL Injection은 별도 프로세스의 주소 공간에서 임의 코드를 실행하는 Process Injection 하위 기법(T1055.001)이다. DLL Sideloading과 Search Order Hijacking은 DLL을 악용해 실행 흐름을 가로채는 Hijack Execution Flow 계열(T1574.001)에서 다룬다. 

## 06. 추가 검증 및 탐지 관점

이 실습을 동적 분석까지 완결하려면 다음 항목을 별도로 확인해야 한다.

1. **수정된 EXE 파일의 실제 변경 여부:** 실행 전·후 파일 해시, Import Directory, 변경된 모듈 이름, 파일 타임라인을 보존한다.
2. **DLL 로드 여부:** Process Monitor, ETW 이미지 로드 이벤트 또는 모듈 목록을 통해 어떤 프로세스가 어느 경로의 \`kerne132.dll\`을 로드했는지 확인한다.
3. **페이로드 진입 여부:** 해당 프로세스에서 \`Lab01-01.dll\`의 \`DllMain\` 진입과 \`DLL\_PROCESS\_ATTACH\` 인자를 확인한다.
4. **파일 출처와 동일성:** 원본 \`Lab01-01.dll\`과 복사된 \`kerne132.dll\`의 SHA-256을 비교한다.
5. **프로세스 행위와 네트워크:** DLL 로드 이후의 프로세스 생성, 소켓 연결, 송수신을 프로세스 ID 및 시간 정보와 연결한다.

탐지 관점에서는 \`System32\`의 낯선 DLL 파일 하나만 보는 것보다, 실행 파일의 Import Directory가 비정상적인 DLL 이름으로 바뀌었는지, 그 DLL이 같은 시점에 생성되었는지, 실제 어떤 프로세스가 해당 모듈을 로드했는지를 상호 연계하는 편이 정확하다.

## 07. 참고 자료

1. [이글루코퍼레이션 — 악성코드로 알아보는 Reflective DLL Injection (2020.10.06)](https://www.igloo.co.kr/security-information/%EC%95%85%EC%84%B1%EC%BD%94%EB%93%9C%EB%A1%9C-%EC%95%8C%EC%95%84%EB%B3%B4%EB%8A%94-reflective-dll-injection/) — 개요, Classic DLL Injection과 Reflective DLL Injection 비교, 악성코드 동작 구조.
2. [Elastic — Ten process injection techniques: A technical survey (2017.07.18)](https://www.elastic.co/blog/ten-process-injection-techniques-technical-survey-common-and-trending-process) — 프로세스 인젝션 기법별 구성 및 동작 비교.
3. [MITRE ATT&CK — Process Injection: Dynamic-link Library Injection (T1055.001)](https://attack.mitre.org/techniques/T1055/001/) — 별도 프로세스 주소 공간에서 DLL 코드를 실행하는 DLL Injection 정의.
4. [MITRE ATT&CK — Hijack Execution Flow: DLL (T1574.001)](https://attack.mitre.org/techniques/T1574/001/) — DLL Sideloading, DLL Search Order Hijacking 등 DLL 로딩 악용 유형.
5. [Microsoft Learn — 동적 연결 라이브러리 검색 순서](https://learn.microsoft.com/ko-kr/windows/win32/dlls/dynamic-link-library-search-order) — Windows Loader의 DLL 검색 순서와 검색 경로 개념.
6. [lab01-01.exe, lab01-01.dll악성코드 분석 ](https://app.notion.com/p/436aa16a5aa481a4b7d5d98dd1423a88) — PEview, IDA, OllyDbg를 이용한 원본 캡처와 실행 추적.

---
