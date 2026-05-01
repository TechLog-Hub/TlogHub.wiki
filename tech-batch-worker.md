# Batch Worker Tech Spec

## 1. Background and Objective

Batch Worker는 승인된 기업 기술 블로그 RSS/Atom feed를 수집하고, 중복 제거, 분류, AI 요약, 알림 후보 생성을 수행한다. 현재는 별도 프로세스가 아니라 `apps/api` Spring Boot 애플리케이션 안에 통합되어 있으며, 패키지와 Batch Job 경계를 분리해 후속 worker 서비스 분리를 가능하게 한다.

현재 구현 범위:

- `techlogIngestionJob`: 수집 -> 분류 -> 요약 -> 알림 후보 생성.
- `techlogSummarizeJob`: 요약 -> 알림 후보 생성.
- 승인 상태 `APPROVED`인 `source_blog`만 수집.
- RSS/Atom parsing은 ROME 기반.
- exact duplicate는 `canonical_fingerprint`로 감지하고 `post_source_occurrence`에 기록.
- AI 요약은 `techlog.ai.enabled=true`일 때 OpenAI Responses API를 호출한다.
- AI 요약 실패는 게시 실패가 아니며 `ai_summary.summary_state=FAILED`로 저장된다.

향후 보완 범위:

- robots.txt 정책 결과 저장 컬럼 고도화.
- HTML scraping worker.
- near-duplicate 후보 테이블과 리뷰 UI.
- 이메일 발송 worker.
- 별도 worker 애플리케이션 분리.

## 2. Module Structure

```text
worker/
  batch/
    BatchJobConfiguration.java
    BatchJobLauncherService.java
    ScheduledBatchRunner.java
  collection/
    FeedCollectionService.java
    FeedEntryCandidate.java
  classification/
    PostClassificationService.java
  summary/
    AiSummaryGenerationService.java
  ai/
    AiSummaryClient.java
    OpenAiSummaryClient.java
    DisabledAiSummaryClient.java
    SummaryInput.java
    SummaryOutput.java
  notification/
    NotificationCandidateService.java
```

Boundary rules:

- `collection`은 외부 feed를 읽고 `archived_post`, `post_source_occurrence`, `collection_run`만 변경한다.
- `classification`은 `processing_state`, `visibility_state`, job category, topic tag를 변경한다.
- `summary`는 `ai_summary` version/current state를 관리한다.
- `notification`은 발송 자체가 아니라 `notification_event` 후보 생성까지 담당한다.
- `ai` provider는 `AiSummaryClient` 인터페이스 뒤에서 교체한다.

### 2.1 Job and Step Contract

| Job | Step | Input | Output | Idempotency Key | Failure Policy |
| --- | --- | --- | --- | --- | --- |
| `techlogIngestionJob` | `collectFeedsStep` | `source_blog.status=APPROVED` and feed URL | `archived_post`, `post_source_occurrence`, `collection_run` | `canonical_fingerprint`, `source_blog + origin_url` | source 단위 실패를 `collection_run`에 남기고 다음 source 계속 처리 |
| `techlogIngestionJob` | `classifyPostsStep` | `archived_post.processing_state=COLLECTED` | `processing_state=CLASSIFIED`, 기본 직군/태그, publish 후보 | post id | 분류 불가 시 `REVIEW_REQUIRED`; batch 전체 실패로 보지 않음 |
| `techlogIngestionJob` | `summarizePostsStep` | published 글 중 current READY summary가 없는 글 | `ai_summary` version N, `is_current=true` | post id + summary version | provider 실패는 `FAILED` summary로 저장하고 post 공개 상태 유지 |
| `techlogIngestionJob` | `notificationCandidateStep` | published 글 + active subscriber/company subscription | `notification_event` | `subscriber_id + archived_post_id` | unique constraint로 중복 방지, 실패 시 재실행 가능 |
| `techlogSummarizeJob` | `summarizePostsStep` | 요약 누락/재생성 대상 | `ai_summary` | post id + summary version | 개별 post 실패 기록 후 다음 post 처리 |
| `techlogSummarizeJob` | `notificationCandidateStep` | 새로 published 또는 summary updated post | `notification_event` | `subscriber_id + archived_post_id` | 이미 생성된 이벤트는 skip |

### 2.2 Batch Repository and Restart Policy

Spring Batch metadata table은 Flyway `V3__create_spring_batch_schema.sql`가 생성한다. Spring Boot 자동 schema 초기화는 `spring.batch.jdbc.initialize-schema=never`로 막는다.

