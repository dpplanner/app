# DPlanner App

> 동아리 공간 · 물품 예약 스케줄러 DPlanner의 Flutter 앱 (iOS · Android · 웹)

![배너](https://raw.githubusercontent.com/dpplanner/api/main/docs/banner.png)

[![Flutter](https://img.shields.io/badge/Flutter-3.44+-blue)](https://flutter.dev/)

- 서비스: [웹](https://dplanner.co.kr) · [App Store](https://apps.apple.com/kr/app/dplanner/id6479958276) · [Google Play](https://play.google.com/store/apps/details?id=com.baggytsk.dplanner)
- 서버: [dpplanner/api](https://github.com/dpplanner/api)

---

<br>

## 💡 소개

동아리를 만들고 초대 코드로 멤버를 모은 뒤, 연습실 · 물품 같은 공유 자원을 시간표에서 예약하는 앱입니다.
관리자는 예약을 승인 · 거절하고, 회원은 사용이 끝나면 반납 사진을 남깁니다.

<br>

## 🌟 주요 화면

| 묶음 | 화면 |
|---|---|
| 로그인 | 소셜 로그인 (애플 · 구글 · 카카오 · 네이버), 약관 동의 |
| 클럽 | 만들기, 초대 코드 가입, 멤버 · 매니저 관리, 클럽 설정 |
| 예약 | 자원별 시간표, 예약 신청, 관리자 승인 · 거절, 반납, 예약 잠금 |
| 커뮤니티 | 게시판 · 댓글, 신고 |
| 알림 | 푸시 알림, 알림 목록 |

<br>

## 🛠 Tech Stack

| 구분 | 기술 |
|---|---|
| Framework | Flutter, Dart |
| 상태 · 라우팅 | GetX |
| 통신 | Dio, http |
| 로그인 | kakao_flutter_sdk, flutter_naver_login, google_sign_in, sign_in_with_apple |
| 저장 · 알림 | flutter_secure_storage, Firebase Cloud Messaging, flutter_local_notifications |
| 웹 배포 | Flutter Web, Vercel (`dplanner.co.kr`) |

<br>

## 📁 구조

```
dplanner/lib
├── pages/        화면
├── widgets/      공통 위젯
├── controllers/  GetX 컨트롤러
├── services/     API 호출 (클럽 · 예약 · 자원 · 게시판 · 알림 · 토큰)
├── models/       응답 모델
└── routes.dart   라우트
```

<br>

## ☁️ 배포

- 웹: `build/web`을 Vercel에 정적 배포 (`dplanner.co.kr`)
- iOS · Android: 스토어에 직접 제출

<br>

## 🗓 이력

| 시기 | 내용 |
|---|---|
| 2023.07~2024.07 | 앱 개발, iOS · Android v1.0.0 출시 |
| 2026.06~07 | 웹 버전 ([#166](https://github.com/dpplanner/app/pull/166)) |
| 2026.10~11 | Android 새 패키지로 재출시, iOS 27 종료 · 네이버 로그인 오류 수정 ([#167](https://github.com/dpplanner/app/pull/167)~[#169](https://github.com/dpplanner/app/pull/169)) |

<br>

## 👥 팀

| GitHub | 역할 |
|---|---|
| [@J2in](https://github.com/J2in) | Frontend, 디자인 |
| [@baggytsk](https://github.com/baggytsk) | Frontend, 2026.05~ 운영 · 웹 · Android 재출시 |
| [@chanyoung1998](https://github.com/chanyoung1998) | Backend |
| [@iimpala](https://github.com/iimpala) | Backend, 앱 출시 |
