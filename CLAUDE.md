# DREAM GUILD — 작업 안내 (Claude Code용)

파이디온 홍보영상팀 7명이 쓰는 데스크톱 게임이에요. 7번째는 2026-12-02에 추가한 성경 팀장님(id `sungkyung`, 예전 팀장님, 지금은 다른 부서 편집디자이너, 직업 미스코리아 디자이너 — 그림 `assets/sungkyung.png`는 진아 그림을 바탕으로 검은 머리·회색 니트·분홍 꽃핀으로 다시 칠함). 주간 할 일을 끝내면 경험치가 오르고, 각자 장래희망 직업으로 레벨업해요. 사용자(은환)에게는 따뜻하고 친근한 한국어로 말해 주세요.

## 구조
- `app/` — 실제 코드. Electron 데스크톱 앱과 웹 버전이 같은 코드를 써요.
  - `main.js` · `preload.js` — Electron 전용. 투명 창이 작업표시줄 위에 띠처럼 떠요. 트레이 메뉴와 클릭 통과 처리를 해요.
  - `app.js` — 화면 전체(캐릭터 줄, 모닥불 옆 버튼, 말풍선, 방, 카드, 실시간 연결). `window.desk`가 없으면 웹 모드(`WEB`)로 동작하고 `html.web` 클래스가 붙어요.
  - `data.js` — Supabase 주소와 anon 키(CONFIG_DEFAULT), 멤버·직업·레벨 표.
  - `rooms.js` — 방 꾸미기 가구, 벽지, 바닥. `skills.js` — HP·MP, 고유 스킬, 고유 효과.
  - `style.css`, `index.html`, `manifest.json`, `assets/`, `fonts/`(Galmuri11), `vendor/supabase.js`
- `build-web.js` — `app/`을 `docs/`로 복사해요. GitHub Pages는 `docs/`를 배포해요.
- `pack.js` — (예전) 작업표시줄 띠 모양 데스크톱 앱 3종을 `dist/`에 만들어요. `@electron/packager`가 Node 26에서 압축 풀기 중 조용히 멈추는 문제가 있어요.
- `program/` + `pack-program.js` — **윈도우 프로그램**(하늘만 투명한 일반 창). 껍데기만 Electron이고 안은 배포된 웹(`?app=program`)을 불러와서, 웹만 고치면 프로그램은 다시 켜기만 하면 최신이에요. 웹 쪽은 `window.deskShell`이 있으면 `html.program`(투명 하늘, 직접 만든 제목 줄 `#titlebar`, 오른쪽 아래 크기 조절 `#grip`, 닫기 전 퇴장 기록). `node pack-program.js` → `dist/program/DreamGuild-win32-x64/DreamGuild.exe`, `dist/DreamGuild-Windows.zip`. program/ 파일(main.js·preload.js)을 바꿨을 때만 다시 빌드해요. 프로그램은 켤 때 캐시를 지우고 `&t=` 붙여 최신 페이지를 받아요. 프로그램 모드 배치: 구름 없음, 건물 왼쪽·작게, 오른쪽 평평한 땅(초록 땅 높이 = 채팅창 44px, `--vbase:88px`), 사람 그림 80px(웹은 104px), 기본 배율 80%, 시계·채팅 칸은 오른쪽 아래, 동료 할 일은 「📋 할 일 N」을 눌러야 펼쳐짐(`S.openBoards`), 빈 투명 영역은 (화면 가득이든 아니든) 클릭이 뒤로 통과(`deskShell.setIgnore`, forward) — 뒤 창을 누르면 그 창이 앞으로 와요. 시계·채팅 칸은 끌어서 옮기고(localStorage `dg-pos-sky`/`dg-pos-skychat`, 가까운 모서리 기준, 두 번 클릭 → 원래 자리, `placePanels()`), 제목 줄에 투명도 막대(body opacity 25~100%, `dg-opacity`)와 크기 − 100% +(preload `webFrame.setZoomFactor` 50~150%, `dg-zoom`, Ctrl+휠·Ctrl +/−/0). 줌 상태에서 screenX·outerWidth는 DIP라서 크기 손잡이 계산은 그대로 맞아요. 서명이 없어서 처음 실행 때 SmartScreen 경고가 떠요. 팀원 배포: zip 안에 `INSTALL.cmd`(→ `%LOCALAPPDATA%\Programs\DreamGuild` 복사, 바탕화면·시작 메뉴 바로가기, 자동 실행 Y/N)와 `UNINSTALL.cmd`가 들어가요(원본은 program/, pack-program.js가 CRLF로 넣어요). 다운로드 링크는 GitHub Release(`gh release create vX.Y.Z dist\DreamGuild-Windows.zip`), 고정 주소 https://github.com/r2l5020-cmd/dreamguild/releases/latest/download/DreamGuild-Windows.zip — 새 껍데기를 낼 때 새 릴리스를 만들면 같은 주소가 최신을 가리켜요. 은환 PC에는 설치돼 있고 자동 실행도 켜져 있어요. PowerShell 5.1에서 `Get-Content`/`Set-Content`로 한글 파일을 고치면 깨져요 — Edit 도구를 써요.
- `setup.sql` — Supabase 표(dg_tasks, dg_members, dg_chat, dg_rooms, dg_skills, dg_notes), RLS, 실시간 정책. 1~8번 모두 실행돼 있어요(8번 dg_notes 쪽지는 2026-11-26 실행). Supabase 프로젝트 이름은 noonworship이에요.
- `설치안내.md` — 팀원용 설치 안내.

