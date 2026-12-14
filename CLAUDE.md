# weather-dashboard

아이폰(+안드로이드)에서 "홈 화면에 추가"해 쓰는 개인용 날씨 대시보드 PWA.
오늘 날씨를 카드로 보여주고, 버튼을 누르면 7일 예보가 펼쳐진다.

## 스택
- 정적 HTML/CSS/JS (빌드 도구 없음, 프레임워크 없음)
- Cloudflare Pages + Pages Functions (`functions/api/weather.js`)로 배포
- 날씨 데이터: 기상청(KMA) 공공데이터포털 API
  - 단기예보(`getVilageFcst`): 오늘~+2일, 위경도 → LCC 격자좌표 변환
  - 중기예보(`getMidLandFcst` / `getMidTa`): +3~+7일, 서울 고정(MID_LAND_REG/MID_TA_REG)
- Service Worker (`sw.js`): 오프라인 지원

## 파일 구조
```
index.html                  진입 페이지
style.css                   디자인 토큰 + 스타일
app.js                      위치 확인, API 호출, 버튼 토글, SVG 아이콘, SW 등록
sw.js                       Service Worker — 정적 캐시 + API 응답 캐시
functions/api/weather.js    Cloudflare Pages Function — KMA API 프록시
manifest.json               PWA manifest
icons/icon-192.png          PWA 아이콘 (sun 라인 아이콘, #EFF3F6 배경, #E2574C 선)
icons/icon-512.png          PWA 아이콘 (동일 디자인, 512px)
wrangler.toml
```

## 로컬 실행
```
wrangler pages dev .
```
`.dev.vars` 파일에 키를 넣어야 함 (git 미포함):
```
KMA_SERVICE_KEY=여기에_키
```

## 배포
```
wrangler pages deploy . --project-name weather-dashboard --branch master
```

### 환경변수 설정 (최초 1회)
```
# 프로덕션
& cmd.exe /c "echo <키> | npx wrangler pages secret put KMA_SERVICE_KEY --project-name weather-dashboard"

# 프리뷰 (branch alias URL용)
& cmd.exe /c "echo <키> | npx wrangler pages secret put KMA_SERVICE_KEY --project-name weather-dashboard --env preview"
```
- PowerShell echo가 아닌 cmd.exe echo를 써야 함 — PowerShell은 CRLF가 키에 포함돼 403 발생

## 배포 URL 구조
| URL | 환경 | 비고 |
|-----|------|------|
| `weather-dashboard-60b.pages.dev` | Production | KMA 키 있음, sw.js CDN 캐시 문제로 SW 미작동 가능 |
| `master.weather-dashboard-60b.pages.dev` | Preview | KMA 키 있음 (설정됨), sw.js 정상 서빙 — **PWA 홈 추가용 URL** |

**PWA로 쓸 때는 `master.weather-dashboard-60b.pages.dev` 사용.**

## KMA API 주요 사항
- `serviceKey`는 공공데이터포털 Encoding 키를 원문 그대로 쿼리스트링에 넣을 것
  (URLSearchParams 사용 시 이중 인코딩으로 403 발생)
- KMA API 엔드포인트는 반드시 HTTPS (`https://apis.data.go.kr/...`)
  — workerd(Cloudflare)는 HTTP 아웃바운드 fetch를 차단함
- 중기예보는 서울 고정: `MID_LAND_REG="11B00000"`, `MID_TA_REG="11B10101"`
  다른 지역으로 바꾸려면 `weather.js` 상단 두 상수만 변경

## Service Worker 동작
- 정적 파일 (HTML/CSS/JS/아이콘): 설치 시 캐시, 이후 캐시 우선 서빙
- `/api/weather`: 네트워크 우선, 실패 시 마지막 캐시 반환
- 효과: 인터넷 없어도 앱 열리고, 마지막으로 받은 날씨 표시

## GitHub
- 저장소: `https://github.com/swyanglo/weather-dashboard`
- push 시 Classic PAT 필요 (`repo` 스코프) — Fine-grained PAT는 push 불가
- 방법: `git remote set-url origin "https://swyanglo:<PAT>@github.com/swyanglo/weather-dashboard.git"` → push → URL 원상복구

## 할 일 (TODO)
- [ ] 프로덕션 URL(`weather-dashboard-60b.pages.dev`)의 sw.js CDN 캐시 문제 해결 (Cloudflare 대시보드에서 최신 배포로 프로모션)
- [ ] 도메인 커스텀 연결 여부 결정

## 디자인 원칙
차분한 중립 팔레트(쿨그레이 배경 + 파란 accent), 시스템 폰트(San Francisco/Roboto 상속),
큰 숫자 하나가 시선을 받는 구조. 카드(20px)와 버튼(14px) radius 구분으로 위계 표현.
다크모드는 `prefers-color-scheme`으로 자동 대응.
SVG 날씨 아이콘: sun/cloud/rain/snow (라인 아이콘, currentColor), 날씨 설명에 따라 카드 배경 그라데이션 변화.
