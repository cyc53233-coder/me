# cyc53233-coder/me

핫딜 큐레이션 사이트(저장소 루트·`v2/`)와 **생활비 가계부**(`ledger/`)가 한 저장소에 있다. 두 배포 대상이 서로 다른 주소로 나가므로 섞지 않는다.

## 배포 지도

| 무엇 | 어디로 | 무엇이 트리거하나 |
|---|---|---|
| 저장소 루트 정적 사이트 | `cyc53233-coder.github.io/me/` | `main` 푸시 → GitHub Pages 자동 |
| 저장소 루트 정적 사이트 (같은 내용) | `todays-hotdeal.pickuping.workers.dev` | `main` 푸시 → **Cloudflare 대시보드가 저장소를 직접 감시**(Workers Builds) → `npx wrangler deploy` (`wrangler.jsonc` · `.assetsignore`) |
| **가계부** `ledger/` | 같은 Pages 주소의 `/me/ledger/` | 위와 동일 |
| 가계부 (선택) | `dani-yongcheol.web.app` | `main`의 `ledger/**` 푸시 → `firebase-hosting.yml` |

**Workers 배포는 `.github/workflows/cloudflare.yml`이 하지 않는다.** 2026-09-20에 Cloudflare 대시보드로 저장소를 직접 연결했고(프로젝트 `todays-hotdeal` · Deploy command `npx wrangler deploy` · Root `/` · 작업 브랜치 빌드 꺼짐), 그쪽이 `main`을 감시해 배포한다. 그래서 `cloudflare.yml`은 시크릿이 없는 채로 **매 `main` 푸시마다 "건너뜀"으로 초록 종료한다 — 알려진 정상 상태다.** 시크릿을 넣으면 두 경로가 같은 워커에 배포하므로 넣지 말 것. 대시보드 프로젝트 이름과 `wrangler.jsonc`의 `name`이 다르면 배포가 이름 불일치로 실패한다.

**계정 서브도메인은 `pickuping`이다** (2026-09-20에 `cyc53233`에서 바꿨다). 워커 이름 `todays-hotdeal`은 `wrangler.jsonc`의 `name`과 Cloudflare 프로젝트 이름이 **같아야** 하고, 서브도메인을 또 바꾸면 위 표의 주소와 README 를 같이 고칠 것.

**「딜 등록 · 마감」 워크플로가 빨갛게 끝나는 것은 대개 고장이 아니다.** 가격을 안 적었거나 링크를 못 찾은 이슈는 `scripts/add-deal.mjs`가 답글을 남기고 exit 1 로 끝내며, 그래야 이슈가 닫히지 않고 고쳐서 다시 열 수 있다. 실행 로그보다 **이슈 답글**을 먼저 볼 것 — 답글이 링크에서 무엇을 읽었는지(상품명·사진·가격, 또는 차단 사유)까지 알려 준다.

**Firebase Hosting 워크플로는 저장소 시크릿 `FIREBASE_SERVICE_ACCOUNT`가 없으면 실패한다.** 없는 상태에서도 GitHub Pages 배포는 정상이므로, 그 주소로 쓰는 한 이 실패는 무시해도 되는 알려진 상태다 — 실패를 볼 때마다 새로 진단하지 말 것.

## 핫딜 사이트 손볼 때

저장소 루트의 `index.html` · `about.html` · `add.html` · `assets/` · `data/` 가 사이트다.
고쳤으면 **커밋 전에 `cd site-test && npm test`** — 폰 폭(390px)에서 실제 브라우저로 열어
칩이 한 줄인지, 카드 전체가 링크인지, 입장 버튼이 푸터를 가리지 않는지, 가로 넘침이 없는지를 본다.
처음이면 `npm install` 먼저. 이 폴더는 `.assetsignore` 로 배포에서 빠진다.

`npm install` 로 받은 playwright 가 이 컨테이너에 미리 깔린 크롬과 빌드가 어긋나
`Executable doesn't exist` 로 죽는 일이 있다. 검사 스크립트가 그때 `PLAYWRIGHT_BROWSERS_PATH`
의 크롬으로 알아서 넘어가니 **`npx playwright install` 을 돌리지 말 것** — 어느 크롬을 골랐는지
첫 줄에 찍어 준다. 다른 크롬을 쓰려면 `CHROMIUM_PATH` 로 짚어 준다.

