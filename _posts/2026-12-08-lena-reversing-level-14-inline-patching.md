---
layout: post
title: "LENA Reversing Level 14 — 다중 상태 분석과 Inline Patching 실습 (2026-12-08)"
date: 2026-12-08
pin: true
permalink: /posts/lena-reversing-level-14-inline-patching/
categories: [cyber-security, OS]
---

**실습일:** <date start="2026-12-08" />

**환경:** Windows 7 / OllyDbg 1.10 / 32-bit x86 Intel Assembly / PEview

**대상:** DVDMenuStudio.exe (공개 Level 14 풀이에서 사용한 바이너리)



## 1. 문제의 목적 — 왜 인라인 패치가 필요한가?

Tuts4You의 원본 목차에서 Level 14는 보다 복잡한 프로그램 구조와 인라인 패치 입문을 다룬다. [원본 목차](https://forum.tuts4you.com/files/file/1307-lenas-reversing-for-newbies/)

이번 문제의 핵심은 하나의 함수에서 만들어진 상태값이 여러 분기로 전달될 때 그 데이터의 생산자, 소비자, 명령어 크기와 스택 상태를 파악하고, 기존 코드 공간이 부족한 상황에서 별도 코드 영역으로 제어를 이동시켰다가 복귀하는 구조를 이해하는 것이다. 이러한 것을 인라인 패치라고 한다




실습 목표 및 순서

Name,Serial, unlock code를 입력하고 ok를 눌렀을떄 등록이 성공되었다는 내용을 출력하는 메시지 박스가 실행되도록 해야함




또는 프로그램을 실행했을때 구매 및 등록 팝업이 실행되지 않고 등록된 상태로 시작되어야한다




1. 이벤트 추적
2. 상태값 생성 위치 확인
3. 명령어 길이 측정
4. Code Cave 설계
5. 덮어쓴 명령어 복원
6. 정상복귀




## 2. STEP 1 — 프로그램 실행 흐름 파악

OllyDbg에서 대상 EXE를 열고 F9로 실행한다. 등록 입력 창에서 입력값을 바꾸어 표시되는 메시지를 관찰한다. 모달 창이 열려 있는 동안 F8로 호출을 실행했다면 창을 닫아야 해당 호출에서 복귀할 수 있다.

기록할 항목: 입력값, 표시된 메시지, 창의 제목, 발생 시점, 모듈명, 재현 여부.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)








프로그램을 실행하면 ShareWare라는 메시지박스가 나오고, continue, Buy, Enter Reg, Code, Exit 이라는 4개의 메뉴가 존재한다. 





continue 클릭 



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)











Buy 클릭 



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)








Enter Reg Code 



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)


 





RegCode에서 아무것도 입력하지 않고 OK 눌렀을때 박스 문자열을 확인 



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)





Name만 입력하고 OK 클릭했을때 메세지 박스 문자열 확인 



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)





Name과 Serial 7자리 입력하고 Ok 클릭시 실행되는 메시지 박스 문자열 확인 



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)





Name과 Serial 8자리 입력후 OK 클릭시 실행되는 메시지 박스 문자열 확인 



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)





Name, Serial 8자리, Unlock Code를 입력하고 OK를 클릭했을때 실행되는 메시지 박스 문자열 확인 



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)








Exit은 메인 프로세스를 term하고 종료한다.




## 3. STEP 2 — 최초 BP 설정: 메시지 박스 문자열으로 코드 역추적

크게 타이머 API를 출발점으로 하는 방식과 문자열 출력 이벤트를 기점으로 역추적하는 방식이 있다. 이번글에서는 프로그램 실행후 메시지박스에서 출력되는 문자열을 기반으로 역추적하는 방식으로 진행해보겠다.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)


Please Enter your name문자열이 있는 00522375, please check Serial Number 문자열이 있는 00522390 주소에 브레이크 포인트를 건다.




그리고 Name과 Serial을 입력했을때 출력되는 메시지 박스의 문자열 The registration code seems to be not valid 문자열이 있는 004DC1B1 주소에 브레이크 포인트 설정


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)





Ctrl + F2 로 재시작하고 Enter reg.code클릭


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)





004DC1B1로 제어 흐름 이동


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)





