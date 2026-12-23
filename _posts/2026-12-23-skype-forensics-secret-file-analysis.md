---
layout: post
title: "암호 및 메일 분석 실습-1 — Skype 메신저를 통한 기밀 정보 수집"
date: 2026-12-23
permalink: /2026/12/23/skype-forensics-secret-file-analysis.html
categories: ["cyber-security", "OS"]
tags: ["Digital Forensics", "Skype", "Windows Forensics", "FTK Imager", "Thumbnail Cache"]
notion_source: "https://app.notion.com/p/43faa16a5aa4814fa3e9d8daddfb093c"
---

> Notion 실습 원문의 분석 순서와 첨부 이미지를 유지해 정리했다. 원본 HEX 데이터의 FILETIME 오프셋과 변환 결과는 원시 바이트를 기준으로 재검산해 바로잡았다. 확인되지 않은 내용은 추정으로 구분한다.

## 실습 개요

이번 실습에서는 디스크 이미지 <code>Skype.E01</code>을 분석하여 이메일이 아닌 Skype 메신저를 통해 전달된 기밀 정보를 추적한다. 휴지통에 남아 있는 삭제 메타데이터와 Skype 데이터베이스를 복구하고, 파일 전송 기록 및 Windows 썸네일 캐시를 교차 분석한다.

분석 흐름은 <b>삭제된 Skype 데이터베이스 확인 → 데이터베이스 복구 → 대화 및 파일 다운로드 기록 분석 → 다운로드 파일 경로 확인 → Thumbnail Cache 분석</b> 순서다.

### 분석 환경

| 구분 | 내용 |
| --- | --- |
| 분석 이미지 | <code>Skype.E01</code> |
| 발신자 | John |
| 수신자 | Charlotte |
| 이미지 분석 | AccessData FTK Imager |
| Skype 기록 분석 | SkypeLogView |
| 썸네일 분석 | ThumbCache Viewer |
| 시간 정보 확인 | Time DCode |

### 주요 분석 대상

| 아티팩트 | 분석 목적 |
| --- | --- |
| <code>$INS7GYR.db</code> | 삭제된 파일의 원본 경로, 파일 크기, 삭제 시간 확인 |
| <code>$RNS7GYR.db</code> | 삭제된 Skype 데이터베이스의 실제 데이터 확보 |
| <code>main.db</code> | Skype 대화 및 파일 전송 기록 분석 |
| <code>Details.docx</code> | Skype를 통해 수신한 문서 확인 |
| <code>thumbcache_*.db</code> | 문서 미리보기 이미지 및 내용 확인 |

---

## 1. Skype.E01 디스크 이미지 열기

### 1.1 FTK Imager로 이미지 파일 불러오기

1. AccessData FTK Imager를 실행한다.
2. <code>File → Add Evidence Item</code>을 선택한다.
3. Evidence Type에서 <code>Image File</code>을 선택한다.
4. 분석 대상인 <code>Skype.E01</code>을 지정한다.
5. 이미지가 마운트되면 디렉터리 구조를 확인한다.

<p />

![FTK Imager에서 Skype.E01을 불러온 화면](/assets/images/posts/2026-12-23-skype-forensics/01-ftk-open.png)

<b>\[사진 1 — FTK Imager에서 Skype.E01을 불러온 화면\]</b>

### 1.2 주요 사용자 디렉터리 확인

다음 위치를 중심으로 확인한다.

- <code>Recycle.Bin</code>
- <code>Users → Charlotte → Downloads</code>
- <code>Users → Charlotte → AppData → Roaming</code>

<p />

![Recycle.Bin 디렉터리](/assets/images/posts/2026-12-23-skype-forensics/02-recycle-bin.png)

<b>\[사진 2 — Recycle.Bin 디렉터리 확인\]</b>

<p />

![Charlotte의 Downloads 디렉터리](/assets/images/posts/2026-12-23-skype-forensics/03-downloads.png)

<b>\[사진 3 — Charlotte의 Downloads 디렉터리 확인\]</b>

<p />

![Charlotte의 AppData Roaming 디렉터리](/assets/images/posts/2026-12-23-skype-forensics/04-skype-roaming.png)

<b>\[사진 4 — Charlotte의 AppData → Roaming 디렉터리 확인\]</b>

