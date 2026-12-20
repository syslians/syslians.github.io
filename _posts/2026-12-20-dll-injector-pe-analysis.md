---
layout: post
title: "DLL Injector 악성코드 분석 보고서 — PE 및 프로세스 행위 분석"
date: 2026-12-20
categories: ["cyber-security", "OS"]
tags: ["DLL Injection", "PE", "Windows", "Malware Analysis", "OllyDbg"]
notion_source: "https://app.notion.com/p/DLL-Injector-PE-436aa16a5aa481a4b7d5d98dd1423a88"
---

> Notion 원문의 분석 기록을 기반으로 정리한 보고서다. 이미지와 분석 순서는 원문을 유지했으며, 확인되지 않은 동작은 원문에 기재된 한계와 구분한다.

# 1. 분석 결과 요약 (Executive Summary)

<b>문서 유형:</b> DLL Injector 정적·동적 분석 보고서 \| <b>분석 상태:</b> 분석 대상 확보 후 증거 입력 \| <b>분석 범위:</b> PE 구조, DLL 로딩 흐름, 프로세스 접근 및 메모리 행위

| 분석 항목 | 확인할 주요 증거 | 판정 기준 및 한계 |
| --- | --- | --- |
| injector.exe | PE 헤더, Import, 문자열, 진입점 | 실행 파일 형식과 정적 단서 확인 |
| 대상 프로세스 | 프로세스 식별 정보, 접근 권한 요청, 핸들 | 대상 프로세스 접근 시도와 성공 여부 구분 |
| DLL 모듈 | DLL 파일 정보, 경로, 해시, PE 구조 | 로드 대상 DLL의 식별 및 무결성 |
| 원격 메모리 행위 | 메모리 할당·쓰기·보호 속성 변경 관련 API | API 참조만으로 실제 실행을 단정하지 않음 |
| 스레드 및 모듈 로딩 | 스레드 생성·재개, 모듈 로딩 흔적 | 실제 호출 인자와 반환값으로 검증 |
| 최종 행위 | 모듈 로드, 프로세스 메모리 변화, 후속 행위 | 로그·메모리·파일 증거의 교차 검증 |



# 2. 분석 개요 및 환경

DLL Injector는 일반적으로 다른 프로세스의 주소 공간에 DLL을 적재하거나, 대상 프로세스의 실행 흐름에 영향을 주어 DLL 코드가 실행되도록 하는 프로그램을 의미한다. 다만 DLL 로딩 자체는 정상적인 운영체제 기능이므로, DLL Injection 여부는 프로세스 간 접근, 메모리 조작, 스레드 또는 로더 동작 등 여러 증거를 종합하여 판단해야 한다.



현재 분석 중인 코드에서는 PE 파일의 Export Directory를 직접 처리하는 부분이 확인된다.

PE(Portable Executable)는 Windows 실행 파일과 DLL의 내부 구조를 정의하는 형식이다. DLL의 Export Directory에는 외부에 제공하는 함수의 위치와 이름에 관한 정보가 저장된다.

주요 구성 요소는 다음과 같다.

- <b>AddressOfFunctions</b>: Export 함수 주소 테이블
- <b>AddressOfNames</b>: Export 함수 이름 테이블
- <b>AddressOfNameOrdinals</b>: 함수 이름과 Ordinal을 연결하는 테이블
- <b>NumberOfFunctions</b>: Export 함수 개수
- <b>NumberOfNames</b>: 이름으로 Export된 함수 개수



본 보고서는 분석 대상 DLL Injector의 PE 구조와 API 참조를 확인한 뒤, 디버거 및 시스템 관찰 도구를 이용해 프로세스 접근부터 DLL 로딩 시도까지의 흐름을 검증하는 것을 목적으로 한다. 분석은 격리된 실습 환경에서 수행하며 실제 제3자 프로세스나 운영 시스템을 대상으로 실행하지 않는다.



<h3>
DLL Injection 동작 흐름 
</h3>

![분석 이미지 001]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/001.png' | relative_url }})







![분석 이미지 002]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/002.png' | relative_url }})



## 2.2. 분석 환경 및 증거 보존

<table header-row="true">
<tr>
<td>
구분
</td>
<td>
구성
</td>
</tr>
<tr>
<td>
분석 VMware
</td>
<td>
Windows 7 — 32비트 Win32 분석 환경
</td>
</tr>
<tr>
<td>
비교 환경
</td>
<td>
Windows XP 
</td>
</tr>
<tr>
<td>
분석망
</td>
<td>
외부 인터넷 및 운영 LAN과 분리된 전용 가상 네트워크
</td>
</tr>
<tr>
<td>
정적 분석 도구
</td>
<td>
Exeinfo PE, PEview, HashCalc, Dependency Walker, Resource Hacker, PeStudio, IDA
</td>
</tr>
<tr>
<td>
동적 관찰 도구
</td>
<td>
OllyDbg, Process Explorer, Process Monitor, API 모니터링 도구
</td>
</tr>
<tr>
<td>
메모리 관찰
</td>
<td>
디버거 메모리 창, 모듈 목록, 프로세스 핸들 및 메모리 맵
</td>
</tr>
<tr>
<td>
증거 수집
</td>
<td>
원본 보존, 작업 사본, 해시, OS·도구 버전, 로그 및 스크린샷
</td>
</tr>
</table>

![분석 이미지 003]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/003.png' | relative_url }})

\[sandbox windows xp\]



![분석 이미지 004]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/004.png' | relative_url }})

\[sandbox windows 7\]

## 2.3. 무결성 검증 기준

해시 비교는 파일의 무결성(Integrity)을 검증하고 데이터의 동일성을 확인하기 위한 방법이다. 다만 비교할 기준 해시값이 존재하지 않는 경우, 단일 해시값만으로는 파일의 변조 여부나 악성 여부를 판단할 수 없다. 따라서 정확한 판단을 위해서는 신뢰할 수 있는 원본 파일의 해시값과 비교하거나 추가적인 정적·동적 분석을 수행해야 한다.

## 2.4. 분석 대상 구분

| 대상 | 구분 |
| --- | --- |
| injector.exe | 주 분석 대상 PE |
| injector 비교본 | 패킹 또는 변형 비교본 |
| target.exe | 실습용 대상 프로세스 |
| payload.dll | 로드 대상으로 지정된 DLL |

---

# 3. DLL Injector 상세 분석 — lab01-01.exe

## 3.1. HashCalac— 파일 정보 및 무결성

![분석 이미지 005]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/005.png' | relative_url }})

| File | lab01-01.exe |
| --- | --- |
| MD5 | 12f617ffc64bab20ee47c03e47de0102 |
| SHA1 | 12f617ffc64bab20ee47c03e47de0102 |
| SHA256 | eeafc6a2eb02df201fcaa63fde07dfab550f0b74054278240a376791009fdd75 |
| SHA512 | eeafc6a2eb02df201fcaa63fde07dfab550f0b74054278240a376791009fdd75 |

## 3.2. 기초 정적 분석

### 3.2.1. Exeinfo PE — 제작 환경과 패킹 여부

Exeinfo PE를 이용하여 Lab01-01.exe의 분석본의 실행 파일 형식, 개발 환경 및 패킹 여부를 확인하였다. 분석 결과, 패킹이 되어 있지 않으며 <b>Microsoft Visual C++ 9.0 (Visual Studio 2008)</b> 계열의 개발 도구 단서가 있는 32비트 Windows Console 실행 파일임을 확인할 수 있다.

![분석 이미지 006]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/006.png' | relative_url }})

<table>
<tr>
<td>
제작 도구
</td>
<td>
MSVC 9.x 계열
</td>
</tr>
<tr>
<td>
프로그램 언어
</td>
<td>
C/C++ 계열 
</td>
</tr>
<tr>
<td>
플랫폼
</td>
<td>
x86 Manifest
</td>
</tr>
<tr>
<td>
패킹 여부
</td>
<td>
패킹되어 있지 않음
</td>
</tr>
</table>

### 3.2.2. PEview — PE Signature

![분석 이미지 007]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/007.png' | relative_url }})



| 분석 항목 | 확인 결과 |
| --- | --- |
| Header | IMAGE\_NT\_HEADERS |
| pFile | <code>0x000000E8</code> |
| Signature | <code>0x00004550</code> |
| 실제 바이트 | <code>50 45 00 00</code> |
| ASCII | <code>PE\0\0</code> |
| 식별 상수 | IMAGE\_NT\_SIGNATURE |
| 크기 | 4 Bytes |

### 3.2.3. PEview — IMAGE\_FILE\_HEADER

![분석 이미지 008]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/008.png' | relative_url }})

| pFile | 필드 | 값 | 설명 |
| --- | --- | --- | --- |
| <code>0xE4</code> | Machine | <code>0x014C</code> | Intel x86 아키텍처 |
| <code>0xEE</code> | Number of Sections | <code>0x0003</code> | 3개의 섹션으로 구성 |
| <code>0xE8</code> | Time Date Stamp | <code>0x4D0E2FD3</code> | 2010-12-19 16:16:19 UTC |
| <code>0xF4</code> | Pointer to Symbol Table | <code>0x00000000</code> | COFF 심볼 테이블 없음 |
| <code>0xF8</code> | Number of Symbols | <code>0x00000000</code> | COFF 심볼 개수 0 |
| <code>0xFC</code> | Size of Optional Header | <code>0x00E0</code> | 224 Bytes |
| <code>0xFE</code> | Characteristics | <code>0x010F</code> | 32비트 실행 이미지 |

TimeDateStamp는 헤더 조작이나 빌드 방식에 따라 실제 제작 시각과 다를 수 있으므로 참고 지표로만 활용한다.

### 3.2.4. PEview — 섹션 및 메모리 권한

원본 PE 파일은 <code>.text</code>, <code>.rdata</code>, <code>.data</code>, <code>.rsrc</code> 총 4개의 섹션으로 구성된다.



- IMAGE\_SECRION\_HEADER.<b>text</b>

![분석 이미지 009]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/009.png' | relative_url }})

| Section | VirtualAddress | VirtualSize | PointerToRawData | SizeOfRawData | Characteristics |
| --- | --- | --- | --- | --- | --- |
| IMAGE\_SECTION\_HEADER.<b>text</b> | 004001E0 | 00000970 | 00001000 | 00001000 | 60000020 |



- IMAGE\_SECRION\_HEADER.<b>rdata</b>

![분석 이미지 010]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/010.png' | relative_url }})

| Section | VirtualAddress | VirtualSize | PointerToRawData | SizeOfRawData | Characteristics |
| --- | --- | --- | --- | --- | --- |
| IMAGE\_SECTION\_HEADER.<b>rdata</b> | 00400208 | 00002B2 | 0002000 | 0001000 | 4000040 |





- IMAGE\_SECRION\_HEADER.<b>data</b>

![분석 이미지 011]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/011.png' | relative_url }})

| Section | VirtualAddress | VirtualSize | PointerToRawData | SizeOfRawData | Characteristics |
| --- | --- | --- | --- | --- | --- |
| IMAGE\_SECTION\_HEADER.<b>data</b> | 00400230 | 00400238 | 00002000 | 00001000 | 40000040 |





### 3.2.5. Dependency Walker — DLL 및 Import 비교

![분석 이미지 012]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/012.png' | relative_url }})

Dependency Walker 또는 동등한 도구를 이용하여 정적 Import DLL과 API 목록을 확인한다.

| DLL | API | 일반적인 기능 | 분석상 의미 |
| --- | --- | --- | --- |
| KERNEL32.dll | CloseHandle | 파일, 프로세스, 매핑 객체 등의 Handle 종료 | 사용한 객체 및 리소스 정리 |
| KERNEL32.dll | CopyFileA | 파일 복사 | 파일 복제 및 추가 파일 생성 단서 |
| KERNEL32.dll | CreateFileA | 파일 생성 또는 기존 파일 열기 | 파일 접근, 생성 및 데이터 조작 단서 |
| KERNEL32.dll | CreateFileMappingA | 파일 또는 페이지 파일 기반 메모리 매핑 객체 생성 | 파일 기반 메모리 매핑 및 공유 메모리 활용 단서 |
| KERNEL32.dll | FindClose | 파일 검색 Handle 종료 | 파일 검색 작업 종료 및 리소스 정리 |
| KERNEL32.dll | FindFirstFileA | 지정된 경로에서 첫 번째 파일 검색 | 디렉터리 탐색 및 파일 존재 여부 확인 |
| KERNEL32.dll | FindNextFileA | 다음 파일 검색 결과 조회 | 파일 및 디렉터리 열거를 통한 대상 탐색 |
| KERNEL32.dll | IsBadReadPtr | 지정된 메모리 영역의 읽기 접근 가능 여부 검사 | 메모리 유효성 및 포인터 접근 가능 여부 확인 |
| KERNEL32.dll | MapViewOfFile | 파일 매핑 객체를 프로세스 주소 공간에 매핑 | 파일 내용을 메모리처럼 접근하거나 메모리 매핑 활용 |
| KERNEL32.dll | UnmapViewOfFile | 매핑된 메모리 영역 해제 | 메모리 매핑 종료 및 리소스 정리 |

### 3.2.6. PEStudio — 기초 정적 분석 결과 검토



strings에 악의적인 동작과 관련된 문자열을 확인한다.

![분석 이미지 013]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/013.png' | relative_url }})



- DLL 정보

![분석 이미지 014]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/014.png' | relative_url }})





- 함수 정보

![분석 이미지 015]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/015.png' | relative_url }})



### 3.2.7. IAT 분석

PEview를 이용하여 Import Directory와 Import Address Table(IAT)을 확인한다. DLL 이름, 함수명, Hint/Name 및 IAT 엔트리의 RVA를 기록하고 파일 오프셋과 VA를 구분한다.

![분석 이미지 016]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/016.png' | relative_url }})

| DLL | API | pFile | RVA | VA | 기능 |
| --- | --- | --- | --- | --- | --- |
| \[DLL\] | \[API\] | \[값\] | \[값\] | \[값\] | \[기능\] |

IAT에 표시되는 주소는 Import 함수 포인터를 저장하는 엔트리의 위치 또는 로딩 후 채워지는 함수 주소와 구분해야 한다. 분석 화면에서 확인한 값이 어느 주소를 의미하는지 명시한다.





## 3.3. 고급 정적 분석

### 3.3.1. IDA — 진입점 및 함수 구조

IDA에서 Entry Point부터 주요 함수의 호출 관계를 확인한다. 문자열 및 Import 함수의 교차 참조를 이용해 프로세스 탐색, 핸들 획득, 메모리 관련 처리, DLL 경로 참조 및 스레드 처리 후보를 식별한다.



| 분석 대상 | 주소 | 확인 내용 |
| --- | --- | --- |
| Entry Point | <code>004012B7</code> | 프로그램 최초 실행 지점 |
| main / WinMain | <code>00401800</code> | IDA에서 <code>_main</code> 확인 |
| 주요 제어 흐름 | <code>00401440</code> | 주요 실행 로직 분석 지점 |
| 프로세스 탐색 함수 | 미확인 | 대상 프로세스 식별 및 탐색 |
| 메모리 처리 함수 | <code>00401040</code>, <code>00401070</code> | 현재 분석 구간에서 PE 주소 처리 및 메모리 구성에 사용 |
| DLL 경로 참조부 | 미확인 | DLL 경로 및 문자열 참조 |
| 스레드 관련 함수 | 미확인 | 원격 스레드 생성 및 실행 흐름 |

![분석 이미지 017]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/017.png' | relative_url }})



<p>
main함수 진입점으로 이동하고 코드 흐름을 분석한다. 메인함수 실행 후 코드 초기화를 실행하고 jmp 명령에 따라 loc\_401484주소로 무조건 점프한다. 
</p>

![분석 이미지 018]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/018.png' | relative_url }})



xor eax,eax를 통해 eax를 0으로 초기화하고 loc\_40148D로 무조건 점프한다.

![분석 이미지 019]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/019.png' | relative_url }})



<p>
test eax,eax의 결과가 0이므로 jnz에의해 점프하지 않고 다음 명령을 수행한다. 
</p>

![분석 이미지 020]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/020.png' | relative_url }})



CreateFileA 함수를 호출해 C:\\\\Windows\\\\System32\\\\kernel32.dll의 파일 핸들을 얻는다.

<p>
이후 CreateFileMappingA를 통해  C:\\\\Windows\\\\System32\\\\kernel32.dll파일에 대한 파일 매핑 객체를 생성한다. 
</p>





![분석 이미지 021]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/021.png' | relative_url }})

![분석 이미지 022]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/022.png' | relative_url }})

<p>
이어서 MapViewOfFile 함수를 호출해 C:\\\\Windows\\\\System32\\\\kernel32.dll파일에 대한 파일 매핑 객체의 뷰를 생성한다. CreateFileA 함수를 호출해 Lab01-01.dll의 핸들을 얻는다. 핸들을 성공적으로 얻었다면 eax에 핸들 정수가 반환될것이다. 따라서 jnz에의해 loc\_40151B로 점프한다. 
</p>

![분석 이미지 023]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/023.png' | relative_url }})

<p>
4015B로 점프하면 MapViewOfFile 함수를 호출해 Lab01-01.dll 파일에 대한 매핑 뷰를 생성한다. 
</p>

<p>
Lab01-01.dll에 대한 매핑 뷰가 생성되면 test의 결과 값이 0이 아니므로  jnz에 의해 401538로 점프한다. 
</p>





![분석 이미지 024]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/024.png' | relative_url }})





<b>1. 원본 Export Directory 주소 확보</b>

