# RSS Batch Worker 계획

## 검토 결과

### 문서

- 기존 Batch Worker 문서는 목표 설계와 현재 구현 상태가 섞여 있었다.
- `techlogIngestionJob`, ROME parser, OpenAI client, notification candidate, admin job API를 현재 구현처럼 표현했다.
- 실제 `develop`에는 worker package marker만 있고 Batch/ROME/job 구현은 없다.
- Spring Batch metadata migration 번호가 `V3`로 적혀 있었지만 실제 `V3`는 관리자 로그인 보호 컬럼에 사용됐다.

### 코드

현재 존재:

- `content` 도메인과 repository는 RSS 수집 저장 기반을 대부분 갖고 있다.
- `SourceBlog.approve()`는 RSS/Atom source의 feed URL 필수 조건을 검증한다.
- `ArchivedPost`는 canonical fingerprint unique 제약을 가진다.
- `PostSourceOccurrence`는 source/origin URL unique 제약을 가진다.
- `CollectionRun`은 source 단위 수집 성공/실패를 기록할 수 있다.

현재 없음:

- `spring-boot-starter-batch`
- ROME 의존성
- `spring.batch.*` 설정
- `techlog.batch.*` 설정
- Spring Batch metadata migration
- Batch job configuration
- Scheduler
- Admin job 실행 API
- RSS/Atom fixture test

## 작업 목표

RSS Batch Worker 1차 PR의 목표는 자동 데이터 주입이다.

구현 완료 기준:

- 승인된 RSS/Atom source를 수집할 수 있다.
- 신규 글이 `archived_post`에 저장된다.
- exact duplicate가 새 글로 중복 저장되지 않는다.
- source별 수집 결과가 `collection_run`에 기록된다.
- 관리자 API 또는 scheduler로 job을 실행할 수 있다.
- 앱 시작 시 자동 batch 실행은 발생하지 않는다.

## 작업 분리

### PR 1. Batch 기반과 RSS 수집

Branch: `feat/rss-batch-worker`

PR: [#13 RSS 수집 워커 추가](https://github.com/TechLog-Hub/TlogHub/pull/13)

작업:

- Gradle 의존성 추가
  - `org.springframework.boot:spring-boot-starter-batch`
  - `com.rometools:rome`
- `application.yml` 설정 추가
  - `spring.batch.job.enabled=false`
  - `spring.batch.jdbc.initialize-schema=never`
  - `techlog.batch.*`
- Flyway migration 추가
  - `V4__create_spring_batch_metadata_tables.sql`
- 설정 바인딩 추가
  - `TechlogBatchProperties`
- RSS 수집 모듈 추가
  - `FeedClient`
  - `RomeFeedClient`
  - `FeedEntryCandidate`
  - `FeedEntryNormalizer`
  - `FeedCollectionService`
- Spring Batch job 추가
  - `rssFeedCollectionJob`
  - `collectFeedsStep`
  - `BatchRunGuard`
  - `BatchJobLauncherService`
- 관리자 실행 API 추가
  - `POST /api/v1/admin/jobs/collect/run`
  - `GET /api/v1/admin/jobs/failures`
  - 전체 승인 source 수집
  - 단일 source 수집
- 테스트 추가
  - RSS fixture parsing
  - Atom fixture parsing
  - malformed feed failure
  - duplicate idempotency
  - collection run success/failure
  - scheduler disabled default
  - admin manual run API

제외:

- AI 요약
- 자동 분류
- 자동 게시
- 알림 후보
- ES 색인

### PR 2. 관리자 Job UI와 운영 보강

Branch: `feat/admin-batch-job-ui`

작업:

- 관리자 프론트 수동 수집 버튼
- 관리자 프론트 실패 목록
- 실행 중 job 상태 표시
- Swagger docs interface 상세화
- Admin audit log
- source별 재수집 action UX

### PR 3. 분류와 게시 후보

Branch: `feat/rss-post-classification`

작업:

- `COLLECTED` 글 rule 기반 분류
- 직군/태그 사전 매핑
- `REVIEW_REQUIRED` 이유 기록
- 자동 게시 정책 결정
- 관리자 수동 overwrite 보존

## 구현 순서

1. `develop` 최신화.
2. `feat/rss-batch-worker` 생성.
3. 의존성, 설정, migration 추가.
4. RSS/Atom fixture를 먼저 추가.
5. `FeedClient`와 parser 단위 테스트 작성.
6. URL/canonical/fingerprint 정규화 구현.
7. `FeedCollectionService` 저장 로직 구현.
8. source 단위 `CollectionRun` 성공/실패 처리.
9. Spring Batch job과 launcher 연결.
10. scheduler off default 검증.
11. 통합 테스트와 repository idempotency 검증.
12. Wiki 구현 로그 갱신.
13. PR 생성.

## 설계 결정

| 항목 | 결정 |
| --- | --- |
| Batch framework | Spring Batch |
| Feed parser | ROME |
| Step style | MVP tasklet |
| Transaction | source 단위 독립 처리 |
| Duplicate key | canonical fingerprint |
| Occurrence key | source id + origin URL |
| Scheduler default | off |
| App startup batch | disabled |
| Batch metadata | Flyway 소유 |
| Admin run API | PR 1 포함 |

## 리스크

| 리스크 | 대응 |
| --- | --- |
| feed 품질이 소스마다 다름 | malformed/missing field fixture를 먼저 만든다 |
| URL canonical이 불안정함 | exact duplicate만 자동 처리하고 near duplicate는 후속 검토 |
| Batch metadata migration이 H2/PostgreSQL에서 다르게 동작 | H2 compatibility test와 PostgreSQL Testcontainers 후보를 분리 |
| scheduler와 admin 실행이 동시에 시작됨 | `JobExplorer` running execution guard |
| 수집이 공개 글을 바로 노출함 | RSS PR에서는 `DRAFT` 저장만 수행 |
| ROME parser가 큰 feed를 모두 메모리에 올림 | `max-entries-per-source`, response size 제한 |

## 검증

로컬:

- `npm run test:unit`
- `npm run test:integration`
- `npm run validate:repo`
- RSS/Atom fixture 기반 targeted integration test
- Admin 수동 실행 API integration test

수동:

- 승인 source 1개 seed.
- 수동 job 실행.
- `archived_post` 신규 생성 확인.
- 같은 job 재실행.
- 신규 글 중복 미생성 확인.
- `post_source_occurrence` 중복 미생성 확인.
- 잘못된 feed URL source의 `collection_run.FAILED` 확인.

## 참고

- [Batch Worker 기술 스펙](tech-batch-worker)
- [백엔드 API 기술 스펙](tech-backend-api)
- [Spring Batch 5.2 Reference](https://docs.spring.io/spring-batch/reference/5.2/)
- [Spring Boot 3.5 Reference](https://docs.spring.io/spring-boot/3.5/reference/)
- [ROME feed parsing](https://rome.readthedocs.io/en/stable/rome/technical-docs/feed-parsing/)
