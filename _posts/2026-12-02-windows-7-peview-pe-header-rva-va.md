---
layout: post
title: "Windows 7 · PEview 기반 PE 파일 구조 분석 — PE Header, RVA, VA와 가상 메모리 (2026-12-02)"
date: 2026-12-02
pin: true
permalink: /posts/windows-7-peview-pe-header-rva-va/
categories: [cyber-security, OS]
---

## 1. 실습 목적과 환경

Windows 7 VM에서 PEview로 calc.exe의 정적 파일 구조를 분석하고, 디스크의 파일 오프셋과 프로세스 가상 주소의 관계를 이해한다. 이후 OllyDbg에서 실제 로드 주소와 EIP를 비교하는 실습으로 확장한다. 32비트 x86 Intel 문법을 기준으로 설명하되 대상 파일의 Machine과 Magic은 추가 확인한다.

이전 실습: [Windows 7 · OllyDbg 기반 x86 리버싱 실습 — for·while 반복문과 CMP·EFLAGS 제어 흐름 (2026-12-02)](https://app.notion.com/p/42aaa16a5aa481d0803ed18febfb896c).




여기서 우리가 분석하고자 하는 데이터들은 대부분 가상 메모리에 로드되어 읽든지 쓰여진다. ImageBase는 PE 파일이 프로세스의 가상 메모리에 로드되어 질때 사용하고자 하는 기준 시작 주소(Preferred Base Address)이다. 





$$
VA = LoadedBase + RVA
$$

PE에서 Image는 실행 파일이 메모리에 매핑된 전체 실행 이미지(ExE 또는 DLL)을 의미한다. 


<table>

<tr>
<td>
영역
</td>
<td>
ImageBase
</td>
<td>
RVA
</td>
<td>
VA
</td>
</tr>
<tr>
<td>
DOS Header
</td>
<td>
01000000
</td>
<td>
00000000
</td>
<td>
01000000
</td>
</tr>
<tr>
<td>
PE Signature
</td>
<td>
01000000
</td>
<td>
000000D8
</td>
<td>
010000D8
</td>
</tr>
<tr>
<td>
.text
</td>
<td>
01000000
</td>
<td>
00001000
</td>
<td>
01001000
</td>
</tr>
<tr>
<td>
.data
</td>
<td>
01000000
</td>
<td>
00054000
</td>
<td>
01054000
</td>
</tr>
<tr>
<td>
.rsrc
</td>
<td>
01000000
</td>
<td>
00059000
</td>
<td>
01059000
</td>
</tr>
<tr>
<td>
.reloc
</td>
<td>
01000000
</td>
<td>
0000BC000
</td>
<td>
010BC000
</td>
</tr>
</table>







ASLR이나 주소 충돌등으로 인해 실제 로드 기준 주소는 달라질 수 있다. 하지만 동일한 이미지 내부에서 RVA는 그대로 유지된다.





> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42aaa16a5aa481e68d30cc73154f79ee)





## 2. PE 파일의 전체 구조

PE(Portable Executable)는 Windows EXE, DLL, SYS 등에 사용되는 파일 형식이다. 헤더는 로더가 이미지의 배치와 실행에 필요한 정보를 제공하며 섹션은 코드와 데이터 등을 담는다.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42aaa16a5aa481e68d30cc73154f79ee)


```txt
파일 시작 (RAW 0)
  IMAGE_DOS_HEADER (64 bytes)
  MS-DOS Stub 및 기타 데이터
  IMAGE_NT_HEADERS
    PE Signature (4 bytes)
    IMAGE_FILE_HEADER (20 bytes)
    IMAGE_OPTIONAL_HEADER
    
  Section Header Table (각 40 bytes)
  Section Data
    .text
    .data
    .rsrc
    .reloc
```





> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42aaa16a5aa481e68d30cc73154f79ee)


위 섹션 이름은 첨부 화면에서 확인한 것이다. 크기와 간격은 실제 파일을 추가 확인해야 한다. PEview의 pFile은 파일 오프셋이며 Data는 해석한 필드 값이다.







