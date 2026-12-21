# 소반 FDA 라벨 점검기 — 배포 가이드 (DEPLOY)

**소반 파트너스 (Soban Partners) · Soban FDA Label & FSVP Pre-Check** — 한국 식품 제조·수출사가 미국 수출 전에 라벨·성분·FSVP/FCE 준비 상태를 1분 만에 점검하는 B2B SaaS 페이지입니다.

- 파일: `mini-apps/soban-fda-check/index.html` — **단일 HTML 파일**입니다. 서버·빌드·외부 라이브러리가 필요 없습니다. 파일 하나만 정적 호스팅에 올리면 바로 판매용 페이지가 됩니다.
- **v2 사이트 구성 (2026-12-20):** `index.html`(프리미엄 B2B 랜딩 + FDA 라벨 점검기 `#checker` + 요금제 `#plans` + 이용 신청 `#join`), `tariff.html`(관세·수입원가 계산기), `qna.html`(Q&A·규정 원문 링크), `terms.html`(이용약관·환불정책·면책), `library.html`(자료실 — 무료 체크리스트 `D5` + 유료 자료 14종, `$199 Pro` 구독 시 전체 잠금 해제). 다섯 페이지 모두 4개국어(KO·EN·JA·ZH)를 지원하며 `soban_lang` 설정을 공유합니다. 모든 페이지가 단일 HTML(인라인 CSS·JS)이라 그대로 정적 호스팅에 올리면 됩니다.
- **자료실(`library.html`)과 에셋:** 유료·무료 파일과 미리보기 이미지는 `soban-fda-check-deploy/library-assets/`(`downloads/` 4개, `files/` 56개, `preview/` 228개, 약 60MB)에 있습니다. `mini-apps/soban-fda-check/`에는 HTML만 두고, 배포 전 `scratch/soban_v2/build_all.py` → `scratch/soban_v2/sync_site.py`로 HTML 동기화와 에셋 복사를 함께 실행합니다. `library.html`은 `?unlocked=1&plan=199`(Stripe Pro 결제 복귀)에서 `soban_unlocked=199`·`soban_pro_unlocked=1`을 저장해 유료 14종의 4개국어 다운로드 버튼을 열고, `$49` 단건만 결제된 브라우저에는 `$199 Pro 구독하고 전체 무료 받기` 버튼을 보여 줍니다. `?soban_owner=1`(또는 Pickle 미니앱)에서는 소유자 전용 막대에서 Pro 잠금 상태를 전환해 테스트할 수 있습니다(일반 방문자에게는 숨김).
- 결제 리다이렉트 호환: Stripe Payment Link 2건의 완료 리다이렉트(`?unlocked=1&plan=49` / `plan=199`)는 기존처럼 `index.html`에서 잠금을 즉시 해제하고 `#checker` 결과 영역으로 스크롤합니다.
- 문의/신청 폼(`#join`): ⚙️ 설정의 n8n Webhook이 저장돼 있으면 `join_request` JSON을 POST하고, 없으면 입력 내용을 담은 `mailto:info@sobanpartners.com` 링크를 만들어 엽니다.
- 테스트: `tests/soban-fda-check/`의 5개 Playwright 스크립트(`test_stripe_defaults.py`, `test_i18n.py`, `test_pdf_download.py`, `test_nutrition_label.py`, `test_site_pages.py`).
- **4개국어(KO · EN · JA · ZH) 지원:** 헤더의 언어 선택으로 한국어·영어·일본어·중국어 UI를 전환하며, `?lang=en` / `?lang=ja` / `?lang=zh` 링크로 해외 고객에게 바로 공유할 수 있습니다. 일본어·중국어 원재료명도 9대 알레르겐·USDA FSIS 감지에 반영되고, 수출용 FDA 라벨 초안은 항상 영문입니다.
- Pickle 미니앱으로도 등록되어 있어 태완님 휴대폰에서 바로 테스트할 수 있습니다.

---

