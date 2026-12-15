---
name: git-mrq
description: >-
  원격 저장소 플랫폼(GitHub, GitLab, 기타 Git 서버)을 자동으로 감지하여 최적의 CLI 도구(gh, glab, git push -o)로 Merge Request(MR) 또는 Pull Request(PR)를 생성하고 푸시합니다. 도구 자동 설치, 계정 인증 사전 점검, GitLab 도메인 기반 고정 환경변수(PAT_<DOMAIN>) 자동 인증, GitLab 소스 브랜치 보존('Delete source branch' 기본 체크 방지), 대화형 모드 및 dry-run 시뮬레이션을 지원합니다. "PR 생성해줘", "MR 생성해줘", "git-mrq 실행해줘", "develop에서 main으로 PR 올려줘" 요청 시 이 스킬을 활성화하십시오.
version: 1.0.0
author: parkjunhong77@gmail.com
tags: [git, pr, mr, pull-request, merge-request, github, gitlab, automation, shellscripts]
---

# git-mrq

## 1. 개요 (Summary)
`git-mrq`는 원격 저장소 플랫폼(**GitHub**, **GitLab**, **기타 Git 서버**)을 자동으로 감지하여 최적의 CLI 도구(`gh`, `glab`, `git push -o`)로 **Merge Request(MR)** 또는 **Pull Request(PR)**를 생성하고 푸시하는 크로스 플랫폼 Git 자동화 CLI 도구입니다.

## 2. 사용 시점 (When to Use)
- 기능 브랜치나 `develop` 브랜치의 개발 작업을 완료하고 상위 브랜치(`develop`, `main`)로 코드 리뷰 및 머지 요청(PR/MR)을 등록할 때
- GitHub 저장소에서 `gh pr create`를 간편하게 실행하고자 할 때
- 사내 GitLab(Self-hosted) 또는 `gitlab.com` 저장소에서 `glab mr create`를 실행하고, GitLab 특유의 소스 브랜치 자동 삭제('Delete source branch') 옵션을 방지하고자 할 때
- GitLab CLI가 없거나 인증이 번거로울 때 순수 Git Push Options(`git push -o merge_request.*`)로 즉시 MR을 생성하고자 할 때
- *비대상 (Out of Scope)*: 단순 로컬 브랜치 머지(`git merge`)에는 사용하지 않습니다.

## 3. 사전 요구사항 (Prerequisites)
1. **플랫폼별 공식 CLI 및 인증 환경**:
   - **GitHub**: `gh` CLI 도구 (미설치 시 패키지 관리자로 자동 설치 지원). `GH_TOKEN` 환경변수 또는 `gh auth login` 필요.
     *(참고: Fine-grained PAT 사용 시 'Pull requests: Read and write' 권한 필수, 또는 Classic PAT `ghp_...` 권장)*
   - **GitLab**: `glab` CLI 도구 (미설치 시 자동 설치 지원). 호스트별 도메인 기반 환경변수(`PAT_<DOMAIN>`, 예: `PAT_GITLAB_EXAMPLE_COM`) 지원.
2. **사전 인증 점검 (Pre-flight Auth Check)**:
   - 미인증 시 대화형 로그인 안내 또는 Git Push Options 방식으로의 즉시 Fallback을 제공합니다.
3. **도구 경로**:
   - 로컬 설치: `~/bin/git-mrq` 또는 저장소 상대 경로 `git/git-mrq/git-mrq`

## 4. 실행 워크플로우 (Execution Steps)

### A. 파라미터 명세

| 옵션 | 필수 여부 | 기본값 | 설명 |
| :--- | :---: | :---: | :--- |
| `--source <branch>` | 선택 | 현재 브랜치 | Merge/Pull Request를 요청할 원본 소스 브랜치 |
| `--target <branch>` | 선택 | `develop` | 병합 대상 타겟 브랜치 |
| `--title <text>` | 선택 | 최근 커밋 메시지 | Merge/Pull Request 제목 |
| `--desc, --description <text>` | 선택 | - | 본문 상세 설명 |
| `--remote <remote-name>` | 선택 | `origin` | 원격 저장소 이름 |
| `--remove-source-branch` | 선택 | `false` | 머지 완료 시 소스 브랜치 자동 삭제 (기본값은 소스 브랜치 보존) |
| `--draft` | 선택 | `false` | Draft (WIP) 상태의 MR/PR 생성 |
| `--squash` | 선택 | `false` | 머지 시 커밋들을 단일 커밋으로 스쿼시 병합 (GitLab) |
| `--assignee <username>` | 선택 | - | 담당자(Assignee) 사용자명 지정 |
| `--milestone <name>` | 선택 | - | 마일스톤 이름 지정 |
| `--label <name>` | 선택 | - | 라벨 지정 (콤마 구분 또는 여러 번 지정 가능) |
| `--dry-run` | 선택 | `false` | 실제 푸시 없이 전송될 실행 명령만 시뮬레이션 |
| `--help` | 선택 | - | 도움말 출력 |

### B. 실행 절차 가이드

1. **사전 진단 (Dry-Run 검증 권장)**
   ```bash
   git-mrq --source develop --target main --dry-run
   ```

2. **일반 실행 (Command-line)**
   - GitHub PR 생성:
   ```bash
   git-mrq --source develop --target main --title "'git-mrq' 기능 확장" --desc "상세 설명 본문"
   ```
   - GitLab MR 생성 (소스 브랜치 삭제 없이 안전 보존):
   ```bash
   git-mrq --source feature/auth --target develop --title "feat: 로그인 API 구현"
   ```

3. **단계별 대화형(Step-by-Step) 모드 실행**
   - 인자 없이 `git-mrq`만 실행하면 대화형 프롬프트가 실행되어 소스/타겟 브랜치, 제목, 삭제 여부, 사전 검증을 순차적으로 안내받습니다:
   ```bash
   git-mrq
   ```

## 5. 검증 기준 (Verification)
1. **MR/PR 생성 URL 확인**:
   - 스크립트 최종 출력에 반환된 GitHub PR 웹 링크(`https://github.com/.../pull/<id>`) 또는 GitLab MR 링크(`https://gitlab.../merge_requests/<iid>`)를 확인합니다.
2. **GitLab 소스 브랜치 삭제 옵션 해제 확인**:
   - `--remove-source-branch`를 주지 않은 경우, 콘솔에 `🔒 [옵션 보정] GitLab 저장소 기본 설정 해제 중 ('Delete source branch' -> 체크 해제)...` 및 `✅ [설정 완료]` 메시지가 출력되었는지 확인합니다.

## 6. 주의사항 및 트러블슈팅 (Gotchas)
- **GitLab 'Delete source branch' 기본 체크 이슈**:
  - GitLab 서버 저장소 설정("Enable 'Delete source branch' option by default")이 켜져 있더라도, `git-mrq`는 생성 직후 REST API(`remove_source_branch=false`)를 호출하여 해당 체크를 자동 해제합니다.
- **GitHub GraphQL 권한 오류 (`Resource not accessible by personal access token`)**:
  - Fine-grained PAT 사용 시 토큰 설정에서 `Pull requests: Read and write` 권한이 부여되어 있는지 확인하거나, Classic PAT(`ghp_...`)을 발급하여 `export GH_TOKEN="..."`으로 설정하십시오.
- **사내 GitLab 미인증 호스트**:
  - `PAT_<DOMAIN>` (예: `gitlab.example.com` &rarr; `PAT_GITLAB_EXAMPLE_COM`)을 `~/.bashrc` 또는 환경에 등록해 두면 무인(자동) 인증이 수행됩니다.
