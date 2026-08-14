# 등록 캐릭터 (Higgsfield Elements)

힉스필드에 Element로 등록된 캐릭터 목록.
캐릭터 이름이 요청에 등장하면 **이 파일을 먼저 읽고**:

1. 프롬프트 맨 앞에 `<<<element-id>>>` 토큰으로 바인딩 (여러 명이면 전원 나열)
2. 아래 **영문 외형 블록을 그대로 복사**해서 Cast 섹션에 붙인다 (바인딩+묘사 이중 안전장치)
3. 목록에 없는 이름 → 생성 전 확인
4. ID가 `(미확인)`이면 → 생성 전에 사용자에게 물어서 채운다

---

## 캐릭터 목록

| 이름 | 영문명 | 설명 | Element ID |
|------|--------|------|-----------|
| 비비 | BIBI | 파란 블롭 마스코트 (흰 dot eyes) | `1580177c-da4c-4b9d-a040-f9a7e8953997` |
| 시원 | SIWON | 긴 흑발 웨이브 소녀, "siwon" 헤어핀 | `6873f56e-188b-4ec8-99cf-cae298d05fbb` |
| 스무 | SEUMU | 갈색 웨이브 머리 소년 | `393f4f92-95cf-44a6-93eb-296afd10c202` |
| 대일 | DAEIL | 짧은 흑발 소년, 깅엄 셔츠 | `9d7f329e-2c7a-4cf5-b7bf-ccbf89584dda` |
| 이서 | ISEO | 단발+똥머리 소녀, 스트라이프 티 | `68ef958a-13ac-4726-82e3-2470e2923b4e` |
| 척 | CHUCK | 디자이너 척. 스포츠머리, Figma 링거티, 와이드 팬츠 | `0bcae52f-a71a-4efc-8be9-f51b16545136` |
| 클로드코드 | CLAUDE CODE | 코랄 오렌지 각진 블록 캐릭터 | `8d7843af-91f7-475b-945c-11aa1e117088` |
| 버디 | BUDDY | 아기 펭귄 (라이트 그레이, 액세서리 없음) | `3b6f0a26-c119-4de0-8b56-f2fc3ea49e06` |
| 퍼디 | FIRDY | 퍼스트펭귄 캐릭터 (다크 브라운, 하늘색 반다나) | `936ed1d2-6a94-484f-98ec-81024a45bf1d` |
| 찡요 | JJINGYO | - | `dabb53af-8adf-438f-a4f3-e93d11dd20d7` |
| 토리 | TORI | - | `48fba595-0bed-4d7f-b6ee-add68595bfc7` |

> ⚠️ `perdy`(`8982f936-abce-4438-95a9-1a901552dc7c`)는 `클로드코드`와 **동일한 소스 이미지**로 만들어진
> 중복 Element다 (픽셀아트 원본 기준). 신규 생성 시에는 `클로드코드`를 사용한다.

> ℹ️ 워크스페이스에 `비비-1`(레이스), `시원-1`(레이스시원) 변형 Element도 존재하지만,
> 위 표에는 **기본(main) 캐릭터 ID**를 매핑했다. 변형이 필요하면 별도 확인 후 추가.

---

## 공통 얼굴 스타일 (모든 인간 캐릭터 — Cast 섹션 첫머리에 항상 포함)

```
All human characters share the SAME soft-matte vinyl designer-toy face style:
true chibi proportions — a huge round head roughly 40-45% of the figure's TOTAL
height, a short compact body, short stubby arms and legs, rounded mitten hands with
no separated fingers, almost no neck — smooth rounded 3D surfaces, and identical
eyes: simple solid-black rounded-oval eyes each with ONE small white highlight, a
barely-visible tiny nose, a minimal curved mouth, soft oval pink cheek blush.
Every human character's eyes and proportions MUST match this exact style.
```

> ⚠️ 이 공통 얼굴 스타일은 **인간 캐릭터 전용**이다.
> 버디·퍼디(펭귄)는 광택 있는 돔형 검은 눈 스타일이므로 이 블록을 적용하지 않는다.

