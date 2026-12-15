# git-mrq 상세 레퍼런스 매뉴얼

원격 저장소 플랫폼(**GitHub**, **GitLab**, **기타 Git 서버**)을 자동으로 감지하여 최적의 CLI 도구(`gh`, `glab`, `git push -o`)로 **Merge Request(MR)** 또는 **Pull Request(PR)**를 생성하고 푸시하는 크로스 플랫폼 Git 자동화 CLI 도구입니다.

## 주요 특징
1. **원격 저장소 플랫폼 자동 감지 및 최적 CLI 분기**
   - **GitHub 저장소 (`*github.com*`)**: `github cli (gh)`를 사용하여 Pull Request 자동 생성
   - **GitLab 저장소 (`*gitlab*`)**: `gitlab cli (glab)`를 사용하여 Merge Request 자동 생성
   - **기타 Git 서버**: 순수 Git CLI의 Push Options (`git push -o merge_request.*`) 방식 사용
2. **누락된 공식 CLI 도구 자동 설치 및 인증(Token) 사전 점검**
   - 시스템에 `gh` 또는 `glab` 도구가 설치되어 있지 않은 경우, OS 패키지 관리자를 감지하여 자동 설치를 수행합니다.
   - 사전 계정 인증 검사 및 사내 GitLab(Self-hosted) 대응 (`PAT_<DOMAIN>` 자동 인증 지원).
3. **GitLab 소스 브랜치 보존 및 기본 삭제 체크 방지**
   - GitLab 프로젝트 설정상 'Delete source branch'가 기본 활성화되어 있는 저장소라도, 사용자가 `--remove-source-branch` 옵션을 명시하지 않은 경우에는 MR 생성 직후 GitLab REST API를 통해 해당 체크를 자동으로 해제하여 소스 브랜치를 안전하게 보존합니다.
4. **단계별 대화형 (Step-by-Step) 입력 가이드**
   - 인자 없이 `git-mrq`만 실행할 경우 대화형 프롬프트로 진입하여 소스/타겟 브랜치, MR/PR 제목, 소스 브랜치 삭제 여부, 사전 검증 여부를 단계별로 안내받아 수행할 수 있습니다.
5. **시뮬레이션 모드 (`--dry-run`) 및 연속 실행 지원**
   - 실제 원격 푸시 및 생성을 수행하기 전에 플랫폼별 실행 계획을 미리 확인할 수 있습니다.

## 사용 예시
```bash
# 1) 대화형(Step-by-Step) 모드로 실행 (인자 없이 실행)
git-mrq

# 2) GitHub 저장소에서 PR 생성 (gh cli 자동 연동)
git-mrq --source feature/user-auth --target main --title "feat: 사용자 인증 모듈 추가"

# 3) GitLab 저장소에서 MR 생성 (glab cli 자동 연동)
git-mrq --source feature/payment --target develop --remove-source-branch --squash

# 4) Draft 상태의 PR/MR 생성 및 담당자/라벨 지정
git-mrq --target develop --draft --assignee parkjunhong --label "backend,auth"

# 5) 사전 시뮬레이션 진단 (--dry-run)
git-mrq --target main --dry-run
```
