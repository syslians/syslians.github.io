---
layout: post
title: "32비트 x86 리버싱 실습 — 스택 프레임, 문자열, 산술 연산과 CMP·EFLAGS (2026-11-27)"
date: 2026-11-27
categories: ["cyber-security","OS","Linux"]
notion_source: "https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f"
---

학습일: 2026-11-27 · FTZ 32비트 x86 Linux · GCC 3.2.2 · GDB · AT&T 문법


| 메모리 영역 | 저장되는 데이터 | 확인 방법 |
| --- | --- | --- |
| .text | 기계어 명령어 | disas main |
| .rodata | 문자열 상수 | x/s 주소 |
| .data | 초기화된 전역변수 | info files |
| .bss | 초기값이 0인 전역변수 등 | info files |
| Heap | malloc 동적 할당 영역 | info proc mappings |
| Stack | 지역변수, 인자, 반환 주소 | x/16wx \$esp |
| mmap | 공유 라이브러리 등 | info sharedlibrary |


gdb 문법

```asm
x/[개수][출력형식][단위크기] 주소
```

실제 매핑은 운영체제, ELF, ASLR에 따라 달라진다. 레지스터는 CPU 내부 상태이며 메모리 주소 자체와 구분한다.

| 레지스터 | 역할 |
| --- | --- |
| EAX | 범용 연산 및 정수 반환값 |
| EDX | 범용 연산 보조(모듈러 연산에서 나머지를 저장 등) |
| ESP | 현재 스택 꼭대기 |
| EBP | 이 실습에서 프레임 기준점 (최적화 시 생략 가능) |
| EIP | 다음 실행할 코드영역의 명령 주소 |
| EFLAGS | 연산 상태 및 제어 플래그 |

메모리 전체 관점에서 스택 메모리는 ebp를 기준으로 4바이트 블록 하나씩 내려가지만, 스택 메모리 관점에서는 쌓인다고 이해하는게 좋다. 이 부분이 좀 헷갈릴 수 있는데, 스택에 push될때마다 밑으로 쌓인다고 이해하는게 좋을것 같다.

스택 메모리는 4바이트 단위로 할당되고, 이는 기준점인 ebp의 메모리 주소에서 -4, -8 -12와 같은 형식으로 상대주소 계산으로 모두 접근 가능하다. ebp는 stack frame pointer라고도 하며 모든 메모리 접근은 ebp를 기준으로 주소 계산하여 포인터를 이동시키는것이라고 보면 좋다.

### 주소 계산: EBP - displacement

```txt
EBP=0xbffff758
0xbffff75c [4byte(32bit)]  [EBP+4]  복귀 주소
0xbffff758 [4byte(32bit)]  [EBP]    이전 EBP
0xbffff754 [4byte(32bit)]  [EBP-4]  a=6
0xbffff750 [4byte(32bit)]  [EBP-8]  b=2
0xbffff74c [4byte(32bit)]  [EBP-c]  c=8 ← ESP (12바이트 할당 시)
```

0x4=4, 0x8=8, 0xc=12, 0x10=16. 주소는 바이트 단위이며 int는 이 환경에서 4바이트, char는 1바이트이다. 현재 주소를 보면 c → 0 → 4 → 8 → c → 0 → 4 → 8 처럼 메모리주소가 4바이트씩 증가되며 16byte마다 자리올림을  하는  패턴이 반복된다. 이는 메모리 정렬과 4바이트 단위 주소 접근이 결합되어 나타나는 현상이다.

16진수는 한 자리에 0부터 15까지 표현할 수 있으며 9부터는 A \~ F 로 대응된다.

```javascript
0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 
A(10), B(11), C(12), D(13), E(14), F(15) 
```

```javascript
0xc + 0x4 = 0x10

0x10 + 0x4 = 0x14
0x14 + 0x4 = 0x18
0x18 + 0x4 = 0x1c
0x1c + 0x4 = 0x20
```

## 3. PUSH·POP·CALL·RET·LEAVE (함수 프롤로그 - 에필로그)

| 명령 | 동작 |
| --- | --- |
| pushl %ebp | ESP-=4; \[ESP\]=EBP |
| movl %esp,%ebp | EBP=ESP |
| subl \$0xc,%esp | ESP-=12; 공간 확보, 초기화 아님 |
| popl %ebp | EBP=\[ESP\]; ESP+=4 |
| call | 현재 실행 흐름의 다음 명령 주소를 스택에 저장 후 목적지로 이동 |
| leave | ESP=EBP; pop EBP |
| ret | EIP=\[ESP\]; ESP+=4 |

cdecl 함수 호출 예시: add(6,2)에서 b=2, a=6 순으로 push한 뒤 call. 프롤로그 후 \[EBP+8\]=6, \[EBP+12\]=2, \[EBP+4\]=복귀 주소, \[EBP\]=저장된 EBP. 호출자는 복귀 후 add \$8,%esp로 인자 정리.