```asm
loc_401538:

mov     edi, [esi+3Ch]             ; ESI가 가리키는 PE 이미지에서 e_lfanew 읽기
                                   ; DOS Header + 0x3C = NT Header 오프셋

push    esi                        ; ESI 보관: 현재 스택에 전달할 인자이기도 함

add     edi, esi                   ; EDI = 이미지 베이스 + e_lfanew
                                   ; EDI가 NT Header(IMAGE_NT_HEADERS)를 가리킴

push    edi                        ; NT Header 주소를 스택에 전달

mov     [esp+5Ch+var_1C], edi      ; NT Header 주소를 로컬 변수 var_1C에 저장

mov     eax, [edi+78h]             ; Optional Header의 Export Directory RVA 읽기
                                   ; NT Header 기준 + 0x78 위치

push    eax                        ; Export Directory RVA 전달

call    sub_401040                 ; Export Directory RVA를 처리하는 보조 함수 호출
                                   ; 반환값 EAX = 처리된 Export Directory 주소로 추정

mov     esi, [ebp+3Ch]             ; EB P가 가리키는 다른 PE 이미지의 e_lfanew 읽기

push    ebp                        ; 두 번째 PE 이미지의 베이스 주소 전달

add     esi, ebp                   ; ESI = 두 번째 이미지 베이스 + e_lfanew
                                   ; ESI가 두 번째 이미지의 NT Header를 가리킴

mov     ebx, eax                   ; EBX = 첫 번째 PE의 Export Directory 주소 보관

push    esi                        ; 두 번째 PE의 NT Header 주소 전달

mov     [esp+68h+var_30], ebx      ; 첫 번째 Export Directory 주소를 로컬 변수에 저장

mov     ecx, [esi+78h]             ; 두 번째 PE의 Export Directory RVA 읽기

push    ecx                        ; Export Directory RVA 전달

call    sub_401040                 ; 두 번째 PE의 Export Directory 주소 처리
                                   ; 반환값 EAX = 두 번째 Export Directory 주소로 추정

mov     edx, [esp+6Ch+argc]        ; 스택 로컬 변수 argc에 저장된 값 읽기
                                   ; IDA가 붙인 로컬 변수명이며 C의 argc라고 단정할 수 없음

mov     ebp, eax                   ; EBP = 두 번째 Export Directory 주소 보관

mov     eax, mo v[ebx+1Ch]             ; 첫 번째 Export Directory의 AddressOfFunctions RVA 읽기
                                   ; +0x1C = 함수 주소 테이블 RVA

push    edx                        ; 보조 함수에 전달할 추가 인자

push    edi                        ; 첫 번째 PE의 NT Header 주소 전달

push    eax                        ; AddressOfFunctions RVA 전달

call    sub_401040                 ; 함수 주소 테이블의 주소 처리
                                   ; 반환값 EAX = 처리된 함수 주소 테이블 주소로 추정

mov     ecx, [esp+78h+argc]        ; 로컬 변수 argc에 저장된 값 읽기

mov     edx, [ebx+24h]             ; AddressOfNameOrdinals RVA 읽기
                                   ; +0x24 = Ordinal 테이블 RVA

push    ecx                        ; 추가 인자 전달

push    edi                        ; 첫 번째 PE의 NT Header 주소 전달

push    edx                        ; AddressOfNameOrdinals RVA 전달

mov     [esp+84h+var_38], eax      ; 앞에서 얻은 AddressOfFunctions 주소 저장

call    sub_401040                 ; Ordinal 테이블 주소 처리
                                   ; 반환값 EAX = 처리된 Ordinal 테이블 주소로 추정

mov     ecx, [ebx+20h]             ; AddressOfNames RVA 읽기
                                   ; +0x20 = 이름 테이블 RVA

mov     [esp+84h+var_20], eax      ; 처리된 Ordinal 테이블 주소 저장

mov     eax, [esp+84h+argc]        ; 추가 인자 읽기

push    eax                        ; 추가 인자 전달

push    edi                        ; 첫 번째 PE의 NT Header 주소 전달

push    ecx                        ; AddressOfNames RVA 전달

call    sub_401040                 ; 이름 테이블 주소 처리
                                   ; 반환값 EAX = 처리된 이름 테이블 주소로 추정

mov     edx, [esp+90h+argv]        ; 로컬 변수 argv에 저장된 값 읽기

mov     edi, [esi+7Ch]             ; 두 번째 PE의 Export Directory 크기 읽기
                                   ; DataDirectory[0].Size

mov     [esp+90h+var_24], eax      ; 처리된 AddressOfNames 주소 저장

mov     eax, [esi+78h]             ; 두 번째 PE의 Export Directory RVA 읽기

push    edx                        ; 추가 인자 전달

push    esi                        ; 두 번째 PE의 NT Header 주소 전달

push    eax                        ; Export Directory RVA 전달

call    sub_401070                 ; Export Directory 관련 메모리 처리 함수 호출
                                   ; 반환값 EAX는 아래에서 복사된 영역의 오프셋으로 사용됨
```



<b>2. Export Directory 복사</b>

여기부터는 <code>rep movsd</code>와 <code>rep movsb</code>를 사용해 Export Directory 내용을 복사한다.

```asm
mov     ecx, edi                   ; ECX = Export Directory 크기
                                   ; REP 명령의 반복 횟수 계산에 사용

mov     esi, ebx                   ; ESI = 원본 Export Directory 주소
                                   ; 복사 원본 포인터

mov     edx, ecx                   ; EDX = Export Directory 전체 크기 보관

mov     edi, ebp                   ; EDI = 대상 Export Directory 주소
                                   ; 복사 대상 포인터

shr     ecx, 2                     ; ECX = 크기 / 4
                                   ; DWORD(4바이트) 단위 복사 횟수

rep movsd                          ; [ESI]에서 [EDI]로 DWORD 단위 복사
                                   ; ECX가 0이 될 때까지 반복
                                   ; 복사 후 ESI와 EDI는 복사한 크기만큼 증가

mov     ecx, edx                   ; ECX = 원래 전체 크기 복원

add     esp, 48h                   ; 스택에 쌓인 임시 인자 및 데이터를 정리

and     ecx, 3                     ; ECX = 전체 크기 % 4
                                   ; DWORD 복사 후 남은 바이트 수 계산

mov     [esp+54h+var_18], eax      ; sub_401070의 반환값을 로컬 변수에 저장

rep movsb                          ; 남은 1~3바이트를 바이트 단위로 복사
                                   ; ECX가 0이 될 때까지 반복

mov     ecx, [ebx+14h]             ; 원본 Export Directory의 NumberOfFunctions 읽기
                                   ; Export된 함수 개수

mov     [ebp+14h], ecx             ; 대상 Export Directory에 NumberOfFunctions 기록

mov     edx, [ebx+18h]             ; 원본 NumberOfNames 읽기
                                   ; 이름으로 Export된 항목의 개수

lea     ebx, [ebp+28h]             ; EBX = 대상 Export Directory + 0x28
                                   ; Export Directory 구조체 끝 다음 위치

mov     [ebp+18h], edx             ; 대상 Export Directory에 NumberOfNames 기록

shl     ecx, 4                     ; ECX = NumberOfFunctions * 16
                                   ; 함수 개수에 16을 곱함
                                   ; 이후 메모리 영역 배치 계산에 사용

lea     edx, [ebx+eax]             ; EDX = EBX + EAX
                                   ; 대상 영역에서 특정 테이블이 배치될 주소 계산

mov     [ebp+0Ch], edx             ; 대상 Export Directory의 Name 필드에 EDX 기록
                                   ; 주의: IMAGE_EXPORT_DIRECTORY +0x0C는 Name RVA 필드
                                   ; 이 코드의 실제 값이 RVA인지 VA인지는 후속 변환을 확인해야 함

mov     esi, dword_403010          ; 전역 데이터 dword_403010의 4바이트 값 읽기

mov     edx, ebx                   ; EDX = 현재 대상 테이블 시작 위치 보관

add     ebx, 10h                   ; EBX = EBX + 0x10
                                   ; 다음 데이터 영역으로 이동

mov     [esp+54h+var_34], ebx      ; 계산된 주소를 로컬 변수 var_34에 저장

mov     [edx], esi                 ; 대상 메모리 [EDX]에 전역 데이터 기록

mov     esi, dword_403014          ; dword_403014 값 읽기

mov     [edx+4], esi               ; 대상 메모리 +4에 기록

mov     esi, dword_403018          ; dword_403018 값 읽기

mov     [edx+8], esi               ; 대상 메모리 +8에 기록

mov     esi, dword_40301C          ; dword_40301C 값 읽기

mov     [edx+0Ch], esi             ; 대상 메모리 +0x0C에 기록
                                   ; 총 16바이트의 고정 데이터 기록

mov     edx, [ebp+14h]             ; 대상 Export Directory의 NumberOfFunctions 읽기

lea     esi, [ebx+edx*4]           ; ESI = EBX + NumberOfFunctions * 4
                                   ; 함수 개수에 따른 테이블 영역 계산

lea     edi, [ebx+edx*8]           ; EDI = EBX + NumberOfFunctions * 8
                                   ; 함수 개수에 따른 또 다른 테이블 영역 계산

mov     [esp+54h+var_C], esi       ; 계산된 ESI 주소를 로컬 변수에 저장

mov     [esp+54h+var_10], edi      ; 계산된 EDI 주소를 로컬 변수에 저장

lea     edx, [ebx+eax]             ; EDX = EBX + EAX
                                   ; 대상 메모리 내 다음 테이블 주소 계산

add     ebx, ecx                   ; EBX = EBX + NumberOfFunctions * 16
                                   ; 함수 개수에 따른 영역 크기만큼 이동

mov     [ebp+1Ch], edx             ; 대상 Export Directory의 AddressOfFunctions에 기록
                                   ; +0x1C = 함수 주소 테이블 RVA 필드

lea     edx, [esi+eax]             ; EDX = ESI + EAX
                                   ; 다음 테이블 주소 계산

add     eax, edi                   ; EAX = EAX + EDI
                                   ; 다음 테이블 주소 계산

mov     [ebp+24h], edx             ; 대상 Export Directory의 AddressOfNameOrdinals에 기록
                                   ; +0x24 = Ordinal 테이블 RVA 필드

mov     [ebp+20h], eax             ; 대상 Export Directory의 AddressOfNames에 기록
                                   ; +0x20 = 이름 테이블 RVA 필드
```

| 오프셋 | IMAGE\_EXPORT\_DIRECTORY 필드 | 의미 |
| --- | --- | --- |
| <code>+0x0C</code> | Name | DLL 이름의 RVA |
| <code>+0x14</code> | NumberOfFunctions | Export 함수 개수 |
| <code>+0x18</code> | NumberOfNames | 이름이 있는 Export 개수 |
| <code>+0x1C</code> | AddressOfFunctions | 함수 주소 테이블 RVA |
| <code>+0x20</code> | AddressOfNames | 함수 이름 테이블 RVA |
| <code>+0x24</code> | AddressOfNameOrdinals | Ordinal 테이블 RVA |



<b>3. Export 테이블 순회를 위한 초기화</b>

```asm
mov     eax, [esp+54h+var_30]      ; 앞에서 저장한 첫 번째 Export Directory 주소 읽기

xor     ecx, ecx                   ; ECX = 0
                                   ; 반복 처리에 사용할 카운터 초기화

xor     edx, edx                   ; EDX = 0
                                   ; 보조 카운터 또는 인덱스 초기화

mov     ebp, [eax+14h]             ; NumberOfFunctions 읽기
                                   ; 앞으로 처리할 Export 함수 개수

mov     [esp+54h+argv], ecx        ; argv 로컬 변수에 0 저장
                                   ; 배열 인덱스 또는 진행 상태 초기화

test    ebp, ebp                   ; NumberOfFunctions가 0인지 확인
                                   ; EBP와 0을 AND 연산하되 결과는 저장하지 않음

mov     [esp+54h+var_28], edx      ; var_28에 0 저장
                                   ; 보조 인덱스 또는 진행 상태 초기화

jbe     loc_4017D4                 ; 앞의 TEST 결과가 0이거나 부호 없는 비교에서 이하이면 분기
                                   ; NumberOfFunctions가 0이면 Export 처리 반복을 건너뜀
```



1. e\_lfanew 를 이용해 PE 이미지의 NT\_HEADER 위치를 계산
2. Export Directory 주소 확보(+0x78에서 Export Directory RVA 읽기)
3. Export 테이블 주소 확보
4. Export Directory 복사 (REP MOVSD + REP MOVSB)
5. 대상 Export Directory 재구성(함수 개수와 각 테이블의 위치를 새 영역에 기록)
6. Export 함수 순회 준비 (NumberOfFunctions 확인 후 다음 처리 구간 으로 분기혹은 다음 명령어 실행)



<code>NumberOfFunctions</code>가 <b>0개가 아니기때문에 </b><code>jbe loc_4017D4</code><b>에서 분기하지 않고 다음 명령어 구간인 4017D4가 실행된다. </b>

![분석 이미지 025]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/025.png' | relative_url }})



CopyFileA 함수에 의해 Lab01-01.dll 파일을 C:\\\\windows\\\\system32\\\\ 디렉토리에 kerne132 이름으로 복사 후 종료한다.



<p>
핵심 브레이크 포인트 
</p>

<table>
<tr>
<td>
<b>주소</b>
</td>
<td>
<b>핵심 명령어</b>
</td>
<td>
<b>중단 시점의 의미</b>
</td>
<td>
<b>주요 레지스터 및 메모리 확인 포인트</b>
</td>
</tr>
<tr>
<td>
<b><code>004010EC</code></b>
</td>
<td>
<code>MOV ESI, EAX</code>
</td>
<td>
<code>MapViewOfFile</code> 반환 직후, 매핑된 버퍼 베이스 주소 확보
</td>
<td>
<b><code>EAX</code></b><b> / </b><b><code>ESI</code></b>: 파일 매핑 베이스 주소(0이면 매핑 실패로 <code>004011D5</code> 종료). 덤프 창에서 <code>ESI</code>로 이동해 <code>MZ</code> 및 <code>ESI + [ESI+0x3C]</code>의 <code>PE\0\0</code> 확인
</td>
</tr>
<tr>
<td>
<b><code>00401174</code></b>
</td>
<td>
<code>CALL _stricmp</code>
</td>
<td>
Import Descriptor의 DLL 이름 문자열 비교 직전
</td>
<td>
<b><code>EBX</code></b><b> (인자1 </b><b><code>s1</code></b><b>)</b>: 변환된 DLL 이름 문자열 포인터. <b><code>00403020</code></b><b> (인자2 </b><b><code>s2</code></b><b>)</b>: <code>"kernel32.dll"</code>. 반환 <code>EAX == 0</code>일 때만 패치 분기(<code>00401181</code>) 진입
</td>
</tr>
<tr>
<td>
<b><code>00401196</code></b>
</td>
<td>
<code>REP MOVSD</code>
</td>
<td>
<code>"kernel32.dll"</code> 일치 후 <code>"kerne132.dll"</code> 덮어쓰기 실행
</td>
<td>
<b><code>ESI</code></b>: 원본 문자열 <code>"kerne132.dll"</code>(<code>00403010</code>) 소스 포인터. <b><code>EDI</code></b>: 매핑 메모리 내 대상 DLL 이름 버퍼(<code>EBX</code>). <b><code>ECX</code></b>: DWORD 이동 횟수(<code>길이 >> 2</code>), 이어 <code>0040119D</code> <code>REP MOVSB</code>로 나머지 바이트 복사
</td>
</tr>
<tr>
<td>
<b><code>004011BB</code></b>
</td>
<td>
<code>CALL UnmapViewOfFile</code>
</td>
<td>
Import 루프 종료 후 수정된 메모리 버퍼를 디스크에 반영
</td>
<td>
<b><code>ESI</code></b><b> (인자 </b><b><code>BaseAddress</code></b><b>)</b>: 패치가 완료된 매핑 버퍼 주소. <code>EBP + 0xD0</code> 위치의 일부 필드 초기화(<code>0</code>) 후 디스크 파일로 변경 내용 반영
</td>
</tr>
</table>



---



# 4. 동적 분석 — OllyDbg 실행 추적

앞서 고급 정적 분석에서 살펴봤던 메인 함수 주소와 브레이크 포인트 주소들을 기반으로 Ollydbg에서 활용한다.

- Main함수 (00401440)에 브레이크 포인트 설정후 f9

0040144E 주소에서 00401484주소로 무조건 점프한다.

![분석 이미지 026]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/026.png' | relative_url }})



<p>
00401486 주소에서 0040148D 주소로 무조건 점프한다. 
</p>

![분석 이미지 027]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/027.png' | relative_url }})



이후 EAX값을 초기화해서 0으로 만든다. JNZ는 0이 아닐때 점프이므로 점프하지 않고 다음 명령어를 실행한다. 004014AC 주소에서 CreateFileA를 호출하여 파일핸들을 얻는다. 호출하기전에 스택에 push된 파라미터를 확인한다.

![분석 이미지 028]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/028.png' | relative_url }})

CreateFileA(FileName, Access, ShareMode, pSecurity, Mode, Attributes, hTemplateFile)

CrearteFileA(”C:\\Windows\\System32\\kernel32.dll”, GENERIC\_READ, FILE\_SHARE\_READ, NULL, OPEN\_EXISTING, 0, NULL)



레지스터 EAX에서 반환된 값을 확인한다. 1C는 kernel32.dll 파일의  핸들이다.

![분석 이미지 029]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/029.png' | relative_url }})



<p>
004014C3 주소에서 CreateFileMappingA 함수를 호출하여 C:\\Windows\\System32\\kernel32.dll 에 대한 파일 매핑 개체를 생성한다. 
</p>

![분석 이미지 030]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/030.png' | relative_url }})



CreateFileMappingA를 호출하기전에 스택에 push된 파라미터들을 확인한다.

![분석 이미지 031]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/031.png' | relative_url }})



CreateFileMappingA(hFile, pSecurity, Protection, MaximumSizeHigh, MaximumSizeLow, MapName)

CreateFileMappingA(0000001C, NULL, PAGE\_READONLY, 0, 0, NULL)



CreatFileMappingA를 호출후 EAX에서 반환된 값을 확인한다. 리턴값은 매핑된 kernel32.dll의 파일 매핑 개체 핸들이다.

