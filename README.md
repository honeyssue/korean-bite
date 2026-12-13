# K-Bite · 한국어 한입 · كوري سريع

K-드라마 · K-팝 팬을 위한 글로벌 한국어 학습 웹앱입니다. 영어와 아랍어를 동시에 지원하고, 단어 카드(한국어 TTS 발음 포함) · 퀴즈 · 팬 투표/요청 보드로 이루어져 있습니다. 안드로이드 크롬에서 '홈 화면에 추가'하면 앱처럼 쓸 수 있습니다.

- 사이트: https://honeyssue.github.io/korean-bite/
- 구성: `index.html` (앱 본체), `manifest.webmanifest` (홈 화면 추가용), `sw.js` (오프라인 캐시), 아이콘 PNG

## 기능

- 상단 `EN | العربية` 전환 — UI 문구, 뜻, 예문 번역, 팁, 퀴즈가 즉시 바뀌고 아랍어는 `dir="rtl"`로 표시됩니다. 브라우저 언어가 `ar`이면 아랍어가 기본입니다.
- 카테고리 필터: All / K-Drama Lines / K-Pop & Fandom / Daily Slang (총 15개 표현)
- 카드: 한국어 표현 · 로마자 · 🔊 발음 · 카테고리 배지 · 뜻 · 예문(한/영/아) · 상황 팁 · 학습 체크(`localStorage`)
- 퀴즈 8문항: 선택한 언어로 문제/보기/해설 표시
- 팬 투표 보드: 다음 에피소드 후보 6개에 투표, 직접 요청 추가 (브라우저 `localStorage` 저장)
- 하단 유튜브 구독 배너 → https://www.youtube.com/@honeyssue

## 고치는 법

`index.html`의 `WORDS` 배열에 표현을, `QUIZ` 배열에 문제를, `CANDIDATES` 배열에 투표 후보를 추가합니다. 각 표현은 `en`/`enSub`/`ar`/`arSub`, `exEn`/`exAr`, `tipEn`/`tipAr`을 모두 채워야 두 언어에서 빠짐없이 보입니다. `main` 브랜치에 올리면 GitHub Pages가 자동으로 다시 빌드되고 1~2분 뒤 반영됩니다.

콘텐츠를 크게 바꿨을 때는 `sw.js`의 `CACHE = "korean-bite-v2"` 버전을 함께 올려야 기존 사용자에게도 새 버전이 바로 내려갑니다.
