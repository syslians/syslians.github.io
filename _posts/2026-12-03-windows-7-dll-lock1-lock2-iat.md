---
layout: post
title: "Windows 7 · DLL 동적 링킹 실습 — Lock1과 Lock2의 암시적·명시적 링킹 및 IAT 분석 (2026-12-03)"
date: 2026-12-03
pin: true
permalink: /posts/windows-7-dll-lock1-lock2-iat/
categories: [cyber-security, OS]
---

실습 환경: Windows 7 VM / Visual C++ 2008 Express Edition / Win32 x86 / Release / PEview / OllyDbg (Intel 문법)

이전 글: [Windows 7 · PEview와 OllyDbg 기반 PE 재배치 실습 — Base Relocation, RVA와 ASLR (2026-12-03)](https://app.notion.com/p/42baa16a5aa481128b49d66d725e7518)



## 1. 실습 목적

동일한 Windows API인 LockWorkStation을 암시적 링킹과 명시적 링킹 방식으로 호출하는 프로그램을 비교한다. 컴파일과 링크 단계에서 생성되는 PE Import 정보 및 실행 중 함수 주소가 결정되는 과정을 PEview와 OllyDbg로 확인한다.

LockWorkStation은 대화형 Windows 세션의 잠금을 요청한다. 이 LockWorkstation은 user32.lib의 라이브러리에 있고, 이 라이브러리 내에 user32.dll이 존재하기 때문에 명시적이든, 암시적이든 링킹을 통해 접근가능해야 한다.

| 파일 | 사용 단계 | 역할 |
| --- | --- | --- |
| `windows.h` | 컴파일 | 함수 선언, 자료형, 상수 제공 |
| `user32.lib` | 링킹 | DLL 함수 참조를 해결하고 Import 정보 구성 |
| `user32.dll` | 런타임 | 실제 함수 구현 제공 |


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa48102b87bcfb8b724723c)


## 2. Lock1 — 암시적 링킹 (Implicit Linking)

### 2.1 원본 소스 코드

```c++
#pragma comment(lib, "user32.lib")

#include <windows.h>
#include <stdio.h>

void main()
{
    if (!LockWorkStation())
        printf("LockWorkStation 함수 로드 실패 %d\n", GetLastError());
}
```


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa48102b87bcfb8b724723c)


암시적 링킹은 실행 시점에 필요한 라이브러리들을 모두 묶어서 실행하는것을 의미한다.  **MSVC 컴파일러에게 링킹 단계에서 ****`user32.lib`**** 라이브러리를 사용하도록 지시하는 전처리 지시문이다.**

일반적인 암시적 링킹에서 필수 DLL이나 함수가 누락되면 main 진입 전에 로더가 실패할 수 있다. 컴파일러는 지시문을 처리하면서 OBJ 파일의 .deractive 섹션에 다음과 같은 옵션을 기록한다. 


```asm
/DEFAULTLIB:"user32.lib"
```










### 2.2 코드 분석

| 코드 | 역할 |
| --- | --- |
| #pragma comment(lib, "user32.lib") | 링커에 Import Library 지정 |
| windows.h | Windows API 선언 및 자료형 |
| stdio.h | printf 선언 |
| LockWorkStation() | 현재 대화형 세션의 잠금 요청 |
| GetLastError() | API 실패 원인에 관한 오류 코드 확인 |

user32.lib는 DLL 함수 구현 전체를 EXE에 복사하는 정적 라이브러리와 다르다. Import Library를 이용하면 링커가 외부 DLL 및 함수에 대한 Import 정보를 생성할 수 있다.

```txt
lock1.cpp
    ↓ Compiler
lock1.obj
    ↓ Linker ← user32.lib (Import Library)
lock1.exe
    ↓ Windows Loader
Import Directory → USER32.dll → Export 조회
    ↓
IAT에 실제 함수 주소 기록
    ↓
프로그램에서 LockWorkStation 호출
```

### 2.3 빌드 실습

Visual C++ 2008에서 Win32 Console Application 프로젝트를 생성한다. 기존 DLL 프로젝트와 혼동하지 않도록 Lock1과 Lock2는 별도 EXE 프로젝트로 구성한다. 미리 컴파일된 헤더를 사용하는 프로젝트라면 stdafx.h를 먼저 포함하거나 프로젝트 설정에서 사용하지 않도록 한다.

