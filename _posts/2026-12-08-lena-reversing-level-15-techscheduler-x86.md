---
layout: post
title: "LENA Reversing Level 15 — TechScheduler 등록 루틴과 x86 제어 흐름 분석 (2026-12-08)"
date: 2026-12-08
pin: true
permalink: /posts/lena-reversing-level-15-techscheduler-x86/
categories: [cyber-security, OS]
---

**실습일:** <date start="2026-12-08" />

**환경:** Windows 7 / OllyDbg 1.10 / x86 32-bit Intel Assembly

**대상:** TechScheduler 6.01 Standard (강의 화면의 모듈명 Teksched)

**실습 범위:** 제공된 강의 자료를 기반으로 입력 검증, 메시지 출력 함수, 조건 분기, 예외 처리 및 패치 전후 코드의 차이를 분석한다. 실제 상용 제품의 사용권 획득이나 영구 등록 성공을 검증한 기록은 아니다. 실습은 분석 권한이 있는 환경에 한정한다.



## 1. 프로그램 흐름 분석

### STEP 1 — 프로그램 실행 및 초기 상태 확인

1. Teksched.exe를 실행한다. 사용자 메모에는 Tesched.exe로 표기되어 있으므로 실제 파일명은 로컬에서 확인한다.
2. 초기 배너의 평가판 잔여 기간 문구(사용자 메모: 5 days remaining for evaluation)를 확인한다.
3. Help → About → Use Reg Key를 선택한다.
4. First Name, Last Name, Registration Key 입력란을 확인한다.
5. 임의의 이름과 키를 입력한 후 Register를 클릭한다. 강의에서는 정수 변환 오류 메시지인 “is not a valid integer value”가 관찰된다.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa48110b754e88e8d06dcae)



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa48110b754e88e8d06dcae)


\[그림 1\] Help → About 화면 및 등록 입력창 


### STEP 2 — 문자열 참조 검색

OllyDbg CPU 창의 Search for → All referenced text strings에서 Search for text를 사용해 Enter a 를 검색한다. 문자열 주소가 아니라 해당 문자열을 참조하는 실행 명령어의 주소를 구분한다.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa48110b754e88e8d06dcae)


\[그림 2. Search for → All referenced text strings → Enter a\]




## 2. 첫 번째 입력값 검증 — First Name

프로그램 순서에 따라 입력 필드가 비어 있는 상태에서 Register 이벤트를 관찰한다. 



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa48110b754e88e8d06dcae)


\[그림3. 미입력 후 Register 클릭\]





> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa48110b754e88e8d06dcae)


\[그림4. Register클릭 후 004A52CA로 제어 흐름 이동\]

004A52CA로 제어이동이 되었다면 아래의 004A52CF 주소에서 F8을 실행하여 CALL명령을 실행한다





> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa48110b754e88e8d06dcae)


\[그림 5. CALL Tesksched.004391F8을 실행하여 메시지 박스 팝업\]




CALL 이후 바로 공통 처리 메시지박스로 이동하는 구조다. F8로 CALL을 실행하는 경우 모달 메시지 박스를 닫을 때까지 호출이 반환되지 않는다.  





그리고 004A52D4 주소에서 JMP 명령으로 004A5876으로 무조건 점프한다

## 3. 두 번째 입력값 검증 — Last Name

Ctrl+F2로 재시작하고 F9로 실행한 후 Help → About → Use Reg Key에서 First Name만 입력한다. 강의 메모의 두 번째 입력 검증 흐름은 다음과 같다.




\[그림 6. Fir\]


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa48110b754e88e8d06dcae)



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa48110b754e88e8d06dcae)


| 주소 | 관찰 내용 |
| --- | --- |
| 004A53B5 | Last Name 관련 문자열 참조 |
| 004A53BA | 메시지 출력 CALL |
| 004A53BF | 후속 JMP |




004A53BA에서 호출되는 함수는 “Enter a Last Name value now” 메시지 출력과 관련된다. 사용자 메모에는 JMP 목적지가 004A6876으로 기재되어 있으나 후속 강의 화면의 공통 처리 주소는 004A5876이다. 004A53BF의 실제 피연산자는 현재 자료에서 직접 확인되지 않아 오기 가능성으로 표시한다.

## 4. 세 번째 입력값 검증 — Registration Key

First Name과 Last Name을 채우고 키 입력란이 비어 있는 상태에서 발생하는 메시지를 분석한다.

```asm
004A53CD  JGE SHORT 004A53E8
004A53CF  CMP BYTE PTR SS:[EBP+8],0
004A53D3  JNZ 004A5876
004A53D9  MOV EAX,004A5958
004A53DE  CALL 004391F8
004A53E3  JMP 004A5876
004A53E8  LEA EDX,[EBP-144h]
004A53EE  MOV EAX,[EBP-0Ch]
```