## 1. 먼저 Pickle에서 테스트

1. 앱에서 미니앱 **소반 FDA 라벨 점검기**를 엽니다.
2. 상단의 **판매자 미리보기** 스위치를 켜면 결제 잠금 없이 **전체 리포트**(전체 체크리스트 + 영문 라벨 초안 + 인쇄 버튼)를 볼 수 있습니다. 끄면 고객이 보는 무료 화면(점수 · 알레르겐 · 상위 리스크 2개 + 잠금 카드)으로 돌아갑니다.
3. 샘플 3종(상온 떡볶이 / 조미김 스낵 / 어묵)을 눌러 점수·경고 변화를 확인합니다.
   - 상온 떡볶이 → **32점 · 통관 보류 고위험** (FCE/SID · FFR · FSVP 미완료, 나트륨 주의)
   - 조미김 스낵 → **100점 · 통관 양호**
   - 어묵 → **72점 · 보완 필요** (FSVP 미지정, 나트륨 주의)
4. 무료 화면에서 `$49` / `$199` 버튼을 누르면 **기본값으로 심어 둔 라이브 Stripe Payment Link**가 새 창으로 열립니다. ⚙️ **결제·웹훅 설정**에서 두 입력칸을 비우고 저장하면 **데모 모드**로 동작해 버튼을 누를 때 즉시 잠금이 해제되며, “데모 결제 상태 초기화”로 다시 잠글 수 있습니다.

> Pickle 미니앱은 보안상 외부 네트워크(Stripe 이동, n8n fetch)가 막혀 있습니다. **실제 고객 결제·리드 수집은 아래처럼 이 파일을 정적 사이트로 호스팅한 주소에서 동작합니다.**

---

## 2. 정적 사이트로 호스팅하기

`index.html` 한 파일만 올리면 됩니다. 아래 아무거나 하나를 고르세요.

### A. DigitalOcean App Platform (추천 — n8n을 이미 DO에서 돌리고 있다면 같은 콘솔에서 관리)

1. DigitalOcean 콘솔 → **Create → App**.
2. 소스로 GitHub 저장소(예: `soban-fda-check`)를 연결하거나, **Upload files**로 `index.html`을 올립니다.
3. 설정: **Type = Static Site**, **Build command 없음**, **Output directory = `/`** (또는 파일이 있는 폴더).
4. **Deploy** → `https://<앱이름>.ondigitalocean.app` 주소가 나옵니다.
5. (선택) Settings → Domains에서 `check.sobanpartners.com` 같은 도메인을 연결합니다. HTTPS는 자동 발급됩니다.

> DO Spaces + CDN을 써도 됩니다: Space를 Public으로 만들고 `index.html` 업로드 → CDN 활성화. 다만 App Platform이 배포·도메인 관리가 더 간단합니다.

### B. Vercel

```bash
cd mini-apps/soban-fda-check
npx vercel --prod        # Framework: Other, Build command: 없음, Output: .
```
또는 vercel.com에서 저장소를 Import하고 Framework Preset을 “Other”로 두고 배포합니다.

### C. GitHub Pages

1. `index.html`을 공개 저장소 루트에 푸시합니다.
2. 저장소 → **Settings → Pages → Deploy from a branch → main / (root)**.
3. `https://<계정>.github.io/<저장소>/` 주소로 열립니다.
   - 고객용 도메인은 Pages의 Custom domain에 `check.sobanpartners.com`을 넣고 DNS CNAME을 연결합니다.

### 배포 후 확인
- 휴대폰·PC 브라우저에서 주소를 열어 샘플 3종, 잠금 카드, 인쇄(PDF 저장)가 동작하는지 확인하세요.
- 일반 방문자에게는 **판매자 미리보기** 토글과 ⚙️ 설정 버튼이 보이지 않습니다. 저장된 `soban_admin` 값이나 `?admin=1` 파라미터만으로는 공개 사이트에서 잠금이 해제되지 않습니다.
- 판매자(태완님)용 링크는 주소 끝에 `?soban_owner=1`을 붙이면 판매자 토글과 설정 버튼이 표시됩니다. (예: `https://sobanpartners.com/?soban_owner=1`, Pickle 미니앱에서는 자동 표시) 토글을 켜면 판매자 미리보기(전체 공개)가 열립니다.
- 초기화가 필요하면 `?demo=1`로 열면 판매자 모드·결제 잠금이 모두 해제됩니다.