```txt
CALL 직후       프롤로그 후         지역변수 할당 후
b: 2            b: 2                b: 2
a: 6            a: 6                a: 6
R ← ESP         R                   R
                old EBP ← EBP,ESP   old EBP ← EBP
                                    x: ? [EBP-4]
                                    y: ? [EBP-8] ← ESP
```

스택 해제는 데이터를 지우지 않는다. 단지 포인터가 이동하며 이후 호출에서 덮어쓸 수 있다.

## 4. MOV와 LEA — 값과 주소

```asm
movl $0x6,-0x4(%ebp)
mov  -0x4(%ebp),%eax
mov  %eax,-0x8(%ebp)
```


C 코드 추정: int a=6; int b=a; 각 변수는 독립된 객체이며 b에 값을 복사한다. 


일반 MOV는 메모리-메모리 피연산자 조합을 허용하지 않아 EAX를 경유한다. 상수는 메모리에 직접 저장할 수 있고 최적화 시 상수 전파 또는 불필요한 저장 제거가 가능하다. MOVS 같은 전용 문자열 명령은 예외다.

```txt
[EBP-4] = 6 ──읽기──→ EAX=6 ──쓰기──→ [EBP-8]=6
```

| 표현 | 동작 |
| --- | --- |
| mov %ebp,%eax | EBP 레지스터의 값 복사 |
| mov -4(%ebp),%eax | 해당 주소의 데이터 읽기 |
| lea -4(%ebp),%eax | 유효 주소 자체 계산 |
| mov %eax,-4(%ebp) | 메모리 쓰기 |
| sub \$4,%ebp | EBP 자체 감소 |

```asm
[level9@ftz tmp]$ cat lea.a

        .file   "lea.c"             # 원본 C 소스 파일 이름
        .text                       # 실행 코드가 저장되는 코드 섹션
.globl main                         # main을 전역 심볼로 선언
        .type   main,@function      # main 심볼을 함수 타입으로 지정

main:
        pushl   %ebp                # 이전 EBP를 스택에 저장 (ESP -= 4)
        movl    %esp, %ebp          # 현재 ESP를 EBP에 복사 (프레임 기준점 설정)
        subl    $8, %esp            # 지역변수를 위한 스택 공간 8바이트 확보

        movl    $6, -4(%ebp)        # [EBP-4]에 정수 6 저장 (int a = 6)

        leal    -4(%ebp), %eax      # EBP-4의 메모리 주소를 EAX에 저장
                                    # EAX = &a (데이터가 아닌 주소)

        movl    %eax, -8(%ebp)      # EAX에 저장된 주소를 [EBP-8]에 저장
                                    # int *p = &a

        movl    $0, %eax            # main 함수의 반환값 0 설정

        leave                       # movl %ebp, %esp + popl %ebp
                                    # 현재 스택 프레임 해제 및 이전 EBP 복원

        ret                         # 스택에서 복귀 주소를 EIP로 가져옴
                                    # ESP += 4, 호출자에게 제어권 반환

.Lfe1:                              # main 함수의 종료 위치 레이블
        .size   main,.Lfe1-main     # main 함수의 크기를 바이트 단위로 계산
        .ident  "GCC: (GNU) 3.2.2 20030222 (Red Hat Linux 3.2.2-5)"
                                    # 컴파일러 버전 정보    
```

### LEA 실행 이후 스택 메모리 구조

EBP가 0xbffff758이라고 가정해보자.

- Memory Address: 데이터가 저장된 시작 주소
- Raw Bytes (LE): 실제 메모리의 바이트 저장 순서
- 32-bit Value: CPU 또는 GDB가 해석한 정수 및 포인터 값

```asm
높은 주소
							         Stack Memory
Memory address         Raw Bytes(LE)        32-bit value
                 ┌──────────────────────┐
0xbfffdfdc       │        +0 +1 +2 +3   │ 0x42015574 
								 |        74 55 01 42   | Return Address
                 ├──────────────────────┤
0xbfffdfd8       │        f8 df ff bf   │ 0xbfffdff8   ← EBP (Saved EBP)
                 ├──────────────────────┤
0xbfffdfd4       │        06 00 00 00   │ 0x00000006 ← EBP-4 (a) ◀──┐
                 ├──────────────────────┤                            |
								 |					            | 0xbfffdfd4                 │
0xbfffdfd0       │        d4 df ff bf   │ ← EBP-8 (p)           --───┘
                 └──────────────────────┘ ← ESP
낮은 주소


                 ┌──────────────────────┐
EAX              │     0xbfffdfd4       │ LEA 실행 직후
                 └──────────────────────┘
```

1. p/x \$ebp-0x4 (변수 a의 주소)                       2. 변수 a의 실제 값 x/1dw \$ebp-0x4

