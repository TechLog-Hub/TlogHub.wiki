# Troubleshooting: CI PR Workflow Failures

## Meta

- Project: Techlog Hub
- First Recorded: 2026-05-03 13:17
- Last Updated: 2026-05-03 13:30
- Commit ID: `41cc7bb`, `4ada9bb`, `d9356b9`
- Environment: GitHub Actions PR CI
- Related Plan: [CI Workflow](ci-workflow)
- Related Docs: [2026-05-03 Log](log-2026-05-03), [Repository Workflow](repository-workflow)

## Problem

PR #8의 첫 CI 실행에서 `Unit Test`, `Integration Test`, `Security Scan` job이 실패했다.
테스트 job은 Linux runner에서 root Gradle wrapper를 실행하지 못했고, security job은 Dependency Review를 실행하지 못했다.
이후 Discord 알림 검증 과정에서 `DISCORD_WEBHOOK_URL` secret이 없어 `notify-discord`의 실제 전송 step이 skip되는 것도 확인했다.

## Root Cause Analysis

`gradlew` 파일이 Git index에서 실행 가능 파일로 기록되지 않아 Linux runner에서 `./gradlew` 실행이 `Permission denied`로 실패했다.

Dependency Review는 GitHub repository의 dependency graph 기능에 의존한다.
당시 repository security analysis 설정에서 dependency graph가 완전히 활성화된 상태가 아니어서 `Dependency review is not supported on this repository` 오류가 발생했다.

Discord 알림 workflow는 secret 값을 코드에 두지 않고 `DISCORD_WEBHOOK_URL` repository secret을 참조하도록 설계됐다.
초기 실행 시 해당 secret이 아직 등록되지 않아 알림 전송 step이 skip됐다.

## Resolution Process

1. PR CI 실패 job log를 확인했다.
2. `git update-index --chmod=+x gradlew`로 Gradle wrapper 실행 권한을 Git index에 반영했다.
3. Dependency Review는 dependency graph 설정 완료 전까지 warning으로 기록하도록 조정했다.
4. Blocking security gate는 `npm audit --audit-level=high`와 secret pattern scan으로 유지했다.
5. GitHub Actions repository secret `DISCORD_WEBHOOK_URL`을 등록했다.
6. PR CI를 재실행해 모든 병렬 job과 `notify-discord` job이 성공하는지 확인했다.

## Alternatives / Trade-offs

- Dependency Review를 즉시 blocking gate로 유지할 수 있었지만, repository security 설정 의존성 때문에 PR CI가 계속 실패한다.
- Dependency Review를 완전히 제거할 수 있었지만, dependency graph 활성화 후 다시 blocking gate로 올릴 수 있도록 warning step으로 남겼다.
- Discord webhook URL을 workflow에 직접 넣을 수 있었지만, secret 노출 위험이 있어 GitHub Actions secret으로만 관리했다.

## Result / Outcome

PR #8의 CI run `25269743880` attempt 2가 성공했다.
`policy-check`, `unit-test`, `integration-test`, `security-scan`, `notify-discord` job이 모두 성공했다.
`notify-discord` job의 `Send CI result` step도 성공해 CI 완료 알림 경로가 검증됐다.

## Insights

- Linux runner에서 Gradle wrapper를 실행하려면 `gradlew`의 Git executable bit를 확인해야 한다.
- Dependency Review는 workflow 코드만으로 완결되지 않고 repository dependency graph 설정이 필요하다.
- 보안 scan은 외부 설정 의존 gate와 코드 기반 gate를 분리해야 CI 안정성을 유지할 수 있다.
- Discord webhook은 workflow 파일이 아니라 GitHub Actions secret으로만 관리해야 한다.
- CI 장애가 발생하면 일일 Log와 별개로 재사용 가능한 troubleshooting 문서를 남겨야 한다.

## References / Appendix

- PR: [TechLog-Hub/TlogHub #8](https://github.com/TechLog-Hub/TlogHub/pull/8)
- CI run: [25269743880](https://github.com/TechLog-Hub/TlogHub/actions/runs/25269743880)
- Commit: `4ada9bb` Gradle wrapper 실행 권한 보정
- Commit: `d9356b9` 보안 검사 게이트 안정화
- Wiki: [CI Workflow](ci-workflow)
- Wiki: [2026-05-03 Log](log-2026-05-03)