Release / Win32를 선택하고 Ctrl + Shift + B로 빌드한다. Visual Studio 명령 프롬프트를 사용한다면 다음 명령도 가능하다.





> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa48102b87bcfb8b724723c)


그림1. visual C++ 2008 IDE lock1.cpp 파일 작성 



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa48102b87bcfb8b724723c)


그림 2. 컴파일을 완료하여 cpp → obj 파일로 변환된 모습







## 3. Lock2 — 명시적 링킹 (Explicit Linking)

### 3.1 비교용 소스 코드




아래는 동일 API를 명시적으로 호출하기 위해 작성한 비교용 예제이며 원본 Lock2로 확인된 코드는 아니다. 실제 실습 코드가 확보되면 교체한다.

```c++
#include <windows.h>
#include <stdio.h>

typedef BOOL (WINAPI *LOCKWORKSTATION_FN)(void);

int main()
{
    HMODULE hModule = LoadLibraryA("user32.dll");
    if (hModule == NULL) {
        printf("LoadLibrary failed: %lu\n",
               (unsigned long)GetLastError());
        return 1;
    }

    LOCKWORKSTATION_FN lock =
        (LOCKWORKSTATION_FN)GetProcAddress(
            hModule, "LockWorkStation");

    if (lock == NULL) {
        printf("GetProcAddress failed: %lu\n",
               (unsigned long)GetLastError());
        FreeLibrary(hModule);
        return 1;
    }

    BOOL result = lock();
    if (!result)
        printf("LockWorkStation failed: %lu\n",
               (unsigned long)GetLastError());

    FreeLibrary(hModule);
    return result ? 0 : 1;
}
```

### 3.2 코드 분석

| 함수 또는 자료형 | 역할 |
| --- | --- |
| HMODULE | 로드된 모듈의 핸들 |
| LoadLibraryA | DLL 로드 또는 기존 모듈 참조 획득 |
| GetProcAddress | Export 이름 또는 ordinal을 통해 함수 주소 획득 |
| LOCKWORKSTATION\_FN | 반환형과 호출 규약이 일치하는 함수 포인터 |
| lock() | 함수 포인터를 통한 간접 호출 |
| FreeLibrary | 모듈 참조 카운트 감소 |

32비트 Windows에서 WINAPI는 일반적으로 \_\_stdcall 호출 규약이다. 함수 포인터의 반환형, 인자 및 호출 규약은 대상 API 선언과 일치해야 한다.

```txt
lock2.exe 실행
    ↓
LoadLibraryA("user32.dll")
    ↓ HMODULE
GetProcAddress(hModule, "LockWorkStation")
    ↓ 함수 주소
함수 포인터에 저장 → 간접 호출
    ↓
FreeLibrary
```

Lock2는 대상 함수 LockWorkStation의 Import Library를 직접 사용할 필요가 없다. 단, LoadLibraryA 및 GetProcAddress 같은 로더 API와 CRT 관련 함수의 암시적 Import는 여전히 존재할 수 있다.

**\[실습 이미지 03 — 실제 Lock2 소스 코드 화면 삽입 / 원본 확보 후 교체\]**

**\[실습 이미지 04 — Lock2 빌드 성공 출력 및 lock2.exe 생성 화면 삽입\]**

## 4. 암시적·명시적 링킹 비교

| 항목 | Lock1 | Lock2 |
| --- | --- | --- |
| 연결 방식 | Implicit | Explicit |
| 함수 주소 결정 시점 | 일반적으로 프로세스 초기화 | 실행 중 API 호출 시 |
| 연결 주체 | Windows Loader | 프로그램이 로더 API에 요청 |
| user32.lib | 사용 | 대상 함수에 대해 불필요 |
| LockWorkStation Import | 일반적으로 존재 | 직접 Import하지 않음 |
| 함수 호출 | IAT 또는 Import Thunk 경유 | 함수 포인터 경유 |
| 실패 대응 | 시작 전에 로딩 실패 가능 | 코드로 로드·함수 검색 실패 처리 가능 |