| Policy | Current MVP | Required Hardening |
| --- | --- | --- |
| Job launch | `BatchJobLauncherService`가 `JobLauncher`로 새 execution 실행 | 동일 job 동시 실행 방지. `JobExplorer`로 running execution 검사 |
| Job parameter | `RunIdIncrementer`로 매 실행을 새 instance로 취급 | 수집 기준 시각, source scope, retry reason 등 운영 parameter 명시 |
| Restart | 실패 execution을 그대로 restart하지 않고 새 실행으로 재시도 | Spring Batch `JobOperator.restart(executionId)` 기반 복구 API 추가 |
| Step style | tasklet step | 대량 수집/요약 시 chunk-oriented step으로 전환 |
| Retry/skip | service 내부 개별 실패 저장 | provider/network 예외는 retry limit, validation 예외는 skip policy로 분리 |
| Failure lookup | `collection_run`과 batch metadata를 기반으로 조회 | admin failure API에서 job/step/source/post 단위 correlation 제공 |

재시작 기준:

- feed endpoint 장애, OpenAI 일시 장애, ES 일시 장애는 retry 가능한 transient failure다.
- 잘못된 feed URL, 필수 필드 부재, token/schema validation 실패는 retry보다 admin review가 우선이다.
- 재실행해도 같은 `canonical_fingerprint`와 `subscriber_id + archived_post_id` unique 규칙으로 중복 공개/알림이 발생하면 안 된다.

### 2.3 Scheduling and Concurrency Policy

- 기본값은 `techlog.batch.schedule-enabled=false`다. 운영자가 명시적으로 켠 환경에서만 cron 수집을 실행한다.
- `collect-cron` 기본값은 30분 간격이지만, production에서는 source 수와 provider rate limit을 기준으로 재산정한다.
- 같은 job이 이미 running 상태면 신규 실행은 거절하거나 skip한다. 현재 구현은 이 정책을 문서 기준으로 확정하고 후속 hardening 작업에서 `JobExplorer` 검사로 강제한다.
- Admin 수동 실행과 scheduler 실행이 동시에 같은 job을 시작하지 않도록 lock 정책을 둔다.
- 장기적으로 별도 worker 서비스로 분리하면 API 서버는 job launch 요청만 enqueue하고 worker가 실행한다.

### 2.4 Current Implementation Parity

2차 검토 기준으로 현재 코드와 목표 운영 모델의 차이는 아래와 같다.

| Item | Current Implementation | Target Hardening |
| --- | --- | --- |
| Launch API | `BatchJobLauncherService` uses `JobLauncher.run()` | `JobOperator.start/restart/stop/abandon` 기반 운영 API |
| Job parameter | `requestedAt=System.currentTimeMillis()` | source scope, requestedBy, reason, dryRun, retryOfExecutionId 명시 |
| Running job guard | not enforced | `JobExplorer` 또는 `JobOperator.getRunningExecutions()`로 중복 실행 차단 |
| Step style | tasklet-only | 수집량 증가 시 chunk step과 retry/skip 정책 도입 |
| Transaction boundary | tasklet transaction + service transaction | source/post 단위 독립 transaction으로 crash 영향 축소 |
| Failure query | `collection_run`, failed `ai_summary`, failed `notification_event` top 50 | batch execution/step execution correlation 포함 |
| Reindex endpoint | admin job service에서 ES indexer 직접 호출 | batch job 또는 dedicated search indexing operation으로 분리 |

Admin operation endpoints:

| Endpoint | Current Result | Rule |
| --- | --- | --- |
| `GET /api/v1/admin/jobs/failures` | `List<AdminFailureResponse>` | collection/summary/notification 실패를 통합 표시 |
| `POST /api/v1/admin/jobs/collect/run` | `AdminJobRunResponse` | `techlogIngestionJob` 실행 |
| `POST /api/v1/admin/jobs/summarize/run` | `AdminJobRunResponse` | `techlogSummarizeJob` 실행 |
| `POST /api/v1/admin/jobs/search/reindex` | `AdminJobRunResponse` | ES bean 없으면 `skipped`, 있으면 published 글 색인 |

## 3. Runtime Flow

```mermaid
flowchart TD
  AdminJobController --> BatchJobLauncherService
  ScheduledBatchRunner --> BatchJobLauncherService
  BatchJobLauncherService --> TechlogIngestionJob[techlogIngestionJob]
  TechlogIngestionJob --> Collect[collectFeedsStep]
  Collect --> Classify[classifyPostsStep]
  Classify --> Summarize[summarizePostsStep]
  Summarize --> Notify[notificationCandidateStep]
  Collect --> FeedCollectionService
  Classify --> PostClassificationService
  Summarize --> AiSummaryGenerationService
  AiSummaryGenerationService --> AiSummaryClient
  Notify --> NotificationCandidateService
```

