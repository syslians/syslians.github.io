---
layout: post
title: "Windows 7 · Lena's Reversing Tutorial Level 3 — OllyDbg 기반 바이너리 분석 실습 (초안)"
date: 2026-12-03
permalink: /posts/windows-7-lena-reversing-level-3-ollydbg/
categories: [cyber-security, OS]
---

**작성 상태: 실습 전·중 기록용 초안**

실습 일자: 2026-12-03 / Windows 7 VM / x86 32bit / OllyDbg (Intel 문법), PEview, HxD

관련 글: [Windows 7 · PEview 기반 PE 파일 구조 분석 — PE Header, RVA, VA와 가상 메모리 (2026-12-02)](https://app.notion.com/p/42aaa16a5aa481e68d30cc73154f79ee) · [Windows 7 · PEview와 OllyDbg 기반 PE 재배치 실습 — Base Relocation, RVA와 ASLR (2026-12-03)](https://app.notion.com/p/42baa16a5aa481128b49d66d725e7518) · [Windows 7 · DLL 동적 링킹 실습 — Lock1과 Lock2의 암시적·명시적 링킹 및 IAT 분석 (2026-12-03)](https://app.notion.com/p/42baa16a5aa48102b87bcfb8b724723c)



## 1. 실습 개요

Lena's Reversing Tutorial Level 3의 교육용 실행 파일을 대상으로 정적 분석과 동적 분석을 진행하고, 프로그램의 제어 흐름과 Windows API 호출, 레지스터 및 메모리 상태의 관계를 기록한다.

현재 Level 3 원본 문제 설명, 바이너리 및 실행 캡처는 제공되지 않았다. 따라서 아래 내용은 분석 기록을 위한 초안이며 특정 과제의 정답이나 실제 관찰 결과를 의미하지 않는다. 원본 파일을 확보한 후 정확한 문제 목표와 분석 범위를 기록한다.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa481e986ced461502c806e)


## 2. 실습 환경 및 분석 대상

| 항목 | 기록 |
| --- | --- |
| 운영체제 | Windows 7 VM |
| 디버거 | OllyDbg |
| 정적 분석 | PEview, HxD |
| 어셈블리 | x86 Intel 문법 |
| 대상 파일명 | \[입력\] |
| SHA-256 | \[입력\] |
| 파일 크기 | \[입력\] |
| 원본 문제의 목표 | \[원문 확인 후 기록\] |

원본 파일은 보존하고 격리된 가상머신에서 교육용 분석 대상만 실행한다.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa481e986ced461502c806e)


그림1. Lena tutorial Level3 RegisterMe.exe 파일 위치

## 3. 최초 실행 및 동작 관찰

실행 전에 가상머신 스냅샷을 확보한다. 프로그램의 최초 화면, 입력값, 출력 메시지, 종료 여부를 관찰한다. 관찰한 현상과 원인에 대한 추론을 분리한다.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa481e986ced461502c806e)


그림2. RigisterMe.exe 실행 첫번째 메시지 박스




메시지박스를 제거하면 프로그램이 완전히 등록된다는 내용이다. 






> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa481e986ced461502c806e)


그림3. 두번째 메시지 박스 출력

라이센스를 등록하라는 내용의 두 번째 메시지 박스가 출력된다.





> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa481e986ced461502c806e)


그림3. 세번째 메시지 박스가 출력

라이센스가 등록되어 있지 않다면 등록하라는 메시지 박스가 출력된다. 이 예제는 첫번째 와 두번쨰 메시지박스를 삭제하는 예제이다.




[Register.me](http://Register.me) exe 파일을 OllyDBG로 open한다.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa481e986ced461502c806e)


그림 4. OllyDBG AddressEntryPoint




Address Entry Point가 00401000 이다. F8을 클릭해서 첫번째 메시지 박스가 출력되는 구간을 확인한다. Kenrnel32의 GetModuleHandleA 함수를 CALL 한다. 이 함수는 메모리에 이미 올라와있는 모듈의 핸들러를 가져오는 함수이다. 성공하면 정수 핸들러를 반환하고, 실패하면 1을 return 한다. 이 값은 eax에 보통 저장된다.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa481e986ced461502c806e)


그림 5. GetModuleHandleA의 반환 핸들 정수값 확인




F8을 실행하여 eax에서 GetModuleHandleA의 반환값(00400000)을 확인한다. 성공적으로 Registerme.exe의 실행 파일의 정수핸들을 획득했다. 메모리에서 해당 주소를 검색해서 시그니쳐를 확인해보면 4D 5A 즉, MZ 이며 PE 파일이라는것을 확인할 수 있다.





> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa481e986ced461502c806e)


