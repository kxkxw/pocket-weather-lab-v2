# Pocket Weather Lab V2

날씨 현상을 손바닥만 한 **atmospheric specimen**으로 재해석한 3D 아이콘 패밀리 제작 프로젝트.

기존 `pocket-weather-lab`(V1)의 연장이 아니라 **새로 시작한 실험 프로젝트**다.
V1은 참고용 아카이브로 두고 수정하지 않는다.

## 현재 상태

**Phase 2 완료 — prototype 3개(Sunlight · Rain · Aurora) 검증.**

| Phase | 내용 | 상태 |
|---|---|---|
| **1** | 프로젝트 구조 + subject 후보 설계·평가 | ✅ 완료 |
| **2** | 형태가 극단적으로 다른 prototype 3개 검증 | ✅ 완료 |
| **3** | 공통 style 확정 — 스케일·접지 규약 정의 | ⏸ 진행 예정 |
| **4** | 나머지 subject 확장 | — |

- **12개 subject는 아직 확정되지 않았다.** → `subjects/subject-candidates.md`
- **`style/higgsfield-style.md`와 `templates/glass-icon.md`는 강의 원본 그대로다.**
- **스타일 기준 아이콘은 `Rain`이다.** Sunlight가 아니다 — 태양은 모델 선입견이 가장 강해
  기준점으로 불리하다.

### Phase 2에서 배운 것

1. **Negative를 늘려도 형태는 안 고쳐진다.** positive geometry 서술을 먼저 의심해야 한다.
   Sunlight·Rain 두 번 연속 검증됐다.
2. **그 아래에 한 층이 더 있었다** — 전역 스타일의 `닫힌 외곽선` 규칙이
   "번지는/흩어지는" 형태 요구와 충돌한다. 대응으로 `templates/diffuse-icon.md`를 신설했다.
   → `EXPERIMENT-LOG.md` §4
3. **스케일·접지 규약이 없다.** 화면 점유율이 10%(Rain)~85%(Aurora)로 제각각이다. Phase 3 과제.

## 문서

| 파일 | 내용 |
|---|---|
| **`SHARE.md`** | **실험 공유용 글** — 무엇을 시도했고 무엇이 실패했는지 |
| **`PROMPT-GUIDE.md`** | **프롬프트 가이드** — 12개 아이콘의 의도와 핵심 지시문, 재사용 방법 |
| `CLAUDE.md` | 워크플로우 · 크레딧 규칙 · Phase 게이트 · 학습 루프 |
| `PROJECT-BRIEF.md` | 콘셉트 · 성공조건 3가지 · 설계 원칙 5가지 |
| `EXPERIMENT-LOG.md` | V1 교훈 + 멘토 피드백 (경로 버그 / 외곽선 충돌) |
| **`subjects/icon-set.md`** | **제작용** — 12개 subject · 템플릿 배정 · 생성 현황 |
| `subjects/subject-candidates.md` | 평가 기록 — 후보 20개 5축 채점 · A/B/C/D 비교 |
| `templates/glass-icon.md` | 닫힌 외곽선용 골격 (강의 원본) |
| `templates/diffuse-icon.md` | 확산형용 골격 (V2 신규) |
| `prompts/` | 확정된 프롬프트 로그 + 시행착오 기록 |
| `output/` | 생성된 프로토타입 이미지 (1차 실패본 포함) |
| `reference/upstream/` | 강의 원본 스냅샷 (읽기 전용, 수정 금지) |

## 베이스라인

강의 저장소 `figmatutor-info/higgsfield-prompt-guide`
(커밋 `2fdd971`)의 원본을 `reference/upstream/`에 무수정 보존했다.

전역 파일이 원본에서 얼마나 멀어졌는지는 diff로 점검한다:

```bash
diff reference/upstream/style/higgsfield-style.md style/higgsfield-style.md
diff reference/upstream/templates/glass-icon.md   templates/glass-icon.md
```

diff가 길어지고 있다면 그 자체가 경고 신호다.
V1의 주요 실패 원인이 **1회성 오류를 전역 프롬프트에 계속 누적한 것**이었다.

## 생성 규칙

- 모델 **`nano_banana_pro`** (Nano Banana Pro) / 비율 **1:1**
- Higgsfield MCP 경유. `.mcp.json`은 두지 않는다 (커넥터로 이미 연결됨)
- **유료 생성은 자동 실행하지 않는다.** prompt · model · aspect ratio · 장수 · credit cost를
  먼저 제시하고 명시적 승인을 받은 뒤에만 생성한다.
  regenerate / variation / upscale / 추가 이미지 / video 모두 동일.