## 배포
- 웹 버전은 GitHub 저장소 `r2l5020-cmd/dreamguild`에서 GitHub Pages로 배포해요. 브랜치는 `main`, 폴더는 `/docs`예요.
- 주소: https://r2l5020-cmd.github.io/dreamguild/
- 코드를 고치면: `node build-web.js` → 커밋 → `git push`. 1~2분 뒤 맥 친구들 화면에 반영돼요.
- 데스크톱 앱을 고치면: `npm install`(처음 한 번) → `node pack.js` → `dist/` 안 세 폴더를 각각 zip으로 묶어 팀원에게 전달해요. Mac zip은 심볼릭 링크를 보존해야 해요(`zip -ry`). Windows에서 묶으면 Mac 앱이 깨질 수 있으니, Mac 빌드는 가능하면 Mac이나 WSL에서 묶어요.

## 처음 한 번 할 일 (이 폴더를 처음 열었을 때)
1. `git init` → `git remote add origin https://github.com/r2l5020-cmd/dreamguild.git` → `git pull origin main`(README만 있어요) 또는 그냥 덮어써도 돼요.
2. `node build-web.js`로 `docs/`를 만들고, 모두 커밋해서 `main`에 push해요.
3. GitHub 저장소 Settings → Pages에서 Source를 "Deploy from a branch", Branch `main`, 폴더 `/docs`로 저장해요(`gh api`로 해도 돼요).
4. 배포 주소를 열어 캐릭터가 보이고 채팅이 오가는지 확인해요.