**비율에 대한 실측 규칙 (중요):**
- 하이라이트는 **1개**다 (과거 "2개"로 잘못 적혀 있었음 — 대일 원본 확인 결과 1개).
- **비율은 텍스트만으로 절대 안 잡힌다.** "head = 45% of total height", "2.2 head-units" 같은
  수치를 Critical conditions에 넣어도 모델이 1:3~1:3.5로 늘려 버린다.
  → **등록 캐릭터 Element를 바인딩하는 것이 유일하게 확실한 방법.**
  신규 인물을 이 스타일로 만들 때도 대일 같은 기존 캐릭터를 바인딩해 비율을 상속시키고
  헤어·의상만 바꾸는 방식이 정답이다 (`templates/photo-to-character.md` 참조).
- 비율 교정 시 **키가 큰 이전 결과물을 레퍼런스 이미지로 같이 넣으면 안 된다.** 모델이 그 비율에 끌려간다.

---

## 캐릭터별 영문 외형 블록 (복사해서 사용)

### 비비 (BIBI)
```
**BIBI (blue blob mascot):** rounded blue-to-teal gradient chubby blob body, simple
white dot eyes, white curved mouth, short stubby arms and legs. **Match the reference
SIZE exactly: BIBI is a substantial, chubby figure whose body is roughly as tall as a
human character's TORSO, its top reaching about the humans' chest/upper-chest line.
NOT tiny, NOT a small ball at their feet, NOT pet-sized.** Stands on the floor.
```
**항상 적용되는 제약:**
- 동공(눈동자) 생성 금지 — 흰색 dot eyes 유지, 눈동자·홍채 없음
- 표정 과장 금지 — 미묘하고 차분한 표정
- 크기 축소 금지 — 인간 캐릭터 가슴 높이 (Negative에 `tiny BIBI, pet-sized blob` 필수)
- 인간형 변형 금지 (Negative: `BIBI turned humanoid`)
- 옷 착용 금지 — 소품(튜브 등)은 가능하나 의상은 입히지 않는다 (Negative: `BIBI wearing clothes`)

### 시원 (SIWON)
```
**SIWON:** girl, long black wavy hair, fair skin. **A blue rounded hairpin on the
LEFT side of her hair with the lowercase text "siwon" rendered sharp, crisp, and
clearly legible.** Light-blue short-sleeve collared top (lavender peter-pan collar),
navy skirt, white socks, black Mary-Jane shoes.
```
**항상 적용되는 제약:**
- 헤어핀 "siwon" 텍스트가 선명하게 읽혀야 함 (Critical + Negative `missing hairpin, unreadable hairpin text` 필수)
- 의상을 바꾸는 씬에서도 헤어핀은 반드시 유지 (Negative에 `hairpin covered by hair` 추가)

### 스무 (SEUMU)
```
**SEUMU (boy):** brown wavy voluminous side-swept hair, fair skin, light-blue open
button-up shirt with rolled sleeves over white tee, gray cuffed pants, black shoes.
**Eyes MUST be the same simple solid-black oval style as the others — do NOT give
him different, detailed, or narrowed eyes.**
```
**항상 적용되는 제약:**
- 눈이 다르게(디테일하게/가늘게) 나오는 고질적 문제 → 눈 스타일 강제 문장 + Negative `SEUMU different eyes, detailed eyes, narrowed eyes` 필수

### 대일 (DAEIL)
```
**DAEIL (boy):** short black side-swept hair, fair skin, black-and-white gingham
flannel open over white tee, black pants, black shoes.
```

### 이서 (ISEO)
```
**ISEO (girl):** black chin-length bob with a small top knot, fair skin,
blue-and-white breton-striped long-sleeve top, cuffed blue jeans, black shoes.
```

