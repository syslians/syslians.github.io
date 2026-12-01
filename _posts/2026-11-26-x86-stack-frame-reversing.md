---
layout: post
title: "x86 Stack Frame의 이해와 어셈블리 기반 리버싱 실습"
date: 2026-11-26
categories: ["cyber-security","OS","Linux"]
notion_source: "https://app.notion.com/p/424aa16a5aa481769eeddd5d837f6d36"
---

> GCC 3.2.2 수업 예제를 기준으로 32비트 x86 AT&T 문법, 함수 호출 규약, 메모리와 레지스터의 데이터 이동을 분석한다. 주소는 교육용 가정이며 실제 측정값이 아니다.


| 레지스터 | 명칭 | 주요 역할 |
| --- | --- | --- |
| EAX | Accumulator | 연산 및 정수 반환값 |
| EBX | Base Register | 범용 데이터 저장 |
| ECX | Counter | 반복 및 범용 연산 |
| EDX | Data Register | 연산 및 범용 데이터 저장 |
| EBP | Base Pointer | Stack Frame 기준 주소 |
| ESP | Stack Pointer | 현재 Stack 최상단 주소 |
| EIP | Instruction Pointer | 실행할 명령어 위치 |
| EFLAGS | Flags Register | 연산 결과 및 CPU 상태 |


- CPU와 메모리의 관계


