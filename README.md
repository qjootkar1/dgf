# CS-WEB: Tactical FPS

CS2 스타일의 3D FPS 웹게임. Three.js 기반, 단일 HTML 파일.

## 게임 특징

- **Dust2 인스파이어드 맵** — Long A, Short A, Mid, A/B 사이트 완전 구현
- **5vs1 봇 전투** — 반응형 AI (순찰 → 추격 → 사격)
- **7가지 무기** — USP-S, P250, Desert Eagle, AK-47, M4A1-S, AWP, Nova, Negev
- **CS2 경제 시스템** — 라운드마다 돈 획득, 장비 구매
- **완전한 3D 무기 모델** — 절차적으로 생성된 뷰모델
- **사운드 엔진** — Web Audio API 기반 총성, 발소리, 효과음
- **파티클 효과** — 피격 이펙트, 총구 화염
- **15라운드 매치** — 먼저 8라운드 획득 시 승리

## 조작 방법

| 키 | 기능 |
|---|---|
| W/A/S/D | 이동 |
| SHIFT | 질주 |
| CTRL | 앉기 |
| SPACE | 점프 |
| 마우스 LMB | 사격 |
| 마우스 RMB | 조준 (AWP/SG) |
| R | 재장전 |
| 1/2/3/4 | 무기 교체 |
| B | 구매 메뉴 |

## Render 배포

### 방법 1: Static Site (무료)
1. GitHub에 `index.html`만 업로드
2. Render → New → Static Site
3. 저장소 연결
4. 끝!

### 방법 2: Web Service (Node.js)
1. GitHub에 `index.html`, `server.js`, `package.json` 업로드
2. Render → New → Web Service
3. **Build Command**: `npm install`
4. **Start Command**: `node server.js`
5. 배포 완료!

### 방법 3: 직접 실행
```bash
# 파일을 같은 폴더에 놓고
npm install
node server.js
# http://localhost:3000 접속
```
