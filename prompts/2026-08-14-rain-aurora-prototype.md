# Rain / Aurora — Phase 2 prototype
- 날짜: 2026-08-14
- 모델/비율: 요청 `nano_banana_pro` / 1:1 / resolution 2k / count 1
- 총 비용: 6 크레딧 (Rain 2회 × 2 + Aurora 1회 × 2). 잔액 1002 → 996

---

## Rain — 1차 (실패)

- job id: `106af64d-3e73-4b57-a56c-25d23ee7811c`
- 결과: **실패** — 재생성 결정

### 무엇이 잘못됐나
구름은 없앴지만 프롬프트에 `a heavier gathered head at the top`이 남아 있었다.
모델이 이를 **매달린 물방울 원천**으로 해석해, 낙하가 아니라 **점적(dripping)**이 됐다.
실루엣이 비가 아니라 꿀·점액이 흘러내리는 모습에 가까웠다.

> **구름을 지웠지만 "위에 매달린 원천"이라는 구성 문법은 남아 있었다.**
> 금지한 cloud의 자리를 물머리가 대신 차지한 것.

---

## Rain — 2차 (성공)

- job id: `5515d0cb-11cd-4dc7-9dbc-a8d2424a8d5b`
- 결과: **OK** — 검증 목적 달성

### 무엇을 고쳤나

| | 1차 | 2차 |
|---|---|---|
| 상단 | `a heavier gathered head at the top` | `a fine tapering tip ALREADY FREE IN THE AIR` |
| 굵기 방향 | 위가 굵고 아래로 가늘어짐 | **위가 가늘고 아래가 굵음** |
| 물방울 방향 | 명시 없음 | `heavy at the BOTTOM leading edge, tail ABOVE` |
| Critical Conditions | 5개 | 6개 (1·2·3번이 이 문제 담당) |

**굵기 방향을 뒤집은 것이 핵심.** 낙하하는 물의 실제 물리와 일치시키자
매달린 인상이 원천적으로 사라졌다.

### 결과
- cloud 없이 비로 읽힘 ✅ (Phase 2의 검증 목표)
- Dew와의 혼동 없음 ✅ (낙하 중 늘어난 형태 vs 맺힌 구슬)
- 액체 물성·표면장력 곡률 성립 ✅
- ⚠️ 기둥이 너무 가늘어 화면 점유율 ~10%. 굴절·caustic도 1차보다 약해짐

### 최종 프롬프트 (2차)

```
A premium high-quality 3D rendered illustration of a TRANSLUCENT GLASS RAIN
SPECIMEN icon, isolated on a pure black background (#000000) with soft studio
lighting. Clear liquid glass style: clear glass, glossy, glowing rims, soft
refraction, liquid interior.

CORE CONCEPT — RAIN AS A 3D GLASS SPECIMEN:
A single floating 3D rain specimen: falling rainwater caught in free flight as
clear liquid glass — a slender vertical column of water plunging downward,
followed by a short trail of separated falling droplets — suspended in empty air
with nothing above it and nothing below it. Glossy, premium, luminous.

THE ICON (form) — RAIN SPECIMEN:
- The hero is a VERTICAL LIQUID FORM in FREE FALL, clearly taller than it is
  wide, reading top-to-bottom as rain plunging downward through open air.
- The water is caught mid-flight. Its upper end is a fine tapering tip that is
  ALREADY FREE IN THE AIR — nothing holds it, nothing hangs above it, there is
  no source, no spout, no reservoir, no surface, no gathered head anywhere
  above the water.
- The main column is slender and smooth, thinnest at its trailing upper tip and
  swelling downward as the fall gathers speed, ending in a rounded, weighted
  leading edge at the bottom.
- Beneath it, two or three separated droplets continue down the same vertical
  line. Each droplet shares the same falling direction: rounded, heavy and blunt
  at the BOTTOM leading edge, drawn out into a fine tapering tail ABOVE it.
- Every surface obeys surface tension: swollen, smooth, continuously curved,
  pinching where the water stretches. No flat facets, no hard edges.
- Clear liquid glass with real visible thickness — each droplet behaves as a
  lens, bending and brightening the light that passes through it.
- Glossy specular highlights, glowing rounded rims, soft inner glow, bright
  internal refraction and caustics
- Gently floating, slight 3D tilt

COLOR:
- Clear water-glass with a cool pale sky-blue tint, brightest and whitest where
  light focuses through the thick centre of each droplet, white glossy
  highlights, strong light refraction

STYLE & MATERIAL:
- Clear glassmorphism: frosted-clear translucent glass, glossy specular
  highlights, glowing rims, light refraction, soft inner glow
- Clean, premium, smoothly rounded organic proportions

LIGHTING & ATMOSPHERE:
- Pure black background, soft studio key light from upper-left
- Gentle ambient glow around the glass, soft floor reflection, subtle sparkle
  particles
- Generous black breathing space, NOT heavy neon

COMPOSITION & ANGLE:
- Square 1:1, the rain specimen centered as the hero with its vertical axis
  upright, slight 3D perspective tilt, breathing room

CRITICAL CONDITIONS:
1. There must be NO cloud and NO source of any kind above the water. Nothing
   hangs, drips or is suspended from anything.
2. The top of the form must be a free tapering tip floating in open air, not
   attached to a head, blob, surface or reservoir.
3. The water must read as FALLING through air, not as flowing, dripping or
   running down.
4. Each droplet must be heavy and rounded at the bottom with its tail above,
   all sharing one downward direction.
5. The water must be clear liquid glass with real volume, refracting light.
6. The object must be a true 3D sculptural form, not an extruded flat symbol.

NEGATIVE / AVOID:
- must read clearly as falling rain (free-falling column, separated teardrops,
  heavy bottoms and trailing tails above)
- NO cloud, NO cloud shape, NO blob or ball of liquid at the top
- NOT dripping, NOT oozing, NOT liquid hanging from a source
- NOT honey, syrup or viscous fluid running downward
- NOT round beads scattered on a flat surface
- NOT a flat 2D raindrop symbol extruded into thickness
- NOT flat 2D — chunky dimensional glass with depth
- glass muddy or invisible — keep clean translucent glass with glowing rims
- NOT heavy neon, NOT washed-out, NO text, NO watermark, NO clutter

TECHNICAL: 1:1 aspect ratio, high resolution, sharp glossy highlights, premium
product render quality
```