### 버디 (BUDDY)
```
**BUDDY (baby penguin chick):** small round fluffy penguin chick covered entirely in
soft light-gray down fur with a visible brushed-fur texture. Charcoal-gray hood of
darker down covers the top of the head and runs down the back, framing a large
oval WHITE face mask around the eyes and cheeks. Tiny short gray beak. Big glossy
black dome eyes with two small white highlights each. Egg-shaped chubby body with
short stubby gray flipper wings held slightly out from the sides, and small pale-gray
webbed feet with rounded toes. NO clothing, NO accessories, NO neckwear. Soft-matte
plush 3D render, gentle ambient light.
```
**항상 적용되는 제약:**
- 아기 펭귄 비율 유지 — 머리 크고 몸통 둥근 알 모양. 성체화 금지 (Negative: `adult penguin, tall body, slim proportions`)
- 전신 회색 다운. 흑백 대비 펭귄으로 그리면 안 됨 (Negative: `black and white penguin, sharp black tuxedo pattern`)
- 부리·발은 회색. 노란 부리 금지 (Negative: `yellow beak, orange feet`)
- 액세서리 없음 — 퍼디와 혼동 방지 (Negative: `scarf, bandana, collar`)
- 눈은 광택 있는 돔형 검은 눈 + 흰 하이라이트 2개. 인간 캐릭터용 무광 타원 눈 적용 금지

#### 버디 변형 — 노란 부리 + 하늘색 반다나 (요청 시에만)

```
**BUDDY — SCENE VARIANT with a golden-yellow beak and a bandana:** everything above stays the
same, EXCEPT: his beak is a small BRIGHT GOLDEN-YELLOW beak — the same warm yellow as FIRDY's,
clearly standing out against his gray face. It is not gray and not dark. He also wears a
light-blue triangular bandana knotted at his neck like FIRDY's, the point hanging over his chest.
**His fur stays entirely soft light-gray — never recoloured into FIRDY's dark chocolate-brown.**
```
**시행착오 (2026-08-01 실측):**
- 이 변형은 기본 블록의 `Tiny short gray beak` / `NO accessories` 와 **정면 충돌**한다.
  변형을 쓸 때는 기본 블록의 그 두 문구를 **삭제**하고 위 블록으로 갈아끼운다. 남겨두면 회색 부리로 돌아간다.
- Negative에서 `gray beak on BUDDY`, `BUDDY wearing bandana`, `scarf, bandana, collar` 를 **반드시 제거**하고,
  대신 `gray beak on the gray chick, charcoal beak, dark beak, missing bandana on BUDDY` 를 넣는다.
- 노란 부리는 프롬프트 **맨 앞 별도 섹션**으로 올려도 한 번에 안 잡히는 경우가 있었다 (5회 중 1회 성공).
- 회색 몸통이 갈색으로 끌려가는 것 방지: `BUDDY recoloured dark brown, brown BUDDY, BUDDY turned into FIRDY` 유지.

### 퍼디 (FIRDY)
```
**FIRDY (first-penguin character):** plump rounded penguin with dark chocolate-brown
to near-black fur on the head, back, and flipper wings, and a large creamy-white
fur chest and belly. White face patches surround the eyes, meeting above a small
golden-yellow beak. Big glossy dark eyes with two small white highlights each.
**Wears a light-blue triangular bandana knotted at the neck, the knot sitting on his
right side with the fabric point hanging down over his white chest.** Golden-yellow
webbed feet with three rounded toes. Brushed soft-fur texture, soft-matte plush 3D
render, gentle ambient light.
```
**항상 적용되는 제약:**
- 하늘색 삼각 반다나 필수 — 목에 매듭, 삼각 끝이 가슴 앞으로 내려옴 (Negative: `missing bandana, scarf instead of bandana, wrong bandana color`)
- 부리·발은 골든 옐로우 (Negative: `gray beak, black feet`)
- 몸통은 다크 브라운 계열. 순수 검정으로 빠지지 않게 유지
- 통통한 둥근 실루엣 유지 (Negative: `slim penguin, realistic penguin`)
- 눈은 광택 있는 돔형 + 흰 하이라이트 2개. 인간 캐릭터용 무광 타원 눈 적용 금지