해당 주소의 위로 올리면 004DC19D 주소에서 CMP EAX, 3 을 실행한다. 만약 EAX 값이 3이면 비교 결과값이 zf=0이므로 jnz는 점프하지 않고 다음 명령어를 실행한다. 아래로 계속 실행하고 The registration code seems to be not valid 문자열을 출력하는 메시지 박스가 실행된다. 현재 상황이다


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)





004DC19D 주소에 브레이크포인트를 걸고 프로그램을 재시작후 Reg code에 값을 입력하고 ok를 누른다.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)





004DC19D 주소로 이동되었다면 레지스터 창에서 EAX값이 3인지 확인한다.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)





아래로 조금 내리다보면 004DC1C0 주소에서 CMP EAX,4 명령을 실행한다. 만약 eax의 값이 4라면 zf=0이므로 JNZ명령이 점프하지 않고 다음 명령어를 실행하고 아래로 내리다보면 Thank you for your support 문자열을 출력하는 메시지 박스가 실행된다. 



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)






> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)





그리고 아래 004DC1DE를 보면 004DC277로 무조건 점프한다.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)








004DC1C0 주소에 브레이크 포인트를 건다. 그리고 004DC1C0 아래를 보면 EAX 비교 결과 값이 5이면 zf=0이므로 JNZ는 점프하지 않고 다음 명령어를 실행하고 아래로 내려가 004DC1F5에서 Kernel32라이브러리의 ExitProcess를 호출한다.





> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)





그리고 004DC1FB에서 004DC277로 무조건 SHORT 점프해서 MOV ECI,ECX를 실행하고 DVDMenus. 005A5CF를 호출한고 이후 레지스터 값들을 모두  POP 하고 스택 프레임을 해제한다.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)






> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)





004DC1DE에 브레이크 포인트를 건다.




그리고 004DC1E3 주소에서 밑으로 내리다보면 004DC1FD 주소에서 CMP EAX,6 을 실행ㅇ한다. 마찬가지로 EAX 결과값이 6이면 zf=0이므로 JNZ에서 점프되지 않고 다음 명령들을 실행한다.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)





그 아래의 004dC207에서 user32 라이브러리에서 KillTimer를 호출한다.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)





함수에서 user32.KillTimer에서 반환값을 받고 그 아래의 004DC20D에서 004DC277로 무조건 SHORT JMP를 한다




그리고 004DC20F에서 CMP EAX,0A를 수행하한다. 0A 이면 zf=0 이 되고 jnz에 의해  다음 명령어들을 실행하고 그 아래 004DC219 주소에서 user32 라이브러리에서 killTimer를 호출한다. 아래로직들이 차례대로 실행된다.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)





0A 부분은 다른 함수들보다 조금 복잡하다. killTimer아래에 아래코드가 있다. 


```c
004DC21F  MOV EDX,DWORD PTR [EDI] // 객체 첫번쨰 DWORD 읽기
004DC221  MOV ECX,EDI             // 객체 주소를 ECX로 전달
004DC223  CALL DWORD PTR [EDX+C0] // 테이블에서 함수 주소를 읽고 호출 
```




이는 C++ 객체의 가상 함수 호출로 추정된다. 



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)





C0h = 192이고 32비트 함수 포인터는 4바이트이므로 192 / 4 = 48 


EDX의 가상 함수 테이블의 시작 주소라면 인덱스 48, 즉 49번째 함수를 호출하는 구조이다.




그 다음에는 함수 반환값을 검사한다.

```c
004DC229  TEST EAX,EAX
004DC22B  JE SHORT 004DC277
```

아마도 이는 C++ 코드로 NULL 검사하는 코드일것 같다.

```c
if (objA = NULL) {
	goto END;
}
```

 


그다음으로 반환값을 다음 함수의 인자로 사용한다. 


```c
004DC22D  MOV ECX,EAX
004DC22F  CALL 005BEFAB

004DC234  TEST EAX,EAX
004DC236  JE SHORT 004DC277

004DC238  MOV ECX,EAX
004DC23A  CALL 004C0130

004DC23F  JMP SHORT 004DC277
```




마찬가지로 004DC241 주소에 CMP EAX, 0B를 수행하고 결과값이 0B라면 JNZ에 의해 zf=0 이 되고 아래 명령어들이 실행된다. 





그리고 004DC24B에서 user32의 killTimer를 호출하고 004DC251 005C1A49를 호출한다. 



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)





004DC241에 브레이크 포인를 건다