그림 6. PEviewer로 Registerme.exe 파일의 ImageBase 주소(00 00 00 00 00 FA) 확인




따라서 VA = ImageBase + RVA 이니 


00 00 00 00 00 FA + 00 00 00 00 00 00 = 00 00 00 00 00 FA

FA가 된다.





> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa481e986ced461502c806e)


**EAX 레지스터에 저장된 4Byte 값(**00400000**)을 데이터 세그먼트(DS)의 **`0x0040311C`** 메모리 주소에 저장하라**는 의미이다. 그 다음 수행문인 








## 4. Lena Level-1


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa481e986ced461502c806e)


그림7. Lena tutorial Level3 RegisterMe.exe 파일 위치





> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa481e986ced461502c806e)


그림 8. Registerme 클릭시 나오는 메시지 박스 





라이센스 평가판이 종료됐다는 메시지 박스가 나오고, 이  로직이 실행되지 않고 성공 메시지를 반환하게 하는것이 핵심이다. 


확인해야하는 주소 명령어.

1. Address Entry Point
2. 실패 메시지 분기 조건
3. 성공 메시지 분기 조건
4. 실패 메시지 박스 호출 명령어 지점
5. 성공 메시지 박스 호출 명령어 지점




이들을 확인하고 실패되기 이전에 하나씩 명령어들을 조작해서 성공 메시지 까지 가도록 하는것이 정답이다. 



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa481e986ced461502c806e)


그림 9. 실제 Address Entry Point (00401000)







제일먼저 Address Entry Point를 확인한다. 00401000 이라는 주소를 확인 후 PUSH 0 실행 후 eax에 0 이 들어간것을 확인한다. 이것은 GetMouduleHandler에 들어갈 인자가 0개라는 것을 의미한다. 아마도 코드는 아래와 같을것이다 


```asm
GetModuleHandler(NULL)
```





> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa481e986ced461502c806e)


그림 10. CALL호출시 스택 상태




이후에 GetModuleHandleA 함수를 호출한다.

CALL GetModuleHandleA **실행 순간 **CALL은 내부적으로 두 가지를 한다

**① 복귀 주소 저장**

`CALL` 다음 명령어 주소인 **`00401007`** 을 스택에 저장. 이는 함수 호출후 돌아오기 위함이다. 함수 호출이 끝나고 복귀할때 EIP에 이 주소값을 넣어서 복귀한다.Esp가 4바이트 감소(스택 PUSH)하고 복귀주소가 저장된다.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa481e986ced461502c806e)



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa481e986ced461502c806e)


그림 12. call 호출시 스택과 레지스터 상태 





**② EIP를 함수 쪽으로 이동**

`GetModuleHandleA` 쪽 코드로 점프





> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa481e986ced461502c806e)


GetModuleHandleA 함수쪽으로 F7을 눌러 점프한다. 





`GetModuleHandleA()`는 **현재 프로세스의 가상 메모리에 이미 로드되어 있는 EXE 또는 DLL 모듈의 핸들을 반환하는 Windows API이다.**

```asm
HMODULE WINAPI GetModuleHandleA(
    LPCSTR lpModuleName
);

항목	설명
DLL	Kernel32.dll
파라미터	lpModuleName
파라미터 크기	4Byte (x86)
반환 자료형	HMODULE
반환 레지스터	EAX
호출 규약	__stdcall
성공	모듈 핸들 반환
실패	NULL (00000000) 반환
```

이 함수는 성공시 모듈 핸들을 정수형으로 반환하고 실패시 Null(00000000)을 반환한다.




예를 들어 아래와 같이 인자를 안넘기는 경우와, kernerl32.dll이 넘겨지는 경우가 있을 수 있다. 


```asm
GetModuleHandleA(NULL);
```

현재 프로세스를 생성한 EXE 모듈의 핸들을 반환한다. 현재는 registerM.exe의 핸들을 정수형으로 반환될것이고 이는 레지스터 eax에 저장된다




```asm
GetModuleHandleA("kernel32.dll");
```

 현재 프로세스에 이미 로드된 kernel32.dll의 모듈 핸들을 반환한다. 



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa481e986ced461502c806e)


그림 13. 가상 프로세스 구조 








내부적으로 어떻게 모듈을 찾는가? 현재 덤프는 가상 메모리 공간안의 프로세스의 특정 스택을 덤프하는것이다. 그리고 시스템 관련 함수들은 이미 시스템공간에 이미 올려져 있고, 여기에 접근하기 위해 GetModuleHandleA 함수를 호출해서 접근을 하기위해 핸들을 얻는것이다. 





Windows는 프로세스마다 PEB(Process Environement Block)이라는 자료구조를 관리한다. PEB에 연결되는 로더 자료구조에는 프로세스에 로드된 모듈에 관련된 정보들을 관리한다.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa481e986ced461502c806e)


