# Batch Worker 기술 스펙

## 목적

Batch Worker는 승인된 기업 기술 블로그 RSS/Atom feed를 읽고, 신규 글을 아카이브 저장소에 반영하는 백그라운드 실행 경계다.

MVP의 1차 목표는 데이터 주입이다. AI 요약, 알림 후보, Elasticsearch 색인은 같은 worker 경계로 확장하되 RSS 수집 PR에 섞지 않는다.

## 현재 상태

2026-05-05 `feat/admin-batch-job-ui` 기준 상태:

- Spring Batch 기반 `rssFeedCollectionJob`과 `collectFeedsStep`이 추가됐다.
- ROME 기반 RSS/Atom parser가 추가됐다.
- Spring Batch metadata table은 Flyway `V4` migration으로 관리한다.
- `spring.batch.job.enabled=false`로 앱 시작 자동 실행을 막는다.
- scheduler는 `techlog.batch.schedule-enabled=true`일 때만 생성된다.
- 관리자 API에서 전체 승인 source 또는 단일 source 수집 job을 실행할 수 있다.
- 관리자 API에서 최근 수집 실패 이력을 조회할 수 있다.
- source당 최대 수집 기본값은 100건이다.
- 신규 글은 `processing_state=COLLECTED`, `visibility_state=PUBLISHED`로 저장된다.
- 신규 글에는 current `ai_summary.PENDING`이 생성된다.
- feed entry 원천 데이터는 `feed_entry_snapshot`에 source URL 단위로 저장된다.

기존 도메인 기반:

- `SourceBlog`: 승인 소스, feed URL, 마지막 수집 시각.
- `ArchivedPost`: 수집 글, canonical fingerprint, 공개/처리 상태.
- `PostSourceOccurrence`: 같은 글이 어떤 소스 URL에서 발견됐는지 기록.
- `FeedEntrySnapshot`: feed entry 원천 title/url/summary/fingerprint snapshot.
- `CollectionRun`: source 단위 수집 성공/실패 기록.
- `AiSummary`: 후속 요약 step 저장소.
- `NotificationEvent`: 후속 알림 후보 저장소.

검증 결과:

- 2026-05-05 로컬 PostgreSQL 환경에서 실제 RSS/Atom 9개 source를 수집했다.
- 최초 수집 결과 `archived_post=308`, `feed_entry_snapshot=308`, `post_source_occurrence=308`, `ai_summary.PENDING=308`을 확인했다.
- 수동 API 재실행, 관리자 UI 실행, scheduler 반복 실행 후에도 위 4개 데이터 수는 308로 유지되어 중복 저장이 발생하지 않았다.
- scheduler 10초 주기 smoke에서는 `collection_run.SUCCESS=72`, 누적 `collected_count=2464`, 누적 `new_post_count=308`을 확인했다.
- feed 제공자가 RSS/Atom에 100건 미만만 노출하는 source는 실제 수집 수도 그 이하로 제한된다. 100건 이상 과거 데이터 backfill은 HTML archive crawling 또는 source별 archive API 후속 작업이 필요하다.

남은 후속 작업:

- 자동 분류 고도화.
- AI 요약 생성 step.
- 알림 후보 생성 step.
- Elasticsearch 색인 step.

## 범위

### MVP 포함

- 승인된 RSS/Atom 소스만 수집한다.
- feed 없는 소스와 HTML scraping은 수집하지 않는다.
- source 단위 성공/실패를 `collection_run`에 남긴다.
- 신규 글은 `archived_post`로 저장하고 MVP에서는 공개 상태로 전환한다.
- feed entry의 description/content 정제 텍스트는 snapshot으로 저장한다.
- 신규 글에는 요약 worker 대상 표시를 위해 current `ai_summary.PENDING`을 만든다.
- exact duplicate는 `canonical_fingerprint`로 막고 `post_source_occurrence`만 보강한다.
- 앱 시작 시 자동 실행하지 않는다.
- scheduler는 설정으로 명시적으로 켠 환경에서만 동작한다.
- 관리자 수동 실행 API를 둔다.

