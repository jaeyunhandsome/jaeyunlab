# JaeyunLab

화학 실험 계산기. 몰농도·희석(C₁V₁=C₂V₂)·pH·분자량 계산기와 실험 리포트 체크리스트.

- 주소: https://jaeyunhandsome.github.io/jaeyunlab/
- 단일 파일 중심 (`index.html`에 CSS/JS 인라인), 오프라인 동작 (PWA + localStorage)
- 체크리스트 데이터는 브라우저 localStorage에만 저장됨. 설정(톱니바퀴)에서 JSON 내보내기/가져오기 가능

## 파일

- `index.html` — 본문 전체
- `manifest.webmanifest`, `sw.js`, `icon.svg` — PWA
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` — 홈 화면 아이콘 (PNG는 직접 업로드 필요)

## 수정할 때

- 페이지를 크게 고치면 `sw.js`의 `CACHE` 버전과 `index.html`의 `?v=` 숫자를 올려주세요. 안 올리면 폰에 옛 화면이 남을 수 있어요.
