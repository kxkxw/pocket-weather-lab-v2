# 프롬프트 가이드 — 어떤 아이콘을 어떤 프롬프트로 만들려 했나

> 이 문서 하나만 읽어도 **무엇을 만들려 했고, 어떤 프롬프트를 썼고, 왜 그렇게 썼는지**
> 알 수 있도록 정리했다. 다른 주제로 바꿔 쓰실 수 있게 재사용 방법도 마지막에 적었다.
>
> 실제 생성 기록과 실패 경위는 `prompts/`, 배운 것은 `SHARE.md` 참조.

---

## 목차

1. [만들려던 것](#1-만들려던-것)
2. [프롬프트 구조](#2-프롬프트-구조)
3. [템플릿이 둘로 갈린 이유](#3-템플릿이-둘로-갈린-이유) ★
4. [12개 아이콘 — 의도와 핵심 지시문](#4-12개-아이콘--의도와-핵심-지시문)
5. [실제로 쓴 전체 프롬프트 3개](#5-실제로-쓴-전체-프롬프트-3개)
6. [생성 설정](#6-생성-설정)
7. [다른 주제로 바꿔 쓰는 법](#7-다른-주제로-바꿔-쓰는-법)

---

## 1. 만들려던 것

**Pocket Weather Lab — 손바닥 속 날씨 연구소**

날씨 현상을 손바닥만 한 **atmospheric specimen**처럼 채집·보존한 3D 오브젝트 12종.
일기예보 앱 아이콘을 3D로 렌더링하는 게 **아니다.**

| 안 하려던 것 | 하려던 것 |
|---|---|
| `cloud + rain` 문법 | 낙하하는 물 자체를 표본으로 |
| `cloud + lightning` 문법 | 방전 채널 자체를 표본으로 |
| 날씨를 가리키는 **기호** | 채집·보존된 **물리적 표본** |

각 subject는 세 가지를 답할 수 있어야 했다.

1. 이 현상의 **물성**은 무엇인가 (액체 / 결정 / 플라즈마 / 볼류메트릭 / 광학)
2. 빛이 이 물체를 **통과·굴절·반사**하면 무슨 일이 일어나는가
3. 이 현상의 **움직임**을 정지된 조형으로 어떻게 고정하는가

---

## 2. 프롬프트 구조

강의 템플릿(`templates/glass-icon.md`)의 골격을 그대로 썼다. 섹션 순서가 중요하다.

```
① 한 줄 요약 + 배경 + 재질 계열
②  CORE CONCEPT      — 이게 무엇인지 한 문단
③  THE ICON (form)   — 형태를 부위별로 서술  ← 여기가 승부처
④  COLOR             — subject 고유색
⑤  STYLE & MATERIAL  — 공통 재질 언어
⑥  LIGHTING          — 공통 조명
⑦  COMPOSITION       — 1:1, 중앙, 여백
⑧  CRITICAL CONDITIONS — 반드시 지켜야 할 조건 번호 매기기
⑨  NEGATIVE / AVOID  — 피해야 할 것
```

### 왜 이 순서인가

- **주인공을 먼저 쓴다.** 배경이나 빈 컨테이너를 앞에 두면 모델이 "비어 있음"에 가중치를 줘서
  주인공이 빠진다.
- **style과 subject geometry의 역할을 나눈다.** ⑤⑥⑦은 12개가 공유하고, ②③④⑧만 subject마다 다르다.
  subject마다 스타일을 다시 정의하면 세트가 흩어진다.

### 가장 중요한 것 — ③에 시간을 쓴다

이 실험에서 얻은 결론은 하나로 요약된다.

> **⑨(금지 문구)를 늘려도 형태는 안 고쳐진다. ③(형태 서술)이 틀린 것을 의심해야 한다.**

이전 버전에서 태양이 계속 바이러스처럼 나와서 ⑨를 17줄까지 늘렸지만 소용없었다.
③이 `구(球) + 바깥에 붙은 광선 8개`라고 지시하고 있었기 때문이다.
그 문법 안에서는 **피하려는 것과 지시하는 것이 같은 걸 가리킨다.**

③을 **하나의 연속된 덩어리**로 바꾸자 ⑨ 7줄로 해결됐다.

| | 실패한 서술 | 성공한 서술 |
|---|---|---|
| 문법 | `sphere` + `rays arranged around it` | `ONE single continuous sculptural mass` |
| 접합 | 붙인다 (attach) | `no seam, no joint, no socket` |
| 개수 | `eight rays` 고정 | 개수를 아예 지시하지 않음 |

### ③을 쓸 때 지킨 규칙

- **부품을 조립하듯 쓰지 않는다.** "A에 B를 붙인다"가 아니라 "A에서 B로 이어진다".
- **개수를 고정하지 않는다.** 개수를 세면 모델이 부품으로 인식한다.
- **물리를 근거로 쓴다.** 낙하하는 물은 아래가 무겁다. 그렇게 쓰면 형태가 저절로 맞는다.
- **"~처럼 보이게"가 아니라 "무엇이다"로 쓴다.**

---

## 3. 템플릿이 둘로 갈린 이유 ★

**이 실험에서 가장 크게 배운 부분이다.**

강의 템플릿의 핵심 재질 규칙은 이렇다.

```
glowing rounded rims · visible glass thickness · glossy specular highlights
```

이건 **본질적으로 닫힌 윤곽선을 전제**한다. 유리에 두께가 있으려면 안과 밖을 가르는 경계가 있어야 한다.

여기에 "번져 나간다 / 깃털처럼 흩어진다"를 요구하면 **규칙끼리 싸우고, 모델은 거의 항상
스타일 규칙을 이긴다.** 프롬프트를 아무리 정교하게 써도 못 이긴다.

### 실제 관측

| subject | 지시한 것 | 나온 것 |
|---|---|---|
| Sunlight | `spreads outward and thins` | 닫힌 톱니 외곽선 |
| Aurora | `bottom edge feathers into striations` | 매끄럽게 잘린 닫힌 판 |
| Rain | (닫힌 물방울) | ✅ 의도대로 |

**Rain만 잘 나온 건 실력이 아니라 애초에 닫힌 외곽선이 자연스러운 소재였기 때문이다.**

### 대응 — 전역 규칙을 고치지 않고 분기시켰다

| 형태 성격 | 템플릿 | 형태를 정의하는 방식 |
|---|---|---|
| **닫힘** — 물방울·결정·구체·아치·링 | `templates/glass-icon.md` | 윤곽선과 두께 |
| **열림** — 퍼지는 빛·깃털·연무 | `templates/diffuse-icon.md` | **밀도 그라데이션** |

확산형 템플릿의 핵심 문장은 이것이다.

```
The outer boundary is NOT an edge. The material simply becomes sparser until it
blends into the black, with no rim, no outline, no cut-off.
```

**둘을 섞으면 안 된다.** `glowing rims`가 한 줄이라도 들어가면 닫힌 외곽선이 되살아난다.

---

## 4. 12개 아이콘 — 의도와 핵심 지시문

> ⚠️ **`검증됨` 표시가 없는 것은 아직 생성해보지 않은 초안이다.**
> 실제로 돌려보면 바뀔 수 있다.

각 항목의 영문은 프롬프트 ③(THE ICON) 섹션의 **핵심 한 문장**이다.
실제 프롬프트에서는 여기에 재질·조명 서술이 더 붙는다.

---

### 1. Rain — 액체 ✅ 검증됨

**의도** — 구름 없이, 낙하하는 물 자체만으로 비로 읽히게 한다.
**템플릿** `glass` · **원형** 수직 액주

```
The hero is a VERTICAL LIQUID FORM in FREE FALL, clearly taller than it is wide.
Its upper end is a fine tapering tip that is ALREADY FREE IN THE AIR — nothing
holds it, no source, no spout, no gathered head anywhere above the water. The
column is thinnest at its trailing upper tip and swells downward as the fall
gathers speed. Beneath it, two or three separated droplets continue down the
same vertical line, each rounded and heavy at the BOTTOM leading edge with a
fine tail drawn out ABOVE it.
```

**핵심** — 굵기 방향. 위가 굵으면 흘러내리는 점적이 되고, **위가 가늘고 아래가 굵어야** 낙하가 된다.
1차에 이걸 반대로 써서 실패했다.

---

### 2. Sunlight — 발광 ⚠️ 재시도 필요

**의도** — 구에 광선을 붙이지 않고, 중심에서 빛이 번져 나가는 하나의 덩어리로.
**템플릿** `diffuse` (1차는 `glass`로 시도했다가 외곽선이 닫힘)

```
ONE single continuous sculptural mass. The center and the outer radiance are the
SAME piece of glass, flowing into each other with smooth filleted transitions —
there is no seam, no joint, no socket where anything attaches. The center is a
CONVEX DOMED lens with real volumetric thickness, its brightest core glowing
from deep inside. From that dome the material SPREADS OUTWARD and thins as it
goes. The perimeter reads as a single spreading form rather than a set of
counted rays.
```

**핵심** — `sphere + attached rays` 문법을 절대 쓰지 않는다. 이전 버전 실패의 원인이었다.
**남은 문제** — `glass` 템플릿으로는 외곽이 톱니처럼 닫힌다. `diffuse`로 재시도해야 한다.

---

### 3. Aurora — 발광·볼류메트릭 ⚠️ 재시도 필요

**의도** — 두께가 아니라 **주름이 겹치는 곳에서만** 밀도가 생기는 얇은 빛의 커튼.
**템플릿** `diffuse` (1차는 `glass`로 시도했다가 하단이 잘림)

```
The hero is a TALL VERTICAL CURTAIN, clearly taller than it is wide. The sheet is
EXTREMELY THIN — a wafer with almost no bulk — folding back and forth in smooth
vertical pleats that run the full height, like fabric caught in a slow current.
Where the pleats overlap and the viewer looks through several layers, the colour
deepens and glows brighter; where the sheet turns to face the viewer flat, it
thins toward near-transparency. The bottom edge softens and breaks into fine
vertical striations that fade downward.
```

**핵심** — 밀도의 출처가 두께가 아니라 **겹침**이라는 것. 유리 덩어리가 되면 오로라가 아니라 초록 슬래브다.
**남은 문제** — 세로가 안 길어지고 하단이 안 흩어진다.

---

### 4. Snowflake — 결정

**의도** — 육각 대칭 격자. 이 세트에서 유일하게 기하학적으로 완벽한 형태.
**템플릿** `glass` · **원형** 결정 격자

```
A six-fold symmetrical ice lattice grown outward from a single centre — six
identical arms, each carrying smaller side-branches at matching angles. The
plate is thin but has real glass thickness, so the internal structure stays
visible through it and each facet catches the light at a different angle.
```

**주의** — Frost와 재질이 같으므로, 실루엣(**대칭 격자** vs 비대칭 성장)으로 확실히 갈라야 한다.

---

### 5. Lightning — 플라즈마

**의도** — 구름 아래 번개가 아니라, 방전 채널 단독으로.
**템플릿** `glass` · **원형** 분기하는 각진 채널

```
ONE continuous discharge channel branching downward through open air — a main
channel that forks into progressively thinner limbs. Every segment is straight
and angular with abrupt changes of direction; there are no curves anywhere in
the form. Plasma glows from inside the channel, brightest at the trunk and
fading toward the branch tips. Nothing above it, nothing below it.
```

**주의** — 이 세트에서 **곡선이 없는 유일한 실루엣**이다. 그게 구분점이니 살려야 한다.
구름을 얹는 순간 이전 버전의 실패가 재현된다.

---

### 6. Rainbow — 광학

**의도** — 납작한 무지개 띠가 아니라, 빛을 분산시키는 **입체 프리즘 조각**.
**템플릿** `glass` · **원형** 프리즘 아치

```
A thick arc of glass whose material separates white light across its own depth —
the band reads as a solid three-dimensional wedge with visible thickness at its
cut ends. Colour emerges from within the glass as light bends through it, not
painted onto its surface.
```

**핵심** — "색을 칠한 아치"가 아니라 "굴절로 색이 생기는 유리". 이 프로젝트 재질 언어를 가장
직접적으로 증명하는 subject다.

---

### 7. Frost — 결정

**의도** — 표면에서 한 방향으로 자란 침상 결정. 대칭이 아닌 유기적 성장.
**템플릿** `glass` · **원형** 침상 성장

```
Ice needles grown in ONE direction from a single base — a fern-like spread of
fine crystalline spines, longest near the root and shortening outward. The
growth is asymmetric and organic, never mirror-symmetrical. Opaque white where
the needles cluster densely, clear ice where they thin out.
```

**주의** — Snowflake와 헷갈리지 않게 **비대칭**을 강조해야 한다.

---

### 8. Hail — 결정

**의도** — 우박이 자란 이력이 내부에 기록돼 있다는 것. specimen 개념에 가장 잘 맞는다.
**템플릿** `glass` · **원형** 얼음 구체 군집

```
A cluster of ice spheres, the largest one cut open to reveal concentric growth
layers inside — alternating clear and milky bands, each recording one rise and
fall through the storm. The cut face is polished flat so the internal rings read
cleanly against the rounded outer surfaces.
```

**핵심** — **단면을 드러내는 것**이 이 아이콘의 전부다. 안 그러면 그냥 유리구슬로 읽힌다.
**주의** — 구름에서 떨어지는 구도를 쓰지 않는다.

---

### 9. Moonlight — 발광

**의도** — 납작한 초승달 기호가 아니라 곡면 볼륨을 가진 조형.
**템플릿** `glass` · **원형** 초승달

```
A crescent carved as a real curved volume — a thick glass sickle with genuine
depth front-to-back, its concave inner curve catching and holding the light. A
faint halo of scattered glow surrounds it without touching the form.
```

**주의** — 12개 중 **전형적 UI 기호에 가장 가까운 소재**다. 두께와 볼륨을 놓치면 앱 아이콘이 된다.

---

### 10. Fog — 볼류메트릭

**의도** — 이 세트에서 유일하게 **윤곽선이 없는** 아이콘.
**템플릿** `diffuse` · **원형** 수평 적층

```
A low horizontal band of luminous volume, densest along its middle and thinning
both upward and downward until it dissolves into the black. There is no edge
anywhere — the form has no boundary, only a falloff.
```

**주의** — 가로 3줄 기호(표준 안개 아이콘)로 축약되지 않게 해야 한다. 밀도로만 만든다.
**난이도 최상** — 경계가 없는 것을 아이콘화하는 게 이 세트에서 제일 어렵다.

---

### 11. Wind — 흐름 · 템플릿 판단 보류

**의도** — 보이지 않는 매질에 물성을 부여한다.
**템플릿** ⚠️ 리본은 외곽선이 닫히지만 바람 자체는 비가시라, `glass`/`diffuse` 둘 다 시도해봐야 한다.

```
A ribbon of moving air caught mid-flow, twisting once around its own axis so
that both of its faces are visible at once. It is open at both ends — it enters
and leaves the frame without beginning or ending anywhere.
```

**핵심** — **양 끝이 열려 있어야** 한다. 닫으면 장식용 리본이 된다.

---

### 12. Tornado — 흐름

**의도** — 회전이 형태에 각인된 나선. 상단을 구름으로 막지 않는다.
**템플릿** `diffuse` · **원형** 나선 소용돌이

```
A funnel of rotating volume, wide at the top and narrowing to a point at the
bottom, its density built entirely from spiral striations winding around the
axis. The top ends in open air — nothing caps it, nothing hangs above it.
```

**주의** — 상단을 구름으로 마감하는 순간 `cloud + X` 문법으로 돌아간다. **나선 자체가 형태의 끝**이다.

---

## 5. 실제로 쓴 전체 프롬프트 3개

지금까지 실제로 생성해본 3개의 전문이다. 위 ①~⑨ 구조가 어떻게 채워지는지 볼 수 있다.

전문은 각 로그 파일에 있다.

| Subject | 파일 | 결과 |
|---|---|---|
| Sunlight | `prompts/2026-08-14-sunlight-prototype.md` | 형태는 잡힘 / 외곽선이 닫힘 |
| Rain (1차·2차) | `prompts/2026-08-14-rain-aurora-prototype.md` | 1차 실패 → 2차 성공 |
| Aurora | `prompts/2026-08-14-rain-aurora-prototype.md` | 부분 성공 |

각 로그에는 **실패 원인과 무엇을 고쳐서 해결했는지**가 함께 적혀 있다.
특히 Rain 1차→2차는 한 구절(`a heavier gathered head at the top`)을 바꿔서 해결된 사례라 참고할 만하다.

---

## 6. 생성 설정

| 항목 | 값 |
|---|---|
| 모델 | `nano_banana_pro` (Nano Banana Pro) |
| 비율 | **1:1** (아이콘) |
| resolution | **`2k` 명시** |
| 장수 | 1장씩 |
| 배경 | pure black `#000000` |
| 조명 | 상단 좌측 키라이트 |

**주의 두 가지**

- MCP 경로에서 resolution 기본값은 `1k`다. `2k`를 명시하지 않으면 저해상도로 나온다.
  비용 차이는 없으므로 항상 명시하는 게 낫다.
- `nano_banana_2`는 **하위 모델**이다. 헷갈리지 않게 주의.

### 생성 전 체크 (권장)

경로가 어긋나 규칙 파일이 안 읽히면 프롬프트가 아무리 좋아도 소용없다.
생성 전에 **읽은 파일 목록과 각 파일에서 실제 한 줄씩 인용**해 확인하고 넘어간다.

```
CLAUDE.md (7,937 B / 136줄)
  → "모델: Nano Banana Pro — MCP model 값은 nano_banana_pro"
style/higgsfield-style.md (4,272 B / 86줄)
  → "Premium 3D product-visualization graphic, dark mode, Apple-keynote render style."
```

---

## 7. 다른 주제로 바꿔 쓰는 법

이 구조는 날씨가 아니어도 쓸 수 있다. 순서대로 하면 된다.

### ① subject를 이름이 아니라 실루엣 원형으로 고른다

이름부터 고르면 비슷한 것끼리 모인다. **형태 원형**을 먼저 나열하고 원형당 최대 2개 쿼터를 건다.
점수가 아니라 구조로 중복을 막는 게 핵심이다.

### ② 5축으로 채점한다

**Total = S + M + C + R + (6 − D)**

| 축 | 의미 | 방향 |
|---|---|---|
| S | Silhouette Distinctness — 실루엣이 구분되는가 | 높을수록 |
| M | Material / Lighting Potential — 재질·조명 잠재력 | 높을수록 |
| C | Concept Fit — 콘셉트 적합도 | 높을수록 |
| **R** | **Semantic Recognizability — 라벨 없이 읽히는가** | 높을수록 |
| D | 진부한 기존 아이콘 문법 의존도 | **낮을수록** |

R을 꼭 넣으시라. 이걸 빼면 "독창적인데 아무도 못 알아보는" 세트가 나온다.
실제로 `S ≥ 4` **그리고** `R ≥ 4`를 동시에 만족하는 후보는 20개 중 8개뿐이었다.

### ③ 각 subject의 외곽선 성격을 먼저 판정한다

**닫힘 / 열림** 둘 중 하나로 나누고 템플릿을 배정한다. 이걸 안 하면 3장에서 설명한 충돌이 난다.

### ④ 기준 아이콘을 하나 정한다 — 태양 같은 소재는 피한다

모델의 선입견이 강한 소재(해, 별, 하트 등)는 스타일 기준을 잡는 첫 타자로 최악이다.
**형태가 안정적이고 재질이 명확한 것**을 첫 타자로 삼는다.

### ⑤ 첫 장이 만족스러우면 그걸 레퍼런스 이미지로 쓴다

`nano_banana_pro`는 `image_references`를 지원한다(최대 14장).
**글보다 이미지가 훨씬 강한 제약**이다. 이때 형태와 재질을 분리해 지시한다.

```
Use the attached image as a STYLE / MATERIAL reference only — the SHAPE is a {오브젝트}
```

### ⑥ 실패하면 금지 문구가 아니라 형태 서술을 고친다

이 문서에서 딱 하나만 가져가신다면 이것이다.

> **금지 문구를 늘려도 형태는 안 고쳐진다. 형태를 지시하는 문장 자체를 의심하라.**
> **그래도 안 되면, 전역 스타일 규칙이 그 형태와 충돌하는 건 아닌지 보라.**