## 지켜야 할 것
- Supabase **service_role 키는 절대** 코드에 넣거나 공유하지 않아요. anon 키는 공개돼도 괜찮게 설계돼 있어요(RLS).
- Supabase DB나 보안 설정을 바꾸는 일은 사용자에게 먼저 물어봐요.
- 실시간 채널은 private 채널 `dreamguild-village`이고, realtime.messages 정책이 'dreamguild%' 주제만 허용해요.
- 화면이 깜빡이지 않게 데이터 서명 비교, 말풍선 key 비교를 쓰고 있어요. 주기적으로 전체를 다시 그리지 않아요.
- 조작 설명 말풍선은 넣지 않아요(사용자가 방해된다고 함). 조작: 내 캐릭터 클릭 → 내 스테이터스 카드(레벨·골드·HP/MP·스킬·옷장·로드맵), 다른 사람 클릭 → 이름·직업·HP·MP만 보이는 작은 카드. (웹) 뒤 건물 클릭 → 그 사람의 방, 옷가게 건물 → 옷가게. (웹) 할 일은 각자 집 위에 배경 없이 떠 있고(이번 주 남은 일 + 오늘 끝낸 일은 줄 그어 흐리게), 내 집 위에만 체크칸·추가칸이 있어요. 오늘 이전에 끝낸 일은 「✓ 완료한 할 일」 버튼 → 날짜별 카드. 땅 아래 고정 채팅창에 Enter → 머리 위 말풍선만, 채팅창 밖에서 ← → 걷기·스페이스(⤴ 점프 버튼) 점프, Ctrl/Alt 직업 스킬(효과음·이펙트, 다른 사람 화면에도 보여요). 모닥불 옆 버튼: 🏠 내 방, 👕 옷가게, (데스크톱) – ✕ / (웹) 👤 사람. 채팅 기록은 채팅창의 💬 기록.
- 마을 배경(`village.js`)은 웹 전용이에요. 옷(`wardrobe.js`)은 캐릭터 그림 위에 겹치는 곡선 벡터 SVG(좌표 = 그림 픽셀, 머리 y≈0~45·목 y≈90·어깨 y≈108·오른손 ≈(41,146))이고, 모자는 `HEAD_K`로 머리 너비에 맞춰요. 집 위 할 일 판은 `layoutBoards()`가 양옆 집 사이 거리로 폭을 정해 겹치지 않고, 긴 이름은 한 줄 「…」로 줄여요. 채팅창 왼쪽 「❓ 도움말」은 `helpHTML()`이에요. (웹) 하늘 가운데 `#sky`: 시계·서울 날씨(Open-Meteo, 키 없음, CSP connect-src에 허용)·비 소식·퇴근(18시)까지 남은 시간. (웹) 시계 오른쪽 `#skychat`: 늘 떠 있는 채팅 기록(최근 30줄). 말풍선은 `BUBBLE_MS`(20초). 입장·퇴장 기록은 2026-11-30 사용자 요청으로 끔(`PRESENCE_LOG = false`, 예전 버전이 남긴 join/leave 줄은 `noPresence`·addChat에서 숨김, 팀 DB의 기존 65줄은 삭제함). 아래는 켜져 있을 때의 동작: 입장·퇴장은 dg_chat에 kind 'join'/'leave'로 남아요(입장은 실시간 채널 연결 시, 퇴장은 pagehide 때 keepalive fetch, 데스크톱 ✕는 기다렸다 종료). 퇴장이 빠지는 경우를 위한 안전장치 두 겹: ① 20초마다 localStorage `dg-lastseen`에 시각을 적어 두고, 다음 입장 때 마지막 기록이 join이면 그 시각으로 leave를 채워 넣어요(created_at 지정). ② 동료가 presence에서 사라진 뒤 20~26초가 지나도 안 돌아오고 마지막 기록이 join이면, 남아 있는 사람이 대신 leave를 적어요(내 연결이 끊긴 상태면 적지 않아요). 채팅 정렬은 `byTime`(created_at). 채팅이 아닌 기록의 문구는 `eventText()` 한 곳에서 만들어요. (웹) 표지판 위 점심 룰렛 `MENUS`: 결과는 dg_chat에 kind 'lunch'로 저장돼 동료 화면에서도 같이 돌고, 돌린 사람 옆에 20초(`LUNCH_MS`) 「추천메뉴」가 떠요. `build-web.js`가 docs/index.html의 js·css 주소에 내용 지문(?v=)을 붙여서, 배포 후 일반 새로고침만으로 새 버전이 떠요. 쪽지 `dg_notes`(글 500자 + 손그림 PNG): 동료 집 클릭(웹) 또는 동료 카드의 ✉ → 쓰기, 안 읽은 쪽지는 내 집 위 할 일 맨 위에 떠요. 바닥 가구 div는 class가 `it floor`라서 `.room .floor`에 `:not(.it)`을 꼭 붙여요. 기능을 바꾸면 도움말도 같이 고쳐요. 옷장 기록은 `dg_rooms.layout.closet`({owned, wear})에 저장해요. 골드 = 모은 XP − 산 옷 가격 합(레벨은 그대로). 옷에 `cls`가 있으면 그 사람 전용, `lv`가 있으면 그 레벨부터 살 수 있어요. 효과음은 파일 없이 WebAudio로 만들어요(`sfx()`).

