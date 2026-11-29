# NA YUN JU — Photography

포토그래퍼 나윤주(@aao.oaq) 포트폴리오 사이트.

- 현재 주소: https://nayunju-photo.github.io/
- 예정 도메인: aaooaq.com

## 수정하는 곳
모든 내용은 `index.html` 안의 `작업물 데이터` 부분(`WORKS`)에서 고칩니다. 위에서부터 순서대로 메인에 나와요.

- `category` 작업 분류(영문), `title` 작업명(영문), `client` 클라이언트, `credits` 상세 크레딧 줄들 — 지금은 화면에 안 나옴 (`SHOW_INFO = true`로 바꾸면 다시 표시)
- `images` `[사진 경로, 가로px, 세로px]` 목록 — 첫 번째가 메인 대표 사진
- `HERO` — Info 페이지 대표 사진
- `SELECTED` — View Portfolio 선별 사진 `[작업 id, 사진 번호]`
- `BIO` — Info 페이지 작가 소개글 (문단마다 한 줄)

## 도메인 연결 (구매 후)
1. 저장소에 `CNAME` 파일을 만들고 `aaooaq.com` 한 줄을 적습니다.
2. 도메인 업체 DNS에 GitHub Pages 주소(A 레코드 185.199.108.153 / .109.153 / .110.153 / .111.153)를 등록합니다.
3. Settings → Pages 에서 Custom domain 확인 후 Enforce HTTPS 체크.
