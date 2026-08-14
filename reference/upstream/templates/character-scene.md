# 템플릿: 캐릭터 장면 (Character Scene)

캐릭터가 1명 이상 등장하는 장면 생성 시 이 골격을 사용한다.
`{...}` 자리를 채우고, 등장 캐릭터의 영문 블록은 `style/characters.md`에서 그대로 복사한다.
실전 검증된 포맷 (5인 오피스 장면 v2 기준).

---

## 프롬프트 골격

```
<<<element-id-1>>> <<<element-id-2>>> ... # {장면 제목}

## Scene
{장소·상황·핵심 액션을 3~5문장. 누가 무엇을 하고 나머지는 어떤 반응인지,
모두 바닥에 서 있는지 등 물리적 배치까지 명시.}

## Cast — EXACTLY these {N} characters, no one else
Only {NAME1}, {NAME2}, ... appear. No additional people, no background bystanders,
no duplicates.
{공통 얼굴 스타일 블록 — characters.md에서 복사}
{캐릭터별 영문 외형 블록 — characters.md에서 복사, 각자 Expression 추가}

## Environment
{배경 디테일: 조명, 소품, 초점 오브젝트}

## Camera / Composition
Stable, balanced, eye-level {shot type}. All figures clearly framed and grounded,
none cut off. {주인공 배치 설명}. Calm, orderly composition. Shallow depth of field.

## Style
Soft-matte vinyl collectible-figure render, smooth surfaces, studio-soft global
illumination, gentle shadows, high detail, clean and steady composition,
no harsh contrast.

## Critical conditions (must all hold)
1. ONLY these {N} characters appear — no extra people or duplicates.
2. ALL human characters share the identical simple solid-black oval eye style.
3. {캐릭터별 필수 제약 — characters.md의 '항상 적용되는 제약'에서 가져옴}
4. Preserve each character's body proportions, outfit, and hair as reference.
5. {이번 장면 고유의 제약 — 표정 대비, 소품 위치 등}
6. Stable, grounded, balanced composition — no unstable or scattered framing.

## Negative
{아래 공통 Negative} + {캐릭터별 Negative} + {이번 장면 고유 Negative}
```

---

## 공통 Negative (항상 포함)

```
extra characters, additional people, duplicated characters, unstable composition,
tilted framing, scattered layout, floating characters, cropped characters,
extra fingers, deformed hands, distorted faces, changed facial style,
wrong proportions, photorealistic humans, altered outfits, inconsistent eye style,
detailed eyes, realistic eyes, text watermark, logo, low quality, jpeg artifacts,
cluttered background, harsh lighting
```

## 캐릭터별 필수 Negative (해당 캐릭터 등장 시 추가)
- 비비: `BIBI too small, tiny BIBI, BIBI at feet, pet-sized blob, BIBI turned humanoid, BIBI on desk`
- 시원: `missing hairpin, unreadable hairpin text, blurry hairpin text`
- 스무: `SEUMU different eyes, narrowed eyes`

---

## 인원수 4명 이상 / 좌석·자리 배치가 있는 장면 — 좌석표(Seating chart) 필수

**"EXACTLY N characters"만으로는 인원수가 안 잡힌다.** 집합으로 서술하면
(`두 줄 x 세 개 책상에 여섯 마리가 앉아 있다`) 모델이 자리를 비워 버린다.
→ **자리 하나마다 누가 앉는지 한 줄씩 개별 지정**한다. 포즈까지 각 줄에 붙이면 클론 방지까지 된다.

```
## Seating chart — count them out, one {character} per {seat}
- FRONT ROW, LEFT desk: {이름}, {한 줄 포즈/표정}
- FRONT ROW, MIDDLE desk: {이름}, {한 줄 포즈/표정}
- ... (자리 수만큼 전부)

{N-1} seated + {주인공} standing = {N} characters total in the image.
```

- 마지막의 **덧셈 문장(“6 + 1 = 7”)을 반드시 넣는다.**
- Critical conditions에 `EVERY seat is occupied — NO empty chair, NO unoccupied seat` 를 넣고
  Negative에도 중복 기재: `empty desk, empty chair, unoccupied seat, vacant seat, missing student, large empty floor gap`
