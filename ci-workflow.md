# CI Workflow

## 목적

Techlog Hub의 PR 품질 게이트를 정의한다.
목표는 PR마다 repository policy, unit test, integration test, web build, 빠른 security scan을 병렬로 실행하고, 모든 job이 끝난 뒤 Discord로 결과를 알리는 것이다.

## 기본 방향

- 하네스 공통 기준은 `common/convention/ci-workflow-convention.md`를 따른다.
- Spring/Gradle 테스트 분리는 `stack/spring/convention/spring-gradle-ci-test-convention.md`를 따른다.
- main repository에는 문서를 두지 않고 Wiki가 프로젝트 문서 원천 역할을 한다.
- CI secret은 GitHub repository secret으로만 관리한다.
- 백엔드 배포 파이프라인은 [Backend CI/CD](backend-cicd-deployment)를 따른다.

## 실행 경계

| 위치 | 실행 시점 | 실행 항목 |
| --- | --- | --- |
| `pre-commit` | commit 전 | `npm run validate:repo` |
| `commit-msg` | commit message 작성 시 | `npm run validate:commit-message -- "$1"` |
| `pre-push` | push 전 | `npm run validate:repo`, `npm run test:unit` |
| PR CI `policy-check` | PR 생성/갱신 | repository policy 검증 |
| PR CI `unit-test` | PR 생성/갱신 | JUnit `integration` tag 제외 테스트 |
| PR CI `integration-test` | PR 생성/갱신 | JUnit `integration` tag 테스트 |
| PR CI `web-build` | PR 생성/갱신 | Next.js 관리자 프론트 typecheck와 production build |
| PR CI `security-scan` | PR 생성/갱신 | dependency review 중심 빠른 보안 검사 |
| PR CI `notify-discord` | 모든 PR job 완료 후 | Discord webhook 결과 알림 |
| Backend CD `backend-test` | `develop`, `main` push 또는 수동 실행 | API unit/integration test |
| Backend CD `build-image` | backend test 통과 후 | API bootJar, Docker image build, GHCR push |
| Backend CD `deploy` | image push 후 | GitHub Environment secret 기준 SSH/Compose 배포 |

## 테스트 태그

| Tag | 대상 |
| --- | --- |
| `unit` | Spring context 없이 실행되는 DTO, util, enum, error code, pure policy 테스트 |
| `integration` | `@SpringBootTest`, `@DataJpaTest`, `@WebMvcTest`, Flyway/H2/JPA/MockMvc가 필요한 테스트 |

현재 MVP에서는 Spring annotation이 붙은 테스트를 모두 `integration`으로 분류한다.
순수 Java 테스트만 `unit`으로 둔다.
`*Test.java`, `*Tests.java` 파일은 반드시 유효한 JUnit `@Tag(unit|integration)`를 선언해야 하며, repository policy 검증에서 이를 확인한다.

## Gradle Task

| Task | 책임 |
| --- | --- |
| `:apps:api:test` | 기본 빠른 테스트. `integration` tag 제외 |
| `:apps:api:unitTest` | `integration` tag 제외 전체 실행 |
| `:apps:api:integrationTest` | `integration` tag만 실행 |
| `:apps:api:check` | unit 기본 검증과 integration test를 모두 포함 |

## PR CI 병렬 구조

```text
pull_request
  -> policy-check
  -> unit-test
  -> integration-test
  -> web-build
  -> security-scan
       ↓
  notify-discord
```

각 job은 가능한 독립적으로 실행한다.
Unit과 integration job은 compile 비용이 중복될 수 있지만, GitHub Actions cache와 병렬 실행으로 PR 피드백 시간을 우선 줄인다.

## Cache 정책

- `gradle/actions/setup-gradle`로 Gradle User Home cache를 사용한다.
- Gradle command에는 `--build-cache`를 붙인다.
- `unitTest`, `integrationTest`에서 확인된 `--configuration-cache`를 함께 사용한다.
- Node script 검증 job은 `actions/setup-node`의 npm cache를 사용한다.
- `web-build`도 `actions/setup-node`의 npm cache를 공유하고 `npm ci` 후 `web:typecheck`, `web:build`만 실행한다.
- `.gradle`, `build`, `apps/api/build`는 Git에 커밋하지 않는다.
- `apps/web/.next`, `apps/web/out`, `*.tsbuildinfo`는 Git에 커밋하지 않는다.

## Security 정책

PR에서는 3분 내 완료를 목표로 빠른 gate를 우선한다.

- Dependency Review: 새 dependency 취약점이 `high` 이상이면 실패한다.
- Dependency graph가 비활성화된 repository에서는 Dependency Review를 warning으로 기록하고, dependency graph 활성화 후 blocking gate로 전환한다.
- NPM audit: root tooling dependency 취약점이 `high` 이상이면 실패한다.
- Secret scan: repository 내 secret pattern을 빠르게 검사한다.
- CodeQL full analysis: Java 분석 시간이 길어질 수 있으므로 MVP에서는 PR blocking job이 아니라 후속 scheduled/manual workflow 후보로 둔다.

## Discord 알림

필수 secret:

```text
DISCORD_WEBHOOK_URL
```

알림은 `notify-discord` job에서만 보낸다.
각 병렬 job 안에서 개별 알림을 보내지 않는다.
Webhook secret이 없으면 알림 step은 skip하고 CI 자체는 실패시키지 않는다.

## 운영 체크리스트

- PR에서 `policy-check`, `unit-test`, `integration-test`, `web-build`, `security-scan`이 병렬로 실행되는가?
- 모든 job 완료 후 `notify-discord`가 실행되는가?
- `pre-push`에서 unit test만 실행되고 integration test는 PR로 넘기는가?
- Gradle cache가 적용되어 있는가?
- webhook URL이 workflow 파일에 직접 기록되어 있지 않은가?

## Backend CD 요약

Backend CD는 PR 검증용 CI와 분리한다.

- workflow: `.github/workflows/backend-cd.yml`
- image: `ghcr.io/techlog-hub/tloghub/api`
- target:
  - `develop` push: `staging`
  - `main` push: `production`
  - `workflow_dispatch`: `staging` 또는 `production`
- deployment: 원격 서버의 `deploy/backend/docker-compose.yml`
- secret 계약: GitHub Environment `staging`, `production`에 저장

배포 job은 필수 배포 secret이 없으면 실패한다.
알림처럼 skip하지 않는다.
미배포 상태를 성공으로 오인하지 않기 위해서다.
