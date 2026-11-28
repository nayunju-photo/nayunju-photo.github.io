# NA YUN JU — Photography

포토그래퍼 나윤주(@aao.oaq) 포트폴리오 사이트.

- 현재 주소: https://nayunju-photo.github.io/
- 예정 도메인: aaooaq.com

## 수정하는 곳
모든 내용은 `index.html` 안의 `작업물 데이터` 부분에서 고칩니다.

- `WORKS` — 작업 목록. 위에서부터 순서대로 메인에 나오고, 번호(01, 02…)는 자동으로 붙습니다.
  - `category` 작업 분류(영문), `credits` 상세 크레딧 줄들, `client` 클라이언트/매체, `title` 작업명
  - `layout` 메인 사진 배치: `single` `t343` `t433` `t2422` `t2242` `t4222`
  - `images` 사진 경로 목록, 예: `['images/mirror/01.jpg','images/mirror/02.jpg']` — 메인 오른쪽 숫자는 넣은 사진 장수
  - `pdf` (선택) PDF 경로. 비워두면 사진들로 PDF를 자동 생성해 내려받습니다.
- `INTRO` — Info 페이지 소개글

## 도메인 연결 (구매 후)
1. 저장소에 `CNAME` 파일을 만들고 `aaooaq.com` 한 줄을 적습니다.
2. 도메인 업체 DNS에 GitHub Pages 주소(A 레코드 185.199.108.153 / .109.153 / .110.153 / .111.153)를 등록합니다.
3. Settings → Pages 에서 Custom domain 확인 후 Enforce HTTPS 체크.