### MVP 제외

- HTML scraping.
- robots.txt 구조화 저장.
- near-duplicate 자동 병합.
- AI 요약 생성.
- 이메일 발송.
- Elasticsearch 색인.
- 별도 worker 애플리케이션 분리.

## 모듈 구조

```text
worker/
  batch/
    BatchJobConfiguration.java
    BatchJobLauncherService.java
    ScheduledBatchRunner.java
    BatchRunGuard.java
  collection/
    FeedCollectionService.java
    FeedSourceCollector.java
    FeedClient.java
    RomeFeedClient.java
    FeedEntryCandidate.java
    FeedCollectionResult.java
  normalization/
    FeedEntryNormalizer.java
    CanonicalUrlResolver.java
    CanonicalFingerprintGenerator.java
```

의존 규칙:

- `worker.collection`은 `content` repository를 사용한다.
- `worker.collection`은 `admin`, `publicapi`, `subscription`을 참조하지 않는다.
- `admin`은 batch 실행 요청을 위해 `BatchJobLauncherService`만 참조한다.
- feed parser 라이브러리는 `FeedClient` 뒤에 둔다.
- URL/fingerprint 공통 처리는 `common.util`을 재사용하되, 수집 정책은 `worker.normalization`에 둔다.

## Runtime Flow

```mermaid
flowchart TD
  AdminJobController["AdminJobController"] --> BatchJobLauncherService["BatchJobLauncherService"]
  ScheduledBatchRunner["ScheduledBatchRunner"] --> BatchJobLauncherService
  BatchJobLauncherService --> BatchRunGuard["BatchRunGuard"]
  BatchRunGuard --> RssFeedCollectionJob["rssFeedCollectionJob"]
  RssFeedCollectionJob --> CollectFeedsStep["collectFeedsStep"]
  CollectFeedsStep --> FeedCollectionService["FeedCollectionService"]
  FeedCollectionService --> SourceBlogRepository["SourceBlogRepository"]
  FeedCollectionService --> FeedClient["FeedClient"]
  FeedClient --> RomeFeedClient["RomeFeedClient"]
  FeedCollectionService --> ArchivedPostRepository["ArchivedPostRepository"]
  FeedCollectionService --> PostSourceOccurrenceRepository["PostSourceOccurrenceRepository"]
  FeedCollectionService --> CollectionRunRepository["CollectionRunRepository"]

  classDef primary fill:#f8fafc,stroke:#334155,color:#0f172a,stroke-width:1px
  classDef accent fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a,stroke-width:1px
  classDef note fill:#eff6ff,stroke:#60a5fa,color:#1e3a8a,stroke-dasharray:3 2
  class RssFeedCollectionJob,CollectFeedsStep accent
  class AdminJobController,ScheduledBatchRunner note
```

```mermaid
sequenceDiagram
  participant Runner as "Admin or Scheduler"
  participant Launcher as "BatchJobLauncherService"
  participant Guard as "BatchRunGuard"
  participant Step as "collectFeedsStep"
  participant Service as "FeedCollectionService"
  participant Source as "SourceBlogRepository"
  participant Feed as "FeedClient"
  participant DB as "Content Tables"

  Runner->>Launcher: "run rssFeedCollectionJob"
  Launcher->>Guard: "check running executions"
  Guard-->>Launcher: "allowed"
  Launcher->>Step: "launch job"
  Step->>Service: "collectApprovedSources"
  Service->>Source: "findByStatusOrderByIdAsc(APPROVED)"
  loop "source"
    Service->>DB: "start CollectionRun"
    Service->>Feed: "fetch and parse feedUrl"
    Feed-->>Service: "FeedEntryCandidate list"
    Service->>DB: "upsert ArchivedPost or occurrence"
    Service->>DB: "finish CollectionRun"
  end
```

## Job 계약