```mermaid
sequenceDiagram
  participant Batch as collectFeedsStep
  participant Feed as FeedCollectionService
  participant Source as SourceBlogRepository
  participant Rome as RSS/Atom Feed
  participant DB as Post Tables
  Batch->>Feed: collectApprovedSources()
  Feed->>Source: findByStatus(APPROVED)
  loop source_blog
    Feed->>Rome: read feedUrl
    Rome-->>Feed: entries
    Feed->>DB: findByCanonicalFingerprint
    alt new post
      Feed->>DB: insert archived_post
      Feed->>DB: insert post_source_occurrence ORIGINAL
    else exact duplicate
      Feed->>DB: insert post_source_occurrence EXACT if missing
    end
    Feed->>DB: update collection_run
  end
```

```mermaid
sequenceDiagram
  participant Batch as summarizePostsStep
  participant Summary as AiSummaryGenerationService
  participant Provider as AiSummaryClient
  participant DB as ai_summary
  Batch->>Summary: generateSummaries()
  Summary->>DB: find published posts without READY current summary
  loop target post
    Summary->>DB: retire current summaries
    Summary->>Provider: summarize(SummaryInput)
    alt success
      Provider-->>Summary: SummaryOutput
      Summary->>DB: insert READY ai_summary version N
    else failed
      Summary->>DB: insert FAILED ai_summary version N
    end
  end
```

## 4. Configuration Contract

- `spring.batch.job.enabled=false`: 앱 시작 시 자동 실행하지 않는다.
- `spring.batch.jdbc.initialize-schema=never`: Spring Batch metadata table은 Flyway `V3__create_spring_batch_schema.sql`로 관리한다.
- `techlog.batch.schedule-enabled=false`: 운영자가 명시적으로 켜기 전까지 scheduler는 실행하지 않는다.
- `techlog.batch.collect-cron=0 */30 * * * *`: scheduler를 켰을 때 30분 간격 수집.
- `techlog.batch.summary-limit=20`: 한 번의 요약 step에서 처리할 최대 글 수.
- `techlog.ai.enabled=false`: 기본은 비용 방지를 위해 비활성.
- `OPENAI_API_KEY`: `techlog.ai.enabled=true`일 때 필수.
- `techlog.ai.model`, `techlog.ai.prompt-version`, `techlog.ai.max-input-characters`, `techlog.ai.max-output-tokens`, `techlog.ai.max-retries`: 비용제어형 요약 정책.

## 5. Collection and Normalization Rules

| Field | Source | Normalization | Required |
| --- | --- | --- | --- |
| `origin_url` | feed entry link | trim, absolute URL, tracking parameter 제거 후보 | yes |
| `canonical_url` | entry canonical/link | 없으면 origin URL 사용 | yes |
| `canonical_fingerprint` | canonical URL | lowercase host, normalized path/query 기반 SHA-256 | yes |
| `title` | entry title | HTML entity decode, whitespace collapse | yes |
| `published_at` | entry published/updated | timezone 보존 후 UTC 저장 | yes |
| `source_blog_id` | collection source | approved source id | yes |
| `company_id` | source_blog company | 대표 기업 기본값 | yes |
| `summary_source_text` | entry summary/content | HTML tag 제거, max input length 적용 | no |

중복 처리:

- exact duplicate는 같은 `canonical_fingerprint`를 기준으로 새 `archived_post`를 만들지 않는다.
- 같은 source에서 반복 발견된 글은 `post_source_occurrence` 중복 insert를 피한다.
- title 유사도, canonical 불일치, mirror URL 같은 near duplicate는 자동 병합하지 않는다. `REVIEW_REQUIRED` 후보 모델이 필요하다.
- canonical이 불안정한 source는 관리자 메모와 source 상태 조정 대상이다.

## 6. AI Summary Contract

AI 요약은 원문을 대체하지 않고 사용자가 글의 주제를 파악하기 위한 preview다. 저작권과 UX 정책상 원문 전체 재게시를 하지 않는다.