그림 14. Windows의 프로세스 자료구조





> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa481e986ced461502c806e)


그림 15. PEview로 register.me의 IAT(Import Address Table)분석




register.me는 IAT에 저장된 함수 주소를 역참조하여 WindowsAPI를 호출할 수 있다. GetModuleHandleA도 여기서 확인할 수 있다.

```asm
EXE 실행 요청
    ↓
PE 헤더 및 Import Directory 분석
    ↓
필요한 DLL 로드
    ↓
DLL의 Export Table에서 함수 주소 해결
    ↓
IAT에 실제 함수 주소 기록
    ↓
EXE Entry Point 실행
```








> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa481e986ced461502c806e)


그림 9. GeMoudleHandleA의 반환값이 eax에 저장

eax에 정수 004000000000 이 저장되어 있다. 이는 성공적으로 파일 핸들을 획득하였다는 뜻이다. 그리고 스택은 return시 기존 주소를 EIP로 



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa481e986ced461502c806e)






> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa481e986ced461502c806e)


그림 10. Stack 프레임





> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa481e986ced461502c806e)


그림 11. Entry Point 진입 이후 함수 호출부



















그림 11. MOV DWORT PTR DS:\[40311c\], EAX 실행전




그림 12. eax에 있는 00 40 00 00을 Data Segment 0040311c에 복사





> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42baa16a5aa481e986ced461502c806e)


cmp eax, 0 수행이니 eax에 있는 값에서 비교대상인 0과 뺄셈 연산을 한다.

```asm
  0x00400000   EAX
- 0x00000000   비교 대상
------------
  0x00400000   연산 결과
```

00400000 


\[\[\]\]

<table>

<tr>
<td>
40311C
</td>
<td>
포인터가 저장된 주소
</td>
<td>
0040311C
</td>
</tr>
<tr>
<td>
\[0040311C\]
</td>
<td>
저장된 포인터 값
</td>
<td>
00400000
</td>
</tr>
<tr>
<td>
\[00400000\]
</td>
<td>
해당 주소의 메모리 데이터
</td>
<td>
4D 5A ...
</td>
</tr>
<tr>
<td>
\[\[0040311C\]\]
</td>
<td>
포인터를 한 번 더 역참조한 데이터
</td>
<td>
4D 5A ..
</td>
</tr>
</table>

뺄셈 연산 결과가 0이 아니니 ZF는 켜지지 않는다. ZF는 항상 두 항의 뺄셈 결과가 0일때만 켜진다. 따라서 다음 JE 점프문도 수행되지 않고 다음 명령어가 실행이 된다. JE는 ZF가 1일때만 해당하는 주소로 점프한다.

다음으로는 PUSH들이 반복되고 CALL이 수행된다. 이는 m**essageBoxA() 함수를 호출하기 위해 4개의 파라미터를 스택에 전달하는 과정이다. PUSH 명령어가 실행될 때마다 ESP는 4Byte씩 감소한다**




MessageBoxA를 call 하면 **복귀 주소(Return Address)를 스택에 저장하고, EIP를 호출할 함수의 주소로 변경**

## 4. PEview 기반 정적 분석

IMAGE\_DOS\_HEADER, IMAGE\_NT\_HEADERS, IMAGE\_OPTIONAL\_HEADER 및 Section Header를 확인한다. ImageBase는 필드의 저장 위치가 아니라 Data 열의 값을 기록한다.

| 필드 | 실제 값 | 의미 |
| --- | --- | --- |
| Machine | \[입력\] | 대상 아키텍처 |
| NumberOfSections | \[입력\] | 섹션 개수 |
| ImageBase | \[입력\] | 선호 로드 베이스 |
| AddressOfEntryPoint | \[입력\] | 진입점 RVA |
| SectionAlignment | \[입력\] | 메모리 섹션 정렬 |
| FileAlignment | \[입력\] | 파일 정렬 |
| SizeOfImage | \[입력\] | 이미지 크기 |
| Import Directory | \[입력\] | DLL 및 함수 참조 정보 |




**\[실습 이미지 04 — PE Optional Header 삽입\]**

**\[실습 이미지 05 — Section Header 및 Import Directory 삽입\]**

관찰한 섹션 이름과 속성을 기록한다. 섹션 이름만으로 실제 용도를 단정하지 않는다.

## 5. OllyDbg 기반 동적 분석

파일을 OllyDbg로 열고 CPU, Registers, Dump, Stack 창의 의미를 구분한다. Alt + E에서 실제 모듈 베이스를, Alt + M에서 메모리 매핑을 확인한다.