```asm
004DC241   > \83F8 0B       CMP EAX,0B                                            
004DC244   .  75 31         JNZ SHORT DVDMenuS.004DC277
004DC246   .  50            PUSH EAX                                 ; /TimerID
004DC247   .  8B47 1C       MOV EAX,DWORD PTR DS:[EDI+1C]            ; |
004DC24A   .  50            PUSH EAX                                 ; |hWnd
004DC24B   .  FF15 B4575E00 CALL DWORD PTR DS:[<&USER32.KillTimer>]  ; \KillTimer
004DC251   .  E8 F3570E00   CALL DVDMenuS.005C1A49  // 객체 설정 및 설정 데이터 접근
004DC256   .  8B40 04       MOV EAX,DWORD PTR DS:[EAX+4]
004DC259   .  6A 00         PUSH 0
004DC25B   .  68 B03C6400   PUSH DVDMenuS.00643CB0                   ;  ASCII "ResetToolbars"
004DC260   .  68 1CF16300   PUSH DVDMenuS.0063F11C                   ;  ASCII "Settings"
004DC265   .  8BC8          MOV ECX,EAX
004DC267   .  E8 255C0E00   CALL DVDMenuS.005C1E91  // 반환값을 이용한 툴바 처리 
004DC26C   .  85C0          TEST EAX,EAX            // eax가 0이면 zf=1
004DC26E   .  74 07         JE SHORT DVDMenuS.004DC277 // JE 실행 004DC277 로 점프
004DC270   .  8BCF          MOV ECX,EDI                // eax가 0이 아니면 zf=0 해당 명령어 실행
004DC272   .  E8 99190000   CALL DVDMenuS.004DDC10   

[[공통 처리 루틴과 함수 종료]  
004DC277   >  8BCF          MOV ECX,EDI                 // eax가 0일때 호출
004DC279   .  E8 51040D00   CALL DVDMenuS.005AC6CF   // 공통 함수 추정
004DC27E   .  8B4D F4       MOV ECX,DWORD PTR SS:[EBP-C] // 레지스터 및 SEH 체인 복원
004DC281   .  5F            POP EDI                      // 스택 프레임 해제 및 함수 복귀 
004DC282   .  5E            POP ESI
004DC283   .  5B            POP EBX
004DC284   .  64:890D 00000>MOV DWORD PTR FS:[0],ECX // 현재 스레드의 SEH 


004DC28B   .  8BE5          MOV ESP,EBP
004DC28D   .  5D            POP EBP
004DC28E   .  C2 0400       RETN 4

RETN 4는 반환주소 4바이트와 추가 스택인자 4바이트를 정리한다

ESP     RETURN Address  4byte 
ESP + 4 Timer ID        4byte
ESP + 8 호출자의 스택  



```




이번 0Bh 분기에서는 settings와 ResetToolbars라는 문자열이 등장하기 때문에 프로그램의 설정값을 읽고 툴바를 초기화하는 로직으로 추정할 수 있다. 



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)














## 4. STEP 3 — 상태값과 조건 분기의 관계 파악

여러 값에 대한 EAX 비교하는 코드가 연속으로 등장하며, CMP이후 결과 값을 바탕으로 JNZ, JMP를 하는 패턴이 반복된다. 


- 함수 초반부에 EAX 값이 설정된다
- 이후 여러 상수와 EAX를 비교하는 코드가 연속해서 등장한다
- 조건 분기에 따라 서로 다른 메시지 및 내부 처리 루틴이 실행된다
- 일부 상태 처리 과정에서 EAX가 다시 변경되거나 상태값이 재설정된다

```c
CMP EAX,3
JNZ SHORT DVDMenuS.004DC1C0
CALL user32.killTimer
CALL DVDMenus(The registration Code is not a valid)

CMP EAX,4
JNZ SHORT DVDMenus. 004DC1E3
CALL user32.killTimer
CALL DVDMenus(Thank you for your support! )
JMP DVDMenuS. 004DC277

CMP EAX, 5
JNZ SHORT DVDMenuS 
CALL user32.killTimer 
CALL kernerl32.ExitProcess
JMP SHORT DVDMenus. 004DC277


CMP EAX, 6
JNZ SHORT DVDMenus 
CALL user32.killTimer
JMP SHORT DVDMenuS. 004DC277

CMP EAX,0A
JNZ SHORT DVDMenus 
CALL kill TImer 
MOV ECX,EAX
CALL <Pointer>
TEST EAX,EAX
JE <004DC277>

JMP SHORT 

CMP EAX,0B

```