둘 다 DLL을 사용하는 동적 링킹이다. 명시적 링킹은 모든 Import가 사라진다는 뜻이 아니다. 지연 로드(Delay Load)는 일반적인 시작 시 암시적 링킹과 구분되는 별도 방식이다.

## 5. PEview 정적 분석 실습

### 5.1 Import Directory 구조

IMAGE\_OPTIONAL\_HEADER의 Import Directory RVA를 확인하고 Import Directory Table에서 각 DLL의 IMAGE\_IMPORT\_DESCRIPTOR를 분석한다.

| 필드 | 의미 |
| --- | --- |
| OriginalFirstThunk | Import Lookup Table(ILT/INT)의 RVA |
| Name | DLL 이름 문자열 RVA |
| FirstThunk | IAT의 RVA |
| IMAGE\_IMPORT\_BY\_NAME | Hint 및 함수 이름 |

PE32의 thunk는 4바이트이다. 이름 기반 Import의 lookup 엔트리는 IMAGE\_IMPORT\_BY\_NAME을 가리키며 ordinal 기반 Import도 가능하다. OriginalFirstThunk가 0일 때 FirstThunk를 lookup 정보로 사용하기도 한다. 디스크의 IAT가 항상 실행 중 함수 VA를 저장하는 것은 아니다. 로더가 실제 함수를 해석한 후 메모리의 IAT를 갱신한다.

### 5.2 Lock1.exe

1. PEview에서 lock1.exe를 연다.
2. Import Directory Table에서 USER32.dll을 확인한다.
3. Import Name/Lookup Table에서 LockWorkStation을 찾는다.
4. FirstThunk와 해당 함수의 IAT 슬롯 RVA를 기록한다.

**\[실습 이미지 05 — Lock1 Import Directory의 USER32.dll 항목 삽입\]**

**\[실습 이미지 06 — Lock1 LockWorkStation 이름 및 IAT 슬롯 화면 삽입\]**

### 5.3 Lock2.exe

1. PEview에서 lock2.exe를 연다.
2. KERNEL32.dll 등 Import 목록에서 LoadLibraryA와 GetProcAddress를 확인한다.
3. LockWorkStation이 직접 Import되는지 확인한다.
4. 문자열 데이터에서 user32.dll과 LockWorkStation 이름을 찾는다.

비교 예제대로 컴파일했다면 LockWorkStation이 직접 Import되지 않을 것으로 예상된다. 다른 라이브러리나 빌드 옵션에 의해 추가 Import가 생길 수 있으므로 실제 결과는 확인해야 한다.

**\[실습 이미지 07 — Lock2 Import Directory 및 LoadLibraryA/GetProcAddress 삽입\]**

**\[실습 이미지 08 — Lock2 문자열 데이터 확인 화면 삽입\]**

## 6. OllyDbg 동적 분석 실습

### 6.1 Lock1: IAT 기반 호출

Alt + E로 현재 EXE와 DLL의 실제 베이스 주소를 확인한다. Lock1의 IAT 슬롯 RVA를 실제 EXE ImageBase에 더하여 Dump 창에서 확인할 수 있다.

```txt
IAT Slot VA = Actual EXE ImageBase + IAT Slot RVA
[IAT Slot VA] = 실제 해석된 함수 주소
```

Intel 어셈블리 예시:

```asm
CALL DWORD PTR DS:[00402000]
```

00402000은 예시 IAT 슬롯 주소이다. 해당 슬롯에 저장된 4바이트 값을 읽어 실제 호출 대상으로 이동한다. 컴파일 결과에 따라 CALL 이후 JMP thunk 형태도 가능하다.

**\[실습 이미지 09 — Lock1 CALL 명령어 및 IAT 슬롯 Dump 삽입\]**

**\[실습 이미지 10 — Lock1 실제 API 주소 및 모듈 매핑 화면 삽입\]**

### 6.2 Lock2: 런타임 함수 주소 획득

OllyDbg에서 LoadLibraryA와 GetProcAddress 호출 전후의 레지스터를 비교한다. x86에서 일반적인 포인터 반환값은 EAX에 전달된다. GetProcAddress 호출 후 EAX에 들어오는 함수 주소와 이후 함수 포인터 호출 위치를 확인한다.