---

## 3. Stripe Payment Link 연결

1. Stripe 대시보드 → **Product catalog → Add product**.
   - **Soban FDA Full Report** — One-off, **$49**
   - **Soban Pro** — Recurring, **$199 / month**
2. 각 상품에서 **Create payment link** → 링크 생성.
3. **After payment → Don't show confirmation page → Confirmation page → Add a custom URL**에 호스팅 주소를 넣습니다:
   - $49 링크: `https://check.sobanpartners.com/?unlocked=1&plan=49`
   - $199 링크: `https://check.sobanpartners.com/?unlocked=1&plan=199`
4. 이 페이지의 ⚙️ **결제·웹훅 설정**에 두 Payment Link 주소를 붙여넣고 **저장**.

> **기본값으로 심어진 라이브 Payment Link (2026-12-20):**
> - $49 단건 (`Soban FDA Full Report`): `https://buy.stripe.com/3cIdR94XMbLB58GcXv8IU00`
> - $199/월 (`Soban Pro`): `https://buy.stripe.com/9B6dR92PEdTJcB89Lj8IU01`
>
> 방문자의 브라우저에 `soban_settings`가 저장돼 있지 않으면 이 두 링크가 자동으로 쓰입니다. 링크를 바꾸려면 ⚙️ **결제·웹훅 설정**에서 새 주소를 넣고 **저장**하세요. 입력칸을 비워 저장하면 그 브라우저에서는 데모 모드로 전환됩니다.

이제부터 고객이 `$49 전체 리포트` 버튼을 누르면 Stripe 결제 페이지가 새 창으로 열리고, 결제 완료 후 리다이렉트 주소(`?unlocked=1`)로 돌아와 전체 리포트가 열립니다. 동시에 결제 클릭 시 리드 정보(이메일·회사명 + 점검 요약)가 n8n으로 POST됩니다.

> **참고(보안 강도):** 위 `?unlocked=1` 방식은 서버 없는 정적 페이지용 간편 게이트입니다. 매출이 커지면 Stripe Webhook → n8n → 서명된 1회용 URL(또는 회원 로그인)로 바꾸는 것을 권장합니다. n8n에서 Stripe `checkout.session.completed` 이벤트를 받아 이메일로 리포트를 보내는 흐름을 같은 워크플로에 붙이면 더 안전합니다.

---

## 4. DigitalOcean n8n Webhook 연결

1. DigitalOcean의 n8n 워크플로에서 **Webhook** 노드를 추가합니다.
   - HTTP Method: **POST**
   - Path: `soban-fda-check`
   - Respond: **Immediately**
   - Allowed Origins (CORS): `*` (또는 `https://check.sobanpartners.com`)
2. 노드를 활성화/저장하면 나오는 **Production URL**을 복사합니다. 예:
   `https://n8n.your-domain.com/webhook/soban-fda-check`
3. 이 페이지의 ⚙️ **결제·웹훅 설정 → n8n Webhook URL**에 붙여넣고 **저장** → **웹훅 테스트 전송**으로 `전송 완료 (HTTP 200)`을 확인합니다.
4. Webhook 뒤에는 원하는 노드를 붙이면 됩니다: Google Sheets/Notion 고객 리스트 기록, Slack/Telegram 알림, `info@sobanpartners.com`으로 메일 발송, Stripe 결제 확인 후 리포트 자동 회신 등.

### Webhook으로 오는 JSON 예시