#### M자 이마 라인 변형 (M-SHAPED HAIRLINE — 요청 시에만)

```
**M-SHAPED HAIRLINE (describe it as a re-drawn colour boundary, not as "hair"):**
Redraw the boundary between the dark chocolate-brown head fur and the creamy-white
face. It must NOT be a smooth rounded arch or a neat hood. The creamy-white face
patch climbs FAR UP the forehead as TWO tall rounded white lobes — one rising above
each eye at the left and right temples — each lobe reaching up almost to the top of
the skull, leaving those temple areas completely bare of brown fur. Between those
two white lobes, a single NARROW pointed spike of dark brown fur comes down the exact
centre of the forehead, ending in a sharp widow's peak roughly above the middle of
the beak. Together the brown fur edge traces an unmistakable capital letter M across
the forehead — down-peak-down, high contrast, crisp and symmetrical, readable
instantly at a glance. The brown fur behind this M hairline stays full and thick over
the crown, back of the head, back and wings.
```
**시행착오 (2026-08-01 실측):**
- "M자 헤어라인/위도우 피크"라고만 쓰면 **전혀 안 먹힌다.** Element가 퍼디 원본의
  둥근 아치형 경계를 그대로 붙잡아서 1차 생성은 기본 얼굴 그대로 나왔다.
- 해결: **"머리카락"이 아니라 "갈색 털 ↔ 흰 얼굴 패치의 경계선을 다시 그린다"**로 서술한다.
  흰 lobe 2개가 관자놀이에서 정수리까지 올라가고 그 사이로 갈색 peak가 내려온다 —
  이렇게 도형으로 지정해야 나온다.
- 이 블록은 프롬프트에서 캐릭터 블록보다 **앞**, 별도 `## THE M-SHAPED HAIRLINE` 섹션으로
  올리고 Critical conditions 1번에 다시 적는다.
- Negative 필수: `smooth arched hairline, rounded brown hood, unbroken brown cap,
  straight hairline, white face patch stopping at eye level, missing M shape,
  human hair, hair strands, comb-over, bald head`

### 척 (CHUCK)
```
**CHUCK (boy):** short cropped black hair, buzzed short at the sides with a slightly
spiky textured top; warm light-tan skin; slim solid-black eyebrows. Cream / off-white
short-sleeve ringer T-shirt with navy-blue and red striped ribbed collar band and
matching striped sleeve cuffs, with the word "Figma" in small navy embroidered
lettering centred on the chest. Loose charcoal-black wide-leg pleated trousers, plain
black shoes, and a wristwatch with an olive-green strap and a round red-and-black dial
on his LEFT wrist.
```
**항상 적용되는 제약:**
- 피부톤이 다른 캐릭터보다 **한 톤 어둡다** (warm light-tan). 창백하게 나오면 재수정.
- 눈썹은 **얇고 선명한 검정** — 두껍게 나오는 경향이 있어 Negative에 `thick heavy eyebrows` 필수.
- 가슴 "Figma"는 **자수(embroidery)** 느낌, 가슴 **정중앙**. Negative에 `off-centre logo, left chest placement, flat printed ink` 필수.
- 사진 원본에서 만든 캐릭터라 비율이 늘어나기 쉽다 → 대일 Element 바인딩으로 비율 상속.

### 클로드코드 (CLAUDE CODE)
```
**CLAUDE CODE:** a small blocky coral-orange character — rectangular boxy body, two
tiny black square eyes, two small square ears on the sides, two short thick legs.
Flat solid coral-orange colour, rendered as a smooth matte 3D toy. Keep its blocky
rectangular silhouette and proportions exactly.
```
**항상 적용되는 제약:**
- 각진 블록 실루엣 유지 — 동물(개/고양이)이나 둥근 형태로 변형 금지
  (Negative: `CLAUDE CODE turned into a dog, turned into an animal, rounded soft silhouette`)
- 원본은 픽셀아트지만 생성 시에는 **3D 매트 토이**로 렌더링한다.

