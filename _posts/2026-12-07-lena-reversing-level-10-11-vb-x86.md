---
layout: post
title: "LENA Reversing Level 10 · 11 — VB 런타임, 문자열 참조와 x86 제어 흐름 분석 (2026-12-07)"
date: 2026-12-07
pin: true
permalink: /posts/lena-reversing-level-10-11-vb-x86/
categories: [cyber-security, OS]
---

**실습일:** <date start="2026-12-07" />
**환경:** Windows 7 / OllyDbg 1.10 / x86 32-bit Intel 문법



## 1. 실습 환경 및 분석 도구

| 도구 | 분석 목적 |
| --- | --- |
| OllyDbg | 실행 흐름, 레지스터, 스택, 메모리 관찰 |
| PEview | PE 헤더, 섹션, Import Table 확인 |
| NuMega SmartCheck | VB 프로그램의 이벤트 및 런타임 동작 관찰 |
| VB Decompiler Lite 11 | 폼과 이벤트 핸들러의 구조 파악 |

참고 해설은 Level 10에서 SmartCheck 및 VB Decompiler를 함께 활용하고, Level 11에서는 등록 상태와 AL 레지스터를 조작하여 함수의 리턴값을 조작하는 실습이다. 



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42faa16a5aa481dfa416f80ff62c381a)


그림1. level11 exe 파일 





## 2. Level 10 — Visual Basic 이벤트 기반 프로그램

VB 응용 프로그램은 버튼 클릭이나 폼 로딩 등의 이벤트에 대응하는 핸들러를 실행한다. MSVBVM50.dll은 VB5 런타임이며, 디스어셈블리에서는 런타임의 이름 또는 ordinal을 통한 호출이 관찰될 수 있다.

참고 해설에서는 메시지 이벤트를 SmartCheck로 관찰하고 VB Decompiler에서 폼 이벤트와 함수 프롤로그를 확인한다. 





exeinfo 프로그램으로 파일 정보를 확인한다.




ep section은 .text 영역이고 아래 executable 항목을 보면 Microsoft Visual C++ 이다. 



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42faa16a5aa481dfa416f80ff62c381a)


그림2. Exeinfo PE파일로 파일정보 분석







실행파일을 실행해보면 설치 파일이다. 경로를 지정후 설치


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42faa16a5aa481dfa416f80ff62c381a)


그림3. 프로그램 실행 






> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42faa16a5aa481dfa416f80ff62c381a)


그림4. 프로그램 설치 후 실행 





register 버튼을 클릭하면 password 입력을 받고, 아무 키나 입력해본다.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42faa16a5aa481dfa416f80ff62c381a)





해당 Error메시지를 출력하는 메시지 박스문자열을 먼저 찾는다. 



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42faa16a5aa481dfa416f80ff62c381a)






> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42faa16a5aa481dfa416f80ff62c381a)


해당주소를 더블클릭해서 브레이크 포인트를 걸고 주변부 코드를 확인한다.




### 2.1 문자열 데이터와 실행 코드 구분

Tut.ReverseMe1.exe의 실습 화면에서 다음 주소가 확인되었다.

| 주소 | 관찰 내용 |
| --- | --- |
| 00401E50 | Congratz 메시지 |
| 00401E70 | 실패 메시지 |
| 00401EF0 | Nag Screen 본문 |
| 00401168 | 당시 EIP |

문자열이 저장된 주소는 CPU가 실행하는 명령어 주소와 동일한 개념이 아니다. UTF-16LE 문자열은 일반적인 영문 문자에서 문자당 2바이트를 차지하며, 예를 들어 S는 53 00으로 표현된다. 데이터 편집과 명령어 Assemble을 구분해야 한다.

> \[IMAGE-04\] Unicode 문자열 데이터 화면 — image(20261207-052120).webp


### 2.2 XREF와 포인터 전달

XREF(Cross Reference)는 특정 데이터나 함수가 다른 코드 위치에서 참조되는 관계다. PUSH에 문자열 주소가 들어 있다면 문자열 자체가 아니라 포인터가 스택에 전달된다. 동일한 문자열이 여러 결과 경로에 등장할 수 있으므로 그것만으로 비교 키나 인증 조건이라고 단정할 수 없다.