---

## Aurora

- job id: `0c2af7bd-2c1f-4630-82d7-33a002966d9c`
- 결과: 부분 성공 — 재검토 대상

### 성공
- 세로 주름이 전체 높이를 관통, 겹치는 곳에서 색이 진해짐 ✅
- 3D 입체로 읽힘, 2D extrusion 아님 ✅
- green-teal 본체 + violet-magenta 상하단, 지정대로 ✅
- 별·산·지평선 없음 ✅ (Negative 유효)

### 실패
- ⚠️ **세로가 길지 않음.** CC 1번(`clearly taller than it is wide`)을 걸었으나
  거의 정사각형. Aurora 선정 근거였던 "폭보다 높이가 긴 유일한 실루엣"이 살아나지 않음
- ⚠️ **하단이 깃털처럼 흩어지지 않고 매끄럽게 잘림.** CC 4번 미달성
  → 오로라보다 **파형 유리판 / 물결치는 천 조각**에 가깝게 읽힘
- ⚠️ 화면 점유율 ~85%. Rain(~10%)과 정반대로 어긋남

### 원인 (사후 판명)
하단 처리 실패는 프롬프트 문제가 아니라 **스타일 규칙 충돌**이었다.
`glass-icon.md`의 `glowing rims` / `visible glass thickness`가 닫힌 윤곽을 강제해
`feather into striations`를 이겼다. → `EXPERIMENT-LOG.md` §4-2
대응으로 `templates/diffuse-icon.md`를 신설했다. Aurora는 이후 그 템플릿으로 재시도한다.

---

## Phase 2 종합

| | Sunlight | Rain | Aurora |
|---|---|---|---|
| 실루엣 구분 | ✅ 방사형 | ✅ 수직 낙하 | ✅ 주름진 면 |
| 물성 구분 | 발광 덩어리 | 액체 | 얇은 시트 |
| 색 | warm amber | pale sky-blue | green-teal / violet |
| 화면 점유율 | ~70% | ⚠️ ~10% | ⚠️ ~85% |
| 바닥 반사 | ❌ 없음 | ✅ 약함 | ✅ 뚜렷함 |
| 배경 sparkle | 거의 없음 | 있음 | 있음 |

- **패밀리 판정:** 재질 언어(투명 유리·검은 배경·상단좌측 키라이트·rim glow)를 공유해
  같은 계열로 보임. 실루엣·물성도 서로 구분됨 → Phase 2의 두 질문 모두 통과
- **드러난 진짜 문제:** 스케일(10% ↔ 85%)과 접지 규약(바닥 반사·sparkle)이 장마다 제각각.
  subject 문제가 아니라 **공통 style에 스케일·접지 규약이 없기 때문** → Phase 3 과제
- V1식 실패(cloud+X, 부품 접합, 2D extrusion)는 세 장 모두 재현되지 않음

## 환경 이슈 (미해결)

`model: "nano_banana_pro"`로 요청했으나 job 응답은 **4회 연속 `"model":"nano_banana_2"`**.
서버 별칭인지 실제 하위 모델 라우팅인지 응답만으로 판별 불가. 추정하지 않고 사실만 기록한다.