<code>AppData\Roaming</code>은 Skype 사용자 데이터가 저장되는 위치이므로 이후 데이터베이스 분석의 주요 대상이다.

---

## 2. 휴지통 분석 및 삭제된 Skype 데이터베이스 확인

### 2.1 휴지통의 $I / $R 파일

Windows 휴지통에는 삭제된 항목과 관련된 메타데이터 및 실제 데이터가 남을 수 있다. 일반적으로 다음과 같이 구분한다.

- <code>$I</code> 파일: 삭제된 파일의 원본 경로, 파일 크기, 삭제 시간 등의 메타데이터
- <code>$R</code> 파일: 삭제된 파일의 실제 데이터

이번 실습에서는 다음 파일을 확인한다.

- <code>$INS7GYR.db</code>
- <code>$RNS7GYR.db</code>

<p />

![휴지통의 $I 및 $R 파일](/assets/images/posts/2026-12-23-skype-forensics/05-recycle-i-r-files.png)

<b>\[사진 5 — FTK Imager에서 </b><b>$INS7GYR.db와 $</b><b>RNS7GYR.db를 확인한 화면\]</b>

### 2.2 \$INS7GYR.db 메타데이터 분석

<code>$INS7GYR.db</code>를 확인하여 삭제된 파일의 다음 정보를 기록한다.

![$INS7GYR.db 메타데이터](/assets/images/posts/2026-12-23-skype-forensics/06-i-metadata.png)

<br /><b>\[사진 6 — \$INS7GYR.db 메타데이터 확인 화면\]</b>

- <b>파일 크기:</b> <code>00 F0 08 00 00 00 00 00</code> (리틀 엔디안 <code>0x0008F000</code>) → <b>585,728 bytes</b> (약 572 KB)
- <b>삭제 시각 (UTC):</b> <code>90 15 B9 BA 61 5C D1 01</code> (FILETIME <code>0x01D15C61BAB91590</code>) → <b>2016-01-31 19:58:18.473 UTC</b>
- <b>삭제 시각 (KST, UTC+9):</b> <b>2016-02-01 04:58:18.473 KST</b>
- <b>원본 경로:</b> <code>C:\Users\Charlotte\AppData\Roaming\Skype\live#3acharlotte.may1989\main.db</code>

<p />

- <b>파일 크기:</b> FTK Imager에서 <code>$INS7GYR.db</code>를 선택해 <b>Properties</b>의 Size를 보거나, 추출한 <code>$R</code> 파일(<code>main.db</code>)의 실제 바이트 크기를 확인합니다.
- <b>삭제 시각:</b> Windows 휴지통 `$I` v1 구조에서 파일 크기는 오프셋 `0x08`부터 8바이트, 삭제 시각(FILETIME)은 오프셋 `0x10`부터 8바이트다. 해당 8바이트를 복사해 **Time DCode**에서 UTC 기준으로 변환한다. `$I` 버전이 다르면 구조와 오프셋을 먼저 확인해야 한다.

<p />

> <code>$I</code> 메타데이터를 통해 <code>C:\Users\Charlotte\AppData\Roaming\Skype\live#3acharlotte.may1989\main.db</code>가 휴지통으로 삭제되었음을 확인했으며, 대응되는 <code>$R</code> 파일을 <code>main.db</code>로 복원·분석해 <code>Details.docx</code> 다운로드 이력(Record 617)과 썸네일 캐시(<code>thumbcache_256.db</code>) 증거로 연결할 수 있습니다.

<p />

실습 이미지의 `$I` 메타데이터에서 확인한 원본 경로는 다음과 같다.

```txt
C:\Users\Charlotte\AppData\Roaming\Skype\live#3acharlotte.may1989\
```

이 경로를 통해 삭제된 파일이 Charlotte의 Skype 사용자 프로필과 관련된 데이터임을 파악할 수 있다.

<p />

**[사진 7 — Time DCode에서 FILETIME을 변환한 화면을 여기에 첨부]**

원본 HEX 값 `90 15 B9 BA 61 5C D1 01`을 little-endian FILETIME으로 해석하면 UTC 기준 `2016-01-31 19:58:18.473`이며, 한국 표준시(KST)로는 `2016-02-01 04:58:18.473`이다. 원문에 기재된 날짜와 차이가 있으므로 HEX 원본값을 기준으로 정정했다.

### 2.3 원본 경로에서 파일 존재 여부 확인