검사는 **자체 딜 픽스처를 `data/deals.js` 자리에 물린다.** 실제 딜이 올라와도 검사가 깨지지 않고,
배포되는 데이터에 검사용 가짜 딜을 넣을 이유도 없다.

`npm test` 는 **`data-audit.mjs` 를 먼저 돌린다** — 픽스처가 아니라 배포되는 진짜
`data/deals.js` 를 훑어, 등급표 밖의 `grade`·설정에 없는 `category`·중복 링크·미래 날짜·
평소가가 지금가보다 싼 경우를 잡는다. 화면은 멀쩡한데 데이터만 틀어진 상태가 제일 늦게 발견된다.
`check.mjs` 는 브라우저를 띄우기 전에 **설정과 이슈 폼이 어긋났는지** 먼저 대조한다.

**미리보기 사진**(`assets/og.png`)은 `assets/og.html` 을 브라우저로 찍어 만든 생성물이다.
손으로 고치지 말고 `cd site-test && npm run og`. 카톡·인스타는 `og:image` 가 절대주소여야 그림을
그리므로 `app.js` 가 `site.js` 의 `ogImage` 를 절대주소로 바꿔 넣는다 — 상대주소로 두면 조용히 안 뜬다.

**딜 상태는 세 가지** — 파는 중 / `soldOut` 품절 / `ended` 마감. 품절·마감은 `site.js` 의
`endedHours`(48시간) 동안 배지로 남았다가 목록에서 빠지고, 그동안 맨 아래로 내려가며 공유
버튼도 달리지 않는다. 놓친 딜이 보여야 알림방에 들어올 이유가 생긴다. 이슈 폼 「딜 마감 · 품절」
에서 둘 중 하나를 고른다.

**`scripts/deals-file.mjs` 의 `KEY_ORDER` 에 없는 키는 저장할 때 조용히 버려진다.** 실제로
`endedAt` 이 빠져 있어 "마감 48시간 표시" 가 한동안 동작하지 않았고, 픽스처에 값을 손으로 적어
넣는 화면 검사로는 잡히지 않았다. 새 필드를 쓰기 시작하면 목록에 넣고, `site-test/end-state.mjs`
가 파일 왕복을 확인한다.

**카드 안 너비는 178px 뿐이다.** 등급(🔥 5개)과 가격을 한 줄에 두면 가격이 공유 버튼 밑으로
잘린다. 그래서 등급은 시각과 같은 윗줄에 작은 글자로, 가격은 아래 줄에 크게 둔다. 이 줄에 무언가
더 넣으려면 `npm test` 의 "가격이 잘리거나 공유 버튼에 겹치지 않음" 과 "카드 높이가 고르게
유지됨" 을 같이 볼 것 — 한 카드만 줄이 넘으면 그 카드만 키가 커진다.

**등급은 할인율이 아니라 가성비로 매긴다.** 화면의 `%` 를 그대로 옮기지 말 것 — 정가를 부풀려
놓은 상품이 많다. 보는 것은 **단위당 가격이 평소 시장가 대비 얼마나 싼가**, 실제로 쓰는 물건인가,
그리고 **배송비 조건**이다 (100원인데 배송비 5,000원인 상품이 실제로 있었다).

목표 분포는 **무지성급 20% · 대박 60% · 추천 20%**. 절대 기준이 아니라 상대 기준이라,
딜을 새로 넣을 때마다 전체 목록을 다시 보고 분포를 맞춘다. 전부 대박이면 배지가 의미를 잃는다.

**🔥 개수는 5 / 3 / 1 이다** (무지성급 / 대박 / 추천). `data/site.js` 의 `grades` 가 유일한 기준이고
딜 데이터의 `grade` 값이 곧 그 숫자다. 개수를 또 바꾸면 **이슈 폼(`deal-add.yml`)의 🔥 개수도 같이**
고쳐야 한다 — `add-deal.mjs` 는 드롭다운의 🔥 를 세서 값을 정하므로, 둘이 어긋나면 등급이 조용히 틀어진다.