![분석 이미지 032]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/032.png' | relative_url }})



004014D4 주소에서 MapViewOfFile을 호출한여 C:\\Windows\\System32\\kernel32.dll 에 대한 파일 매핑 개체뷰를 생성한다.

![분석 이미지 033]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/033.png' | relative_url }})



MapViewOfFile함수를 호출하기 전 스택에 push된 파라미터들을 확인한다.

![분석 이미지 034]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/034.png' | relative_url }})



MapViewOfFile(hMapObject, AccessMode, offsetHigh, offsetLow, MapSize)

MapViewOfFile(00000010, FILE\_MAP\_READ, 0, 0, 0)



함수 호출이후 eax에 반환된값을 확인한다. 리턴값은 매핑된 파일개체 뷰의 시작 주소이다.

![분석 이미지 035]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/035.png' | relative_url }})



004014F0 주소에서 CreateFileA 함수를 호출하여 Lab01-01.dll의 파일 핸들을 얻는다.

![분석 이미지 036]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/036.png' | relative_url }})



CreateFileA를 호출하기전에 스택에 push된 파라미터들을 확인한다.

![분석 이미지 037]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/037.png' | relative_url }})



CreateFileA(FileName, Access, ShareMode, pSecurity, Mode, Attritubtes, hTemplateFile);

<p>
CreateFileA(”Lab01-01.dll”, GENERIC\_ALL, FILE\_SHARE\_READ, NULL, OPEN\_EXISTING, 0, NULL); 
</p>



eax에 반환된 값은 Lab01-01.dll의 파일 핸들이다.

![분석 이미지 038]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/038.png' | relative_url }})



<p>
Lab01-01.dll에서 핸들을 획득했다면 CMP EAX, -1 의 값이 0이 아니므로 JNZ에 의해 00401503 주소로 점프하여 exit을 건너뛴다. 즉, 프로그램이 종료하지 않고 계속된다. 
</p>

![분석 이미지 039]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/039.png' | relative_url }})



<p>
0040150C 주소에서 CreateFileMAppingA 함수를 호출하여 Lab01-01.dll에 대한 파일 매핑 개체를 생성한다. 
</p>

![분석 이미지 040]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/040.png' | relative_url }})



함수를 호출하기전에 스택에 push된 파라미터를 확인한다. 0012FEE4 스택 주소에 28(Lab01-01.dll의 핸들)이 psuh되어 있다.

![분석 이미지 041]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/041.png' | relative_url }})



<p>
CreateFileMappingA 함수의 리턴값을 EAX에서 확인한다. 2C는 Lab01-01.dll의 파일 매핑개체의 핸들이다. 
</p>

![분석 이미지 042]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/042.png' | relative_url }})



CreateFimeMappingA의 결과값이 2c 핸들이고, 이를 CMP EAX, -1 하면 0이 아니므로 JNZ에 의해 점프한다.

![분석 이미지 043]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/043.png' | relative_url }})



00401525 주소에서 MapViewOfFile함수를 호출하여 Lab01-01.dll에 대한 파일 매핑 개체 뷰를 생성한다.

![분석 이미지 044]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/044.png' | relative_url }})



<p>
MapViewOfFile함수를 호출하기 전 스택에 push된 값을 확인한다. 
</p>

![분석 이미지 045]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/045.png' | relative_url }})



MapVIewOfFile함수의 리턴값을 확인한다. 리턴값은 매핑된 뷰의 시작 주소이다.

![분석 이미지 046]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/046.png' | relative_url }})



Lab01-01.dll에 대한 매핑 개체 뷰가 생성되면 리턴값이 0이 아니므로 JNZ에 의해 점프하여 프로그램이 지속된다.

![분석 이미지 047]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/047.png' | relative_url }})



00401538로 이동되었다면 004017D4로 이동하고 브레이크 포인트를 건다.

![분석 이미지 048]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/048.png' | relative_url }})



<p>
40107D4 주소에서 kernel32.dll의 핸들을 해제하기 전에 스택에 push된 hobject값을 확인한다. 
</p>

![분석 이미지 049]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/049.png' | relative_url }})



eax에서 closeHandle의 반환값을 확인한다. 01이면 성공적으로 해제되었다는 의미이다.

![분석 이미지 050]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/050.png' | relative_url }})



004017E5 주소에서 CloseHandle을 호출해 Lab01-01.dll의 CloseHandle하기전에 스택에 push된 값을 확인한다. 28은 Lab01-01.dll의 핸들이다.

![분석 이미지 051]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/051.png' | relative_url }})

![분석 이미지 052]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/052.png' | relative_url }})



<p>
eax에 반환된값을 확인하여 CloseHandle 성공여부를 판단한다. 
</p>

![분석 이미지 053]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/053.png' | relative_url }})

## 4.1. 현재까지 확인된 동작 정리

<p>
현재 동작을 함수흐름으로 나눈다면 크게 아래로 나눌수 있다. 
</p>

CreateFileA -> CreateFileMappingA -> MapviewofFile

