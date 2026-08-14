# Sunlight — Phase 2 baseline prototype
- 날짜: 2026-08-14
- 요청(한국어): Phase 2 baseline prototype으로 Sunlight 1개 생성.
  geometry(convex/domed center + integrated spreading sunburst perimeter) 검증 +
  강의 baseline workflow 검증. 최종 스타일 확정용 아님.
- 모델/비율: 요청 `nano_banana_pro` / 1:1 / resolution 2k / count 1
- 결과: OK (1차 시도) — 사용자 승인
- 비용: 2 크레딧 (프리플라이트 `credits_exact: 2`, 잔액 1004 → 1002로 확인)
- job id: `4ecefde7-47fa-4246-a609-0164fef5a849` (2048×2048)

## 최종 프롬프트

```
A premium high-quality 3D rendered illustration of a TRANSLUCENT GLASS SUNLIGHT
SPECIMEN icon, isolated on a pure black background (#000000) with soft studio
lighting. Translucent glass style: clear glass, glossy, glowing rims, soft
refraction, luminous interior.

═══════════════════════════════════════════
CORE CONCEPT — SUNLIGHT AS A 3D GLASS SPECIMEN:
═══════════════════════════════════════════
A single floating 3D sunlight specimen carved as ONE continuous sculptural body
of translucent glass — a convex domed luminous center whose material widens and
spreads outward into a soft radiating sunburst perimeter, the light appearing to
bloom outward through the glass itself — glossy, premium, luminous.

═══════════════════════════════════════════
THE ICON (form) — SUNLIGHT SPECIMEN:
═══════════════════════════════════════════
- ONE single continuous sculptural mass. The center and the outer radiance are
  the SAME piece of glass, flowing into each other with smooth filleted
  transitions — there is no seam, no joint, no socket where anything attaches.
- The center is a CONVEX DOMED lens — a gently swelling, pillow-like dome with
  real volumetric thickness, its brightest core glowing from deep inside.
- From that dome the glass SPREADS OUTWARD and thins as it goes: broad and soft
  where it leaves the dome, gently thinning toward the outer perimeter while
  remaining a clearly solid, continuous glass form, so the silhouette reads as
  light blooming outward rather than as separate parts.
- The outer silhouette forms one continuous scalloped sunburst perimeter: broad
  outward flares with softly rounded tips, separated by shallow concave valleys.
  Every flare grows directly from the same continuous body around the domed
  center. The perimeter reads as a single spreading form rather than a set of
  counted rays.
- Sculpted as a real dimensional object with genuine depth front-to-back, not a
  flat graphic given thickness.
- Translucent glass, visible glass thickness, glossy specular highlights,
  glowing rounded rims, warm inner glow, subtle internal refraction and caustics
- Gently floating, slight 3D tilt

═══════════════════════════════════════════
COLOR:
═══════════════════════════════════════════
- Translucent glass with a warm amber-to-pale-gold tint, brightest and whitest
  at the deep interior core, cooling to clear pale glass at the thin outer
  edges, white glossy highlights, light refraction

═══════════════════════════════════════════
STYLE & MATERIAL:
═══════════════════════════════════════════
- Clear glassmorphism: frosted-clear translucent glass, glossy specular
  highlights, glowing rims, light refraction, soft inner glow
- Clean, premium, smoothly rounded organic proportions

═══════════════════════════════════════════
LIGHTING & ATMOSPHERE:
═══════════════════════════════════════════
- Pure black background, soft studio key light from upper-left
- Gentle ambient glow around the glass, soft floor reflection, subtle sparkle
  particles
- Generous black breathing space, NOT heavy neon

═══════════════════════════════════════════
COMPOSITION & ANGLE:
═══════════════════════════════════════════
- Square 1:1, the sunlight specimen centered as the hero, slight 3D perspective
  tilt, breathing room

═══════════════════════════════════════════
CRITICAL CONDITIONS:
═══════════════════════════════════════════
1. The center and the outer sunburst perimeter must be ONE continuous piece of
   glass.
2. The center must be a convex dome with real volume, not a flat disc.
3. The outer perimeter must be one continuous scalloped sunburst — broad outward
   flares with softly rounded tips separated by shallow concave valleys —
   growing directly from the domed center, never attached as separate parts.
4. The perimeter must remain a clearly solid, continuous glass form as it thins
   outward; it must not dissolve into light or scatter into loose fragments.
5. The object must be a true 3D sculptural form, not an extruded flat symbol.

═══════════════════════════════════════════
NEGATIVE / AVOID:
═══════════════════════════════════════════
- must read clearly as sunlight (glowing domed core, radiance spreading outward
  and thinning at the edges)
- NOT a sphere with separate rays attached to its outside
- NOT cylindrical rods, pegs or spikes stuck onto a ball
- NOT a flat 2D sun symbol extruded into thickness
- NOT flat 2D — chunky dimensional glass with depth
- glass muddy or invisible — keep clean translucent glass with glowing rims
- NOT heavy neon, NOT washed-out, NO text, NO watermark, NO clutter

TECHNICAL: 1:1 aspect ratio, high resolution, sharp glossy highlights, premium
product render quality
```

## 시행착오 메모

### 성공한 것 — V1 실패가 재현되지 않음
V1의 `sphere + attached rays` 문법을 버리고, **연속체(continuous mass) 서술**로
바꾼 것이 유효했다. 바이러스·성게 형태, capsule peg, 분리된 막대 광선 모두 나오지 않았다.

핵심은 Negative가 아니라 **positive geometry 문장**이었다:
- `ONE single continuous sculptural mass … there is no seam, no joint, no socket`
- `The center is a CONVEX DOMED lens`
- `The outer silhouette forms one continuous scalloped sunburst perimeter`

V1은 Negative를 17줄까지 늘렸지만 실패했고, 여기서는 Negative 7줄
(그중 V1 유래 3줄)로 충분했다. → `EXPERIMENT-LOG.md` §1의 가설이 1차 검증됨.

### 프롬프트 지시와 결과가 어긋난 부분
- `softly rounded tips`를 지정했으나 실제로는 **날카로운 삼각 첨두**로 렌더됨.
- `shallow concave valleys`를 지정했으나 실제 골이 **더 깊게** 파임.
- 그 결과 실루엣이 "번져 나가는 빛"보다 **톱니 바퀴에 가깝게** 읽힌다.
- 태양으로 즉시 읽히지만(R 높음) 전형적 날씨 앱 태양 아이콘 문법에 근접했다.
  → RULE 1과의 거리가 가깝다. 확장 단계에서 재검토 대상.
- 템플릿의 `soft floor reflection`과 sparkle particles가 거의 나타나지 않음.
  Phase 3 패밀리 일관성 결정 시 유지 여부를 정할 것.

### 환경 이슈 — 모델명 불일치 (미해결)
`model: "nano_banana_pro"`로 요청했으나 job 응답과 완료 상태 모두
**`"model":"nano_banana_2"`**로 반환됐다. 서버 별칭인지 실제 하위 모델 라우팅인지
응답만으로는 판별 불가. **추정하지 않고 사실만 기록한다.** 재생성하지 않았다.

### resolution 기본값 차이
CLI `model get nano_banana_pro`는 기본값을 `2k`로 표시하지만,
MCP 경로의 실제 기본값은 `1k`다(프리플라이트 `adjustments`로 확인).
비용은 1k·2k 모두 2 크레딧으로 동일 → **아이콘 생성 시 `resolution: "2k"`를 명시할 것.**