## 3. IMAGE\_DOS\_HEADER 분석


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42aaa16a5aa481e68d30cc73154f79ee)





| pFile | 필드 | Data | 의미 |
| --- | --- | --- | --- |
| 0x00 | e\_magic | 5A4D | MZ 시그니처 |
| 0x02 | e\_cblp | 0090 | DOS 마지막 페이지 바이트 수 |
| 0x04 | e\_cp | 0003 | DOS 페이지 수 |
| 0x06 | e\_crlc | 0000 | DOS 재배치 개수 |
| 0x08 | e\_cparhdr | 0004 | DOS 헤더 크기(16바이트 단위) |
| 0x10 | e\_sp | 00B8 | DOS 초기 SP |
| 0x14 | e\_ip | 0000 | DOS 초기 IP |
| 0x18 | e\_lfarlc | 0040 | DOS 재배치 테이블 오프셋 |
| 0x3C | e\_lfanew | 000000D8 | NT 헤더 파일 오프셋 |

IMAGE\_DOS\_HEADER에서 눈여겨볼 필드는 4개이다. Signature, Bytes on Last Page of File, Pages in File, Size of Header in Paragraphs




1. **Signature - 0x5A4D **

파일의 첫번째 2바이트. x86의 Little Endian 방식으로 저장

```asm
파일에 저장된 바이트: 4D 5A
16진수 정수 표현: 5A4D

ASCII 표현: MZ
```


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42aaa16a5aa481e68d30cc73154f79ee)





little endian 방식이므로 이 데이터를 하나의 4바이트 정수로 읽으면 0x00004550이 된다.




2. **Pages in File - 0x0003 **

DOS 페이지는 512바이트 단위이다

```asm
Bytes in File = 0x3
Bytes on Last Page = 0x90

DOS 헤더상 파일 크기
= (3 - 1) * 512 + 144 
= 1,168 bytes (0x490) 
```




3. Size of Header in Paragrapgs - 0x0004

DOS에서 1 Paragraph는 16바이트 이다. 


```asm
0x04 + 0x10 = 0x40

Dos Header 크기 = 64 bytes
```




4. Offset to New EXE Header - ** 0x000000D8**

```asm
e_lfanew 필드 위치 = RAW 0x3c
e_lfanew 저장 값 = 0xD8

PE Header 시작 = RAW 0xD8
```


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42aaa16a5aa481e68d30cc73154f79ee)






> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42aaa16a5aa481e68d30cc73154f79ee)


맨 아래행을 보면 PE Signature가 저장된 파일 오프셋이 나온다




따라서 0x000000D8에서 4바이트를 읽으면 50 45 00 00 이 나온다.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42aaa16a5aa481e68d30cc73154f79ee)









> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42aaa16a5aa481e68d30cc73154f79ee)





결국 DOS Header의 마지막 4바이트에 저장된 e\_lfnew를 통해 PE Signature의 위치를 찾아가는 구조이다. 이 값은 절대 메모리 주소가 아니라 파일 시작점 기준(VA)라는것이 중요하다.




## 4. NT Headers 확인

PEview에서 IMAGE\_NT\_HEADERS → Signature → IMAGE\_FILE\_HEADER → IMAGE\_FILE\_HEADER 순서로 클릭한다.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42aaa16a5aa481e68d30cc73154f79ee)


| 필드 | 의미 |
| --- | --- |
| Machine | 0x14C이면 x86, 0x8664이면 x64 |
| NumberOfSections | 섹션 개수 |
| SizeOfOptionalHeader | Optional Header 크기 |
| Characteristics | 이미지 속성 |
| Magic | 0x10B PE32, 0x20B PE32+ |
| AddressOfEntryPoint | 진입점 RVA |
| ImageBase | 선호 로드 베이스 |
| SectionAlignment | 메모리 섹션 정렬 단위 |
| FileAlignment | 파일 섹션 정렬 단위 |
| SizeOfImage | 메모리 이미지 크기 |
| SizeOfHeaders | 헤더 크기 |
| DllCharacteristics | ASLR, DEP 관련 속성 |
| DataDirectory | Import, Export, Relocation 등 위치와 크기 |








> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42aaa16a5aa481e68d30cc73154f79ee)








Optional Header는 이름과 달리 실행 이미지에서 필요하다. PE32의 일반적인 크기는 0xE0이지만 실제 SizeOfOptionalHeader를 기준으로 섹션 테이블 위치를 계산한다.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42aaa16a5aa481e68d30cc73154f79ee)


```asm
Characteristics 시작 VA : 0x010000EE
Characteristics 크기    : 0x00000002 +
------------------------------------
Optional Header 시작 VA : 0x010000F0

그 다음 SizeofOptionalHeader 값인 0xE0을 더한다 
												 
Optional Header 시작 VA : 0x010000F0
SizeofOptionalHeader    : 0x000000E0 +
------------------------------------
Section Table 시작 VA: 0x010001D0
```


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42aaa16a5aa481e68d30cc73154f79ee)





## 5. Section Header와 파일 매핑


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42aaa16a5aa481e68d30cc73154f79ee)


현재 NumberofSectionHeader가 0004 이므로 구조체의 필드는 4개이다.

각 섹션 헤더 구조체는 40바이트(0x28)로 고정되어 있다.  따라서 총 4개이므로 section Header의 총 크기는 40바이트이다.

.text의 시작 주소 010001D0


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42aaa16a5aa481e68d30cc73154f79ee)


.data의 시작 주소 010001F8


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42aaa16a5aa481e68d30cc73154f79ee)


.rsrc의 시작주소 



> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42aaa16a5aa481e68d30cc73154f79ee)





.reloc의 시작 주소 01000248


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42aaa16a5aa481e68d30cc73154f79ee)


.text는 일반적으로 코드, .data는 쓰기 가능한 전역 데이터, .rsrc는 리소스, .reloc은 베이스 재배치 정보를 담는다. 


## 6. RAW, RVA, VA 주소 변환

RAW는 디스크 파일 시작 기준 오프셋, RVA는 이미지 베이스 기준 상대 가상 주소, VA는 프로세스 가상 주소이다.

calc.exe의 메모리 배치도


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42aaa16a5aa481e68d30cc73154f79ee)


$$
RVA = VA - LoadedBase
$$

$$
RAW = RVA - SectionRVA + PointerToRawData
$$

$$
RVA = RAW - PointerToRawData + SectionRVA
$$




.text에서 RVA 계산


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42aaa16a5aa481e68d30cc73154f79ee)





<table>

<tr>
<td>
항목
</td>
<td>
값
</td>
</tr>
<tr>
<td>
.text의 시작 RVA
</td>
<td>
0x1000
</td>
</tr>
<tr>
<td>
VirtualSize
</td>
<td>
0x52cA1
</td>
</tr>
<tr>
<td>
SectionAlignment
</td>
<td>
0x1000
</td>
</tr>
</table>

```asm
  0x00001000
+ 0x00052CA1
------------
  0x00053CA1
  
  
Section Alignment 적용  
  0x00053CA1
+ 0x0000035F
------------
  0x00054000
```

따라서 .data의 시작 RVA는 0x54000


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42aaa16a5aa481e68d30cc73154f79ee)



.rsrc의 시작 RVA

```asm
  0x00054000 (.data RVA)
+ 0x000040C0 (Virutal Sixze)
------------
  0x000580C0
 
  
Section Alignment 적용  
  0x00007B3C
+ 0x0000035F
------------
  0x00059000
```


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42aaa16a5aa481e68d30cc73154f79ee)


따라서 .rsrc의 시작 RVA는 0x00059000

```asm
  0x00059000
+ 0x00062798
-------------------
  0x000BB798
  

Section Alignment 적용
  0x000BB798
+ 0x0000035F
-------------------
  0x000BBAF7

```