### 찡요 / 토리
(영문 외형 블록 미작성 — 처음 사용할 때 레퍼런스 이미지 기준으로 블록을 작성해 여기 추가한다)

---

## 대체 의상 블록 (씬별 변형)

기본 의상은 위의 "캐릭터별 영문 외형 블록"이다. 아래는 **특정 씬에서만 갈아입히는 변형**이다.

**사용 규칙**
- 사용자가 명시적으로 요청했을 때만 적용한다 (예: "바다에 맞는 아웃핏으로", "겨울옷으로").
- 요청이 없으면 **기본 의상을 유지**하고, 계절감은 소품(튜브·모자·음료 등)으로만 낸다.
- 대체 의상을 쓸 때는 템플릿 공통 Negative에서 `altered outfits`를 **제거**하고, 대신
  `school uniform, everyday street clothes` 를 Negative에 넣어 기본 의상으로 되돌아가는 것을 막는다.
- 의상만 바뀐다. **얼굴·헤어스타일·머리색·신체 비율은 그대로 유지**한다.
  Critical conditions에 `only the clothing changes` 문장을 반드시 넣는다.

### 비치 / 해변 (BEACH)

```
**BEACH OUTFIT VARIANT (use only when the user asks for beach/swim clothing):**

SIWON — a light-blue short-sleeve rash guard with a small lavender trim at the
collar, navy swim shorts, bare feet, a thin white shell bracelet on one wrist.
Hair slightly damp. The "siwon" hairpin stays on the LEFT side and must remain
sharp and clearly legible.

ISEO — a blue-and-white horizontally striped short-sleeve rash guard, cuffed
denim-blue board shorts, bare feet, round white-framed sunglasses pushed up on
top of her head. Bob and top knot unchanged.

DAEIL — an open black-and-white gingham short-sleeve beach shirt worn unbuttoned
over a plain white tank top, black-and-white patterned swim trunks, bare feet.
Hair damp and pushed back.

SEUMU — a light-blue short-sleeve rash guard over white swim shorts, bare feet.
Brown wavy side-swept hair damp. Eyes MUST stay the standard solid-black oval style.

BIBI — wears NO clothing. Give it a pale-yellow inflatable swim ring around its
body instead.

All human characters are BAREFOOT. Outfits stay modest and wholesome: rash guards
and board shorts fully covering the torso.
```

**비치 의상 적용 시 제약:**
- 각 캐릭터의 기본 의상 색·패턴을 그대로 계승해 식별 가능하게 유지
  (시원=하늘색+네이비 / 이서=블루 스트라이프 / 대일=흑백 깅엄 / 스무=하늘색)
- 전원 맨발 (Negative: `shoes, socks, long pants, skirt`)
- 노출 금지 — 래시가드로 상체 완전히 덮음 (Negative: `bikini, revealing swimwear, bare chest`)
- 비비는 옷 대신 튜브 (Negative: `BIBI wearing clothes`)
- 기본 의상 회귀 방지 (Negative: `school uniform, everyday street clothes`)

---

## 재질 변형 블록 (Material Variants)

캐릭터의 기본 렌더는 `soft-matte plush 3D`(펭귄) / `soft-matte vinyl`(인간)이다.
사용자가 재질을 지정하면 아래 블록으로 **덮어쓴다**. 형태·색·소품은 그대로 유지된다.

### PVC (피규어 / 소프트비닐 토이)

```
**MATERIAL — MOLDED PVC (this OVERRIDES the usual plush/fur render):**
The entire figure is molded PVC vinyl plastic, like a high-end collectible designer
toy: smooth semi-gloss vinyl surface with a soft satin sheen and clean specular
highlights rolling over the rounded volumes. The fur is NOT real fluff — it is
sculpted into the plastic as shallow carved grooves and soft moulded ridges, and every
colour boundary is a crisp painted separation with a slight sculpted lip along it,
like factory-applied toy paint. Fabric items (bandana, clothing) are moulded as single
solid PVC pieces with soft moulded folds, not real cloth.
```
**항상 적용되는 제약:**
- 재질 지정 시 캐릭터 블록 안의 `plush`, `brushed soft-fur texture` 문구는 **삭제**한다.
  남겨두면 플러시와 PVC가 섞여 어중간하게 나온다.
