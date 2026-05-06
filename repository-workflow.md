# Repository Workflow

## 원칙

T-Log main repository는 GitFlow 기반으로 운영한다.

- `main`: 배포 가능한 production 기준 브랜치
- `develop`: MVP 개발 통합 브랜치이자 GitHub 기본 브랜치
- `feat/*`: 기능 구현 브랜치
- `refactor/*`: 동작 보존 구조 개선 브랜치
- `hotfix/*`: production 긴급 수정 브랜치

## 브랜치 규칙

- `feat/*`, `refactor/*`는 항상 최신 `develop`에서 만든다.
- `hotfix/*`는 항상 최신 `main`에서 만든다.
- 일반 PR의 base는 `develop`으로 둔다.
- release 또는 hotfix를 제외하고 `main`으로 직접 PR을 만들지 않는다.
- 브랜치 이름은 `feat/api-domain-entities`처럼 `type/lowercase-kebab` 형식만 사용한다.
- `main`, `develop`, `master`에서 직접 구현하거나 커밋하지 않는다.
- 하나의 브랜치에는 하나의 작업 의도만 둔다.
- 작업 의도가 바뀌면 기존 브랜치를 계속 쓰지 않고 새 브랜치를 만든다.
- 다른 feature 브랜치 위에 새 feature 브랜치를 쌓지 않는다. 예외가 필요하면 stacked branch임을 명시하고 PR 순서를 먼저 정한다.

## 필수 사전 검증

구현, 커밋, 푸시, PR 전에 하네스에서 다음 검증을 실행한다.

```powershell
cd "C:\Users\imdls\workspace\Project Workspace"
.\scripts\validate-project-git-context.ps1 -ProjectId techlog-hub -FailOnIssue
```

검증이 확인하는 항목:

- `origin/main` 존재
- `origin/develop` 존재
- 원격 HEAD가 `develop`을 가리키는지 여부
- 현재 브랜치 이름과 보호 브랜치 여부
- 현재 브랜치가 기대 base branch를 포함하는지 여부
- 통합되지 않은 다른 작업 브랜치 위에 쌓였는지 여부
- Wiki 문서 원천 경로가 유효한지 여부

## 문서 원천

T-Log의 요구사항, 설계, 계획, 트러블슈팅, 운영 규칙은 GitHub Wiki가 단일 원천이다.

- main repo에는 실행 코드, 설정, 테스트, README 링크만 둔다.
- main repo의 `docs/`는 사용하지 않는다.
- Wiki의 [문서 정책](documentation-policy)이 하네스 공통 `docs/` 규칙을 이 프로젝트에서만 덮어쓴다.

## GitHub 보호 정책

`main`과 `develop`은 보호 브랜치로 둔다.

- direct push, force push, branch delete는 허용하지 않는다.
- merge 방식은 squash merge를 기본으로 한다.
- merge 후 head branch는 삭제한다.
- approval review와 code owner review 강제는 MVP 초기에 보류한다.
- 필수 status check는 CI가 준비된 뒤 추가한다.

## AI 보조 정책

AI PR 보조는 Gemini Code Assist를 기준으로 한다.

- Gemini Code Assist GitHub App을 repository에 설치해 사용한다.
- PR에서는 자동 Gemini 리뷰를 먼저 기다린다.
- 수동 호출이 필요하면 `/gemini review`와 `/gemini summary`를 한 댓글에 묶지 않는다.
- 수동 호출은 top-level PR comment 하나에 명령 하나만 남긴다.
- 기본 순서는 `/gemini review`를 먼저 요청하고, summary가 필요할 때만 별도 댓글로 `/gemini summary`를 요청한다.
- 저장소 루트의 `.gemini/config.yaml`과 `.gemini/styleguide.md`를 Gemini 동작 기준으로 둔다.
- Gemini 코멘트는 개발 보조 신호이며 merge 승인 조건이 아니다.
- PR 생성 또는 PR 브랜치 push 후에는 10~20분 대기한 뒤 Gemini Code Assist 리뷰 댓글을 확인한다.
- Gemini 응답 전에는 PR을 merge하지 않는다. PR이 merge 또는 close된 뒤에는 Gemini review/summary가 실패하거나 취소될 수 있다.
- 20분 안에 Gemini 응답이 없으면 PR 댓글, 리뷰, check run을 재조회하고 `Gemini 응답 없음`을 Log 또는 PR에 남긴 뒤 다음 판단을 한다.
- Gemini 리뷰가 요구사항, 프로젝트 컨벤션, 보안, 안정성, 사용자 경험 측면에서 합당하면 수용하고 수정한다.
- 수용한 리뷰는 수정, 검증, 문서 동기화, 커밋, push, review thread resolve까지 이어서 처리한다.
- 반려할 리뷰는 PR review thread에 대댓글로 반려 사유를 남긴다.
- 수정 push 후에는 PR review thread를 재조회하고, 수용한 리뷰 thread가 unresolved 상태로 남아 있지 않은지 확인한다.
- GitHub connector 권한 때문에 thread resolve 또는 대댓글 작성이 불가능하면 `gh` 또는 Git Credential Manager 토큰 기반 GitHub API 같은 인증된 비대화형 경로를 먼저 시도한다.
- 사용자가 명시적으로 요청하지 않는 한 GitHub Web UI를 직접 조작해 review thread를 닫지 않는다.
- 인증된 CLI/API 경로가 모두 실패했을 때만 최종 보고와 Log에 blocker로 남긴다.

