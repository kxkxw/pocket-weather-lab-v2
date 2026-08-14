# Subject 후보 탐색 및 평가

> **상태: 미확정 (Phase 1 산출물)**
>
> 이 문서의 어떤 항목도 **최종 확정이 아니다.**
> A / B / C / D 네 조합안은 모두 **제안**이며,
> 사용자의 명시적 승인과 Phase 2 prototype 검증을 거치기 전까지 확정하지 않는다.
>
> **D안은 Phase 2를 진행하기 위한 working set으로 채택됐다 — 여전히 unconfirmed다.**
> Phase 2 prototype 3개는 **Sunlight · Rain · Aurora**로 고정.
>
> 평가 체계는 **5축(S · M · C · R · D)** 하나만 쓴다.
> `Total = S + M + C + R + (6 − D)`

---

## 평가 방법

### 1단계 — 실루엣 원형(archetype)으로 먼저 분류

subject 이름이 아니라 **형태 원형**을 1차 축으로 놓는다.
이름부터 고르면 V1처럼 `cloud + X` 5형제가 다시 만들어진다.
(→ `EXPERIMENT-LOG.md` §2)

### 2단계 — 5축 채점 (각 1~5점)

| 축 | 약어 | 방향 |
|---|---|---|
| Silhouette Distinctness | **S** | 높을수록 좋음 |
| 3D Material / Lighting Potential | **M** | 높을수록 좋음 |
| Pocket Weather Lab Concept Fit | **C** | 높을수록 좋음 |
| **Semantic Recognizability** | **R** | 높을수록 좋음 |
| Dependence on Generic Cloud Icon | **D** | **낮을수록 좋음** |

**Total = S + M + C + R + (6 − D)** → 범위 5~25점

#### Semantic Recognizability (R) 정의

라벨이나 설명 없이 아이콘만 봤을 때, 일반 사용자가 해당 날씨·대기 현상을
직관적으로 연상할 수 있는 정도.

| 점수 | 기준 |
|:-:|---|
| **5** | 형태만 봐도 주제를 쉽게 연상할 수 있음 |
| **4** | 대체로 연상되나 유사 현상과 혼동 여지 있음 |
| **3** | "물/얼음/빛" 계열까지는 읽히나 구체적 현상 특정은 어려움 |
| **2** | 형태는 인상적이나 무엇을 뜻하는지 추측이 필요함 |
| **1** | 설명 없이는 무엇인지 거의 인식하기 어려움 |

> R은 **아이콘의 기능 요건**이다. 아이콘은 감상 대상이 아니라 식별 장치이므로,
> R이 낮은 subject는 실루엣이 아무리 독창적이어도 세트 전체의 사용성을 떨어뜨린다.

### 3단계 — 총점 순위만으로 자르지 않는다 ★

세 가지를 함께 본다.

1. **S / R 동시 게이트** — `S ≥ 4` **그리고** `R ≥ 4`.
   "서로 구분되면서 동시에 읽히는" 후보만 통과. 이 게이트가 1차 기준이다.
2. **실루엣 원형 쿼터** — 원형당 최대 2개. 형태 중복을 구조로 차단.
3. **D ≥ 4 컷** — cloud 의존도가 높은 후보는 최대 1개만.

총점은 동률을 가르는 보조 지표로만 쓴다.

---

## 후보 20개

초기 후보 12개를 전부 포함하고(비교 가능성 확보), 신규 후보 8개를 더해 20개를 평가했다.

---

### 01. Sunlight — *Radial burst*

- **Core phenomenon** — 직사광. 대기를 통과해 퍼지는 가시광 그 자체
- **Primary silhouette idea** — 볼록한 돔형 중심에서 빛이 **번져 나가며 통합된** 방사 형태
- **3D material** — 내부 발광체를 감싼 반투명 앰버 레진, subsurface scattering
- **Light/refraction** — 최상. 자체 발광 + bloom + 가장자리 caustic
- **Motion/volume** — 정지된 확산. 중심에서 바깥으로 옅어지는 밀도 그라데이션
- **Similarity risk** — Sun Halo·Moonlight와 발광 공유. ⚠️ **V1 실패 subject**
- **R 근거** — 태양은 가장 보편적으로 읽히는 기상 기호. 방사형만 성립하면 즉시 인식됨
- **점수** — S 4 · M 5 · C 5 · **R 5** · D 1 → **24**