| Item | Policy |
| --- | --- |
| Provider | MVP 기본 OpenAI Responses API, `AiSummaryClient` 뒤에서 교체 가능 |
| Input | title, source name, company name, source excerpt/content preview, origin URL metadata |
| Input limit | `techlog.ai.max-input-characters`로 절단. 절단 여부는 summary metadata에 남길 수 있게 확장 |
| Output schema | headline, 3-5 bullet summary, key topics/tags 후보, confidence |
| Persistence | `ai_summary.version`, `summary_state`, `model_name`, `prompt_version`, `generated_at`, `is_current` |
| Current rule | 새 READY summary 생성 전 기존 current summary는 retire |
| Failure | `summary_state=FAILED`, `failure_reason` 저장. 글 공개 상태는 유지 |
| Retry | max retry 초과 시 failed로 저장하고 admin regenerate 대상으로 노출 |
| Cost control | scheduler off by default, per-run summary limit, prompt version 기록, max output token 제한 |

요약 상태별 사용자 노출:

| State | Public Detail UI |
| --- | --- |
| `READY` | AI 요약 카드 노출 |
| `PENDING` or no current summary | "요약을 준비 중입니다" 수준의 사용자 문구 |
| `FAILED` | 내부 실패 사유 미노출. 사용자에게는 준비 중/요약 없음 문구 |

## 7. Observability and Failure Matrix

| Event | Metric/Log | Admin Surface | Required Action |
| --- | --- | --- | --- |
| feed source success | collected count, duplicate count, duration | collection run list | 없음 |
| feed source failure | source id, URL, exception class | failed jobs | URL/robots/feed 형식 검토 |
| classify review required | post id, missing fields, duplicate reason | post review queue | 운영자 분류 보정 |
| summary success | post id, model, prompt version, latency | summary status | 없음 |
| summary failure | post id, provider status, retry count | summary regenerate target | 재시도 또는 provider 설정 확인 |
| notification candidate created | subscriber id hash, post id | notification event list | sender step 연계 |
| duplicate notification skipped | subscriber/post key | debug metric | 없음 |

## 8. Extension and Migration Strategy

- 별도 worker 서비스 분리 시 `worker/*` 패키지와 `content/subscription` repository 의존을 별도 앱으로 이동한다.
- 수집 대상이 HTML scraping으로 확장되면 `FeedCollectionService`와 별도 `HtmlCollectionService`를 분리하고 동일한 `ArchivedPost` 저장 규칙을 공유한다.
- OpenAI Batch API는 대량 비동기 요약이 필요해질 때 도입한다. 현재 synchronous Responses API 호출은 MVP 운영량과 실패 기록 단순화를 우선한 선택이다.
- 알림 발송 provider는 `NotificationCandidateService` 뒤에 별도 sender step을 추가한다.

## 9. Test and Handoff Matrix

| Area | Current Coverage | Required Next Coverage |
| --- | --- | --- |
| Feed parsing | implementation exists | RSS/Atom fixture parsing, malformed feed, missing date/title |
| Deduplication | canonical fingerprint implementation | repeated collection idempotency, occurrence uniqueness |
| Batch metadata | Flyway schema exists | restart/failed execution scenario with Spring Batch metadata |
| Classification | rule-based implementation | dictionary mapping, manual overwrite preservation |
| AI summary | disabled client and OpenAI client exist | structured output parse success/failure, retry limit, max input truncation |
| Notification | candidate creation implementation | unique subscriber/post idempotency, unsubscribed exclusion |
| Scheduler | disabled by default | schedule-enabled profile test, concurrent job rejection |

## 10. Open Design Decisions

| Decision | Current MVP | Risk | Resolution Plan |
| --- | --- | --- | --- |
| HTML scraping | excluded | feed 없는 기업을 수집하지 못함 | source review queue로 남기고 별도 scraping spec 작성 |
| robots policy persistence | admin note 중심 | 정책 검토 이력이 구조화되지 않음 | `source_policy_review` 또는 source columns 추가 |
| Job restart | new execution retry | 실패 지점부터 재시작 불가 | `JobOperator` 기반 restart API 추가 |
| Email sending | notification candidate only | 실제 알림 미발송 | sender step과 provider retry/outbox 추가 |
| AI provider cost | per-run limit | source 증가 시 비용 예측 어려움 | monthly budget, token usage logging 추가 |

## 11. Review Checklist

- feed 없는 source는 수집 실패 run으로 남고 공개 글을 만들지 않는다.
- 같은 canonical URL은 새 공개 글을 만들지 않고 occurrence만 추가한다.
- 분류 step은 대표 기업을 source_blog.company로 유지한다.
- 요약 실패가 `archived_post.visibility_state`를 변경하지 않는다.
- 구독 기업의 published 글마다 `subscriber + archived_post` unique 조건으로 알림 후보가 1회만 생성된다.
- 배치 실행은 `AdminJobController` 또는 scheduler 중 하나로 시작되며 앱 시작 자동 실행은 꺼져 있다.