```json
{
  "source": "soban-fda-check",
  "event": "checkout_clicked",
  "plan": "$49",
  "at": "2026-12-19T15:20:00.000Z",
  "lead": { "email": "buyer@example.com", "company": "Hanmi Foods" },
  "product": {
    "nameKr": "상온 떡볶이 (즉석조리)",
    "nameEn": "Ambient Tteokbokki (Spicy Rice Cake)",
    "category": "떡볶이·소스·HMR",
    "storage": "상온",
    "channel": "H Mart·에스닉",
    "netWeight": "200g"
  },
  "result": {
    "score": 32,
    "grade": "통관 보류 고위험",
    "gradeKey": "bad",
    "counts": { "critical": 3, "warning": 1, "pass": 7, "info": 1 },
    "allergens": ["Wheat", "Soy", "Sesame"],
    "allergenStatement": "Contains: Wheat, Soy, Sesame.",
    "netWeightLabel": "NET WT 7.05 OZ (200 g)",
    "issues": [
      { "severity": "critical", "id": "fce-sid", "title": "FCE/SID 미제출 — 상온 산성화·저산성 식품", "cfr": "21 CFR 108.25 / 113 / 114" }
    ]
  }
}
```

- `event`은 `checkout_clicked`(결제 버튼 클릭) 또는 `test`(설정의 “웹훅 테스트 전송”)입니다.
- n8n Google Sheets 노드로 바로 넣을 때 쓸 수 있는 평탄화 필드: `{{ $json.lead.email }}`, `{{ $json.lead.company }}`, `{{ $json.product.nameEn }}`, `{{ $json.result.score }}`, `{{ $json.result.grade }}`, `{{ $json.result.allergenStatement }}`.

---

## 5. 설정 · 저장 값

이 페이지는 서버가 없고 브라우저 `localStorage`에만 저장합니다.

| 키 | 내용 |
|---|---|
| `soban_settings` | `{ "stripe49": "...", "stripe199": "...", "webhook": "..." }` — 저장 전에는 위 라이브 Stripe 링크가 기본값으로 사용됨. 저장된 값이 빈 문자열이면 데모 모드 |
| `soban_admin` | 판매자 미리보기 켜짐(`"1"`) / 꺼짐(`"0"`) |
| `soban_unlocked` | 데모 결제로 잠금 해제된 플랜 (`"49"` 또는 `"199"`) |
| `soban_pro_unlocked` | 자료실 Pro 잠금 해제 표시 (`"1"`) — `?unlocked=1&plan=199` 복귀 시 `soban_unlocked=199`와 함께 저장 |
| `soban_lead` | `{ "email": "...", "company": "..." }` |
| `soban_form` | 마지막으로 입력/점검한 제품 정보 |
| `soban_lang` | 선택한 언어 (`ko` / `en` / `ja` / `zh`, 기본값 `ko`) |

URL 파라미터: `?soban_owner=1` 판매자 전용 UI(판매자 미리보기 토글·설정 버튼) 표시, `?unlocked=1&plan=49` 결제 완료 후 잠금 해제, `?demo=1` 판매자 모드·결제 잠금 초기화, `?lang=ko|en|ja|zh` 언어 지정(해외 고객에게 언어별 링크를 바로 공유). `?admin=1`은 `?soban_owner=1` 또는 Pickle 미니앱 환경에서만 판매자 미리보기를 켭니다.

---

## 6. 고객에게 공유하기

- **Pickle 안에서 공유:** 미니앱 화면의 ⋯ 메뉴 → **Share**에서 초대(같은 Pickle 사용자) 또는 보기 전용 링크를 켤 수 있습니다. (`pickle://mini-app?id=...` 주소는 태완님 기기 전용이라 고객에게 보내면 안 됩니다.)
- **외부 고객(한국 제조·수출사)에게 판매:** 위 정적 호스팅 주소를 공유하세요. 이 주소에서는 Stripe 결제·n8n 리드 전송이 정상 동작합니다.
- 결제 후 문의·대행 서비스 연결: `info@sobanpartners.com` (기본 점검 $99~ / 프로페셔널 $199~).