### 02. Moonlight — *Crescent luminous form*

- **Core phenomenon** — 달빛. 차갑고 약한 반사광
- **Primary silhouette idea** — 초승달 곡면 + 주위의 옅은 광륜
- **3D material** — 유백색 오팔 글래스, 내부 진주광
- **Light/refraction** — 중. 약한 확산광, 강한 대비 없음
- **Motion/volume** — 거의 정적. 고요함이 특징
- **Similarity risk** — ⚠️ 초승달은 전형적 UI 기호에 가까움 (원칙 1과 마찰)
- **R 근거** — 초승달은 태양 다음으로 보편적. 인식률은 최상급
- **점수** — S 3 · M 4 · C 4 · **R 5** · D 2 → **20**

### 03. Rainbow — *Prism arc*

- **Core phenomenon** — 물방울에 의한 백색광의 분산(dispersion)
- **Primary silhouette idea** — 두께를 가진 아치형 굴절 밴드. 납작한 띠가 아닌 입체 프리즘 조각
- **3D material** — 최상. 다층 글래스의 굴절률 차이로 색이 분리
- **Light/refraction** — 최상. 이 프로젝트의 재질 언어를 가장 직접적으로 증명
- **Motion/volume** — 정지. 각도에 따라 색이 이동하는 듯한 표현
- **Similarity risk** — 낮음. 아치 실루엣은 유일
- **R 근거** — 아치 + 스펙트럼 조합은 오해 여지가 거의 없음
- **점수** — S 5 · M 5 · C 5 · **R 5** · D 1 → **25**

### 04. Sun Halo (22° halo) — *Halo ring*

- **Core phenomenon** — 권운의 육각 얼음 결정에 의한 22도 광학 고리
- **Primary silhouette idea** — 얇고 완전한 링. 중심이 비어 있음
- **3D material** — 링 자체가 얼음 결정 렌즈. 단면에 미세 각면
- **Light/refraction** — 상. 굴절로 생긴 고리라는 원리 자체가 주제
- **Motion/volume** — 정적. 링의 부분 발광으로 광학 현상 암시
- **Similarity risk** — ⚠️ Moonlight 광륜과 중복
- **R 근거** — ⚠️ **맨 링은 "고리 / 포털 / 반지"로 읽힌다.** 22° halo를 아는 일반 사용자는 드묾
- **점수** — S 4 · M 5 · C 5 · **R 2** · D 2 → **20**

### 05. Aurora — *Curtain / wave sheet*

- **Core phenomenon** — 태양풍 입자와 고층 대기의 충돌 발광
- **Primary silhouette idea** — 세로로 주름진 반투명 커튼. 폭보다 높이가 긴 유일한 실루엣
- **3D material** — 두께가 거의 없는 발광 시트. 겹칠 때만 밀도가 생김
- **Light/refraction** — 상. 자체 발광 + 반투명 중첩
- **Motion/volume** — 최상. 흐르는 주름 자체가 움직임의 화석
- **Similarity risk** — 낮음. 커튼 형태는 유일
- **R 근거** — 오로라는 대중적으로 널리 알려짐. 다만 녹색·커튼 단서가 약하면 "빛 리본"으로 읽힐 수 있어 5는 아님
- **점수** — S 5 · M 5 · C 5 · **R 4** · D 1 → **24**

### 06. Mirage — *Layered slab (refractive)*

- **Core phenomenon** — 온도차 대기층에 의한 빛의 휘어짐, 상의 반전
- **Primary silhouette idea** — 수평 적층 슬래브. 아래층에서 상이 반전되어 갇힘
- **3D material** — 굴절률이 다른 유리층의 적층. 유리 자체가 주제
- **Light/refraction** — 최상. 굴절이 곧 현상
- **Motion/volume** — 층 경계의 흔들림
- **Similarity risk** — ⚠️ Fog와 layered slab 원형 중복
- **R 근거** — ⚠️ **아이콘 크기에서 "상의 반전"은 거의 전달되지 않는다.** 유리 블록으로만 읽힘
- **점수** — S 4 · M 5 · C 4 · **R 1** · D 1 → **19**

