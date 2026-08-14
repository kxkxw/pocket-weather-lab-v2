# PROJECT BRIEF — Pocket Weather Lab V2

## 콘셉트

## Pocket Weather Lab — 손바닥 속 날씨 연구소

각각의 날씨 현상을 손바닥만 한 작은 **atmospheric specimen**처럼
수집하고 보존한 3D 오브젝트 시리즈.

일기예보 앱 아이콘을 3D로 렌더링한 것이 **아니다.**
날씨 현상을 다음과 같은 것으로 재해석한다.

- 투명 캡슐
- 반투명 레진 오브젝트
- 유리 표본
- 작은 대기 실험체
- 빛을 담은 조형물

목표는 **현상의 물성과 움직임 자체를 3D화**하는 것이다.

| 현상 | 재해석 방향 |
|---|---|
| 햇빛 | 빛이 퍼지는 luminous specimen |
| 비 | 액체와 물방울을 담은 specimen |
| 눈 | 결정 구조를 가진 icy specimen |
| 번개 | 내부에서 빛나는 전기 에너지 |
| 안개 | 볼류메트릭 레이어 |
| 바람 | 흐르는 공기 리본 |
| 무지개 | 굴절된 컬러 레이어 |
| 오로라 | 반투명 빛의 커튼 |

---

## 과제의 3가지 성공 조건

개별 아이콘의 주제가 특이한 것보다 아래 셋이 더 중요하다.

1. **12개 아이콘이 한눈에 서로 구분될 것**
2. **3D 재질·투명도·빛·굴절·볼륨을 적극적으로 보여줄 수 있을 것**
3. **동일한 마스터 프롬프트 및 스타일 시스템으로 하나의 패밀리처럼 확장하기 쉬울 것**

---

## 설계 원칙

### 원칙 1 — 날씨 앱 아이콘을 만들지 않는다

`cloud + rain`, `cloud + snow`, `cloud + lightning` 문법을 **기본값으로 사용하지 않는다.**
날씨 현상 자체를 하나의 작은 3D 표본으로 재해석한다.

### 원칙 2 — 각 현상을 physical / atmospheric specimen으로 재해석한다

subject는 "날씨를 가리키는 기호"가 아니라 **채집·보존된 물리적 표본**이어야 한다.
따라서 각 subject는 다음을 답할 수 있어야 한다.

- 이 현상의 **물성**은 무엇인가 (액체 / 결정 / 플라즈마 / 볼류메트릭 / 광학)
- 빛이 이 물체를 **통과·굴절·반사**하면 무슨 일이 일어나는가
- 이 현상의 **움직임**을 정지된 조형으로 어떻게 고정하는가

### 원칙 3 — 실루엣 다양성이 최우선이다

패밀리 일관성과 동일 실루엣은 **다른 문제**다.

패밀리 일관성은 아래로 만든다:
material language / rendering quality / lighting direction / camera language /
scale / softness / surface treatment / visual density / background / overall art direction

**각 subject의 주요 실루엣은 가능한 한 서로 달라야 한다.**
실루엣이 겹치거나 동일한 cloud 구조를 반복하게 되면 다른 기상·대기 현상으로 교체한다.

### 원칙 4 — Capsule은 개념이지 고정된 틀이 아니다

`capsule / specimen / glass object`는 **디자인 콘셉트이자 재질 언어**다.
모든 아이콘을 동일한 캡슐 외곽 안에 억지로 넣지 않는다.

각 현상에 더 적절하다면 다음 조형을 자유롭게 쓴다:
orb / droplet / ribbon / crystal / layered slab / vortex / prism / dome / halo / wave

### 원칙 5 — 전역 규칙과 subject-specific 규칙을 분리한다

한 번의 실패를 해결하려고 전역 프롬프트를 계속 복잡하게 만드는 것이
V1의 가장 큰 실패 원인 중 하나였다 (`EXPERIMENT-LOG.md` 참조).

- 특정 subject의 형태 문제 → **그 subject 정의에만** 기록
- 전역 승격 조건 → **2개 이상의 subject에서 재현된 경우에만**

---

## 현재 상태 — 12개 subject는 아직 확정되지 않았다

**최종 12개는 확정되지 않았다.**

- 초기 후보 12개(Sunlight / Rain / Snow / Lightning / Fog / Wind / Rainbow /
  Aurora / Cloud / Hail / Moonlight / Storm)는 **참고용일 뿐**이며,
  그대로 사용해야 하는 것이 아니다.
- 후보 20개를 탐색하고 4축으로 평가한 결과는 `subjects/subject-candidates.md`에 있다.
  그 문서의 12개 조합 역시 **제안 상태이며 확정이 아니다.**
- 확정은 사용자의 명시적 승인으로만 이루어진다.
- Phase 2의 prototype 3개 검증 결과에 따라 조합은 바뀔 수 있다.

---

## 진행 방식

12장을 한 번에 생성하지 않는다.

| Phase | 내용 | 이미지 생성 |
|---|---|---|
| **1** | 프로젝트 구조 + subject 후보 설계·평가 | **금지** |
| **2** | 형태가 극단적으로 다른 prototype 3개 (발광 / 액체 / 볼류메트릭) 검증 | 승인 후 |
| **3** | 3개 승인 시 공통 style 확정. 필요한 경우에만 `style/higgsfield-style.md` 수정 | 승인 후 |
| **4** | 나머지 subject 확장 | 승인 후 |

Phase 2의 목적은 "예쁜 아이콘 3장"이 아니라
**이 3개가 같은 패밀리로 보이면서도 명확히 구분되는가**를 눈으로 확인하는 것이다.
