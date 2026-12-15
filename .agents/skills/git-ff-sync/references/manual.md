# git-ff-sync 상세 레퍼런스 매뉴얼

원격 소스 브랜치(기본값: `origin/main`)의 변경사항을 대상 브랜치(기본값: **현재 작업 브랜치**)로 **최신화(`git fetch`) &rarr; 전환(`git switch`) &rarr; Fast-Forward 병합(`git merge --ff-only`) &rarr; 원격 반영(`git push`) &rarr; 원래 브랜치 복귀**까지 안전하고 선형적으로 일괄 수행하는 Git 동기화 CLI 도구입니다.

## 주요 특징
1. **안전한 4단계 선형 동기화 파이프라인 (Fast-Forward Only)**
   - 원격 저장소 최신 참조 수신 (`git fetch <remote>`)
   - 대상 브랜치로 전환 (`git switch <target>`)
   - 원격 소스 브랜치 Fast-Forward 병합 (`git merge --ff-only <remote>/<source>`)
   - 갱신된 대상 브랜치 원격 반영 (`git push <remote> <target>`)
2. **원래 작업 브랜치 자동 복귀 (Trap Handler)**
   - 타겟 브랜치(`--target`)를 현재 브랜치와 다르게 지정하여 작업한 경우, 동기화 완료 후(또는 실패 시에도) 원래 머물던 브랜치로 자동 복귀합니다.
3. **사전 무결성 점검 (Pre-flight Validation)**
   - Git 저장소 유효성 점검: Git 디렉토리가 아닌 곳에서 실행 시 즉시 중단합니다.
   - 로컬 미커밋 변경사항 보호: 작업 디렉토리에 커밋되지 않은 수정사항이 남아 있으면 실행을 차단합니다.
4. **시뮬레이션 모드 (`--dry-run`) 지원**
   - 실제 병합이나 원격 푸시를 실행하지 않고, 대상 브랜치가 소스 브랜치로 Fast-Forward 전진이 가능한 상태인지 사전 진단할 수 있습니다.

## 사용 예시
```bash
# 1) 기본 설정으로 실행 ('origin/main' -> 현재 작업 중인 브랜치로 동기화 및 원격 push)
git-ff-sync

# 2) 시뮬레이션 모드로 Fast-Forward 가능 여부만 사전 점검
git-ff-sync --dry-run

# 3) 특정 대상 브랜치를 명시하여 동기화 후 원래 브랜치로 복귀
git-ff-sync --target develop

# 4) 커스텀 브랜치 간 Fast-Forward 동기화 ('origin/release' -> 'stage')
git-ff-sync --source release --target stage

# 5) 커스텀 원격 저장소 지정 ('upstream/main' -> 현재 브랜치)
git-ff-sync --remote upstream --source main
```
