# azmart1109.github.io

무인 식자재마트(신선계란 알짜상회) 손님용 온라인 주문 페이지입니다.

- 주소: https://azmart1109.github.io/
- 원본: `docs/mart/Index.html` (v33 프레시 그린) 에서 GitHub Pages 배포용으로 옮긴 파일
- 데이터: 상품·배달료·주문 저장은 Google Apps Script 웹앱(`/exec`)과 구글 스프레드시트를 그대로 사용합니다. 이 저장소에는 화면(HTML)과 배너 이미지만 있습니다.
- 수정 방법: `index.html` 을 고쳐 `main` 브랜치에 푸시하면 GitHub Pages가 자동으로 다시 배포합니다(1분 내).

## 파일

- `index.html` — 손님용 주문 페이지 (상품 목록·주문서·배달료 계산·결제수단 4종·약관)
- `assets/hero1.webp`, `hero2.webp`, `hero3.webp` — 상단 배너 사진 3장
- `assets/hero-map.webp` — 1번 배너(찾아오시는 길) 약도 이미지 (v45부터 hero1 대신 사용)

## 손님 정보 자동저장

주문서에서 `다음 주문을 위해 내 정보 기억하기`를 켜 두면 입금자명·전화번호·배달 주소·현금영수증 신청 여부가
손님 기기의 브라우저 저장소(localStorage, 키 `mart_myinfo_v1`)에만 저장됩니다. 서버로 따로 전송하지 않으며
`저장된 내 정보 지우기` 버튼으로 지울 수 있습니다.
