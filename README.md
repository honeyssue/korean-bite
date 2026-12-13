# 한국어 한입 · كوري سريع

아랍어권 학습자를 위한 한국어 표현 복습 웹앱입니다. 단어 카드(발음 듣기 포함)와 짧은 퀴즈로 이루어져 있고, 안드로이드 크롬에서 '홈 화면에 추가'하면 앱처럼 쓸 수 있습니다.

- 사이트: https://honeyssue.github.io/korean-bite/
- 구성: `index.html` (앱 본체), `manifest.webmanifest` (홈 화면 추가용), `sw.js` (오프라인 캐시), 아이콘 PNG

## 고치는 법

`index.html`의 `WORDS` 배열에 단어를, `QUIZ` 배열에 문제를 추가한 뒤 `main` 브랜치에 올리면 GitHub Actions가 자동으로 사이트를 다시 배포합니다. 1~2분 뒤 사이트를 새로고침하면 반영됩니다.
