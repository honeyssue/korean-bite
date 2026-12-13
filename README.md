# K-Bite · 한국어 한입 · كوري سريع

K-드라마 · K-팝 팬을 위한 글로벌 한국어 학습 웹앱입니다. 영어와 아랍어를 동시에 지원하고, 구몬식 일일 퀘스트 · 헌터 등급(E→S) · 30초 보스전에 **Supabase 실시간 1:1 배틀과 상위 랭커 TOP 10**을 더한 v4입니다. 안드로이드 크롬에서 '홈 화면에 추가'하면 앱처럼 쓸 수 있습니다.

- 사이트: https://honeyssue.github.io/korean-bite/
- 구성: `index.html` (앱 본체), `manifest.webmanifest` (홈 화면 추가용), `sw.js` (오프라인 캐시), 아이콘 PNG
- 백엔드: Supabase 프로젝트 `k-bite` (`brgokwgbdihaupulzasn`, ap-northeast-2)

## 기능 (v4)

### 1. 클라우드 프로필 · 랭킹 저장
- **첫 화면에 로그인 벽이 없습니다.** 비로그인 상태로도 카드 28장 · 일반 퀴즈 · 30초 보스전 · AI 연습 배틀이 그대로 됩니다.
- 승급 모달 · 일일 미션 수령 · 배틀/랭킹 탭 진입 시 **닉네임 1초 시작 시트**가 뜹니다. 닉네임만 넣으면 Supabase **익명 로그인**(`signInAnonymously`)으로 계정이 생기고 `profiles` 행이 저장됩니다. 비밀번호·이메일이 필요 없습니다.
- 시트에서 **이메일 계정 연결**도 가능합니다(`auth.updateUser`로 익명 계정에 이메일·비밀번호 부여). 다른 폰에서 `signInWithPassword`로 로그인하면 같은 uid의 XP·전적을 그대로 이어받습니다.
- 로컬 XP(`kb_xp`)는 그대로 쓰고, 로그인 시 `max(로컬, DB)`로 합쳐 DB에 올립니다. 로그인 후 XP가 바뀔 때마다 1.2초 디바운스로 `profiles`에 반영합니다.
- 히어로 우상단 칩(🎭 익명 / ☁️ 이메일)을 누르면 계정 시트가 열립니다.

### 2. 상위 랭커 TOP 10
- `profiles`를 `xp desc`로 10명 조회해 등급 배지(E~S) · 닉네임 · 승수 · XP를 그립니다. 내 행은 금색으로 강조되고 `you` 태그가 붙습니다.
- 배틀 탭에 들어올 때, 배틀 종료 후, `Refresh` 버튼으로 갱신합니다. 비로그인 방문자도 랭킹은 볼 수 있습니다(공개 SELECT).

### 3. 고스톱식 온라인 1:1 배틀 (문제당 10초)
- **방 만들기**: 4자리 코드가 생기고 `battle_rooms`에 `waiting` 행이 들어갑니다. 코드를 복사해 상대에게 보내면 됩니다.
- **코드로 입장**: 4자리를 넣으면 `waiting` 방을 찾아 `guest_id`/`guest_name`을 채우고 `live`로 바꿉니다. 이미 누가 들어간 방이면 거절합니다.
- **빠른 매칭**: 5분 안에 열린 `waiting` 방 중 내가 아닌 방에 먼저 들어가고, 없으면 내 방을 만들어 기다립니다.
- 방을 만든 뒤 5초 동안 상대가 없으면 **AI 도전자(K-Bot)와 바로 대결** 버튼이 나타납니다.
- 같은 5문제를 양쪽이 동시에 풉니다. 문제와 보기 순서는 `question_ids`(28표현 인덱스)에서 양쪽이 같은 규칙으로 만들어 순서가 일치합니다.
- **문제당 10초 카운트다운 바**, 정답 기본 100점 + 남은 시간 비례 **속도 보너스 최대 50점**. 시간이 다 되면 오답 처리하고 다음 문제로 넘어갑니다.
- 상대 점수·진행도(0~5) 게이지는 Supabase **Realtime**(`battle_rooms` postgres_changes)으로 갱신됩니다. 5초 폴링을 안전망으로 함께 돌립니다. 상대 점수 갱신 때는 질문 DOM을 다시 그리지 않고 숫자만 패치해서, 탭이 씹히지 않습니다.
- 두 사람 모두 5문제를 마치면 한쪽이 조건부 UPDATE(`status = 'finished'`, `where status = 'live'`)로 방을 닫습니다. 동시에 끝나도 한 번만 성립합니다.
- **보상**: 승자 +80 XP & `wins +1`, 패자 `losses +1`, 무승부 각 +40 XP. RLS가 본인 행만 수정하도록 되어 있어 **각자 자기 `profiles` 행을 갱신**합니다. AI 연습은 승리 +40 XP(전적에는 미반영).

### 4. 기존 학습 기능 (v3 그대로)
- 헌터 등급: `E` 0XP → `D` 100 → `C` 250 → `B` 500 → `A` 850 → `S` 1300, 승급 모달, 연속 출석 불꽃.
- XP 적립: 카드 학습 첫 체크 +10, 일반 퀴즈 정답 +5(한 판 만점 +10), 일일 미션 +50, 보스전 정답 +15(콤보 보너스 최대 +15), 보스 격파 +100.
- 구몬식 일일 미션(카드 3개 + 퀴즈 1판 → +50 XP), 코어 스테이지 4개 + 〈멜로가 체질〉 특별 팩(총 28표현), 30초 보스전, 팬 투표/요청 보드.
- 아랍어는 `dir="rtl"` + `unicode-bidi: isolate` + 숫자 `bdo`로 문장부호와 숫자가 뒤집히지 않습니다.

## Supabase 스키마 (v4)

```sql
-- profiles: 공개 읽기, 본인 행만 insert/update
id uuid pk → auth.users(id) on delete cascade,
nickname text, xp int, rank text, wins int, losses int, streak int, updated_at timestamptz
-- battle_rooms: 로그인 유저 read/insert/update, realtime publication 포함
id uuid pk, room_code text unique, host_id/host_name, guest_id/guest_name,
status text(waiting|live|finished|cancelled), question_ids jsonb,
host_score/guest_score int, host_progress/guest_progress int, created_at timestamptz
```

- `Authentication → Sign In / Providers → Anonymous sign-ins` 켜짐.
- 클라이언트에는 **anon(publishable) 키만** 들어 있습니다. `service_role` 키는 절대 넣지 않습니다.
- 스키마 전문은 `work/korean-bite-sql/v4_schema.sql` 참고.

## 고치는 법

- 표현·퀴즈·투표 후보는 각각 `WORDS` / `QUIZ` / `CANDIDATES` 배열에 추가합니다. 두 언어(EN/AR) 필드를 모두 채워야 합니다.
- 새 UI 문구는 `T.en` / `T.ar`에 같은 키로 넣습니다. 숫자가 들어가는 문구는 `{n}` 자리표시자 + `num()`으로 아랍어 숫자까지 맞춥니다.
- 배틀 규칙(문제 수·제한 시간·보상)은 `BATTLE_Q`, `BATTLE_SEC`, `applyBattleResult()`의 XP 값으로 조정합니다.
- `main` 브랜치에 올리면 GitHub Pages가 1~2분 뒤 반영됩니다. 콘텐츠를 크게 바꾸면 `sw.js`의 `CACHE = "korean-bite-v4"` 버전도 함께 올립니다.
