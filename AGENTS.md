# tjdrhs90.github.io — 이 레포에서 일하기 전에

GitHub Pages 로 나가는 앱 지원·개인정보처리방침 사이트. **공개 저장소다** — 키·내부 수치·내부 경로를 넣지 않는다.

## 파일
- `index.html` — 지원 페이지(스토어의 지원·마케팅 URL)
- `privacy/index.html` — 공통 개인정보처리방침(스토어의 개인정보처리방침 URL). 다국어. 크롬 확장 '여름이 마우스 커서'의 번역 전송 고지도 8항에 있다(확장 동작이 바뀌면 같이 고친다). 9항(`id="on-device"`, 다른 언어는 `on-device-<언어>`)은 카메라·마이크·사진 접근과 기기 내 AI 처리 — ChallengeMe 의 영상이 기기 밖으로 나가지 않는다는 고지다. 예전에 이 고지가 없어 심사에서 반려됐으므로 빼거나 약하게 고치지 않는다. 앵커 id 도 바꾸지 않는다(옛 전용 주소가 이리로 보낸다). 무료주차 지도(주차장 찾기 앱)의 위치 기기 내 처리 고지도 9항에 있다(`id="parkingmap"`, 다른 언어는 `parkingmap-<언어>`). 택시미터기(`id="taximeter"`)·서울 마버(`id="seoulmabeo"`, 좌표를 서울시 버스 API 로 보냄)의 위치 고지와 Trend Chart(`id="trendchart"` — iOS 의 FCM 푸시 토큰, Android 의 ML Kit GenAI 기기 내 Gemini Nano 요약, iOS Apple Intelligence 기기 내 요약)도 9항에 있다(다른 언어는 `-<언어>`). 8항의 OneTapCopy 클라우드 동기화(Cloudflare Workers·D1, 기본 꺼짐, 기기 암호화)와 1·5항의 예외 문장까지 2026-12-12 에 12개 언어 모두 채웠다 — 미번역 항목 없음. 언어를 더할 때도 12개 언어 전부에 같은 앵커로 넣는다. 10항(`id="bombi"`, 다른 언어는 `bombi-<언어>`, 2026-12-12)은 서버에 계정·대화를 저장하는 유일한 앱 봄비의 수집 항목·미국 서버 이전·탈퇴 시 삭제 범위·이메일 삭제 요청 고지다 — 봄비의 탈퇴 삭제 범위·신고 기능이 바뀌면 같이 고친다. 8항에는 Firebase Analytics 적용 앱(봄비·캣도그·Trend Chart)과 Gemini 로 사진·녹음을 보내는 냉장고 털기·멍냥톡(Cloudflare 중계 경유)이 있다. 1·5·11항의 '단,' 문장이 이 예외를 가리킨다
- `privacy/challengeme/index.html` — 옛 ChallengeMe 전용 방침 주소. 내용은 공통 방침 9항으로 옮겼고 지금은 짧은 요약 + `/privacy/#on-device` 로 보내는 안내 페이지다. 옛 앱 버전·심사 기록에 박혀 있으니 지우지 않는다
- `privacy/silent-camera/index.html` — Softsnap 전용 주소로 12-09 에 잠깐 공개했던 페이지. 규칙(공통 방침 하나, `store-review.md` §4.2)대로 내용은 공통 방침 8항(Firebase Analytics·RevenueCat)·9항(`id="softsnap"`, 다른 언어는 `softsnap-<언어>`)으로 옮겼고, 지금은 `/privacy/#on-device` 로 보내는 안내 페이지다. 지우지 않는다
- `app-ads.txt` — AdMob 판매자 인증. 지우거나 경로를 바꾸면 광고 수익에 영향이 간다
- `googlefa95c62fa1b5ab8d.html` — Google Search Console 소유 확인 파일. 지우지 않는다
- `privacy/?lang=ko` 처럼 `lang` 쿼리를 붙이면 그 언어 탭으로 열린다(기본은 영어). 한국 전용 앱(무료주차 지도)이 이 주소를 쓴다 — 쿼리 처리를 지우지 않는다

## 주의
- 이 URL 들은 앱 수십 개의 스토어 등록 정보와 앱 코드에 박혀 있다. 경로를 바꾸지 않는다.
- push 하면 바로 공개된다.