- Negative 필수: `real fur, plush toy, fuzzy fluffy surface, felt texture, matte clay`
- 조명은 스튜디오 제품컷 (`softbox highlights, soft contact shadow, neutral light-gray backdrop`)
- 받침대(디스플레이 베이스)는 요청 없으면 넣지 않는다 (Negative: `display base with text`)
- 비율: 전신 정면 피규어컷 = **3:4**

---

## 캐릭터 조합 규칙

### 버디 + 퍼디 동시 등장 (크기 대비 — 둘 다 나오면 항상 포함)
```
**BUDDY & FIRDY SIZE RELATIONSHIP (mandatory whenever both appear):**
FIRDY is the larger, older penguin; BUDDY is the small chick. BUDDY's total height is
roughly 55-60% of FIRDY's. **The top of BUDDY's head reaches only to FIRDY's
mid-chest — about level with the hanging point of FIRDY's blue bandana.** BUDDY is
noticeably rounder and fluffier in silhouette relative to his size. Both stand on the
same ground plane with their feet aligned on the same horizon line; do NOT fake the
size difference by pushing BUDDY into the background. Keep them side by side at the
same depth.
```
**항상 적용되는 제약:**
- 동일 크기 금지 (Negative: `same size penguins, BUDDY as tall as FIRDY`)
- 과도한 축소 금지 (Negative: `BUDDY too tiny, BUDDY at foot level`)
- 원근으로 크기차 위조 금지 (Negative: `BUDDY pushed to background, forced perspective`)
- 구분 규칙 유지: BUDDY는 라이트 그레이 + 회색 부리 + 액세서리 없음 / FIRDY는 다크 브라운&화이트 + 골든 옐로우 부리 + 하늘색 반다나
  (Negative: `BUDDY and FIRDY swapped, identical penguins, BUDDY wearing bandana`)

### 같은 캐릭터가 한 장면에 2번 이상 등장 (의도적 중복)

사용자가 "○○가 2번 등장" 같은 연출을 요청하면 (같은 캐릭터의 분신·1인 2역):

```
**{NAME}-A — {위치/자세 1}:** {캐릭터 영문 블록 전문}
**{NAME}-B — {위치/자세 2}:** the SAME character drawn a second time, IDENTICAL to {NAME}-A —
{주요 식별 요소를 전부 다시 나열}. **{액세서리}도 그대로 착용 — his neck is NOT bare.**
{자세만 다름}.
```
**시행착오 (2026-08-01 실측 — 5회 재생성):**
- **A/B를 하나의 블록으로 합치면 B의 액세서리가 사라진다.** 반드시 **각자 독립 블록**으로 쓰고,
  B 블록 안에서 액세서리를 처음부터 다시 서술한다 ("also wearing…" 만으로는 부족).
- 주변에 "액세서리 없는 엑스트라"가 있으면 그 지시가 B까지 덮어쓴다. → **액세서리 총 개수를 숫자로 못박는다**:
  `Exactly THREE light-blue bandanas appear in the image — on X, on Y, and on Z. The other four have bare necks.`
  Negative에도 `only one bandana, only two bandanas, four bandanas` 를 넣는다.
- 반대로 개수 지시를 프롬프트 **맨 앞 대형 섹션**으로 올리면 이번엔 캐릭터 블록이 밀려서
  **재질(플러시 털)과 얼굴 흰 패치가 통째로 날아간다** (무광 클레이 인형처럼 나옴).
  → 개수 섹션은 **짧게**, 캐릭터 블록은 앞쪽에 온전히 유지한다.
  Negative 필수: `smooth clay render, matte clay figurine, polished plastic surface, no fur texture,
  plain brown face, missing white face patches`

---

## 프롭 블록 (프롭 언급 시 불러와 사용)