[실습 이미지 1 — Notion 원본에서 확인](https://app.notion.com/p/424aa16a5aa481769eeddd5d837f6d36#424aa16a5aa4803dab83de1e59c3c50d)

접미사


| 접미사 | 크기 | 예시 |
| --- | --- | --- |
| b (Byte) | 1바이트 | movb |
| w (Word) | 2바이트 | movw |
| l (Long) | 4바이트 | movl |
| q (Quadword) | 8바이트 | movq |


movl 출발지 , 목적지

movl -4(%ebp), %eax

stack stack memory → Register eax

메모리 주소 0x0FFC에 저장된 값 6을 EAX로 복사한다.

[실습 이미지 2 — Notion 원본에서 확인](https://app.notion.com/p/424aa16a5aa481769eeddd5d837f6d36#424aa16a5aa4801781b7c4c22e327a0e)

movl %eax, -4(%ebp)

EAX에 저장된 값 20을 메모리 주소 0x0FFC에 복사한다,


[실습 이미지 3 — Notion 원본에서 확인](https://app.notion.com/p/424aa16a5aa481769eeddd5d837f6d36#424aa16a5aa480a7b8aed1516b56ea79)

leal -4(%ebp), %eax

EBP-4의 주소를 계산해서 EAX에 저장한다. 메모리에 저장된 값 6은 읽지 않는다.


[실습 이미지 4 — Notion 원본에서 확인](https://app.notion.com/p/424aa16a5aa481769eeddd5d837f6d36#424aa16a5aa4801fb873c65ae9abdf82)

C와 비교하면 다음과 같다.


| C | Assembly |
| --- | --- |
| p = &A | leal -4( |
|  |  |

## 3. 실습 소스

원본 C는 어셈블리에서 추론한 코드이며 변수명은 임의이다.

```c
#include <stdio.h>

int add(int a, int b) {
    int A = a;
    int B = b;
    return A + B;
}
int main(void) {
    int A = 6;
    int B = 2;
    printf("%d\n", add(A, B));
    return 0;
}
```

예상 출력: 8

```asm
.text
.globl add
.type add,@function
add:
    pushl %ebp
    movl %esp, %ebp
    subl $8, %esp
    movl 8(%ebp), %eax
    movl %eax, -4(%ebp)
    movl 12(%ebp), %eax
    movl %eax, -8(%ebp)
    movl -8(%ebp), %eax
    addl -4(%ebp), %eax
    leave
    ret
.section .rodata
.LC0:
    .string "%d\n"
.text
.globl main
.type main,@function
main:
    pushl %ebp
    movl %esp, %ebp
    subl $8, %esp
    movl $6, -4(%ebp)
    movl $2, -8(%ebp)
    pushl -8(%ebp)
    pushl -4(%ebp)
    call add
    addl $8, %esp
    pushl %eax
    pushl $.LC0
    call printf
    addl $8, %esp
    movl $0, %eax
    leave
    ret
.section .note.GNU-stack,"",@progbits
```

## 4. main 프롤로그와 지역변수

pushl %ebp: ESP -= 4; Memory\[ESP\] = EBP.  
movl %esp, %ebp: EBP = ESP.  
subl \$8, %esp: ESP -= 8. 메모리를 초기화하지는 않는다.

```txt
주소       내용
0x0FF8    B = 2       <- ESP
0x0FFC    A = 6
0x1000    Saved EBP   <- EBP
0x1004    Return address
```

movl \$6, -4(%ebp)는 즉시값을 메모리에 기록한다. EAX는 변경되지 않는다. x86 little endian에서는 6이 낮은 주소부터 06 00 00 00으로 저장된다.

## 5. 인자 전달과 CALL


cdecl 예제에서는 오른쪽 인자부터 PUSH한다. 


```txt
pushl -8(%ebp): Memory[0x0FF8] -- 2 --> Memory[0x0FF4]
pushl -4(%ebp): Memory[0x0FFC] -- 6 --> Memory[0x0FF0]
call add:       다음 명령어 주소 --> Memory[0x0FEC]
                EIP --> add 시작 주소
```

CALL은 다음 명령어 주소를 저장하고 제어 흐름을 변경한다. 반환 위치는 addl \$8, %esp이다.

## 6. add 프롤로그와 전체 Stack Frame

```txt
낮은 주소
0x0FE0  | add B = ?      | EBP-8  <- ESP
0x0FE4  | add A = ?      | EBP-4
0x0FE8  | 0x1000         | Saved EBP <- EBP
0x0FEC  | 반환 주소      | EBP+4
0x0FF0  | a = 6          | EBP+8
0x0FF4  | b = 2          | EBP+12
0x0FF8  | main B = 2     |
0x0FFC  | main A = 6     |
0x1000  | main Saved EBP |
0x1004  | main 반환 주소 |
높은 주소
```

add의 EBP는 0x0FE8, ESP는 0x0FE0이다. main의 EBP는 메모리에 보존된다. 첫 번째 인자와 지역변수는 별개의 저장 위치이다.

## 7. 메모리와 레지스터 간 복사 실습

```txt
[0x0FF0: 6] -- Load --> [EAX: 6] -- Store --> [0x0FE4: 6]
[0x0FF4: 2] -- Load --> [EAX: 2] -- Store --> [0x0FE0: 2]

[0x0FE0: 2] -- Load --> [EAX: 2]
[0x0FE4: 6] ----------> [ALU: 2 + 6] --> [EAX: 8]
```

| 명령어 | 읽기 주소 | 쓰기 주소 | EAX |
| --- | --- | --- | --- |
| movl 8(%ebp), %eax | 0x0FF0 | - | 6 |
| movl %eax, -4(%ebp) | - | 0x0FE4 | 6 |
| movl 12(%ebp), %eax | 0x0FF4 | - | 2 |
| movl %eax, -8(%ebp) | - | 0x0FE0 | 2 |
| movl -8(%ebp), %eax | 0x0FE0 | - | 2 |
| addl -4(%ebp), %eax | 0x0FE4 | - | 8 |

유효 주소 = EBP + displacement. 이 과정에서 EBP와 ESP는 유지된다. ADD는 EFLAGS를 갱신한다. 결과 8에서 ZF, SF, CF, OF, PF는 모두 0이다. 정수 반환값 EAX는 CPU의 강제 규칙이 아니라 ABI 규약이다.

## 8. 에필로그와 반환

```asm
leave
ret
```

leave는 movl %ebp, %esp 및 popl %ebp와 동일한 효과이다. ret는 반환 주소를 EIP에 로드한다.

| 단계 | EBP | ESP | EAX |
| --- | --- | --- | --- |
| add 연산 완료 | 0x0FE8 | 0x0FE0 | 8 |
| mov ESP 복원 | 0x0FE8 | 0x0FE8 | 8 |
| pop EBP | 0x1000 | 0x0FEC | 8 |
| ret | 0x1000 | 0x0FF0 | 8 |
| addl \$8, %esp | 0x1000 | 0x0FF8 | 8 |

Stack 공간 해제는 기존 데이터를 0으로 지우는 것이 아니다.

## 9. printf와 문자열 포인터

```txt
.rodata: .LC0 --> [25][64][0A][00]  (%d\n\0)

EAX(8) --> pushl %eax
.LC0 주소 --> pushl $.LC0
CALL --> printf

printf 진입 Stack:
ESP+0  반환 주소
ESP+4  .LC0 주소
ESP+8  8
```

문자열 전체가 아니라 시작 주소를 전달한다. 정상 출력 시 printf 반환값은 2이고, main은 EAX를 0으로 설정한 후 반환한다.

## 10. 전체 실행 추적

| 명령어 실행 후 | EBP | ESP | EAX |
| --- | --- | --- | --- |
| main 프롤로그 | 0x1000 | 0x0FF8 | ? |
| push B | 0x1000 | 0x0FF4 | ? |
| push A | 0x1000 | 0x0FF0 | ? |
| call add | 0x1000 | 0x0FEC | ? |
| push EBP | 0x1000 | 0x0FE8 | ? |
| mov ESP, EBP | 0x0FE8 | 0x0FE8 | ? |
| sub 8 | 0x0FE8 | 0x0FE0 | ? |
| 인자 a 읽기 및 복사 | 0x0FE8 | 0x0FE0 | 6 |
| 인자 b 읽기 및 복사 | 0x0FE8 | 0x0FE0 | 2 |
| ADD | 0x0FE8 | 0x0FE0 | 8 |
| leave | 0x1000 | 0x0FEC | 8 |
| ret | 0x1000 | 0x0FF0 | 8 |
| 인자 정리 | 0x1000 | 0x0FF8 | 8 |
| push EAX | 0x1000 | 0x0FF4 | 8 |
| push .LC0 | 0x1000 | 0x0FF0 | 8 |
| call printf 직후 | 0x1000 | 0x0FEC | 8 |
| printf 반환 | 0x1000 | 0x0FF0 | 2 |
| 인자 정리 | 0x1000 | 0x0FF8 | 2 |
| mov \$0, EAX | 0x1000 | 0x0FF8 | 0 |

## 11. 컴파일과 Stack Alignment 오류 해결

최근 실습에서 발생한 오류:

```txt
cc1: error: '-mpreferred-stack-boundary=2' is not between 3 and 12
```

기본 컴파일 대상이 x86-64일 가능성이 높다. uname -m, gcc --version으로 확인한다. 정렬 단위는 2의 n승 바이트이며 2는 4바이트, 3은 8바이트, 4는 16바이트이다.

```bash
# Ubuntu
sudo apt install gcc gcc-multilib gdb binutils
# Rocky/CentOS 계열: 패키지 제공 여부 확인
sudo dnf install gcc glibc-devel.i686 libgcc.i686 gdb

# 일반 디버깅용
gcc -m32 -g -O0 -fno-omit-frame-pointer -fno-pie -no-pie stack.c -o stack
# 수업용 4바이트 정렬
gcc -m32 -g -O0 -mpreferred-stack-boundary=2 -fno-omit-frame-pointer -fno-pie -no-pie stack.c -o stack
gcc -m32 -O0 -mpreferred-stack-boundary=2 -fno-pie -S stack.c -o stack.s
file stack
readelf -h stack
objdump -d stack
# 수업 어셈블리 직접 빌드
gcc -m32 -g -no-pie lesson.s -o stack_exact
```

4바이트 정렬은 현대 라이브러리의 ABI 요구와 충돌할 수 있으므로 교육용으로만 사용한다. 최신 GCC 결과는 수업의 GCC 3.2.2와 다를 수 있다. 실제 VM에서 빌드 검증하지 않았다.

## 12. VS Code + GDB 실습

Remote SSH와 Microsoft C/C++ 확장을 설치한다. 구형 Linux는 최신 Remote SSH 서버와 호환되지 않을 수 있다.

.vscode/launch.json:

```json
{
  "version": "0.2.0",
  "configurations": [{
    "name": "x86 Stack Frame Lab",
    "type": "cppdbg",
    "request": "launch",
    "program": "${workspaceFolder}/stack",
    "cwd": "${workspaceFolder}",
    "stopAtEntry": true,
    "MIMode": "gdb",
    "miDebuggerPath": "/usr/bin/gdb",
    "setupCommands": [{"text":"-gdb-set disassembly-flavor att"}]
  }]
}
```

F5로 시작하고 Open Disassembly View를 사용한다. WATCH에는 $eax, $ebp, $esp, $eip, $eflags, $ebp-$esp, *(int *)($ebp-4), \*(int \*)(\$ebp+8)를 등록한다. 오프셋은 실제 어셈블리에서 확인한다.

```javascript
set disassembly-flavor att
break *main
break *add
run
display/i $pc
display/x $eax
display/x $ebp
display/x $esp
si
info registers
info frame
bt
x/12wx $esp
x/4bx $ebp-4
disassemble add
```

si는 명령어 하나, ni는 함수 호출을 건너뛰는 명령어 단위 실행이다. x/12wx는 4바이트 단위 12개를 16진수로 출력한다. VS Code Debug Console에서는 -exec info registers, -exec x/12wx \$esp 등을 사용한다.

## 13. 연습 문제

1. EBP=0x1000에서 subl \$8, %esp 이후 ESP는?
2. movl \$6,-4(%ebp)의 쓰기 주소는?
3. pushl -8(%ebp)는 EAX를 변경하는가?
4. CALL이 저장하는 주소는?
5. add EBP=0x0FE8에서 12(%ebp)의 주소는?
6. movl 8(%ebp),%eax의 결과는?
7. leal 8(%ebp),%eax의 결과는?
8. leave 이후 ESP가 가리키는 데이터는?
9. cdecl 인자 공간은 누가 정리하는가?
10. addl \$8,%esp는 메모리를 삭제하는가?

### 정답 및 해설

1. 0x0FF8 — 8바이트 감소.
2. 0x0FFC — EBP-4.
3. 아니다. ESP와 메모리가 변경된다.
4. CALL 다음 명령어 주소.
5. 0x0FF4 — 12는 0xC.
6. 6 — 메모리 내용.
7. 0x0FF0 — 유효 주소.
8. 반환 주소.
9. 호출자 main.
10. 아니다. ESP만 증가하며 데이터는 즉시 지워지지 않는다.


## 14. 분석 순서와 다음 학습

명령어 확인 → 피연산자 분류 → 유효 주소 계산 → Load/Store/ALU 확인 → 레지스터·메모리·플래그 변화 확인 → EIP 및 제어 흐름 확인.

다음 학습: CMP/TEST/JMP, 반복문과 배열, 포인터와 구조체, ELF/PE, 메모리 보호 기법, x86-64 ABI.

## 15. 공식 참고 문헌

- [Intel Software Developer Manuals](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) — Volume 1 Procedure Calls 및 Volume 2 명령어 명세.
- [System V ABI Intel386](https://www.uclibc.org/docs/psABI-i386.pdf) — Function Calling Sequence, Stack Frame.
- [GNU GDB: Examining Memory](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Memory.html)
- [GNU GDB: Registers](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Registers.html)
- [Microsoft VS Code C++ Debugging](https://code.visualstudio.com/docs/cpp/cpp-debug)
- [GCC x86 Options](https://gcc.gnu.org/onlinedocs/gcc/x86-Options.html)

채팅의 인터랙티브 그림은 Notion에서 읽을 수 있는 고정폭 텍스트 다이어그램과 추적표로 재구성했다. 참고 문헌 링크는 기존 글의 출처 및 GCC 공식 문서이며 이번 저장 과정에서 다시 열어 검증하지 않았다.

---

원본: [Notion](https://app.notion.com/p/424aa16a5aa481769eeddd5d837f6d36)

이미지 4개는 원본 페이지의 해당 블록 링크로 연결했습니다. 이미지 파일 자체는 아직 GitHub로 이전하지 않았습니다.