> \[IMAGE-05\] All referenced text strings 화면 — image(20261207-052940).png


### 2.3 CALL과 반환값의 생명주기

실습 화면에는 MSVBVM50의 ordinal 호출 이후 LEA와 MOV, \_\_vbaVarMove 호출이 관찰되었다. LEA는 유효 주소를 계산하며 메모리 내용 자체를 읽는 명령이 아니다. MOV로 EAX가 지역 변수에 저장되는 모습은 호출 결과가 이후 처리에 사용될 가능성을 보여준다.

일반적인 x86 near CALL은 다음 명령어 주소를 스택에 저장하고 호출 대상에 제어를 넘긴다. RET는 복귀 주소를 꺼내 EIP로 복원한다. 함수의 인자 정리 주체는 호출 규약에 따라 달라진다.

| 관찰 요소 | 의미 |
| --- | --- |
| EIP | 다음 실행 명령어 위치 |
| ESP | 스택 최상단 주소 |
| EBP | 프레임 포인터로 사용되는 경우 기준 주소 |
| EAX | 정수 및 포인터 반환값에 흔히 사용 |
| EFLAGS | 산술·논리 연산의 상태 |

> \[IMAGE-06\] VB 런타임 호출 및 Nag Screen — image(20261207-053823).webp


### 2.4 VB 문자열 비교

