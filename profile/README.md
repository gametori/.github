<div align="center">
  <img src="https://raw.githubusercontent.com/gametori/.github/main/profile/assets/banner.webp" width="100%" alt="겜토리 GAMETORI">
  <p>
    <a href="#게임-둘러보기">게임 둘러보기</a> ·
    <a href="#게임-저장소">게임 저장소</a> ·
    <a href="#겜토리-홈">겜토리 홈</a> ·
    <a href="https://github.com/gametori/playground-web/issues/new?title=%5B%EA%B2%8C%EC%9E%84%20%EC%A0%9C%EC%95%88%5D%20">게임 제안</a>
  </p>
</div>

## 게임 둘러보기

네 게임의 실제 플레이 화면이에요. 이미지를 누르면 크게 볼 수 있어요.

<table>
  <tr>
    <th width="50%" align="center">VELOCE</th>
    <th width="50%" align="center">팝토리</th>
  </tr>
  <tr>
    <td align="center"><a href="https://raw.githubusercontent.com/gametori/.github/main/profile/assets/veloce.webp"><img src="https://raw.githubusercontent.com/gametori/.github/main/profile/assets/veloce.webp" width="100%" alt="코스타 아주라에서 빨간 포뮬러 머신이 파란 차를 추월하는 모습"></a></td>
    <td align="center"><a href="https://raw.githubusercontent.com/gametori/.github/main/profile/assets/poptori.webp"><img src="https://raw.githubusercontent.com/gametori/.github/main/profile/assets/poptori.webp" width="100%" alt="팝토리 59라운드에서 다람쥐 타워와 비행기가 도토리 언덕의 풍선을 터뜨리는 모습"></a></td>
  </tr>
  <tr>
    <td align="center">F1에서는 다섯 대와 순위를 겨루고, 랠리에서는 비 내리는 숲길과 몬주익 시가지를 달려요.</td>
    <td align="center">다람쥐 타워로 풍선을 터뜨려요. 위에서 배치를 살핀 뒤 3D 시점으로 전투를 지켜봐요.</td>
  </tr>
  <tr>
    <th align="center">밀물 등대</th>
    <th align="center">농장 이야기</th>
  </tr>
  <tr>
    <td align="center"><a href="https://raw.githubusercontent.com/gametori/.github/main/profile/assets/lighthouse.webp"><img src="https://raw.githubusercontent.com/gametori/.github/main/profile/assets/lighthouse.webp" width="100%" alt="밀물 등대의 열 번째 공격에서 갈매기와 불가사리가 빨간 등대로 다가오는 모습"></a></td>
    <td align="center"><a href="https://raw.githubusercontent.com/gametori/.github/main/profile/assets/farm.webp"><img src="https://raw.githubusercontent.com/gametori/.github/main/profile/assets/farm.webp" width="100%" alt="농장 이야기의 여름 농장에서 집과 닭장 사이 해바라기밭 앞에 선 농부"></a></td>
  </tr>
  <tr>
    <td align="center">바다 위로 길을 잇고 쇠뇌와 대포를 세워요. 갈매기와 불가사리로부터 등대를 지켜요.</td>
    <td align="center">계절에 맞춰 작물을 키워요. 밭에 물을 주고 나면 마을로 나가 이웃들과 이야기를 나눠요.</td>
  </tr>
</table>

## 게임 저장소

게임 소스와 설치 파일을 보려면 **저장소 접근 권한이 있는 GitHub 계정**으로 로그인하세요.

| 게임 | 실행 환경 | 프로젝트 |
| --- | --- | --- |
| VELOCE | Windows x64 · Mac (Apple Silicon) · 브라우저 | [주행 영상](https://github.com/gametori/veloce-racing#플레이-데모) · [설치 파일](https://github.com/gametori/veloce-racing/releases/latest) |
| 팝토리 | 브라우저 (WebGL 2) | [실행 방법](https://github.com/gametori/poptori#실행) |
| 밀물 등대 | Mac (Apple Silicon) | [개발 버전](https://github.com/gametori/rogue-tower/tree/poc) |
| 농장 이야기 | Mac (Apple Silicon) · 브라우저 | [프로젝트](https://github.com/gametori/farm-game) · [설치 파일](https://github.com/gametori/farm-game/releases/latest) |

## 겜토리 홈

[playground-web](https://github.com/gametori/playground-web)은 게임을 찾고 찜할 수 있는 겜토리의 공개 웹 프로젝트예요. 만들고 싶은 게임이 있다면 [게임 제안](https://github.com/gametori/playground-web/issues/new?title=%5B%EA%B2%8C%EC%9E%84%20%EC%A0%9C%EC%95%88%5D%20)에 남겨 주세요.

<details>
<summary>겜토리 홈을 로컬에서 실행하기</summary>

Node.js 22.14 이상에서 아래 명령을 실행하고 [로컬 홈](http://127.0.0.1:3000)을 여세요. 각 게임은 위 표의 프로젝트에서 따로 실행해요.

```sh
git clone https://github.com/gametori/playground-web.git
cd playground-web
npm ci
npm run dev
```

</details>