### 07. Rain — *Vertical liquid form*

- **Core phenomenon** — 낙하하는 액체 물방울
- **Primary silhouette idea** — **구름 없이**, 수직으로 늘어진 액주 + 낙하 중 변형된 물방울
- **3D material** — 상. 순수 액체 글래스, 표면장력 곡률
- **Light/refraction** — 상. 물방울 하나하나가 렌즈
- **Motion/volume** — 낙하의 순간 정지
- **Similarity risk** — Dew와 물방울 재질 공유 (실루엣은 낙하 vs 군집으로 구분)
- **R 근거** — 물방울·낙하선은 비를 뜻하는 가장 강한 시각 단서
- **점수** — S 4 · M 5 · C 4 · **R 5** · D 1 → **23**
  > **cloud-free vertical liquid form** 기준. 구름을 얹지 않고 액주 자체로 성립시키는 것이
  > 이 subject의 전제이며, Phase 2의 핵심 검증 항목이다.

### 08. Dew — *Droplet cluster*

- **Core phenomenon** — 응결. 표면에 맺힌 수분
- **Primary silhouette idea** — 곡면 위에 맺힌 크고 작은 물방울 군집
- **3D material** — 최상. 표면장력 반구, 각 방울의 개별 굴절
- **Light/refraction** — 최상. 각 물방울이 배경을 반전시켜 담음
- **Motion/volume** — 정적이지만 곧 흘러내릴 듯한 긴장
- **Similarity risk** — Rain과 재질 공유
- **R 근거** — "물방울"까지는 즉시 읽히나, **이슬 / 결로 / 습도 / 비 중 무엇인지 특정이 어렵다**
- **점수** — S 4 · M 5 · C 5 · **R 3** · D 1 → **22**

### 09. Virga — *Trailing wisp*

- **Core phenomenon** — 지면 도달 전 증발하는 비. 꼬리만 남는 강수
- **Primary silhouette idea** — 위는 굵고 아래로 갈수록 사라지는 꼬리
- **3D material** — 상단 액체, 하단 기화 그라데이션
- **Light/refraction** — 중상. 소멸 구간의 반투명 전이
- **Motion/volume** — 최상. 사라지는 과정 자체가 형태
- **Similarity risk** — ⚠️ **정의상 구름에 매달린 현상**
- **R 근거** — ⚠️ 기상 전공자가 아니면 이름조차 생소
- **점수** — S 4 · M 4 · C 5 · **R 1** · D 4 → **16**

### 10. Snowflake — *Faceted lattice*

- **Core phenomenon** — 육방정계 얼음 결정 성장
- **Primary silhouette idea** — 육각 대칭 격자. 내부가 비치는 구조체
- **3D material** — 최상. 투명 얼음, 각면 반사, 두께감 있는 결정
- **Light/refraction** — 상. 각면마다 다른 각도의 스펙큘러
- **Motion/volume** — 정적. 결정이 자라난 흔적을 층으로 표현
- **Similarity risk** — 낮음. Frost와 "얼음" 공유하나 실루엣은 완전히 다름
- **R 근거** — 육각 결정은 눈을 뜻하는 만국 공통 기호
- **점수** — S 5 · M 5 · C 5 · **R 5** · D 1 → **25**

### 11. Frost — *Needle / crystalline growth*

- **Core phenomenon** — 서리. 표면에서 방향성 있게 자란 침상 결정
- **Primary silhouette idea** — 한 방향으로 뻗은 깃털·양치식물형 성장. 비대칭 유기적 확산
- **3D material** — 최상. 불투명 백색과 투명 얼음의 혼재
- **Light/refraction** — 상. 침상 끝의 산란
- **Motion/volume** — 성장 방향이 곧 움직임
- **Similarity risk** — Snowflake와 재질 공유 (실루엣은 대칭 격자 vs 비대칭 성장으로 구분)
- **R 근거** — "얼음/추위"까지는 읽히나 **서리 / 성에 / 결빙 중 특정은 어렵다**
- **점수** — S 4 · M 5 · C 5 · **R 3** · D 1 → **22**

### 12. Hail — *Ice sphere cluster*