## 긴 일을 위한 기능 (2026-11-30)
팀원 대부분이 몇 주짜리 단일 업무를 해서, 할 일 목록 말고도 들여다볼 이유를 만들었어요. 표를 새로 만들지 않고 모두 각자의 `dg_rooms.layout`에 저장해요(실시간 반영됨). 저장은 `saveMine(mut)` 한 곳으로(옷장·방 기록은 그대로 두고 내 layout만 고쳐요, 기록을 다 불러오기 전 `roomsReady`가 false면 저장 안 함).
- 상태 팻말 `layout.status {icon,text,day}` — 캐릭터 머리 위 `.pstat`, 채팅창 「📌 상태」·내 팻말 클릭 → `statusHTML()`. 날짜가 지나면 안 보여요.
- 프로젝트 `layout.quests [{id,title,stages:[{name,done,at}],doneAt}]` — 집 위 판의 진행 막대(`boardExtrasHTML`), 카드 `{type:"quest"}`, 단계 하나 +`QXP`(20). 완성 축하·채팅 알림. 프로그램의 접힌 판 버튼에 「🎬 N%」.
- 프로젝트는 여러 개를 동시에 진행하고, 단계는 프로젝트마다 달라요(새로 만들 때 `QUEST_TPL` 보기 틀을 눌러 채우거나 직접 적기, 만든 뒤 카드에서 단계 더하기·✕ 지우기 `editStages`). 내 집 위 「🎬 + 프로젝트」는 늘 보이고, 판에는 4개까지.
- 출석 `layout.days {날짜: ""}` — 그날 처음 불러올 때 `markToday()`가 +`DAY_XP`(3). 「오늘 한 줄」 칸은 사용자가 필요 없다고 해서 뺐어요(`LINE_XP` 계산만 남음).
- 캐릭터에 마우스를 올렸을 때 「~하는 중」 대신 상태 팻말을 보여요(`statusLine`).
- 점프는 일반 게임 규칙(물리 계산, `AIR`·`airLoop`): 누르는 순간 바로 뜀(초속 620px, 중력 2600), 누르고 있으면 최대 0.3초 동안 중력 30%로 더 높이(약 65~170px). 공중에선 다시 안 뜀, 착지 0.12초 전 입력은 기억했다 다시 뜀. 높이는 `.av`의 `translate` 속성이라 스킬·걷기 transform 애니메이션과 안 겹쳐요(점프 중 스킬 OK). 방송: 뛸 때 `{jump, hold:1}`, 뗄 때 `{jr}`; 예전 `{jump, p}`도 받아요.
- 응원 `layout.kudos [{to,day,at}]` + dg_chat kind 'kudos'(text "받는id|고생했어요") — 받는 사람 +`KUDOS_XP`(3), 보낸 사람 +`KUDOS_SEND_XP`(1), 한 사람에게 하루 한 번. 동료 작은 카드·프로젝트 카드의 「👏」.
- `xpOf` = 할 일 XP + `bonusXp()`. 레벨업 축하는 `levelCheck(id, before)` 한 곳.

