# CleanDr8282.github.io

깃허브 Pages 사이트 모음.

| 경로 | 사이트 | 설명 |
|---|---|---|
| `/` | 원룸투룸 청소박사 | 대전 전 지역 원룸·투룸 맞춤 청소, 폐기물 처리, 생활 심부름 — 고객용 간편 예약 페이지 |
| `/jeong-tamjeong/` | 정탐정 고민 상담소 | 부부·이성·가족·금전 고민 비밀 상담. 가명 상담 가능, 합법적 사실확인 안내. 전화 010-5431-2360 / hoodnavor@gmail.com |
| `/ai-yutong/` | AI유통 | AI 친화 커머스 스토어 — 유통백화점 31개 상품, 자연어 검색·장바구니·주문/반품 접수, AI 에이전트용 products.json·ai-tools.json·llms.txt 공개 |
| `/100man-patent/` | 100만 특허, 10만 상표 | 특허출원 100만원·상표출원 10만원 — 특허·상표 출원 상담 접수, 실시간 신청 현황, 지식재산처·KIPRIS 바로가기 |
| `/gaema-park/` | 개마공원 | 반려동물 이별·안락사 상담(협력 동물병원·수의사 연계), 운구·화장 장례, 노령견·노령묘 용품 — 24시간 비대면 의뢰. 010-5431-2360 / hoodnavor@gmail.com |

## 원룸투룸 청소박사

- 서비스 지역: 대전광역시 전 지역
- 전화 상담: 010-8676-2942
- 이메일: hoodnavor@gmail.com
- 접수: Google Apps Script 웹앱(`AKfycbzARBEkivQTyb-h17fN6rGxokX7RrvhKZBjZn36ptWVxq2aDOn_rnTV_v5YDFfkx_14`) → 접수 대장 시트 기록 + hoodnavor@gmail.com 알림 메일, `mailto:` / `tel:` 백업
- 원본 파일: `work/cheongso-baksa-web/index.html`

## 정탐정 고민 상담소 (2026-12-16 추가)

- 주소: https://cleandr8282.github.io/jeong-tamjeong/
- 전화: 010-5431-2360
- 이메일: hoodnavor@gmail.com
- 접수: FormSubmit(`formsubmit.co/ajax/4d349f6099766adab3bc327c95a60544`) + `mailto:` / `tel:` 백업
- PWA: `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `icon-180.png`
- 원본 파일: `work/jeong-tamjeong-web/index.html` (소스), `work/jeong-tamjeong/index.html` (피클 미니앱 원본)

웹사이트: https://cleandr8282.github.io

## 개마공원 (2026-12-16 추가)

- 주소: https://cleandr8282.github.io/gaema-park/
- 반려동물 이별·안락사 상담(협력 동물병원·수의사 연계), 운구·화장 장례, 강아지·고양이 용품
- 전화 010-5431-2360 / 이메일 hoodnavor@gmail.com
- 접수: FormSubmit AJAX(`https://formsubmit.co/ajax/4d349f6099766adab3bc327c95a60544`) → hoodnavor@gmail.com 메일
- 원본 파일: `work/gaema-park/index.html`(피클 미니앱) → `work/gaema-park-web/build_web.py`가 `work/gaema-park-web/index.html`(공개 웹) 생성

## 100만 특허, 10만 상표 (2026-12-17 추가)

- 주소: https://cleandr8282.github.io/100man-patent/
- 상담 메일: sungeneip@gmail.com / 문자: 010-8676-2942
- 접수: Google Apps Script 웹앱 `AKfycbyTy2ashcOgZ1q8kyelhHuQbQtyjBw7eEdQns-ShTShJGusxeUDKzA2WTQiIpDdvGTpKQ` → 「100만특허 10만 상표 접수 대장」 시트 기록 + sungeneip@gmail.com 알림 메일
- 원본 파일: `work/100man-patent-web/index.html` (공개 웹), `work/100man-patent-miniapp/` (피클 미니앱)

## AI유통 — AI 커머스 스토어 (2026-12-17 추가)

- 주소: https://cleandr8282.github.io/ai-yutong/
- 상품: 스마트스토어 '유통백화점'(https://smartstore.naver.com/utongkroup) 31개 전부 (생활·욕실 4 / 실버·시니어 10 / 반려동물 9 / 아기·완구 6 / 홍삼·식품 2)
- AI 엔드포인트: `/ai-yutong/products.json`(카탈로그 31건) · `/ai-yutong/ai-tools.json`(search_products·create_order·request_return) · `/ai-yutong/llms.txt`
- 화면: 👤 쇼핑 모드(자연어 검색·카테고리·장바구니·주문 요청·반품 접수·스마트스토어 바로구매) / 🤖 AI Agent 모드(API 키 발급 시뮬레이터·JSON 뷰어·에이전트 실행 테스트)
- 브랜드: AI유통 · AI COMMERCE PLATFORM (다크 네이비 #0B1120 + 시안 블루 #00D4FF). 로고 `assets/logo.png`·`assets/logo-lockup.png`·공유 카드 `assets/og.png`
- 표기 규칙: 주문 접수번호 `AIY-…`, API 키 `aiyt_live_…`, 인증 헤더 `X-AIYUTONG-KEY`, 상품 id `aiyt-…`
- 원본: `work/ai-yutong/template.html` + `work/ai-yutong/build.py`(브랜드 자산은 `make_brand.py`) → `work/ai-yutong/app/`(페이지·이미지), `work/ai-yutong/pub/`(JSON·llms.txt). `work/ai-yutong/deploy.sh`로 이 폴더에 배포
- 피클 미니앱: `pickle://mini-app?id=f58d2d74-d128-43d8-8da9-b0650af139b5`