- **Core phenomenon** — 상승·하강을 반복하며 얼음층이 겹쳐 자란 우박
- **Primary silhouette idea** — 얼음 구체 군집. 단면을 드러내 내부 동심원 성장층 노출
- **3D material** — 최상. 투명/백탁 층이 교대로 겹친 내부 구조 — specimen 개념에 최적
- **Light/refraction** — 상. 층마다 다른 굴절
- **Motion/volume** — 성장 이력이 내부에 기록된 형태
- **Similarity risk** — ⚠️ 외곽이 단순 구체라 아이콘 크기에서 Cloud/orb와 혼동 위험
- **R 근거** — 얼음 구체는 **진주 / 유리구슬 / 물방울**로 읽힐 수 있음. 낙하 단서가 있어야 우박으로 특정됨
- **점수** — S 3 · M 5 · C 5 · **R 3** · D 3 → **19**

### 13. Lightning — *Branching shard*

- **Core phenomenon** — 대기 절연 파괴에 의한 방전 채널
- **Primary silhouette idea** — 불규칙 분기하는 각진 채널. 곡선이 없는 유일한 실루엣
- **3D material** — 상. 내부에서 빛나는 플라즈마를 감싼 투명 채널
- **Light/refraction** — 중상. 굴절보다 **발광**이 주역
- **Motion/volume** — 순간의 정지. 분기 끝의 밝기 감쇠
- **Similarity risk** — ⚠️ 구름 아래 번개라는 관습에서 벗어나야 함
- **R 근거** — 지그재그 방전 형태는 만국 공통 기호
- **점수** — S 5 · M 4 · C 4 · **R 5** · D 3 → **21**

### 14. St. Elmo's Fire — *Point corona crown*

- **Core phenomenon** — 뾰족한 물체 끝에서 발생하는 코로나 방전
- **Primary silhouette idea** — 첨단을 감싸고 피어오르는 광관(冠)
- **3D material** — 상. 고체 첨단 + 비물질 플라즈마의 대비
- **Light/refraction** — 상. 청보라 발광, 첨단부 집중
- **Motion/volume** — 흔들리며 피어오르는 방향성
- **Similarity risk** — 낮음. Lightning과 "전기" 공유하나 실루엣은 완전히 다름
- **R 근거** — ⚠️ **현상 자체를 아는 사람이 극소수.** 촛불 / 마법 효과로 읽힐 가능성이 큼
- **점수** — S 4 · M 5 · C 5 · **R 1** · D 1 → **20**

### 15. Wind — *Curved ribbon flow*

- **Core phenomenon** — 공기의 흐름. **매질 자체가 비가시**
- **Primary silhouette idea** — 꼬이며 흐르는 리본. 시작과 끝이 열려 있음
- **3D material** — ⚠️ 중. 보이지 않는 것에 물성을 부여해야 하는 근본적 난점
- **Light/refraction** — 중. 리본 표면 반사에 의존
- **Motion/volume** — 최상. 이 세트에서 움직임이 가장 직접적
- **Similarity risk** — Aurora(흐르는 시트), Tornado(회전)와 부분 중복
- **R 근거** — 곡선 흐름선은 바람의 관용적 표기. 다만 리본이 지나치게 조형적이면 장식으로 읽힘
- **점수** — S 4 · M 3 · C 4 · **R 4** · D 2 → **19**

### 16. Tornado — *Vortex spiral*

- **Core phenomenon** — 수직축 회전 기류
- **Primary silhouette idea** — 위가 넓고 아래가 좁은 나선 깔때기. 상하 비대칭 명확
- **3D material** — 상. 회전으로 밀도가 생긴 반투명 볼륨, 나선 결
- **Light/refraction** — 중상. 나선면을 따라 흐르는 굴절
- **Motion/volume** — 최상. 회전이 형태에 각인됨
- **Similarity risk** — ⚠️ 상단을 구름으로 마감하면 V1 실패 재현
- **R 근거** — 깔때기 나선은 토네이도의 전용 기호에 가까움
- **점수** — S 5 · M 4 · C 4 · **R 5** · D 3 → **21**

### 17. Fog — *Horizontal layered volume*