| 항목 | 실측값 |
| --- | --- |
| Preferred ImageBase | \[입력\] |
| Actual ImageBase | \[입력\] |
| Entry Point RVA | \[입력\] |
| Entry Point VA | \[입력\] |
| 최초 관찰 EIP | \[입력\] |

```txt
Entry Point VA = Actual ImageBase + AddressOfEntryPoint
RVA = VA - Actual ImageBase
```

초기 디버거 정지 위치가 반드시 EXE의 Entry Point인 것은 아니다.

**\[실습 이미지 06 — OllyDbg 초기 CPU 및 레지스터 화면 삽입\]**

**\[실습 이미지 07 — Executable Modules / Memory Map 화면 삽입\]**

## 6. 함수 호출과 제어 흐름 분석

기존에 학습한 CALL, RET, PUSH, POP, CMP, TEST 및 조건 분기 명령어를 관찰한 코드에 적용하여 해석한다. 아래 표는 실제 코드가 아니라 분석 시 참고할 명령어의 일반적인 의미이다.

| 명령어 | 분석 관점 |
| --- | --- |
| CALL | 함수 호출 및 복귀 주소 저장 |
| RET | 복귀 주소로 제어 이동 |
| CMP | 두 피연산자의 차이에 따른 EFLAGS 갱신 |
| TEST | 비트 AND 결과에 따른 플래그 갱신 |
| JE/JZ | ZF=1이면 분기 |
| JNE/JNZ | ZF=0이면 분기 |

실습 기록:

```asm
; 실제 관찰한 명령어와 주소를 여기에 기록
; VA / Opcode / Instruction / Comment
```

| 관찰 VA/RVA | 명령어 | 실행 전 상태 | 실행 후 상태 | 해석 |
| --- | --- | --- | --- | --- |
| \[입력\] | \[입력\] | \[입력\] | \[입력\] | \[입력\] |

**\[실습 이미지 08 — 실제 함수 호출 및 스택 상태 삽입\]**

**\[실습 이미지 09 — 실제 CMP/TEST와 EFLAGS 관찰 화면 삽입\]**

## 7. DLL 및 Windows API 관찰

Import Table에서 확인한 함수와 동적 분석에서 관찰한 함수를 비교한다. 암시적 링킹에서는 로더가 일반적으로 IAT를 설정하고, 명시적 링킹에서는 프로그램이 실행 중 함수 주소를 획득할 수 있다. 실제 대상의 링킹 방식은 분석 결과로 판단한다.

| DLL | API 이름 | 관찰 위치 | 동작 설명 |
| --- | --- | --- | --- |
| \[입력\] | \[입력\] | \[입력\] | \[입력\] |

**\[실습 이미지 10 — 실제 Import 또는 API 호출 화면 삽입\]**

## 8. 실습 결과 및 검증

원본 문제의 목표와 실제 분석 결과가 일치하는지 확인하고, 관찰된 동작을 근거로 설명한다. 주소나 레지스터 값은 실제 캡처에서 읽은 값만 기록한다.

| 검증 항목 | 결과 |
| --- | --- |
| 원본 문제 목표 확인 | 미완료 |
| 대상 PE 구조 분석 | 미완료 |
| 실제 ImageBase 확인 | 미완료 |
| 함수 및 제어 흐름 분석 | 미완료 |
| 동적 분석 결과 확인 | 미완료 |

**\[실습 이미지 11 — 최종 실습 결과 화면 삽입\]**

## 9. 실습 중 발생한 문제와 해결 과정

| 증상 | 확인한 원인 | 조치 | 재검증 결과 |
| --- | --- | --- | --- |
| \[입력\] | \[입력\] | \[입력\] | \[입력\] |

**\[실습 이미지 12 — 오류 및 해결 과정 화면 삽입\]**

## 10. 결론 및 회고

\[실습 후 작성\] 이번 Level 3에서 실제로 확인한 핵심 개념, 이전 PE 및 x86 학습과 연결되는 부분, 분석 과정에서 잘못 판단했던 내용, 다음 실습에서 개선할 점을 기록한다.

## 11. 참고 자료

- Lena's Reversing Tutorial Level 3 원본 자료: \[파일명·출처·버전 확인 후 기입\]
- 본문 내 관련 PE 구조, 재배치 및 DLL 링킹 학습 글

이 문서는 분석을 시작하기 위한 초안이다. 실제 문제 유형이나 해결 과정은 원본 자료 확인 전까지 확정하지 않았으며, 모든 이미지 마커는 추후 사용자가 캡처를 삽입하기 위한 자리이다.

---
원본 실습 노트: [Notion 페이지](https://app.notion.com/p/42baa16a5aa481e986ced461502c806e)