\[그림 2 삽입 위치\] Key 미입력 메시지 및 공통 JMP — image(20261208-015127).png

### 4.1 레지스터 및 조건 해석

- MOV EAX,004A5958: 메시지 문자열의 주소에 해당하는 값을 EAX에 저장한다. 문자열 전체를 EAX에 저장하는 것이 아니다.
- CALL 004391F8: 공통 메시지 출력 루틴으로 관찰된다.
- JGE: SF와 OF가 같을 때 점프한다. 이전 플래그 생성 명령을 확인해야 정확한 비교 조건을 알 수 있다.
- CMP BYTE PTR \[EBP+8\],0: 해당 메모리의 1바이트 값을 0과 비교한다.
- JNZ: ZF=0일 때 점프한다.
- JMP: 플래그와 관계없이 목적지로 이동한다.

세 입력 검증 메시지의 공통점은 메시지 호출 이후 정상적인 다음 입력 처리로 계속 진행하지 않고 공통 처리 영역으로 이동하는 흐름이다.

\[그림 3 삽입 위치\] JGE 분기와 등록 입력 화면 — image(20261208-015150).png, image(20261208-015206).png

## 5. 입력 문자열 가공 및 정수 변환 예외

강의는 Registration Key가 입력된 경우 JGE 이후의 문자열 처리 구간과 정수 변환 오류 발생 위치를 추적한다.

```asm
004A53E8  LEA EDX,[EBP-144h]
004A53EE  MOV EAX,[EBP-0Ch]
004A53F1  CALL 004A43CC
004A53F6  LEA EDX,[EBP-144h]
004A53FC  LEA EAX,[EBP-24h]
004A53FF  CALL 004051F0
004A540B  CALL 0040524C
004A5410  MOV ECX,EAX
004A5412  SUB ECX,5
```

LEA는 주소 계산, MOV EAX,\[EBP-0Ch\]는 메모리에서 DWORD 값 읽기다. CALL 결과가 ECX로 옮겨진 뒤 5를 빼는 연산이 관찰된다. 함수 원형을 확인하기 전까지 EAX가 문자열 길이라는 해석은 가설로만 취급한다.

\[그림 4 삽입 위치\] 문자열 가공 구간 — image(20261208-015215).png

강의 화면에서는 004A5461의 CALL 0040A070을 실행하는 과정에서 ntdll 예외 처리 영역으로 진입하고, “is not a valid integer value” 메시지가 나타난다. 정수 변환과 관련된 예외라는 단서이지만 호출 함수의 정확한 원형과 예외 종류는 미확인이다.

```asm
CALL internal_handler
OR AL,AL
JE exception_path
```

OR AL,AL은 AL의 값을 유지하면서 ZF를 설정한다. 따라서 이 AL은 해당 예외 처리 문맥의 상태값일 수 있으며 제품 등록 성공 여부를 반환한다고 단정할 수 없다.

\[그림 5 삽입 위치\] CALL과 ntdll 예외 처리 — image(20261208-015223).png, image(20261208-015233).png

## 6. 강의의 패치 전후 화면 분석

강의에서는 정수 변환 호출 및 여러 조건 분기를 변경한 화면을 비교한다. 여기서는 해당 화면을 실행 흐름과 명령어 크기의 관점에서 해석한다. 상용 제품에 적용할 추가 패치 절차나 등록 키 생성 방법은 다루지 않는다.

### 6.1 CALL과 NOP

강의의 변경 전후 화면에서는 5바이트 near CALL과 동일한 길이의 NOP 영역을 볼 수 있다.

| 명령어 | 일반적인 기계어 길이 |
| --- | --- |
| CALL rel32 | 5 bytes |
| NOP (90h) | 1 byte |
| JE/JBE rel8 | 2 bytes |
| JMP rel8 | 2 bytes |
| JNZ rel32 | 6 bytes |

NOP은 원래 함수의 연산, 반환값 설정, 메모리 초기화 등의 부수 효과를 수행하지 않는다. 따라서 CALL을 제거한 것과 CALL이 성공적으로 끝난 것은 동등하지 않다.

\[그림 6 삽입 위치\] 강의의 CALL/NOP 비교 화면 — image(20261208-015304).png, image(20261208-015311).png

### 6.2 조건 분기와 무조건 분기

강의에서는 JE, JBE, JNZ의 실행 경로 차이를 관찰한다. 조건 분기는 EFLAGS에 의존하고 JMP는 의존하지 않는다.

