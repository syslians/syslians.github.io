---
layout: post
title: "Windows 7 · OllyDbg 기반 x86 리버싱 실습 — MSVC 컴파일과 함수 호출 분석 (2026-12-01)"
date: 2026-12-01
categories: ["cyber-security","OS","vmware"]
notion_source: "https://app.notion.com/p/429aa16a5aa481d3bcb9e40f72a98179"
---

학습일: 2026-12-01

Windows 7 가상머신에서 Visual C++ 2008 Express Edition으로 32비트 PE 실행 파일을 생성하고 OllyDbg로 main 함수의 진입부터 스택 프레임 해제까지 추적한다. 이번 글에서는 실제 lv.exe 캡처의 주소와 레지스터 값을 중심으로 분석한다. 별도의 stack.cpp 함수 호출 예제는 후속 실습으로 구분한다.

## 1. Windows 7 실습 환경 및 프로젝트 생성

| 구성 요소 | 확인된 환경 |
| --- | --- |
| 가상화 | VMware Workstation |
| 게스트 | Windows 7 |
| IDE | Visual C++ 2008 Express Edition |
| 컴파일러 | MSVC 15.00.30729.01 (80x86) |
| 링커 | Microsoft Incremental Linker 9.00.30729.01 |
| 디버거 | OllyDbg |
| 프로젝트 플랫폼 | Win32 |

Windows 7은 지원이 종료된 운영체제이므로 격리 네트워크와 VM 스냅샷을 권장한다. 실제 VM의 RAM, vCPU 및 네트워크 설정은 사진에서 확인되지 않았다.

### 1.1 빈 프로젝트 생성

Visual C++ 2008에서 파일 → 새 프로젝트 → Visual C++ → 빈 프로젝트를 선택한다. 실습 프로젝트 이름은 최종적으로 lv이며 위치는 C:\\리버싱\\04\_테스트이다.