FTK Imager에서 메타데이터에 기록된 원본 경로로 이동하여 해당 파일이 현재 위치에 존재하는지 확인한다.

원본 경로에 파일이 보이지 않더라도 휴지통의 <code>$R</code> 파일에 실제 데이터가 남아 있을 수 있으므로 다음 단계에서 별도로 추출한다.

---

## 3. 삭제된 Skype 데이터베이스 복구

### 3.1 \$RNS7GYR.db 추출

FTK Imager에서 <code>$RNS7GYR.db</code>를 선택하고 파일 추출 기능을 이용해 <code>추출물</code> 폴더에 저장한다.

![$RNS7GYR.db 추출 과정](/assets/images/posts/2026-12-23-skype-forensics/08-r-file-extract.png)

<b>\[사진 8 — \$RNS7GYR.db 파일 추출 과정\]</b>

추출한 파일의 이름을 다음과 같이 변경한다.

- 추출 파일명: <code>$RNS7GYR.db</code>
- 분석용 파일명: <code>main.db</code>

**[사진 9 — 추출한 파일을 main.db로 변경한 화면을 여기에 첨부]**

<b>\[사진 9 — 추출한 파일을 main.db로 변경한 화면\]</b>

<code>main.db</code>는 Skype 사용자 데이터베이스다. 이후 SkypeLogView를 이용해 대화 기록과 파일 전송 관련 정보를 확인한다.

---

## 4. Skype 대화 및 파일 다운로드 기록 분석

### 4.1 SkypeLogView로 main.db 열기

SkypeLogView를 실행하고 추출한 <code>main.db</code> 파일을 불러온다.

분석 화면에서 다음 항목을 중심으로 확인한다.

<ul>
<li>
대화 참여자
</li>
<li>
대화 내용
</li>
<li>
대화 시각
</li>
<li>
파일 전송 및 다운로드 기록
</li>
<li>
파일명과 저장 경로
</li>
<li></li>
</ul>

![SkypeLogView에서 main.db를 불러온 화면](/assets/images/posts/2026-12-23-skype-forensics/10-skype-logview-main-db.png)

<b>\[사진 10 — SkypeLogView에서 main.db를 불러온 화면\]</b>

### 4.2 Skype Log view로 Record Number 617 확인

![Record Number 617](/assets/images/posts/2026-12-23-skype-forensics/11-record-617.png)

<b>\[사진 11 — SkypeLogView에서 Record Number 617을 찾은 화면\]</b>

<p />

분석 결과에서 <code>Record Number 617</code>을 찾는다. 해당 레코드에서 파일 다운로드 기록을 확인할 수 있다.

<p />

<p />

![Record Number 617 상세 정보](/assets/images/posts/2026-12-23-skype-forensics/12-record-617-details.png)

<p />

<b>\[사진 12 — Record Number 617 상세 정보와 Filename 확인 화면\]</b>

해당 레코드를 더블 클릭하여 상세 정보를 열고 <code>Filename</code> 항목을 확인한다.

확인된 저장 경로:

```txt
C:\Users\Charlotte\AppData\Roaming\Skype\My Skype Received Files\Details.docx
```

<p />

이 기록을 통해 Charlotte의 Skype 프로필에서 <code>Details.docx</code>라는 파일의 다운로드 흔적과 저장 경로를 확인할 수 있다.

---

## 5. Details.docx 파일 존재 여부 확인

### 5.1 FTK Imager에서 다운로드 경로 확인

**[사진 13 — My Skype Received Files 경로 확인 화면을 여기에 첨부]**

SkypeLogView에서 확인한 경로를 기준으로 FTK Imager에서 다음 디렉터리로 이동한다.

```txt
Users
└── Charlotte
    └── AppData
        └── Roaming
            └── Skype
                └── My Skype Received Files
                    └── Details.docx
```

<b>\[사진 13 — My Skype Received Files 디렉터리 확인\]</b>

<p />

![Details.docx 저장 경로](/assets/images/posts/2026-12-23-skype-forensics/14-details-docx-path.png)

<b>\[사진 14 — Details.docx 파일 존재 여부 확인\]</b>

<p />

해당 경로에서 Details.docx가 현재 존재하지 않는 것을 확인할 수 있다. 다만 파일이 보이지 않는다는 사실만으로 사용자가 직접 삭제했다고 단정할 수는 없다. Skype 다운로드 기록과 휴지통 메타데이터, Thumbnail Cache를 함께 비교해 삭제 및 잔존 흔적을 판단한다.

