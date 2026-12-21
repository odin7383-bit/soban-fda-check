# Soban Partners — sobanpartners.com

한국 식품·음료 기업을 위한 미국 수출 규제 컨설팅 SaaS 사이트입니다.

- 라이브 사이트: https://sobanpartners.com/
- `index.html` — 프리미엄 B2B 랜딩(Hero · Compliance Facts · 검토 범위 6영역 · 정확성 안전장치 5항목 · FDA 라벨 점검기 `#checker` · 요금제 `#plans` · 이용 신청 `#join`)
- `tariff.html` — 관세·수입원가(Landed Cost) 계산기 (떡볶이·김치·조미김·어묵·소스류 HTS/MFN 예시, MPF·HMF 반영)
- `qna.html` — Q&A 12문항 + eCFR·FDA·USDA·주(州) 규제 원문 링크 30여 건
- `terms.html` — 이용약관·환불정책·면책조항
- `library.html` — 자료실(무료 체크리스트 `D5` + 유료 자료 14종, 미리보기 모달, `$199 Pro` 구독 시 전체 무료 잠금 해제)
- `library-assets/` — 자료실 파일(`downloads/`·`files/`·`preview/`) — GitHub Pages에서 `library.html`이 상대 경로로 내려받습니다.
- `og-image.png` · `favicon.ico` · `robots.txt` · `sitemap.xml` — 공유(OG) 카드 이미지(1200×630), 파비콘, 크롤러 안내·사이트맵.
- 모든 페이지가 단일 HTML(인라인 CSS·JS)로 동작하며 4개국어(KO·EN·JA·ZH)를 지원합니다.
- 라이브 Stripe Payment Link: $49 단건 → `?unlocked=1&plan=49`, $199/월 PROFESSIONAL → `?unlocked=1&plan=199` 로 돌아와 잠금을 즉시 해제합니다.
- 배포·Stripe·n8n 웹훅 설정 방법은 [DEPLOY.md](DEPLOY.md)를 참고하세요.