- 실측 사례: `prompts/2026-08-01-penguin-classroom-7.md` (1차 6마리 → 좌석표 적용 후 7마리 정확)

## 인원수·액세서리는 "총 개수"로 못박되, 캐릭터 블록보다 앞에 크게 쓰지 말 것

- 특정 액세서리를 일부만 착용하는 장면은 **총 개수를 숫자로 명시**한다.
  `Exactly THREE light-blue bandanas appear — on A, on B, and on C. The other four have bare necks.`
  Negative: `only one bandana, only two bandanas, four bandanas`
- **단, 이 개수 섹션을 프롬프트 맨 앞에 길게 쓰면 캐릭터 블록이 밀려서 재질·얼굴 무늬가 날아간다.**
  실측: 무광 클레이 인형처럼 바뀌고 퍼디의 눈 주변 흰 패치가 통째로 사라졌다.
  → 개수 문장은 **짧게 한두 줄**, 캐릭터 영문 블록은 앞쪽에 온전히 유지.
  Negative 상시 포함: `smooth clay render, matte clay figurine, polished plastic surface,
  no fur texture, plain unmarked face, missing white face patches`
- 카메라 앞을 막는 뒷모습 캐릭터가 끼어들면 인원수가 어긋난다.
  `Every character faces the camera front or three-quarter; none seen from behind` +
  Negative `penguin seen from behind, back of head facing camera, figure blocking the camera,
  character cropped at bottom edge`
- 조건을 여러 개 동시에 강화하면 **하나를 잡는 순간 다른 하나가 풀리는 시소 현상**이 나타난다.
  실측 사례에서 인원수 → 액세서리 → 재질 → 부리색이 돌아가며 어긋났다.
  요구가 4개 이상이면 **재생성 3회 안에 안 잡히는 것을 전제**로, 가장 근접한 결과를 사용자에게 보이고
  남은 항목을 물어보는 편이 크레딧 효율이 좋다.

## 이름 없는 엑스트라 캐릭터 (등록 Element 없음)

등록 캐릭터를 베이스로 한 "일반 ○○ N명" 요청은 새로 묘사하지 말고
**베이스 캐릭터의 영문 블록을 통째로 복사한 뒤 식별 요소(액세서리·소품) 문장만 삭제**하고,
그 자리에 **없다는 사실을 강하게 명시**한다.

```
**THE {N} PLAIN {TYPE} (extras):** built EXACTLY like {BASE} — {블록 복붙, 액세서리 문장만 제거}.
**They wear NO {액세서리}, NO ... and NO accessories of any kind — completely bare {부위}.**
Their colours and markings are identical to one another; only their poses and expressions differ,
as listed in the seating chart, so they do not read as copy-pasted clones.
```
- Negative에 `{액세서리} on extras, extras wearing {액세서리}` 를 넣어 등록 캐릭터의 액세서리가
  엑스트라에게 번지는 것을 막는다.
- 엑스트라와 등록 캐릭터의 **상대 크기**도 한 문장으로 못박는다.

## 작성 요령 (시행착오에서 얻은 규칙)
- **주인공 먼저, 배경 나중.** 빈 컨테이너를 앞에 쓰면 주인공이 빠진다.
- 캐릭터 수를 "EXACTLY these N characters"로 못박고 Negative에도 중복 기재.
- 문제됐던 요소는 3중 방어: 캐릭터 블록 내 강조(**bold**) + Critical conditions 번호 + Negative.
- 모니터/화면 속 내용은 "reads as messy/broken code output without any real legible sentences"처럼 '읽히지 않는 텍스트'로 지정해야 이상한 문장이 안 박힌다.
- 읽혀야 하는 텍스트는 `"..." rendered sharp, crisp, and clearly legible`.
- 캐릭터를 가구 위에 올리지 말 것 → "All characters stand on the FLOOR" + Negative `character on desk`.
- 모델·비율: Nano Banana Pro, 4:3 (썸네일이면 16:9).