---

## 6. Windows Thumbnail Cache 파일 수집

### 6.1 Thumbnail Cache 개념

Windows 탐색기는 이미지나 문서의 미리보기 화면을 빠르게 표시하기 위해 썸네일 캐시를 생성한다. 원본 파일이 삭제되거나 현재 접근할 수 없는 상황에서도 캐시 데이터가 남아 있을 수 있으므로 과거 파일의 시각적 내용을 확인하는 단서로 활용할 수 있다.

### 6.2 Thumbnail Cache 저장 경로

FTK Imager에서 다음 경로로 이동한다.

```txt
Users
└── Charlotte
    └── AppData
        └── Local
            └── Microsoft
                └── Windows
                    └── Explorer
```

![Windows Explorer의 Thumbnail Cache 디렉터리](/assets/images/posts/2026-12-23-skype-forensics/15-thumbnail-cache-dir.png)

<b>\[사진 15 — Windows Explorer 디렉터리의 Thumbnail Cache 파일 확인\]</b>

### 6.3 캐시 파일 추출

다음 네 개 파일을 <code>실습-1</code> 폴더에 추출한다.

![Thumbnail Cache 파일 추출](/assets/images/posts/2026-12-23-skype-forensics/16-thumbnail-cache-extract.png)

- <code>thumbcache_256.db</code>
- <code>thumbcache_32.db</code>
- <code>thumbcache_48.db</code>
- <code>thumbcache_96.db</code>

<b>\[사진 16 — 네 개의 thumbcache 파일 추출 화면\]</b>

파일명의 숫자는 썸네일 크기와 관련된다. 여러 크기의 캐시를 함께 확보해 원하는 문서 미리보기가 포함되어 있는지 확인한다.

---

## 7. ThumbCache Viewer로 Details.docx 미리보기 확인

### 7.1 캐시 데이터베이스 열기

**[사진 17 — ThumbCache Viewer에서 캐시 파일을 불러온 화면을 여기에 첨부]**

ThumbCache Viewer를 실행하고 추출한 네 개의 캐시 파일을 각각 불러온다.

<p />

각 데이터베이스의 항목을 확인하면서 <code>Details.docx</code>와 관련된 썸네일을 찾는다.

### 7.2 thumbcache\_256.db 분석

<code>thumbcache_256.db</code>의 내부 항목에서 <code>Details.docx</code>와 관련된 미리보기 이미지를 확인한다.

![thumbcache_256.db 내부 목록](/assets/images/posts/2026-12-23-skype-forensics/18-thumbcache-256-list.png)

<b>\[사진 18 — thumbcache\_256.db 내부 썸네일 목록\]</b>

<p />

![Details.docx 썸네일 미리보기](/assets/images/posts/2026-12-23-skype-forensics/19-details-docx-thumbnail.png)

<b>\[사진 19 — Details.docx와 관련된 썸네일 미리보기\]</b>

미리보기 이미지에서 확인할 수 있는 문서의 제목, 본문 및 기타 시각적 정보를 기록한다. 실제 문서에서 확인한 내용과 썸네일 이미지에서 추정한 내용은 구분해서 작성한다.

> 분석 시 유의사항: 썸네일 캐시는 원본 DOCX 전체를 복구한 결과가 아니다. 캐시에 저장된 미리보기 이미지의 범위만 확인할 수 있으며, 모든 페이지와 전체 텍스트가 보존된다고 단정할 수 없다.

---

## 8. 종합 분석 결과

이번 실습에서는 휴지통 메타데이터, Skype 데이터베이스, 파일 다운로드 기록, Windows Thumbnail Cache를 연결하여 이메일이 아닌 메신저를 통한 파일 수신 흔적을 추적했다.

| 순서 | 분석 대상 | 확인 내용 |
| --- | --- | --- |
| 1 | <code>Skype.E01</code> | Charlotte 사용자 디렉터리 확인 |
| 2 | <code>$INS7GYR.db</code> | 삭제된 파일의 원본 경로, 크기, 삭제 시간 확인 |
| 3 | <code>$RNS7GYR.db</code> | 삭제된 Skype 데이터베이스 데이터 확보 |
| 4 | <code>main.db</code> | Skype 대화 및 파일 다운로드 기록 분석 |
| 5 | Record Number 617 | <code>Details.docx</code> 다운로드 기록 및 저장 경로 확인 |
| 6 | <code>My Skype Received Files</code> | 다운로드 파일의 존재 여부 확인 |
| 7 | <code>thumbcache_*.db</code> | Windows 썸네일 캐시 확보 |
| 8 | <code>thumbcache_256.db</code> | <code>Details.docx</code> 관련 미리보기 확인 |