## 마을 텃밭 (2026-11-30, 웹·프로그램)
한가할 때 잠깐씩 들르는 놀이. 집 오른쪽 아래 `.vpot`(`paintPots()`, 1분마다 다시 그림) → 카드 `{type:"garden"}` `gardenHTML`.
- 내 화분 `layout.garden {plant:{id,seed,at}, waters:[시각], harvests:[{seed,at,gold}]}`, 동료 화분에 준 물은 내 `layout.helps [{to,pid,at}]`(각자 자기 기록만 저장 — 남의 layout은 안 고쳐요). `watersOf(id)`가 둘을 합쳐요.
- `SEEDS`(선인장 2번/8골드 … 벚꽃나무 8번/60골드 Lv5). 물은 화분마다 `WATER_GAP`(2시간)에 한 번, 누가 주든. need번 받으면 다 자라고(✨) 주인이 수확.
- 골드 = XP − 산 옷 + `gardenGold()`(수확 골드 + 동료에게 준 물 × `HELP_GOLD` 2). 동료 화분 물 주기는 dg_chat kind 'garden'(text "주인id|plant id")으로 알려요.

## 키보드 조작 · 직업 스킬 (2026-11-30)
- 입력칸(INPUT/TEXTAREA/SELECT/contenteditable) 밖이면 ← → 로 바로 걷고, 스페이스로 점프(길게 누르면 높이). ↑ 점프는 없앴어요(나중에 사다리·언덕용으로 비워 둠). Tab으로 버튼을 고르는 중(`tabNav`)일 때만 스페이스가 버튼을 눌러요.
- 채팅은 채팅창을 눌러야만 써져요. 채팅창이 비어 있을 땐 그 안에서도 ← → 걷기. Esc·마을 클릭으로 나와요.
- 직업 스킬은 **보기만 하는 효과**(XP·HP·MP 변화 없음, DB 저장 없음): Ctrl 혼자 눌렀다 떼면 바라보는 쪽(`S.face`)으로 날리기, Alt는 내 둘레로 펼치기. 조합키(Ctrl+C, Ctrl+휠 확대)와 안 겹치게 keyup에서 발동. `JOB_FX`(사람별 이모지·색·궤적), 단계 `skillTier`: Lv1~4 / 5~9(2발·꼬리·고리2) / 10~14(빛·빛기둥) / 15+(4발·별비). 동료 화면엔 `sendMove({id, sk, lv, d})` 방송. 기존 HP/MP 스킬(`castSkill`/`playSkill`)과 이름이 겹치지 않게 `castJobFx`/`playJobFx`.

## 포스트잇 메모 · 채팅 기록 크기 (2026-11-30)
- 집·옷가게·화분의 마우스오버 설명(title)은 뺐어요. 프로그램에선 윈도우 기본 툴팁이 다른 창 위로도 떠서 방해돼요. 마을 위 요소엔 title을 다시 넣지 말아요(aria-label은 OK).
- 채팅 기록 칸(#skychat) 오른쪽 아래 손잡이(.sc-grip)로 크기 조절, `dg-size-skychat` {w, h(목록 높이)}에 기억, 두 번 누르면 원래 크기. 프로그램에선 크기 바꾼 뒤 `savePanelPos`로 자리도 다시 저장.
- 포스트잇: 채팅창 「📝 메모」 → 내 `layout.stickies` [{id,text,color,x,y(창 비율),at}], 한 사람 5장·120자. 내 메모만 끌어서 옮기기·누르면 고치기·✕로 떼기, 동료 메모는 보기만. 붙이면 dg_chat kind sticky(말풍선 없이 동료에게 토스트). CSS는 `#stickies .sticky`로 한정(채팅 기록 li에 kind가 class로 붙어서 겹치면 안 돼요).

## 게임 수치
- 경험치: S 10, M 30, L 60. 다음 레벨까지 100+20(lv-1). 최대 Lv20.
- HP: 평일 9시에 가득 → 18시까지 최대치의 90%가 닳아요. 회복 스킬로 다시 채워요. MP는 할 일을 끝내면 쌓이고, 스킬에 써요.
