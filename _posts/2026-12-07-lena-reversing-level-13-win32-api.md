---
layout: post
title: "LENA Reversing Level 13 — Win32 API, 입력 버퍼 및 조건 분기 실습 가이드 (2026-12-07)"
date: 2026-12-07
pin: true
permalink: /posts/lena-reversing-level-13-win32-api/
categories: [cyber-security, OS]
---

**참고 원문:** Ghost, Lena’s Reversing Tutorial 풀이, Level 13, 14페이지 (PDF 메타데이터 작성일 2015-10-10). [원문 링크](https://t1.daumcdn.net/cfile/tistory/254B37505633AADB2B)

**환경:** Windows 7 VM / OllyDbg 1.10 / x86 32-bit / Intel 문법



## 1. 실습 목표와 범위

원문은 XoftSpy의 입력 처리와 등록 상태 표시를 분석하는 시나리오이다. 이 글에서는 API 호출, 입력 버퍼, 문자열 길이, 함수 반환값, 분기 및 상태 일관성을 관찰하는 기술을 학습한다. 실제 제품의 등록 우회 절차 대신 자체 테스트 프로그램으로 명령어 실습을 진행한다. 원문에서 관찰한 내용과 보충 설명을 구분한다.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42faa16a5aa4813b9bdaf1d8fc6ed763)


그림1. 초기 화면과 About 대화상자





> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42faa16a5aa4813b9bdaf1d8fc6ed763)





## 2. 전체 구성

- 프로그램 UI와 사용자 입력
- 기능별 Win32 API 분류
- API 호출 관찰, 버퍼와 문자열
- 함수 반환값, AL, 조건 분기, RETN
- 길이 비교와 반복문 분석




## 3\. 주요 API 정리 


| 기능 | API 예시 | 역할 |
| --- | --- | --- |
| 대화상자 | DialogBoxParamA, GetDlgItem | 대화상자와 컨트롤 핸들 |
| 문자열 입력 | GetDlgItemTextA, GetWindowTextA | 컨트롤 텍스트를 버퍼에 복사 |
| 메시지 | MessageBoxA, SendMessageA | 대화상자 표시 및 메시지 전달 |
| 레지스트리 | RegOpenKeyA, RegQueryValueExA, RegCloseKeyA | 설정 읽기 |
| 파일 | CreateFileA, ReadFile, WriteFile | 파일 및 데이터 I/O |
| INI | GetPrivateProfileStringA, GetPrivateProfileIntA, WritePrivateProfileStringA | 설정값 읽기·쓰기 |
| 문자열 | lstrcmpA, LoadStringA, MultiByteToWideChar | 비교, 로드, 인코딩 변환 |
| 시간 | GetLocalTime, GetSystemTime, GetFileTime | 시간 데이터 조회 |
| UI | CreateWindowExA, ShowWindow, UpdateWindow | 윈도우 생성 및 표시 |

Win32 API를 호출한다고 항상 커널 모드로 전환되는 것은 아닌것을 생각할것. 사용자 모드 라이브러리에서 처리가 끝나는 경우도 있다.




먼저 peviewer로 실행파일의 .radata의 섹션에서 import directory table을 확인해서 dll의 목록을 확인한다


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42faa16a5aa4813b9bdaf1d8fc6ed763)



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42faa16a5aa4813b9bdaf1d8fc6ed763)



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42faa16a5aa4813b9bdaf1d8fc6ed763)


그림2. PEview 또는 OllyDbg Names 창 — 자체 실습 프로그램의 Import 목록




API 호출과정은 다음과 같은 순서로 일어난다

```asm
1. XoftSpy.exe(PE 실행 파일)
2. Import Directory Table(필요한 DLL 및 Import 정보)
3. Windows PE Loader(DLL 로딩 및 함수 주소 해결)
4. IAT(Import Address Table 실제 API 함수 주소 저장) 
5. USER32.dll(GetWindowTextA 함수 실행)
```




즉, PE Loader가 수행하는 작업은 아래와 같다

1. EXE의 PE 헤더를 읽는다
2. PE 섹션들을 프로세스의 가상 주소 공간에 매핑한다
3. Import Directory Table을 참조한다
4. 필요한 DLL을 가상 메모리에 매핑한다
5. DLL의 Export Table을 이용해 함수 주소를 찾는다
6. IAT에 해결된 함수 주소를 기록한다
7. 필요한 초기화 작업을 수행한 뒤 entry point로 제어를 전달한다




이 글은 상용 제품의 등록·인증 우회 절차를 제공하지 않는다. 아래 실습은 API 인자, 문자열 버퍼, 반환값, 조건 플래그를 관찰하는 분석에 한정하며, 분기 실험은 직접 작성한 테스트 프로그램에서 수행한다.\n\n## 6. 함수 호출의 관계 및 데이터 흐름





> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42faa16a5aa4813b9bdaf1d8fc6ed763)





### STEP 1 - 사용자 입력 및 컨트롤 식별


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42faa16a5aa4813b9bdaf1d8fc6ed763)


각각의 컨트롤은 고유한 ID가 있으며 공통 데이터 교환 함수를 호출한다




- Registration Code 오른쪽 



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42faa16a5aa4813b9bdaf1d8fc6ed763)





- Registration Code왼쪽 



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42faa16a5aa4813b9bdaf1d8fc6ed763)





username


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42faa16a5aa4813b9bdaf1d8fc6ed763)





### STEP2 - PUSH와 CALL을 통한 객체 전달




첫번째 입력 컨트롤을 처리하는 코드를 기준으로 보자.

```c
LEA EDX,[ESI+71C]
PUSH EDX
PUSH 45C
PUSH EDI
CALL 0046257C
```




LEA EDX,\[ESI+71C\]는 해당 위치에 저장된 데이터를 읽는것이 아닌 주소 자체를 계산한다. 그 이후 계산한 객체 주소와 Control ID, 데이터 교환 관련 포인터를 스택에 전달한다.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42faa16a5aa4813b9bdaf1d8fc6ed763)





이후 새 스택프레임이 세팅되고 **0046257C 함수로 제어권이 이동한다**

### STEP -3 **0046257C 내부 함수 분석**

아래는 함수 프롤로그이다.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42faa16a5aa4813b9bdaf1d8fc6ed763)





이 함수는 실제 실행파일의 코드에서 GetWindowTextLength 와 GetWindowTextA를 모두 호출한다.MFC의 DDX(Data Dialog Exchange) 계열 함수로 추정할 수 있다.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42faa16a5aa4813b9bdaf1d8fc6ed763)



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42faa16a5aa4813b9bdaf1d8fc6ed763)





실제 바이너리에는 다음과 같은 호출 구조가 존재한다.

```c
CALL DWORD PTR [004705F8]  ; GetWindowTextLengthA
LEA ECX,[EAX+1]
...
CALL 0045E5FB
...
CALL DWORD PTR [004703F0]  ; GetWindowTextA
...
CALL 0045E5D3
```

핵심은 GetWindowTextA를 호출하기 전에 문자열의 길이를 먼저 확인하여 버퍼 공간을 준비한다는것이다.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42faa16a5aa4813b9bdaf1d8fc6ed763)


## STEP 4 - GetWindowTextA와 버퍼 저장


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42faa16a5aa4813b9bdaf1d8fc6ed763)


```c
int WINAPI GetWindowTextA(
    HWND  hWnd,
    LPSTR lpString,
    int   nMaxCount
);
```




```c
; 문자열 길이 확인
00462595  PUSH ESI
00462596  CALL DWORD PTR [004705F8] // 	GetWindowTextLengthA 호출

; 버퍼 크기 계산 및 준비
0046259C  LEA ECX,[EAX+1] //	문자열 길이 + NUL 공간 계산
0046259F  PUSH ECX
004625A0  MOV ECX,[EBP+10]
004625A3  PUSH EAX
004625A4  CALL 0045E5FB // // 버퍼 준비 함수로 추정

; GetWindowTextA 인자 전달
004625A9  PUSH EAX // 버퍼 포인터 전달
004625AA  PUSH ESI // 윈도우 핸들 전달
004625AB  CALL DWORD PTR [004703F0] // 	GetWindowTextA 호출

; API 호출 종료
004625B1  MOV ECX,[EBP+10]
```








> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42faa16a5aa4813b9bdaf1d8fc6ed763)



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42faa16a5aa4813b9bdaf1d8fc6ed763)



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42faa16a5aa4813b9bdaf1d8fc6ed763)



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42faa16a5aa4813b9bdaf1d8fc6ed763)





### STEP 5 문자열 결합 및 전처리


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42faa16a5aa4813b9bdaf1d8fc6ed763)





7\. AL, EAX 및 조건 분기 (원문 p.7–8)

EAX는 32비트 레지스터이며 AL은 하위 8비트다. TEST AL,AL은 AL만 검사한다.

| 명령어 | 동작 |
| --- | --- |
| TEST AL,AL | AL이 0이면 ZF=1 |
| CMP EAX,EBX | 두 값이 같으면 ZF=1 |
| JE / JZ | ZF=1일 때 분기 |
| JNE / JNZ | ZF=0일 때 분기 |
| JL | signed 비교에서 SF≠OF |
| JLE | signed 비교에서 ZF=1 또는 SF≠OF |

