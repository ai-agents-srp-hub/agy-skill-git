# agy-skill-git

> **Google Antigravity Skill 묶음** — `ai-agents-srp-hub` 독립 저장소

## 개요

Git Fast-Forward 동기화(git-ff-sync), PR/MR 생성(git-mrq), 안전한 Pull(git-pull) CLI 기반 Git 운영 스킬 세트입니다.

## 포함 스킬

- `.agents/skills/git-ff-sync/SKILL.md`
- `.agents/skills/git-mrq/SKILL.md`
- `.agents/skills/git-pull/SKILL.md`

## 설치 및 연결

```bash
agy plugin install https://github.com/ai-agents-srp-hub/agy-skill-git
```

- 저장소 주소: `https://github.com/ai-agents-srp-hub/agy-skill-git`

## 검증

PR 및 `main` 브랜치 푸시 시 `.github/workflows/validate-srp.yml` 워크플로우가 매니페스트 JSON 문법 및 스킬 디렉토리/프론트매터 이름 정합성을 자동 검증합니다.

## 라이선스

Apache License 2.0 ([LICENSE](./LICENSE))