| 항목 | 결정 |
| --- | --- |
| Job name | `rssFeedCollectionJob` |
| Step name | `collectFeedsStep` |
| Step style | MVP는 tasklet. source 수 증가 시 chunk step으로 전환 |
| 실행 단위 | source 단위 |
| 재실행 정책 | 실패 execution restart보다 새 execution 재시도 |
| 중복 방지 | `canonical_fingerprint`, `source_blog_id + origin_url` unique |
| 동시 실행 | 같은 job running execution이 있으면 실행 거절 |
| 시작 방식 | admin 수동 실행, scheduler |
| 앱 시작 자동 실행 | 금지 |

Job parameter:

| 이름 | 예시 | 설명 |
| --- | --- | --- |
| `requestedAt` | `2026-05-04T00:00:00Z` | 실행 요청 시각 |
| `requestedBy` | `admin:1`, `scheduler` | 실행 주체 |
| `sourceId` | `42` | 선택 source 수집. 없으면 전체 승인 source |
| `reason` | `manual-retry` | 수동 재실행 사유 |
| `dryRun` | `false` | MVP 기본은 false. true는 후속 |

## 수집 규칙

승인 대상:

- `source_blog.status=APPROVED`
- `source_type`은 `RSS` 또는 `ATOM`
- `feed_url`은 null이 아니어야 한다.

feed parser:

- ROME의 `SyndFeedInput` 기반으로 RSS/Atom을 `SyndFeed` 모델로 정규화한다.
- HTTP fetch는 timeout, user-agent, max response size를 둔다.
- malformed XML, unsupported feed, 4xx/5xx, timeout은 source 실패로 기록한다.

entry 필수값:

| 필드 | 우선순위 | 실패 정책 |
| --- | --- | --- |
| title | entry title | 없으면 entry skip |
| origin URL | entry link | 없으면 entry skip |
| canonical URL | canonical link, origin URL | origin URL fallback |
| publishedAt | published date, updated date | 없으면 collectedAt fallback 또는 review 후보 |
| summary source text | entry description/content | 없어도 저장 가능 |

정규화:

- URL은 `UrlSupport.normalizeUrl()`을 기본으로 사용한다.
- canonical fingerprint는 정규화 canonical URL의 SHA-256을 사용한다.
- title은 whitespace collapse 후 저장한다.
- slug는 source/company/post title 기반으로 생성하되 중복 시 suffix를 붙인다.
- tracking query 제거는 source별 오탐 가능성이 있어 MVP에서는 allowlist로만 적용한다.

중복 처리:

| 상황 | 처리 |
| --- | --- |
| canonical fingerprint 없음 | 신규 `archived_post` 생성 |
| canonical fingerprint 존재 | 새 `archived_post` 생성 금지 |
| 같은 source와 origin URL occurrence 존재 | occurrence insert skip |
| 다른 source에서 같은 canonical 발견 | existing post에 duplicate occurrence 연결 |
| near duplicate 의심 | MVP 자동 병합 금지. 후속 review queue |

상태 처리:

- 신규 글은 `processing_state=COLLECTED`, `visibility_state=PUBLISHED`로 저장한다.
- current `ai_summary.PENDING`을 생성해 후속 AI 요약 worker가 처리할 수 있게 한다.
- AI 요약 실패는 공개 실패로 보지 않는다.
- 분류는 후속 classification 작업에서 `CLASSIFIED` 또는 `REVIEW_REQUIRED`로 보정한다.

## Transaction 정책

- 전체 job 하나의 대형 트랜잭션으로 묶지 않는다.
- `collectFeedsStep`의 tasklet transaction은 DB connection을 점유하지 않는 resourceless transaction으로 둔다.
- source 하나를 처리할 때 `CollectionRun`을 시작한다.
- source 처리 성공/실패는 source 단위로 커밋한다.
- source별 DB 변경은 별도 transaction으로 처리하고, 외부 feed HTTP 호출은 DB transaction 밖에서 수행한다.
- 한 source 실패가 다른 source 수집을 막지 않는다.
- 같은 source 내부 entry 중 일부가 유효하지 않으면 해당 entry만 skip하고 run 실패로 보지 않는다.
- feed 자체를 읽을 수 없으면 source run 실패로 기록한다.

