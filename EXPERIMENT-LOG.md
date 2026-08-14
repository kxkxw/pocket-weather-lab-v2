# EXPERIMENT LOG — V1에서 얻은 교훈

> **이 문서의 사용 범위**
>
> 여기 기록된 내용은 **학습 자료**다.
> 이 문서의 실패 목록을 **새로운 전역 Negative로 복사하지 않는다.**
> 전역 파일(`style/`, `templates/`, 루트 `CLAUDE.md`)에 subject-specific 제약을
> 옮겨 적는 행위 자체가 V1의 실패 원인이었다.
>
> 참조: V1 저장소 `kxkxw/pocket-weather-lab` (읽기 전용 참고. 수정·push 하지 않는다)

---

## 1. Sunny 형태 실패

### 관측된 증상

- sphere + attached rays 구성이 **virus처럼** 생성됨
- ray가 **capsule-shaped peg**(막대 못) 형태로 붙음
- **ray 개수 제어 실패**
- **Negative를 계속 추가해도 근본적으로 해결되지 않음**

### V1에서 실제로 무슨 일이 있었는가 (원문 확인)

V1의 `style/style/weather-subjects.md` "01. SUNNY" 항목은 최종적으로
**Critical Conditions 9개 + subject-specific Negative 17개**까지 늘어났다.

Negative에는 `NOT a virus` / `NOT a sea urchin` / `NOT a ball with sticks` /
`NOT capsule-shaped rays` / `NOT cylindrical pegs` / `NOT antenna-like protrusions` /
`NOT tentacles` 등이 누적됐다.

그럼에도 **positive geometry 서술은 끝까지 바뀌지 않았다.**

> "One full rounded 3D **spherical** sun body."
> "Eight short sun rays **arranged evenly around the outer silhouette of the sphere**."
> "Rays should **radiate directly outward from the spherical body**."

즉 `구(球) + 바깥으로 붙은 8개의 돌기`라는 **구성 문법 자체는 유지된 채**
"그렇게 보이지 말라"는 문장만 17줄 쌓였다.

### 해석

**Negative의 문제가 아니라 positive geometry 서술의 문제였을 가능성이 크다.**

"무엇이 아닌지"를 아무리 늘려도, 프롬프트가 지시하는 구성 문법이
`sphere + 방사형 돌기`인 이상 모델이 만들 수 있는 것은
바이러스·성게·톱니바퀴 계열의 형태다. 그 문법 안에서는 회피 대상과 지시 대상이
사실상 같은 것을 가리킨다.

### 현재 가장 유력한 가설 (⚠️ 미검증)

> **sphere + attached rods** 보다
> **convex / domed center + integrated spreading sunburst perimeter** 가
> 사용자가 원한 레퍼런스에 더 가까워 보였음.
>
> 즉 중심 볼륨에 막대를 **붙이는(attach)** 구성이 아니라,
> 중심의 볼륨에서 빛이 **번져 나가며 하나의 형태로 통합되는(integrate)** 구성.
>
> **다만 이것은 가설이며, Phase 2 visual prototype에서 검증하기 전까지
> 최종 Sunny geometry로 확정하지 않는다.**

Phase 2에서 이 가설을 실제 이미지로 검증하기 전까지:

- 이 가설을 subject 정의에 "확정 사양"으로 적지 않는다
- 이 가설을 `style/` 또는 `templates/`의 전역 규칙으로 올리지 않는다
- 검증 결과가 나온 뒤에만 해당 subject 파일에 기록한다

### 부수적 관찰

V1의 Sunny 정의는 동시에
`"The overall silhouette must remain recognizable as a **classic sun symbol**"`을
요구하고 있었다. 이는 **원칙 1(날씨 앱 아이콘을 만들지 않는다)과 정면으로 충돌**한다.
specimen으로 재해석하라면서 동시에 전형적 태양 기호로 읽히라고 요구하면
모델은 둘 사이의 어정쩡한 형태를 낸다.

---

## 2. Subject 시스템 실패

### 관측된 증상