**카테고리는 `{name, icon}` 객체다** (신선식품 · 간식·음료 · 생활용품 · 기타). 아이콘은 화면에서만 붙고
저장되는 값은 이름뿐이다 (`categoryName()` 이 폼 값에서 아이콘을 뗀다). 폰 폭 390px 에서 칩 5개가
간신히 들어가므로(362px 필요, 362px 있음) **카테고리를 더 늘리면 가로로 넘친다** — 늘릴 거면
아이콘을 이름 위에 얹은 지금 구조를 유지한 채 이름을 줄이거나, 가로 스크롤을 받아들여야 한다.

**쇼핑몰이 내주는 것** (2026-09-20 실제 등록으로 확인, #19 · #20):

| 쇼핑몰 | 상품명 | 사진 | 가격 |
|---|---|---|---|
| 토스 `toss.im/_m/…` | 읽음 | **읽음** | 없음 |
| 쿠팡 `link.coupang.com/a/…` | 없음 | 없음 | 없음 |

**쇼핑몰이 주는 사진 주소는 임시 보관함이다** (토스는 `/live/temp/…`). 그대로 두면 쇼핑몰이
지울 때 사진이 한꺼번에 깨지므로, `scripts/save-images.mjs` 가 받아서 `assets/deals/` 에 둔다.
파일 이름은 주소의 해시라 같은 사진을 두 번 받지 않고 경로를 벗어나는 이름도 나올 수 없다.
**이 환경에서는 쇼핑몰이 막혀 있어(403) 여기서는 못 받는다** — GitHub Actions 러너에서 돈다.
「딜 등록」이 올리는 김에 같이 받고, 그때 못 받은 것은 「딜 사진 내려받기」(수동 실행 · 매주 월요일)가
다시 받는다. 못 받은 딜은 원래 주소를 그대로 두므로 사진이 사라지지는 않는다.

상품명은 붙여넣은 공유 문구에서 갈라내므로 쿠팡도 등록은 된다. **가격은 어느 쪽도 안 내주니
사람이 적어야 한다** — 지어내지 말 것. 사이트가 "안내된 가격과 다를 경우 구매를 권하지 않습니다"라고
약속하고 있다. 쿠팡 딜의 사진은 이슈에 첨부하면 그 사진을 쓴다.

## 가계부 배포 절차

1. `main`에서 브랜치를 딴다 (`git checkout -B <branch> origin/main`). 이전 브랜치가 이미 머지됐다면 재사용하지 말고 새로 판다
2. `ledger/index.html`을 고친다 — 단일 파일 웹앱이라 마크업·CSS·JS가 전부 여기 있다
3. **`cd ledger && npm run build`** — 아티팩트 변형을 만들고, `sw.js`의 `VERSION`을 앱 파일 내용으로 다시 찍고, 배포용 `dist/ledger-pwa.zip`을 만든다. **바뀐 `sw.js`도 커밋한다** — 이 값이 바뀌어야 이미 설치된 앱이 "새 버전이 있어요"를 띄운다
4. **`npm test`** — 계산기 엔진, 결제 문자 파싱, 브라우저 체크(아티팩트 변형·호스팅 변형·Firebase 스텁·실패 진단), PWA 검사(매니페스트·아이콘·서비스 워커·오프라인·새 버전·설치 안내 분기)를 모두 돌린다. `sw.js` 버전을 안 찍었으면 여기서 멈춘다. 처음이면 `npm install` 먼저
5. 커밋 → 푸시 → PR(초안으로 생성) → 준비 완료 전환 → 머지
6. 머지 후 GitHub Pages 실행이 `success`인지 확인. 사용자에게는 **`Ctrl+Shift+R`** 로 열어보라고 안내한다 (Pages CDN 캐시 때문에 옛 파일이 보일 수 있다)
7. Netlify에도 올리는 중이면 `dist/ledger-pwa.zip`을 사용자에게 보내 Netlify Drop(사이트의 Deploys 탭)에 끌어다 놓게 한다. **무료 플랜은 배포 횟수 한도가 있으니 수정은 모아서 한 번에** 올린다

`ledger/artifact.html`, `ledger/dist/`는 생성물이고 gitignore된다. 손으로 고치지 말고 `npm run build`로 만든다. 배포물에 들어가는 파일 목록은 `build-zip.mjs`의 `FILES`가 유일한 기준이다 — 앱이 새 파일을 쓰면 거기에 넣는다. 아이콘은 `npm run icons`(`make-icons.mjs`)로 다시 그린다.

**주소(도메인)를 옮길 때 주의** — 가계부 코드는 주소의 `#l=<코드>` → 그 주소의 localStorage 순으로 찾는다. localStorage는 도메인마다 따로이고, **아이폰 홈 화면 앱은 사파리와도 따로**다. 그래서 새 주소·새로 설치한 앱에서 코드가 없으면 앱이 새로 만들지 않고 "어느 가계부를 열까요?"(초대 링크 붙여넣기 / 새로 만들기)를 묻는다. 사용자에게는 옮기기 전에 메뉴 > 다니 초대하기 > **초대 링크 복사**를 먼저 하라고 안내한다. 기록은 Firebase `ledgers/<코드>/`에 그대로 있다.

## claude.ai 아티팩트 발행

같은 앱을 아티팩트로도 발행해 왔다 (URL은 `/artifacts`에서 확인). `index.html`은 정식 HTML 문서이고 아티팩트 CSP는 외부 스크립트(Firebase SDK)를 막으므로, **반드시 `npm run build`가 만든 `artifact.html`을 발행한다.** 어떤 줄을 빼는지는 `build-artifact.mjs`의 `DROP` 목록이 유일한 기준이고, 문서 스켈레톤이나 Firebase 스크립트 줄을 고치면 목록도 함께 고쳐야 한다 (`npm run check`가 어긋남을 잡는다).

## Firebase — 막혔을 때 추측하지 말고 여기서 확인

프로젝트 `dani-yongcheol` · Realtime Database 싱가포르(`asia-southeast1`).

페이지가 "이 기기에만 저장 중"이면 아래 요청 하나로 **원인이 확정된다.** 사용자에게 화면을 보라고 요청하기 전에 이걸 먼저 돌린다:

```bash
curl -s -X POST \
  "https://identitytoolkit.googleapis.com/v1/accounts:signUp?key=<웹앱 apiKey>" \
  -H "Content-Type: application/json" -d '{"returnSecureToken":true}'
```

| 응답 | 뜻 | 사용자가 할 일 |
|---|---|---|
| `idToken` 반환 | 익명 로그인 정상 | 남은 건 데이터베이스 규칙 |
| `CONFIGURATION_NOT_FOUND` | **Authentication이 시작된 적 없음** | 콘솔 > Authentication > 시작하기 > 익명 > 사용 설정 > 저장 |
| `ADMIN_ONLY_OPERATION` | 익명 제공업체만 꺼짐 | 위와 동일 |

**이 환경의 도달성**: `identitytoolkit.googleapis.com`은 나가지만 `*.firebasedatabase.app`은 차단(HTTP 000)이다. 그래서 로그인은 여기서 검증되지만 **규칙은 브라우저에서만 확인된다.** 데이터베이스가 안 된다고 단정하지 말 것.

콘솔에서 흔히 빠뜨리는 두 가지 — 둘 다 "입력했지만 적용 안 된" 상태로 보인다:
- Authentication 익명 토글을 켜고 **저장**을 안 누름
- 규칙을 붙여넣고 **게시**를 안 누름 (파란 "게시되지 않은 변경사항" 띠가 남아 있다)

적용된 규칙:

```json
{ "rules": { "ledgers": { "$ledger": { ".read": "auth != null", ".write": "auth != null" } } } }
```

보호는 "익명 로그인 + 추측 불가능한 22자 가계부 코드" 조합이다. 코드는 초대 링크(`#l=<코드>`)에만 들어 있고 `ledgers` 루트에는 읽기 권한이 없어 열거되지 않는다.

## 가계부 구조에서 알아둘 것

- **홈 화면 앱(PWA)** — `manifest.webmanifest`(시작·범위 `./` — GitHub Pages 하위 경로와 Netlify 루트 어디서나), `icons/`, `sw.js`(네트워크 우선, 오프라인이면 캐시로 앱 화면만 — 기록은 Firebase에만). 설치 안내 배너는 카톡 인앱(브라우저로 열기 + 링크 복사) / iOS(공유 → 홈 화면에 추가 + 링크 복사) / 안드로이드 크롬(`beforeinstallprompt` → [설치])로 갈리고, 이미 설치된 앱에서는 안 뜬다. 이 줄들은 아티팩트 변형에서 빠진다(`build-artifact.mjs`의 `DROP`)
- **공유 저장 규칙** — 실시간 구독은 가계부 루트에 **하나만**(`subscribeAll`). 쓰기는 항목 하나씩(`entries/<id>`, `pantry/<id>`, `recurring/<id>`)이고 목록 통째로 덮어쓰지 않는다. 값이 하나뿐인 규칙·이름은 `updatedAt`으로 "고치기 시작한 판이 그새 바뀌었으면 덮어쓰지 않고 알린다". 모든 공유 쓰기는 `guarded()`를 지난다 — 10초 타임아웃, 실패하면 반대 쓰기로 되돌림, 머리에 "저장 중…/저장됨/저장 실패". 새 항목 id는 저장 전에 정해 두어 다시 눌러도 한 건만 들어간다
- **화면은 탭 두 개뿐이다** — 가계부(달력 + 입금·지출 한 목록)와 냉장고. 적기·고치기는 전부 ＋ 버튼과 행을 누르면 올라오는 시트에서 한다(입금/지출은 시트 위쪽 토글). 분석·통장 규칙·고정지출·이름·초대 링크·CSV·최근 활동·연결 상태는 ☰ 메뉴 안에 있다. **새 기능은 본문이 아니라 메뉴나 시트에 넣는다** — 화면이 지저분하다는 지적으로 5탭을 2탭으로 줄인 것이다. 본문에 늘 뜨는 배너는 "공유 꺼짐" 하나만 둔다
- **저장소 3단계 폴백** — claude.ai 아티팩트 내장 `db` → Firebase RTDB → 기기별 localStorage. `connectSharedStore()`가 요구하는 인터페이스만 맞추면 어댑터를 갈아끼울 수 있다 (`rtdbAdapter()` 참고)
- **연결 실패는 조용히 넘기지 않는다** — `initFirebase()`가 실패 이유를 `fbFailReason`에 담아 메뉴 맨 아래(`#footNote`)에 띄우고, 본문의 "공유 꺼짐" 배너 [자세히]가 그리로 데려간다. 새 실패 코드를 만나면 `FB_ERR_MSG`에 사람이 읽을 문구로 추가한다
- **공유 데이터는 신뢰하지 않는다** — 렌더는 전부 `textContent`. 사용자 문자열에 `innerHTML`을 쓰지 않는다
- **계산 엔진은 `eval()`을 쓰지 않는다** (`/*CALC_START*/` 구간). 계산 결과가 공유 저장소를 거쳐 상대방 화면에도 렌더되기 때문이다
- 사진 인식은 아티팩트에서는 Claude(`sample`), 그 밖에서는 브라우저 OCR로 동작한다. CSV 내보내기는 `downloads` 캐퍼빌리티가 없으면 Blob 다운로드로 폴백하고, **CSV 가져오기**(`parseCsv`, `/*CSV_START*/` 구간)는 어디서나 된다 — 이미 있는 기록·파일 안 중복은 미리보기에서 체크 해제된 채로 보여 준다
- **냉장고**(화면 이름. 데이터는 예전 이름 그대로 `pantry` 컬렉션 — **경로를 바꾸면 기존 기록이 안 보인다**) — 산 물건과 유통기한을 D-day로 본다. 지출과 별개라 한쪽을 지워도 다른 쪽은 남는다. 유통기한은 `/*EXPIRY_START*/` 구간이 정한다: 텍스트에 적힌 실제 날짜 → 이름 키워드 추정(`guessed:true`, 화면에 "기한 추정" 표시) → 모르면 빈칸. **모르는 이름에 기본값을 채우지 않는다** — 멀쩡한 걸 버리거나 상한 걸 먹게 만든다. 닫힌 페이지는 알림을 못 보내므로 열었을 때 냉장고 탭 안 알림과 탭 배지로만 알린다

## 카톡 공유 문구

`kakaoText()` 하나가 유일한 출처다 — 사이트의 공유 버튼도, 딜 등록 워크플로가 이슈에 남기는
답글도 같은 함수를 쓴다 (`loadBrowserContext()` 가 `assets/app.js` 를 그대로 읽는다).
순서는 **고지 → 상품 → 안내**이고, 고지가 맨 위인 것은 공정위 표시가 스크롤 없이 보여야 하는데
카톡이 긴 글을 접어 버리기 때문이다. 첫 줄은 `site.js` 의 `shareIntro` 다 — `disclosure` 는
"이 사이트의…" 로 시작해 메시지에는 안 맞아서 따로 둔다. **둘 다 지우지 말 것.**

## `.claude/skills/` — 설치된 에이전트 스킬 29개

`.claude/skills/<이름>/SKILL.md` 29개가 들어 있다. 이 앱들과는 무관한, 작업 습관용 도구다. 28개는 `LilMGenius/paperthin` 카탈로그 전체이고 `find-skills` 하나만 다른 생태계에서 왔다 — 규약이 달라(H1을 쓴다) 의도된 예외이니 paperthin 모양으로 "고치지" 말 것.

**사람만 부를 수 있는 12개는 에이전트의 스킬 목록에 아예 안 보인다.** 프론트매터에 `disable-model-invocation: true`가 있으면 그렇다. 무엇이 들어 있는지 알려면 목록이 아니라 디렉터리를 봐야 한다.

- 모델이 스스로 호출(17): `aim` `autobahn` `catchup` `detool` `factchk` `find-skills` `mandela` `modelchk` `nba` `re0` `re0-loop` `re0-memo` `re0-work` `readchk` `shower` `sip` `ssotize`
- 사람만 호출(12): `debloat` `dedash` `feynman` `hate` `macrothink` `prism` `re0-git` `re0-merge` `re0-plan` `re0-release` `re0-upgrade` `reorder`

사람만 호출하는 스킬은 에이전트가 대신 실행하지 않는다 — `sip`과 `nba`가 각각 그렇게 못박아 뒀다. 사람이 부를 스킬이라고 알려 주기만 한다.

`SKILL.md`를 고칠 일이 생기면 모양을 맞춘다: 프론트매터(`name`은 디렉터리명과 일치, `description`, 사람만 호출이면 `disable-model-invocation: true`), 그 아래 한 줄짜리 명령문, 그다음 `## Goal` `## Workflow` `## Rules` `## Verification`. H1은 쓰지 않고, 한 문단·한 항목은 줄바꿈 없이 한 줄에 쓴다 (29개 중 28개가 그렇게 돼 있다). `description`은 모델이 그 스킬을 부를지 판단하는 유일한 근거이므로 "무엇을 하는지 + 언제 쓰는지"를 함께 적는다.

**`re0-release`·`re0-plan`·`re0-merge`·`re0-upgrade`는 이 저장소용이 아니다.** paperthin 상위 저장소를 전제로 쓰여서 `plugin.json`, `scripts/catalog.cjs`, `docs/readme/`, `.re0/` 같은 것을 참조하는데 여기엔 없다 (`ledger/`·`v2/`의 `package.json`은 그 구조가 아니다). 그 스킬을 만족시키려고 그런 파일을 만들지 말고, 이 저장소를 `re0-release`로 배포하지 않는다 — 배포는 위의 **가계부 배포 절차**를 따른다.

## 커밋·PR

커밋 메시지는 무엇이 왜 바뀌었는지를 산문으로 쓴다 (`git log` 참고). PR은 초안으로 열고, 검증 결과를 본문에 남긴다.