- **Core phenomenon** — 지표 부근의 미세 물방울 부유
- **Primary silhouette idea** — 수평으로 낮게 깔린 층. **윤곽선이 없는** 유일한 subject
- **3D material** — 중상. 볼류메트릭 밀도. 경계가 없어 아이콘화가 어려움
- **Light/refraction** — 중상. 빛이 통과하며 산란
- **Motion/volume** — 느린 이동
- **Similarity risk** — ⚠️ Mirage와 layered slab 원형 중복
- **R 근거** — 수평 띠는 안개의 관용 표기지만, **구름 / 스모그 / 수증기와 혼동** 여지가 큼
- **점수** — S 3 · M 4 · C 4 · **R 3** · D 2 → **18**

### 18. Sandstorm — *Granular plume*

- **Core phenomenon** — 강풍에 실린 모래·먼지 입자의 벽
- **Primary silhouette idea** — 앞으로 말려 오르는 입자 플룸
- **3D material** — ⚠️ 하. **불투명 입자**라 투명·굴절 재질 언어와 정면 충돌
- **Light/refraction** — 하. 빛을 통과시키지 않음
- **Motion/volume** — 상
- **Similarity risk** — 연기와 혼동. Fog/Tornado와도 부분 중복
- **R 근거** — 대부분 **연기 / 폭발**로 읽힘. 색(황갈)에 전적으로 의존
- **점수** — S 3 · M 3 · C 3 · **R 2** · D 2 → **15**

### 19. Cloud — *Orb volume*

- **Core phenomenon** — 응결한 수증기 덩어리
- **Primary silhouette idea** — 뭉게진 볼륨체
- **3D material** — 중상. 볼류메트릭 반투명
- **Light/refraction** — 중. 내부 산란
- **Motion/volume** — 느린 팽창
- **Similarity risk** — ⚠️ **최악. 이것이 곧 generic weather icon의 실루엣 그 자체**
- **R 근거** — 인식률은 만점. **그러나 그 인식률이 다른 11개를 잠식하는 원인이다**
- **점수** — S 2 · M 4 · C 3 · **R 5** · D 5 → **15**

### 20. Storm — *Cloud + turbulence*

- **Core phenomenon** — 뇌우 셀
- **Primary silhouette idea** — 어두운 구름 덩어리 + 번개/강수
- **3D material** — 중상
- **Light/refraction** — 중
- **Motion/volume** — 상
- **Similarity risk** — ⚠️ **V1 실패의 진앙.** Cloud·Lightning·Rain·Hail을 동시에 잠식
- **R 근거** — 읽히기는 하나 Cloud·Lightning과 구분이 안 됨
- **점수** — S 2 · M 4 · C 3 · **R 4** · D 5 → **14**

---

## 채점 종합표 (R 포함, 5축)

**Total = S + M + C + R + (6 − D)**

| # | Subject | 실루엣 원형 | S | M | C | **R** | D | **Total** | S≥4 & R≥4 |
|---|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 03 | Rainbow | Prism arc | 5 | 5 | 5 | **5** | 1 | **25** | ✅ |
| 10 | Snowflake | Faceted lattice | 5 | 5 | 5 | **5** | 1 | **25** | ✅ |
| 01 | Sunlight | Radial burst | 4 | 5 | 5 | **5** | 1 | **24** | ✅ |
| 05 | Aurora | Curtain wave | 5 | 5 | 5 | **4** | 1 | **24** | ✅ |
| 07 | Rain | Vertical liquid (cloud-free) | 4 | 5 | 4 | **5** | 1 | **23** | ✅ |
| 08 | Dew | Droplet cluster | 4 | 5 | 5 | **3** | 1 | **22** | ✗ (R) |
| 11 | Frost | Needle growth | 4 | 5 | 5 | **3** | 1 | **22** | ✗ (R) |
| 13 | Lightning | Branching shard | 5 | 4 | 4 | **5** | 3 | **21** | ✅ |
| 16 | Tornado | Vortex spiral | 5 | 4 | 4 | **5** | 3 | **21** | ✅ |
| 02 | Moonlight | Crescent | 3 | 4 | 4 | **5** | 2 | **20** | ✗ (S) |
| 04 | Sun Halo | Halo ring | 4 | 5 | 5 | **2** | 2 | **20** | ✗ (R) |
| 14 | St. Elmo's Fire | Point corona | 4 | 5 | 5 | **1** | 1 | **20** | ✗ (R) |
| 06 | Mirage | Layered slab | 4 | 5 | 4 | **1** | 1 | **19** | ✗ (R) |
| 12 | Hail | Ice sphere cluster | 3 | 5 | 5 | **3** | 3 | **19** | ✗ (S·R) |
| 15 | Wind | Ribbon flow | 4 | 3 | 4 | **4** | 2 | **19** | ✅ |
| 17 | Fog | Horizontal layered | 3 | 4 | 4 | **3** | 2 | **18** | ✗ (S·R) |
| 09 | Virga | Trailing wisp | 4 | 4 | 5 | **1** | 4 | **16** | ✗ (R) |
| 18 | Sandstorm | Granular plume | 3 | 3 | 3 | **2** | 2 | **15** | ✗ (S·R) |
| 19 | Cloud | Orb volume | 2 | 4 | 3 | **5** | 5 | **15** | ✗ (S) |
| 20 | Storm | Cloud + turbulence | 2 | 4 | 3 | **4** | 5 | **14** | ✗ (S) |