| 명령어 | 점프 조건 |
| --- | --- |
| JE | ZF=1 |
| JNZ | ZF=0 |
| JGE | SF=OF |
| JBE | CF=1 또는 ZF=1 (unsigned 비교) |
| JMP | 항상 |

SI는 ESI의 하위 16비트이므로 CMP SI,2BCh는 16비트 값의 비교다. CMP는 비교 결과를 SI에 다시 저장하지 않는다.

\[그림 7 삽입 위치\] 조건 분기 비교 화면 — image(20261208-015320).png, image(20261208-015331).png, image(20261208-015342).png, image(20261208-015353).png

## 7. RETN 및 스택 복귀 구조

강의에서 004A5839의 RETN 직전 스택이 다음과 같이 관찰된다.

```txt
ESP = 0012E3D4
[0012E3D4] = 004A5841
[0012E3D8] = 0012E570  ; next SEH record
[0012E3DC] = 004A58BB  ; SE handler
```

RETN을 실행하면 스택 최상단의 004A5841이 EIP에 복원되고 ESP는 4바이트 증가한다. RETN 10h처럼 추가 인자가 붙은 경우에는 인자 영역까지 정리하지만, 여기서는 C3 단일 바이트 RETN이다.

```txt
실행 전: EIP = 004A5839, ESP = 0012E3D4
실행 후: EIP = 004A5841, ESP = 0012E3D8
```

\[그림 8 삽입 위치\] RETN 및 스택 — image(20261208-015402).png, image(20261208-015413).png

## 8. 결과 메시지 및 공통 정리 루틴

강의에는 “Registration Key accepted!”와 “Registration Key Failed!”라는 두 메시지 경로가 제시된다. 메시지 출력 여부와 실제 제품의 등록 상태, 재실행 이후의 지속성은 서로 다른 검증 항목이다.

공통 정리 영역 004A5876부터는 XOR EAX,EAX, POP EDX, POP ECX, POP ECX, MOV DWORD PTR FS:\[EAX\],EDX 및 여러 내부 CALL이 관찰된다. XOR EAX,EAX는 EAX를 0으로 만들고, FS:\[0\] 접근은 32비트 Windows의 SEH 체인 복원과 관련된 전형적인 형태다. 뒤에 이어지는 호출이 지역 데이터 정리 함수인지 여부는 별도의 확인이 필요하다.

\[그림 9 삽입 위치\] 성공·실패 메시지 구간 및 공통 정리 — image(20261208-015140).png

\[그림 10 삽입 위치\] 강의의 결과 메시지 화면 — image(20261208-015423).png

## 9. AL·EAX·EBP 관점에서 정리

| 관찰 대상 | 의미 |
| --- | --- |
| EAX | 반환값, 문자열 포인터 및 임시 연산값 등 문맥별 사용 |
| AL | EAX 하위 8비트 |
| SI | ESI 하위 16비트 |
| EDX | 주소 또는 연산 인자로 사용되는 범용 레지스터 |
| \[EBP-0Ch\] | 현재 프레임의 지역 변수 위치 |
| \[EBP+8\] | 프레임 기준 양의 오프셋, 인자일 가능성 |
| ESP | 반환 주소와 SEH 관련 레코드 추적 |
| EFLAGS | CMP/TEST/OR 등 이후 조건 분기의 기준 |

이 실습에서 공통 메시지 호출과 예외 처리 루틴을 구별하는 것이 중요하다. 모든 CALL이 등록 검증 함수인 것은 아니며 AL을 사용하는 조건 분기 역시 같은 의미를 갖지 않는다.

## 10. 참고 자료 및 검증 범위

- 사용자 제공 실습 메모와 강의 화면 18장 (2026-12-08).
- 강의 화면 출처 표기: 형님IT 리버싱 책(김정우 강사), 화면에 표시된 593–595쪽 및 인접 페이지.
- 관련 실습: [LENA Reversing Level 10 · 11 — VB 런타임, 문자열 참조와 x86 제어 흐름 분석 (2026-12-07)](https://app.notion.com/p/42faa16a5aa481dfa416f80ff62c381a).

주소는 제공 자료에 기반하며 Windows 버전, 모듈 베이스 및 실행 파일 버전에 따라 달라질 수 있다. 특히 ntdll 주소를 다른 환경에 그대로 적용하지 않는다. 첨부 그림은 삽입 위치와 파일명을 기록했으며 실제 이미지 업로드는 하지 않았다. 직접 바이너리를 실행하거나 영구 등록 상태를 검증하지 않았다. 원본 Lena 목차상의 레벨 번호는 별도 확인하지 않고 사용자가 지정한 Level 15를 제목에 유지했다.

---
원본 실습 노트: [Notion 페이지](https://app.notion.com/p/430aa16a5aa48110b754e88e8d06dcae)
