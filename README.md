# 개역한글 성경 추출 프로젝트 (2026-04-10)

대한성서공회 웹사이트(bskorea.or.kr)에서 개역한글 성경 66권 전체(1189장)를 추출하여 텍스트 파일로 정리하고, macOS 메모 앱에 자동 입력하는 프로젝트입니다.

## 구성

```
├── README.md
├── scripts/
│   ├── 01_extract_bible.py      # 성경 전체 추출 스크립트 (메인)
│   ├── 02_import_to_notes.scpt  # macOS 메모 앱 자동 입력 AppleScript
│   └── config.py                # 66권 목록 및 설정
├── output/
│   ├── 01_창세기.txt ~ 66_요한계시록.txt  # 66권 텍스트 파일
│   ├── 구약/                    # 구약 39권 사본
│   └── 신약/                    # 신약 27권 사본
└── docs/
    └── NOTES.md                 # 작업 중 발견한 이슈 및 해결법
```

## 사용법

### 1단계: 성경 추출

```bash
# 전체 66권 추출 (약 10~15분 소요)
python3 scripts/01_extract_bible.py

# 특정 범위만 추출 (예: 1~13권)
python3 scripts/01_extract_bible.py 1 13
```

### 2단계: macOS 메모 앱에 입력

```bash
# AppleScript 실행 (메모 앱에 말씀 > 개역한글 > 개역한글_0410 폴더 필요)
osascript scripts/02_import_to_notes.scpt
```

## 기술 스택

- Python 3 (urllib, ssl, re) - 웹 스크래핑
- AppleScript - macOS 메모 앱 자동화
- 대한성서공회 API: https://www.bskorea.or.kr/bible/korbibReadpage.php

## 핵심 파싱 로직

### URL 패턴
```
https://www.bskorea.or.kr/bible/korbibReadpage.php?version=HAN&book={코드}&chap={장번호}&sec=1
```

### HTML 추출 위치
```python
idx = html.find(chr(39) + 'id="tdBible1"' + chr(39))
start = html.find(chr(39) + '>' + chr(39) + ', idx) + 1
end = html.find(chr(39) + 'class="rightCont"' + chr(39) + ', start)
```

### 절 분리 정규식
```python
parts = re.split(r'(\d{1,3})\s{2,}', text)
```

## 주의사항

1. macOS Python의 SSL 인증서 이슈로 ssl.CERT_NONE 설정 필요
2. 메모 앱에 텍스트 넣을 때 줄바꿈은 <br> HTML 태그로 변환해야 함
3. 서버 부하 방지를 위해 10장마다 0.3초 딜레이 포함
4. <div HTML 잔여물이 각 장 마지막에 남을 수 있어 후처리 필요

## 라이선스

개인 학습 및 신앙 목적으로 제작되었습니다.
