<div align="center">
  <img src="assets/banner.webp" width="1280" alt="겜토리 GAMETORI">
  <p><strong>브라우저에서 바로 즐기는 게임 모음</strong></p>
  <p>
    <a href="#-veloce">첫 번째 게임</a> ·
    <a href="#-저장소">저장소</a> ·
    <a href="#-로컬에서-플레이">로컬에서 플레이</a> ·
    <a href="https://github.com/gametori/playground-web/issues/new?title=%5B%EA%B2%8C%EC%9E%84%20%EC%A0%9C%EC%95%88%5D%20">게임 제안</a>
  </p>
</div>

## 🏁 VELOCE

겜토리의 첫 번째 게임은 포뮬러 머신을 조종하는 3D 레이싱 게임 **VELOCE**예요. 해안, 산악, 사막 서킷 중 하나를 골라 두 바퀴를 달려요. 키보드와 웹캠 손동작을 지원하고, 혼자 AI와 레이스를 하거나 친구와 최대 6명이 한 방에서 달릴 수 있어요.

| 겜토리 홈 | VELOCE 주행 화면 |
| :---: | :---: |
| [![추천 게임과 서킷 목록이 있는 겜토리 홈](assets/playground.webp)](assets/playground.webp) | [![코스타 아주라 서킷을 달리는 포뮬러 차량의 3인칭 주행 화면](assets/veloce.webp)](assets/veloce.webp) |

[VELOCE 주행 가이드](https://github.com/gametori/veloce-racing/blob/main/docs/driving.md)

## 📦 저장소

| 저장소 | 소개 | 기술 |
| --- | --- | --- |
| [playground-web](https://github.com/gametori/playground-web) | 게임 탐색, 검색, 찜, 게임 실행 | ![Next.js](https://img.shields.io/badge/Next.js-242424?style=for-the-badge&logo=nextdotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-235A9F?style=for-the-badge&logo=typescript&logoColor=white) |
| [veloce-racing](https://github.com/gametori/veloce-racing) | 3D 레이싱, 손동작 조작, 멀티플레이 | ![Three.js](https://img.shields.io/badge/Three.js-242424?style=for-the-badge&logo=threedotjs&logoColor=white) ![MediaPipe](https://img.shields.io/badge/MediaPipe-086A66?style=for-the-badge&logo=mediapipe&logoColor=white) |

겜토리 홈은 카탈로그에서 게임 목록과 실행 주소를 가져와요. 홈페이지에서 **플레이**를 누르면 별도로 배포되는 게임이 열려요. VELOCE의 친구 대전은 게임 서버에서 WebSocket으로 방을 관리해요.

## 🎮 로컬에서 플레이

Node.js 22.14 이상과 WebGL 2를 지원하는 브라우저가 필요해요. VELOCE만 실행하려면 게임 저장소의 [시작하기](https://github.com/gametori/veloce-racing#시작하기)를 참고하세요.

<details>
<summary>겜토리 홈과 VELOCE를 함께 실행하기</summary>

```sh
mkdir -p gametori/games
cd gametori
git clone https://github.com/gametori/playground-web.git
git clone https://github.com/gametori/veloce-racing.git games/veloce-racing
(cd games/veloce-racing && npm ci && npm run build)
cd playground-web
npm ci
npm run dev:local
```

[겜토리 홈](http://127.0.0.1:3000)을 열고 **플레이**를 누르면 [VELOCE](http://127.0.0.1:5178)가 열려요. 실행을 종료하려면 터미널에서 `Ctrl+C`를 누르세요.

</details>