참고 해설에서는 vbaStrCmp를 문자열 비교 동작의 단서로 다룬다. [\[1\]](https://wonder12.tistory.com/193) 일반적인 CMP 명령어는 숫자 또는 비트 패턴을 비교하며, 런타임 문자열 비교 함수는 문자열의 내용과 표현 방식 등을 처리한다. 양자는 동일한 명령어가 아니다. 실제 반환값의 의미는 호출 규약과 후속 코드로 확인해야 한다.

## 3. Level 11 — 등록 상태와 조건 분기

참고 해설은 등록 여부에 따라 UI와 기능 접근이 달라지는 구조를 설명하며, AL에 저장된 상태값과 TEST 명령어의 관계를 관찰한다. [\[1\]](https://wonder12.tistory.com/193)

### 3.1 AL과 EAX의 관계

EAX는 32비트, AX는 하위 16비트, AH와 AL은 AX의 상위 및 하위 8비트다.

```txt
EAX [31...............................0]
                    AX [15.............0]
                       AH [15..8] AL [7..0]
```

AL에 대한 연산은 EAX 전체에 대한 연산과 구분된다. 예를 들어 TEST AL, AL은 하위 8비트가 0인지 판별하며, EAX의 상위 비트가 0인지까지 확인하지 않는다.

> \[IMAGE-07\] Level 11 등록 상태별 UI 및 AL/EAX 레지스터 화면 (추가 캡처)


### 3.2 CMP, TEST 및 EFLAGS

CMP는 뺄셈의 결과에 따라 플래그를 설정하되 결과를 피연산자에 저장하지 않는다. TEST는 비트 AND의 결과에 따라 플래그를 설정하며 결과를 저장하지 않는다.

| 명령 | ZF=1 조건 |
| --- | --- |
| TEST EAX,EAX | EAX가 0 |
| TEST AL,AL | AL이 0 |
| CMP EAX,EBX | EAX와 EBX가 같음 |
| JE / JZ | ZF=1일 때 분기 |
| JNE / JNZ | ZF=0일 때 분기 |

자체 제작한 산술 예제를 통해 다음과 같이 관찰할 수 있다.

```asm
MOV EAX, 3
CMP EAX, 3
JE equal_value
```

CMP 실행 직후 ZF=1이고 JE는 equal\_value로 이동한다. EAX는 3으로 유지된다. 분기 조건은 가장 가까운 플래그 변경 명령과 실제 제어 흐름을 함께 고려해야 한다.

> \[IMAGE-08\] CMP/TEST 실행 전후 EFLAGS 및 분기 방향 (자체 예제 캡처)


## 4. Windows API 기반 대화상자 분석 — 별도 관찰

Flash Jigsaw Producer 관련 실습 화면에서 EndDialog 및 MessageBoxA 호출을 확인했다. 설치 파일 fjprodsetup.exe와 설치 이후 실행 모듈 fjproduc는 동일한 바이너리로 간주할 수 없으므로, 관찰된 주소를 서로 혼용하지 않는다.

MessageBoxA는 부모 윈도우 핸들, 본문 포인터, 제목 포인터, 표시 옵션을 인자로 받는다. 32비트 Win32 API에서는 일반적으로 스택을 이용해 인자를 전달한다. EndDialog는 모달 대화상자의 종료를 요청한다. 두 함수는 UI 처리 역할을 하며 그 자체가 비밀번호 비교 함수라는 증거는 아니다.

실습 화면의 XOR EAX,EAX는 대화상자 종료 호출 뒤에 있었으며, 해당 위치에서 EAX를 0으로 만들고 ZF를 설정하는 동작으로 해석할 수 있다. 이어진 RETN 10h는 복귀 주소 외에 16바이트의 인자 공간을 정리한다.

> \[IMAGE-09\] EndDialog 및 MessageBoxA 호출 화면 — image(20261207-061218).webp


## 5. PE 구조와 메모리 관점

PE의 AddressOfEntryPoint는 RVA로 저장된다. 로딩된 모듈의 실제 베이스 주소와 RVA를 더하면 해당 진입점 VA를 구할 수 있다. Import Table은 외부 DLL 및 함수 정보를 제공하고, IAT는 로더가 해결한 함수 주소를 보관하는 데 사용된다.

| 영역 | 일반적인 역할 |
| --- | --- |
| .text | 실행 코드 |
| .rdata | 읽기 전용 데이터 |
| .data | 초기화된 전역 데이터 |
| .rsrc | 문자열, 대화상자, 아이콘 등의 리소스 |
| .idata | Import 정보가 존재할 수 있는 영역 |

섹션 이름은 관례이며 실제 역할과 접근 권한은 PE 헤더 및 메모리 매핑을 확인해야 한다. PE 헤더의 진입점이 CRT 초기화 코드인 경우 사용자 프로그램의 메인 함수와 다를 수 있다. 이번 문서에서는 설치 파일의 수치와 OEP를 새로 검증하지 않았으므로 구체적인 값을 확정하지 않는다.

> \[IMAGE-10\] PEview의 Optional Header, Entry Point 및 Import Table (추가 캡처)


## 6. 실습을 통해 정리한 분석 원칙

- 문자열의 위치와 해당 문자열을 사용하는 코드의 위치를 구분한다.
- 레지스터의 값뿐 아니라 값이 생성되고 소비되는 데이터 흐름을 확인한다.
- CALL 전후에는 EAX, ESP, EIP 및 호출 규약을 함께 해석한다.
- TEST와 CMP는 피연산자 크기와 실제 플래그 결과에 따라 해석한다.
- UI 메시지와 실제 검증 로직을 구분하고, 제품의 인증 상태는 별도 근거 없이 단정하지 않는다.

보안 설계 관점에서는 UI 상태만으로 권한을 판단하지 않고 보호 대상 기능에서 권한을 검증해야 한다. 프로그램 내부에 저장된 민감한 값은 정적 분석으로 노출될 수 있으므로, 적절한 키 관리와 신뢰 경계 설계가 필요하다.

## 7. 참고 자료 및 검증 범위

- [wonder12 — 정보보안 스터디, LENA reversing (level 10, 11), 2023-02-19](https://wonder12.tistory.com/193)
- 사용자 제공 OllyDbg 실습 캡처 (2026-12-07)

참고 해설의 도구 및 관찰 흐름과 직접 제공된 스크린샷을 구분해 작성했다. 실제 등록 코드, 상용 제품의 인증 변경 결과, 전체 함수의 동적 추적 결과는 검증하지 않았으며, 구체적인 제품 인증 우회 패치는 포함하지 않았다. IMAGE-01\~10은 추후 직접 사진을 삽입하기 위한 마커이며 실제 이미지 업로드는 하지 않았다.

---
원본 실습 노트: [Notion 페이지](https://app.notion.com/p/42faa16a5aa481dfa416f80ff62c381a)
