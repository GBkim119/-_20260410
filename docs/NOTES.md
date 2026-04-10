# 작업 노트 및 트러블슈팅

## 알려진 이슈 및 해결법

### 1. macOS Python SSL 인증서 오류
- 증상: ssl.SSLCertVerificationError
- 해결: ctx.check_hostname = False; ctx.verify_mode = ssl.CERT_NONE

### 2. HTML <div 잔여물
- 증상: 각 장 마지막 절에 <div 텍스트가 남음
- 해결: text.replace(" <div", "").replace("<div", "")
- 주의: 정규식 re.sub(r'<div[^>]*>?', ''...) 은 데이터 파괴 위험

### 3. 메모 앱 줄바꿈 문제
- 증상: 메모 앱에 텍스트 넣으면 줄바꿈 사라짐
- 원인: Notes.app body는 HTML 기반, plain text \n은 무시됨
- 해결: \n을 <br> HTML 태그로 변환

### 4. AppleScript read 명령 위치
- 증상: tell application "Notes" 블록 안에서 read 시 에러 -1728
- 해결: read 명령을 tell 블록 밖에서 실행

### 5. 절 분리 정규식 패턴
- 1차: re.split(r'(\d{1,3})\s{2,}', text)
- 2차 대체: re.split(r'(?:^|\s)(\d{1,3})\s(?=[가-힣(])', text)

### 6. 헤더 제거 정규식
- 해결: re.sub(r'^개역한글.*?제\s*\d+\s*장\s*', '', text)

### 7. osascript 타임아웃
- 해결: with timeout of 120 seconds ... end timeout

## 출력 파일 검증

```bash
# 파일 개수 확인 (66개)
ls ~/Downloads/개역한글_2026-04-10/*.txt | wc -l

# 각 파일의 장 수 확인
for f in ~/Downloads/개역한글_2026-04-10/*.txt; do
    count=$(grep -c "^  제 .* 장$" "$f")
    echo "$(basename $f): ${count}장"
done
```

## 재실행 참고
1. 전체 추출: 약 10~15분 소요
2. 10장마다 0.3초 딜레이 (서버 부하 방지)
3. 네트워크 오류 시 장별 3회 재시도
4. 메모 앱 폴더 먼저 생성: 말씀 > 개역한글 > 개역한글_0410