원문 p.10 마지막 문장의 JNZ 설명은 앞의 명령어와 모순된다. AL=1인 상태에서 TEST AL,AL을 수행하면 ZF=0이므로 JNZ 조건은 충족된다.

자체 산술 예제:

```asm
MOV EAX, 3
CMP EAX, 3
JNE different
MOV ECX, 10
JMP done
different:
MOV ECX, 20
done:
NOP
```

F8로 CMP 실행 전후의 EFLAGS를 확인하고 실제 EIP 이동을 기록한다. EAX는 CMP 실행으로 변경되지 않는다.

> \[IMAGE-06\] 자체 예제 CMP 실행 직전 및 직후 EFLAGS.


> \[IMAGE-07\] JNE 실행 직후 EIP 변화.


## 8. 반복문과 함수 복귀 (원문 p.8–10)

원문은 문자열 길이 비교, 반복문, 여러 반환 경로를 다룬다. 어셈블리의 반복문은 증가 명령, 비교 명령 및 이전 주소로 돌아가는 분기로 구현될 수 있다.

```asm
XOR EAX, EAX
loop_start:
INC EAX
CMP EAX, 5
JL loop_start
```

EAX가 5에 도달하면 반복문이 끝난다. MOVSX는 작은 signed 값을 큰 레지스터로 부호 확장한다. ADD는 산술 덧셈이다. 원문의 일부 반복문 설명은 문자열 분리로 표현되어 있지만, 제시된 ADD 명령 자체는 누적 연산을 수행한다.

RETN 8은 복귀 주소를 꺼낸 다음 ESP를 추가로 8바이트 증가시킨다. CALL 전후 스택을 기록할 때는 인자 전달 시점과 복귀 시점을 분리한다.

> \[IMAGE-08\] 반복문 카운터 및 CMP/JL 관찰.


> \[IMAGE-09\] 자체 함수 CALL 전후 ESP 및 EIP 관찰.


## 9. 메시지와 내부 상태의 차이 (원문 p.11–14)

원문에서는 성공 메시지와 About에 표시되는 상태가 서로 일치하지 않는 현상이 관찰된다. 이는 화면에 출력되는 문자열과 실제 내부 상태가 서로 다른 데이터 흐름에서 결정될 수 있음을 보여 준다.

보안 설계에서는 UI 메시지를 권한 검증의 근거로 사용하지 않아야 한다. 보호 대상 기능에서 권한을 별도로 검증하고 상태 변경과 저장의 일관성을 확보해야 한다. 원문 후반의 제품 등록 변경 방법은 이 가이드의 실습 범위에서 제외한다.

> \[IMAGE-10\] UI 상태와 내부 데이터 흐름의 관계를 설명하는 자체 작성 도식.


## 10. OllyDbg 단축키

| 단축키 | 기능 |
| --- | --- |
| Ctrl+N | Names |
| Ctrl+G | 주소 이동 |
| Alt+M | Memory Map |
| F2 | 실행 중단점 토글 |
| F7 | Step Into |
| F8 | Step Over |
| F9 | Run |
| Ctrl+F2 | Restart |

## 11. 실습 기록 체크리스트

- [ ] x86 자체 예제를 컴파일했다.
- [ ] API 인자와 반환값을 기록했다.
- [ ] Dump에서 출력 버퍼와 NUL을 확인했다.
- [ ] CMP/TEST의 피연산자 크기 및 EFLAGS를 비교했다.
- [ ] 분기 전후 EIP와 반복문 카운터를 기록했다.
- [ ] 함수 복귀 전후 ESP를 비교했다.
- [ ] UI 표시와 실제 데이터 상태를 구분하여 설명했다.

## 12. 참고 및 제한

원문: [Lena’s Reversing Tutorial 풀이 — Level 13](https://t1.daumcdn.net/cfile/tistory/254B37505633AADB2B), Ghost, 14p. 이전 학습: [LENA Reversing Level 10 · 11 — VB 런타임, 문자열 참조와 x86 제어 흐름 분석 (2026-12-07)](https://app.notion.com/p/42faa16a5aa481dfa416f80ff62c381a).

첨부 PDF를 확인하여 페이지별 내용과 어셈블리 개념을 정리했다. 별도의 실행 파일을 실행하지 않았으며 제품별 인증 우회 주소와 패치 지침은 제외했다. IMAGE-01\~10은 사진을 직접 삽입할 위치이며 이미지 파일은 업로드하지 않았다.

---
원본 실습 노트: [Notion 페이지](https://app.notion.com/p/42faa16a5aa4813b9bdaf1d8fc6ed763)