### R 축이 드러낸 것

**S ≥ 4 그리고 R ≥ 4를 동시에 만족하는 후보는 20개 중 8개뿐이다.**

> Sunlight · Rainbow · Aurora · Snowflake · Lightning · Tornado · Wind · Rain

나머지 12개는 둘 중 하나를 포기해야 한다. 즉 **12칸을 채우려면
반드시 4개는 "독창적이지만 안 읽히는" 쪽이나 "읽히지만 평범한" 쪽에서 가져와야 한다.**
이것이 A / B / C / D를 가르는 실제 분기점이다.

R이 낮아 탈락 압력을 받는 대표 후보는 **Mirage(R 1) · St. Elmo's Fire(R 1) ·
Sun Halo(R 2)**다. 셋 다 M·C는 높지만 아이콘 크기에서 주제가 전달되지 않는다.

---

## 조합안 A / B / C / D

### A. Silhouette-First

Sunlight · Aurora · St. Elmo's Fire · Lightning · Rainbow · Sun Halo · Mirage ·
Dew · Snowflake · Frost · Hail · Tornado

### B. Rain 복귀

A에서 **Sun Halo → Rain**(cloud-free vertical liquid form)

### C. B + 흐름 보강

B에서 추가로 **Mirage → Wind**

### D. Balanced & Recognizable ★ **Phase 2 working set (unconfirmed)**

Sunlight · Rain · Snowflake · Lightning · Fog · Wind ·
Rainbow · Aurora · Hail · Moonlight · Tornado · Frost

---

## A / B / C / D 비교

| 기준 | **A** | **B** | **C** | **D** |
|---|:-:|:-:|:-:|:-:|
| 실루엣 원형 수 (중복 없음이 12) | 12 | 12 | 12 | **12** |
| **S 평균** | **4.33** | **4.33** | **4.33** | 4.17 |
| S ≤ 3 인 subject 수 | 1 | 1 | 1 | ⚠️ 3 |
| **R 평균** | ⚠️ 3.50 | 3.75 | 4.00 | **4.33** |
| **R ≤ 2 인 subject 수** | ⚠️ **3** | 2 | 1 | **0** |
| S≥4 & R≥4 동시 통과 수 | 6 | 7 | **8** | **8** |
| **M 평균 (재질 잠재력)** | **4.83** | **4.83** | 4.67 | 4.50 |
| 물성 계열 분포 (발광·광학·액체·결정·흐름) | 4·3·1·3·1 | 4·2·2·3·1 | **4·1·2·3·2** | 4·1·1·3·3 |
| **빛/광학 계열 비중** | ⚠️ **7/12 (58%)** | 6/12 (50%) | **5/12 (42%)** | **5/12 (42%)** |
| **D 평균 (cloud 의존, 낮을수록 좋음)** | 1.58 | **1.50** | 1.58 | 1.75 |
| weather app icon 회귀 위험 | **최저** | 낮음 | 낮음 | ⚠️ **중** |
| **C 평균 (concept fit)** | **4.75** | 4.67 | 4.67 | 4.58 |

### 축별 판정

**Silhouette diversity** — 네 안 모두 12개 원형이 겹치지 않는다. 다만 A/B/C는 S≤3이
1개(Hail)뿐인 반면 **D는 3개(Fog·Hail·Moonlight)**다. 순수 형태 독창성은 A/B/C 우위.

