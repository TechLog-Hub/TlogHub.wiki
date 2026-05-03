# Troubleshooting: RSS Batch Worker PR #13 review fixes

## Meta

- Project: Techlog Hub
- First Recorded: 2026-05-04 02:08
- Last Updated: 2026-05-04 02:08
- Commit ID: `043d73e`, `e88c6f0`
- Environment: local, GitHub Actions PR CI
- Related Plan: [RSS Batch Worker 계획](plan-rss-batch-worker)
- Related Docs: [Batch Worker 기술 스펙](tech-batch-worker), [2026-05-04 Log](log-2026-05-04)

## Problem

PR #13의 RSS Batch Worker 구현 리뷰와 검증 과정에서 다음 위험이 확인됐다.

- 관리자 수동 수집 API가 `JobLauncher.run()` 완료까지 HTTP request thread를 점유할 수 있었다.
- `collectFeedsStep` tasklet transaction과 source 단위 `REQUIRES_NEW` DB transaction이 겹쳐 대형 transaction처럼 보일 수 있었다.
- feed entry 저장 루프에서 canonical fingerprint와 origin URL을 entry마다 조회해 source entry 수가 늘어날수록 쿼리가 선형 증가했다.
- 신규 비트랜잭션 통합 테스트가 H2 공유 test context에 데이터를 남겨 기존 public API integration test 결과를 오염시켰다.
- async launcher를 `jobLauncher` bean 이름으로 직접 등록하면 Spring Boot Batch auto configuration의 기본 `jobLauncher`와 충돌했다.
- `ResourcelessTransactionManager`를 전역 bean으로 등록하면 JPA transaction manager auto configuration과 충돌할 가능성이 있었다.

## Root Cause Analysis

Spring Batch의 기본 `TaskExecutorJobLauncher`는 설정에 따라 동기 실행처럼 동작할 수 있다. 관리자 API에서 이 launcher를 그대로 호출하면 feed HTTP fetch와 DB 저장이 끝날 때까지 요청 응답이 지연된다.

Tasklet step은 기본적으로 step transaction 안에서 실행된다. 이 안에서 source별 DB 변경을 별도 transaction으로 처리하면 transaction 경계가 코드 의도보다 불명확해진다. RSS 수집은 외부 HTTP 호출이 포함되므로 전체 step을 DB transaction으로 묶으면 connection 점유와 장애 전파 위험이 커진다.

중복 판별은 canonical fingerprint와 source origin URL 기준으로 수행한다. 이를 entry마다 개별 repository 조회로 처리하면 feed entry 50개 기준으로도 불필요한 반복 조회가 발생한다.

통합 테스트는 H2와 Spring context를 공유한다. 클래스 단위 `@Transactional`이 없는 테스트가 저장한 데이터는 다음 테스트에도 남을 수 있으므로 직접 cleanup이 필요하다.

Spring Boot Batch auto configuration은 `jobRepository`가 있으면 기본 `jobLauncher`를 구성한다. 같은 이름의 bean을 애플리케이션에서 다시 등록하면 bean overriding 금지 정책에서 부팅이 실패한다.

## Resolution Process

1. 관리자 수동 실행 경계에 별도 `asyncBatchJobLauncher` bean을 추가했다.
2. `BatchJobLauncherService`는 `@Qualifier("asyncBatchJobLauncher")`로 비동기 launcher를 명시 주입하도록 수정했다.
3. `collectFeedsStep`은 전역 transaction manager bean을 바꾸지 않고 step builder에서 inline `new ResourcelessTransactionManager()`를 사용하도록 수정했다.
4. source별 DB 변경은 별도 transaction service에서 유지하고, 외부 feed HTTP 호출은 DB transaction 밖에서 수행하도록 경계를 유지했다.
5. feed entry 저장 전 canonical fingerprint와 origin URL을 한 번에 bulk 조회하도록 repository 메서드를 보강했다.
6. async job 반환에 맞춰 관리자 API와 launcher 테스트는 `JobExplorer`로 execution 종료를 기다린 뒤 검증하도록 변경했다.
7. 비트랜잭션 integration test는 `BeforeEach`와 `AfterEach`에서 관련 table cleanup을 모두 수행하도록 보정했다.
8. PR review thread에는 수용한 항목별로 대댓글을 작성하고 resolve 처리했다.
9. MVP 단일 API 앱 운영에서는 `SKIP LOCKED` 기반 multi-instance claim이 과하다고 판단해 후속 확장으로 남겼다.

## Alternatives / Trade-offs

- 모든 수집 요청을 queue table에 저장하고 worker가 claim하는 구조가 더 확장성은 높다. MVP에서는 API 앱 단일 인스턴스와 수동 실행을 우선하므로 범위에서 제외했다.
- source 처리 전체를 하나의 transaction으로 묶으면 구현은 단순하지만, 외부 HTTP 지연과 DB connection 점유가 결합된다.
- entry별 조회는 코드가 단순하지만 feed entry 수가 늘 때 가장 먼저 병목이 된다.
- `@DirtiesContext`로 테스트 오염을 막을 수 있지만 test context 재생성 비용이 커서 table cleanup을 우선했다.

## Result / Outcome

RSS Batch Worker PR #13은 다음 상태로 보정됐다.

- 관리자 수동 수집 API는 job execution을 비동기로 시작하고 즉시 execution metadata를 반환한다.
- step transaction은 resourceless로 제한되고 실제 DB 변경은 source 단위 transaction으로 분리된다.
- 중복 판별 조회는 entry별 반복 조회에서 bulk 조회로 변경됐다.
- integration test 오염이 제거됐다.
- PR #13 review thread unresolved count는 0건이다.
- PR #13 CI는 전체 성공 상태다.

## Verification

- `npm run test:unit`
- `npm run test:integration`
- `npm run validate:repo`
- GitHub PR #13 CI 전체 성공
- GitHub PR #13 unresolved review thread 0건 확인

## Insights

- 관리자 API에서 batch job을 실행할 때는 HTTP request lifecycle과 job lifecycle을 분리한다.
- 외부 HTTP 호출이 포함된 batch step은 DB transaction을 길게 잡지 않는다.
- Spring Boot auto configuration이 생성하는 bean 이름은 덮어쓰지 말고 별도 이름과 qualifier를 사용한다.
- 전역 transaction manager bean을 바꾸는 방식은 JPA transaction manager 선택에 영향을 줄 수 있으므로 피한다.
- 비트랜잭션 integration test는 `BeforeEach`와 `AfterEach` cleanup을 기본으로 둔다.
- batch 중복 판별은 루프 내부 단건 조회보다 사전 bulk 조회를 우선한다.
- 리뷰에서 수용한 항목은 코드 반영, 대댓글, thread resolve, CI 재검증까지 하나의 작업으로 본다.

## References / Appendix

- Hub PR #13: https://github.com/TechLog-Hub/TlogHub/pull/13
- Spring Batch JobLauncher: https://docs.spring.io/spring-batch/reference/job/configuring-launcher.html
- Batch Worker 기술 스펙: [tech-batch-worker](tech-batch-worker)
- 2026-05-04 Log: [log-2026-05-04](log-2026-05-04)