## GitHub 메타데이터 정책

GitHub 메타데이터는 검색과 진행 상태 파악에 필요한 수준으로만 유지한다.

- PR에는 milestone, assignee, base/head만 명시한다.
- label은 `type`, `area`, `status` 범주만 기본으로 사용한다.
- priority, risk, size, release, domain label은 필요성이 생길 때만 추가한다.
- milestone으로 이미 표현되는 정보는 label로 중복하지 않는다.

## PR 제목 규칙

PR 제목은 커밋 제목과 동일하게 gitmoji를 포함한다.

```text
✨ feat(admin): 관리자 인증 API 추가
📝 docs(wiki): 작업 로그 보강
🔧 chore(repo): 허스키 검증 규칙 수정
```

- 형식은 `gitmoji + type(scope): 한국어 명사형 요약`을 기본으로 한다.
- scope는 의미가 분명하면 사용하고, 불필요하면 생략할 수 있다.
- `feat: 관리자 API 추가`처럼 gitmoji가 빠진 PR 제목은 사용하지 않는다.
- PR 생성 후 제목이 규칙과 다르면 리뷰 요청이나 완료 보고 전에 먼저 수정한다.

## 커밋 규칙

커밋은 작업 의도별로 나눈다.

```text
✨ feat(api): 공개 글 목록 API 추가

What changed:
- 공개 글 목록 조회 controller와 service 추가

Why:
- 메인 피드가 mock 없이 최신 글을 조회해야 함

Evidence:
- .\gradlew.bat :apps:api:test
```

- 제목은 `gitmoji + type(scope): 한국어 명사형 요약`으로 작성한다.
- 본문에는 `What changed:`, `Why:`, `Evidence:`를 포함한다.
- AI attribution, 공동 작성 footer, 의미 없는 `wip` 메시지는 사용하지 않는다.

## 완료 알림

큰 작업 단위가 끝나면 하네스 Discord notify 도구를 사용한다. Webhook으로 직접 raw POST하지 않는다.

```powershell
cd "C:\Users\imdls\workspace\Project Workspace\tools\discord-codex-remote-control"

$summary = "T-Log 작업 완료"
$details = @'
- Hub: 커밋 및 push 완료
- Wiki: 관련 문서 갱신 완료
- 검증: 실행한 명령과 결과 기록
'@

npm run notify -- $summary $details
```

PowerShell에서 줄바꿈이 필요하면 `\n` 문자열 대신 here-string을 사용한다.

## 중단 조건

아래 상태에서는 작업을 계속하지 않는다.

- 원격 `main` 또는 `develop`이 없음
- 원격 HEAD가 `develop`이 아님
- 현재 브랜치가 보호 브랜치임
- 현재 브랜치가 작업 의도와 다름
- staged 변경이 둘 이상의 의도를 포함함
- Wiki 문서 원천과 repo 문서 정책이 충돌함

## 작업 종료 조건

- 하네스 워크 플로우 기준, 한 작업의 종료는 PR 작성 완료이다.
- 일반 기능 작업의 종료 기준은 커밋 + 푸시 + PR 생성 + PR 자동화/Gemini 리뷰 1차 확인이 완료된 상태다.
- PR 생성 또는 push 직후에는 10~20분 대기한 뒤 CI와 Gemini 리뷰 댓글을 확인한다.
- CI가 성공해도 Gemini 1차 확인 전에는 merge하지 않는다.
- Gemini 리뷰에서 수용할 피드백이 있으면 반영 후 재검증, 커밋, push, review thread resolve까지 수행한다.
- 작업 완료 보고 전 PR review thread를 재조회해 unresolved 수용 리뷰가 0건인지 확인한다.
- PR 작성이 불가하면 blocker 처리 후 사용자에게 원인과 재시도 조건을 남긴다.

