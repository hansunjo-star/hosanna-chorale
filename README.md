# 호산나 찬양 아카이브

평광교회 호산나 찬양대의 2026년 찬양을 날짜별로 찾고 재생하기 위한 정적 웹사이트입니다.

## 구성
- `index.html`: 검색, 월별 필터, 미디어 플레이어
- `catalog.json`: 날짜·곡명·공식 게시물 및 미디어 주소

## GitHub Pages 공개
저장소 **Settings → Pages → Build and deployment**에서 Source를 **Deploy from a branch**, Branch를 **main**, Folder를 **/(root)**로 선택하고 Save 하세요. 배포 완료 후 `https://hansunjo-star.github.io/hosanna-chorale/`에서 이용할 수 있습니다.

## 미디어 등록
각 곡 항목에서 공식적으로 제공되고 사용이 허용된 직접 주소를 입력합니다.
- `audioUrl`: MP3 주소
- `videoUrl`: MP4 주소
- `postUrl`: 교회 공식 게시물 주소

직접 미디어 주소가 비어 있으면 공식 게시물 페이지와 원문 링크를 표시합니다. 스트리밍을 우회하거나 권한이 불명확한 파일을 복제하지 않습니다.

## 데이터 범위
현재 카탈로그는 공식 게시물 링크가 확인된 일부 항목으로 시작합니다. 2026년 전체 게시물의 완전성은 추가 수집이 필요합니다.
