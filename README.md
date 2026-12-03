# 강동원입니다 👋

**기획부터 출시·운영까지 혼자서도 끝까지 만들어내는 Flutter · Firebase 개발자**입니다.

실제 돈이 오가는 서비스를 출시하고 운영하면서 결제 검증, 정산, 상태 자동화, 비용 최적화처럼 **서비스가 안정적으로 굴러가게 하는 서비스**에 자신이 있습니다.

<a href="https://organized-key-b49.notion.site/3f005f91c8ce802da02ddc784abed808">
  <img src="https://img.shields.io/badge/📜%20포트폴리오%20보러가기-000000?style=for-the-badge&logo=notion&logoColor=white"/>
</a>

> 프로젝트별 상세 설명, 기술적 고민과 해결 과정은 **[노션 포트폴리오](https://organized-key-b49.notion.site/3f005f91c8ce802da02ddc784abed808)** 에 정리해 두었습니다.

<br>

## 🛠 Tech Stack

**Mobile**
<br>
<img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white"/> <img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white"/> <img src="https://img.shields.io/badge/Riverpod-00B4AB?style=flat-square&logoColor=white"/> <img src="https://img.shields.io/badge/GetX-8A2BE2?style=flat-square&logoColor=white"/>

**Backend**
<br>
<img src="https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white"/> <img src="https://img.shields.io/badge/Cloud%20Functions-4285F4?style=flat-square&logo=googlecloud&logoColor=white"/> <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white"/> <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white"/> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/>

**Web**
<br>
<img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black"/> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/> <img src="https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white"/>

**Etc**
<br>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/fastlane-00F200?style=flat-square&logo=fastlane&logoColor=black"/>

<br>

## 🚀 Projects

### 🙏🏻 GratefulDay — 감사일기 공유 앱 `개인 · 1인 + AI 코딩`
> 하루 한 번 감사를 기록하고, 다음날 자정까지 서로 나누는 앱

- 기획 · UX · 디자인 · Flutter 앱 · Firebase 백엔드 · React 관리자 페이지까지 **1인 개발**
- 서버 인덱스 문서 + Drift 로컬 캐시로 공개 피드의 **Firestore 읽기 비용 절감**
- BulkWriter 2-phase 재설계로 만료 일기 정리 함수의 **60초 timeout 해결**
- 인앱 결제 서버 영수증 검증, 원장(ledger) 기반 인앱 화폐 관리

`Flutter` `Riverpod` `Drift` `Firebase` `RTDB` `React` `TypeScript`

<br>

### 🐶 Wally — 반려동물 돌봄 중개 플랫폼 `실서비스 · iOS/Android 출시`
> 보호자와 펫시터를 연결하는 양면 마켓플레이스

- 출시 전 개발의 90% 담당, 출시 후 기획 · 디자인 · 개발 · 운영 · 마케팅 · CS 전담
- 웹훅 서명 검증 + 결제대행사 재조회로 **결제 금액 위조 차단**
- 예약 생애주기를 8개 스케줄 함수로 분리해 **장애 시 자가 회복**하는 구조
- FFmpeg 재인코딩으로 기기별 **동영상 재생 불가 문제 해결**
- 관리자 웹을 같은 Flutter 코드베이스로 빌드해 모델 · 서비스 계층 전면 공유

`Flutter` `GetX` `Firebase` `Cloud Functions` `PortOne` `FFmpeg` `Gemini`

<sub>※ 회사 소속 프로젝트로 소스 코드는 공개하지 않습니다.</sub>

<br>

### 🥦 [ECOFARM](https://github.com/KangDongwon/ecofarm) — 아파트 텃밭 직거래 플랫폼 `교육 이수 프로젝트`
> 단지 텃밭 작물을 이웃에게 판매하고, 구매 데이터로 다음 재배 작물을 추천하는 웹 서비스

- 기획 · DB 설계 · 백엔드 · 프론트엔드 1인 개발
- Spring Security + JWT 기반 역할별(소비자 · 판매자 · 관리자) 권한 분리
- NAVER AiTEMS 추천 결과 여러 개를 순위 가중치로 합산해 하나의 추천 순위로 병합

`Vue 3` `Spring Boot` `JPA` `MySQL` `NAVER AiTEMS`

<br>

### 🎮 [Puppy's Love](https://github.com/KangDongwon/PuppysLove-public) — 2D 플랫포머 게임 `게임 공모전 출품작`
> 선물을 구하러 모험을 떠나는 강아지 이야기

- 게임 엔진 없이 Pygame으로 씬 관리 · 카메라 · 충돌 · 보스 AI 직접 구현
- 플레이어 · 보스 행동을 상태 머신으로 설계

`Python` `Pygame` `PyInstaller`
