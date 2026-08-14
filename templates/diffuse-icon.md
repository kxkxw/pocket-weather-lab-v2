# 템플릿: 확산형 3D 아이콘 (Diffuse Icon)

`templates/glass-icon.md`의 **대안 골격**이다. 둘 중 하나만 쓴다.

## 어느 쪽을 쓸 것인가

| subject 성격 | 사용 템플릿 |
|---|---|
| 외곽선이 **닫히는** 형태 (물방울·결정·구체·아치·링) | `templates/glass-icon.md` |
| 외곽선이 **열리거나 흩어지는** 형태 (퍼지는 빛·깃털·볼류메트릭·연무) | **이 파일** |

---

## 왜 이 파일이 필요한가

`glass-icon.md`의 핵심 재질 규칙인
`glowing rounded rims` · `visible glass thickness` · `glossy specular highlights`는
본질적으로 **닫힌 윤곽선을 전제**한다. 유리에 두께가 있으려면 안과 밖을 가르는 경계가 있어야 한다.

여기에 "번져 나간다 / 흩어진다 / 깃털처럼 사라진다"를 요구하면
**스타일 규칙과 형태 요구가 충돌**하고, 모델은 거의 항상 스타일 규칙을 이긴다.
Negative를 늘려도 해결되지 않는다. 규칙끼리 싸우는 상황이기 때문이다.

### 실제 관측 (Phase 2)

| subject | 지시한 것 | 나온 것 |
|---|---|---|
| Sunlight | `spreads outward and thins` | 닫힌 톱니 외곽선 (기어 형태) |
| Aurora | `bottom edge feathers into striations` | 아래가 매끄럽게 잘린 닫힌 판 |
| Rain | (닫힌 물방울) | ✅ 의도대로 — 충돌이 없었음 |

Rain만 성공한 이유는 **애초에 닫힌 외곽선이 자연스러운 소재**였기 때문이다.

---

## 이 템플릿의 원칙

**형태를 윤곽선이 아니라 밀도로 만든다.**

- rim / edge / outline을 형태 정의 수단으로 쓰지 않는다
- 대신 **밀도(density) · 불투명도 · 발광 강도의 그라데이션**으로 형태를 만든다
- 중심은 두껍고 불투명하며 밝고, 바깥으로 갈수록 얇고 투명하고 어두워진다
- 경계는 "끝나는" 것이 아니라 "옅어지다 배경에 섞인다"

---

## 프롬프트 골격

```
A premium high-quality 3D rendered illustration of a LUMINOUS VOLUMETRIC
{오브젝트} specimen icon, isolated on a pure black background (#000000) with
soft studio lighting. Volumetric translucent style: soft-edged luminous
material, density falloff, no hard outline.

═══════════════════════════════════════════
CORE CONCEPT — {오브젝트 대문자} AS A VOLUMETRIC SPECIMEN:
═══════════════════════════════════════════
A single floating 3D {오브젝트} specimen made of soft luminous volume —
{실루엣 요약} — its shape defined by where the material is dense and where it
thins away, not by any drawn edge.

═══════════════════════════════════════════
THE ICON (form) — {오브젝트 대문자}:
═══════════════════════════════════════════
- {형태를 밀도 분포로 서술: 어디가 가장 진하고, 어느 방향으로 옅어지는지}
- The material is DENSEST and brightest at {중심부}, and progressively thins,
  fades and loses opacity toward {바깥 방향}.
- The outer boundary is NOT an edge. The material simply becomes sparser until
  it blends into the black, with no rim, no outline, no cut-off.
- Real volumetric depth front-to-back: the form occludes itself, denser regions
  reading in front of thinner ones.
- Soft internal light scattering, gentle bloom where density is highest.
- Gently floating, slight 3D tilt

═══════════════════════════════════════════
COLOR:
═══════════════════════════════════════════
- {주조색}, most saturated and luminous in the dense core, desaturating toward
  transparency at the sparse outer regions

═══════════════════════════════════════════
STYLE & MATERIAL:
═══════════════════════════════════════════
- Volumetric luminous material: soft light scattering, density-based form,
  gentle bloom, no hard surface, no rim light
- Clean, premium, atmospheric

═══════════════════════════════════════════
LIGHTING & ATMOSPHERE:
═══════════════════════════════════════════
- Pure black background, soft studio key light from upper-left
- Self-illumination from within the dense core
- Generous black breathing space, NOT heavy neon

═══════════════════════════════════════════
COMPOSITION & ANGLE:
═══════════════════════════════════════════
- Square 1:1, {오브젝트} centered as the hero, slight 3D perspective tilt,
  breathing room

═══════════════════════════════════════════
CRITICAL CONDITIONS:
═══════════════════════════════════════════
1. The form must be defined by density falloff, never by an outline.
2. The outer boundary must fade continuously into the black background.
3. {subject 고유 형태 조건}
4. The object must be a true 3D volumetric form, not an extruded flat symbol.

═══════════════════════════════════════════
NEGATIVE / AVOID:
═══════════════════════════════════════════
- must read clearly as {오브젝트} ({핵심 식별 요소 나열})
- NO rim light, NO glowing outline, NO defined edge around the form
- NOT a solid glass object with visible thickness
- NOT a flat 2D symbol extruded into thickness
- NOT heavy neon, NOT washed-out, NO text, NO watermark, NO clutter

TECHNICAL: 1:1 aspect ratio, high resolution, premium volumetric render quality
```

---

## 작성 요령

- **`glass-icon.md`의 문구를 섞지 않는다.** `glowing rims`가 한 줄이라도 들어가면
  닫힌 외곽선이 되살아나 이 템플릿의 목적이 사라진다.
- 패밀리 일관성은 **배경 · 조명 방향 · 카메라 · 스케일**로 유지한다.
  재질 언어가 다른 것은 의도된 것이다.
- 이 템플릿을 쓸 후보: **Sunlight, Aurora, Fog, Tornado**
  (Wind는 판단 보류 — 리본은 외곽선이 닫히지만 매질 자체는 비가시다. 양쪽 다 시도해본다)
- subject별 템플릿 배정은 `subjects/icon-set.md`에서 관리한다.
