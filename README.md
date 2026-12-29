# DEMO

51WORK 프로그램 데모 모음. 주소는 `www.51work.bid/demo/<폴더>`.

- `stock/` : 안전용품 재고관리(Safety Stock) 30초 데모 — 주소 `www.51work.bid/demo/stock/`
- `vattzautodemo/` : 휴일공사 서류 자동화(Vattz Auto, 바츠봇) 30초 데모 — 주소 `www.51work.bid/demo/vattzautodemo/`. 화면은 1.8A에 가상 자료를 넣어 만든 것이다.
- `pocketboard/` : 포켓보드 PRO 30초 데모(설치·기본 사용법, 휴대폰용, 소리 없음) — 주소 `www.51work.bid/demo/pocketboard/`. 화면은 2.86에 가상 자료를 넣어 찍은 것이다.

## 구조

- 이 저장소는 Cloudflare Pages로 배포합니다(빌드 없이 정적 파일 그대로).
- 주소 연결은 재고관리 Worker(aibulapia/stock, `src/index.js`의 `handleDemo`)가 `/demo` 요청을 이 Pages 사이트로 넘기면서 처리합니다.
- 새 데모는 폴더를 만들고 같은 방식으로 추가합니다 (Worker 쪽 연결은 필요 시 따로 수정).
- 새 데모 페이지에는 `</body>` 앞에 `<script src="/ga.js" defer></script>` 한 줄을 넣습니다 (구글 방문 측정).