---

## 7. 점검 로직 요약 (참고)

- **4개국어 지원 (KO · EN · JA · ZH):** 상단 헤더의 언어 선택(`한국어 / English / 日本語 / 中文`)으로 UI·샘플·점검 결과·잠금 카드·설정·인쇄 리포트가 바뀝니다. 선택은 `localStorage` `soban_lang`에 저장되고 `?lang=en` 같은 쿼리로도 지정할 수 있습니다. **출력용 FDA 라벨 초안(Nutrition Facts PNG/SVG, `Contains: ...`, `NET WT ...`)은 미국 21 CFR 101 요구에 따라 모든 언어에서 영문 그대로** 유지됩니다. 샘플 3종은 선택한 언어의 실제 원재료명(일본어·중국어 포함)으로 불러옵니다.
- **9대 알레르겐**(FALCPA 8종 + FASTER Act 참깨): 우유·계란·생선·갑각류·견과류·땅콩·밀·대두·참깨를 **한글/영문/일본어/중국어** 원재료명에서 감지하고 `Contains: ...` 문구를 생성합니다. (예: `Contains: Fish (Pollock), Crustacean Shellfish (Crab), Wheat, Soy.`)
  - 일본어: 小麦·大豆·醤油·味噌·牛乳·卵·落花生·ピーナッツ·くるみ·アーモンド·ごま·胡麻·ごま油·えび·海老·かに·蟹·魚·かつお·さば·たら·牛肉·ビーフ·鶏肉·チキン·豚肉·ポーク·ゼラチン 등 (乳化剤·乳酸菌·豆乳·カニカマ 오탐 제외)
  - 중국어: 小麦·面粉·大豆·黄豆·酱油·豆瓣酱·牛奶·乳粉·奶油·鸡蛋·花生·核桃·杏仁·芝麻·香油·麻油·虾·蟹·鱼·鱼露·牛肉·鸡肉·猪肉·猪油·明胶 등 (植脂奶油·蟹肉棒·鱿鱼 오탐 제외)
- **USDA FSIS 함정:** 쇠고기·사골·우지·닭·치킨스톡·돼지고기·젤라틴 등 육류·가금·계란 가공 성분 감지 시 위험 경고 (일본어 牛肉·ビーフ·鶏肉·チキン·豚肉·ポーク·ゼラチン, 중국어 牛肉·鸡肉·猪肉·猪油·明胶 등 포함).
- **FCE/SID 함정:** 상온 + 떡볶이·소스·HMR / 김치·발효 / 음료·차 인데 FCE/SID 미체크 시 위험 경고 (21 CFR 108.25 / 113 / 114).
- **21 CFR 101 표시 규칙:** 내용량 이중 표기(`NET WT X OZ (Y g)` / `NET X FL OZ (Y mL)`), Added Sugars 줄, 1회 제공량 RACC 범위, 영문 제품명(PDP), FFR·FSVP.
- **점수:** 100점에서 위험 −20, 주의 −8. 80점↑ `통관 양호`, 50점↑ `보완 필요`, 그 미만 `통관 보류 고위험`.
- **잠금:** 무료는 점수·등급·알레르겐 요약·상위 2개 항목만. 전체 체크리스트·영문 라벨 초안(Contains / NET WT / Nutrition Facts)·인쇄(PDF)는 $49 / $199 잠금 해제 후 공개.

> ⚠️ 이 도구는 사전 점검 참고용이며 FDA·USDA의 공식 판정을 대체하지 않습니다. RACC 값은 21 CFR 101.12를 카테고리별로 단순화한 참고값이고, 규정·기준치는 바뀔 수 있으니 실제 라벨·통관 전에는 최신 FDA 자료와 수입자 확인이 필요합니다.

---

## 8. 자동 테스트 결과 (2026-12-19)

