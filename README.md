# 🕹️ 2-2 게임 아케이드 (ARCADE HUB)

2-2 게임 아케이드! 직접 만든 게임 3개를 한곳에 모은 모바일 우선 아케이드 허브 웹사이트입니다.
모든 에셋이 `assets/` 안에 있어 **GitHub Pages**와 **Pickle 미니앱** 어디서든 그대로 동작합니다.

## 수록 게임

| # | 게임 | 장르 | 커버 | 링크 |
|---|---|---|---|---|
| 01 | **김병철 강화하기** | 강화 시뮬레이션 · 26단계 히든 | `assets/kim-byungchul.jpg` | https://d8gmwd4bmf-cell.github.io/Kim-byung-chul-game/ |
| 02 | **동스데이: 오픈월드 RPG** | 3D 오픈월드 RPG · 가로 모드 · 4개 보스전 | `assets/dongsday.jpg` | https://d8gmwd4bmf-cell.github.io/Dongsday/ |
| 03 | **SPIDER-MAN: 민규의 구출 작전** | 2D 픽셀 슈팅 · 터치 전용 | `assets/spiderman-mingyu.jpg` | https://d8gmwd4bmf-cell.github.io/Spider-mingyu/ |

## 파일

- `index.html` — 허브 페이지 (단일 HTML, CSS/JS 인라인)
- `assets/kim-byungchul.jpg` — 1200×750, 실제 《김병철 강화하기》 플레이 화면 캡처(모바일 뷰) 앰비언트 커버
- `assets/dongsday.jpg` — 1200×750, 《동스데이》 가로 타이틀 화면 풀블리드 캡처 커버 (`?v=2`, 가로 게임 강조)
- `assets/spiderman-mingyu.jpg` — 1200×750, 《SPIDER-MAN: 민규의 구출 작전》 타이틀 화면(16:10 크롭)

## 디자인

- 딥 네이비 `#0b0d14` 배경 + 애니메이션 별밭·원근 그리드, 글래스모픽 카드
- 게임별 액센트: 김병철(크림슨·골드), 동스데이(바이올렛·시안), SPIDER-MAN(네온 핑크·레드)
- 폰트: `Black Han Sans`, `Pretendard`(jsDelivr CDN), `Press Start 2P` 배지 — 한국어 시스템 폰트 폴백 포함
- 모바일: 1열 세로 스택, 54px PLAY 버튼, `env(safe-area-inset-bottom)` 대응, 핀치/더블탭 확대 방지
- 데스크톱(≥980px): 3열 그리드
- 푸터: `2-2 게임 아케이드`