[실습 이미지 9 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#426aa16a5aa4809ea4c9e95137afa7bd)

[실습 이미지 10 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#426aa16a5aa480e6b9f0eaa9fe542626)

3. eax에 저장된 주소                                    4. 포인터 p에 저장된 주소


[실습 이미지 11 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#426aa16a5aa4804aafe2de0cf9a35e87)

[실습 이미지 12 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#426aa16a5aa480b3856cca96412f4a8d)


5. 포인터 p를 역참조하여 변수  a의 값 확인


[실습 이미지 13 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#426aa16a5aa480bd9ceaf9a007345873)

리틀 엔디언으로 저장된 실제 바이트 확인

- x/4xb \$ebp-0x4, x/4xb \$ebp-0x8


[실습 이미지 14 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#426aa16a5aa4807eb522c92de4df8421)

MOV와 LEA의 핵심 차이


| 명령어 | eax에 저장되는 값 |
| --- | --- |
| movl -4(%ebp), %eax | 0x00000006 |
| leal -4(%ebp), %eax | 0xbfffdfd4 |


- 포인터는 어떻게 실제 메모리 주소를 찾아내는가?

CPU는 0xbfffdfd0 부터 4바이트를 읽고 리틀 엔디언 규칙에 따라 하나의 32비트 값으로 해석한다.


[실습 이미지 15 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#426aa16a5aa480fc9fd2ff92df9eac95)

LEA(Load Effective Address)는 해당 메모리의 데이터를 읽지 않고 유효 주소만 계산한다.


[실습 이미지 16 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#426aa16a5aa48018a720f81b51b7bc20)

어셈블리어로 역추적해보면 아래 C코드로 유추해볼 수 있다.

```asm
int main(void)
{
    int a = 6;
    int *p = &a;

    return 0;
}
```


| 표현 | 결과 | 의미 |
| --- | --- | --- |
| &p | 0xbfffdfd0 | 포인터 변수 자체의 주소 |
| p | 0xbfffdfd4 | 포인터에 저장된 주소 |
| &a | 0xbfffdfd4 | 변수 a의 주소 |
| \*p | 6 | 포인터가 가리키는 값 |
| a | 6 | 변수 a의 값 |

## 5. 문자열 배열

어셈블리 코드 


```asm
[level9@ftz tmp]$ cat array.a
        
        .file   "array.c"           # 원본 C 소스 파일 이름
        .section .rodata            # 읽기 전용 데이터 섹션

.LC0:                               # 문자열 상수의 시작 주소
        .string "abcde"             # NULL 포함 총 6바이트
                                    # Raw Bytes: 61 62 63 64 65 00

        .text                       # 실행 코드 섹션
.globl main                         # main을 전역 심볼로 선언
        .type   main,@function      # main을 함수 타입으로 지정

main:
        pushl   %ebp                # 이전 EBP를 스택에 저장
                                    # ESP -= 4
                                    # M32[ESP] = EBP

        movl    %esp, %ebp          # 현재 스택 프레임 기준점 설정
                                    # EBP = ESP

        subl    $20, %esp           # 지역변수 공간 20바이트 확보
                                    # ESP = EBP - 0x14

        movl    .LC0, %eax          # 문자열의 앞 4바이트 읽기
                                    # Raw Bytes: 61 62 63 64
                                    # EAX = 0x64636261

        movl    %eax, -16(%ebp)     # EAX의 데이터를 스택에 저장
                                    # M32[EBP-0x10] = 0x64636261
                                    # Raw Bytes: 61 62 63 64

        movw    .LC0+4, %ax         # 나머지 2바이트 읽기
                                    # Raw Bytes: 65 00
                                    # AX  = 0x0065
                                    # EAX = 0x64630065

        movw    %ax, -12(%ebp)      # 나머지 2바이트를 스택에 저장
                                    # M16[EBP-0xc] = 0x0065
                                    # 문자열 복사 완료

        leal    -16(%ebp), %eax     # 배열의 시작 주소를 EAX에 저장
                                    # EAX = EBP - 0x10
                                    # 메모리 역참조 없음

        movl    %eax, -20(%ebp)     # 배열의 시작 주소를 스택에 저장
                                    # M32[EBP-0x14] = EAX
                                    # 포인터 변수 초기화 (p = arr)

        movl    $0, %eax            # main 함수의 반환값 0 설정

        leave                       # 현재 스택 프레임 해제
                                    # movl %ebp, %esp
                                    # popl %ebp

        ret                         # 복귀 주소를 EIP에 저장
                                    # ESP += 4
                                    # 호출자에게 제어권 반환

.Lfe1:                              # main 함수 종료 위치
        .size   main,.Lfe1-main     # main 함수의 코드 크기 계산
        .ident  "GCC: (GNU) 3.2.2 20030222 (Red Hat Linux 3.2.2-5)"
                                    # 컴파일러 버전 정보
```

- gdb -q ./array 실행 후 레지스터 값 확인

info registers esp ebp eax eip

x/10xw \$esp


[실습 이미지 17 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#426aa16a5aa4803fb500c41bb3014d2e)

현재 시점 레지스터 상태 (main 함수 호출)


| 레지스터 | 현재 값 |
| --- | --- |
| EBP | 0x bf ff dd f8 |
| ESP | 0x bf ff dd dc |
| EIP | 0x 08 04 82 f4 |
| EAX | 0x1 |


disas main으로 디버깅 시작


[실습 이미지 18 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#426aa16a5aa48098bddec1457653c1ad)

현재 실행 대기중인 명령은 다음과 같다.

```asm
=> 0x080482f4 <+0>: push %ebp
```

현재 main함수를 호출한 시점에서 진입은 하였으나 main 함수의 프롤로그가 실행되지 않았으므로, 스택 프레임은 생성되지 않았다. 

현재 EBP - ESP 사이의 28 바이트는 호출자 함수의 스택 영역 및 main 함수 호출에 사용된 데이터가 포함된 공간이다. 

p/x \$ebp -\$esp


[실습 이미지 19 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#426aa16a5aa4805f9942c6d368927e57)


```asm
EBP -ESP = 0x bf ff dd f8 - 0x bf ff dd dc
				 = 0x1c
				 = 28 byte
```

호출자 함수 

call main

- 복귀 주소를 스택에 저장
- EIP를 main 시작 주소로 변경
- EBP는 변경하지 않음

2. main 진입 (현재 시점)

실행 제어권은 main으로 넘어왔지만 EBP는 여전히 호출자의 프레임의 기준이다.


| 레지스터 | 현재 값 |
| --- | --- |
| EBP | 0x bf ff dd f8 |
| ESP | 0x bf ff dd dc |
| EIP | 0x 08 04 82 f4 |
| EAX | 0x1 |

[실습 이미지 20 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#426aa16a5aa48081a262e3423be04a3a)

메인함수 시작. 

```asm
pushl %ebp
```


[실습 이미지 21 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#426aa16a5aa480b08357d344c9a9e5e5)

 **ESP를 먼저 4바이트 감소시키고, 변경된 ESP가 가리키는 메모리 주소에 현재 EBP의 값을 저장**

| 레지스터 | 현재 값 |
| --- | --- |
| EBP | 0x bf ff dd f8 |
| ESP | 0x bf ff dd d8 |
| EIP | 0x 08 04 82 f4 |
| EAX | 0x1 |


기존 ESP에서 한칸 아래에 공간을 만들고, 현재 EBP인 0x bf ff dd f8 주소를 저장한다.


[실습 이미지 22 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#426aa16a5aa48077b45bdc540904fd09)

ebp 기준점 재세팅. 

```asm
mov %esp,%ebp
```


| 레지스터 | 현재 값 |
| --- | --- |
| EBP | 0x bf ff dd d8 |
| ESP | 0x bf ff dd d8 |
| EIP | 0x 08 04 82 f4 |
| EAX | 0x1 |

[실습 이미지 23 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#426aa16a5aa4807790b8ead249c1e97e)

4. esp를 늘려 20바이트 5칸 스택 공간 확보

```asm
sub $0x14,%esp
```


| 레지스터 | 현재 값 |
| --- | --- |
| EBP | 0x bf ff dd d8 |
| ESP | 0x bf ff dd c4 |
| EIP | 0x80482fa |
| EAX | 0x1 |


esb에서 -0x14 바이트를 빼서 20바이트 확보.

0x14는 16진수이므로 1의 자리는 16\^1 = 16, 16\^0의 자리는 4로 16 + 4 = 20 바이트가 된다.


[실습 이미지 24 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#427aa16a5aa48019b5f9e200660442ff)

```asm
	0x bf ff dd d8
-	0x bf ff dd 14
--------------------
  0x bf ff dd c4
```


[실습 이미지 25 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#427aa16a5aa48055b5f8f5f1ea8da69f)

16\^1의 자리에 있는 A, B, C, D, E, F에서 1을 빼는 부분이 헷갈려서 다시 정리한다.

```asm
9  A  B  C  D  E  F
9  10 11 12 13 14 15

10진수에서 70 -4 = 66을 계산하는 과정과 동일한다.

70 - 4
--------
앞자리 7 - 1 = 6
뒷자리 10 - 4 = 6
66

D0 - 4
--------
앞자리 D - 1 = C(12)
뒷자리 16 - 4 = C(12) 
CC
```

```asm
연습
9  A  B  C  D  E  F
9  10 11 12 13 14 15 

0xD0 - 0x1 = 0xCF
0xD0 - 0x2 = 0xCE
0xD0 - 0x3 = 0xCD
0xD0 - 0x4 = 0xCC
0xD0 - 0x8 = 0xC8
0xD0 - 0x12 = 0x4

0xA0 - 0x1 = 0x9F
0xA0 - 0x2 = 0x9E
0xA0 - 0x3 = 0x9D
0xA0 - 0x4 = 0x9C
0xA0 - 0x8 = 0x98
0xA0 - 0x12 = 0x94

0xB0 - 0x1 = 0xAF 
0xB0 - 0x2 = 0xAE
0xB0 - 0x3 = 0xAD
0xB0 - 0x4 = 0xAC
0xB0 - 0x8 = 0xA8
0xB0 - 0x12 = 0xA4

0xB0 - 0x1 = 0xAF 
0xB0 - 0x2 = 0xAE
0xB0 - 0x3 = 0xAD
0xB0 - 0x4 = 0xAC
0xB0 - 0x8 = 0xA8
0xB0 - 0x12 = 0xA4

0xC0 - 0x1 = 0xBF
0xC0 - 0x2 = 0xBE
0xC0 - 0x3 = 0xBD
0xC0 - 0x4 = 0xBC
0xc0 - 0x8 = 0xB8
0xC0 - 0x12 = 0xB4

시작	-1	-2	-3	-4	-8	-12
A0	9F	9E	9D	9C	98	94
B0	AF	AE	AD	AC	A8	A4
C0	BF	BE	BD	BC	B8	B4
D0	CF	CE	CD	CC	C8	C4
E0	DF	DE	DD	DC	D8	D4
F0	EF	EE	ED	EC	E8	E4
100	FF	FE	FD	FC	F8	F4
```

5. 0x80483c8 메모리 주소에서 레지스터 eax로 값을 복사하고 eax에서 ebp -16 즉 아래로 네번째 칸에 값을 쓴다.

주의할점은 \$의 존재 유무. 


mov 0x80483c8은 해당 주소에 저장된 데이터이고, \$0x80483c8는 주소값 그 자체이다.

```asm
mov 0x80483c8,%eax
mov %eax,-0x10(%ebp)
```


[실습 이미지 26 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#427aa16a5aa48060bd4dd256f589488d)

[실습 이미지 27 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#427aa16a5aa480fe9a83cabcf664ff08)

61,62,63,64라는 값이 0xBFFFddc8에 저장되었다. 배열이 아닐까 의심해본다.

다시 10진수와 16진수 비교


| 10진수 | 16진수 |
| --- | --- |
| 4 | 0x04 |
| 8 | 0x08 |
| 12 | 0x0c |
| 16 | 0x10 |
| 20 | 0x14 |
| 24 | 0x18 |
| 28 | 0x1c |
| 32 | 0x20 |
| 36 | 0x24 |
| 40 | 0x28 |
| 44 | 0x2c |
| 38 | 0x30 |
| 44 | 0x34 |
| 48 | 0x38 |
| 52 | 0x3c |
| 56 | 0x40 |
| 57 | 0x44 |

6. 0x80483cc에 있는 값을 ax로 복사

```asm
mov    0x80483cc,%ax
```


[실습 이미지 28 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#427aa16a5aa480d9abf1c94fdab4d58f)

| 레지스터 | 크기 | 범위 |
| --- | --- | --- |
| EAX | 4바이트 | 전체 32비트 |
| AX | 2바이트 | 하위 16비트 |
| AH | 1바이트 | 8\~15번 비트 |
| AL | 1바이트 | 0\~7번 비트 |


[실습 이미지 29 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#427aa16a5aa480839d99e4a74151c545)

앞에서 4바이트를 복사하고 뒤에서 추가로 2바이트를 복사


[실습 이미지 30 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#427aa16a5aa48057b759c1d4031ebae7)

7. 레지스터 ax에 있는 값을 esp -12 메모리에 쓴다.

```asm
mov    %ax,-0xc(%ebp)
```


[실습 이미지 31 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#427aa16a5aa48012895cd0f7586a1f8d)

EAX에는 이전 MOV에서 처리한 데이터가 남아 있다.


[실습 이미지 32 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#427aa16a5aa48015ace1da039ca6e587)

8. lea 실행후 ebp-16 메모리 주소가 eax에 담기게 되고, eax는 배열의 시작 주소를 가리키게 된다.

```asm
lea    -0x10(%ebp),%eax
```

[실습 이미지 33 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#427aa16a5aa4801a9d9cd4b3fd627a55)

[실습 이미지 34 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#427aa16a5aa480339ff0c44b754f6b47)

9. LEA는 EAX에 배열의 시작 주소를 저장했다면, 이번에는 그 주소를 스택 메모리에 저장해서 메모리가 메모리를 가리키게 한다. 이게 포인터의 실체이다.

```asm
 mov    %eax,-0x14(%ebp)
```


[실습 이미지 35 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#427aa16a5aa480bcac93e0ab339100fd)

| 어셈블리 | C 코드 관점 |
| --- | --- |
| `lea -0x10(%ebp),%eax` | 배열의 시작 주소 계산 |
| `mov %eax,-0x14(%ebp)` | 포인터 변수 p에 주소 저장 |


[실습 이미지 36 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#427aa16a5aa480d691fae5e457eb486d)

main 함수의 종료 

```asm
=> 0x08048312 <+30>: mov $0x0,%eax  // return 0
   
```

eax에 들어있던 배열의 주소가 0으로 덮어씌워진다. 반환값 0 설정


[실습 이미지 37 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#427aa16a5aa480b3a8d6d3a5eb09d891)

11. 스택 프레임 해제

```asm
=> 0x08048317 <+35>: leave
```

leave는 다음 두 명령어와 동일한 동작을 수행한다.

```asm
mov %ebp,%esp
pop %ebp
```

esp가 ebp 위치로 이동하여 지역변수 공간을 반환


[실습 이미지 38 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#427aa16a5aa480e4890ace2c434e15c8)

leave 실행 후 esp는 4바이트를 증가시켜 반환주소를 가리킨다. 

[실습 이미지 39 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#427aa16a5aa480c9b914e5b0df8e819a)

[실습 이미지 40 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#427aa16a5aa480678358e392f80c0507)

12. 호출자로 복귀

```asm
ret
```


[실습 이미지 41 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#427aa16a5aa4805982c9cdf367c8c9e2)

| 레지스터 | 실행 전 | 실행 후 (실제) |
| --- | --- | --- |
| EIP | 0x08048318 | 0x42015574 |
| ESP | 0xbfffdddc | 0xbfffdde0 |
| EBP | 0xbfffddf8 | 0xbfffddf8 |
| EAX | 0x00000000 | 0x00000000 |

여기서 main 함수의 호출자는 \_\_libc\_start\_main 이라는것을 확인할 수 있다. 즉, main()에서 반환한 return 0;의 값을 libc에서 전달받아 처리하는 과정이다.


[실습 이미지 42 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#427aa16a5aa480e0b13bcca35c91399a)

[실습 이미지 43 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#427aa16a5aa4800eb86af50d7815db64)

[실습 이미지 44 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#427aa16a5aa480c39bb7f2f001f8d370)

## 6. ADD와 SUB 실습

### 덧셈: a=6, b=2, c=a+b

```asm
0x080482fa: movl $0x6,-0x4(%ebp)
0x08048301: movl $0x2,-0x8(%ebp)
0x08048308: mov -0x8(%ebp),%eax
0x0804830b: add -0x4(%ebp),%eax
0x0804830e: mov %eax,-0xc(%ebp)
0x08048311: mov $0x0,%eax
0x08048316: leave
0x08048317: ret
```

EAX: 2 → 8 → 0. 저장된 c는 8. ADD는 메모리 피연산자를 직접 읽을 수 있다.

### 뺄셈: a=6, b=2, c=a-b

```asm
0x08048308: mov -0x8(%ebp),%edx
0x0804830b: mov -0x4(%ebp),%eax
0x0804830e: sub %edx,%eax
0x08048310: mov %eax,-0xc(%ebp)
0x08048313: mov $0x0,%eax
0x08048318: leave
0x08048319: ret
```

AT&T는 source,destination 순서. EAX=6, EDX=2 → EAX=4 → c=4 → EAX=0 (main 반환값). 컴파일러가 두 레지스터를 사용했지만 sub -8(%ebp),%eax도 가능하다.


실제 로그: leave 후 EBP=0xbfffe178, ret 후 EIP=**0x42015574 (\_\_libc\_start\_main)**. 이 EBP는 호출자의 EBP이다. 


```javascript
# leave 실행 전 중단
b *0x08048318
run
# 기존 breakpoint가 먼저 걸리면 continue
set $old_ebp = $ebp
x/5xw $old_ebp-0xc
ni
x/1xw $esp
ni
x/3dw $old_ebp-0xc
```

덮어쓰지 않았다면 4,2,6이 남는다. 다른 실행 파일의 절대 주소는 서로 혼용하지 않는다.

## 7. CMP → EFLAGS → JE: 조건문

실제 je.a의 코드와 문자열:

```asm
.section .rodata
.LC0:
    .string "Do Not Jump\n"
.LC1:
    .string "Jump\n"
.text
.globl main
main:
    pushl %ebp
    movl %esp,%ebp
    subl $8,%esp
    movl $6,-4(%ebp)
    movl $6,-8(%ebp)
    movl -4(%ebp),%eax
    cmpl -8(%ebp),%eax
    je .L2
    pushl $.LC0
    call printf
    addl $4,%esp
    jmp .L3
.L2:
    pushl $.LC1
    call printf
    addl $4,%esp
.L3:
    movl $0,%eax
    leave
    ret
```

```txt
CMP: EAX(6) - [EBP-8](6) = 0
                ↓
             ZF = 1
                ↓
           JE 0x8048353
           /           \
       ZF=0            ZF=1
  0x8048344         0x8048353 (.L2)
  Do Not Jump       Jump
       ↓ JMP           ↓
           0x8048360 (.L3)
                 return 0
```

CMP \[Operand1\] \[Operand2\]


Operand2와 Operand1을 뺄셈하여 결과값이 0인지, 양수인지, 음수인지를 판단한다. Operand가 EAX이면 CMP 결과값을 확인하여 함수 성공및 실패 여부를 확인할 수 있다. 

CMP와 SUB는 뺄셈과 같은 플래그를 갱신하지만 CMP는 결과를 목적지에 저장하지 않는다. EAX는 6 유지. JE/JZ는 ZF=1일 때 분기, JMP는 지정된 메모리주소로 무조건 분기.

## 7.5 EFLAGS 


```txt
(gdb) display/x $eflags
7: /x $eflags = 0x346
(gdb) display/t $eflags
8: /t $eflags = 1101000110
(gdb) info reg eflags
eflags 0x346 [ PF ZF TF IF ]
```

```txt
bit  11 10  9  8  7  6  5  4  3  2  1  0
flag OF DF IF TF SF ZF  - AF  - PF  - CF
val   0  0  1  1  0  1  0  0  0  1  1  0
      0011 0100 0110 = 0x346
```


| 플래그 | 비트 위치 | 마스크 | 의미 |
| --- | --- | --- | --- |
| CF (Carry Flag) | 0 | 0x001 | 부호 없는 연산의 자리올림·빌림 |
| PF (Parity Flag) | 2 | 0x004 | 결과 하위 8비트의 짝수 패리티 |
| AF (Auxiliary Flag) | 4 | 0x010 | 하위 4비트 자리올림·빌림 |
| ZF (Zero Flag) | 6 | 0x040 | 연산 결과가 0인지 |
| SF (Sign Flag) | 7 | 0x080 | 연산 결과의 최상위 비트 |
| IF (Interrupt Flag) | 9 | 0x200 | 마스크 가능한 인터럽트 허용 |
| OF (Overflow Flag) | 11 | 0x800 | 부호 있는 정수 연산의 범위 초과 |

[실습 이미지 45 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#427aa16a5aa48074b032f90e5f108ced)

## 7.8 조건 분기 명령어


[실습 이미지 46 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#428aa16a5aa48050a264d99a9fc774d6)

중요한 점은 조건 분기 명령어가 직접 두 값을 비교하는것이 아니라 이미 EFLAGS에 저장된 상태를 검사한다는것. 

[실습 이미지 47 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#428aa16a5aa48016a7d2de38d16101ca)

- CMP (Compare)

```asm
cmp 출발지, 목적지

AT & T 문법에서는 다음과 같이 연산한다.
목적지 - 출발지 

예를 들어
mov $6, %eax
cmp $4, $eax

cmp에서는 6 - 4 를 수행 이후 비교 결과를 EFLAG에 반영
```


| 비교 연산 | 결과 | ZF | SF | OF | CF |
| --- | --- | --- | --- | --- | --- |
| 6 - 6 | 0 | 1 | 0 | 0 | 0 |
| 6 - 4 | 2 | 0 | 0 | 0 | 0 |
| 2 - 4 | -2 | 0 | 1 | 0 | 1 |
| 4 - 4 | 0 | 1 | 0 | 0 | 0 |

- JE, JNE, JLE, JG 비교


| 명령어 | 전체 이름 | C 조건 | EFLAGS 조건 |
| --- | --- | --- | --- |
| JE | Jump if Equal | a == b | ZF = 1 |
| JNE | Jump if Not Equal | a ≠b | ZF=0 |
| JLE | Jump If Less or Equal | a ≤ b | ZF=0 그리고 SF ≠OF |
| JG | Jump if Greater | a > b | SF ≠ OF |
| JL | Jump if Leass | a \< b | SF ≠ OF |
| JGE | Jump if Greater or Equal | a ≥ b | SF = OF |
| JMP | JUMP | 무조건 이동 | 검사하지 않음 |

비트 1은 예약되어 1로 읽힌다. 0x346과 0x246의 차이는 TF(0x100)이며 단일 단계 디버깅 과정에서 나타날 수 있다. CMP 자체가 TF나 IF를 설정하는 것은 아니다.

| Jcc | 분기 조건 |
| --- | --- |
| JE / JZ | ZF=1 |
| JNE / JNZ | ZF=0 |
| JG (signed) | ZF=0 AND SF=OF |
| JGE (signed) | SF=OF |
| JL (signed) | SF≠OF |
| JLE (signed) | ZF=1 OR SF≠OF |
| JA (unsigned) | CF=0 AND ZF=0 |
| JB (unsigned) | CF=1 |


[실습 이미지 48 — Notion 원본에서 확인](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f#427aa16a5aa4803c8427d538b84aa1b1)

## 9. 레이블, ELF, 역어셈블

| 소스 레이블 | 실행 파일 주소 | 역할 |
| --- | --- | --- |
| main | 0x08048328 | 함수 시작 |
| .LC0 | 0x08048414 | Do Not Jump 문자열 |
| .LC1 | 0x08048421 | Jump 문자열 |
| .L2 | 0x08048353 | 같을 때 분기 |
| .L3 | 0x08048360 | 두 경로 합류 |

컴파일러 → 어셈블리 레이블 → 어셈블러 기계어/재배치 → 링커 ELF → GDB 역어셈블. .L 임시 로컬 레이블은 기본적으로 심볼 테이블에 남지 않으므로 GDB에서는 main+43 등으로 표시한다. main+43은 명령 개수가 아니라 43바이트 오프셋이다.

```txt
JE 주소:        0x08048342
다음 명령 주소: 0x08048344
목적지:         0x08048353
상대 변위:      0x0f (15바이트)
예상 기계어:    74 0f
```

이전 대화의 0x11 예시는 JE 시작 주소 기준 차이로 잘못 계산한 것이다. 실제 상대 변위는 다음 명령 주소 기준이다. 기계어는 아래 명령으로 검증한다.

```javascript
x/2xb 0x08048342
x/i 0x08048342
p/d 0x08048353-0x08048328
x/s 0x08048414
x/s 0x08048421
shell nm -a je
shell readelf -s je
shell objdump -t je
```

printf 인자는 문자열 자체가 아니라 문자열 시작 주소이다. push \$.LC1 → \[ESP\]=0x08048421, call → 복귀 주소 저장, 호출 이후 add \$4,%esp → 인자 정리.

## 10. GDB 자동 출력 구성

```javascript
display/i $eip
display/x $eax
display/x $edx
display/x $ebp
display/x $esp
display/x $eflags
display/t $eflags
display/d ($eflags >> 6) & 1
display/8xw $esp
display/4xw $ebp-0x8
```

| 명령 | 기능 |
| --- | --- |
| run / continue | 실행 시작 / 재개 |
| ni / si | 한 명령 실행 (CALL 건너뜀 / 내부 진입) |
| disas main | 함수 역어셈블 |
| p/x \$eax | 레지스터 값 |
| x/10xw \$esp | 4바이트 10개 메모리 출력 |
| x/6cb 주소 | 문자 6개 |
| x/s 주소 | 널 종료 문자열 |
| info reg eflags | 플래그 이름 확인 |
| info display | 자동 출력 목록 |
| undisplay 번호 | 자동 출력 제거 |

CMP 직전 중단: b \*0x0804833f → run → ni → info reg eflags → ni → p/x $eip. ZF=1이면 EIP=0x08048353. 기존 프레임을 계속 읽으려면 프롤로그 이후 set $saved\_ebp=$ebp를 사용한다. leave 이후 $ebp는 호출자 기준이다.

## 11. 복습 문제

1. EBP=0xbffff758이면 EBP-0xc의 주소는?
2. PUSH 6 이후 ESP는 어떻게 변하는가?
3. mov -4(%ebp),%eax와 lea -4(%ebp),%eax의 차이는?
4. abcde 문자열의 바이트 수와 첫 EAX 로드 결과는?
5. AX=0x0065를 로드할 때 기존 EAX=0x64636261은 어떻게 변하는가?
6. sub %edx,%eax에서 EAX=6, EDX=2이면 결과는?
7. CMP에서 두 값이 같을 때 ZF와 EAX는?
8. EFLAGS=0x346에서 켜진 주요 플래그는?
9. JE 목적지가 0x08048353이고 다음 명령이 0x08048344이면 상대 변위는?
10. leave와 ret 이후 기존 메모리가 남는 이유는?

### 정답 및 해설

1. 0xbffff74c. 0xc=12.
2. ESP-4, 그 주소에 6 저장.
3. MOV는 내용 읽기, LEA는 주소 계산.
4. 널 포함 6바이트, EAX=0x64636261.
5. EAX=0x64630065. 상위 16비트 유지.
6. EAX=4.
7. ZF=1, EAX는 기존 값 유지.
8. PF, ZF, TF, IF.
9. 0x0f=15. 다음 명령 기준.
10. 포인터만 이동하고 데이터 자체를 지우지 않기 때문이다.


## 12. 다음 실습 체크리스트

- [ ] 동일한 예제를 -O0과 -O2로 비교
- [ ] CMP 직전 메모리 값을 바꾸어 JE의 양쪽 경로 확인
- [ ] signed / unsigned 조건 분기 비교
- [ ] CALL 전후 스택 및 복귀 주소 확인
- [ ] 배열과 포인터의 MOV / LEA 차이 재현

관련 자료: [스택 프레임과 GDB 실습 Space 페이지](https://chatgpt.com/space/page_3a10e5c8f8e481918b964b4f4d85353b)

참고: [Intel SDM](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html), [GDB 매뉴얼](https://sourceware.org/gdb/current/onlinedocs/gdb.html/), [GCC x86 옵션](https://gcc.gnu.org/onlinedocs/gcc/x86-Options.html).

기록 범위: 오늘 대화에 제공된 실제 로그와 설명용 계산을 구분하여 정리했다. 원본 C 코드가 없는 부분은 추정으로 표시했으며, 실제 FTZ VM에서 재실행한 것은 아니다.

---

원본: [Notion](https://app.notion.com/p/425aa16a5aa481b2a1c4dab2a03c295f)

이미지 48개는 원본 페이지의 해당 블록 링크로 연결했습니다. 이미지 파일 자체는 아직 GitHub로 이전하지 않았습니다.