이 코드는 자체 설명 예제이며 DVDMenuStudio의 실제 디스어셈블리가 아니다. 각 값의 의미는 해당 분기의 코드와 동적 실행 결과에서 확인해야 한다




최종적으로 추정되는 프로그램 구조 


아마도 전체적인 상위 함수는 다음과 같은 타이머 이벤트 핸들러에서 timerId를 기준으로 분기하고 있을 가능성이 높다

```c++
void OnTimer(Window *self, unsigned int timerId)
{
    if (timerId == 10)
    {
        KillTimer(self->hWnd, timerId);

        ObjectA *a = GetObjectA(self);

        if (a != NULL)
        {
            ObjectB *b = GetObjectB(a);

            if (b != NULL)
            {
                Execute(b);
            }
        }
    }
    else if (timerId == 11)
    {
        KillTimer(self->hWnd, timerId);

        Object *obj = GetObject();
        Settings *settings = obj->settings;

        int result = ReadSetting(
            settings,
            "Settings",
            "ResetToolbars",
            0
        );

        if (result != 0)
        {
            ResetToolbars(self);
        }
    }

    CommonHandler(self);
}
```




## 4.5 004DC04C 주소부터 Goto를 통해 역추적

004DC04C 주소에서 마우스를 위로 올리면 004DC04C 주소에서 점프된것을 확인할 수 있다. jump from 004DC04C를 마우스 우클릭하고 Go to JNZ 004DC04C를 클릭하여 이동한다.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)






> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)





그 바로 위의 코드를 보면 CMP EAX,2를 수행한다.




004DC049 주소를 마우스로 클릭하고 보조창을 확인하면 004DBE01에서 Jump한것을 확인할 수 있다. Jum pfrom 004DBE01을 마우스 우클릭하고 Go to를 클릭하여 해당 주소로 이동한다. 



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)





004DBE01 주소에서 마우스를 위로 올리면 004DBDFE 주소에서 CMP EAX,7 명령을 수행한다. 해당 주소를 클릭하고 보조창을 보면 004DBA9 주소에서 온것을 확인할 수 있다. 마찬가지로 GO to 로 해당주소로 간다. 



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)





004DBDA9 주소에서 위로 코드를 올리면 004DBD80 주소와 004DBD81에서  함수 프롤로그를 학인할 수 있다. 



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)






> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)


004DBD9E 주소에서 MOV 명령으로 \[EBP + 8\] 스택에 저장된 값을 EAX에 저장한다. 004DBDA4 주소에서 CMP EAX,1 명령을 수행하고 EAX값이 3이라면 즉 같다면 004DBDA9 주소의 JNZ 명령에 의해 004DBDFE 주소로 점프된다.

004DBD9E 주소에 브레이크 포인트를 걸고 ctrl + f2로 재시작한다.  프로그램이 시작되면 해당 주소에서 브레이크가 걸린다.




 스택 창에서 EBP + 8 에 저장된 값을 확인하면 1이 저장되어 있다. 1은 이 함수의 인자값이다. 



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)





F9를 한번더 실행하면 EBP + 8의 값이 2로 바뀐것을 확인한다.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)





F9를 한번더 실행하고 EAX로 값이 복사되었는지 확인한다. 



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)





프로그램이 실행되었다면 Enter reg code를 클릭한다


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)





Name, serial 8자리, Unlock code를 입력후 Ok를 클릭한다




004DBD9E 주소에서 EBP + 9이 3인지 확인


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)





한번더 F9를 눌러 EAX에 3이 들어왔는지 확인 



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)





004DC19D에서 CMP EAX,3 을 실행한다. 현재 EAX의 값이 3이므로 비교결과는 0이 되고, zf =1 이 된다. 따라서 분기하지 않고 004DC1A2 가 실행된다.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)





## 5. STEP 4 — 왜 기존 명령어만 교체할 수 없는가?

이 예제의 난점은 새 명령어의 바이트 길이가 기존 명령어보다 커서 뒤의 PUSH 명령까지 덮어써진다는 점이다. 기존 명령어를 덮어쓸 때 반드시 명령어 경계를 기준으로 계산해야 한다.

