# Pocket Weather Lab V2 — 실험 공유

> 날씨 현상을 손바닥만 한 **atmospheric specimen**으로 재해석한 3D 아이콘 패밀리 제작 실험.
> 2026-08-14 기준 Phase 2 완료. 12개 중 1개 확정.
> 수없이 다시 만들었지만, 오히려 실패한 자리들이 더 쓸모 있어 보여 정리한다.
>
> 저장소: https://github.com/kxkxw/pocket-weather-lab-v2

---

## 1. 무엇을 만들려고 했나

일기예보 앱 아이콘을 3D로 렌더링하는 게 아니라, **날씨 현상 자체를 유리 표본으로 재해석**하는 것이 목표였다.

- 햇빛 → 빛이 퍼지는 luminous specimen
- 비 → 액체와 물방울을 담은 specimen
- 오로라 → 반투명 빛의 커튼

성공 조건은 세 가지였다.
① 12개가 한눈에 서로 구분될 것 ② 3D 재질·투명도·굴절·볼륨을 보여줄 것 ③ 하나의 패밀리로 확장 가능할 것

---

## 2. V1에서 무엇이 실패했나

V1(`kxkxw/pocket-weather-lab`)에서 반복된 실패는 세 갈래였다.

**① Sunny 형태 실패** — `sphere + attached rays` 구성이 계속 **바이러스·성게**처럼 나왔다.
Negative를 늘리는 것으로 대응했고, 최종적으로 Sunny 하나에 **Critical Conditions 9개 + Negative 17개**까지 쌓였다.
`NOT a virus` / `NOT a sea urchin` / `NOT tentacles` / `NOT capsule-shaped rays` …

그런데 **positive 서술은 끝까지 그대로였다.**

> "One full rounded 3D **spherical** sun body."
> "Eight short sun rays **arranged evenly around the outer silhouette of the sphere**."

즉 `구 + 바깥에 붙은 돌기 8개`라는 **구성 문법을 유지한 채** "그렇게 보이지 말라"는 문장만 17줄 쌓은 것이다.
그 문법 안에서는 회피 대상과 지시 대상이 사실상 같은 것을 가리킨다.

**② Subject 시스템 실패** — Rain / Snow / Lightning / Hail / Storm이 전부 `cloud + X` 문법을 공유해
실루엣이 하나(구름 덩어리)로 수렴했다. 아이콘 크기로 줄이면 부착물 차이는 사라진다.

**③ Process 실패** — 12개를 너무 일찍 고정했고, 1회성 오류를 전역 규칙에 계속 누적했으며,
실물 이미지로 확인하기 전에 프롬프트 텍스트부터 복잡하게 만들었다.

---

## 3. V2에서 바꾼 것

| V1 실패 | V2 장치 |
|---|---|
| 12개 조기 고정 | 후보 20개를 5축으로 평가, 12개는 **미확정** 유지 |
| style/template 조기 세분화 | Phase 3 전까지 **강의 원본 파일 수정 금지** |
| 1회 오류의 전역 누적 | 전역 승격은 **2개 이상 subject에서 재현된 경우에만** |
| prototype보다 텍스트 우선 | **3장 실물 검증 후에** style 확정 |
| 구조가 자라남 | `reference/upstream/` 원본 스냅샷과 diff로 오염도 상시 점검 |

**subject 선정 방법도 바꿨다.** 이름이 아니라 **실루엣 원형**을 1차 축으로 놓고,
원형당 최대 2개 쿼터를 걸었다. 점수가 아니라 **구조로** 중복을 차단한 것이다.
결과적으로 12개가 12개의 서로 다른 원형을 갖게 됐고, `cloud + X`는 하나도 남지 않았다.

평가축은 5개다. **Total = S + M + C + R + (6 − D)**

| 축 | 의미 |
|---|---|
| S | Silhouette Distinctness — 실루엣이 얼마나 구분되는가 |
| M | 3D Material / Lighting Potential — 재질·조명 잠재력 |
| C | Concept Fit — specimen 콘셉트 적합도 |
| **R** | **Semantic Recognizability — 라벨 없이 무엇인지 읽히는가** |
| D | Dependence on Generic Cloud Icon — 낮을수록 좋음 |

R을 도입하자 **`S ≥ 4` 그리고 `R ≥ 4`를 동시에 만족하는 후보가 20개 중 8개뿐**이라는 게 드러났다.
12칸을 채우려면 반드시 4개는 "독창적이지만 안 읽히는" 쪽이나 "읽히지만 평범한" 쪽에서 가져와야 한다.
이 트레이드오프가 세트 구성을 가르는 실제 분기점이었다.

---