### 깃발 (FLAG)
```
**FLAG PROP (use whenever a flag is mentioned):** a triangular pennant flag in the
SAME light-blue matte fabric as FIRDY's bandana, with a soft woven cloth texture.
The pennant attaches along a slim, straight, polished silver-chrome pole and tapers
to a single sharp point pointing away from the pole. **The cloth reads as genuinely
soft and lightweight: its top edge curves in one gentle, relaxed arc rather than a
straight line, and the surface carries shallow, soft folds that catch a subtle
gradient of light and shadow — the fabric settled by its own weight, not stiffened
into a flat board and not whipped up by wind.** Keep it at rest in a still moment.
A small round silver ball finial caps the top of the pole. The pennant sits in the
upper portion of the pole, well below the finial. The pole is held vertically, its
base resting on the ground beside the character.
```
**항상 적용되는 제약:**
- 삼각 페넌트 형태 유지 (Negative: `rectangular flag, square banner, swallowtail flag`)
- 깃발 색은 퍼디 반다나와 동일한 하늘색 (Negative: `red flag, white flag, wrong flag color`)
- 깃면에 문자·로고·문양 없음 (Negative: `text on flag, logo on flag, pattern on flag`)
- 천은 부드럽게 늘어진 상태 — 뻣뻣한 판재도, 펄럭이는 상태도 아님
  (Negative: `stiff flat flag, rigid cardboard flag, billowing flag, wind-blown flag, dramatic rippling`)
- 봉은 은색 크롬 + 상단 구형 마감 (Negative: `wooden pole, gold pole, no finial`)
- 기본 소지자는 퍼디(FIRDY), 한쪽 날개로 봉을 잡음. 버디가 드는 연출이면 요청 시 명시

### 바다 생물 (SEA CREATURES)
```
**DOLPHIN:** a smooth soft-matte blue-gray dolphin with a pale cream belly and a
gentle curved smile, rounded snout, water sheeting off its back and droplets
trailing from its fins. Friendly and playful. Same rounded designer-toy render
style as the characters, NOT realistic or photographic, NOT scary.

**SEA TURTLE:** a small green-and-tan sea turtle with a softly rounded patterned
shell and stubby flippers, head lifted above the water surface. Same soft-matte
toy render style.

**STARFISH:** a plump five-armed orange starfish with a slightly bumpy soft
surface, resting on wet sand. Same soft-matte toy render style.
```
**항상 적용되는 제약:**
- 개체 수를 명시하고 복수 생성 차단 (Negative: `multiple dolphins, school of fish, multiple starfish`)
- 캐릭터와 동일한 소프트매트 토이 렌더 유지 (Negative: `photorealistic animals`)
- 위협적으로 표현 금지 (Negative: `scary animals, aggressive dolphin, sharks`)
- 돌고래와 상호작용 연출 시 **접촉 지점을 명시**한다
  (예: 캐릭터의 벌린 손바닥에 돌고래가 코를 얹음 → Negative: `dolphin not touching, dolphin far away`)

---

## 관리 메모
- 캐릭터 신규 등록 → 표에 한 줄 + 영문 외형 블록 추가
- 힉스필드 웹에서 Element 삭제 → 이 파일에서도 삭제 (동기화 유지)
- 재수정 피드백으로 얻은 캐릭터별 규칙은 해당 캐릭터의 "항상 적용되는 제약"에 추가
- 캐릭터가 아닌 소품(깃발·바다 생물 등)은 "프롭 블록" 섹션에 추가
- 두 캐릭터 이상의 상대 크기·배치 규칙은 "캐릭터 조합 규칙" 섹션에 추가
- 씬별로 갈아입히는 의상은 "대체 의상 블록" 섹션에 추가 (기본 의상은 건드리지 않는다)
- 재질(PVC·메탈·클레이 등) 변형은 "재질 변형 블록" 섹션에 추가 (기본 렌더는 건드리지 않는다)
- 캐릭터의 얼굴/털 무늬를 바꾸는 변형은 해당 캐릭터 블록 바로 아래 하위 블록으로 추가
