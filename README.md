# 퇴근길 막차 디펜스

야근몬을 뚫고 60초 안에 오늘의 막차에 타는 모바일 세로 화면 슈팅 게임입니다.
단일 `index.html` 파일 하나로 동작하며, 외부 라이브러리·이미지·폰트 요청 없이 실행됩니다.

- 플레이: https://jseongho12.github.io/last-train-defense/
- 파일을 내려받아 `index.html`을 브라우저로 열어도 그대로 플레이됩니다(오프라인 가능).

## 플레이 방법

- 화면을 드래그해 캐릭터를 움직입니다. 사격은 자동입니다.
- 60초 동안 야근몬을 막아내면 막차 탑승 성공입니다. 중간에 체력이 0이 되면 실패입니다.
- 45초에 팀장님(보스)이 등장합니다. 잡으면 클리어 보너스 골드를 받습니다.
- 레벨 업·웨이브 클리어·보스 격파 때 강화 카드 3장 중 1장을 고릅니다.
- 판이 끝나면 골드가 쌓이고, 로비의 **영구 강화**(공격력·공격속도·최대 체력·시작 골드)에 씁니다.

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 게임 전체(HTML·CSS·JS·폰트 임베드) 단일 파일 |
| `.nojekyll` | GitHub Pages에서 Jekyll 처리 없이 정적 파일 그대로 서빙 |

## 웹 분석

GitHub Pages처럼 `http(s)://`로 열렸을 때만 GA4(`G-Z6GTG35X9V`)와 Microsoft Clarity(`zl8nnfypdc`)를
불러옵니다. `file://`로 열거나 앱인토스(.ait) 번들·토스 앱 안에서 열리면(토스 UA, `?topBar=0`) 외부
스크립트를 전혀 로드하지 않습니다. 보내는 값은 `app_name: last_train_defense`와 이벤트 이름
(`app_open`, `game_start`, `levelup_pick`, `boss_spawn`, `game_clear`, `game_over`, `shop_upgrade`)뿐입니다.

## 개발

- `index.html`은 빌드 과정 없이 직접 수정합니다.
- 로컬 검증: Playwright E2E(390×844)로 로드·이동·사격·카드 선택·일시정지·보스·정산·영구 강화 저장·
  `file://` 실행·외부 요청 0건을 확인합니다.