- **cloud 기반 아이콘이 너무 많이 반복됨**
- **Rain / Snow / Lightning / Hail / Storm 등이 비슷한 silhouette가 됨**
- 전체가 **traditional weather app icon set**처럼 보임

### 해석

위 5개는 전부 `cloud + X` 문법을 공유했다.
subject 이름은 5개지만 실루엣 원형은 사실상 1개(구름 덩어리)였고,
X(빗방울/눈송이/번개/우박)는 실루엣이 아니라 **부착된 장식**에 가까웠다.

아이콘 크기로 축소되면 부착물의 차이는 사라지고 구름 덩어리만 남는다.
"12개가 한눈에 구분될 것"이라는 성공 조건이 여기서 무너졌다.

### V2에서의 대응

subject를 이름이 아니라 **실루엣 원형(silhouette archetype)** 단위로 먼저 분류하고,
**원형당 최대 2개**라는 쿼터를 건다. 점수가 아니라 구조로 중복을 차단한다.
(`subjects/subject-candidates.md` 참조)

---

## 3. Process 실패

### 관측된 증상

- **12개를 너무 일찍 고정함**
- **subject 설계 전에 style/template을 과도하게 세분화함**
- **한 번의 generation error를 전역 규칙으로 계속 누적함**
- **실제 visual prototype보다 prompt text를 먼저 지나치게 복잡하게 만듦**

### 구조로 남은 흔적 (원문 확인)

- V1 루트 `CLAUDE.md`의 "Critical Conditions Rule" 예시가
  **Sunny 전용 Negative 6줄**(`NOT a virus`, `NOT a ball with sticks`,
  `NOT capsule-shaped pegs` …)로 채워져 있었다.
  → **1개 subject의 실패가 전역 규칙 문서에 상주**하게 된 상태.
- subject 정의가 `prompts/subjects.md`와 `style/style/weather-subjects.md`
  **두 곳에 중복** 존재했고, 후자는 16KB까지 비대해졌다.
- `style/style/` 처럼 경로가 중첩된 디렉토리가 생겼다.
  → 구조가 설계된 게 아니라 **누적되며 자란** 신호.

### 해석

셋 다 공통점은 **"텍스트로 형태 문제를 풀려고 했다"**는 것이다.
이미지 문제는 이미지로 확인해야 하는데, 확인 없이 규칙만 늘렸고,
늘어난 규칙은 다음 생성의 정확도를 오히려 떨어뜨렸다.

### V2에서의 대응

| V1 실패 | V2 장치 |
|---|---|
| 12개 조기 고정 | Phase 1에서 20개 후보 평가, 12개는 **미확정** 유지 |
| style/template 조기 세분화 | **Phase 3 전까지 강의 원본 파일 수정 금지** |
| 1회 오류의 전역 누적 | 전역 승격은 **2개 이상 subject에서 재현된 경우에만** |
| prototype보다 텍스트 우선 | Phase 2에서 **3장 실물 검증 후에** style 확정 |
| 구조가 자라남 | `reference/upstream/` 스냅샷과 diff로 오염도 상시 점검 |

---

## 4. 멘토 피드백으로 드러난 두 가지 (2026-08-14)

### 4-1. V1의 파일 경로 중첩 버그 — 규칙 파일이 읽히지 않았다

V1 저장소(`kxkxw/pocket-weather-lab`)의 실제 구조:

```
CLAUDE.md
style/consistency-check.md
style/style/higgsfield-style.md     ← style 2번 중첩
style/style/weather-subjects.md     ← style 2번 중첩
style/visual-style.md               ← 어디서도 참조되지 않음
templates/glass-icon.md
```

`CLAUDE.md`는 `style/higgsfield-style.md`를 가리키는데 실제 파일은
`style/style/` 안에 있었다. **규칙 파일이 읽히지 않은 채 생성이 돌아갔을 가능성이 크다.**
V1에서 아무리 규칙을 정교하게 써도 결과가 개선되지 않았던 이유의 유력한 후보다.

- **V2에는 이 문제가 없다.** `style/higgsfield-style.md`가 실제 경로다 (중첩 없음, 고아 파일 없음).
- 따라서 **V2 Phase 2 결과물의 원인은 이것이 아니다.** 생성 전 파일을 읽고
  각 파일에서 실제 한 줄씩 인용해 확인했다.