CreateFileMappingA로 kernel32.dll을 매핑한뒤 MapviewofFile은 kernel32.dll의 이미지 시작 주소를 리턴한다.(PE 파일이라면 MZ 헤더. 현재는 00410000) 이후 [+0x3C](https://app.notion.com/p/e_lfanew)로 NT 헤더(e\_lfanew)를 구하면 0401003C라는 메모리 주소가 나온다. 메모리 뷰에서 0041003C에 있는 <b>F0 00 00 00을 리틀 엔디언으로 해석하면  00 00 00 F0이 된다. </b>

<b>e\_lfanew = 0x000000F0</b>

<p>
 아래 <code>This program cannot be run in DOS mode</code> ASCII로 보여 mz 헤더인것을 확인할 수 있다.<br /><br />이 예제에서 중요한 점은<code>CreateFileMappingA</code> 의Protection 파라미터에 <code>SEC_IMAGE</code>(0x01000000)가 없고 <code>PAGE_READONLY</code>만 있으므로, <code>MapViewOfFile</code>이 돌려주는 <code>0x00410000</code>은 디스크 파일을 그대로 올린 뷰이다. 아래 코드 영역에서 실제로 Push 된 파라미터들을 확인한다.
</p>

![분석 이미지 054]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/054.png' | relative_url }})



| 인자 | 값 |
| --- | --- |
| hFile | EAX (<code>CreateFileA</code>로 연 kernel32.dll 핸들) |
| pSecurity | NULL |
| Protection | <code>2</code> = <code>PAGE_READONLY</code> |
| MaxSizeHigh/Low | 0 / 0 (파일 전체 크기) |
| MapName | NULL |



![분석 이미지 055]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/055.png' | relative_url }})

![분석 이미지 056]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/056.png' | relative_url }})



<p>
PE 시그니쳐 주소는 Base + 0xF0을 더해서 구할수 있다. 
</p>

<b> 0x00410000 + 0xF0 = 0x004100F0(PeSignature Address)</b>

![분석 이미지 057]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/057.png' | relative_url }})



<br />IMAGE\_NT\_HEADERS = PE 시그니처 + IMAGE\_FILE\_HEADER + IMAGE\_OPTIONAL\_HEADER32

<b>주소 범위: 004100F0 \~ 004101E7</b><br />

![분석 이미지 058]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/058.png' | relative_url }})

<columns>
<column ratio="50">
![분석 이미지 059]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/059.png' | relative_url }})

![분석 이미지 060]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/060.png' | relative_url }})
</column>
<column ratio="50">
![분석 이미지 061]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/061.png' | relative_url }})

![분석 이미지 062]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/062.png' | relative_url }})
</column>
</columns>

<columns>
<column ratio="50">
![분석 이미지 063]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/063.png' | relative_url }})
</column>
<column ratio="50">
![분석 이미지 064]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/064.png' | relative_url }})


</column>
</columns>

| 구조체 | 오프셋 | 주소 | 크기 | 필드 | 바이트 | Little Endian | 의미 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OPTIONAL\_HEADER32 | +0x50 | 00410140 | 4 | SizeOfImage | 00 00 13 00 | 0x00130000 | 메모리에 로드됐을 때 이미지 전체 크기, 1,245,184 byte |
|  | +0x54 | 00410144 | 4 | SizeOfHeaders | 00 04 00 00 | 0x00000400 | 헤더 전체 크기, 1,024 byte (첫 섹션의 PointerToRawData와 일치) |
|  | +0x58 | 00410148 | 4 | CheckSum | BC DF 12 00 | 0x0012DFBC | 이미지 체크섬, 1,236,924 |
|  | +0x5C | 0041014C | 2 | Subsystem | 03 00 | 0x0003 | 서브시스템: Windows CUI(콘솔) |
|  | +0x5E | 0041014E | 2 | DllCharacteristics | 00 00 | 0x0000 | DLL 속성 플래그 없음 |
|  | +0x60 | 00410150 | 4 | SizeOfStackReserve | 00 00 04 00 | 0x00040000 | 스택 예약 크기, 262,144 byte |
|  | +0x64 | 00410154 | 4 | SizeOfStackCommit | 00 10 00 00 | 0x00001000 | 스택 커밋 크기, 4,096 byte |
|  | +0x68 | 00410158 | 4 | SizeOfHeapReserve | 00 00 10 00 | 0x00100000 | 힙 예약 크기, 1,048,576 byte |
|  | +0x6C | 0041015C | 4 | SizeOfHeapCommit | 00 10 00 00 | 0x00001000 | 힙 커밋 크기, 4,096 byte |
|  | +0x70 | 00410160 | 4 | LoaderFlags | 00 00 00 00 | 0 | 예약 |
|  | +0x74 | 00410164 | 4 | NumberOfRvaAndSizes | 10 00 00 00 | 0x00000010 | DataDirectory 항목 수 16개 |
| \[10\] Load Config | +0xC8 | 004101B8 | 4 | VirtualAddress | 90 E5 04 00 | 0x0004E590 | Load Config RVA, 320,912 |
|  | +0xCC | 004101BC | 4 | Size | 40 00 00 00 | 0x00000040 | 64 byte |
| \[11\] Bound Import | +0xD0 | 004101C0 | 4 | VirtualAddress | 88 02 00 00 | 0x00000288 | Bound Import RVA, 648 |
|  | +0xD4 | 004101C4 | 4 | Size | 1C 00 00 00 | 0x0000001C | 28 byte |
| \[12\] IAT | +0xD8 | 004101C8 | 4 | VirtualAddress | 00 10 00 00 | 0x00001000 | IAT RVA, 4,096 |
|  | +0xDC | 004101CC | 4 | Size | 24 06 00 00 | 0x00000624 | 1,572 byte |
| \[13\] Delay Import | +0xE0 | 004101D0 | 4 | VirtualAddress | 00 00 00 00 | 0 | 없음 |
|  | +0xE4 | 004101D4 | 4 | Size | 00 00 00 00 | 0 |  |
| \[14\] COM Descriptor | +0xE8 | 004101D8 | 4 | VirtualAddress | 00 00 00 00 | 0 | 없음 |
|  | +0xEC | 004101DC | 4 | Size | 00 00 00 00 | 0 |  |
| \[15\] Reserved | +0xF0 | 004101E0 | 4 | VirtualAddress | 00 00 00 00 | 0 | 예약 |
|  | +0xF4 | 004101E4 | 4 | Size | 00 00 00 00 | 0 |  |
| 구조체 | 오프셋 | 주소 | 크기 | 필드 | 바이트 | Little Endian | 의미 |
| OPTIONAL\_HEADER32 | +0x50 | 00410140 | 4 | SizeOfImage | 00 00 13 00 | 0x00130000 | 메모리에 로드됐을 때 이미지 전체 크기, 1,245,184 byte |
|  | +0x54 | 00410144 | 4 | SizeOfHeaders | 00 04 00 00 | 0x00000400 | 헤더 전체 크기, 1,024 byte (첫 섹션의 PointerToRawData와 일치) |
|  | +0x58 | 00410148 | 4 | CheckSum | BC DF 12 00 | 0x0012DFBC | 이미지 체크섬, 1,236,924 |
|  | +0x5C | 0041014C | 2 | Subsystem | 03 00 | 0x0003 | 서브시스템: Windows CUI(콘솔) |
|  | +0x5E | 0041014E | 2 | DllCharacteristics | 00 00 | 0x0000 | DLL 속성 플래그 없음 |
|  | +0x60 | 00410150 | 4 | SizeOfStackReserve | 00 00 04 00 | 0x00040000 | 스택 예약 크기, 262,144 byte |
|  | +0x64 | 00410154 | 4 | SizeOfStackCommit | 00 10 00 00 | 0x00001000 | 스택 커밋 크기, 4,096 byte |
|  | +0x68 | 00410158 | 4 | SizeOfHeapReserve | 00 00 10 00 | 0x00100000 | 힙 예약 크기, 1,048,576 byte |
|  | +0x6C | 0041015C | 4 | SizeOfHeapCommit | 00 10 00 00 | 0x00001000 | 힙 커밋 크기, 4,096 byte |
|  | +0x70 | 00410160 | 4 | LoaderFlags | 00 00 00 00 | 0 | 예약 |
|  | +0x74 | 00410164 | 4 | NumberOfRvaAndSizes | 10 00 00 00 | 0x00000010 | DataDirectory 항목 수 16개 |
| \[10\] Load Config | +0xC8 | 004101B8 | 4 | VirtualAddress | 90 E5 04 00 | 0x0004E590 | Load Config RVA, 320,912 |
|  | +0xCC | 004101BC | 4 | Size | 40 00 00 00 | 0x00000040 | 64 byte |
| \[11\] Bound Import | +0xD0 | 004101C0 | 4 | VirtualAddress | 88 02 00 00 | 0x00000288 | Bound Import RVA, 648 |
|  | +0xD4 | 004101C4 | 4 | Size | 1C 00 00 00 | 0x0000001C | 28 byte |
| \[12\] IAT | +0xD8 | 004101C8 | 4 | VirtualAddress | 00 10 00 00 | 0x00001000 | IAT RVA, 4,096 |
|  | +0xDC | 004101CC | 4 | Size | 24 06 00 00 | 0x00000624 | 1,572 byte |
| \[13\] Delay Import | +0xE0 | 004101D0 | 4 | VirtualAddress | 00 00 00 00 | 0 | 없음 |
|  | +0xE4 | 004101D4 | 4 | Size | 00 00 00 00 | 0 |  |
| \[14\] COM Descriptor | +0xE8 | 004101D8 | 4 | VirtualAddress | 00 00 00 00 | 0 | 없음 |
|  | +0xEC | 004101DC | 4 | Size | 00 00 00 00 | 0 |  |
| \[15\] Reserved | +0xF0 | 004101E0 | 4 | VirtualAddress | 00 00 00 00 | 0 | 예약 |
|  | +0xF4 | 004101E4 | 4 | Size | 00 00 00 00 | 0 |  |

<code>SizeOfHeaders</code>(0x400)가 첫 섹션 <code>.text</code>의 <code>PointerToRawData</code>(0x400)와 같다.

<code>.text</code>의 <code>SizeOfRawData</code>(0x83200)가 <code>SizeOfCode</code>와 같다

- <code>.text</code> 파일 끝(0x400 + 0x83200 = 0x83600)이 <code>.data</code>의 <code>PointerToRawData</code>(0x83600)와 이어진다.
- <code>NumberOfRvaAndSizes</code>가 16이기 때문에 <code>DataDirectory</code>는 <code>00410168 ~ 004101E7</code>이고, 섹션 테이블이 <code>004101E8</code>에서 시작하는 것과 맞다.

이제 Export Directory 위치를 계산할 수 있다.

| 단계 | 계산 | 결과 |
| --- | --- | --- |
| Export RVA | <code>DataDirectory[0].VirtualAddress</code> | 0x262C (9,772) |
| 속한 섹션 | <code>.text</code>: 0x1000 ≤ 0x262C \< 0x1000 + 0x830C9 | <code>.text</code> |
| 파일 오프셋 | 0x262C − 0x1000 + 0x400 | <b>0x1A2C (6,700)</b> |
| 메모리 주소 | 0x00410000 + 0x1A2C | <b>0x00411A2C</b> |
| 구조체 범위 | 시작 \~ 시작 + 0x27 (40바이트) | <b>00411A2C \~ 00411A53</b> |
| export 데이터 전체 | 시작 \~ 시작 + 0x6CFD − 1 (27,901바이트) | 00411A2C \~ 00418728 |





| 구조체 | 오프셋 | 주소 | 크기 | 필드 | 바이트 | Little Endian | 의미 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| IMAGE\_EXPORT\_DIRECTORY | +0x00 | 00411A2C | 4 | Characteristics | 00 00 00 00 | 0 | 예약 (0) |
|  | +0x04 | 00411A30 | 4 | TimeDateStamp | E1 5B 02 48 | 0x48025BE1 | export 테이블 생성 시각 (FILE\_HEADER보다 약 7시간 10분 이전) |
|  | +0x08 | 00411A34 | 2 | MajorVersion | 00 00 | 0 |  |
|  | +0x0A | 00411A36 | 2 | MinorVersion | 00 00 | 0 |  |
|  | +0x0C | 00411A38 | 4 | Name | 8E 4B 00 00 | 0x00004B8E | DLL 이름 문자열 RVA, 19,342 |
|  | +0x10 | 00411A3C | 4 | Base | 01 00 00 00 | 1 | 시작 ordinal |
|  | +0x14 | 00411A40 | 4 | NumberOfFunctions | B9 03 00 00 | 0x000003B9 | EAT 항목 수, 953 |
|  | +0x18 | 00411A44 | 4 | NumberOfNames | B9 03 00 00 | 0x000003B9 | 이름 export 수, 953 |
|  | +0x1C | 00411A48 | 4 | AddressOfFunctions | 54 26 00 00 | 0x00002654 | EAT RVA, 9,812 |
|  | +0x20 | 00411A4C | 4 | AddressOfNames | 38 35 00 00 | 0x00003538 | 이름 RVA 배열의 RVA, 13,624 |
|  | +0x24 | 00411A50 | 4 | AddressOfNameOrdinals | 1C 44 00 00 | 0x0000441C | ordinal(WORD) 배열의 RVA, 17,436 |

IMAGE\_EXPORT\_DIRECTORY의 구조체 범위는 <code>00411A2C ~ 00411A53</code>(40바이트)이다. 그 뒤 <code>00411A54</code>부터 EAT가 바로 이어진다.

![분석 이미지 065]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/065.png' | relative_url }})

각 RVA는 <code>RVA + 0x0040F400</code>으로 주소가 나옵니다. <code>.text</code> 섹션에서 <code>0x00410000 - 0x1000 + 0x400</code>을 적용한 값이다.

| 영역 | RVA | 파일 오프셋 | 주소 범위 | 크기 |
| --- | --- | --- | --- | --- |
| Export Directory | 0x0000262C | 0x1A2C | 00411A2C \~ 00411A53 | 40 |
| AddressOfFunctions (953 × 4) | 0x00002654 | 0x1A54 | 00411A54 \~ 00412937 | 3,812 (0xEE4) |
| AddressOfNames (953 × 4) | 0x00003538 | 0x2938 | 00412938 \~ 0041381B | 3,812 (0xEE4) |
| AddressOfNameOrdinals (953 × 2) | 0x0000441C | 0x381C | 0041381C \~ 00413F8D | 1,906 (0x772) |
| DLL 이름 + 함수 이름 문자열 | 0x00004B8E \~ 0x00009328 | 0x3F8E | 00413F8E \~ 00418728 | 18,331 |
| <b>export 전체</b> | 0x0000262C \~ 0x00009328 |  |  |  |

<p>
<code>0x00413F8E</code> 에서 DLL을 확인해보면 KERNEL32.dll과 그 뒤에 함수들의 문자열이 기록되어 있다. 
</p>

![분석 이미지 066]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/066.png' | relative_url }})

정적분석에서 확인했던 kernel32.dll의 함수 목록과 맞는지 비교하면 같은것을 확인할 수 있다.

![분석 이미지 067]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/067.png' | relative_url }})



마찬가지로 Lab01-01.dll을 PAGE\_READWRITE로 매핑한뒤 MapViewOfFile이 리턴한 EAX에 Lab01-01.dll의 시작주소(004100000)를 기록한다. 이 주소값이 덮어쓰기 대상 버퍼의 시작점이다.<br />

![분석 이미지 068]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/068.png' | relative_url }})



## 4.2. 파일 복사 관련 동작

004017F4 주소에서 CopyFileA 함수를 호출한다. 호출하기전에 stack에 push된 파라미터들을 확인한다.

![분석 이미지 069]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/069.png' | relative_url }})



![분석 이미지 070]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/070.png' | relative_url }})



CopyFileA(ExistingFileName, NewFileName, FailIfExists)

CopyFileA(”Lab01-01.dll”, “C:\\windows\\system32\\kerne132.dll”)



함수 실행후 eax값을 확인한다. 01이면 성공이다.

![분석 이미지 071]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/071.png' | relative_url }})



C:\\windows\\system32 아래 경로에 kerne132.dll이 복사되었는지 확인한다.

![분석 이미지 072]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/072.png' | relative_url }})



hashcalc를 활용하여 Lab01-01.dll과 sysetm32아래의 kerne132.dll이 같은지 확인한다.

![분석 이미지 073]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/073.png' | relative_url }})



<p>
0040180B 주소에서 004011E0 함수를 호출한다. 이 함수가 호출되면 system32/kernel32.dll 대신 system32.kerne132.dll을 실행하게 된다. 
</p>

![분석 이미지 074]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/074.png' | relative_url }})









<br /><br />

![분석 이미지 075]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/075.png' | relative_url }})



## 4.3. <b>Import Table 재귀 루틴 관련 동작</b>

![분석 이미지 076]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/076.png' | relative_url }})



<b>Lab01-01 함수(004011E0) 진입 </b>



<code>004011E0</code> 함수는 <b>깊이 제한을 두면서 폴더를 재귀 탐색하고, </b><b><code>.exe</code></b><b> 파일을 발견할 때마다 PE Import 패치 함수(</b><b><code>004010A0</code></b><b>)를 호출하여 실행파일의 import table을 수정하는 파일 탐색·전파 루틴이다. </b>

![분석 이미지 077]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/077.png' | relative_url }})

![분석 이미지 078]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/078.png' | relative_url }})



<b><span color="red">00401806</span></b> 주소에 브레이크 포인트를 건다 이 지점에서<b> .rdata / 데이터 영역</b> 주소 <b>0x00403044</b>에 위치한 문자열 "C:\\\*"의 포인터(4바이트)를 스택에 푸시(ESP가 4 감소)한다.

```c++
00401806 | PUSH Lab01-01.00403044 ; ASCII "C:\*"
```

![분석 이미지 079]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/079.png' | relative_url }})



이후 <b><span color="red">0x004011E0</span></b>(walk 함수)을 호출한다.

```c++
0040180B | E8 D0F9FFFF | CALL Lab01-01.004011E0
```



<code>walk</code> 함수(<code>004011E0</code>)는 지정된 검색 경로(<code>"C:\*"</code> )를 기준으로 <b>하위 디렉터리를 깊이 우선(DFS)으로 재귀 순회하며 파일을 찾는 역할</b>을 한다. 아래는 어셈블리어를 기준으로 복원한 코드이다.

```c++
#include <windows.h>
#include <string.h>
#include <stdio.h>

// 전방 선언 (파일 분기 @ 0040135C에서 호출되는 후속 처리)
static void handle_file(const char *full_path);

void walk(const char *pattern, int depth)
{
    WIN32_FIND_DATAA fd;
    HANDLE hFind;
    char base_dir[MAX_PATH];
    char sub_pattern[MAX_PATH];
    char full_path[MAX_PATH];

    // CMP EAX, 7 / JG 00401434 (재귀 깊이 제한)
    if (depth > 7) {
        return;
    }

    // 00401204: FindFirstFileA(pattern, &fd)
    hFind = FindFirstFileA(pattern, &fd);
    // CMP ESI, -1 / JE 0040142C (INVALID_HANDLE_VALUE)
    if (hFind == INVALID_HANDLE_VALUE) {
        return;
    }

    // pattern이 "C:\*" 형태일 때 끝의 '*'를 제거해 기본 디렉터리 경로("C:\") 추출 (추정)
    // ...

    do {
        // 00401219: fd.dwFileAttributes & FILE_ATTRIBUTE_DIRECTORY
        if (fd.dwFileAttributes & FILE_ATTRIBUTE_DIRECTORY) {
            // 00401224~: "." 및 ".." 제외 
            if (strcmp(fd.cFileName, ".") == 0 || strcmp(fd.cFileName, "..") == 0) {
                continue;
            }

            // "<현재경로>\<폴더명>\*" 조립 후 재귀 호출 (추정)
            snprintf(sub_pattern, sizeof(sub_pattern), "%s%s\\*", base_dir, fd.cFileName);
            walk(sub_pattern, depth + 1);
        } else {
            // 0040135C: 파일 분기
            snprintf(full_path, sizeof(full_path), "%s%s", base_dir, fd.cFileName);
            handle_file(full_path);
        }
    } while (FindNextFileA(hFind, &fd)); // (추정)

    FindClose(hFind); // (추정)
}
```





## 4.4. 핵심 동작 흐름

- <b>재귀 깊이 제한(</b><b><code>depth > 7</code></b><b>):</b> 현재 탐색 깊이가 <code>7</code>을 넘으면 더 내려가지 않고 즉시 함수를 종료한다
- <b>디렉터리 열거 시작(</b><b><code>FindFirstFileA</code></b><b>):</b> 전달받은 검색 패턴(예: <code>"C:\*"</code>)으로 첫 항목을 찾고, 핸들이 유효하지 않으면(<code>INVALID_HANDLE_VALUE</code>) 종료한다.
- <b>폴더 분기(</b><b><code>FILE_ATTRIBUTE_DIRECTORY</code></b><b>):</b>
  - 현재/상위 폴더를 뜻하는 <code>"."</code>과 <code>".."</code>은 무한 루프를 막기 위해 건너뛴다. 이후 상세 설명한다.
  - 일반 하위 폴더면 <code><현재경로>\<폴더명>\*</code> 형태로 하위 패턴을 만들고 <code>depth + 1</code>로 카운터를 증가시키고 <code>walk</code>를 재귀 호출한다.
- <b>파일 분기(</b><b><code>0040135C</code></b><b>):</b> 디렉터리가 아닌 일반 파일을 만나면 파일 분기 루틴으로 점프한다. 앞서 설명한 <code>.code</code> 루틴 맥락에서는 여기서 확장자가 <code>.exe</code> 파일 대상을 골라 <b>Import Table을 조작된 파일로 연결</b>하는 후속 처리와 이어진다.
- <b>다음 항목 반복 및 정리(</b><b><code>FindNextFileA</code></b><b> → </b><b><code>FindClose</code></b><b>):</b> 같은 폴더의 다음 항목을 계속 조회하다가 더 이상 항목이 없으면 <code>FindClose</code>로 검색 핸들을 닫고 반한다.



<p>
004011E0에서 재귀 탐색 루틴을 시작한다. 함수 프롤로그를 확인한다. 
</p>



![분석 이미지 080]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/080.png' | relative_url }})



함수 진입 직후 <code>[ESP+8]</code>에 위치한 4바이트 값을 <code>EAX</code>로 읽고, <code>CALL</code> 명령어가 리턴 주소를 <code>[ESP]</code>에 push한 상태이므로, 진입 직후 <code>[ESP+4]</code>는 첫 번째 인자(<code>pattern</code>), <code>[ESP+8]</code>은 두 번째 인자(<code>depth</code>)가 된다. <br />스택 포인터(<code>ESP</code>)를 <code>0x144</code>(10진수 324바이트)만큼 아래로 내려 지역 변수와 버퍼 공간을 확보한다.

- 조금 전에 <code>EAX</code>에 담은 <code>depth</code> 값과 상수 <code>7</code>을 비교한다. (현재는 0)
- 이 비교 결과에 따라 이어지는 조건 분기(예: <code>JG</code> / <code>JNLE</code>)에서 <code>depth > 7</code>일 때 탐색을 중단하고 복귀하는 로직이 연결된다.



![분석 이미지 081]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/081.png' | relative_url }})

- <b><code>JG</code></b><b> (Jump if Greater):</b> 직전 비교(<code>CMP EAX, 7</code>)에서 <code>EAX</code>(<code>depth</code> 값)가 <code>7</code>보다 크면 점프한다. (부호 있는 정수 비교 기준, <code>EAX > 7</code>)
- <b><code>0F8F 3D020000</code></b><b> :</b> eax값이 7보다 크면 현재 위치에서 <code>0x23D</code> 바이트 떨어진 <code>0x00401434</code> 주소로 분기한다. 현재는 eax가 7보다 작기 때문에 다음 명령어를 실행한다.
- <b>목적지 </b><b><code>00401434</code></b><b>:</b> <code>walk</code> 함수의 탈출/종료 지점(함수 에필로그: 레지스터 <code>POP</code>, 스택 복구 <code>ADD ESP, 144</code>, <code>RETN</code>)이다.



![분석 이미지 082]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/082.png' | relative_url }})

깊이 검사를 통과한 뒤 <b>검색 패턴 인자를 꺼내고 </b><b><code>WIN32_FIND_DATAA</code></b><b>구조체 주소를 준비한후</b><b><code>FindFirstFileA</code></b><b>를 호출하는 부분이다. 성공을 하면 WIN32\_FIND\_DATAA 구조체의 시작주소를 반환.</b>



- <code>[ESP+158]</code>에 저장된 값(<code>00403044</code>, 즉 <code>"C:\*"</code> 문자열 포인터)을 <code>EBP</code>에 읽어들여서 스택 프레임 기준을 설정한다.

![분석 이미지 083]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/083.png' | relative_url }})

![분석 이미지 084]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/084.png' | relative_url }})

```c++
004011FE | 8D4424 14 | LEA EAX, DWORD PTR SS:[ESP+14] 
```

<p>
![분석 이미지 085]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/085.png' | relative_url }})

- <code>LEA</code>(Load Effective Address)로 <code>[ESP+14]</code>의 <b>메모리 주소 자체</b>를 <code>EAX</code>에 계산해 넣는다.
  ![분석 이미지 086]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/086.png' | relative_url }})
- 이 스택 영역(<code>ESP+14</code>부터 시작)이 <code>FindFirstFileA</code>가 결과를 채워 넣을 지역 변수 <code>WIN32_FIND_DATAA</code> 구조체 버퍼이다.
</p>

![분석 이미지 087]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/087.png' | relative_url }})

```c++
00401202 | 50 | PUSH EAX // lpFindFileData두번째 인자 WIN32_FIND_DATAA 구조체 시작 주소 0012FdB0
00401203 | 55 | PUSH EBP // lpFileName "C:\*" 문자열 포인터 00403044 푸시
00401204 | FF15 20204000 | CALL DWORD PTR DS:[<&KERNEL32.FindFirstFileA>] // KERNEL32.FindFirstFileA API를 호출
```

- <code>FindFirstFileA</code>의 두 번째 인자 <code>lpFindFileData</code> (<code>pFindFileData</code>)인 <code>&fd</code> 구조체 주소를 스택에 푸시.
- <code>FindFirstFileA</code>의 첫 번째 인자 <code>lpFileName</code> (<code>FileName</code>)인 <code>"C:\*"</code> 문자열 포인터(<code>00403044</code>)를 스택에 푸시.

![분석 이미지 088]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/088.png' | relative_url }})



<p>
- 실행이 끝나면 검색 핸들(<code>HANDLE</code>, 실패 시 <code>-1</code> = <code>INVALID_HANDLE_VALUE</code>)이 <code>EAX</code>에 반환되고, <code>ESP+14</code> 위치의 <code>WIN32_FIND_DATAA</code> 구조체에는 첫 번째로 검색된 파일/폴더의 속성(<code>dwFileAttributes</code>)과 이름(<code>cFileName</code>) 등이 채워진다.
</p>



<code>FindFirstFileA</code> 호출 직후 eax값을 확인해 정상적으로 핸들을 반환받았는지 확인한다. 성공이면 정수를 반환받고, 실패하면 -1을 반환받는다.

![분석 이미지 089]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/089.png' | relative_url }})



호출 이후에 0012FDB0에서<b>WIN32\_FIND\_DATA 구조체를 확인해</b> 파일검색 결과를 확인한다. 0012FDB0에는 <b>10 00 00 00 이라는 값이 들어있다.</b>

![분석 이미지 090]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/090.png' | relative_url }})



Windows 파일 속성 상수는 다음과 같다.

```c++
FILE_ATTRIBUTE_DIRECTORY = 00000010h
FILE_ATTRIBUTE_NORMAL    = 00000080h
FILE_ATTRIBUTE_HIDDEN    = 00000002h
FILE_ATTRIBUTE_SYSTEM    = 00000004h
FILE_ATTRIBUTE_ARCHIVE   = 00000020h
```



<p>
따라서  <b>10 00 00 00 을 </b>리틀 인디언으로 해석하면 0x00000010이고 이는 디렉토리라는 것을 의미한다. 따라서 다음 동작은 walk함수를 재귀 호출하여 깊이 탐색을 재수행할것이다. 
</p>



<code>cFileName</code><b> 필드의 시작 주소 0012FDDC에서 파일명을 확인한다.</b>

![분석 이미지 091]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/091.png' | relative_url }})



![분석 이미지 092]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/092.png' | relative_url }})

<h2>
Next step 
</h2>

<p>
findFirstA의 검색 결과가 디렉토리인것을 확인했으니 탐색 함수를 재귀 호출하여 다시 검색해야 한다. 
</p>

![분석 이미지 093]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/093.png' | relative_url }})



```c++
00401210 | 83FE FF | CMP ESI, -1 (루프 시작점) // 현재 검색 핸들(ESI)이 -1(INVALID_HANDLE_VALUE)인지 비교
```



- 이 구간에서는 핸들이 <code>ESI</code>와 <code>[ESP+10]</code>에 담겨 이후 <code>FindNextFileA</code>가 <code>FALSE</code>(더 이상 항목 없음)를 반환할 때 <code>ESI</code>를 <code>-1</code>로 세팅한 뒤 다시 <code>00401210</code>으로 돌아와 루프를 끝내는 구조로 이어진다.
- <b><code>00401213 | 0F84 13020000 | JE Lab01-01.0040142C</code></b>
  - <code>ESI == -1</code>이면 검색이 끝났거나 실패한 것이므로 <code>0040142C</code>(<code>FindClose</code> 및 함수 종료 쪽)로 점프합니다.

정상적으로 디렉토리명을 찾았으니 <b>00401219</b>에서 디렉토리의 속성값을 검사해서 디렉토리인지 파일인지 확인한다. <code>WIN32_FIND_DATAA.dwFileAttributes</code> 첫 1바이트와 비트마스크 <code>0x10</code>(<code>16</code>, <code>FILE_ATTRIBUTE_DIRECTORY</code>)을 비트 단위 <code>AND</code> 연산(<code>TEST</code>)한다.

![분석 이미지 094]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/094.png' | relative_url }})



```c++
[ESP+14] 값 (0x10) : 0001 0000    [file attribute]
& 상수        (0x10) : 0001 0000  [비교 상수]
--------------------------------
  연산 결과   (0x10) : 0001 0000  ──▶ 0이 아님! (0x10 ≠ 0) ZF = 0
```



- <code>JE 0040135C</code> → "<code>Z == 1</code>인가?" 확인 → <code>Z</code>가 <code>0</code>이므로 <b>점프하지 않는다</b>
- 그대로 바로 아래 <code>00401224</code>(디렉터리 처리 루틴)로 진입한다.



만약 결과가 <code>0</code>이면(즉, 디렉터리 비트가 꺼져 있으면) <code>ZF = 1</code>이 세팅되고 이는 파일이라는것을 의미한다. 이는<b> 0040121E</b> 주소에서 0040135C에서 파일 처리 분기로 이어진다.







![분석 이미지 095]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/095.png' | relative_url }})

```c++
00401224 | BE 40304000 | MOV ESI, Lab01-01.00403040
```

<p>
<ul>
<li>
디렉터리임이 확인된 상태에서, 비교용 문자열 상수 주소 <code>00403040</code>을 <code>ESI</code>에 넣는다. <code>"."</code> 또는 <code>".."</code> 같은 특수 디렉터리인지를 확인하기 위함이다. 
</li>
</ul>
</p>

![분석 이미지 096]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/096.png' | relative_url }})

```c++
00401229 | 8D4424 40 | LEA EAX, DWORD PTR SS:[ESP+40]
```

- <code>[ESP+40]</code>의 주소를 <code>EAX</code>에 계산해 넣는다.



```c++
typedef struct _WIN32_FIND_DATAA {
  DWORD    dwFileAttributes;     +0   <------------ ESP+14
  FILETIME ftCreationTime;       +4
  FILETIME ftLastAccessTime;     +12
  FILETIME ftLastWriteTime;      +20
  DWORD    nFileSizeHigh;        +28
  DWORD    nFileSizeLow;         +32
  DWORD    dwReserved0;          +36
  DWORD    dwReserved1;          +40
  CHAR     cFileName[MAX_PATH];  +44  <------------ ESP+40 (ESP+14 + 2C) LEA 
  CHAR     cAlternateFileName[14];
  DWORD    dwFileType; // Obsolete. Do not use.
  DWORD    dwCreatorType; // Obsolete. Do not use
  WORD     wFinderFlags; // Obsolete. Do not use
} WIN32_FIND_DATAA, *PWIN32_FIND_DATAA, *LPWIN32_FIND_DATAA;
```

<b>WIN32\_FIND\_DATAA구조체에서 첫 바이트는 파일 속성이고 이는 이미 메모리에 올라온 상태이며, ESP+14로 시작위치를 잡을 수 있다. 그리고 cFileName은 오프셋 +44 만큼 떨어진곳에 위치한다. 따라서 ESP+14 + 2C(44) = ESP+40 이고, 이는 cFileName속성을 가리킨다.</b>

<b>LEA EAX, DWORD PTR SS:\[ESP+40\] 는 이동작을 수행하는 것이고, 73c9a26c022805746b3595d8</b> 라는 디렉토리를 찾은것이다.

![분석 이미지 097]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/097.png' | relative_url }})



C: 하위에 해당 디렉토리가 있는지 확인한다.

![분석 이미지 098]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/098.png' | relative_url }})





![분석 이미지 099]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/099.png' | relative_url }})





<code>EAX</code>가 가리키는 주소(<code>fd.cFileName</code> 현재 문자 위치)에서 <b>1바이트(7)를</b> 읽어 <code>DL</code> 레지스터에 넣는다.

```c++
0040122D  0040MOV DL, BYTE PTR DS:[EAX]             EAX: 73c9a26c022805746b3595d
```



![분석 이미지 100]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/100.png' | relative_url }})



```c++
0040122F MOV BL, BYTE PTR DS:[ESI] (0040122F)
```

<p>
- <code>0x00403040</code>에 있는 <code>"."</code>의 첫 글자 <code>'.'</code>(ASCII <code>0x2E</code>)를 <code>BL</code>에 읽는다.
</p>

![분석 이미지 101]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/101.png' | relative_url }})

```c++
00401231 MOV CL, DL (00401231) //
```

- CL에 0x37('7')을 복사
- <code>MOV CL, DL</code>을 실행하는 이유는 <b>두 문자가 같을 때(</b><b><code>CMP DL, BL</code></b><b> 통과 시) 그 문자가 문자열의 끝인 널 문자(</b><b><code>0x00</code></b><b> / </b><b><code>'\0'</code></b><b>)인지 판별하기 위해 현재 바이트 값을 </b><b><code>CL</code></b><b>에 남겨두는 것</b>

![분석 이미지 102]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/102.png' | relative_url }})

<p>



</p>

![분석 이미지 103]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/103.png' | relative_url }})

```c++
00401233   CMP DL, BL
```

- <code>0x37 - 0x2E = 0x09</code> (0이 아님) → <code>ZF = 0</code>이 된다.

![분석 이미지 104]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/104.png' | relative_url }})

![분석 이미지 105]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/105.png' | relative_url }})

```c++
JNZ SHORT Lab01-01.00401255 (00401235)
```

- <code>DL != BL</code>이면 두 문자가 다르므로<code>ZF == 0</code> 이되고,<b><code>00401255</code></b><b>로 점프한다</b>. (현재 폴더 <code>"."</code>와 다른 이름의 폴더이므로, 이어서 <code>".."</code> 비교나 하위 경로 구성·재귀 호출 쪽으로 넘어가는 분기이다)
- 반대로 <code>DL == BL</code>이면 점프하지 않고 아래로 내려가 다음 문자 검사 및 문자열 종료(<code>'\0'</code>) 여부를 확인한다.



<p>
 <code>00401255</code> \~ <code>0040125A</code>는 컴파일러(특히 MSVC 계열)가 <b>비교 결과(</b><b><code>CF</code></b><b> 플래그)를 </b><b><code>EAX</code></b><b>의 </b><b><code>-1</code></b><b>, </b><b><code>0</code></b><b>, </b><b><code>+1</code></b><b> (즉 </b><b><code>strcmp</code></b><b> 스타일의 3값 반환 형태 또는 불리언/부호 플래그)로 변환하기 위해 자주 쓰는 전형적인 캐리 플래그(</b><b><code>CF</code></b><b>) 트릭이다.</b>
</p>

![분석 이미지 106]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/106.png' | relative_url }})

<code>SBB dst, src</code>는 <b><code>dst = dst - (src + CF)</code></b>(Subtract with Borrow)를 수행한다. 직전 비교(<code>CMP</code> 등)에서 설정된 Carry Flag(<code>CF</code>)가 핵심이다.

![분석 이미지 107]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/107.png' | relative_url }})

```c++
00401255 | 1BC0 | SBB EAX, EAX
```

- <code>EAX - (EAX + CF) = -CF</code>가 된다.
- <code>CF == 0</code>이면 <code>EAX = 0</code>, <code>CF == 1</code>이면 <code>EAX = -1</code>(<code>0xFFFFFFFF</code>)이 된다. 현재는 EAX가 0이다.

```c++
00401257 | 83D8 FF | SBB EAX, -1
```

- <code>-1</code>(<code>0xFFFFFFFF</code>)을 빼는 연산이므로 실제로는 <code>EAX - (-1 + CF) = EAX + 1 - CF</code>가 된다.
- 직전 줄에서 <b><code>CF == 0</code></b><b>이었던 경우:</b> <code>0 + 1 - 0 = +1</code> (<code>EAX = 1</code>)
- 직전 줄에서 <b><code>CF == 1</code></b><b>이었던 경우:</b> <code>-1 + 1 - 1 = -1</code> (<code>EAX = -1</code>, <code>0xFFFFFFFF</code>)

![분석 이미지 108]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/108.png' | relative_url }})

```c++
0040125A | 85C0 | TEST EAX, EAX
0040125C  |. /0F84 FA000000 |JE Lab01-01.0040135C
```

<ul>
<li>
<code>EAX & EAX</code>를 수행해 <code>EAX</code>가 <code>0</code>인지 여부(<code>ZF</code>)를 판별한다.
</li>
<li>
<code>EAX != 0</code>이면 <code>ZF = 0</code>이 되어 바로 뒤의 JE에서 점프하지 않고 다음 명령어가 실행된다. 
</li>
</ul>



<code>0040125C</code>의 <code>JE</code>를 건너뛰고 내려온 뒤, 이제 <b>상위 디렉터리 </b><b><code>".."</code></b><b>와 </b><b><code>fd.cFileName</code></b><b>을 비교하기 위한 레지스터 세팅 단계</b>로 들어왔다.<br /><br />

![분석 이미지 109]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/109.png' | relative_url }})



```c++
00401262 | BE 3C304000 | MOV ESI, Lab01-01.0040303C
```

- <code>.rdata</code>/<code>.data</code> 섹션에 있는 ASCII 문자열 <code>".."</code>(<code>2E 2E 00</code>)의 시작 주소 <code>0x0040303C</code>를 <code>ESI</code>에 적재한다.

![분석 이미지 110]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/110.png' | relative_url }})



```c++
00401267 | 8D4424 40 | LEA EAX, DWORD PTR SS:[ESP+40]
```

- 스택 프레임의 <code>WIN32_FIND_DATAA.cFileName</code> 시작 주소(<code>[ESP+40]</code>)를 다시 <code>EAX</code>에 계산해 넣는다.
- 이전 <code>"."</code> 비교 루프(<code>0040122D</code>\~)와 <code>00401255</code>\~<code>0040125A</code>의 <code>SBB</code>/<code>TEST</code> 구간을 거치면서 <code>EAX</code> 값이 바뀌었거나(또는 루프 진행으로 포인터가 이동했거나) 부호/비교 결과로 쓰였기 때문에, <b>다시 </b><b><code>cFileName</code></b><b> 첫 글자부터 비교하려고 시작 주소를 재장전</b>하는것 같다,

![분석 이미지 111]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/111.png' | relative_url }})



한 번의 반복(<code>0040126B</code> → <code>0040128D</code>)에서 <code>[EAX]</code>와 <code>[ESI]</code>의 <b>짝수 오프셋(</b><b><code>+0</code></b><b>)</b>, 이어서 <b><code>+1</code></b><b> 오프셋</b>을 차례로 비교한 뒤, 둘 다 같고 문자열 끝(<code>0x00</code>)이 아니면 포인터를 <code>2</code>씩 더해(<code>ADD EAX, 2</code> / <code>ADD ESI, 2</code>) 다음 쌍으로 넘어간다.

![분석 이미지 112]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/112.png' | relative_url }})



![분석 이미지 113]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/113.png' | relative_url }})

### 4.4.1. 첫 번째 문자(<code>+0</code>) 비교 및 널 문자 검사 (<code>0040126B</code> \~ <code>00401277</code>)

- <code>0040126B</code>: <code>MOV DL, BYTE PTR DS:[EAX]</code> — <code>cFileName</code> 현재 바이트 로드
- <code>0040126D</code>: <code>MOV BL, BYTE PTR DS:[ESI]</code> — <code>".."</code>(<code>0x0040303C</code>) 현재 바이트 로드

![분석 이미지 114]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/114.png' | relative_url }})

![분석 이미지 115]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/115.png' | relative_url }})

![분석 이미지 116]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/116.png' | relative_url }})

- <code>0040126F</code>: <code>MOV CL, DL</code> — <code>DL</code> 값을 <code>CL</code>에 백업



```c++
00401271: CMP DL, BL — 두 문자 비교
```

![분석 이미지 117]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/117.png' | relative_url }})



```c++
00401273: JNZ SHORT Lab01-01.00401293
```

<ul>
<li>
 다르면 불일치 처리 지점 <code>00401293</code>으로 점프. 현재는 다르니까 점프.
</li>
</ul>

![분석 이미지 118]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/118.png' | relative_url }})



![분석 이미지 119]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/119.png' | relative_url }})



<code>0401293</code>부터 <code>0040131D</code>까지 이어지는 코드는 <b>불일치 판정 후 </b><b><code>0x0040135C</code></b><b>로 건너뛰지 않고, 현재 탐색 경로(</b><b><code>EBP</code></b><b>, 예: </b><b><code>"C:\*"</code></b><b>)와 발견된 하위 항목 이름(</b><b><code>[ESP+40]</code></b><b>, 예: </b><b><code>"73c9a26c022805746b3595d8"</code></b><b>)을 합쳐 새 경로 문자열(예: </b><b><code>"C:\73c9a26c022805746b3595d8..."</code></b><b>)을 조립하는 구간이다</b>.

1\. 비교 결과 정리 및 조건 분기 (<code>00401293</code> \~ <code>0040129A</code>)

```c++
00401293 |SBB EAX,EAX    //AX - (EAX + CF) = -CF (CF=1이면 -1, CF=0이면 0)
00401295 |SBB EAX,-1     //- (-1 + CF) = EAX + 1 - CF (비교 부호/결과 정규화)
00401298 |TEST EAX,EAX   // EAX가 0인지 검사 (AND 결과 0이면 ZF=1)
0040129A |JE Lab01-01.0040135C //EAX == 0 (ZF=1)이면 경로 조립을 건너뛰고 0x0040135C로 점프

```



2\. 문자열 길이 계산 및 힙 버퍼 할당 (<code>004012A0</code> \~ <code>004012C5</code> )

```c++
004012A0  LEA EDI, DWORD PTR SS:[ESP+40] ; EDI = [ESP+40] (fd.cFileName 문자열 시작 주소)
004012A4  OR ECX, FFFFFFFF               ;ECX = -1 (문자열 길이 카운터 초기화)
004012A7  XOR EAX, EAX                   ; EAX = 0 (SCASB로 찾을 널 종료 문자 '\0' 값)
004012A9  REPNE SCAS BYTE PTR ES:[EDI]   ; '\0'을 만날 때까지 EDI를 전진시키며 ECX 감소
004012AB  NOT ECX                        ; 비트 반전으로 스캔한 바이트 수 복원 (널 문자 포함 길이)
004012AD  DEC ECX                        ; ECX = cFileName 순수 문자열 길이 ('\0' 제외)
004012AE  MOV EDI, EBP                   ; EDI = EBP (현재 탐색 경로 문자열, 예: "C:\*")
004012B0  MOV EDX, ECX                   ; EDX = cFileName 길이 임시 백업
004012B2  OR ECX, FFFFFFFF               ; ECX = -1 (EBP 문자열 길이 계산용 초기화)
004012B5  REPNE SCAS BYTE PTR ES:[EDI]   ; EBP 문자열의 '\0' 위치까지 스캔
004012B7  NOT ECX                        ; 스캔 횟수 반전
004012B9  DEC ECX                             ECX = EBP 문자열 순수 길이 ('\0' 제외)
004012BA  LEA EAX, DWORD PTR DS:[ECX+EDX*2+6]; EAX = ECX + EDX*2 + 6 (합칠 경로/패턴용 할당 크기 계산)
004012BE  PUSH EAX                           ; malloc 인자: 할당할 바이트 크기(size) 푸시
004012BF  CALL DWORD PTR DS:[<&MSVCRT.malloc>] ; malloc(size) 호출 -> EAX에 힙 버퍼 주소 반환
004012C5  MOV EDX, EAX                    ; EDX = 할당받은 힙 버퍼 포인터 (예: 0x00383C70)
```



3\. 기본 경로(EBP) 복사 및 끝의 '\*' 제거

```c++
004012C7  OR ECX, FFFFFFFF             ; ECX = -1 (EBP 문자열 길이 재측정 준비)
004012CA  MOV EDI, EBP                 ; EDI = EBP (원본 경로 시작 주소)
004012CC  XOR EAX, EAX                 ; EAX = 0 (검색 기준 '\0')
004012CE  REPNE SCAS BYTE PTR ES:[EDI] ; EBP 끝('\0') 탐색
004012D0  NOT ECX                      ; '\0' 포함 전체 바이트 수 계산
004012D2  SUB EDI, ECX                 ; EDI = EBP 시작 주소로 원위치
004012D4  MOV EAX, ECX                 ; EAX = 복사할 전체 바이트 수 백업
004012D6  MOV ESI, EDI                 ; ESI = 복사 원본 시작 주소 (EBP)
004012D8  SHR ECX, 2                   ; ECX = ECX / 4 (DWORD 단위 복사 횟수)
004012DB  MOV EDI, EDX                 ; EDI = 복사 목적지 (할당된 힙 버퍼)
004012DD  REP MOVS DWORD PTR ES:[EDI], DWORD PTR DS:[ESI] ; 4바이트(DWORD) 단위로 경로 문자열 복사
004012DF  MOV ECX, EAX                 ; ECX = 원래 복사 바이트 수 복원
004012E1  XOR EAX, EAX                 ; EAX = 0 (이후 널 문자 '\0' 기록용으로 AL=0 유지)
004012E3  AND ECX, 3                   ; ECX = ECX & 3 (4바이트 단위 복사 후 남은 0~3바이트)
004012E6  REP MOVS BYTE PTR ES:[EDI], BYTE PTR DS:[ESI]   ; 남은 바이트를 1바이트(BYTE) 단위로 복사
004012E8  OR ECX, FFFFFFFF             ; ECX = -1 (EBP 길이 다시 계산)
004012EB  MOV EDI, EBP                 ; EDI = EBP 시작 주소
004012ED  REPNE SCAS BYTE PTR ES:[EDI]  ; EBP 끝('\0') 탐색
004012EF  NOT ECX                       ; 길이 복원
004012F1  DEC ECX                       ; ECX = EBP 길이
004012F2  LEA EDI, DWORD PTR SS:[ESP+44] ; EDI = [ESP+44] (이어 붙일 대상 문자열 주소)
004012F6  MOV BYTE PTR DS:[ECX+EDX-1], AL ; 힙 버퍼(EDX) 끝부분의 '*' 문자를 '\0'(AL=0)으로 덮어씀 (예: "C:\*" -> "C:\")
```



4\. 하위 이름(\[ESP+44\]) 이어 붙이기 및 "\\\*" 접미사 준비

```c++
004012FA  OR ECX, FFFFFFFF            ; ECX = -1 ([ESP+44] 문자열 길이 계산 준비)
004012FD  REPNE SCAS BYTE PTR ES:[EDI]; [ESP+44] 끝('\0') 탐색
004012FF  NOT ECX                     ; '\0' 포함 길이 계산
00401301  SUB EDI, ECX                ; EDI = [ESP+44] 시작 주소로 복귀
00401303  MOV ESI, EDI                ; ESI = 복사 원본 ([ESP+44] 문자열)
00401305  MOV EBX, ECX                ; EBX = 복사할 바이트 수 저장
00401307  MOV EDI, EDX                ; EDI = 대상 힙 버퍼 시작 주소 (예: "C:\...")
00401309  OR ECX, FFFFFFFF            ; ECX = -1 (힙 버퍼 내 기존 문자열 끝 탐색용)
0040130C  REPNE SCAS BYTE PTR ES:[EDI] ; 힙 버퍼의 '\0' 위치까지 이동 (EDI가 '\0' 다음을 가리킴)
0040130E  MOV ECX, EBX                 ; ECX = [ESP+44] 복사 바이트 수 복원
00401310  DEC EDI                      ; EDI = 힙 버퍼의 기존 '\0' 위치로 한 칸 뒤로 이동(덮어쓰기 위치)
00401311  SHR ECX, 2                   ; ECX = ECX / 4 (DWORD 단위 복사 횟수)
00401314  REP MOVS DWORD PTR ES:[EDI], DWORD PTR DS:[ESI] ; [ESP+44] 문자열을 힙 버퍼 끝에 DWORD 단위로 이어 붙임
00401316  MOV ECX, EBX                            ; ECX = 복사 바이트 수 복원
00401318  AND ECX, 3                              ; ECX = 남은 바이트 수 (0~3)
0040131B  REP MOVS BYTE PTR ES:[EDI], BYTE PTR DS:[ESI]   ; 남은 바이트를 1바이트씩 이어 붙임 (예: "C:\73c9a26c...")
0040131D  MOV EDI, Lab01-01.00403038  ; EDI = 0x00403038 ("\*") — 다음 검색 패턴용 접미사 주소 로드
```

<b><span color="red">0040131D</span></b>  MOV EDI, Lab01-01.00403038  ; EDI = 0x00403038 ("\\\*") — 다음 검색 패턴용 접미사 주소 로드

<columns>
<column ratio="50">
![분석 이미지 120]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/120.png' | relative_url }})
</column>
<column ratio="50">
![분석 이미지 121]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/121.png' | relative_url }})
</column>
</columns>



5. <b><code>"\*"</code></b><b> 문자열 부착 (</b><b><code>0040131D</code></b><b> \~ </b><b><code>00401343</code></b><b>)</b>

```c++

0040131D  MOV EDI, Lab01-01.00403038              ; EDI = 0x00403038 ("\*") 접미사 문자열 시작 주소
00401322  OR ECX, FFFFFFFF                        ; ECX = -1 (길이 카운터 초기화)
00401325  REPNE SCAS BYTE PTR ES:[EDI]            ; "\*"의 널 문자('\0') 위치까지 스캔
00401327  NOT ECX                                 ; 스캔 횟수 반전 ('\0' 포함 길이 = 3)
00401329  SUB EDI, ECX                            ; EDI = "\*" 시작 주소(0x00403038)로 원위치
0040132B  MOV ESI, EDI                            ; ESI = 복사 원본 주소 ("\*")
0040132D  MOV EBX, ECX                            ; EBX = 복사할 바이트 수 저장
0040132F  MOV EDI, EDX                            ; EDI = 대상 힙 버퍼 시작 주소 (예: "C:\73c9a26c...")
00401331  OR ECX, FFFFFFFF                        ; ECX = -1 (대상 버퍼 끝 탐색용 초기화)
00401334  REPNE SCAS BYTE PTR ES:[EDI]            ; 대상 버퍼의 기존 '\0' 위치 탐색
00401336  MOV ECX, EBX                            ; ECX = "\*" 복사 바이트 수 복원
00401338  DEC EDI                                 ; EDI = 기존 '\0' 위치로 한 칸 이동 (이 위치부터 덮어씀)
00401339  SHR ECX, 2                              ; ECX = ECX / 4 (DWORD 단위 복사 횟수, 3바이트면 0)
0040133C  REP MOVS DWORD PTR ES:[EDI], DWORD PTR DS:[ESI] ; 4바이트 단위 복사
0040133E  MOV ECX, EBX                            ; ECX = 복사 바이트 수 복원
00401340  AND ECX, 3                              ; ECX = 남은 바이트 수 (3 & 3 = 3)
00401343  REP MOVS BYTE PTR ES:[EDI], BYTE PTR DS:[ESI]   ; 남은 바이트("\*�") 복사 -> "C:\...\*" 완성


```

<p>
- <code>0x00403038</code>에 있는 <code>"\*"</code>(<code>5C 2A 00</code>, 3바이트)의 길이를 구한 뒤, <code>EDX</code> 버퍼(<code>"C:\..."</code>)의 기존 널 문자(<code>'\0'</code>) 위치(<code>DEC EDI</code>)부터 덮어쓰며 복사한다
- 결과적으로 <code>EDX</code>가 가리키는 힙 버퍼에는 <b><code>"C:\73c9a26c022805746b3595d8\*"</code></b> 형태의 다음 단계 탐색용 와일드카드 경로가 완성된다.
</p>

![분석 이미지 122]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/122.png' | relative_url }})

![분석 이미지 123]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/123.png' | relative_url }})







<p>
<b>재귀 인자 푸시 및 </b><b><code>walk</code></b><b> 호출 (</b><b><code>00401345</code></b><b> \~ </b><b><code>0040134F</code></b><b>)</b>

- <code>[ESP+160]</code>에서 현재 재귀 깊이(또는 카운터) 값을 읽어 <code>ECX</code>에 넣은 뒤 <code>INC ECX</code>로 1 증가시킨다
- <code>PUSH ECX</code>와 <code>PUSH EDX</code> 순서로 두 번째/첫 번째 인자(또는 경로 포인터와 깊이 인자)를 스택에 쌓고, <code>CALL 0x004011E0</code>으로 하위 경로를 재귀 탐색합니다.
</p>

```c++
00401345  MOV ECX, DWORD PTR SS:[ESP+160]         ; ECX = 스택([ESP+160])에 저장된 현재 깊이/카운터 값
0040134C  INC ECX                                 ; ECX = ECX + 1 (다음 재귀 단계 값 증가)
0040134D  PUSH ECX                                ; 증가된 카운터/깊이 인자를 스택에 푸시
0040134E  PUSH EDX                                ; 완성된 검색 경로 문자열("C:\...\*") 포인터를 스택에 푸시
0040134F  CALL Lab01-01.004011E0                  ; walk(0x004011E0) 재귀 호출
```



<p>
여기까지가 한 스텝이다. 다음 재귀 호출부터 같은 패턴이다. 즉, <code>walk</code>(<code>0x004011E0</code> ) 가 하위 폴더를 만날때마다 <code>0x004012A0</code>\~<code>0x0040134</code> 에서 “상위경로\\폴더명\\\*”을 만들어 깊이를 늘린채(INC ECX) 자기 자신을 다시 호출한다. 깊이가 깊어져도 대상경로 문자열(EBP)만 바뀌고 FindFirstA → 속성(0x10) 확인 → “.” / “..” 필터링 → 재귀 호출 구조는 동일하게 반복된다. 
</p>



하지만 .exe 파일을 만났을때의 동작은 조금 다르다.(<code>0x0040135C</code> \~ <code>0x0040140C</code>)

<code>00401219</code>에서 <code>TEST BYTE PTR SS:[ESP+14], 10</code>으로 폴더 속성(<code>FILE_ATTRIBUTE_DIRECTORY = 0x10</code>)이 아니라고 판정되면(<code>JE 0x0040135C</code>), <code>.exe</code> 같은 일반 파일 처리 분기(<code>0x0040135C</code>)로 넘어온다.



테스트를 위해 현재 경로 C:\\73c9a26c022805746b3595d8 아래의 amd64 폴더 아래에 MsgBox.exe 파일을 만들고 동적분석을 진행한다.

![분석 이미지 124]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/124.png' | relative_url }})



1. <b>전체 경로 문자열 조합 (</b><b><code>0x0040135C</code></b><b> \~ </b><b><code>0x004013F4</code></b><b>)</b>
   - <code>EBP</code>에 있던 기존 경로(예: <code>"C:\...\*"</code>)의 끝 <code>'*'</code>를 널 문자(<code>'\0'</code>)로 지워 <code>"C:\...\"</code> 형태로 만듭니다.
   - <code>malloc</code>으로 버퍼(<code>EBP</code> 레지스터에 저장)를 할당한 뒤, 그 뒤에 <code>[ESP+4C]</code> / <code>[ESP+40]</code> 쪽의 파일명(예: <b><code>MsgBo</code></b><code>.exe</code>)을 이어 붙여 <b><code>"C:\...\MsgBox.exe"</code></b> 전체 경로 문자열을 완성한다





2. <b>문자열 비교 및 </b><b><code>0x004010A0</code></b><b> 호출 (</b><b><code>0x004013A1</code></b><b> \~ </b><b><code>0x00401409</code></b><b>)</b>
   - <code>0x00403030</code>의 <code>".exe"</code> 문자열과 <code>_stricmp</code>로 비교(대소문자 구분 없는 비교)를 수행합니다.
   - 일치하면(<code>TEST EAX, EAX</code> → <code>JE 0x00401403</code>) 완성된 경로(<code>EBP</code>)를 인자로 <code>CALL 0x004010A0</code>를 호출한다.



3. 드디어 <code>.exe</code> 파일(<code>MsgBox.exe</code>)이 매칭되어 <code>0x004010A0</code> 내부의 파일 매핑 구간(<code>004010BB</code>)까지 진입한 상태이다. 스택 창에 <code>CreateFileA</code> 인자들이 정확히 잡혀 있으며, 대상 파일 경로가 <code>C:\73c9a26c022805746b3595d8\amd64\MsgBox.exe</code>로 조합된 것이 확인된다.<br />

![분석 이미지 125]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/125.png' | relative_url }})



## 4.5. 메모리 매핑 및 PE 수정 흐름 (<code>004010BB</code> \~ <code>004010F4</code>)

1. <b><code>004010D0 | CALL CreateFileMappingA</code></b>: 열린 파일 핸들을 기반으로 읽기/쓰기 가능(<code>PAGE_READWRITE</code>, <code>4</code>)한 파일 매핑 객체를 만든다
2. <b><code>004010E6 | CALL MapViewOfFile</code></b>: 매핑 객체를 현재 프로세스 가상 주소 공간(<code>FILE_MAP_READ | FILE_MAP_WRITE</code> 계열 <code>0F001F</code>)에 올려 시작 주소(3D0000)를 <code>EAX</code>에 받고, <code>004010EC</code>에서 <code>ESI</code>로 옮긴 뒤 <code>004010EE</code> (<code>TEST ESI, ESI</code>)로 성공 여부를 검사한다.

![분석 이미지 126]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/126.png' | relative_url }})





3. <b><code>0x004010A0</code></b><b> 내부에서 하는 일 (대상 </b><b><code>.exe</code></b><b> 파일 패치/변조)</b>
   - <code>CreateFileA(GENERIC_ALL)</code> → <code>CreateFileMappingA(PAGE_READWRITE)</code> → <code>MapViewOfFile</code>로 <b>대상 </b><b><code>.exe</code></b><b> 파일을 메모리에 매핑한다.</b>
   - <code>PE</code> 헤더(<code>"PE\0\0"</code>, <code>0x4550</code>)를 검증한 뒤, <code>0x00401040</code>(RVA → 파일 오프셋 변환 헬퍼)을 이용해 임포트/구조체 항목을 순회한다

   ![분석 이미지 127]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/127.png' | relative_url }})

   

   

   <p>
   RVA 변환 헬퍼(<code>0x00401040</code>) 내부에서 <code>0x00401000</code> 호출을 마치고 돌아온 직후(<code>EIP = 00401050</code>)의 상태이다. 방금 호출한 <code>0x00401000</code>이 Import Directory RVA(<code>0x0000224C</code>)가 속한 PE 섹션 헤더(<code>".rdata"</code>)를 찾아냈다.
   </p>

   <p>
   즉, <b>RVA가 </b><b><code>.rdata</code></b><b> 섹션 내에서 떨어진 상대 거리(</b><b><code>RVA - VirtualAddress</code></b><b>)를 구한 뒤, 파일 내 원시 위치(</b><b><code>PointerToRawData</code></b><b>)와 매핑 베이스(</b><b><code>ESI</code></b><b>)를 더해 실제 매핑된 버퍼 주소</b>를 만들어낸다.  <br /><br /><br /><br />
   </p>

   ![분석 이미지 128]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/128.png' | relative_url }})

   

   - <b><code>"kernel32.dll"</code></b> 문자열을 찾으면, 이를 <b><code>0x00403010</code></b><b>의 </b><b><code>"kerne132.dll"</code></b>(숫자 <code>1</code>로 바뀐 문자열)로 <b>메모리 상에서 직접 덮어써서 변조한다.</b>

   ![분석 이미지 129]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/129.png' | relative_url }})

   - 이후 <code>UnmapViewOfFile</code>과 <code>CloseHandle</code>로 핸들을 정리하고 복귀한다.

![분석 이미지 130]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/130.png' | relative_url }})



## 4.6. PEview를 이용한 Import Table 변조 확인

PeViewer로 SECTION.rdat의 Import Directory Table을 전과 비교해본다.

kernel32.dll이 kerne132.dll로 변조된 것을 확인할 수 있다.

![분석 이미지 131]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/131.png' | relative_url }})

---

![분석 이미지 132]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/132.png' | relative_url }})

# 5. 확인된 행위 흐름 및 분석 결과

앞선 정적·동적 분석에서 확인한 동작을 시간 순서에 따라 정리한다. 아래 흐름은 문서에 기록된 API 호출, 디버거 관찰값 및 파일 시스템 확인 결과를 기준으로 한다.

## 5.1. 관찰된 실행 흐름

1. <b>시스템 DLL 파일 매핑</b>
   - <code>CreateFileA</code>로 <code>C:\\Windows\\System32\\kernel32.dll</code> 파일을 연다.
   - <code>CreateFileMappingA</code>와 <code>MapViewOfFile</code>을 이용해 파일 내용을 현재 프로세스의 주소 공간에 매핑한다.
   - PE 헤더와 Export Directory를 읽어 함수 테이블 및 관련 문자열을 처리한다.
2. <b>DLL 파일 복사</b>
   - <code>Lab01-01.dll</code>을 대상으로 파일 핸들과 매핑 객체를 생성한다.
   - <code>CopyFileA</code> 호출을 통해 <code>C:\\Windows\\System32\\kerne132.dll</code> 경로로 복사하는 동작이 관찰되었다.
   - 복사 결과는 파일 존재 여부와 해시 비교를 통해 확인한다.
3. <b>디렉터리 재귀 탐색</b>
   - <code>FindFirstFileA</code>와 <code>FindNextFileA</code>를 이용해 디렉터리 항목을 열거한다.
   - <code>FILE_ATTRIBUTE_DIRECTORY</code> 비트로 디렉터리와 일반 파일을 구분하고, <code>.</code> 및 <code>..</code> 항목을 제외한다.
   - 하위 디렉터리를 대상으로 <code>walk</code> 함수(<code>0x004011E0</code>)를 재귀 호출한다. 분석 기록상 재귀 깊이 제한은 7이다.
4. <b>실행 파일의 Import Table 검사 및 변경</b>
   - 일반 파일 중 확장자가 <code>.exe</code>인 대상을 선별한다.
   - <code>CreateFileA</code>, <code>CreateFileMappingA</code>, <code>MapViewOfFile</code>을 통해 대상 실행 파일을 메모리에 매핑한다.
   - PE 구조와 Import Directory를 확인하고, Import 항목에서 <code>kernel32.dll</code> 문자열을 찾아 <code>kerne132.dll</code>로 변경하는 동작이 기록되어 있다.

## 5.2. 핵심 관찰 증거

| 구분 | 관찰된 내용 | 근거 |
| --- | --- | --- |
| 파일 접근 | 시스템 DLL 및 실습 DLL 파일 열기 | <code>CreateFileA</code> 호출과 반환 핸들 |
| 파일 매핑 | 파일 매핑 객체 생성 및 뷰 매핑 | <code>CreateFileMappingA</code>, <code>MapViewOfFile</code> |
| DLL 복사 | <code>Lab01-01.dll</code>을 <code>kerne132.dll</code> 경로로 복사 | <code>CopyFileA</code> 인자 및 파일·해시 확인 |
| 디렉터리 탐색 | 하위 디렉터리 재귀 열거 | <code>FindFirstFileA</code>, 속성 검사, 재귀 호출 |
| PE 변경 | Import 항목의 DLL 이름 문자열 변경 | 매핑 메모리 및 PEview 비교 결과 |

---

# 6. 분석 결과 요약 및 IOC

## 6.1. lab01-01.exe 분석 결과

<table header-row="true">
<colgroup>
<col />
<col width="524" />
</colgroup>
<tr>
<td>
분석 항목
</td>
<td>
분석 결과
</td>
</tr>
<tr>
<td>
분석 대상
</td>
<td>
lab01-01.exe
</td>
</tr>
<tr>
<td>
파일 형식
</td>
<td>
PE32 (Machine = 0x014C)
</td>
</tr>
<tr>
<td>
아키텍처
</td>
<td>
\[x86 / x64\]
</td>
</tr>
<tr>
<td>
ImageBase
</td>
<td>
0x00400000
</td>
</tr>
<tr>
<td>
Entry Point
</td>
<td>
00400110
</td>
</tr>
<tr>
<td>
악의적인 의도로 사용된 함수
</td>
<td>
RVA 변환/섹션 탐색(<code>0x00401000</code>, <code>0x00401040</code>, <code>0x00401070</code>), PE 매핑 및 임포트 패치(<code>0x004010A0</code>), 재귀 탐색 <code>walk</code>(<code>0x004011E0</code>), 후속/DLL 루틴(<code>0x00401440</code>)
</td>
</tr>
<tr>
<td>
주요 DLL
</td>
<td>
<code>KERNEL32.dll</code>, <code>MSVCRT.dll</code> (문자열 내 참조: <code>Lab01-01.dll</code>, <code>C:\Windows\System32\Kernel32.dll</code>, <code>kerne132.dll</code>)
</td>
</tr>
<tr>
<td>
주요 API
</td>
<td>
<code>CreateFileA</code>, <code>CreateFileMappingA</code>, <code>MapViewOfFile</code>, <code>UnmapViewOfFile</code>, <code>CloseHandle</code>, <code>IsBadReadPtr</code>, <code>FindFirstFileA</code>, <code>FindNextFileA</code>, <code>FindClose</code>, <code>CopyFileA</code>, <code>malloc</code>, <code>_stricmp</code>, <code>exit</code>
</td>
</tr>
</table>



## 6.3. 침해지표(IOC)

| 분류 | IOC |
| --- | --- |
| 파일명 | Lab01-01.exe |
| SHA-256 | eeafc6a2eb02df201fcaa63fde07dfab550f0b74054278240a376791009fdd75 |
| 파일 경로 | <span color="default"><code>C:\73c9a26c022805746b3595d8\amd64\MsgBox.exe, C:\*, C:\Windows\System32\Kernel32.dll, C:\windows\system32\kerne132.dll</code></span> |
| 메모리·스레드 관련 지표 | <span color="default"><code>CreateFileA(GENERIC_ALL) → CreateFileMappingA(PAGE_READWRITE) → MapViewOfFile(0x0F001F)</code></span> → 매핑 베이스 <code>0x003D0000</code>에서 Import Directory 내 <code>"kernel32.dll"</code>을 <code>"kerne132.dll"</code>로 덮어씀 (원격 스레드·원격 메모리 주입 API 미확인) |
| 기타 식별 문자열 | <span color="default"><code>WARNING_THIS_WILL_DESTROY_YOUR_MACHINE, kerne132.dll, kernel32.dll, Lab01-01.dll, \*</code></span> |

현재 확인된 <code>Lab01-01.exe</code>는 대상 실행 파일의 의존성 변조 준비 단계까지 드러내므로, 변조된 참조가 실제로 의도하는 페이로드나 후속 행위를 검증하려면 <code>Lab01-01.dll</code>에 대한 정적·동적 분석이 반드시 후속되어야 한다.  <br /><br />

---

# 7. DLL 상세 분석 — Lab01-01.dll

앞선 <code>Lab01-01.exe</code> 분석에서는 원본 <code>kernel32.dll</code>의 Export 정보를 이용해 <code>Lab01-01.dll</code>의 Export 구조를 구성하고, 해당 DLL을 <code>C:\\Windows\\System32\\kerne132.dll</code>로 복사하는 흐름을 확인했다. 이어서 실행 파일의 Import Table에서 <code>kernel32.dll</code> 참조를 <code>kerne132.dll</code>로 변경하는 동작을 분석했다.

따라서 다음 분석 대상은 단순히 복사된 DLL 파일이 아니라, 변경된 Import를 통해 로드될 때 실제로 수행하는 코드다. 이 절에서는 DLL 자체의 PE 구조와 Import·문자열을 먼저 확인하고, 이후 진입점과 내부 함수의 실행 흐름을 동적 분석으로 검증한다.

## 7.1. 기초 정적 분석 — PE 파일 식별

### 7.1.0 HashCalc — 파일 정보 및 무결성

| File | lab01-01.dll |
| --- | --- |
| File | downloader.exe |
| MD5 | 12f617ffc64bab20ee47c03e47de0102 |
| SHA1 | 12f617ffc64bab20ee47c03e47de0102 |
| SHA256 | eeafc6a2eb02df201fcaa63fde07dfab550f0b74054278240a376791009fdd75 |
| SHA512 | eeafc6a2eb02df201fcaa63fde07dfab550f0b74054278240a376791009fdd75 |



### 7.1.1 Exeinfo PE — 파일 형식 및 패킹 여부

<code>Lab01-01.dll</code>을 Exeinfo PE에 로드해 PE 형식, 아키텍처, 컴파일러 단서 및 패킹 여부를 확인한다.

Exeinfo PE를 이용하여 Lab01-01.dll의 분석본의 실행 파일 형식, 개발 환경 및 패킹 여부를 확인한다. 분석 결과, 패킹이 되어 있지 않으며 <b>Microsoft Visual C++ 9.0 (Visual Studio 2008)</b> 계열의 개발 도구 단서가 있는 32비트 Windows Console 실행 파일임을 확인할 수 있다.



![분석 이미지 133]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/133.png' | relative_url }})

<table header-row="true">
<tr>
<td>
제작 도구
</td>
<td>
MSVC 9.x 계열
</td>
</tr>
<tr>
<td>
프로그램 언어
</td>
<td>
C/C++ 계열 
</td>
</tr>
<tr>
<td>
플랫폼
</td>
<td>
x86 Manifest
</td>
</tr>
<tr>
<td>
패킹 여부
</td>
<td>
패킹되어 있지 않음
</td>
</tr>
</table>



### 7.1.2. PEview — PE Signature

![분석 이미지 134]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/134.png' | relative_url }})

| 분석 항목 | 확인 결과 |
| --- | --- |
| Header | IMAGE\_NT\_HEADERS |
| pFile | 0x000000E8 |
| Signature | 0x00004550 |
| 실제 바이트 | 50 45 00 00 |
| ASCII | PE\\0\\0 |
| 식별 상수 | IMAGE\_NT\_SIGNATURE |
| 크기 | 4 Bytes<br /> |

### 7.1.3. PEview — IMAGE\_FILE\_HEADER

PEview에서 다음 경로로 이동한다.

Lab01-01.dll → IMAGE\_NT\_HEADERS → IMAGE\_FILE\_HEADER

![분석 이미지 135]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/135.png' | relative_url }})



기존 샘플 분석 자료에서 확인되는 TimeDateStamp는 <code>2010-12-19 16:16:38 UTC</code>다. EXE의 기록값인 <code>2010-12-19 16:16:19 UTC</code>보다 약 19초 늦다. 두 파일이 같은 시기에 빌드되었을 가능성을 뒷받침하지만, 타임스탬프만으로 동일한 빌드 과정이나 파일의 출처를 확정할 수는 없다.

| pFile | 필드 | 값 | 설명 |
| --- | --- | --- | --- |
| <code>0xEC</code> | Machine | <code>0x014C</code> | Intel x86 아키텍처 |
| <code>0xEE</code> | Number of Sections | <code>0x0003</code> | 3개의 섹션으로 구성 |
| <code>0xF0</code> | Time Date Stamp | <code>0x4D0E2FD3</code> | 2010-12-19 16:16:19 UTC |
| <code>0xF4</code> | Pointer to Symbol Table | <code>0x00000000</code> | COFF 심볼 테이블 없음 |
| <code>0xF8</code> | Number of Symbols | <code>0x00000000</code> | COFF 심볼 개수 0 |
| <code>0xFC</code> | Size of Optional Header | <code>0x00E0</code> | 224 Bytes |
| <code>0xFE</code> | Characteristics | <code>0x010F</code> | 32비트 실행 이미지 |



### 7.1.4. PEview — 섹션 및 메모리 권한

DLL의 섹션은 코드, 읽기 전용 데이터, 초기화 데이터 및 재배치 정보를 구분하는 단서다. 다음 항목을 PEview에서 확인해 기록한다.

![분석 이미지 136]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/136.png' | relative_url }})



IMAGE\_SECTION\_HEADER.text



| 항목 | 파일 오프셋(pFile) | 원본 데이터(Data) | 의미 |
| --- | --- | --- | --- |
| Name | 0x000001D8 | 2E 74 65 78 74 00 00 00 | .text (실행 코드 섹션) |
| Virtual Size | 0x000001E0 | 0000039E | 메모리 상 코드 섹션 크기(926바이트) |
| RVA | 0x000001E4 | 00001000 | 이미지 베이스 기준 코드 시작 상대 주소 |
| Size of Raw Data | 0x000001E8 | 00001000 | 파일 내 정렬된 섹션 크기(4,096바이트) |
| Pointer to Raw Data | 0x000001EC | 00001000 | 파일 내 실제 코드 시작 오프셋 |
| Pointer to Relocations | 0x000001F0 | 00000000 | 재배치 포인터(PE 실행 파일/DLL은 보통 0) |
| Pointer to Line Numbers | 0x000001F4 | 00000000 | 라인 번호 포인터(미사용) |
| Number of Relocations | 0x000001F8 | 0000 | 재배치 항목 수 |
| Number of Line Numbers | 0x000001FA | 0000 | 라인 번호 항목 수 |
| Characteristics | 0x000001FC | 60000020 | 코드(CNT\_CODE) + 실행 가능(MEM\_EXECUTE) + 읽기 가능(MEM\_READ) |



IMAGE\_SECTION\_HEADER.rdata

![분석 이미지 137]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/137.png' | relative_url }})



<p>
현재 EXE 분석 과정에서는 DLL의 Export 구조를 재구성하는 동작이 확인되었으므로, <b>원본 DLL과 EXE 처리 이후의 DLL을 구분</b>하여 Export Directory의 RVA·Size 및 테이블 내용을 비교해야 한다. 
</p>

| 항목 | 파일 오프셋(pFile) | 원본 데이터(Data) | 값 / 의미 |
| --- | --- | --- | --- |
| Name | 0x00000200 | 2E 72 64 61 74 61 00 00 | .rdata (읽기 전용 데이터·임포트/익스포트 테이블 섹션) |
| Virtual Size | 0x00000208 | 00023FC6 | 메모리 상 섹션 크기(약 147KB) |
| RVA | 0x0000020C | 00020000 | 이미지 베이스 기준 섹션 시작 상대 주소 |
| Size of Raw Data | 0x00000210 | 00024000 | 파일 내 정렬된 섹션 크기 |
| Pointer to Raw Data | 0x00000214 | 00002000 | 파일 내 실제 데이터 시작 오프셋 |
| Pointer to Relocations | 0x00000218 | 00000000 | 재배치 포인터(미사용) |
| Pointer to Line Numbers | 0x0000021C | 00000000 | 라인 번호 포인터(미사용) |
| Number of Relocations | 0x00000220 | 0000 | 재배치 항목 수 |
| Number of Line Numbers | 0x00000222 | 0000 | 라인 번호 항목 수 |
| Characteristics | 0x00000224 | 40000040 | IMAGE\_SCN\_CNT\_INITIALIZED\_DATA (0x40) + IMAGE\_SCN\_MEM\_READ (0x40000000) |

Lab01-01.exe 실행 후 Lab01-01.dll의 IMAGE\_EXPORT\_DIRECTORY의 Name RVA를 확인해보면 kerne132.dll이로 변조된것을 확인할 수 있다.

![분석 이미지 138]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/138.png' | relative_url }})



Section .data를 확인해보면, exec, sleep과 같은 함수와 192.168.2.181 과 같은 ip로 추정되는 문자열들이 보인다.

![분석 이미지 139]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/139.png' | relative_url }})





### 7.1.4. PEStudio / Strings — 주요 문자열

문자열은 DLL의 목적을 추정하는 단서다.

![분석 이미지 140]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/140.png' | relative_url }})

![분석 이미지 141]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/141.png' | relative_url }})

| 문자열 | 의미에 대한 가설 | 추가 검증 |
| --- | --- | --- |
| <code>127.26.152.13</code> | 코드에 포함된 IPv4 주소 | 실제 <code>connect</code> 인자와 네트워크 패킷에서 확인 |
| <code>SADFHUHF</code> | Mutex 이름 후보 | <code>CreateMutexA</code> 호출 인자 및 반환값 확인 |
| <code>hello</code> | 통신 시작 또는 상태 알림 문자열 후보 | <code>send</code> 호출 버퍼에서 확인 |
| <code>sleep</code> | 수신 명령 또는 명령 분기 문자열 후보 | 수신 데이터 비교 및 <code>Sleep</code> 호출 확인 |
| <code>exec</code> | 프로세스 실행 요청을 나타내는 명령 문자열 후보 | 수신 데이터 비교 및 <code>CreateProcessA</code> 인자 확인 |



바이러스 토탈 사이트에 lab01-01.dll을 업로드하여 기초 정적 분석 내용을 검토한다.

![분석 이미지 142]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/142.png' | relative_url }})

<br />PEstudio를 활용하여 기초 정적분석 내용을 검토한다.



- DLL 정보

![분석 이미지 143]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/143.png' | relative_url }})





함수 정보

![분석 이미지 144]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/144.png' | relative_url }})



문자열 정보

![분석 이미지 145]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/145.png' | relative_url }})





## 7.2. Import 분석 — DLL의 기능 범위 추정

### 7.2.1. Dependency Walker — KERNEL32.dll

![분석 이미지 146]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/146.png' | relative_url }})

DLL의 Import Table에서 <code>KERNEL32.dll</code> 항목을 확인한다. 현재 확보된 분석 자료에서 주목할 API는 다음과 같다.

<table header-row="true">
<tr>
<td>
API
</td>
<td>
함수
</td>
<td>
기능
</td>
</tr>
<tr>
<td>
Kernel32.dll
</td>
<td>
<code>CreateMutexA</code>
</td>
<td>
Mutex 생성 또는 기존 Mutex 열기
</td>
</tr>
<tr>
<td></td>
<td>
<code>OpenMutexA</code>
</td>
<td>
기존 Mutex 열기
</td>
</tr>
<tr>
<td></td>
<td>
<code>CreateProcessA</code>
</td>
<td>
새 프로세스 생성
</td>
</tr>
<tr>
<td></td>
<td>
<code>Sleep</code>
</td>
<td>
현재 스레드 실행 일시 중지
</td>
</tr>
<tr>
<td></td>
<td>
<code>CloseHandle</code>
</td>
<td>
커널 객체 핸들 닫기
</td>
</tr>
<tr>
<td>
WS2\_32.dll
</td>
<td>
closesocket
</td>
<td>
소켓 닫기 및 관련 핸들/리소스 해제
</td>
</tr>
<tr>
<td></td>
<td>
connect
</td>
<td>
대상 IP·포트(<code>sockaddr_in</code>)로 원격 서버(C2 등)에 연결 시도
</td>
</tr>
<tr>
<td></td>
<td>
htons
</td>
<td>
포트 번호를 호스트 바이트 순서에서 빅엔디안(네트워크 바이트 순서)으로 변환
</td>
</tr>
<tr>
<td></td>
<td>
inet\_addr
</td>
<td>
점으로 구분된 IPv4 문자열을 32비트 네트워크 바이트 순서 주소로 변환
</td>
</tr>
<tr>
<td></td>
<td>
recv
</td>
<td>
연결된 소켓으로부터 명령/페이로드 수신
</td>
</tr>
<tr>
<td></td>
<td>
send
</td>
<td>
연결된 소켓으로 명령/페이로드 송신
</td>
</tr>
<tr>
<td></td>
<td>
shutdown
</td>
<td>
소켓의 송신·수신·양방향 스트림을 선택적으로 비활성화
</td>
</tr>
<tr>
<td></td>
<td>
socket
</td>
<td>
TCP/UDP 소켓 생성 및 핸들 반환
</td>
</tr>
<tr>
<td></td>
<td>
WSAStartup
</td>
<td>
Winsock 라이브러리 초기화 
</td>
</tr>
<tr>
<td></td>
<td>
WSACleanup
</td>
<td>
Winsock 라이브러리 종료
</td>
</tr>
</table>

이 Import 조합은 단일 인스턴스 실행 제어, 일정 시간 대기, 외부 명령에 따른 프로세스 생성 가능성을 시사한다. 다만 Import Table은 함수 사용 가능성을 보여주는 정적 정보이므로 실제 호출 여부는 동적 분석으로 확인한다.



정적 분석에서 확인된 단서를 기능별로 연결하면 다음과 같다.

| 기능 가설 | 정적 단서 | 동적 분석에서 필요한 증거 |
| --- | --- | --- |
| 중복 실행 방지 | <code>CreateMutexA</code>, <code>OpenMutexA</code>, <code>SADFHUHF</code> | Mutex 생성 인자, 반환값, 이미 존재하는 경우의 분기 |
| 네트워크 통신 | <code>WS2_32.dll</code> Ordinal Import, IP 문자열 | 소켓 생성, 대상 주소·포트, 연결 결과, 송수신 데이터 |
| 명령 수신 및 분기 | <code>hello</code>, <code>sleep</code>, <code>exec</code> | 수신 버퍼, 문자열 비교, 분기 조건 |
| 프로세스 실행 | <code>CreateProcessA</code>, <code>exec</code> | 실제 명령행, ApplicationName, 생성 성공 여부 |
| 실행 지연 | <code>Sleep</code>, <code>sleep</code> | Sleep 인자와 호출 경로 |

현재 단계의 결론은 DLL이 네트워크 통신과 명령 처리, 프로세스 생성에 관련된 기능을 포함할 가능성이 높다는 것이다. 실제 명령 형식이나 통신 프로토콜은 디스어셈블과 동적 관찰로 확정한다.



- Lab01-01.dll을 .exe 파일로 변환한다

<br />확장자만 <code>.exe</code>로 바꾸는 것만으로는 <b>Windows 로더나 분석 도구가 DLL 플래그(</b><b><code>IMAGE_FILE_DLL</code></b><b>)를 그대로 보고 막거나 다르게 처리할 수 있기 때문에</b> 가이드에서 헤더(<code>Characteristics</code>)까지 함께 수정하는것이다.<br /><br />



PEview를 이용하여 OPTIONAL\_HEADER에 DLL Characteristics의 210E의 값에 대한<br />파일에서 주소값 000000F6을 확인한다.

![분석 이미지 147]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/147.png' | relative_url }})





HXD를 활용하여 000000F6 의 주소 210E를 010E로 변경하고 저장한다

![분석 이미지 148]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/148.png' | relative_url }})



Lab01-01.dll의 확장자 뒤에 .exe를 붙여 변경한다

![분석 이미지 149]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/149.png' | relative_url }})

## 7.3. 고급 정적 분석 — IDA

### 7.3.1. DllMain 함수 (10001010)

우측의 DLLMain함수의 주소를 확인하고 더블클릭하여 이동한다.

![분석 이미지 150]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/150.png' | relative_url }})

![분석 이미지 151]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/151.png' | relative_url }})



<code>Lab01-01.dll</code>의 뮤텍스 관련 동작을 한 줄로 요약하면 <b>고정 문자열 </b><b><code>"SADFHWHF"</code></b><b>로 감염/실행 여부를 확인해 중복 실행을 막고, 없을 때만 새 뮤텍스를 생성한 뒤 본 루틴(네트워크·프로세스 제어)으로 넘어가는 구조이다.</b>



- <b>뮤텍스 이름:</b> <code>"SADFHWHF"</code>
- <b>진입 조건 분기:</b> <code>_DllMain@12</code>에서 <code>fdwReason == 1</code>(<code>DLL_PROCESS_ATTACH</code>)이 아니면 <code>loc_100011E8</code>로 분기
- <b>중복 실행 확인:</b> <code>OpenMutexA</code>(<code>MUTEX_ALL_ACCESS</code> / <code>1F0001h</code>)로 <code>"SADFHWHF"</code> 존재 여부를 검사하며, 핸들이 유효(<code>eax != 0</code>)해 <code>jnz loc_100011E8</code>로 빠지면 이미 실행·감염된 상태로 보고 중단
- <b>뮤텍스 생성 및 진행:</b> 기존 뮤텍스가 없을 때만 <code>CreateMutexA</code>로 생성한 뒤 후속 루틴을 진행



- DllMain 호출 인자 해석

일반적인 DLL 진입 함수는 다음과 같은 형태로 동작한다.

```c
BOOL WINAPI DllMain(
    HINSTANCE hinstDLL,
    DWORD     fdwReason,
    LPVOID    lpvReserved
);
```

32비트 x86 호출 규약에서 함수 진입 직후의 스택 인자는 다음과 같이 해석할 수 있다.

| 위치 | 값 | 의미 |
| --- | --- | --- |
| <code>[ESP]</code> | Return Address | 호출자 복귀 주소 |
| <code>[ESP+4]</code> | <code>hinstDLL</code> | DLL 모듈 핸들 |
| <code>[ESP+8]</code> | <code>fdwReason</code> | 호출 이유 |
| <code>[ESP+0C]</code> | <code>lpvReserved</code> | 예약 인자 |

주요 <code>fdwReason</code> 값은 다음과 같다.

| 값 | 상수 | 의미 |
| --- | --- | --- |
| <code>0</code> | <code>DLL_PROCESS_DETACH</code> | 프로세스에서 DLL이 언로드될 때 |
| <code>1</code> | <code>DLL_PROCESS_ATTACH</code> | 프로세스에 DLL이 처음 로드될 때 |
| <code>2</code> | <code>DLL_THREAD_ATTACH</code> | 프로세스 내 새 스레드가 생성될 때 |
| <code>3</code> | <code>DLL_THREAD_DETACH</code> | 프로세스 내 스레드가 종료될 때 |

실제 디버깅에서는 진입 시점의 <code>fdwReason</code> 값을 확인해 어떤 초기화 분기가 실행되는지 기록한다. DLL이 로드되었다는 사실과 네트워크 통신 또는 명령 실행까지 완료되었다는 사실은 별도로 판정한다.



![분석 이미지 152]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/152.png' | relative_url }})



네트워크 초기화 및 후속 루틴 <code>WSAStartup</code> → <code>connect</code>/<code>send</code>/<code>recv</code> / <code>CreateProcessA </code> <br />Winsock <code>2.2</code>(<code>0x0202</code>) 초기화 성공(<code>eax == 0</code>) 시 <code>sockaddr</code> 기반 C2 통신 및 프로세스 실행 루틴으로 진행<br /><br />

- 소켓 통신 관련 동작

![분석 이미지 153]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/153.png' | relative_url }})



<table header-row="true">
<colgroup>
<col width="359" />
<col width="359" />
<col width="359" />
</colgroup>
<tr>
<td>
단계	
</td>
<td>
핵심 명령어
</td>
<td>
API 및 인자 동작 및 의미
</td>
</tr>
<tr>
<td>
1. 소켓 생성
</td>
<td>
socket(af=2, type=1, protocol=6)
</td>
<td>
<code>AF_INET</code> / <code>SOCK_STREAM</code> / <code>IPPROTO_TCP</code> 소켓 생성 후 핸들을 <code>esi</code>에 저장
</td>
</tr>
<tr>
<td>
2. 생성 실패 분기
</td>
<td>
<code>cmp esi, 0FFFFFFFFh</code> → <code>jz loc_100011E2</code>
</td>
<td>
<code>INVALID_SOCKET</code> 반환 시 <code>loc_100011E2</code>로 이탈
</td>
</tr>
<tr>
<td>
3. 주소 패밀리 설정
</td>
<td>
name.sa\_family = 2
</td>
<td>
<code>sockaddr</code> 구조체의 주소 체계를 <code>AF_INET</code>으로 지정
</td>
</tr>
<tr>
<td>
4. IP 변환
</td>
<td>
inet\_addr("192.168.2.181")
</td>
<td>
IPv4 문자열을 네트워크 바이트 순서로 변환해 <code>name.sa_data+2</code>에 기록
</td>
</tr>
<tr>
<td>
5. 포트 변환
</td>
<td>
<code>htons(50h)</code> → <code>ax</code>
</td>
<td>
<code>0x50</code>(80/TCP)을 빅엔디안으로 변환해 <code>name.sa_data</code>에 기록
</td>
</tr>
<tr>
<td>
6. 원격 연결
</td>
<td>
connect(esi, &name, 10h)
</td>
<td>
<code>192.168.2.181:80</code> C2 서버로 TCP 연결 시도
</td>
</tr>
<tr>
<td>
7. 연결 실패 분기
</td>
<td>
<code>cmp eax, 0FFFFFFFFh</code> → <code>jz loc_100011DB</code>
</td>
<td>
<code>SOCKET_ERROR</code> 반환 시 <code>loc_100011DB</code>로 분기(성공 시 <code>send</code>/<code>recv</code>·<code>CreateProcessA</code> 루틴 진입)
</td>
</tr>
</table>

![분석 이미지 154]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/154.png' | relative_url }})





<table header-row="true">
<tr>
<td>
단계	
</td>
<td>
핵심 명령어
</td>
<td>
API 및 인자 동작 및 의미
</td>
</tr>
<tr>
<td>
1. 함수 포인터 적재
</td>
<td>
<code>mov ebp, ds:strncmp</code> / <code>mov ebx, ds:CreateProcessA_0</code>
</td>
<td>
후속 명령 비교 및 프로세스 실행용 API 주소를 레지스터에 보관
</td>
</tr>
<tr>
<td>
2. 문자열 길이 계산
</td>
<td>
<code>repne scasb</code> → <code>not ecx</code> → <code>dec ecx</code> (<code>loc_100010E9</code>)
</td>
<td>
<code>buf</code>(<code>"hello"</code>)의 널 종료 문자열 길이를 계산해 <code>ecx</code>에 저장
</td>
</tr>
<tr>
<td>
3. 데이터 송신
</td>
<td>
send(esi, buf, ecx, 0)
</td>
<td>
연결된 소켓(<code>esi</code>)으로 hello문자가 저장된 버퍼 전송; 실패(<code>0FFFFFFFFh</code>) 시 <code>loc_100011DB</code>로 이탈
</td>
</tr>
<tr>
<td>
4. 송신 스트림 종료
</td>
<td>
shutdown(esi, 1)
</td>
<td>
<code>SD_SEND</code>로 송신 방향만 먼저 종료; 실패 시 <code>loc_100011DB</code>로 이탈
</td>
</tr>
</table>

![분석 이미지 155]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/155.png' | relative_url }})

hello 문자에 대한 응답으로 sleep 문자 데이터를 수신하면 0x6000(393216)ms 동안 대기하고 10001E9 주소로 점프한다



hello 문자에 대한 응답으로 exec 문자 데이터를 받으면 CreateProcessA 함수를 실행한다.

![분석 이미지 156]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/156.png' | relative_url }})

### 함수 호출 흐름 정리

1. <code>SADFHUHF</code>: Mutex 생성·열기 함수의 이름 인자로 전달되는지 확인한다.
2. <code>127.26.152.13</code>: 주소 변환 함수 및 소켓 연결 함수로 이어지는지 확인한다.
3. <code>hello</code>: 송신 버퍼에 복사되거나 직접 전달되는지 확인한다.
4. <code>sleep</code>: 수신 명령 비교 및 대기 분기로 연결되는지 확인한다.
5. <code>exec</code>: 수신 명령 비교 후 프로세스 생성 경로로 이어지는지 확인한다.



```txt
DLL Entry Point
    |
    +-- DLL_PROCESS_ATTACH 
    |
    +-- Mutex 생성/열기
    |      |
    |      +-- SADFHU
    |
    +-- 네트워크 초기화 및 소켓 생성 여부 확인
    |      |
    |      +-- 대상 주소/포트 설정
    |      +-- connect 호출 
    |
    +-- 데이터 송수신 경로
           |
           +-- hello 문자열 송신 
           |
           +-- 수신 데이터 확인
                  |
                  +-- sleep 명령 분기
                  |      +-- Sleep 호출 
                  |
                  +-- exec 명령 분기
                         +-- CreateProcessA 호출 
```



## 7.4. 고급 동적 분석 — OllyDbg

wireshark 캡쳐 시작

![분석 이미지 157]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/157.png' | relative_url }})



### 7.4.2. Entry Point 브레이크포인트

- 'Ctrl+G'를 이용해 'DllMain' 함수 주소 '10001010'으로 이동하고 브레이크 포인트를 설정한다.
- 'F9'를 실행해 'DllMain' 함수 코드로 이동한다.
- '10001028' 주소에서 'JNZ' 명령에 의해 '100011E8' 주소로 점프하면 분석해야 하는 코드를 건너뛰게 된다.
- '10001028' 주소의 'JNZ 100011E8' 명령을 'JMP 10001074'로 변경하고 분석을 시작한다.
- '10001028' 주소에서 'F8'을 실행해 '10001074' 주소로 점프시킨다.

![분석 이미지 158]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/158.png' | relative_url }})



10001028 주소에서 100010174로 점프시킨다.

![분석 이미지 159]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/159.png' | relative_url }})



10001017E 주소에서 WSAStartup 함수를 통해 소켓 통신을 준비한다. F8을 실행한다

![분석 이미지 160]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/160.png' | relative_url }})



레지스터 창에서 반환값을 eax에서 확인한다. WSAStartup은 성공하면 0을 반환한다.

![분석 이미지 161]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/161.png' | relative_url }})



1000109E 주소에서 socket 함수를 통해 TCP/IP 소켓을 생성한다.

![분석 이미지 162]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/162.png' | relative_url }})



10001092 주소에서 소켓을 호출하기 전에 스택에 푸쉬된 인자값들을 확인한다.

![분석 이미지 163]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/163.png' | relative_url }})



![분석 이미지 164]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/164.png' | relative_url }})

- 메모리 덤프 창에서 'Ctrl+G'로 '10026028'로 이동하면 ASCII '192.168.2.181'과 널 종료 바이트('00')를 확인한다.
- '100010A8' 주소에서 'MOV WORD PTR SS:\[ESP+18\], 2'로 'sockaddr\_in.sin\_family'를 'AF\_INET(2)'로 설정한다.



![분석 이미지 165]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/165.png' | relative_url }})

- '100010AF' 주소에서 'inet\_addr'를 호출해 IPv4 문자열을 네트워크 바이트 순서(빅엔디안 32비트)로 변환한다.

<code>192.168.2.181</code>은 <code>192=C0</code>, <code>168=A8</code>, <code>2=02</code>, <code>181=B5</code>이므로 <code>0xC0A802B5</code><br />'inet\_addr("192.168.2.181")' 반환값(EAX)은 '0xB502A8C0'이며, 메모리 바이트 배열 기준 'C0 A8 02 B5'로 저장된다.



100010AF 주소에서 f8을 실행하기 전에 스택에 push 된 인자를 확인한후 inet\_addr 함수를 호출한다.

![분석 이미지 166]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/166.png' | relative_url }})



레지스터의 eax에서 반환된 값 0xB502A8C0 을 확인한다.

![분석 이미지 167]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/167.png' | relative_url }})



100010BB 주소에서 ntohs 함수를 활용하여 호트 번호 0x50(80)을 네트워트 바이트 순서로 변경한다. 0x0050 → 0x 5000

![분석 이미지 168]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/168.png' | relative_url }})



![분석 이미지 169]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/169.png' | relative_url }})



100010BB 주소에서 ntohs를 실행하기 전에 스택에 push된 인자(port 번호)를 확인하고 함수를 실행한다.

레지스터 창에서 반환된 값을 EAX에서 확인한다.

![분석 이미지 170]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/170.png' | relative_url }})



1000010CE 주소에서 connect 함수를 호출하여 192.168.2.181:80으로 tcp 연결을 시도한다.

![분석 이미지 171]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/171.png' | relative_url }})



connect 함수를 호출하기 전에  스택에 push된 connect 함수값의 인자값들을 확인하고 f8을 실행한다.

![분석 이미지 172]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/172.png' | relative_url }})



connect 함수는 오류가 없으면 0을 반환한다.

![분석 이미지 173]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/173.png' | relative_url }})



wireshark에서 3-way handshaking 동작을 확인한다.

![분석 이미지 174]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/174.png' | relative_url }})



10001101 주소에서 send함수를 통해 hello 문자열을 전송한다.

![분석 이미지 175]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/175.png' | relative_url }})



메모리 덤프에서 10026020 주소에서 hello 문자열을 확인할 수 있다.

![분석 이미지 176]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/176.png' | relative_url }})



send 함수를 호출하기 전에 send함수의 인자값들을 확인하고 실행한다.

![분석 이미지 177]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/177.png' | relative_url }})



![분석 이미지 178]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/178.png' | relative_url }})

send 함수의 리턴값은 전송한 문자 바이트 크기이다.



wireshark에서 tcp follow streams에서 hello 문자열 확인

![분석 이미지 179]({{ '/assets/images/posts/2026-12-20-dll-injector-pe-analysis/179.png' | relative_url }})

실습 중에는 임의의 명령을 실행하지 않는다. 명령행 문자열과 분기 조건을 확인하는 데 집중하고, 실제 프로세스 생성은 격리된 환경에서 안전한 테스트 프로그램을 이용해 별도로 검증한다.

<h2>
7.5. DLL 분석 종합 
</h2>

<code>Lab01-01.dll</code>은 중복 실행 방지용 뮤텍스(<code>SADFHUHF</code>)를 확인·생성한 뒤 <code>192.168.2.181:80/TCP</code>로 연결해 <code>hello</code>를 송신하고, 수신 명령(<code>sleep</code>, <code>exec</code>)에 따라 대기 또는 프로세스 실행을 수행하는 전형적인 봇넷형 백도어/C2 클라이언트이다.



<b>동작 과정 요약</b>

1. 뮤텍스 검사·생성<code>SADFHUHF</code>로 중복 실행 여부를 확인하고 없으면 생성
2. 네트워크 초기화<code>WSAStartup</code>으로 Winsock을 초기화하고 <code>socket</code> 생성
3. C2 연결<code>inet_addr</code>·<code>htons</code>로 <code>192.168.2.181</code> 대상 주소 구성 후 <code>connect</code>4명령 송수신<code>send</code>로 <code>hello</code> 송신, <code>shutdown</code>으로 송신 종료 및 <code>recv</code>로 명령 수신5명령 실행·정리<code>sleep</code> 시 지연, <code>exec</code> 시 <code>CreateProcessA</code>로 실행 후 <code>closesocket</code>·<code>WSACleanup</code>   <br /><br />



---

## 8. 침해지표(IOC) — Lab01-01.dll



| 분류 | IOC |
| --- | --- |
| 파일명 | Lab01-01.dll (실습 위장명: Lab01-01.dll.exe) |
| SHA-256 | 미확인 (별도 해시값 미제공) |
| 네트워크 지표 | 192.168.2.181:80/TCP (WSAStartup(0x0202), socket, inet\_addr, htons, connect, send, shutdown, recv, closesocket, WSACleanup) |
| 동기화·메모리 관련 지표 | 뮤텍스 SADFHUHF (OpenMutexA / CreateMutexA), \_DllMain@12 (10001010) 진입 후 DLL\_PROCESS\_ATTACH 검사, strncmp·CreateProcessA 포인터 적재 (원격 스레드·원격 메모리 주입 API 미확인) |
| 기타 식별 문자열 | exec, sleep, hello, 192.168.2.181, SADFHUHF |

### 참고 자료

- [Practical Malware Analysis — Lab 1-1 정적 분석 참고](https://www.brettlischalk.com/posts/practical-malware-analysis-lab-1-1)
- [Lab01-01 DLL 내부 동작 분석 참고](https://osandamalith.com/2017/03/06/lab01-01-analysis/)
- [Lab01-01 EXE의 Export 재구성 분석 참고](https://jmpton.github.io/posts/pma-Lab01-01-part01/)

참고 자료는 분석 방향을 보완하기 위한 교차 검증 자료이며, 본 실습 환경에서 직접 관찰한 증거와 구분한다.

---

원문: [Notion — DLL Injector 악성코드 분석 보고서](https://app.notion.com/p/DLL-Injector-PE-436aa16a5aa481a4b7d5d98dd1423a88)
