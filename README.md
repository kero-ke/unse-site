# unse — 배포본

운세 웹앱 unse 의 **빌드 결과물만** 담은 저장소입니다. 소스는 비공개 저장소에 있습니다.
여기 파일은 직접 고치지 마세요 — 원본에서 `npm run build:static` 으로 다시 만들어 덮어씁니다.

- 메인 https://kero-ke.github.io/unse-site/
- 오미쿠지 https://kero-ke.github.io/unse-site/omikuji.html

## 이 저장소의 두 가지 규칙

**`.nojekyll` 이 있어야 합니다.** GitHub Pages 는 기본으로 Jekyll 을 돌리는데,
밑줄로 시작하는 폴더를 건너뜁니다. 그러면 `_next/` 가 통째로 빠져 빈 화면이 됩니다.

**페이지는 전부 루트에 둡니다.** `omikuji/index.html` 처럼 한 칸 들어가면 런타임이
나중에 불러오는 청크를 `./_next/` 에서 찾다가 어긋납니다. 화면은 그려지는데 버튼이
먹지 않는 고장이 납니다.