**Semantic Recognizability** — **D가 압도적.** D는 **R≤2 subject가 하나도 없다.**
반면 A는 3개(Mirage 1 · St. Elmo's 1 · Sun Halo 2)로, 12개 중 4분의 1이
라벨 없이는 읽히지 않는다. 아이콘 세트로서는 기능 결함에 가깝다.

**3D material diversity** — **C가 가장 균등**(4·1·2·3·2). A는 결정·광학에 몰려 액체가
Dew 하나뿐이고, D는 흐름 계열이 3개로 늘어난 대신 액체가 Rain 하나뿐이다.
절대 재질 잠재력(M 평균)은 A/B가 최고(4.83) — Wind(M3)·Fog(M4)가 없기 때문.

**빛/광학 편중** — **A가 7/12(58%)로 명백히 편중.** 실루엣은 달라도 세트를 멀리서 보면
"빛나는 것들"로 뭉칠 위험이 있다. C와 D가 42%로 가장 균형적이다.

**weather app icon 회귀 위험** — **A가 최저, D가 가장 높다.** D의 위험원은 셋이다.
① Fog의 horizontal layered는 표준 안개 아이콘 문법(가로 3줄)과 가깝다.
② Moonlight의 crescent는 전형적 UI 기호다.
③ Rain·Hail은 "구름을 얹고 싶은" 관습적 유혹이 상시 존재한다.
다만 **D는 cloud + X 조합을 하나도 포함하지 않으므로 V1의 실패 구조는 재현되지 않는다.**
위험은 실루엣 선택이 아니라 **개별 프롬프트 작성 규율**로 관리 가능하다.

**Pocket Weather Lab concept fit** — A가 근소 우위(4.75 vs 4.58). A의 희귀 현상들
(St. Elmo's Fire · Mirage · Sun Halo)이 "표본 수집" 서사에 더 잘 맞기 때문.
단 이는 **개념적 적합성이지 아이콘으로서의 기능은 아니다.**

### 종합 소견 (⚠️ 확정 아님)

핵심 트레이드오프는 이것이다.

> **A는 "표본 컬렉션"으로서 뛰어나고, D는 "아이콘 세트"로서 뛰어나다.**

과제의 성공 조건 1은 "12개 아이콘이 **한눈에 서로 구분**될 것"이다.
이를 *서로 달라 보일 것*으로만 읽으면 A가 이기고,
*각각이 무엇인지 알아볼 수 있을 것*까지 포함해 읽으면 D가 이긴다.
아이콘의 기능이 식별인 이상 후자가 타당해 보인다 — **D를 기본안으로 제안한다.**

D를 택할 경우 **가장 약한 고리는 Fog**(S3 · R3 · M4)다.
그런데 후보 20개 중 `horizontal layered volume` 원형을 대체할 후보는
Mirage(R1)뿐이라 교체가 오히려 손해다.
따라서 **Fog는 유지하되 Phase 4에서 최우선 재검토 대상**으로 표시한다.

A의 장점을 일부 흡수하고 싶다면 **D에서 Hail → Dew** 교체를 검토할 수 있다
(S 3→4, M 5 유지, R 3 유지, D 3→1). 다만 액체가 2개가 되고 결정이 2개로 줄어든다.
**이 교체도 적용하지 않았다.**

---

## D안 — Phase 2 working set (unconfirmed)

> **제작용 문서는 `subjects/icon-set.md`다.**
> 이 절은 평가 결과로서의 기록이고, 실제 제작(템플릿 배정·생성 현황·주의사항)은
> `icon-set.md`에서 관리한다. 같은 내용을 두 곳에서 고치지 않는다.

> **상태: Phase 2 working set — unconfirmed. FINAL 아님.**
>
> 아래 12종은 Phase 2를 진행하기 위한 **작업용 세트**이며 최종 12개 확정이 아니다.
> 각 실루엣 원형 설명도 최종 geometry가 아니라
> Phase 2 visual prototype에서 검증하기 위한 **working hypothesis**다.
> Phase 2 결과에 따라 구성과 형태 모두 바뀔 수 있다.

| # | Subject | 실루엣 원형 (working hypothesis) | 물성 계열 | S | M | C | R | D |
|:-:|---|---|---|:-:|:-:|:-:|:-:|:-:|
| 1 | **Sunlight** | radial / spreading burst | 발광 | 4 | 5 | 5 | 5 | 1 |
| 2 | **Rain** | vertical liquid form, **cloud 없는 표현** | 액체 | 4 | 5 | 4 | 5 | 1 |
| 3 | **Snowflake** | faceted lattice | 결정 | 5 | 5 | 5 | 5 | 1 |
| 4 | **Lightning** | branching shard | 플라즈마 | 5 | 4 | 4 | 5 | 3 |
| 5 | **Fog** | horizontal layered volume | 볼류메트릭 | 3 | 4 | 4 | 3 | 2 |
| 6 | **Wind** | curved ribbon flow | 흐름 | 4 | 3 | 4 | 4 | 2 |
| 7 | **Rainbow** | prism arc | 광학 | 5 | 5 | 5 | 5 | 1 |
| 8 | **Aurora** | curtain / wave | 발광·볼류메트릭 | 5 | 5 | 5 | 4 | 1 |
| 9 | **Hail** | ice sphere cluster | 결정 | 3 | 5 | 5 | 3 | 3 |
| 10 | **Moonlight** | crescent luminous form | 발광 | 3 | 4 | 4 | 5 | 2 |
| 11 | **Tornado** | vortex spiral | 흐름 | 5 | 4 | 4 | 5 | 3 |
| 12 | **Frost** | needle / crystalline growth | 결정 | 4 | 5 | 5 | 3 | 1 |

**D안의 핵심:** 동일한 `cloud + X` 구조를 반복하지 않으면서도,
라벨 없이 어느 정도 날씨 현상을 인식할 수 있게 하는 것.

### Sunlight 형태에 대한 특기사항

> **convex / domed center + integrated spreading sunburst perimeter**가
> 현재 가장 유력한 가설이다.
>
> **그러나 prototype 확인 전까지 최종 형태로 확정하지 않는다.**
> Phase 2 결과가 다르게 나오면 가설을 폐기하고 다른 구성 문법을 세운다.
> Negative를 추가해 밀어붙이지 않는다. (→ `EXPERIMENT-LOG.md` §1)

### D안 운용 시 주의 (프롬프트 규율)

R이 높은 subject일수록 관습적 표현으로 되돌아가려는 압력이 크다.
아래는 **subject별 주의사항이며, 전역 Negative로 승격하지 않는다.**

- **Rain** — 상단에 구름을 얹지 않는다. 액주와 물방울만으로 성립시킨다.
- **Hail** — 구름에서 떨어지는 구도를 쓰지 않는다. 얼음 구체의 내부 층이 주역이다.
- **Lightning** — 구름 아래 번개 구도를 쓰지 않는다. 방전 채널 단독으로 성립시킨다.
- **Tornado** — 상단을 구름으로 마감하지 않는다. 나선 자체가 형태의 끝이다.
- **Fog** — 가로 3줄 기호로 축약되지 않게 한다. 볼륨과 밀도로 표현한다.
- **Moonlight** — 납작한 초승달 기호가 되지 않게 한다. 곡면 볼륨을 유지한다.

---

## Phase 2 prototype — 3개 고정 (⚠️ 이미지 미생성)

| 계열 | Subject | 선정 이유 |
|---|---|---|
| **발광** | **Sunlight** | V1에서 가장 크게 실패한 geometry 검증 |
| **액체** | **Rain** | **cloud 없이도 Rain으로 읽히는지** 검증 |
| **볼류메트릭 / 반투명 / 리본** | **Aurora** | volumetric / translucent / ribbon 표현 검증 |

이 3장으로 확인할 것은 "예쁜가"가 아니라 다음 두 가지다.

1. 세 개가 **같은 패밀리로 보이는가** (material language / lighting / camera / background)
2. 세 개가 **명확히 구분되면서 각각 무엇인지 읽히는가** (실루엣 + R)

Sunlight가 다시 virus 형태로 나오면 **가설을 폐기하고 다른 구성 문법을 세운다.**
Rain이 비로 읽히지 않으면 **cloud를 얹는 대신 액주 표현을 다시 설계한다.**