.rsrc 섹션 종료 경계


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42aaa16a5aa481e68d30cc73154f79ee)











PE Header 패딩 계산

파일에서는 헤더 영역이 0x400까지 할당되어 있지만, 가상 메모리에서는 .text가 RVA 0x1000부터 시작한다. 


```asm
SectionAlignment = 0x1000
SizeOfHeaders    = 0x0400
-------------------------
Header Padding   = 0x0C00
```




- IMAGE\_SECTION\_HEADER.text


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42aaa16a5aa481e68d30cc73154f79ee)





```asm
Size of Raw Data = 0x52E00(339456)
Virtual Size     = 0x52CA1 (339105)
--------------------------
RAW Padding      = 0x0015F (351) 
```




size of raw data - virutal size를 빼면 raw padding 바이트가 나온다.





> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42aaa16a5aa481e68d30cc73154f79ee)





RAW 변환은 해당 섹션의 실제 파일 데이터 범위에서만 적용한다. 메모리에만 존재하는 zero-fill 영역은 대응하는 RAW가 없다. 헤더 범위는 일반적으로 RVA와 RAW가 동일하며, Certificate Table은 RVA가 아니라 파일 오프셋을 사용하는 예외이다.




** RVA를 RAW 주소로 변환하고 실제 데이터 확인하기**

$$
VA= ImageBase +RVA
$$

$$
RAW=X - Section + PointerToRawData
$$


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42aaa16a5aa481e68d30cc73154f79ee)


핵심은 섹션의 시작 주소는 파일과 메모리에서 서로 다르지만, 파일에 대응하는 데이터라면 섹션 내부 오프셋은 동일하다는 것.