Playwright(Chromium headless)로 모바일 390×844 / 데스크톱 1280×900에서 검증했습니다.

- `tests/soban-fda-check/test_nutrition_label.py` — **58개 항목 모두 통과, 콘솔 오류 0건.**
- `tests/soban-fda-check/test_i18n.py` — **4개국어 검증 12개 그룹 모두 통과, 콘솔 오류 0건.**

### 8-1. 라벨·규제 로직 (test_nutrition_label.py)

- 샘플 3종 점수: 떡볶이 32(고위험) / 조미김 100(양호) / 어묵 72(보완 필요)
- 알레르겐: 한글·영문 키워드 9종, 참깨 별도 문구, `Contains:` 문구 정확 일치
- USDA FSIS(사골·쇠고기·치킨스톡·닭육수) 감지 경고
- FCE/SID(상온 떡볶이·음료) 경고, 냉장/냉동 시 비해당 처리
- 내용량 환산: 200g → `NET WT 7.05 OZ (200 g)`, 400g → `14.11 OZ`, 250mL → `NET 8.45 FL OZ (250 mL)`, 567g → `1 LB 4 OZ`, 1000g → `2 LB 3.27 OZ`
- RACC: 140g/140g·85g/85g·5g/3g(김 시트) 통과, 범위 밖 경고
- 오탐 방지: 메밀가루·코코넛크림·해바라기레시틴·물고기·들깨 → 9대 알레르겐 미검출, 들깨/연체류는 별도 안내
- 잠금/해제: 무료 상위 2개만 표시 → 판매자 미리보기 토글 → 데모 결제 $199 해제 → 재잠금, `?unlocked=1&plan=49` 쿼리 해제
- 설정 저장(localStorage), 잘못된 이메일 차단, 새로고침 후 상태 유지, 가로 넘침 없음
- 인쇄 미디어에서 전용 리포트 표시, PDF 3페이지 생성 확인
- n8n 목 서버로 웹훅 POST(HTTP 200) 및 Stripe 링크 팝업 오픈 확인

### 8-2. 4개국어 (test_i18n.py)

- 헤더 언어 선택 기본값 `ko`, `?lang=ko|en|ja|zh` 링크·`soban_lang` 저장·새로고침 유지
- ko→en→ja→zh→ko 전환 시 헤더·샘플·3단계 폼 라벨/플레이스홀더/선택옵션·등급·리스크 항목·잠금 카드·설정 모달·인쇄 리포트 제목까지 번역, `undefined`·원시 i18n 키·비한국어 화면의 한글 잔여 0건
- 일본어·중국어 원재료 목록 → 9대 알레르겐 9종 감지 + 정확한 영문 `Contains:` 문구 + USDA FSIS 경고(해당 언어 UI)
  - JA: `Contains: Milk, Egg, Fish (Bonito, Mackerel, Cod), Crustacean Shellfish (Shrimp, Crab), Tree Nuts (Almond, Walnut), Peanuts, Wheat, Soy, Sesame.`
  - ZH: `Contains: Milk, Egg, Fish, Crustacean Shellfish (Shrimp, Crab), Tree Nuts (Almond, Walnut), Peanuts, Wheat, Soy, Sesame.`
- 오탐 방지: 乳化剤·乳酸菌 / 植脂奶油·蟹肉棒·鱿鱼 → 9대 알레르겐·FSIS 미검출
- 4개 언어 모두 Nutrition Facts PNG(1140px)·SVG 정상 렌더, 라벨 내부 텍스트는 전부 영문(한글·한자·가나 0건), `Contains:`/`NET WT 7.05 OZ (200 g)` 영문 유지
- 사용자 입력(직접 수정한) 데이터는 언어 전환 후에도 보존
- 모바일 390px에서 4개 언어 모두 가로 넘침 없음, 언어 선택 44px 탭 타깃
- 참고: 라벨 PNG 캔버스를 재사용하도록 개선해 페이지를 여러 번 새로고침해도 메모리 누수가 없습니다.
