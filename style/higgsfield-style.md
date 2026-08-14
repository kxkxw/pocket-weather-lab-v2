# 힉스필드 이미지 스타일 규칙

이 파일은 힉스필드로 이미지를 생성할 때 항상 참조하는 스타일 규칙이다.
한국어 요청을 받으면 아래 규칙을 적용해 영문 프롬프트로 변환한 뒤 생성한다.

---

## 기본 워크플로우

- 전체 워크플로우·프롬프트 구조 규칙은 루트 `CLAUDE.md`를 따른다.
- 이 파일은 **글래스/제품컷/썸네일 계열의 스타일 규칙**만 담당한다.
- 캐릭터 장면은 `style/characters.md` + `templates/character-scene.md` 사용 (다른 스타일 체계).
- 아이콘류 상세 골격은 `templates/glass-icon.md` 참조.

---

## 항상 적용되는 스타일 (Base Style)

모든 이미지에 아래 스타일을 기본으로 적용한다. 요청에 별도 스타일 지정이 있으면 그것을 우선한다.

```
Premium 3D product-visualization graphic, dark mode, Apple-keynote render style.
Materials: frosted + high-gloss translucent glass hybrid (glassmorphism), soft
inner glow, thin luminous self-illuminating edges, gentle light refraction, subtle
3D bevel and depth.
Lighting: soft top-left key light, deep ambient occlusion, subtle rim lighting,
gentle bloom and lens glow. Everything reads premium and luminous against darkness.
Background: deep charcoal to near-black studio backdrop, subtle radial gradient,
faint ambient vignette.
Palette: deep charcoal / near-black background, pale sky blue and cool white glass
tones, one subtle accent glow (soft cyan or violet), crisp white text (SF-Pro style).
Composition: centered subject, generous negative space, eye-level camera, balanced.
Quality: ultra-clean, high resolution, octane / redshift render quality, cinematic
dark-mode aesthetic, modern SaaS branding.
```

---

## 요청 유형별 변환 규칙

| 한국어 요청 키워드 | 적용 |
|---|---|
| "제품컷" / "히어로컷" | Base Style + 제품을 중앙 배치, hero shot, shallow depth of field |
| "썸네일" | Base Style + 비율 16:9, 우측 또는 하단에 텍스트용 여백 확보 |
| "아이콘" / "칩" | Base Style + 단일 오브젝트, frosted glass chip, 정사각형 1:1 |
| "컨테이너" / "워크스페이스" | Base Style + rounded-rectangle frosted glass frame, 상단 header bar + 라벨 |
| "배너" / "커버" | Base Style + 비율 16:9, 좌측 텍스트 / 우측 비주얼 구도 |

- 위에 없는 요청은 Base Style만 적용하고, 구도는 요청 내용에 맞춰 자연스럽게 잡는다.

---

## 자주 쓰는 모듈 (필요 시 프롬프트에 추가)

요청에 아래 요소가 등장하면 해당 문장을 프롬프트에 덧붙인다.

- **떠다니는 오브젝트**: `several small floating frosted-glass work chips levitating at slightly different depths in a balanced, tidy orbit, softly self-illuminating and readable.`
- **UI/앱 아이콘류**: `readable glass icons — email envelope, document, bar/line chart, calendar — rendered as frosted translucent glass.`
- **로봇/마스코트 대체 오브젝트**: `cute friendly rounded minimal glass character, non-threatening, premium frosted translucent glass with soft inner glow.`
  - ※ 실제 등록 캐릭터(비비 등) 사용 시에는 이 문장 대신 `characters.md`의 Element를 바인딩한다.

---

## 프롬프트 구성 순서 (중요)

주인공(subject)을 **먼저**, 배경/컨테이너를 **나중에** 서술한다.
빈 컨테이너를 앞에 두면 모델이 "비어 있음"에 가중치를 크게 줘서 주인공이 빠질 수 있다.

권장 순서:
1. 주인공 (캐릭터 / 제품 / 핵심 오브젝트)
2. 주변 오브젝트 (떠다니는 칩, 아이콘 등)
3. 컨테이너 / 프레임 (있을 경우)
4. 조명 · 머티리얼 · 팔레트 (Base Style)
5. 구도 · 렌더 품질

---

## 예시

**요청(한국어):** "비비가 이메일 확인하는 썸네일 만들어줘"

**변환(영문, 생성 전 미리 보여줄 한 줄):**
> Bibi character [Element bind] checking a floating frosted-glass email envelope,
> surrounded by softly glowing glass work chips, on deep charcoal dark-mode backdrop,
> glassmorphism, octane render, 16:9.

**적용:** 모델 Nano Banana Pro · 비율 16:9(썸네일) · 비비 Element 바인딩 · Base Style + 떠다니는 오브젝트 모듈