| 명령어 | 일반적 길이 |
| --- | --- |
| XOR EAX,EAX | 2 bytes |
| MOV AL,imm8 | 2 bytes |
| MOV EAX,imm32 | 5 bytes |
| PUSH EBX / PUSH ESI | 각각 1 byte |
| JMP rel8 | 2 bytes |
| JMP rel32 | 5 bytes |
| NOP | 1 byte |

JMP rel8의 변위 범위는 -128\~127바이트이며 기준은 JMP 다음 명령어의 주소다. JMP rel32는 32비트 상대 변위를 사용한다.

문제는 패치 명령이 길어지는 것 자체가 아니라 덮어쓴 명령어가 실행되지 않아 원래 레지스터 및 스택 상태가 달라질 수 있다는 것이다.

## 6. STEP 5 — 자체 제작 바이너리에서 Inline Patch 준비

이하 주소는 학습용 예시이며 실제 DVDMenuStudio의 수정 주소가 아니다. 다음 프로그램은 라이선스 또는 권한 검사가 없는 숫자 출력 프로그램으로, 동일한 기계어 구조를 의도적으로 구성한다.

```c++
#include <stdio.h>
extern "C" __declspec(naked) int ReadMode()
{
    __asm {
        xor eax,eax
        inc eax
        push ebx
        push esi
        pop esi
        pop ebx
        ret
    }
}
int main()
{
    printf("Mode: %d\n", ReadMode());
    return 0;
}
```

x86 Native Tools Command Prompt에서 컴파일:

```shell
cl /Od /Zi /Fe:mode_lab.exe mode_lab.cpp /link /DEBUG /INCREMENTAL:NO
```

원본 실행 시 예상 출력은 Mode: 1이다. 디버거에서 ReadMode의 실제 주소는 심볼 또는 main의 CALL을 통해 찾는다. 명령어 길이와 주소는 빌드에 따라 확인한다. 원본 EXE를 별도 백업한다.

### 6.1 원본 코드 관찰

예시 주소 배치:

```asm
00401000  33 C0       XOR EAX,EAX
00401002  40          INC EAX
00401003  53          PUSH EBX
00401004  56          PUSH ESI
00401005  5E          POP ESI
00401006  5B          POP EBX
00401007  C3          RET
```

- 00401000\~00401004: 총 5바이트.
- 00401005: 덮어쓴 구간 다음 명령어.
- 목표: 연산 결과를 3으로 바꾸되 PUSH/POP 균형 유지.

여기서는 단순 MOV EAX,3도 5바이트이므로 뒤의 PUSH 두 개를 덮어쓴다. 그 상태에서 원래 POP이 실행되면 잘못된 값을 스택에서 꺼낼 수 있다.

## 7. STEP 6 — PEview에서 Code Cave 후보 검증

PEview에서 ImageBase, SectionAlignment, FileAlignment 및 .text 섹션의 VirtualAddress, VirtualSize, SizeOfRawData, PointerToRawData, Characteristics를 확인한다.

VA = 실제 로드 베이스 + RVA

File offset = PointerToRawData + (RVA - 섹션 VirtualAddress)

두 번째 식은 해당 위치가 실제 섹션의 파일 데이터 범위에 속하는 경우에만 적용된다.

Code Cave 판단 기준:

- 실행 가능한 메모리인지 확인.
- 연속된 여유 바이트가 충분한지 확인.
- 코드나 데이터에서 참조되는 영역인지 확인.
- 디스크에 저장할 경우 실제 raw 데이터 범위인지 확인.
- 00/CC 패딩만 보고 안전하다고 단정하지 않는다.

공개 풀이 A와 B는 서로 다른 빈 공간 후보를 사용했다. 동일 주소를 모든 버전에 적용할 수 없다는 좋은 예다. 실제 실습 파일에 안전한 공간이 없다면 자체 프로그램에 별도의 실행 코드 영역을 마련하거나 메모리 관찰 실습까지만 진행한다.

\[실습 캡처 4\] PEview와 OllyDbg Memory Map

## 8. STEP 7 — Code Cave에서 새 코드 실행 및 복귀

자체 제작 실습 파일에 실행 가능한 여유 공간이 00402000에 확보되었다고 가정한다. 실제 주소는 반드시 직접 확인한다.

```txt
원래 함수
    ↓ JMP
별도 실행 코드 영역
    ↓ 새로운 연산
    ↓ 덮어쓴 원래 PUSH 복원
    ↓ JMP
원래 함수의 다음 명령어
```

예시 패치 설계:

