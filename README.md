# 안녕하세요, 정다은입니다 👋

**AI 기능을 실제로 쓸 수 있는 서비스로 만드는 백엔드·풀스택 개발자**입니다.<br>
불편한 점을 발견하면 직접 만들고, 요청이 겹치거나 서버가 멈춰도 데이터가 어긋나지 않게 하는 데 관심이 많습니다.

[기술 블로그](https://velog.io/@dandonedan) · [Velog Alert](https://github.com/0JDaEun/velog-alert) · [SQLD NOTE 써보기](https://sqld-note-lite.vercel.app)

<br>

## 대표 프로젝트

### 🌸 BLOOME: AI 기반 재능봉사 매칭 플랫폼

`2인 팀` `2026.12` `Java 17` `Spring Boot` `MyBatis` `MySQL` `Vue 3` `AWS`

봉사자와 단체를 양방향으로 추천하고, 모집부터 활동 완료까지 관리하는 서비스입니다. 팀 저장소는 비공개입니다.

**주로 맡은 부분**

- **양방향 추천**: 재능·관심 분야·시간·지역을 함께 비교해 봉사자에게는 공고를, 단체에는 봉사자를 추천하고 이유를 보여 줍니다.
- **AI 기능**: OpenAI 연동을 별도 어댑터로 분리하고, 요청 한도와 비용 예약을 DB에 저장해 과도한 호출을 막았습니다.
- **이벤트 처리**: 완료 기록과 알림을 Outbox 방식으로 처리했습니다. 격리 환경에서 DB와 앱을 강제 종료한 시험에서 알림 1,500건과 완료 128건이 손실·중복 없이 처리됐습니다.
- **동시성 문제 해결**: 동시 가입과 동시 프로필 저장에서 생기던 교착 상태를 수정했습니다.

<br>

### 🔔 [Velog Alert](https://github.com/0JDaEun/velog-alert): PC가 꺼져 있어도 받는 Velog 알림

`개인` `2026.09 ~` `Chrome Extension` `Cloudflare Workers` `Durable Objects` `PWA`

<img src="https://raw.githubusercontent.com/0JDaEun/velog-alert/main/docs/images/mobile-notification-current.webp" width="200" align="right" alt="아이폰 잠금 화면에 도착한 Velog Alert 알림">

Velog의 댓글·좋아요·팔로워 소식을 놓치는 게 불편해서 만든 공개 확장 프로그램입니다.

- **PC가 꺼진 상태의 알림**: 개인 Cloudflare Worker가 약 30초마다 새 활동을 확인해 휴대폰으로 보냅니다.
- **멈춤 문제 해결**: 일시적인 오류 뒤 확인 작업이 다시 예약되지 않던 원인을 찾아 고치고, 회귀 테스트를 추가했습니다.
- **개발 과정 공유**: 설치 문서와 [개발기](https://velog.io/@dandonedan/Velog-%EC%95%8C%EB%A6%BC-%EC%99%9C-%EC%97%86%EC%A7%80-%EC%A7%81%EC%A0%91-%EB%A7%8C%EB%93%A4%EC%96%B4%EB%B3%B8-Chrome-Extension%EB%B6%80%ED%84%B0-%EB%AA%A8%EB%B0%94%EC%9D%BC-%EC%95%8C%EB%A6%BC%EA%B9%8C%EC%A7%80-%EB%A0%88%ED%8F%AC-%EA%B3%B5%EC%9C%A0)를 공개했습니다.

<br clear="right">

### 📝 [SQLD NOTE](https://github.com/0JDaEun/sqld-note-lite): SQLD 학습 웹앱

`개인` `2026.11` `JavaScript` `Supabase` `Python` `Vercel`

개념 학습, 문제 풀이, 모의고사를 한곳에서 하는 웹앱입니다. [바로 써보기](https://sqld-note-lite.vercel.app)

- **300문항과 모의고사**: 실제 시험처럼 50문항을 90분 안에 풀고 과목별 과락까지 확인합니다.
- **정답 검증**: SQL 문제 162개는 SQLite에서 직접 실행한 결과와 대조했습니다.

<br>

## 다른 프로젝트

| 프로젝트 | 소개 | 맡은 부분 | 기술 |
| --- | --- | --- | --- |
| [문제메이트](https://github.com/0JDaEun/moonje-mate) | 키워드나 사진으로 연습문제를 만드는 앱 (팀, 2024) | 문제 보관함, 최종 통합 | Flutter, OpenAI API, Supabase |
| [FitTech](https://github.com/0JDaEun/fittech) | 요가 자세 인식과 운동 추천 웹 (팀, 2024) | 설문 화면, 설문 데이터 처리, 추천 결과 연결 | Flask, MediaPipe, Supabase |
| [SAFEcam](https://github.com/0JDaEun/SAFEcam) + [API](https://github.com/0JDaEun/watermark_api) | 촬영한 사진에 보호용 노이즈를 입히는 카메라 시제품 (2025) | 앱과 이미지 처리 서버 | Flutter, Flask, PyTorch |

<br>

## 기술

| 분야 | 사용한 기술 |
| --- | --- |
| **Backend** | Java, Spring Boot, MyBatis, Python, Flask |
| **Frontend · App** | JavaScript, Vue 3, Flutter |
| **Database** | MySQL, Supabase |
| **Infra** | AWS EC2, Docker, Cloudflare Workers, GitHub Actions |
| **AI** | OpenAI API |
