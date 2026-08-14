# upstream baseline — 강의 원본 스냅샷

이 디렉토리는 **강의 저장소의 원본을 수정 없이 보존한 아카이브**다.

## 출처

| 항목 | 값 |
|---|---|
| 저장소 | `https://github.com/figmatutor-info/higgsfield-prompt-guide` |
| 브랜치 | `main` |
| 커밋 | `2fdd971962c64a2bafc8ebb57f38fe868e0bf83b` |
| 커밋 일시 | 2026-08-04T03:34:57Z ("Update README.md") |
| 복사 일시 | 2026-08-14 |
| 취득 방법 | `raw.githubusercontent.com`에서 파일별 직접 다운로드 (요약·재작성 없음) |

## 규칙

- **이 디렉토리의 파일은 절대 수정하지 않는다.** 읽기 전용 참조다.
- 프로젝트 루트의 `style/`, `templates/`, `prompts/`가 얼마나 원본에서 멀어졌는지는
  이 스냅샷과의 `diff`로 언제든 확인한다.

```bash
diff reference/upstream/style/higgsfield-style.md style/higgsfield-style.md
diff reference/upstream/templates/glass-icon.md   templates/glass-icon.md
```

- 전역 파일이 비대해지는 것(V1의 주요 실패 원인)을 막기 위한 장치다.
  diff가 길어지고 있다면 그 자체가 경고 신호다.

## 보존된 파일 (10개 — upstream에 실재하는 전부)

| 파일 | 이 프로젝트에서의 사용 |
|---|---|
| `CLAUDE.md` | 루트 `CLAUDE.md`의 기반. Pocket Weather Lab용으로 수정해 사용 |
| `README.md` | 참조만 |
| `.mcp.json` | **사용 안 함** — Higgsfield MCP가 claude.ai 커넥터로 이미 연결됨 (중복 연결 방지) |
| `.gitignore` | 참조만 (루트 `.gitignore`는 별도 작성) |
| `style/higgsfield-style.md` | **원본 그대로 복사해 사용** |
| `templates/glass-icon.md` | **원본 그대로 복사해 사용** |
| `prompts/README.md` | **원본 그대로 복사해 사용** |
| `style/characters.md` | **사용 안 함** — 캐릭터 9종 전용. 3D 아이콘 패밀리와 무관 |
| `templates/character-scene.md` | **사용 안 함** — 캐릭터 장면 전용 |
| `prompts/2026-08-01-penguin-classroom-7.md` | **사용 안 함** — 캐릭터 장면 로그 |

> 아카이브 완전성을 위해 사용하지 않는 파일도 함께 보존한다.
> 단 이 프로젝트의 작업 컨텍스트로는 로드하지 않는다.
