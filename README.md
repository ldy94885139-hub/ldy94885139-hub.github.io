# 생활계산소 (루트 사이트)

`https://ldy94885139-hub.github.io/` — 바이크 유지비 · 연봉 실수령액 · 퇴직금 계산기와 2026년 기준 생활 가이드를 한곳에 둔 정적 웹사이트입니다. 서버·데이터베이스·빌드 도구 없이 파일을 그대로 올리면 동작합니다.

## 파일 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 홈. 계산기 3종 + 계산 기준 설명 + FAQ + 생활가이드 링크 |
| `guide-bike.html` | 이륜차 취득세·자동차세·보험료·유류비 가이드 |
| `guide-salary.html` | 2026년 연봉 실수령액·4대보험 가이드 |
| `guide-severance.html` | 퇴직금·퇴직소득세·IRP 가이드 |
| `faq.html` | 자주 묻는 질문 모음 |
| `about.html` | 사이트 소개·계산 원칙·출처 |
| `contact.html` | 문의·오류 제보 안내 (lifecalc.note@gmail.com) |
| `privacy.html` | 개인정보처리방침 |
| `terms.html` | 이용약관 |
| `style.css` | 전체 디자인(반응형) |
| `app.js` | 계산 로직과 화면 연결 |
| `ads.txt` | Google AdSense 게시자 확인 파일 (pub-5375230557398600) |
| `google92cb03487f1c9454.html` | Google Search Console 소유확인 파일 |
| `sitemap.xml` · `robots.txt` | 검색 로봇 안내 |
| `404.html` | 없는 주소 안내 |

## 보존해야 하는 항목

- `index.html`의 네이버 서치어드바이저 소유확인 메타 태그(`naver-site-verification`)
- `google92cb03487f1c9454.html`
- `ads.txt` (`google.com, pub-5375230557398600, DIRECT, f08c47fec0942fa0`)
- 각 페이지 `<head>`의 Google AdSense 메타 태그·스크립트 (`ca-pub-5375230557398600`)

## 요율을 수정할 때

`app.js` 상단에 모여 있습니다. 세율이나 요율이 바뀌면 `index.html`과 가이드 문서의 표·설명도 함께 고치고, 각 페이지의 ‘최종 확인’ 날짜를 갱신합니다.