## 설정 계약

```yaml
spring:
  batch:
    job:
      enabled: false
    jdbc:
      initialize-schema: never

techlog:
  batch:
    schedule-enabled: false
    collect-cron: "0 */30 * * * *"
    max-entries-per-source: 100
    max-feed-response-bytes: 2097152
    feed-connect-timeout: 3s
    feed-read-timeout: 10s
    user-agent: "TechlogHubBot/0.1"
```

Spring Batch metadata table은 Flyway migration으로 관리한다. 현재 `V3`는 관리자 로그인 보호 컬럼에 사용되었으므로 다음 migration은 `V4__create_spring_batch_metadata_tables.sql`부터 시작한다.

## 운영 API

관리자 job API는 bearer 인증을 사용한다.

| API | 응답 | 책임 |
| --- | --- | --- |
| `POST /api/v1/admin/jobs/collect/run` | `AdminJobRunResponse` | 전체 승인 RSS/Atom source 수집 실행 |
| `POST /api/v1/admin/jobs/collect/run?sourceId={id}` | `AdminJobRunResponse` | 단일 source 수집 실행 |
| `GET /api/v1/admin/jobs/executions/{executionId}` | `AdminJobRunResponse` | Spring Batch execution 상태 조회 |
| `GET /api/v1/admin/jobs/failures` | `List<AdminFailureResponse>` | 수집 실패 source와 최근 실패 요약 |

응답에는 `jobName`, `executionId`, `status`, `requestedAt`을 포함한다. 실행 거절은 409 `CONFLICT`로 반환한다.

## 관측성과 실패 기록

| 이벤트 | 기록 위치 | 운영 액션 |
| --- | --- | --- |
| source 수집 시작 | `collection_run.RUNNING` | 없음 |
| source 수집 성공 | `collection_run.SUCCESS` | 없음 |
| source fetch 실패 | `collection_run.FAILED` | feed URL, 정책, 네트워크 확인 |
| malformed feed | `collection_run.FAILED` | 관리자 검토 |
| entry 필수값 부족 | structured log | source 품질 확인 |
| duplicate skip | metric/log | 없음 |
| job 중복 실행 거절 | admin response, log | 기존 실행 완료 대기 |
| 관리자 수동 실행 | async `JobExecution` 반환 | execution ID로 상태 추적 |

로그 금지:

- full token
- credential
- upstream raw response body 전체
- stack trace를 사용자 응답에 노출

## 테스트 기준

| 영역 | 테스트 |
| --- | --- |
| Feed parser | RSS 2.0 fixture, Atom fixture, malformed XML |
| Normalization | canonical URL fallback, fingerprint idempotency, slug suffix |
| Persistence | 신규 post 저장, duplicate occurrence 저장, 중복 occurrence skip |
| Source failure | timeout/invalid URL이 `collection_run.FAILED`로 남음 |
| Job launch | scheduler off default, admin run success, running job guard |
| Migration | Spring Batch metadata Flyway migration + H2 compatibility |
| API | admin collect run 인증/성공/409/실패 조회 |

## 확장

- 분류 step은 `COLLECTED` 글을 rule 기반으로 `CLASSIFIED` 또는 `REVIEW_REQUIRED`로 전환한다.
- 요약 step은 `PUBLISHED` 글 중 current READY summary가 없는 글만 처리한다.
- 알림 step은 `subscriber_id + archived_post_id` unique key로 중복 후보를 막는다.
- 별도 worker 앱 분리 시 `worker` 패키지와 관련 설정을 `apps/worker`로 이동하고 API는 job enqueue만 담당한다.

## 참고

- [Spring Batch 5.2 Reference](https://docs.spring.io/spring-batch/reference/5.2/)
- [Spring Boot 3.5 Reference](https://docs.spring.io/spring-boot/3.5/reference/)
- [ROME feed parsing](https://rome.readthedocs.io/en/stable/rome/technical-docs/feed-parsing/)
- [RSS Batch Worker PR #13 review fixes](troubleshooting-rss-batch-worker-pr13-review)