### 8.1 증거 연결 관계

이번 분석에서 확인한 핵심적인 증거 연결은 다음과 같다.

1. <b>삭제 흔적:</b> 휴지통의 <code>$INS7GYR.db</code>에서 삭제된 데이터베이스의 원본 경로와 메타데이터를 확인했다.
2. <b>데이터베이스 복구:</b> <code>$RNS7GYR.db</code>를 추출해 <code>main.db</code>로 확보했다.
3. <b>메신저 행위 확인:</b> SkypeLogView에서 대화 및 파일 전송 기록을 확인했다.
4. <b>파일 수신 확인:</b> Record Number 617에서 <code>Details.docx</code>의 다운로드 기록과 저장 경로를 확인했다.
5. <b>잔존 데이터 분석:</b> Thumbnail Cache에서 문서의 미리보기 이미지를 확인했다.

### 8.2 핵심 분석 포인트

디지털 포렌식에서는 하나의 아티팩트만으로 사용자 행위를 단정하기 어렵다. 서로 다른 위치에 남아 있는 데이터를 교차 분석하면 파일의 생성·삭제·전송·열람과 관련된 정황을 더 구체적으로 재구성할 수 있다.

이번 실습의 핵심은 다음 네 가지 데이터를 연결하는 것이다.

```txt
휴지통 메타데이터
    ↓
복구한 Skype main.db
    ↓
Record Number 617 — Details.docx 다운로드 기록
    ↓
Windows Thumbnail Cache — 문서 미리보기
```

원본 파일이 없거나 직접 열람할 수 없는 경우에도 메신저 데이터베이스와 운영체제 캐시가 중요한 분석 단서가 될 수 있음을 확인했다.

### 8.3 분석 결과 기록 시 주의사항

- 원본 이미지와 추출 파일의 무결성을 유지하고 분석용 사본을 사용한다.
- 삭제 시간과 Skype 기록 시간의 시간대 및 시간 형식을 확인한다.
- <code>$I</code> 파일의 메타데이터, Skype 데이터베이스 레코드, 파일시스템 정보를 서로 비교한다.
- 썸네일에서 확인한 내용은 원본 문서 전체를 복구한 결과와 구분한다.
- 확인하지 않은 대화 내용이나 문서 내용은 분석 결과로 단정하지 않는다.
- 분석 도구 버전, 추출 경로, 파일 해시값 및 분석 시각을 기록한다.

---

## 9. 사진 첨부 목록

아래 위치에 실습 화면을 순서대로 첨부한다.

| 번호 | 첨부할 화면 |
| --- | --- |
| 1 | FTK Imager에서 Skype.E01 열기 |
| 2 | Recycle.Bin 디렉터리 |
| 3 | Charlotte Downloads 디렉터리 |
| 4 | Charlotte AppData\\Roaming 디렉터리 |
| 5 | $INS7GYR.db / $RNS7GYR.db 확인 |
| 6 | \$INS7GYR.db 메타데이터 |
| 7 | Time DCode 시간 변환 |
| 8 | \$RNS7GYR.db 추출 |
| 9 | main.db 이름 변경 |
| 10 | SkypeLogView에서 main.db 열기 |
| 11 | Record Number 617 |
| 12 | Record Number 617 상세 정보 |
| 13 | My Skype Received Files 경로 |
| 14 | Details.docx 확인 |
| 15 | Explorer 디렉터리의 thumbcache 파일 |
| 16 | thumbcache 파일 추출 |
| 17 | ThumbCache Viewer 실행 화면 |
| 18 | thumbcache\_256.db 내부 항목 |
| 19 | Details.docx 미리보기 |

<i>각 사진은 해당 절차의 설명 바로 아래에 배치한다.</i>

---

원문: [Notion — 암호 및 메일 분석 실습-1](https://app.notion.com/p/43faa16a5aa4814fa3e9d8daddfb093c)
