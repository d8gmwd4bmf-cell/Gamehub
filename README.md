# 🕹️ 2-2 게임 아케이드 (ARCADE HUB)

2-2 게임 아케이드! 7개의 게임을 한곳에 모은 모바일 우선 아케이드 허브 웹사이트입니다.
모든 에셋이 `assets/` 안에 있어 **GitHub Pages**와 **Pickle 미니앱** 어디서든 그대로 동작합니다.

## 수록 게임

| # | 게임 | 장르 | 커버 | 링크 |
|---|---|---|---|---|
| 01 | **김병철 강화하기** | 강화 시뮬레이션 · 26단계 히든 | `assets/kim-byungchul.jpg` | https://d8gmwd4bmf-cell.github.io/Kim-byung-chul-game/ |
| 02 | **동스데이: 오픈월드 RPG** | 3D 오픈월드 RPG · 가로 모드 · 4개 보스전 | `assets/dongsday.jpg` | https://d8gmwd4bmf-cell.github.io/Dongsday/ |
| 03 | **SPIDER-MAN: 민규의 구출 작전** | 2D 픽셀 슈팅 · 터치 전용 | `assets/spiderman-mingyu.jpg` | https://d8gmwd4bmf-cell.github.io/Spider-mingyu/ |
| 04 | **EARTH DOMINION** | 3D 클레이 전략 · 지구 점령 | `assets/clay-earth-war.jpg` | https://clay-earth-war.onrender.com/ |
| 05 | **동현의 패딩 찾기** | 3D 1인칭 멀티플레이 · 800개 패딩 더미 | `assets/donghyun-padding-game.jpg` | https://donghyun-padding-game.onrender.com/ |
| 06 | **없는 아이 — THE MISSING CHILD** | 3D 1인칭 공포 · 심령 탐험 · 단서·퍼즐 | `assets/night-school-horror.jpg` | https://night-school-horror.onrender.com/ |
| 07 | **미연시: 미인규 연애 시뮬레이터** | 3D 캐릭터 육성 · 수능 4점 · 아재개그 · 22명 도감 | `assets/mingyu-dating-sim.jpg` | https://d8gmwd4bmf-cell.github.io/Mingyu-girlfriend/?v=20261231a |

## 파일

- `index.html` — 허브 페이지 (단일 HTML, CSS/JS 인라인)
- `assets/kim-byungchul.jpg` — 1200×750, 실제 《김병철 강화하기》 플레이 화면 캡처(모바일 뷰) 앰비언트 커버
- `assets/dongsday.jpg` — 1200×750, 《동스데이》 가로 타이틀 화면 풀블리드 캡처 커버 (`?v=2`, 가로 게임 강조)
- `assets/spiderman-mingyu.jpg` — 1200×750, 《SPIDER-MAN: 민규의 구출 작전》 타이틀 화면(16:10 크롭)
- `assets/clay-earth-war.jpg` — 1200×750, 《EARTH DOMINION》 지구본 + 입장 화면 실제 캡처 (JPEG q=88)
- `assets/donghyun-padding-game.jpg` — 1200×750, 《동현의 패딩 찾기》 강당 입장 화면 실제 캡처 (JPEG q=88)
- `assets/night-school-horror.jpg` — 1200×750, 《없는 아이 — THE MISSING CHILD》 타이틀 화면 실제 캡처 (JPEG q=88)
- `assets/mingyu-dating-sim.jpg` — 1200×750, 《미연시: 미인규 연애 시뮬레이터》 3D 민규 + 육성 화면 실제 캡처

## 디자인

- 딥 네이비 `#0b0d14` 배경 + 애니메이션 별밭·원근 그리드, 글래스모픽 카드
- 게임별 액센트: 김병철(크림슨·골드), 동스데이(바이올렛·시안), SPIDER-MAN(네온 핑크·레드), EARTH DOMINION(앰버·어스 오렌지), 동현의 패딩 찾기(일렉트릭 블루·크림슨), 없는 아이(블러드 레드·틸), 미연시(핑크 마젠타→바이올렛→웜 골드)
- 폰트: `Black Han Sans`, `Pretendard`(jsDelivr CDN), `Press Start 2P` 배지 — 한국어 시스템 폰트 폴백 포함
- 모바일: 1열 세로 스택, 54px PLAY 버튼, `env(safe-area-inset-bottom)` 대응, 핀치/더블탭 확대 방지
- 태블릿(≥640px): 2열 그리드
- 데스크톱(≥980px): 3열 그리드 (7게임 = 3×3, 마지막 카드 07은 가운데 열에 정렬)
- 푸터: `2-2 게임 아케이드`