> 첨부 이미지: [Notion 원본 페이지에서 확인](https://app.notion.com/p/42aaa16a5aa481e68d30cc73154f79ee)





### 계산 예제 (가정값)

| 항목 | 값 |
| --- | --- |
| 실제 로드 베이스 | 0x00400000 |
| .text 시작 RVA | 0x1000 |
| .text PointerToRawData | 0x400 |
| 대상 RVA | 0x1234 |
| 대상 VA | 0x00401234 |
| 대상 RAW | 0x634 |

```txt
디스크 파일                     프로세스 가상 메모리
RAW 0x0000  Headers     -->    VA 0x00400000
RAW 0x0400  .text       -->    VA 0x00401000
RAW 0x0634  대상 바이트  -->    VA 0x00401234
            +0x234                 +0x234
```

위 주소는 calc.exe에서 측정한 값이 아니라 계산 원리 설명용이다. ASLR로 실제 로드 베이스가 0x00500000으로 변경되면 같은 RVA 0x1234의 VA는 0x00501234가 된다. RVA는 그대로 유지된다.

## 7. 가상 메모리와 페이지 테이블

Windows는 실행 이미지를 프로세스 가상 주소 공간에 매핑한다. 모든 파일 데이터를 즉시 물리 RAM에 복사하는 것은 아니며 필요에 따라 페이지가 적재될 수 있다. PE 섹션과 메모리 페이지는 다른 개념이다.

```txt
PE 파일 RAW
  | Section Header를 통한 이미지 매핑
  v
프로세스 VA = LoadedBase + RVA
  | CPU MMU / TLB / Page Tables
  v
물리 페이지 프레임 + 페이지 내부 오프셋
```

4KiB 페이지의 예에서 VA 0x00401234는 가상 페이지 시작 0x00401000과 오프셋 0x234로 분리된다. 물리 페이지 프레임은 페이지 테이블에 의해 결정되므로 PEview만으로는 물리 주소를 알 수 없다. 32비트 x86의 비PAE 4KiB 페이지 방식은 디렉터리 10비트, 테이블 10비트, 오프셋 12비트로 구성된다. PAE에서는 구조가 달라진다.

스택과 힙은 실행 시 별도로 구성된다. EBP/ESP는 스레드 스택의 주소를 담고, EIP는 실행할 명령어 주소를 담는다. 일반적인 Windows 평면 세그먼트 모델에서 이 주소들은 프로세스 가상 주소로 해석한다.

## 8. Import Address Table과 외부 함수 호출

첨부 화면의 .text 하위에는 IMPORT Address Table, IMPORT Directory Table, IMPORT DLL Names, IMPORT Name Table, IMPORT Hints/Names, DELAY IMPORT 관련 항목이 있다. DLL과 함수 이름의 실제 목록은 아직 확인하지 않았다.

일반 Import는 로더가 DLL을 연결하고 IAT에 함수 주소를 기록한다. 이전 MessageBoxA 실습의 간접 CALL과 연결하면 다음과 같다(주소는 예시).

```asm
CALL DWORD PTR DS:[0040A120]
; IAT 슬롯에 저장된 함수 VA를 읽어 호출
```

CALL은 복귀 주소를 스택에 저장하고 EIP를 대상 주소로 변경한다. 지연 Import는 일반 Import와 달리 필요 시점에 해결될 수 있다.

> \[IMG-05\] Import Directory 및 IAT의 실제 DLL·함수 정보


## 9. OllyDbg 연계 검증

1. PEview에서 ImageBase, AddressOfEntryPoint 및 .text 섹션 정보를 기록한다.
2. 같은 calc.exe를 OllyDbg로 연다.
3. Memory Map(Alt+M)에서 실제 로드 베이스를 확인한다.
4. 실제 로드 베이스 + AddressOfEntryPoint로 진입점 VA를 계산한다.
5. CPU 창 Ctrl+G로 해당 VA에 이동하고 F2로 BP를 설정한다.
6. 아직 진입점 실행 전이라면 F9로 진행하고 EIP 및 기계어를 기록한다.
7. 진입점 RVA가 속한 섹션을 찾아 RAW로 변환하고 파일 바이트와 비교한다. 재배치, IAT 수정 등으로 일부 메모리 바이트는 달라질 수 있다.
8. PE 진입점과 사용자 함수 main/WinMain을 구분한다. CRT 초기화와 TLS 콜백 등이 존재할 수 있다.

> \[IMG-06\] OllyDbg Memory Map과 실제 로드 베이스


> \[IMG-07\] 계산한 EntryPoint VA의 디스어셈블리 및 EIP


## 10. 관찰 기록표

| 항목 | 실제 관찰값 |
| --- | --- |
| e\_magic | 0x5A4D |
| e\_lfanew | 0xD8 |
| Machine / Magic | 추가 확인 |
| NumberOfSections | 헤더 값 추가 확인 (트리에는 4개 표시) |
| ImageBase / LoadedBase | 추가 확인 |
| AddressOfEntryPoint | 추가 확인 |
| .text VirtualAddress | 추가 확인 |
| .text PointerToRawData | 추가 확인 |
| .text VirtualSize / SizeOfRawData | 추가 확인 |
| EntryPoint VA / RAW | 계산 예정 |

## 11. 결론

PEview는 디스크의 실행 파일 구조를 정적으로 해석하고 OllyDbg는 로드된 이미지와 CPU 실행 상태를 동적으로 관찰한다. RAW와 RVA의 변환은 섹션 헤더를 기준으로 하며, RVA와 VA의 변환은 실제 로드 베이스를 기준으로 한다. VA와 물리 주소의 변환은 별도의 MMU 및 페이지 테이블 과정이다.

본 글은 제공된 DOS Header 화면을 바탕으로 작성한 실습 초안이다. 나머지 헤더와 동적 분석 결과는 후속 캡처로 검증한다.

참고 규격: [Microsoft PE Format](https://learn.microsoft.com/en-us/windows/win32/debug/pe-format) (추가 학습용 링크).

---
원본 실습 노트: [Notion 페이지](https://app.notion.com/p/42aaa16a5aa481e68d30cc73154f79ee)
