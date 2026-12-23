---
layout: post
title: "Volatility 2.4 기반 Windows 메모리 포렌식 — 프로세스 분석과 자동화"
date: 2026-12-23
categories: ["cyber-security", "OS"]
tags: ["Volatility", "Memory Forensics", "Windows", "Incident Response", "PowerShell", "Malware Analysis"]
notion_source: "https://app.notion.com/p/Volatility-2-4-Windows-43faa16a5aa481c29d3ac2141027cde0"
---

> Notion 원문의 분석 순서와 명령어, 자동화 코드 및 조사 결과를 기반으로 게시용 Markdown으로 변환했다. 원문에 포함된 화면 캡처 61개는 저장소의 이미지 자산으로 이관되지 않아 이 게시물에서는 제외했으며, 원본 화면은 [Notion 원문](https://app.notion.com/p/Volatility-2-4-Windows-43faa16a5aa481c29d3ac2141027cde0)에서 확인할 수 있다.

# 1. 실습 개요

Volatility Framework 2.4와 Python 2.7을 사용해 Windows 메모리 이미지 `memdump2.vmem`을 분석했다. 분석은 이미지 프로파일 식별, 프로세스 목록 비교, 실행 명령 및 DLL 확인, 핸들 조사, 프로세스 이미지 추출, PowerShell 자동화 순서로 진행했다.

> 실습 자료에는 Windows XP SP3 x86으로 기재되어 있었지만, 실제 `imageinfo` 결과는 AMD64 기반의 Windows 7 / Windows Server 2008 R2 계열 x64 프로파일을 제안했다. 따라서 실제 분석에서는 실습 자료의 표기보다 메모리 이미지에서 확인한 구조를 우선했다.

## 1.1 실습 환경

| 항목 | 내용 |
| --- | --- |
| 분석 프레임워크 | Volatility 2.4 |
| Python | Python 2.7.18 64-bit |
| 메모리 이미지 | `memdump2.vmem` |
| 분석 프로파일 | `Win7SP1x64` 우선 사용 |
| 조사 대상 | `SkypeC2AutoUpd`, PID 1364 |
| 실행 파일 | `vol.py` |
| 자동화 스크립트 | `memory-analysis.ps1` |
| 결과 디렉터리 | `memory-output` |

# 2. Volatility Framework

Volatility는 메모리 덤프를 분석하는 오픈소스 포렌식 프레임워크다. 실행 중인 운영체제의 메모리 구조를 해석해 프로세스, DLL, 핸들, 네트워크 관련 구조, 명령행, 파일 객체 등의 흔적을 조사한다.

디스크 포렌식이 저장장치에 남은 데이터를 조사한다면, 메모리 포렌식은 시스템이 실행되던 시점의 RAM 상태를 분석한다.

## 2.1 주요 분석 대상

| 대상 | 설명 |
| --- | --- |
| Process | 실행 중이거나 메모리에 흔적이 남은 프로세스 |
| DLL / Module | 프로세스에 로드된 실행 모듈 |
| Handle | 파일, 이벤트, 세마포어 등 커널 객체 참조 |
| Command Line | 프로세스 실행 시 사용한 명령행 |
| Network | 메모리에 남아 있는 네트워크 관련 구조 |
| Memory Region | 프로세스 가상 메모리 영역과 보호 속성 |
| Injected Code | 코드 인젝션과 연관될 수 있는 메모리 흔적 |

## 2.2 Volatility 2와 Volatility 3

| 구분 | Volatility 2 | Volatility 3 |
| --- | --- | --- |
| Python | Python 2 기반 | Python 3 기반 |
| 프로파일 | 사전 정의 프로파일 | 심볼 기반 분석 |
| 명령 예시 | `imageinfo`, `pslist` | `windows.info`, `windows.pslist` |
| 특징 | 레거시 분석 환경 | 최신 분석 환경 |

이번 실습은 Volatility 2.4를 사용하므로 Python 2.7 환경이 필요하다. Python 3 인터프리터로 그대로 실행하면 Python 2 문법과 호환되지 않을 수 있다.

# 3. Python 2.7 및 라이브러리

## 3.1 Python 2.7

Python 실행 파일 경로:

```powershell
C:\Python27\python.exe --version
```

Volatility 2.4는 Python 2 계열을 기반으로 하므로 실행할 때 Python 인터프리터 경로를 명시했다.

## 3.2 distorm3

`distorm3`는 x86 및 x64 기계어 바이트를 어셈블리 명령어로 디코딩하는 라이브러리다. 메모리 영역에 존재하는 기계어를 사람이 읽을 수 있는 명령어로 해석할 때 활용된다.

이번 환경에서는 Python 2.7에서 네이티브 모듈을 불러오는 과정에 문제가 있어 모듈을 별도로 구성했다. 다음 테스트로 네이티브 모듈 import를 확인했다.

```powershell
C:\Python27\python.exe -c "import _distorm3; print 'Native module OK'"
```

확인된 출력:

```txt
Native module OK
```

디코딩 테스트:

```py
import distorm3

result = distorm3.Decode(
    0,
    '\x90\x90\xC3',
    distorm3.Decode32Bits
)

print result
```

확인된 출력:

```txt
[(0L, 1L, 'NOP', '90'),
 (1L, 1L, 'NOP', '90'),
 (2L, 1L, 'RET', 'c3')]
```

이는 NOP, NOP, RET에 해당하는 바이트가 정상적으로 디코딩된 결과다.

## 3.3 YARA

YARA는 문자열 및 바이트 패턴을 규칙으로 정의해 파일이나 메모리에서 패턴을 탐지하는 도구다. 악성코드 식별 규칙, 문자열, 코드 패턴 등을 검색하는 데 활용된다.

Volatility 실행 시 다음 경고가 발생했다.

```txt
Failed to import volatility.plugins.linux.netscan
(ImportError: No module named yara)
```

이는 현재 Python 환경에서 YARA 모듈을 찾지 못해 Linux 관련 플러그인을 import하지 못했다는 뜻이다. 이번 분석 대상은 Windows 메모리 이미지이므로 이 경고와 Windows 분석 플러그인의 실행 결과는 구분해야 한다. YARA 의존 기능은 사용할 수 없을 수 있지만, 모든 Windows 분석 기능이 중단된다는 의미는 아니다.

## 3.4 Volatility 실행 확인


powershell에서 한번만 실행 


```c++
function vol {
    & "C:\Python27\python.exe" ".\taskresult\vol.py" @args
}
```


```powershell
vol --help
```


도움말이 출력되는 것을 확인해 Python 2.7에서 Volatility 실행이 가능한 상태인지 점검


### 메모리 이미지 정보

```c++
vol -f ".\memdump2.vmem" imageinfo
```


`--profile=Win7SP1x64`는 **분석 대상 메모리 이미지의 운영체제 구조를 Volatility에 알려주는 옵션이다.**

앞서 imageinfo로 확인했던 Suggested Profile에서 선택한것이다.


### 프로세스 목록

```c++
vol -f ".\memdump2.vmem" --profile=Win7SP1x64 pslist
```


• `pslist`: Windows 커널의 프로세스 연결 목록을 따라가며 검색

Windows 커널은 실행 중인 프로세스들을 연결 리스트(Linked List) 형태로 관리한다.`pslist`는 이 연결 구조를 따라가면서 프로세스를 확인한다.


### **메모리에서 프로세스 객체 검색**

`psscan`은 메모리 영역을 직접 검색하면서 EPROCESS 구조체의 흔적을 찾는다. 풀스캔을 하기 때문에 당연히 pslist 보다 느리다.

- 연결 리스트에 등록되지 않은 프로세스 객체도 발견할 가능성이 있음
- 종료된 프로세스의 잔존 흔적도 발견할 수 있음
- 메모리에서 EPROCESS 구조체가 덮어쓰이거나 손상되면 찾지 못할 수 있음

```c++
vol -f ".\memdump2.vmem" --profile=Win7SP1x64 psscan
```


### pslist vs psscan

| 구분 | pslist(운영체제가 관리하는 프로세스 목록) | psscan(메모리에 남아 있는 프로세스 객체 흔적) |
| --- | --- | --- |
| 검색 방식 | 연결 리스트 순회 | 메모리 풀 스캔 |
| 검색 대상 | 연결된 프로세스 | 메모리 내 EPROCESS 흔적 |
| 은닉 프로세스 | 탐지에 한계 | 탐지 가능성 있음 |
| 종료된 프로세스 | 일반적으로 확인 어려움 | 잔존 객체 발견 가능 |
| 주요 목적 | 프로세스 현황 파악 | 숨겨진 프로세스 및 잔존 흔적 조사 |

### 프로세스 트리

```c++
vol -f ".\memdump2.vmem" --profile=Win7SP1x64 pstree
```


### 프로세스 실행 명령줄 확인 (cmdline)

```c++
vol -f ".\memdump2.vmem" --profile=Win7SP1x64 cmdline
```


### 명령 프롬프트 입력 기록 검색(cmdscan)

```c++
vol -f ".\memdump2.vmem" --profile=Win7SP1x64 cmdscan
```


### 프로세스의 사용자 id(SID)

```c++
vol -f ".\memdump2.vmem" --profile=Win7SP1x64 getid
```


### 프로세스의 환경변수(envars)

```c++
vol -f ".\memdump2.vmem" --profile=Win7SP1x64 envars
```


### 프로세스에 로드된 DLL 확인

```c++
vol -f ".\memdump2.vmem" --profile=Win7SP1x64 dlllist
```


### DLL 로드 목록과 매핑 비교

```c++
vol -f ".\memdump2.vmem" --profile=Win7SP1x64 ldrmodules
```


### 프로세스 핸들 조회

```c++
vol -f ".\memdump2.vmem" --profile=Win7SP1x64 handles
```


### 프로세스 가상 메모리 영역 정보 확인

```c++
vol -f ".\memdump2.vmem" --profile=Win7SP1x64 vadinfo
```


### 인젝션 의심 메모리 영역 검색(malfind)

```c++
vol -f ".\memdump2.vmem" --profile=Win7SP1x64 malfind
```


### 네트워크 연결 및 리스닝 정보 검색(netscan)

```c++
vol -f ".\memdump2.vmem" --profile=Win7SP1x64 netscan
```


### 메모리 내 파일 객체 검색(filescan)

```c++
vol -f ".\memdump2.vmem" --profile=Win7SP1x64 filescan
```


### NTFS MFT 레코드 분석(`mftparser`)

```c++
vol -f ".\memdump2.vmem" --profile=Win7SP1x64 mftparser
```


### 메모리에 존재하는 레지스트리 하이브 검색(`hivelist`)

```c++
vol -f ".\memdump2.vmem" --profile=Win7SP1x64 hivelist
```


### 레지스트리 키와 값 확인(`printkey`)

```c++
vol -f ".\memdump2.vmem" --profile=Win7SP1x64 printkey
```


### 로컬 계정 해시 추출(hashdump)

```c++
vol -f ".\memdump2.vmem" --profile=Win7SP1x64 hashdump
```


### 로드된 커널 모듈 확인(modules)

```c++
vol -f ".\memdump2.vmem" --profile=Win7SP1x64 modules
```


### 메모리에서 커널 모듈 검색(modscan)

```c++
vol -f ".\memdump2.vmem" --profile=Win7SP1x64 modscan
```


### 드라이버 객체 검색(`driverscan)`


```c++
vol -f ".\memdump2.vmem" --profile=Win7SP1x64 driverscan
```


### 서비스 정보 검색 (`svcscan`)

```c++
vol -f ".\memdump2.vmem" --profile=Win7SP1x64 svcscan
```


### 커널 콜백 정보 확인(callbacks)

```c++
vol -f ".\memdump2.vmem" --profile=Win7SP1x64 callbacks
```


### 커널 타이머 확인(timers)

```c++
vol -f ".\memdump2.vmem" --profile=Win7SP1x64 timers
```


# 4. PowerShell 자동화 코드와 구조 이해

## 4.1 자동화 목적

여러 Volatility 플러그인을 반복 실행하고 결과를 개별 파일로 저장하기 위해 PowerShell 스크립트를 작성했다.

자동화 목적은 다음과 같다.

- 공통 이미지 및 프로파일 인자 관리
- 플러그인 실행 반복 최소화
- 결과 파일명 일관성 유지
- 실행 종료 코드 기록
- 추출 결과를 별도 디렉터리에 저장

## 4.2 스크립트 파일 위치

```txt
02_메모리 분석
├── vol.py
├── memdump2.vmem
├── memory-analysis.ps1
└── memory-output
```

스크립트는 `vol.py`와 `memdump2.vmem`이 있는 작업 폴더에 저장한다.

## 4.3 전체 자동화 코드

```powershell
# ============================================================
# Volatility 2.4 - Windows Memory Forensics
# Target image: memdump2.vmem
# Observed profile candidate: Win7SP1x64
# Python: 2.7.18 (64-bit)
#
# IMPORTANT:
# 1) imageinfo runs WITHOUT a profile.
# 2) Set $Profile only after checking imageinfo output.
# 3) PID 1364 is the previously observed PID in this image.
# 4) dumpfiles requires a physical offset obtained from filescan.
# ============================================================

# 1. Paths and analysis settings
$Root = $PSScriptRoot
$Python = "C:\Python27\python.exe"
$Volatility = Join-Path $Root "vol.py"
$Image = Join-Path $Root "memdump2.vmem"

# Confirmed from the imageinfo output observed in this exercise.
# If imageinfo changes, re-check this value before continuing.
$Profile = "Win7SP1x64"

# PID previously observed in this memory image (SkypeC2AutoUpd).
$ProcessId = 1364

# Optional: enter an offset copied from THIS image's filescan output.
# Leave empty to skip dumpfiles. Do NOT reuse offsets from the XP handout.
$FileObjectOffset = ""

# 2. Output directories
$Output = Join-Path $Root "memory-output"
$PluginDir = Join-Path $Output "plugins"
$ErrorDir = Join-Path $Output "errors"
$ProcessDumpDir = Join-Path $Output "procdump"
$MemoryDumpDir = Join-Path $Output "memdump"
$DumpFilesDir = Join-Path $Output "dumpfiles"

$Directories = @(
    $Output,
    $PluginDir,
    $ErrorDir,
    $ProcessDumpDir,
    $MemoryDumpDir,
    $DumpFilesDir
)

foreach ($Directory in $Directories) {
    New-Item -ItemType Directory -Force -Path $Directory | Out-Null
}

# 3. Validate required files
if (!(Test-Path $Python)) {
    Write-Host "[ERROR] Python not found: $Python" -ForegroundColor Red
    exit 1
}
if (!(Test-Path $Volatility)) {
    Write-Host "[ERROR] vol.py not found: $Volatility" -ForegroundColor Red
    exit 1
}
if (!(Test-Path $Image)) {
    Write-Host "[ERROR] Memory image not found: $Image" -ForegroundColor Red
    exit 1
}

$StatusFile = Join-Path $Output "analysis-status.txt"
"Volatility 2.4 Memory Analysis" | Out-File $StatusFile -Encoding utf8
"Image: $Image" | Out-File $StatusFile -Append -Encoding utf8
"Configured profile: $Profile" | Out-File $StatusFile -Append -Encoding utf8
"Target PID: $ProcessId" | Out-File $StatusFile -Append -Encoding utf8

# 4. Common Volatility runner
function Invoke-Volatility {
    param(
        [Parameter(Mandatory = $true)]
        [string]$Plugin,

        [string[]]$Arguments = @(),

        [string]$OutputName = "",

        [bool]$UseProfile = $true
    )

    if ([string]::IsNullOrWhiteSpace($OutputName)) {
        $OutputName = $Plugin
    }

    $LogPath = Join-Path $PluginDir ($OutputName + ".txt")
    $ErrorPath = Join-Path $ErrorDir ($OutputName + ".stderr.txt")

    $VolatilityArguments = @(
        "-f",
        $Image
    )

    if ($UseProfile) {
        $VolatilityArguments += "--profile=$Profile"
    }

    $VolatilityArguments += $Plugin
    $VolatilityArguments += $Arguments

    Write-Host ""
    Write-Host "================================================"
    Write-Host "[RUN] $Plugin"
    Write-Host "================================================"

    # Pass each argument separately. This avoids the previous -f parsing issue.
    # Preserve stderr in a separate file instead of discarding it.
    $Result = & $Python $Volatility @VolatilityArguments 2> $ErrorPath
    $ExitCode = $LASTEXITCODE

    $Result | Out-File $LogPath -Encoding utf8

    if ($ExitCode -eq 0) {
        $Message = "[SUCCESS] $Plugin : ExitCode=$ExitCode"
        Write-Host $Message -ForegroundColor Green
    }
    else {
        $Message = "[FAILED] $Plugin : ExitCode=$ExitCode (see $ErrorPath)"
        Write-Host $Message -ForegroundColor Red
    }

    $Message | Out-File $StatusFile -Append -Encoding utf8
    return $ExitCode
}

# 5. Help and image identification
# These commands do not need a profile.
Invoke-Volatility -Plugin "imageinfo" -UseProfile:$false
$HelpPath = Join-Path $Output "help.txt"
$Help = & $Python $Volatility --help 2> (Join-Path $ErrorDir "help.stderr.txt")
$HelpExitCode = $LASTEXITCODE
$Help | Out-File $HelpPath -Encoding utf8
"[HELP] ExitCode=$HelpExitCode" | Out-File $StatusFile -Append -Encoding utf8

Write-Host ""
Write-Host "[CHECK] Review this file before interpreting plugin output:"
Write-Host (Join-Path $PluginDir "imageinfo.txt")
Write-Host "[INFO] Configured profile for subsequent commands: $Profile"

# 6. Process enumeration and relationships
Invoke-Volatility -Plugin "pslist"
Invoke-Volatility -Plugin "psscan"
Invoke-Volatility -Plugin "pstree"

# 7. Command history and user activity
Invoke-Volatility -Plugin "cmdline"
Invoke-Volatility -Plugin "cmdscan"
Invoke-Volatility -Plugin "consoles"
Invoke-Volatility -Plugin "iehistory"

# 8. Network and file-system artefacts
# netscan is appropriate to test on the observed Windows 7 profile.
# If unsupported, inspect its matching stderr file; do not infer absence of traffic.
Invoke-Volatility -Plugin "netscan"
Invoke-Volatility -Plugin "mftparser"
Invoke-Volatility -Plugin "filescan"

# 9. Detailed analysis of the previously observed process
Invoke-Volatility -Plugin "dlllist" -Arguments @(
    "-p", "$ProcessId"
)

Invoke-Volatility -Plugin "ldrmodules" -Arguments @(
    "-p", "$ProcessId"
)

Invoke-Volatility -Plugin "malfind" -Arguments @(
    "-p", "$ProcessId"
)

Invoke-Volatility -Plugin "handles" -Arguments @(
    "-p", "$ProcessId"
)

# 10. Extract the process executable and virtual memory
Invoke-Volatility -Plugin "procdump" -Arguments @(
    "-p", "$ProcessId",
    "-D", "$ProcessDumpDir"
)

Invoke-Volatility -Plugin "memdump" -Arguments @(
    "-p", "$ProcessId",
    "-D", "$MemoryDumpDir"
)

# 11. Optional file extraction
# Copy an offset from THIS run's filescan.txt into $FileObjectOffset above.
# Example format: 0x0000000001234567
if (![string]::IsNullOrWhiteSpace($FileObjectOffset)) {
    if ($FileObjectOffset -match '^0x[0-9a-fA-F]+$') {
        Invoke-Volatility -Plugin "dumpfiles" -Arguments @(
            "-Q", $FileObjectOffset,
            "-D", "$DumpFilesDir"
        )
    }
    else {
        Write-Host "[SKIP] FileObjectOffset format is invalid: $FileObjectOffset" -ForegroundColor Yellow
        "[SKIP] Invalid FileObjectOffset: $FileObjectOffset" |
            Out-File $StatusFile -Append -Encoding utf8
    }
}
else {
    Write-Host "[SKIP] dumpfiles: set FileObjectOffset after reviewing filescan.txt." -ForegroundColor Yellow
    "[SKIP] dumpfiles not run; no filescan offset configured." |
        Out-File $StatusFile -Append -Encoding utf8
}

# 12. Summary
Write-Host ""
Write-Host "============================================"
Write-Host " Memory Analysis Completed"
Write-Host "============================================"
Write-Host "[INFO] Output: $Output"
Write-Host "[INFO] Plugin logs: $PluginDir"
Write-Host "[INFO] Error logs: $ErrorDir"
Write-Host "[INFO] Status: $StatusFile"

Get-ChildItem $Output -Recurse |
    Where-Object { !$_.PSIsContainer } |
    Select-Object FullName, Length |
    Format-Table -AutoSize

Write-Host ""
Write-Host "[DONE] Review each plugin log and its matching stderr file."

```

## 4.4 코드 구성 설명

### `$PSScriptRoot`

```powershell
$Root = $PSScriptRoot
```

현재 실행 중인 PowerShell 스크립트가 저장된 디렉터리를 반환한다. 현재 작업 디렉터리와 스크립트 파일 위치가 달라도 기준 경로를 일관되게 구성할 수 있다.

### Python 및 Volatility 경로

```powershell
$Python = "C:\Python27\python.exe"
$Volatility = Join-Path $Root "vol.py"
$Image = Join-Path $Root "memdump2.vmem"
```

Python 인터프리터, Volatility 스크립트, 메모리 이미지 경로를 변수로 관리한다.

### 인자 배열과 호출 연산자

```powershell
$VolatilityArguments = @(
    "-f",
    $Image,
    "--profile=$Profile",
    $Plugin
) + $Arguments

$Result = & $Python $Volatility @VolatilityArguments 2>$null
$ExitCode = $LASTEXITCODE
```

PowerShell의 호출 연산자 `&`로 Python을 직접 실행하고, 배열 스플래팅 `@`으로 인자를 각각 전달한다. 이전에 Start-Process를 이용해 인자를 문자열로 조립했을 때 Python이 `-f`를 자체 옵션으로 해석하는 문제가 발생했으므로, 이 방식으로 변경했다.

### 표준 오류 리디렉션 및 오류 로그 보존

```powershell
$Result = & $Python $Volatility @VolatilityArguments 2> $ErrorPath
$ExitCode = $LASTEXITCODE
```

표준 출력은 플러그인별 결과 파일에 저장하고, 표준 오류(stderr)는 `memory-output\errors` 아래의 별도 파일에 보존한다. 따라서 플러그인 미지원, 프로파일 불일치, 의존 모듈 누락 등의 원인을 사후에 확인할 수 있다. 종료 코드 0만으로 결과의 완전성이나 악성 여부가 입증되는 것은 아니다.

### 종료 코드와 결과 저장

```powershell
$ExitCode = $LASTEXITCODE
$Result | Out-File $LogPath -Encoding utf8
```

외부 프로그램의 종료 코드를 확인하고 표준 출력 결과를 플러그인별 텍스트 파일로 저장한다. 종료 코드 0은 명령이 정상 종료됐다는 뜻이지, 분석 결과가 완전하거나 악성 여부가 판정됐다는 뜻은 아니다.

## 4.5 실행 방법과 경로 오류


스크립트를 `vol.py`와 `memdump2.vmem`이 있는 폴더에 저장한 뒤 해당 폴더에서 실행한다.

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File ".\taskresult\memory-analysis.ps1" -MemoryFile ".\memdump2.vmem"
```


추출이 끝난 파일들은 \\taskresult\\task\_result\\task\_reslut\\anlysis\_YYYYMMMM-ddhhmmss 로 저장되고 볼라틸리티의 실행 결과 파일들이 txt로 저장된다.


## **5. memdump2.vmem 메모리 덤프에서 악성행위를 분석**

1. **기본 정보 확인**
   

   `imageinfo`, `kdbgscan`
   

2. **프로세스 조사**
   

   `pslist`, `psscan`, `psxview`, `pstree`, `cmdline`
   

3. **네트워크 조사**
   

   `netscan`
   

4. **악성코드 흔적 조사**
   

   `dlllist`, `malfind`, `yarascan`
   

5. **파일 및 레지스트리 조사**
   

   `filescan`, `dumpfiles`, `mftparser`, `hivelist`
   

6. **증거 추출 및 연관성 분석**
   

   `memdump`, `procdump`, `dlldump`, `strings`
   


### 5.1 **기본 정보 확인 (**`imageinfo`, `kdbgscan`**)**


### 5.2 프로세스 조사

SkypeC2AutoUpd 프로세스 메모리 덤프를 실행한 후 'psscan.txt' 파일 내용에서 SkypeC2AutoUpd 프로세스 아이디를 확인한다.


### 5.3 png 파일 검색 추출 및 확인

```c++
vol -f .\memdump2.vmem --profile=Win7SP1x64 filescan | findstr "png"

```


png.txt의 내용을 보면 아래처럼 **메모리에서 발견한 PNG 파일 객체의 목록**이 저장되어 있다.


때문에 이 텍스트 파일의 각 행을 다시 추출한다.


- 추출된 파일을 HxD로 오픈하여 png 시그니처(89 50 4E 47 0D 0A 1A 0A)를 확인한다.

**PNG 오프셋 목록 읽기**

```c++
 $Offsets = Get-Content ".\png.txt" |
>>     ForEach-Object {
>>         if ($_ -match '^(0x[0-9a-fA-F]+)') {
>>             $matches[1]
>>         }
>>     } |
>>     Sort-Object -Unique

$Offsets
```


### 추출 경로 설정

```c++
$OutputDir = "..\taskresult\task_result\png"

New-Item -ItemType Directory -Force $OutputDir | Out-Null

Write-Host "추출 경로: $((Resolve-Path $OutputDir).Path)"
```


### PNg 파일 일괄 추출

```c++
# ============================================================
# Volatility 2.4 - PNG 파일 일괄 추출
# 대상 메모리: memdump2.vmem
# Profile: Win7SP1x64
# ============================================================

# 1. 경로 설정
$MemoryFile = "..\memdump2.vmem"
$ListFile   = ".\png.txt"
$OutputDir  = "..\taskresult\task_result\png"

# 2. 출력 폴더 생성
New-Item -ItemType Directory -Force $OutputDir | Out-Null

# 3. PNG 오프셋 읽기
$Offsets = @(
    Get-Content $ListFile |
    ForEach-Object {
        if ($_ -match '^(0x[0-9a-fA-F]+)') {
            $matches[1]
        }
    } |
    Sort-Object -Unique
)

Write-Host "`n===================================="
Write-Host " Volatility 2.4 PNG 일괄 추출"
Write-Host "===================================="
Write-Host "대상 오프셋 : $($Offsets.Count)개"
Write-Host "출력 경로   : $((Resolve-Path $OutputDir).Path)"

# 4. 추출 결과 기록
$Success = 0
$Failed  = 0

foreach ($Offset in $Offsets) {

    Write-Host "`n[EXTRACT] $Offset" -ForegroundColor Cyan

    vol2 -f $MemoryFile `
        --profile=Win7SP1x64 `
        dumpfiles `
        -Q $Offset `
        -D $OutputDir

    if ($LASTEXITCODE -eq 0) {
        $Success++
    }
    else {
        $Failed++
    }
}

# 5. 최종 결과
Write-Host "`n===================================="
Write-Host " PNG 추출 작업 완료"
Write-Host "===================================="
Write-Host "전체 대상 : $($Offsets.Count)"
Write-Host "실행 성공 : $Success"
Write-Host "실행 실패 : $Failed"

Write-Host "`n[추출 파일]"
Get-ChildItem $OutputDir -File |
    Select-Object Name, Length
```


- 추출된 dat 파일들을 HXD로 확인한다


- 추출된 파일의 확장자가 PNG 시그니쳐 89 50 4E 47 0D 0A 1A 0A가 맞는지 확인한다


- 추출된 파일의 확장자를 아래 스크립트 PNG로 일괄 변경한다

```c++
$OutputDir = "..\taskresult\task_result\png"

Get-ChildItem $OutputDir -File -Filter "*.dat" | ForEach-Object {

    $Bytes = [System.IO.File]::ReadAllBytes($_.FullName)

    if ($Bytes.Length -ge 8) {

        $Signature = [BitConverter]::ToString($Bytes[0..7])

        if ($Signature -eq "89-50-4E-47-0D-0A-1A-0A") {

            $NewName = [System.IO.Path]::ChangeExtension($_.FullName, ".png")

            Rename-Item -LiteralPath $_.FullName -NewName ([System.IO.Path]::GetFileName($NewName))

            Write-Host "[변경 완료] $($_.Name) -> $([System.IO.Path]::GetFileName($NewName))" -ForegroundColor Green
        }
    }
}
```


### 5.4 filescan.txt에서 SkypeC2AutoUpdate.exe 파일 검색


이전에 filescan한 결과 추출물에서 SkypeC2AutoUpdate.exe 파일을 찾고 offset을 확인한다.(0x000000007dbb69b0)


### 5.6 png 파일 검색 추출 및 확인

```c++
vol2 -f "..\memdump2.vmem" `
    --profile=Win7SP1x64 `
    dumpfiles `
    -Q 0x000000007dbb69b0 `
    -D "..\taskresult\task_result\"
```


`SkypeC2AutoUpdate.exe`의 두개의 객체가 확인

```txt
ImageSectionObject 0x7dbb69b0
DataSectionObject  0x7dbb69b0
```


두 파일 모두 PE 시그니쳐를 갖고 있는것을 확인할 수 있다.


### 5.7 Temp 폴더에 다운로드된 'avicap32.dll' 악성파일 검색

- 기존에 filescan 파일에서 Temp 관련 문자열들을 모두 추출하여 Temp.txt에 저장
- Notepad++ 에서 해당 파일을 열어 Temp' 폴더에 다운로드된 파일을 확인한다.

```c++
Select-String -Path $File -Pattern "Temp" > ".\Temp.txt"
```


### 5.8 'avicap32.dll' 악성 파일을 오프셋 기반으로 추출한다.

```c++
filescan.txt:12:0x00000000059f8bd0      9      0 R--r-d \Device\HarddiskVolume1\Users\PHILLI~1.PRI\AppData\Local\Temp\avicap32.dll
```

```c++
vol2 -f ".\memdump2.vmem" `
    --profile=Win7SP1x64 `
    dumpfiles `
    -Q 0x00000000059f8bd0 `
    -D ".\taskresult\task_result\"
```


추출된 두 파일을 HXD로 확인하여 PE시그니쳐를 확인한다.


바이러스 토탈에서 해당 파일들을 검사한다.


file.None.0xfffffa80037fd2e0.img


file.None.0xfffffa80035712a0.dat


# 6. PID 1364 상세 분석

pslist로 먼저 프로세스를 검색한다.


```c++
 vol2 -f ".\memdump2.vmem" `
     --profile=Win7SP1x64 `
     pslist |
     Select-String "1364"
```


pslist에서 검색이 됐다는것은 실제로 덤프시점에 활성화되어있는 프로세스라는 뜻이다.


### **7. DLL과 PID의 연관성 확인**

```c++
vol2 -f ".\memdump1.vmem" `
    --profile=Win7SP1x64 `
    dlllist -p 1364
```


| DLL | 역할 |
| --- | --- |
| SkypeC2AutoUpdate.exe | 분석 대상 실행 파일 |
| ntdll.dll | Windows NT 시스템 라이브러리 |
| wow64.dll | 32비트 프로세스 호환 환경 |
| wow64win.dll | WOW64 Windows API 처리 |
| wow64cpu.dll | WOW64 CPU 전환 처리 |


## 6. cmdline으로 실행한 명령 확인

`cmdline`은 프로세스 실행 시 사용된 명령행 정보를 확인한다.

```txt
vol2 -f ".\memdump2.vmem" `
    --profile=Win7SP1x64 `
    cmdline -p 1364
```


실행 파일이 사용자 프로필의 AppData\\Local\\Temp 경로에서 실행된 것으로 나타났다. 임시 디렉터리는 정상 설치·업데이트 프로그램도 사용할 수 있지만 악성코드가 실행 위치로 사용하는 경우도 있으므로 조사 가치가 있다. 파일 해시, 서명, PE 구조, 부모 프로세스, 네트워크 흔적을 추가로 확인해야 한다. 이름에 C2가 포함되어 있다는 이유만으로 명령제어 악성코드라고 단정할 수 없다.


### 6.1 pstree로 부모 프로세스 확인

```c++
vol2 -f ".\memdump2.vmem" `
     --profile=Win7SP1x64 `
     pstree
```


pstree로 확인해보면 1364의 부모 프로세스가 2528인것을 확인할 수 있다.

이제 이 2528에 대해서 조사한다.


### 6.2 pslist로 2528 프로세스가 실행중인지 확인

```c++
vol2 -f ".\memdump2.vmem" `
    --profile=Win7SP1x64 `
    pslist -p 2528
```


pslist로 2528을 검색해보면 나오지 않는다. 실행중이지 않다라는 뜻이다. psscan으로 흔적을 검사한다.


```c++
vol2 -f ".\memdump2.vmem" `
    --profile=Win7SP1x64 `
    psscan -p 2528
```


전체 결과에 PID 2528이 없다.

이것은 다음 가능성을 의미한다

- 부모 프로세스가 이미 종료됐을 가능성
- 부모 프로세스 객체가 메모리에서 발견되지 않았을 가능성
- 부모 PID가 재사용됐을 가능성


전체 메모리 전체에서 PID 2528을 참조하는 흔적을 찾아보자. handles를 2528로 검색해보면 한 결과가 출력되는데 이는 GUID에 2528이 포함된 문자열이다. **따라서 이 결과는 PID 2528의 핸들 정보가 아니다.**


## 7.3 malfind

`malfind`는 프로세스 메모리에서 코드 인젝션과 연관될 수 있는 의심 영역을 탐색한다.

```c++
vol2 -f ".\memdump2.vmem" --profile=Win7SP1x64 malfind
```

확인할 항목:

- 메모리 영역 시작 주소와 크기
- 메모리 보호 속성
- 실행 권한이 있는 비정상 영역 여부
- 영역의 실제 바이트 및 디스어셈블 결과
- 정상 모듈과의 연관성

현재 상세 출력이 확보되지 않았으므로 탐지 여부는 미확정이다. 의심 영역이 발견되더라도 JIT 컴파일 등 정상 동작일 가능성을 배제하기 위해 추가 검증이 필요하다.


- **SkypeC2AutoUpd**


두 영역 모두 실행 및 쓰기 권한이 있다.

# 8. 프로세스 및 메모리 추출

## 8.1 procdump

`procdump`는 메모리에 존재하는 프로세스 실행 이미지 영역을 추출한다.

확인된 결과:

```txt
Process(V)         ImageBase          Name                 Result
------------------ ------------------ -------------------- ------
0xfffffa8003ec7a70 0x0000000000400000 SkypeC2AutoUpd       OK: executable.1364.exe
```

추출 파일:

```txt
memory-output\procdump\executable.1364.exe
```

추출된 실행 파일은 별도 분석 환경에서 PE 헤더, 아키텍처, 섹션, Import Table, 문자열, 디지털 서명, 해시 등을 조사할 수 있다. 메모리에서 추출한 이미지가 디스크 원본과 완전히 동일하다고 가정해서는 안 된다.

## 8.2 memdump

```txt
# 실행 파일 추출
vol2 -f ".\memdump2.vmem" --profile=Win7SP1x64 procdump -p 1364 -D ".\taskresult
```

`memdump`는 지정한 프로세스의 가상 주소 공간을 파일로 추출한다.

추출된 프로세스 메모리는 문자열 검색, 코드 영역 분석, 메모리 내 데이터 확인, 인젝션 흔적 조사 등에 활용할 수 있다. 이번 대화에서는 memdump의 실제 추출 성공 로그가 확인되지 않았으므로 성공 여부는 결과 폴더와 상태 로그로 별도 확인해야 한다.


```txt
# ============================================================
# Memory Forensics - Built-in PowerShell Strings
# ASCII + Unicode(UTF-16LE)
# ============================================================

$Base = "D:\국비과정_김현제\04_정보보안\04_디지털 포렌식\04_침해사고 포렌식\02_메모리 분석\02_메모리 분석"

$Target = Join-Path $Base "taskresult\task_result"
$Out = Join-Path $Target "strings"

$Files = @(
    "file.None.0xfffffa80037fd2e0.img",
    "file.None.0xfffffa80035712a0.dat"
)

New-Item -ItemType Directory -Force -Path $Out | Out-Null

function Get-EmbeddedStrings {
    param(
        [byte[]]$Bytes,
        [ValidateSet("ASCII", "UNICODE")]
        [string]$EncodingType,
        [int]$MinLength = 4
    )

    if ($EncodingType -eq "ASCII") {
        $Encoding = [System.Text.Encoding]::ASCII
        $Pattern = "[\x20-\x7E]{$MinLength,}"
        $Text = $Encoding.GetString($Bytes)
    }
    else {
        $Encoding = [System.Text.Encoding]::Unicode
        $Text = $Encoding.GetString($Bytes)
        $Pattern = "[\x20-\x7E]{$MinLength,}"
    }

    if ($EncodingType -eq "ASCII") {
        return [regex]::Matches($Text, $Pattern) |
            ForEach-Object { $_.Value }
    }

    return [regex]::Matches($Text, $Pattern) |
        ForEach-Object { $_.Value }
}

foreach ($Name in $Files) {

    $Path = Join-Path $Target $Name

    if (!(Test-Path $Path)) {
        Write-Host "[SKIP] 파일 없음: $Name" -ForegroundColor Yellow
        continue
    }

    Write-Host "[INFO] 분석: $Name" -ForegroundColor Cyan

    [byte[]]$Bytes = [System.IO.File]::ReadAllBytes($Path)

    $Ascii = Get-EmbeddedStrings -Bytes $Bytes -EncodingType ASCII
    $Unicode = Get-EmbeddedStrings -Bytes $Bytes -EncodingType UNICODE

    $Prefix = Join-Path $Out $Name

    $Ascii | Out-File "$Prefix.ascii.txt" -Encoding utf8
    $Unicode | Out-File "$Prefix.unicode.txt" -Encoding utf8

    Write-Host "[OK] 크기: $($Bytes.Length) bytes"
    Write-Host "[OK] ASCII: $($Ascii.Count) strings"
    Write-Host "[OK] Unicode: $($Unicode.Count) strings"
}

Write-Host "`n[완료] 추출 결과: $Out" -ForegroundColor Green
```


strings로 파일 추출


```c++
NtShutdownSystem
RtlAdjustPrivilege
RtlZeroMemory
RtlDecompressBuffer
NTDLL.dll
GetFileSize
SetFilePointer
WriteFile
ReadFile
CreateFileW
lstrlenW
lstrcmpiW
lstrcatW
CloseHandle
lstrcpyW
lstrlenA
WideCharToMultiByte
MultiByteToWideChar
FindFirstFileW
FreeLibrary
CreateProcessW
VirtualFree
LoadLibraryW
GetBinaryTypeW
lstrcmpW
GetProcAddress
VirtualAlloc
FindClose
FindNextFileW
DeleteFileW
SetFileAttributesW
CreateThread
LoadLibraryA
VirtualProtect
ExitProcess
GetCommandLineW
GetEnvironmentVariableW
CreateMutexW
SetErrorMode
MoveFileExW
GetCurrentProcess
WaitForSingleObject
GetComputerNameW
SetEvent
GetModuleHandleW
GetTickCount
InitializeCriticalSection
OpenProcess
GetSystemDirectoryW
Sleep
GetVersionExW
LeaveCriticalSection
GetExitCodeProcess
lstrcpynW
GetFileAttributesW
IsBadWritePtr
TerminateProcess
GetModuleFileNameW
lstrcatA
GetLastError
SetLastError
lstrcmpiA
EnterCriticalSection
VirtualProtectEx
DisableThreadLibraryCalls
ResetEvent
Process32FirstW
CreateEventW
SetCurrentDirectoryW
GetModuleFileNameA
Process32NextW
CreateToolhelp32Snapshot
DeleteCriticalSection
WriteProcessMemory
ResumeThread
GetVolumeInformationW
lstrcpyA
VirtualQuery
GetThreadContext
HeapReAlloc
SetThreadContext
HeapAlloc
HeapFree
InterlockedCompareExchange
Thread32First
HeapDestroy
HeapCreate
Thread32Next
FlushInstructionCache
InterlockedExchange
OpenThread
GetCurrentThreadId
GetCurrentProcessId
SuspendThread
ExpandEnvironmentStringsW
KERNEL32.dll
wsprintfW
GetWindowThreadProcessId
CallWindowProcW
GetDlgCtrlID
EnableWindow
SendMessageW
FindWindowExW
SetWindowLongW
GetDlgItem
GetClassNameW
GetWindowTextW
GetWindowLongW
GetWindowTextA
CharLowerW
EnumWindows
GetClientRect
wsprintfA
WaitForInputIdle
USER32.dll
PathFindFileNameW
PathRemoveFileSpecW
PathAddBackslashW
PathFindFileNameA
SHLWAPI.dll
InternetOpenW
InternetCrackUrlW
InternetReadFile
InternetConnectW
HttpSendRequestW
InternetSetOptionW
HttpQueryInfoW
HttpOpenRequestW
InternetGetConnectedState
InternetCloseHandle
WININET.dll
GetUserNameW
RegDeleteValueW
RegOpenKeyExW
RegCloseKey
RegCreateKeyExW
RegQueryValueExW
RegSetValueExW
OpenProcessToken
GetTokenInformation
DuplicateToken
AllocateAndInitializeSid
FreeSid
CheckTokenMembership
CreateWellKnownSid
ADVAPI32.dll
SHGetSpecialFolderPathW
CommandLineToArgvW
SHELL32.dll
GetDeviceDriverBaseNameW
EnumDeviceDrivers
GetModuleFileNameExW
PSAPI.DLL
GetFileVersionInfoW
VerQueryValueW
GetFileVersionInfoSizeW
VERSION.dll
CoCreateInstance
CoUninitialize
CoInitialize
OLE32.dll
RtlUnwind
DecodePointer
GetCommandLineA
UnhandledExceptionFilter
SetUnhandledExceptionFilter
IsDebuggerPresent
EncodePointer
RaiseException
GetStdHandle
GetCPInfo
InterlockedIncrement
InterlockedDecrement
GetACP
GetOEMCP
IsValidCodePage
TlsAlloc
TlsGetValue
TlsSetValue
TlsFree
SetHandleCount
InitializeCriticalSectionAndSpinCount
GetFileType
GetStartupInfoW
FreeEnvironmentStringsW
GetEnvironmentStringsW
QueryPerformanceCounter
GetSystemTimeAsFileTime
GetStringTypeW
HeapSize
LCMapStringW
IsProcessorFeaturePresent
?f?U
avicap32.dll
AppCleanup
capCreateCaptureWindowA
capCreateCaptureWindowW
capGetDriverDescriptionA
capGetDriverDescriptionW
videoThunk32
.?AVbad_alloc@std@@
.?AVexception@std@@
.?AVtype_info@@
                          
abcdefghijklmnopqrstuvwxyz
ABCDEFGHIJKLMNOPQRSTUVWXYZ
                          
abcdefghijklmnopqrstuvwxyz
ABCDEFGHIJKLMNOPQRSTUVWXYZ
```

**Windows API 함수 목록을 보면 단순한 일반 응용프로그램보다는 프로세스 조작, 메모리 조작, 파일 처리, 네트워크 통신 기능을 함께 사용하는 실행 파일일 가능성이 높다.**

<table>
<tr>
<td>
프로세스 조작
</td>
<td>
`OpenProcess`, `WriteProcessMemory`, `CreateToolhelp32Snapshot`
</td>
<td>
다른 프로세스를 열고 메모리에 접근할 수 있음
</td>
</tr>
<tr>
<td>
스레드 조작
</td>
<td>
`CreateThread`, `SuspendThread`, `ResumeThread`, `GetThreadContext`, `SetThreadContext`
</td>
<td>
스레드 생성·중단·문맥 변경 가능
</td>
</tr>
<tr>
<td>
메모리 조작
</td>
<td>
`VirtualAlloc`, `VirtualProtect`, `VirtualProtectEx`, `VirtualQuery`
</td>
<td>
메모리 할당 및 실행 권한 변경 가능
</td>
</tr>
<tr>
<td>
DLL 로딩
</td>
<td>
`LoadLibraryW`, `GetProcAddress`, `FreeLibrary`
</td>
<td>
DLL 동적 로딩 및 함수 주소 확인
</td>
</tr>
<tr>
<td>
파일 조작
</td>
<td>
`CreateFileW`, `WriteFile`, `ReadFile`, `DeleteFileW`, `MoveFileExW`
</td>
<td>
파일 생성·읽기·쓰기·삭제·이동
</td>
</tr>
<tr>
<td>
네트워크 통신
</td>
<td>
`InternetOpenW`, `InternetConnectW`, `HttpOpenRequestW`, `HttpSendRequestW`, `InternetReadFile`
</td>
<td>
WinINet 기반 HTTP 통신
</td>
</tr>
<tr>
<td>
레지스트리 조작
</td>
<td>
`RegOpenKeyExW`, `RegCreateKeyExW`, `RegSetValueExW`, `RegDeleteValueW`
</td>
<td>
레지스트리 조회·생성·수정·삭제
</td>
</tr>
<tr>
<td>
권한 조작
</td>
<td>
`RtlAdjustPrivilege`, `OpenProcessToken`, `DuplicateToken`
</td>
<td>
권한 조정 및 토큰 관련 작업
</td>
</tr>
<tr>
<td>
프로세스 종료
</td>
<td>
`TerminateProcess`, `ExitProcess`
</td>
<td></td>
</tr>
</table>


**프로세스 인젝션과 유사한 동작에 사용될 수 있는 API 조합**

```c++
OpenProcess
VirtualAlloc
WriteProcessMemory
VirtualProtectEx
GetThreadContext
SetThreadContext
SuspendThread
ResumeThread
FlushInstructionCache
CreateRemoteThread
```


 `OpenProcess`, `WriteProcessMemory`, `VirtualProtectEx`, `GetThreadContext`, `SetThreadContext`, `SuspendThread`, `ResumeThread`가 함께 존재한다는 점은 다른 프로세스의 메모리와 스레드 문맥을 조작하는 기능을 조사할 근거가 된다.


- 네트워크 통신

```c++
InternetOpenW
InternetConnectW
HttpOpenRequestW
HttpSendRequestW
InternetReadFile
InternetCrackUrlW
HttpQueryInfoW
```

Windows의 `WININET.dll`을 이용하는 HTTP 통신 기능입니다.

파일 다운로드, 원격 서버와의 통신, HTTP 요청 및 응답 수신 등에 활용될 수 있다.


**웹캠 관련 기능**

```txt
avicap32.dll
capCreateCaptureWindowA
capCreateCaptureWindowW
capGetDriverDescriptionA
capGetDriverDescriptionW
```

이 부분은 별도로 주목할 필요가 있습니다.

`AVICap` API는 Windows의 영상 캡처 기능과 관련됩니다.

- `capGetDriverDescriptionA/W`: 설치된 영상 캡처 드라이버 정보 조회
- `capCreateCaptureWindowA/W`: 영상 캡처 윈도우 생성

따라서 웹캠이나 영상 캡처 장치를 사용하는 기능이 포함되었을 가능성이 있다.

## 9. 최종 분석 결과


 본 메모리 이미지에서는 임시 디렉터리에서 실행된 `SkypeC2AutoUpd` 프로세스, 비정상 DLL 매핑 가능성, 실행 및 쓰기 권한을 가진 메모리 영역, 프로세스 조작 및 네트워크 통신 관련 API 등 복수의 침해 의심 정황이 확인되었다. 이러한 정황은 악성코드 또는 원격 제어 기능을 가진 프로그램의 존재 가능성을 뒷받침하지만, 현재 증거만으로 악성코드 감염이나 실제 정보 유출, C2 통신 및 프로세스 인젝션이 발생했다고 확정할 수는 없다. 따라서 추출 실행 파일과 메모리 영역에 대한 후속 정적·동적 분석을 통해 최종 판정을 진행하는 것이 타당하다.


## 10 주요 조사 대상: SkypeC2AutoUpd

현재까지 확인된 사실:

| 항목 | 값 |
| --- | --- |
| 프로세스 이름 | SkypeC2AutoUpd |
| PID | 1364 |
| PPID | 2528 |
| 실행 경로 | `C:\Users\PHILLI~1.PRI\AppData\Local\Temp\SkypeC2AutoUpdate.exe` |
| Image Base | `0x0000000000400000` |
| Image Size | `0x94f000` |
| 추출 파일 | `memory-output\procdump\executable.1364.exe` |

이 프로세스는 사용자 Temp 경로에서 실행됐고, 부모 PID 2528은 현재 확인한 프로세스 목록에서 발견되지 않았다. WOW64 관련 모듈도 확인됐다.

이는 추가 조사가 필요한 정황이지만 현재 정보만으로 악성코드 또는 C2 통신을 수행하는 프로세스라고 확정할 수 없다.

### **프로세스 인젝션 및 메모리 조작 관련 함수**

| 함수 | 주요 기능 | 의심되는 악용 가능성 |
| --- | --- | --- |
| `OpenProcess` | 다른 프로세스 핸들 획득 | 대상 프로세스 접근 |
| `WriteProcessMemory` | 다른 프로세스 메모리에 데이터 기록 | 코드 또는 데이터 인젝션 |
| `VirtualAlloc` | 가상 메모리 할당 | 실행 코드 적재 |
| `VirtualProtect` | 메모리 보호 속성 변경 | 메모리 실행 권한 부여 |
| `VirtualProtectEx` | 다른 프로세스 메모리 보호 속성 변경 | 원격 프로세스 코드 실행 준비 |
| `VirtualQuery` | 가상 메모리 영역 정보 조회 | 메모리 구조 및 영역 조사 |
| `GetThreadContext` | 스레드 실행 문맥 조회 | 스레드 레지스터 정보 확인 |
| `SetThreadContext` | 스레드 실행 문맥 변경 | 실행 흐름 변경 |
| `SuspendThread` | 스레드 일시 중단 | 실행 흐름 조작 |
| `ResumeThread` | 스레드 재개 | 변경된 실행 흐름 재개 |
| `OpenThread` | 스레드 핸들 획득 | 다른 스레드 접근 |
| `FlushInstructionCache` | 명령어 캐시 동기화 | 변경된 코드 실행 준비 |

### **프로세스 및 스레드 제어 관련 함수**

| 함수 | 주요 기능 | 의심되는 악용 가능성 |
| --- | --- | --- |
| `CreateProcessW` | 새 프로세스 생성 | 별도 프로세스 실행 |
| `CreateThread` | 스레드 생성 | 별도 실행 흐름 구성 |
| `TerminateProcess` | 프로세스 강제 종료 | 보안 도구 또는 다른 프로세스 종료 가능성 |
| `CreateToolhelp32Snapshot` | 프로세스·스레드 목록 스냅샷 생성 | 실행 중인 프로세스 조사 |
| `Process32FirstW` | 프로세스 목록 첫 항목 조회 | 프로세스 열거 |
| `Process32NextW` | 다음 프로세스 조회 | 프로세스 열거 |
| `Thread32First` | 스레드 목록 첫 항목 조회 | 스레드 열거 |
| `Thread32Next` | 다음 스레드 조회 | 스레드 열거 |

### **외부 통신 및 데이터 수신 관련 함수**

네트워크 행위 조사

| 함수 | 주요 기능 | 의심되는 악용 가능성 |
| --- | --- | --- |
| `InternetOpenW` | WinINet 세션 초기화 | 외부 통신 준비 |
| `InternetConnectW` | 서버 연결 | 외부 서버 접속 |
| `HttpOpenRequestW` | HTTP 요청 생성 | 원격 서버 요청 |
| `HttpSendRequestW` | HTTP 요청 전송 | 데이터 전송 |
| `InternetReadFile` | 인터넷 응답 데이터 읽기 | 원격 데이터 수신 |
| `InternetCrackUrlW` | URL 구성 요소 분석 | 접속 주소 처리 |
| `HttpQueryInfoW` | HTTP 응답 헤더 조회 | 서버 응답 정보 확인 |
| `InternetGetConnectedState` | 인터넷 연결 상태 확인 | 통신 가능 여부 확인 |

### **권한 및 보안 설정 조작 관련 함수**

| 함수 | 주요 기능 | 의심되는 악용 가능성 |
| --- | --- | --- |
| `RtlAdjustPrivilege` | NT 권한 조정 | 시스템 권한 관련 작업 |
| `OpenProcessToken` | 프로세스 액세스 토큰 획득 | 권한 정보 접근 |
| `GetTokenInformation` | 토큰 정보 조회 | 사용자 및 권한 확인 |
| `DuplicateToken` | 액세스 토큰 복제 | 토큰 기반 권한 가장 가능성 |
| `AllocateAndInitializeSid` | SID 생성 및 초기화 | 보안 식별자 처리 |
| `CheckTokenMembership` | 토큰의 그룹 소속 확인 | 관리자 등 권한 확인 |
| `CreateWellKnownSid` | 잘 알려진 SID 생성 | 권한 및 그룹 확인 |

### **파일 및 레지스트리 조작 관련 함수**

| 함수 | 주요 기능 | 의심되는 악용 가능성 |
| --- | --- | --- |
| `CreateFileW` | 파일 생성 및 열기 | 파일 생성·접근 |
| `WriteFile` | 파일 쓰기 | 파일 생성 및 데이터 기록 |
| `ReadFile` | 파일 읽기 | 파일 내용 수집 |
| `DeleteFileW` | 파일 삭제 | 흔적 삭제 가능성 |
| `MoveFileExW` | 파일 이동 및 이름 변경 | 파일 은닉·교체 가능성 |
| `SetFileAttributesW` | 파일 속성 변경 | 숨김 속성 설정 가능성 |
| `RegCreateKeyExW` | 레지스트리 키 생성 | 자동 실행 설정 가능성 |
| `RegSetValueExW` | 레지스트리 값 설정 | 지속성 확보 가능성 |
| `RegDeleteValueW` | 레지스트리 값 삭제 | 설정 및 흔적 제거 가능성 |
| `RegOpenKeyExW` | 레지스트리 키 열기 | 시스템 설정 접근 |
| `RegQueryValueExW` | 레지스트리 값 조회 | 시스템 설정 정보 수집 |

### **웹캠 및 영상 캡처 관련 함수**

개인정보 접근 가능성

| 함수 | 주요 기능 | 의심되는 악용 가능성 |
| --- | --- | --- |
| `capCreateCaptureWindowA` | 영상 캡처 윈도우 생성 | 영상 캡처 기능 |
| `capCreateCaptureWindowW` | 영상 캡처 윈도우 생성 | 영상 캡처 기능 |
| `capGetDriverDescriptionA` | 캡처 드라이버 정보 조회 | 영상 장치 확인 |
| `capGetDriverDescriptionW` | 캡처 드라이버 정보 조회 | 영상 장치 확인 |
| `GetDeviceDriverBaseNameW` | 장치 드라이버 이름 조회 | 드라이버 정보 확인 |
| `EnumDeviceDrivers` | 로드된 장치 드라이버 열거 | 시스템 드라이버 조사 |

# 11. 실습 핵심 정리

1. 메모리 이미지의 운영체제 정보는 실습 자료에 기재된 값과 다를 수 있으므로 실제 이미지의 구조를 먼저 확인해야 한다.
2. `pslist`와 `psscan`은 서로 다른 방식으로 프로세스를 검색하므로 결과를 비교해야 한다.
3. `pstree`와 `cmdline`은 프로세스 실행 관계와 실행 경로를 파악하는 데 유용하다.
4. `dlllist`와 `ldrmodules`는 모듈 로딩 상태를 교차 확인하는 데 활용한다.
5. `malfind`는 의심 메모리 영역을 탐색하지만 단독으로 악성 여부를 확정하지 않는다.
6. `procdump`는 프로세스 실행 이미지를, `memdump`는 프로세스 가상 주소 공간을 추출하는 데 활용한다.
7. 플러그인 오류는 운영체제 프로파일 지원 여부와 의존 라이브러리를 구분해 해석해야 한다.
8. PowerShell 자동화는 명령 실행과 결과 저장을 표준화하지만, stderr를 버리면 오류 원문을 확인할 수 없다는 한계가 있다.

**최종 정리:** 이번 실습에서는 Volatility 2.4와 Python 2.7 환경을 구성하고, Windows x64 메모리 이미지의 프로파일을 검증한 뒤 프로세스와 모듈 정보를 분석했다. PID 1364의 실행 경로와 WOW64 모듈을 확인하고 프로세스 실행 이미지를 추출했다. 악성 여부는 아직 확정하지 않았으며, 추출 파일과 추가 메모리 분석 결과를 바탕으로 후속 검증이 필요하다.

## 12. 참고 자료

- [알약 블로그 — BackDoor.TeamViewerENT.1](https://blog.alyac.co.kr/761)
- [Volatility Foundation — Volatility 2 Documentation](https://github.com/volatilityfoundation/volatility/wiki)
