# 도메인 엔티티 구현 노트

## 목적

이 문서는 `apps/api`의 1차 Spring JPA 도메인 엔티티 구현 기준을 정리한다. 요구사항 정의서와 ERD를 코드로 옮길 때 어떤 문서를 근거로 삼았고, 어떤 구현 결정을 했는지 추적하기 위한 문서다.

## 참고 문서

- [기능 요구사항](requirements-functional)
- [MVP 개발 착수 기준서](requirements-mvp-delivery-baseline)
- [핵심 ERD](erd-core-entities-relations)
- [소스와 아카이브 생명주기](domain-source-archive-lifecycle)
- [분류와 태깅 정책](domain-taxonomy-tagging)
- [구독과 알림 정책](domain-subscription-notification)
- [콘텐츠 소스 및 AI 거버넌스](requirements-content-ai-governance)
- [백엔드 API 기술 스펙](tech-backend-api)
- 하네스 Spring entity convention
- Spring Data JPA 공식 문서: JPA auditing, repository/JPA entity, optimistic locking 기준

## 구현 범위

이번 단계는 API 구현 전 persistence 도메인 모델을 고정하는 단계다.

- JPA/Flyway/PostgreSQL runtime dependency를 추가했다.
- 테스트 프로필은 H2 PostgreSQL compatibility mode와 `application-test.yml`을 사용한다.
- Hibernate DDL 자동 생성은 사용하지 않고 `ddl-auto=validate`로 Flyway schema와 entity mapping을 검증한다.
- 공통 `BaseEntity`에 `created_at`, `updated_at`, `version`을 둔다.
- table과 column은 `snake_case`와 ERD의 단수 테이블명을 따른다.
- entity에는 public setter를 두지 않고 static factory와 명시적 상태 변경 메서드만 둔다.

## 패키지 소유권

| 패키지 | 엔티티 | 책임 |
| --- | --- | --- |
| `common.domain` | `BaseEntity`, `DomainGuard` | audit/version 공통 필드와 entity guard |
| `content.domain` | `Company`, `SourceBlog`, `ArchivedPost`, `PostSourceOccurrence`, `JobCategory`, `TopicTag`, `AiSummary`, `CollectionRun` | 기업, 수집 소스, 아카이브 글, 분류/태그, 요약, 수집 실행 이력 |
| `subscription.domain` | `Subscriber`, `SubscriptionVerificationRequest`, `CompanySubscription`, `NotificationEvent` | 이메일 구독, 확인 요청, 기업 구독 관계, 알림 중복 방지 |
| `admin.domain` | `AdminUser`, `AdminAuditLog` | 관리자 주체와 운영 감사 로그 |

## 핵심 상태 전이

`SourceBlog`:

- `propose`로 생성한다.
- `approve`, `pause`, `reject`로만 상태를 바꾼다.
- RSS/Atom 소스는 승인 시 feed URL을 요구한다.

`ArchivedPost`:

- `collect`로 생성되며 기본값은 `processing_state=COLLECTED`, `visibility_state=DRAFT`다.
- `markClassified`, `requireReview`, `publish`, `hide`, `block`으로 상태를 바꾼다.
- `REVIEW_REQUIRED` 상태의 글은 바로 `publish`할 수 없다.
- 직군 카테고리는 최대 3개, 주제 태그는 최대 8개를 entity guard로 제한한다.

`AiSummary`:

- `pending`, `ready`, `failed` factory로 생성한다.
- `retire`로 current 상태를 내린다.
- 요약 실패는 `ArchivedPost.visibility_state`를 변경하지 않는다.

`Subscriber`:

- `pending`으로 생성하고 `activate`에서 manage token hash와 verified 시각을 가진다.
- `unsubscribe`, `markBounced`, `resetVerification`으로 구독 상태를 바꾼다.
- token 원문은 저장하지 않고 hash 컬럼만 둔다.

`NotificationEvent`:

- `subscriber_id + archived_post_id` unique 제약으로 같은 글에 대한 중복 알림 후보 생성을 막는다.

## DB 제약

| 제약 | 구현 방식 |
| --- | --- |
| 기업 slug 중복 방지 | `company.slug` unique |
| 소스 feed 중복 방지 | `source_blog.feed_url` unique |
| 공개 글 slug 중복 방지 | `archived_post.slug` unique |
| exact duplicate 방지 | `archived_post.canonical_fingerprint` unique |
| 글-직군 중복 방지 | `archived_post_job_category` composite unique |
| 글-태그 중복 방지 | `archived_post_topic_tag` composite unique |
| 요약 버전 중복 방지 | `ai_summary.archived_post_id + version_no` unique |
| 구독 이메일 중복 방지 | `subscriber.email` unique |
| 구독 확인 token 중복 방지 | `subscription_verification_request.token_hash` unique |
| 기업 구독 중복 방지 | `company_subscription.subscriber_id + company_id` unique |
| 알림 중복 방지 | `notification_event.subscriber_id + archived_post_id` unique |

## 보류한 결정

- `ai_summary`의 “글당 current summary 최대 1개”는 PostgreSQL partial unique index로 강제하는 것이 가장 자연스럽다. H2 호환 schema 검증을 유지하기 위해 이번 V1 migration에서는 `version_no` unique와 entity/service 전이 규칙으로 시작한다.
- repository interface는 후속 작업에서 별도 구현했다. 상세 내용은 [Repository 구현 노트](repository-implementation)를 기준으로 확인한다.
- seed data는 schema와 repository query가 확정되는 다음 persistence 작업에서 추가한다.

## 검증 기준

- `.\gradlew.bat :apps:api:test`
- Flyway V1 migration 적용 성공
- Hibernate `ddl-auto=validate` 통과
- `DomainEntityMappingTests`에서 content/subscription/admin 핵심 엔티티 graph persist 성공
- review required 글의 publish 차단 domain guard 테스트 통과