[실습 이미지 1 — Notion 원본에서 확인](https://app.notion.com/p/429aa16a5aa481d3bcb9e40f72a98179#429aa16a5aa480e6a66fd1055556da6d)


### 1.2 C++ 파일 추가

프로젝트에 새 항목 추가 → C++ 파일(.cpp)을 선택하고 이름을 lv로 지정한다.


[실습 이미지 2 — Notion 원본에서 확인](https://app.notion.com/p/429aa16a5aa481d3bcb9e40f72a98179#429aa16a5aa4807cb517eb75c581e478)


### 1.3 지역변수 실습 소스


[실습 이미지 3 — Notion 원본에서 확인](https://app.notion.com/p/429aa16a5aa481d3bcb9e40f72a98179#429aa16a5aa480d385fcf4be9cc76256)


```c++
#include <stdio.h>

int main()
{
    int num1 = 6;
    int num2 = 2;
    return 0;
}
```

이 코드는 두 지역변수의 저장과 main의 정상 반환을 관찰하기 위한 예제이다. add 호출이나 printf 출력은 포함하지 않는다.

## 2. CMD에서 MSVC 컴파일

탐색기의 주소 표시줄에서 Alt+D → cmd를 입력하거나 Visual Studio Command Prompt에서 소스 경로로 이동한다. 일반 CMD에서 cl이 인식되지 않으면 Visual Studio 전용 명령 프롬프트를 이용한다.

```shell
cd /d "C:\리버싱\04_테스트\lv\lv"
dir
cl lv.cpp /link /debug /opt:icf,ref
```


[실습 이미지 4 — Notion 원본에서 확인](https://app.notion.com/p/429aa16a5aa481d3bcb9e40f72a98179#429aa16a5aa480409e40d4652312507b)


실제 화면에서 처음 cd lv.cpp /link ... 를 입력해 경로 오류가 발생했다. cd는 디렉터리 이동 명령이며 컴파일은 cl로 실행한다. 수정한 명령으로 x86 컴파일러 및 링커가 실행된 것을 확인했다.

| 옵션 | 의미 |
| --- | --- |
| cl lv.cpp | C++ 컴파일 및 링크 |
| /link | 이후 옵션을 링커로 전달 |
| /debug | 링커 디버깅 정보 및 PDB 생성 |
| /opt:icf | 동일 COMDAT 병합 |
| /opt:ref | 참조되지 않는 COMDAT 제거 |

/DEBUG는 컴파일러의 /Zi와 다르며 /OPT는 링크 최적화이다. IDE의 Debug 표시가 별도로 실행한 cl 명령에 자동 적용되는 것은 아니다.

컴파일 결과 탐색기에서 lv.exe(36.0KB), lv.obj, lv.pdb(표시상 675KB)를 확인했다. .obj는 목적 파일, .exe는 PE 실행 파일, .pdb는 디버깅 정보 파일이다.

[실습 이미지 5 — Notion 원본에서 확인](https://app.notion.com/p/429aa16a5aa481d3bcb9e40f72a98179#429aa16a5aa4808890acfe7aed46a653)


## 3. main 함수 찾기와 브레이크포인트 설정

OllyDbg에서 Ctrl+O로 lv.exe를 열고 Alt+C로 CPU 창을 활성화한다. Disassembler 영역에서 Home 키를 사용한 실습 절차는 현재 코드 위치 및 함수 시작을 탐색하는 보조 조작으로 기록한다. Home 자체가 항상 main을 자동 식별하는 기능이라고 단정하지 않는다. 소스와 일치하는 두 지역변수 저장 및 반환 명령을 확인하고 00401000을 main 시작으로 식별한다. 필요하면 Ctrl+G로 해당 주소에 이동한다.

F2로 00401000에 브레이크포인트를 설정하고 F9로 도달한다. 정지 상태에서 F8로 한 명령씩 실행한다. CALL 내부로 진입하려면 F7을 이용한다. PE의 진입점은 CRT 초기화 코드일 수 있으므로 main과 동일시하지 않는다.

실제 디스어셈블리:

```asm
00401000  PUSH EBP
00401001  MOV EBP,ESP
00401003  SUB ESP,8
00401006  MOV DWORD PTR SS:[EBP-8],6
0040100D  MOV DWORD PTR SS:[EBP-4],2
00401014  XOR EAX,EAX
00401016  MOV ESP,EBP
00401018  POP EBP
00401019  RETN
```

## 4. 함수 프롤로그 — PUSH EBP


[실습 이미지 6 — Notion 원본에서 확인](https://app.notion.com/p/429aa16a5aa481d3bcb9e40f72a98179#429aa16a5aa4805e8ac0ca312fc7e7ef)


EIP=00401000이므로 PUSH EBP는 아직 실행되지 않았다. ESP=0012FF44, EBP=0012FF88이다. 스택의 \[0012FF44\]에는 반환 주소 0040113E가 저장되어 있으며 화면은 Local call from 00401139를 표시한다.

F8로 PUSH EBP를 실행한다.

ESP는 0012FF44에서 0012FF40으로 4바이트 감소한다. \[0012FF40\]에 이전 EBP 값 0012FF88이 저장되며 EBP 레지스터 자체는 아직 변하지 않는다. EIP는 00401001로 이동한다.

## 5. MOV EBP,ESP — 새 스택 프레임 기준점 설정


[실습 이미지 7 — Notion 원본에서 확인](https://app.notion.com/p/429aa16a5aa481d3bcb9e40f72a98179#429aa16a5aa480358486ebba673f199e)

[실습 이미지 8 — Notion 원본에서 확인](https://app.notion.com/p/429aa16a5aa481d3bcb9e40f72a98179#429aa16a5aa480ebbf03ed1bb36d5894)


MOV EBP,ESP는 ESP 레지스터의 값 0012FF40을 EBP에 복사한다. 이전 EBP는 이미 메모리에 저장되었으므로 덮어써도 복원할 수 있다. 실제 화면에서 EBP=ESP=0012FF40, EIP=00401003이다. 이 시점에는 지역변수 공간 8바이트를 아직 할당하지 않았다.

## 6. SUB ESP,8 및 지역변수 저장


[실습 이미지 9 — Notion 원본에서 확인](https://app.notion.com/p/429aa16a5aa481d3bcb9e40f72a98179#429aa16a5aa4808a9fc6e3919fd4cdb5)

[실습 이미지 10 — Notion 원본에서 확인](https://app.notion.com/p/429aa16a5aa481d3bcb9e40f72a98179#429aa16a5aa480c0b907da24de9d3a7e)

SUB ESP,8을 실행하면 ESP=0012FF38이 된다. EBP는 0012FF40에 유지된다. 8바이트 공간 확보 후 두 MOV 명령이 실제 값을 저장한다.

| 실제 주소 | EBP 상대 위치 | 내용 |
| --- | --- | --- |
| 0012FF44 | EBP+4 | 반환 주소 0040113E |
| 0012FF40 | EBP | 이전 EBP 0012FF88 |
| 0012FF3C | EBP-4 | num2 = 2 |
| 0012FF38 | EBP-8 | num1 = 6 (ESP) |

이번 MSVC 빌드에서는 num1이 EBP-8, num2가 EBP-4이다. 소스 선언 순서만으로 오프셋을 단정하지 않고 실제 디스어셈블리로 확인한다.

스택 창의 EBP-10, EBP-C에 표시된 값은 이 시점 ESP보다 낮은 주소에 있는 기존 데이터이며 현재 확보한 지역변수 공간에 해당하지 않는다.

## 7. XOR EAX,EAX — main의 반환값을 0으로 설정

XOR은 두 피연산자를 비교하여 분기하는 CMP와 달리 비트 단위 배타적 논리합의 결과를 목적지에 저장한다. 서로 다른 비트는 1, 같은 비트는 0이 된다.

| A | B | A XOR B |
| --- | --- | --- |
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

현재 EAX=00591C68이다. XOR EAX,EAX는 이 값의 각 비트를 자기 자신의 대응 비트와 XOR한다.

```txt
00591C68 = 00000000 01011001 00011100 01101000
00591C68 = 00000000 01011001 00011100 01101000
           -----------------------------------
XOR 결과 = 00000000 00000000 00000000 00000000
```

따라서 초기 EAX 값과 무관하게 자기 자신과 XOR하면 모든 비트가 0이 된다. 기계어 33 C0는 2바이트로, 일반적인 MOV EAX,0(5바이트)보다 짧다. 컴파일러는 정수 반환값 0을 설정하기 위해 이 명령을 사용했다.

eax가 0으로 세팅된것을 확인


[실습 이미지 11 — Notion 원본에서 확인](https://app.notion.com/p/429aa16a5aa481d3bcb9e40f72a98179#429aa16a5aa48009b9d1dccb96b2bb2c)


| 항목 | XOR 전 | XOR 후 |
| --- | --- | --- |
| EAX | 00591C68 | 00000000 |
| EIP | 00401014 | 00401016 |
| EFLAGS | 00000212 | 00000246 |
| ZF | 0 | 1 |
| PF | 0 | 1 |
| CF / OF | 0 / 0 | 0 / 0 |

ZF=1은 결과가 0이라는 의미이다. PF=1은 결과의 하위 바이트에 설정된 비트 수가 짝수(0개)라는 의미이다. XOR은 CF와 OF를 0으로 만들고 AF는 아키텍처상 미정의이다. 화면에서 AF가 0으로 표시되더라도 항상 0을 보장한다고 해석하지 않는다.

EAX가 0이라는 사실은 이 소스의 return 0과 대응한다. 아직 main이 종료된 것은 아니며, 이후 프레임 해제와 RETN이 남아 있다.

## 8. 함수 에필로그 — MOV ESP,EBP → POP EBP → RETN

### 8.1 MOV ESP,EBP

ESP=0012FF38에서 EBP 값 0012FF40으로 복원한다. 지역변수 공간 8바이트가 논리적으로 해제되지만 실제 바이트가 즉시 지워지는 것은 아니다.


[실습 이미지 12 — Notion 원본에서 확인](https://app.notion.com/p/429aa16a5aa481d3bcb9e40f72a98179#429aa16a5aa480f78b9ae0ca6540a325)


현재 EIP=00401018, ESP=EBP=0012FF40, EAX=0이다. 화면의 Stack \[0012FF40\]=0012FF88은 이전 프레임 포인터가 복원될 값임을 보여 준다.

### 8.2 POP EBP


[실습 이미지 13 — Notion 원본에서 확인](https://app.notion.com/p/429aa16a5aa481d3bcb9e40f72a98179#429aa16a5aa4804ba78ef77b4bce1e63)


POP EBP는 이전 EBP를 복원하고 스택 꼭대기를 반환 주소 위치로 이동한다. 아직 호출자로 제어권을 반환하는 것은 아니다.

### 8.3 RETN

RETN 실행 시 예상 동작:


[실습 이미지 14 — Notion 원본에서 확인](https://app.notion.com/p/429aa16a5aa481d3bcb9e40f72a98179#429aa16a5aa48076b759cc15c72b9248)


```txt
EIP ← [0012FF44] = 0040113E
ESP ← 0012FF48
EAX = 00000000
```

[실습 이미지 15 — Notion 원본에서 확인](https://app.notion.com/p/429aa16a5aa481d3bcb9e40f72a98179#429aa16a5aa480fcb83dcaa0555d1a2e)


반환 주소는 스택에서 EIP로 읽혀 호출자에게 제어 흐름이 복귀한다. EAX는 정수 반환값 0을 전달한다. main의 호출자는 일반적으로 CRT 시작 코드이며 이후 종료 처리를 수행한다. 첨부 사진은 POP EBP 직전까지만 제공되었으므로 POP 이후와 RETN 이후의 값은 관찰된 스택으로부터 계산한 예상값이다.

## 9. 레지스터 변화 종합

| 정지 시점 | EIP | ESP | EBP |
| --- | --- | --- | --- |
| main 진입 | 00401000 | 0012FF44 | 0012FF88 |
| PUSH 후 | 00401001 | 0012FF40 | 0012FF88 |
| MOV 후 | 00401003 | 0012FF40 | 0012FF40 |
| SUB 및 지역변수 저장 후 | 00401014 | 0012FF38 | 0012FF40 |
| XOR 후 | 00401016 | 0012FF38 | 0012FF40 |
| MOV ESP,EBP 후 | 00401018 | 0012FF40 | 0012FF40 |
| POP 후 (예상) | 00401019 | 0012FF44 | 0012FF88 |
| RETN 후 (예상) | 0040113E | 0012FF48 | 0012FF88 |

---

원본: [Notion](https://app.notion.com/p/429aa16a5aa481d3bcb9e40f72a98179)

이미지 15개는 원본 페이지의 해당 블록 링크로 연결했습니다. 이미지 파일 자체는 아직 GitHub로 이전하지 않았습니다.
