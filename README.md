# 귤밭코딩

농업인을 위한 AI 강의 · 웹 · 앱 제작 포트폴리오 (제주소셜농부)

- 한 장짜리 정적 사이트입니다. `index.html` 하나와 `img/work/` 화면 캡처로 되어 있어요.
- GitHub Pages: Settings → Pages → Branch `main` / `(root)` 로 켜면 `https://kis4323-png.github.io/<저장소이름>/` 에서 열립니다.

## 고치는 법

- **브랜드 이름·부제 바꾸기**: `index.html` 아래쪽 `const BRAND = {...}` 한 줄만 고치면 로고·제목·바닥글이 함께 바뀝니다.
- **제작 사례 추가**: `const WORKS = [...]` 에 한 줄 추가. `kind`는 `'web'`(웹사이트) 또는 `'app'`(앱), 화면 캡처는 `img/work/`에 넣고 `shot`에 파일 이름을 적어요.
- **미리보기**: 사례 카드를 누르면 실제 사이트가 PC·휴대폰 틀 안에 열립니다. 휴대폰 앱은 `m:true`를 붙이면 휴대폰 화면으로 먼저 열려요.
- **수강 후기**: 실제 후기를 받으면 `<div class="reviews" hidden>` 에서 `hidden`을 지우고 내용을 바꿔 넣어요.
- 맛집·여행·농산물은 자매 사이트 [제주소셜농부](https://kis4323-png.github.io/jejusns/)로 연결됩니다.
