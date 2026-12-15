---
name: git-ff-sync
description: >-
  원격 소스 브랜치(기본값: origin/main)의 변경사항을 대상 브랜치(기본값: 현재 작업 브랜치)로 최신화(git fetch), 브랜치 전환(git switch), Fast-Forward 병합(git merge --ff-only), 원격 반영(git push) 및 원래 브랜치 복귀까지 안전하게 선형적으로 일괄 동기화합니다. "fast-forward 동기화해줘", "origin/main을 develop에 동기화해줘", "git-ff-sync 실행해줘", "브랜치 ff-sync 해줘" 요청 시 이 스킬을 활성화하십시오.
version: 1.0.0
author: parkjunhong77@gmail.com
tags: [git, fast-forward, sync, merge, branch, automation, shellscripts]
---

# git-ff-sync

## 1. 개요 (Summary)
`git-ff-sync`는 원격 소스 브랜치(기본값: `origin/main`)의 최신 변경사항을 대상 브랜치(기본값: 현재 작업 브랜치)로 **최신화(`git fetch`) &rarr; 전환(`git switch`) &rarr; Fast-Forward 병합(`git merge --ff-only`) &rarr; 원격 반영(`git push`) &rarr; 원래 브랜치 복귀**까지 일괄 처리하는 Git 자동화 CLI 도구입니다.

## 2. 사용 시점 (When to Use)
- PR 또는 MR이 메인 브랜치(`main`)에 머지된 후, 작업 브랜치(`develop` 또는 기능 브랜치)를 `origin/main`의 최신 커밋 위치로 선형 동기화(Fast-Forward)할 때
- 대상 브랜치에 불필요한 머지 커밋(Merge commit) 없이 선형 커밋 히스토리를 유지하고자 할 때
- 특정 브랜치 간 Fast-Forward 가능 여부를 사전에 안전하게 진단(`--dry-run`)하고자 할 때
- *비대상 (Out of Scope)*: 대상 브랜치에 고유 커밋이 존재하여 리베이스나 3-way 머지(충돌 해결)가 필요한 복합 머지 작업에는 사용하지 않습니다. (Fast-Forward 불가 시 안전 중단됨)

## 3. 사전 요구사항 (Prerequisites)
1. **유효한 Git 저장소 디렉토리**:
   - `git-ff-sync`는 유효한 Git 저장소 내부에서만 실행되어야 합니다. 비 Git 디렉토리 실행 시 즉시 중단됩니다.
2. **깨끗한 작업 디렉토리 (Clean Working Tree)**:
   - 커밋되지 않은 로컬 변경사항(Uncommitted changes)이 남아 있을 경우, 브랜치 이동 및 병합 중 데이터 유실을 방지하기 위해 실행이 사전에 차단됩니다. 필요 시 `git stash` 또는 커밋 후 실행하십시오.
3. **도구 경로**:
   - 로컬 설치: `~/bin/git-ff-sync` 또는 저장소 상대 경로 `git/git-ff-sync/git-ff-sync`

## 4. 실행 워크플로우 (Execution Steps)

### A. 파라미터 명세

| 옵션 | 필수 여부 | 기본값 | 설명 |
| :--- | :---: | :---: | :--- |
| `--remote <name>` | 선택 | `origin` | 원격 저장소 이름 |
| `--source <branch>` | 선택 | `main` | 병합할 원본 소스 브랜치 이름 |
| `--target <branch>` | 선택 | **현재 작업 브랜치** | 병합 대상 타겟 브랜치 이름 (미지정 시 현재 체크아웃 브랜치) |
| `--dry-run` | 선택 | `false` | 실제 변경 없이 Fast-Forward 가능 여부만 시뮬레이션 진단 |
| `--help` | 선택 | - | 사용법 및 옵션 도움말 출력 |

### B. 실행 절차 가이드

1. **사전 진단 (Dry-Run 검증 권장)**
   - 실제 병합 및 푸시 전에 `--dry-run`을 통해 Fast-Forward 가능 여부를 먼저 점검합니다:
   ```bash
   git-ff-sync --source main --target develop --dry-run
   ```

2. **동기화 실행**
   - 대상 브랜치가 현재 체크아웃 브랜치인 경우 (기본 실행):
   ```bash
   git-ff-sync
   ```
   - 특정 소스 및 대상 브랜치를 명시하여 실행:
   ```bash
   git-ff-sync --source main --target develop
   ```

3. **자동 4단계 파이프라인 수행 과정**:
   - `[1/4] git fetch <remote>`: 원격 저장소 최신 레퍼런스 수신
   - `[2/4] git switch <target>`: 대상 브랜치로 전환
   - `[3/4] git merge --ff-only <remote>/<source>`: Fast-Forward 병합 검증 및 전진
   - `[4/4] git push <remote> <target>`: 갱신된 대상 브랜치 원격 반영
   - **원래 브랜치 복귀**: 대상 브랜치 작업 완료 후 원래 머물던 브랜치로 자동 복귀 (Trap 핸들러 적용)

## 5. 검증 기준 (Verification)
1. **선형 전진 검증**:
   - `git log -1 <target>` 결과가 `<remote>/<source>`의 최신 커밋 해시와 정확히 일치하는지 확인합니다.
2. **원격 동기화 검증**:
   - `git status` 실행 시 `브랜치가 'origin/<target>'에 맞게 업데이트된 상태입니다. 커밋할 사항 없음, 작업 폴더 깨끗함` 메시지를 확인합니다.

## 6. 주의사항 및 트러블슈팅 (Gotchas)
- **Fast-Forward 실패 (Diverged Branch)**:
  - 대상 브랜치에 원격 소스 브랜치에 없는 독자 커밋이 존재하는 경우, `fatal: Not possible to fast-forward, aborting.` 에러와 함께 안전하게 중단됩니다.
  - 이 경우 `git merge` 또는 `git rebase`를 통해 수동으로 브랜치를 정렬한 후 다시 시도하십시오.
- **Trap 복귀 보장**:
  - 스크립트 실행 중 에러나 취소(`Ctrl+C`)가 발생하더라도 원래 체크아웃되어 있던 브랜치로 안전하게 복귀됩니다.
