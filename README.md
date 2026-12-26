<img src="assets/banner.png" width="100%" alt="정다은. AI 기능을 실제로 쓸 수 있는 서비스로 만드는 백엔드·풀스택 개발자">

<p align="center">
  <a href="https://velog.io/@dandonedan"><img src="assets/btn-blog.png" height="42" alt="기술 블로그"></a>
  <a href="https://github.com/0JDaEun/velog-alert"><img src="assets/btn-velog.png" height="42" alt="Velog Alert 보기"></a>
  <a href="https://sqld-note-lite.vercel.app"><img src="assets/btn-sqld.png" height="42" alt="SQLD NOTE 써보기"></a>
</p>

불편한 점을 발견하면 직접 만듭니다. 요청이 겹치거나 서버가 멈춰도 **데이터가 어긋나지 않는 서비스**에 관심이 많습니다.

<br>

## 대표 프로젝트

<img src="assets/bloome.png" width="100%" alt="BLOOME: 재능 있는 봉사자와 도움이 필요한 단체를 서로 추천하는 플랫폼">

**BLOOME** · 2인 팀 · 2026.12 · 비공개 저장소<br>
`Java 17` `Spring Boot` `MyBatis` `MySQL` `Vue 3` `AWS`

- **양방향 추천**: 재능·관심 분야·시간·지역을 비교해 봉사자와 단체를 서로 추천하고, 그 이유까지 보여 줍니다.
- **AI 비용 관리**: OpenAI 요청 한도와 비용 예약을 DB에 저장해 과도한 호출을 막았습니다.
- **멈춰도 잃지 않는 처리**: 격리 환경에서 DB와 앱을 강제 종료해도 알림 1,500건과 완료 128건을 손실·중복 없이 처리했습니다.
- **동시성 문제 해결**: 동시 가입과 동시 프로필 저장에서 생기던 교착 상태를 고쳤습니다.

<br>

<a href="https://github.com/0JDaEun/velog-alert"><img src="assets/velog-alert.png" width="100%" alt="Velog Alert: PC가 꺼져 있어도 휴대폰으로 오는 Velog 새 소식 알림"></a>

**[Velog Alert](https://github.com/0JDaEun/velog-alert)** · 개인 · 2026.09 ~ · [개발기 읽기](https://velog.io/@dandonedan/Velog-%EC%95%8C%EB%A6%BC-%EC%99%9C-%EC%97%86%EC%A7%80-%EC%A7%81%EC%A0%91-%EB%A7%8C%EB%93%A4%EC%96%B4%EB%B3%B8-Chrome-Extension%EB%B6%80%ED%84%B0-%EB%AA%A8%EB%B0%94%EC%9D%BC-%EC%95%8C%EB%A6%BC%EA%B9%8C%EC%A7%80-%EB%A0%88%ED%8F%AC-%EA%B3%B5%EC%9C%A0)<br>
`Chrome Extension` `Cloudflare Workers` `Durable Objects` `PWA`

- **PC 없이도 알림**: 개인 Cloudflare Worker가 약 30초마다 새 활동을 확인해 휴대폰으로 보냅니다.
- **멈춤 문제 해결**: 일시적인 오류 뒤 확인 작업이 다시 예약되지 않던 원인을 찾아 고치고, 회귀 테스트를 추가했습니다.

<br>

<a href="https://sqld-note-lite.vercel.app"><img src="assets/sqld-note.png" width="100%" alt="SQLD NOTE: 개념부터 300문항, 90분 모의고사까지 한곳에서 공부하는 웹앱"></a>

**[SQLD NOTE](https://github.com/0JDaEun/sqld-note-lite)** · 개인 · 2026.11 · [바로 써보기](https://sqld-note-lite.vercel.app)<br>
`JavaScript` `Supabase` `Python` `Vercel`

- **실전 모의고사**: 50문항을 90분 안에 풀고 과목별 과락까지 확인합니다.
- **정답 검증**: SQL 문제 162개는 SQLite에서 직접 실행한 결과와 대조했습니다.

<br>

## 다른 프로젝트

<p align="center">
  <a href="https://github.com/0JDaEun/moonje-mate"><img src="assets/moonje-mate.png" width="32%" alt="문제메이트"></a>
  <a href="https://github.com/0JDaEun/fittech"><img src="assets/fittech.png" width="32%" alt="FitTech"></a>
  <a href="https://github.com/0JDaEun/SAFEcam"><img src="assets/safecam.png" width="32%" alt="SAFEcam"></a>
</p>

- **[문제메이트](https://github.com/0JDaEun/moonje-mate)** (팀, 2024): 키워드나 사진으로 연습문제를 만드는 앱. 문제 보관함과 최종 통합을 맡았습니다.
- **[FitTech](https://github.com/0JDaEun/fittech)** (팀, 2024): 요가 자세를 인식하고 운동을 추천하는 웹. 설문 화면, 설문 데이터 처리, 추천 결과 연결을 맡았습니다.
- **[SAFEcam](https://github.com/0JDaEun/SAFEcam)** (2025): 촬영한 사진에 보호용 노이즈를 입히는 카메라 시제품. 앱과 [이미지 처리 서버](https://github.com/0JDaEun/watermark_api)를 만들었습니다.

<br>

## 기술

<img src="assets/stack.png" width="100%" alt="Backend: Java, Spring Boot, MyBatis, Python, Flask. Frontend와 App: JavaScript, Vue 3, Flutter. Database: MySQL, Supabase. Infra: AWS EC2, Docker, Cloudflare, GitHub Actions. AI: OpenAI API">