```asm
; 원래 함수의 처음 5바이트
00401000  JMP 00402000

; Code Cave (예시)
00402000  MOV EAX,3
00402005  PUSH EBX
00402006  PUSH ESI
00402007  JMP 00401005

; 원래 함수의 남은 코드
00401005  POP ESI
00401006  POP EBX
00401007  RET
```

OllyDbg에서 자체 제작 파일의 Code Cave에 먼저 Space(Assemble)로 코드를 작성한다. 다음으로 원래 함수의 시작에 JMP를 작성한다. 명령어 크기와 경계를 다시 확인하고 F2로 원래 함수 시작, Code Cave 시작, 복귀 위치에 각각 BP를 설정한다.

레지스터와 플래그는 원래 함수의 계약과 호출자 사용 여부를 기준으로 보존 여부를 판단한다. 이 예제는 호출자에게 EFLAGS를 반환하지 않는 일반 정수 반환 함수다.

## 9. STEP 8 — 패치 전후 레지스터와 스택 검증

함수 진입 시 ESP를 S라고 한다. \[S\]는 호출자가 저장한 반환 주소다.

| 관찰 시점 | 예상 EAX | 예상 ESP |
| --- | --- | --- |
| 함수 진입 | 이전 값 | S |
| Cave에서 MOV 실행 후 | 3 | S |
| PUSH EBX 실행 후 | 3 | S-4 |
| PUSH ESI 실행 후 | 3 | S-8 |
| 원래 POP ESI 실행 후 | 3 | S-4 |
| POP EBX 실행 후 | 3 | S |
| RET 실행 후 | 3 | S+4 |

F7/F8로 단계별 확인한다. 마지막 RET에서 EIP가 원래 호출자의 다음 명령어로 돌아가고 EAX가 3인지 확인한다. 예상 출력은 Mode: 3이다.

메모리에서 정상 실행된 것과 디스크에 패치가 저장된 것은 다르다. 자체 제작 바이너리에 한해 OllyDbg의 Copy to executable 기능이 지원되는 경우 별도 파일로 저장하고, 새 파일을 다시 열어 동일한 결과가 나오는지 검사한다. 저장 이전과 이후의 원본 해시와 변경 파일 해시를 구분해 기록한다.

\[실습 캡처 5\] 원본 코드와 Code Cave, 복귀 위치
\[실습 캡처 6\] EAX/ESP 변화 및 출력 비교

## 10. 실습 체크리스트

- [ ] 원본 바이너리 백업 및 파일 버전 확인
- [ ] 불필요한 API BP 제거
- [ ] CALL 전후 EAX 및 AL 관찰
- [ ] CMP/TEST와 EFLAGS 연결 확인
- [ ] 덮어쓸 전체 명령어 길이 계산
- [ ] PE 섹션과 파일 오프셋 확인
- [ ] 자체 바이너리의 별도 실행 영역 작성
- [ ] 덮어쓴 PUSH 및 원래 복귀 위치 보존
- [ ] EAX와 ESP 전후 비교
- [ ] 재실행 및 원본 복구 가능 여부 확인

## 11. 참고 자료와 검증 범위

- [Tuts4You — Lena's Reversing for Newbies 원본 목차](https://forum.tuts4you.com/files/file/1307-lenas-reversing-for-newbies/)
- [maple19out — Level 14 분석](https://maple19out.tistory.com/76): 메시지 API를 통한 분석 출발점 및 PE 섹션 검토.
- [sean — Level 14 DVDMenuStudio](https://sean.tistory.com/336): 다중 상태 비교와 명령어 공간 제약.
- 관련 문서: [LENA Reversing Level 10 · 11 — VB 런타임, 문자열 참조와 x86 제어 흐름 분석 (2026-12-07)](https://app.notion.com/p/42faa16a5aa481dfa416f80ff62c381a).

원본 강의 목차와 두 공개 풀이의 검색 결과를 대조했다. 강의 영상 및 실제 바이너리는 직접 실행하지 않았으며, 위의 자체 제작 코드 및 레지스터 표는 예상 동작을 기술한 것이다. 실제 제품의 등록 상태를 강제로 변경하는 패치나 등록 키는 포함하지 않았다. 이미지가 제공되지 않아 캡처 자리만 표시했다.

---
원본 실습 노트: [Notion 페이지](https://app.notion.com/p/430aa16a5aa481aeb523c74b39669f82)