- 대응: 루트 `CLAUDE.md`에 **'읽기 검증' 단계와 '경로 규율' 절**을 추가했다.
- V1 저장소는 **실험 기록으로 보존한다.** 고치면 이 실패의 증거가 사라진다.

### 4-2. 닫힌 외곽선 규칙 vs 퍼지는 형태 요구의 충돌 ★

이쪽이 훨씬 중요하다. **V2 Phase 2 결과물의 실제 원인이다.**

`templates/glass-icon.md`의 핵심 재질 규칙
`glowing rounded rims` · `visible glass thickness` · `glossy specular highlights`는
본질적으로 **닫힌 윤곽선을 전제**한다. 유리에 두께가 있으려면 안과 밖을 가르는 경계가 필요하다.

여기에 "번져 나간다 / 흩어진다 / 깃털처럼 사라진다"를 요구하면
**스타일 규칙과 형태 요구가 서로 싸우고, 모델은 거의 항상 스타일 규칙을 이긴다.**

#### Phase 2 관측 — 세 장 모두 같은 증상

| subject | 프롬프트가 지시한 것 | 실제로 나온 것 |
|---|---|---|
| Sunlight | `spreads outward and thins` | 닫힌 톱니 외곽선 (기어에 가까움) |
| Aurora | `bottom edge feathers into fine striations` | 아래가 매끄럽게 잘린 닫힌 판 |
| Rain | (닫힌 물방울 형태) | ✅ 의도대로 — **충돌이 없었음** |

Rain만 깨끗하게 나온 이유는 실력이 아니라 **애초에 닫힌 외곽선이 자연스러운 소재**였기 때문이다.

#### 진단의 층위 정정

§1에서 "Negative가 아니라 positive geometry가 문제"라고 진단했다. 그 진단은 유효하다
(Sunlight·Rain 두 번 연속 검증됐다). 그러나 **그 아래에 한 층이 더 있었다.**

```
1층: Negative를 늘려도 안 된다          (V1에서 확인)
2층: positive geometry 서술이 문제다     (Phase 2 Sunlight·Rain에서 확인)
3층: 스타일 규칙 자체가 형태 요구와 충돌한다  ← 여기
```

positive 서술을 아무리 정확히 써도, 전역 스타일이 닫힌 윤곽을 강제하면 이길 수 없다.

#### 대응 — 전역 규칙을 고치지 않고 분기시킨다

`style/higgsfield-style.md`와 `templates/glass-icon.md`는 **수정하지 않았다.**
대신 `templates/diffuse-icon.md`를 **새로 추가**해 외곽선 성격에 따라 템플릿을 고르게 했다.

- 닫힌 형태(물방울·결정·구체·아치·링) → `glass-icon.md`
- 확산 형태(퍼지는 빛·깃털·볼류메트릭·연무) → `diffuse-icon.md`

이것이 V1식 대응(전역 파일에 예외를 계속 덧붙이기)과 다른 점이다.
**전역 규칙을 비대하게 만드는 대신, 규칙이 맞는 자리를 나눴다.**

### 4-3. 기준 아이콘을 Sunlight에서 Rain으로 교체

Sunlight를 첫 prototype으로 삼은 것은 V1 실패 소재를 먼저 검증하려는 의도였고,
**검증 목적으로는 타당했다.** 그러나 **스타일 기준점으로는 최악의 선택이었다.**
태양은 모델이 가진 선입견이 가장 강한 소재다.

- 스타일 기준 아이콘을 **Rain**으로 변경했다 (Phase 2에서 가장 깨끗하게 나옴).
- 이후 subject는 Rain 이미지를 `image_references`에 넣어 생성한다.
  글보다 이미지가 훨씬 강한 제약 조건이다.

---

## 미확인 사항

- V1 Sunny 실패의 최초 원인 설명 중 일부(사용자 브리프의 잘린 문장)와
  브리프 섹션 3·4의 내용은 확보하지 못했다.
  추가 정보가 확인되면 이 문서에 반영한다.