```asm
; 개념적 예시 (실제 컴파일 결과 아님)
CALL GetProcAddress
; EAX = 함수 주소
; 컴파일러가 레지스터 또는 지역 변수에 저장할 수 있음
CALL EAX
```

실제 Lock2는 CALL EAX가 아닌 다른 레지스터 또는 메모리 간접 호출을 사용할 수 있다. API 실행 전까지는 세션을 잠그지 않고 분석할 수 있다.

**\[실습 이미지 11 — LoadLibraryA 호출 전후 HMODULE 확인 화면 삽입\]**

**\[실습 이미지 12 — GetProcAddress 반환 EAX 및 함수 포인터 호출 화면 삽입\]**

## 7. PE 재배치와 IAT의 관계

Base Relocation은 이미지가 Preferred ImageBase와 다른 위치에 로드될 때 이미지 내부 절대 주소에 Delta를 적용한다. Import Resolution은 외부 DLL의 Export를 해석하여 IAT에 실제 함수 주소를 기록한다. 두 과정은 서로 다른 목적을 가진다.

```txt
Windows Loader
  ├─ Base Relocation → 이미지 내부 절대 주소 수정
  └─ Import Resolution → 외부 DLL 함수 주소 연결
```

IAT를 참조하는 x86 명령어의 절대 주소 피연산자는 Base Relocation 대상이 될 수 있지만, IAT 슬롯 내부의 외부 함수 VA를 결정하는 과정은 Import Resolution이다.

## 8. DLL Injection 실습

- notepad를 실행한다


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa48102b87bcfb8b724723c)





- proexp를 실행하여 notepad.exe의 PID 번호를 확인한다

PID = 3164


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa48102b87bcfb8b724723c)





그림4 proexp로 notepad.exe의 pid를 확인 


- notepad.exe 프로세스에 lock.dll을 인젝션한다

DLL Injector.exe 파일은 Lock.dll을 인젝션하는 DLL 인젝터이다. DLL\_Injector.exe 파일을 이용하여 notepad.exe 프로세스에 Lock.dll을 인젝션한다. 



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa48102b87bcfb8b724723c)



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa48102b87bcfb8b724723c)


그림5. dll 인젝션 결과로 윈도우 잠금 화면이 실행된 모습





> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa48102b87bcfb8b724723c)


그림 6. proexp에서 notepad.exe에 lock.dll이 삽입된 모습




DLL\_Injector.exe 파일 ASLR 기능 해제

DLL\_Injector.exe 파일은 컴파일 진행시 DYNAMICBASE 기능에 의해 ASLR 기능이 활성화되어 있어 실행할때마다 ImageBase가 변경되므로 분석하기 이전에 해제한다. 





PEview를 이용하여 DLL\_Injector.exe 파일을 오픈하고 OPTIONAL\_HEADER에 DLL Characteristics의 0040 값에 대한 파일에서 주소값을 확인한다.

## 9. 실습 결론

암시적 링킹은 Import Library를 기반으로 PE Import 정보를 구성하고 로더가 함수 주소를 자동으로 해석하는 방식이다. 명시적 링킹은 프로그램이 실행 중 로더 API를 호출해 함수 주소를 획득한다. 따라서 정적 Import 목록만으로 실행 중 사용될 모든 API를 파악할 수는 없으며, PEview와 OllyDbg의 분석 결과를 함께 비교해야 한다.

현재 제공된 Lock1 소스는 원문을 보존했다. Lock2는 비교용 예제로 작성했으며 실제 원본 및 실행 결과는 추가 확인이 필요하다. 앞서 확인한 lock.dll 및 lock.pdb는 별도 DLL 프로젝트의 결과물이므로 Lock1/Lock2 EXE의 빌드 성공 증거로 사용하지 않았다. 모든 실습 이미지 위치는 번호와 캡션을 가진 플레이스홀더로 표시했다.

---
원본 실습 노트: [Notion 페이지](https://app.notion.com/p/42baa16a5aa48102b87bcfb8b724723c)