## 4. Phase 2 — prototype 3장

물성이 극단적으로 다른 3개로 "같은 패밀리로 보이면서 명확히 구분되는가"를 검증했다.

### Sunlight — 발광 계열

![Sunlight](https://d8j0ntlcm91z4.cloudfront.net/user_3Hct9uvMDrzkOVQXLbQmodixzze/hf_20260814_070444_4ecefde7-47fa-4246-a609-0164fef5a849.png)

**V1 실패는 재현되지 않았다.** 바이러스 형태도, 붙은 막대 광선도 나오지 않았다.
바꾼 것은 Negative가 아니라 **positive 서술**이었다.

> `ONE single continuous sculptural mass … there is no seam, no joint, no socket`
> `The center is a CONVEX DOMED lens`

Negative는 7줄(그중 V1 유래 3줄)로 충분했다. V1은 17줄로도 안 됐다.

다만 `softly rounded tips`를 지시했는데 **날카로운 톱니**로 나왔다. 이게 5번의 단서가 된다.

### Rain — 액체 계열

![Rain](https://d8j0ntlcm91z4.cloudfront.net/user_3Hct9uvMDrzkOVQXLbQmodixzze/hf_20260814_075213_5515d0cb-11cd-4dc7-9dbc-a8d2424a8d5b.png)

**1차는 실패했다.** 구름은 지웠는데 프롬프트에 `a heavier gathered head at the top`이 남아 있었고,
모델이 이를 "매달린 원천"으로 해석해 낙하가 아니라 **점적(dripping)**이 됐다.
금지한 구름의 자리를 물머리가 대신 차지한 것이다.

**2차에서 굵기 방향을 뒤집자 해결됐다.**

| | 1차 | 2차 |
|---|---|---|
| 상단 | `a heavier gathered head at the top` | `a fine tapering tip ALREADY FREE IN THE AIR` |
| 굵기 | 위가 굵고 아래로 가늘어짐 | **위가 가늘고 아래가 굵음** |

낙하하는 물의 실제 물리와 일치시키자 매달린 인상이 원천적으로 사라졌다.
**"positive geometry를 먼저 의심한다"가 두 번 연속 유효했다.**

### Aurora — 볼류메트릭 계열

![Aurora](https://d8j0ntlcm91z4.cloudfront.net/user_3Hct9uvMDrzkOVQXLbQmodixzze/hf_20260814_082459_0c2af7bd-2c1f-4630-82d7-33a002966d9c.png)

주름·색 중첩·3D 입체는 성립했지만, 지시한 것 중 두 가지가 안 됐다.
**세로가 길지 않았고**(거의 정사각형), **하단이 깃털처럼 흩어지지 않고 매끄럽게 잘렸다.**
그래서 오로라라기보다 파형 유리판에 가깝게 읽힌다.

---

## 5. 이번 실험에서 가장 크게 배운 것

멘토님 피드백으로 **진단에 한 층이 더 있다**는 걸 알게 됐다.

```
1층: Negative를 늘려도 형태는 안 고쳐진다          ← V1에서 확인
2층: positive geometry 서술이 문제다                ← Phase 2에서 확인
3층: 스타일 규칙 자체가 형태 요구와 충돌한다         ← 여기가 진짜였다
```

`templates/glass-icon.md`의 핵심 재질 규칙
`glowing rounded rims` · `visible glass thickness`는 **본질적으로 닫힌 윤곽선을 전제**한다.
유리에 두께가 있으려면 안과 밖을 가르는 경계가 있어야 한다.

여기에 "번져 나간다 / 깃털처럼 흩어진다"를 요구하면 **스타일 규칙과 형태 요구가 서로 싸우고,
모델은 거의 항상 스타일 규칙을 이긴다.** 세 장이 전부 같은 증상이었다.

| subject | 지시한 것 | 나온 것 |
|---|---|---|
| Sunlight | `spreads outward and thins` | 닫힌 톱니 외곽선 |
| Aurora | `bottom edge feathers into striations` | 매끄럽게 잘린 닫힌 판 |
| Rain | (닫힌 물방울) | ✅ 의도대로 — **충돌이 없었음** |

**Rain만 잘 나온 건 실력이 아니라, 애초에 닫힌 외곽선이 자연스러운 소재였기 때문이다.**

### 대응 — 전역 규칙을 고치지 않고 분기시켰다

`style/higgsfield-style.md`와 `templates/glass-icon.md`는 **한 글자도 고치지 않았다.**
대신 `templates/diffuse-icon.md`를 새로 만들어 형태 성격에 따라 템플릿을 고르게 했다.

- 닫힌 형태(물방울·결정·구체·아치·링) → `glass-icon.md`
- 확산 형태(퍼지는 빛·깃털·볼류메트릭) → `diffuse-icon.md` — **형태를 윤곽선이 아니라 밀도로 정의**

이게 V1식 대응(전역 파일에 예외를 계속 덧붙이기)과 다른 점이다.
**전역 규칙을 비대하게 만드는 대신, 규칙이 맞는 자리를 나눴다.**

---

## 6. 파일 경로 때문에 규칙이 안 읽혔던 문제

멘토님이 V1 저장소에서 찾아주신 문제다.

```
V1  CLAUDE.md 는 style/higgsfield-style.md 를 참조
    실제 파일은 style/style/higgsfield-style.md   ← style 2번 중첩
    style/visual-style.md                          ← 어디서도 참조 안 됨
```

**규칙 파일이 읽히지 않은 채 생성이 돌아갔을 가능성이 크다.**
V1에서 규칙을 아무리 정교하게 써도 결과가 개선되지 않았던 이유의 유력한 후보다.

V2에는 이 문제가 없었지만(중첩 없음, 고아 파일 없음), 재발 방지 장치를 넣었다.

**생성 전 '읽기 검증' 단계를 워크플로우에 넣었다.** 읽은 파일 목록과 **각 파일에서 실제 한 줄씩 인용**해
확인한 뒤에만 생성한다. 경로가 어긋나면 생성을 돌리기 전에 여기서 잡힌다.

```
CLAUDE.md (7,937 B / 136줄)
  → "모델: Nano Banana Pro — MCP model 값은 nano_banana_pro"
style/higgsfield-style.md (4,272 B / 86줄)
  → "Premium 3D product-visualization graphic, dark mode, Apple-keynote render style."
```

**V1 저장소는 고치지 않고 그대로 둔다.** 고치면 이 실패의 증거가 사라지기 때문이다.

---

## 7. 아직 안 풀린 것

**패밀리 일관성의 진짜 문제는 스케일이었다.**

| | Sunlight | Rain | Aurora |
|---|---|---|---|
| 화면 점유율 | ~70% | ⚠️ ~10% | ⚠️ ~85% |
| 바닥 반사 | 없음 | 약함 | 뚜렷함 |
| 배경 sparkle | 거의 없음 | 있음 | 있음 |

재질 언어(투명 유리·검은 배경·상단좌측 키라이트)는 공유하는데, **스케일과 접지 처리가 장마다 제각각**이다.
10%와 85%를 나란히 놓으면 같은 세트로 보이기 어렵다.

이건 subject 문제가 아니라 **공통 style에 스케일·접지 규약이 없기 때문**이고, Phase 3의 과제다.

**기준 아이콘도 바꿨다.** Sunlight → **Rain**.
태양은 모델이 가진 선입견이 가장 강한 소재라 기준점으로는 불리하다.
실제로 Rain이 가장 깨끗하게 나왔다. 다음 단계에서는 Rain 이미지를 `image_references`에 넣어
나머지를 생성한다 — **글보다 이미지가 훨씬 강한 제약 조건이기 때문이다.**

---

## 8. 진행 현황

| Phase | 내용 | 상태 |
|---|---|---|
| 1 | 후보 20개 평가 → 12개 working set 도출 | ✅ 완료 |
| 2 | prototype 3개 검증 | ✅ 완료 |
| 3 | 공통 style 확정 — 스케일·접지 규약 | ⏸ 예정 |
| 4 | 나머지 subject 확장 | — |

**생성 완료 1 / 12** · **12개 subject 미확정**

---

## 9. 다른 분들께 쓸모 있을 만한 것

1. **Negative를 늘리는 건 형태 문제의 해법이 아니다.** 잘못된 positive 문법이 남아 있으면
   회피 문장을 아무리 쌓아도 같은 것이 나온다. 서술 자체를 다른 문법으로 바꿔야 한다.
2. **그 아래에 스타일 규칙 충돌이 있을 수 있다.** 전역 스타일이 요구하는 성질과
   subject가 요구하는 형태가 물리적으로 양립 불가능하면, 프롬프트로는 못 이긴다. 규칙을 분기시켜야 한다.
3. **경로가 어긋나면 규칙 파일은 조용히 무시된다.** 생성 전에 "무슨 파일을 읽었고 거기 뭐라고 써 있는지"를
   확인하는 절차 하나가 헛생성을 막아준다.
4. **기준 아이콘으로 태양을 고르지 말자.** 모델의 선입견이 가장 강한 소재다.
5. **1회성 실패를 전역 규칙에 올리지 말자.** V1이 그렇게 무거워졌고, 무거워질수록 결과가 나빠졌다.
