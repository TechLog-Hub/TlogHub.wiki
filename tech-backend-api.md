# Backend API Tech Spec

## 1. Background and Objective

Techlog Hub API 서버는 기업 기술 블로그 아카이브의 공개 조회, 이메일 구독, 관리자 운영을 제공하는 Spring Boot 3.5 기반 백엔드다. 기존 샘플 API인 `/api/v1/curated-posts`는 제거 대상이며, 실제 repo에는 `apps/api`를 Java 21 기반으로 복원한다.

MVP 목표 구현 범위:

- 공개 조회 API: 최신 글 목록, 상세, 필터, 기업/태그 목록과 고정 필터 글 목록.
- 구독 API: 이메일 구독 요청, 확인 토큰 검증, Authorization bearer manage token 기반 기업 추가/삭제/해지.
- 관리자 API: 로그인/로그아웃/me, 소스 등록/리뷰, 글 목록/상세/게시상태/분류/요약 재생성 요청, 실패 작업 조회, 배치 실행 요청.
- Persistence: PostgreSQL 대상 Flyway DDL, H2 테스트 프로필, seed 기업/소스/글/요약/관리자 계정.

현재 구현 상태:

- `apps/api` Spring Boot 3.5.9 애플리케이션 골격.
- JPA/Flyway/PostgreSQL dependency와 H2 test profile.
- ERD 기준 1차 domain entity와 Flyway V1 schema.
- `BaseEntity` 기반 audit/version 필드.
- `DomainEntityMappingTests`를 통한 Flyway schema와 JPA mapping 검증.
- content/subscription/admin 1차 Spring Data JPA repository interface.
- `ContentRepositoryTests`, `SubscriptionRepositoryTests`, `AdminRepositoryTests`를 통한 repository query 검증.
- 공개 조회 API 1차 vertical slice.
- `GET /api/v1/public/posts`, `GET /api/v1/public/posts/{slug}`, `GET /api/v1/public/filters`.
- 공통 page response와 error response 기반.

향후 보완 범위:

- 공개 기업/태그 탐색 API, subscription/admin API 실제 구현.
- seed 기업/소스/글/요약/관리자 계정.
- 관리자 API의 상세 검색 조건과 권한 모델 고도화.
- 이메일 발송 provider 연결.
- 중복 후보 조회의 near-duplicate 알고리즘.
- `springdoc-openapi` 기반 Swagger/OpenAPI 문서화.
- Elasticsearch provider 구현.

## 2. Module Structure

```text
apps/api/src/main/java/com/techloghub/api/
  common/
    config/TechlogProperties.java
    domain/BaseEntity.java
    dto/PageResponse.java
    error/
    util/
  content/
    domain/
    repository/
    application/
  search/
    application/PostSearchService.java
    application/PostSearchCriteria.java
    application/DatabasePostSearchService.java
  publicapi/
    api/
    docs/
    application/PublicQueryService.java
    dto/
  subscription/
    api/
    application/SubscriptionService.java
    domain/
    dto/
    repository/
  admin/
    api/
    application/
    domain/
    dto/
    repository/
  worker/
```

Boundary rules:

- `publicapi`는 공개 DTO만 반환하며 JPA entity를 직접 노출하지 않는다.
- `publicapi.docs`는 Swagger `*ApiDocs` interface를 둔다.
- `subscription`은 이메일과 token hash를 소유한다. manage token 원문은 저장하지 않고 응답에도 반환하지 않는다.
- `admin`은 `AdminAuthenticationService.requireAdmin()`으로 Bearer token을 검증한다.
- `content`는 핵심 도메인 entity와 repository를 소유한다.
- `search`는 DB 검색과 Elasticsearch 검색 교체 경계다. MVP에서는 DB 검색 구현만 포함한다.
- `curation`은 과거 샘플 API 잔재이므로 실제 반영 구조에서 제거한다.
- `PageResponse`처럼 여러 API 그룹이 함께 쓰는 DTO는 `common.dto`에 둔다.

### 2.1 API Contract Matrix

공개 API는 프론트 화면 구성을 위한 읽기 모델만 제공한다. 원문 전체 본문, 내부 processing state, token hash, 관리자 메모는 응답하지 않는다.

| API | Auth | 주요 Query/Body | Success | Error | 책임 |
| --- | --- | --- | --- | --- | --- |
| `GET /api/v1/public/posts` | none | `q`, `company`, `job`, `tag`, `page`, `size` | `200 PageResponse<PostListItemResponse>` | `400` invalid page/size/filter | 메인 최신 글, 검색, 필터 조합 목록 |
| `GET /api/v1/public/posts/{slug}` | none | path `slug` | `200 PostDetailResponse` | `404` not found or unpublished | 상세 화면 요약/원문 링크/분류 표시 |
| `GET /api/v1/public/filters` | none | none | `200 FilterMetadataResponse` | none expected | 메인 필터 drawer/sidebar 초기화 |
| `GET /api/v1/public/companies` | none | none | `200 List<CompanyResponse>` | none expected | 기업 탐색 화면 |
| `GET /api/v1/public/companies/{companySlug}` | none | path `companySlug` | `200 CompanyResponse` | `404` unknown company | 기업 상세 헤더 |
| `GET /api/v1/public/companies/{companySlug}/posts` | none | `q`, `job`, `tag`, `page`, `size` | `200 PageResponse<PostListItemResponse>` | `404` unknown company | 기업별 글 목록 |
| `GET /api/v1/public/tags` | none | none | `200 List<TagResponse>` | none expected | 태그 탐색 |
| `GET /api/v1/public/tags/{tagSlug}` | none | path `tagSlug` | `200 TagResponse` | `404` unknown tag | 태그 상세 헤더 |
| `GET /api/v1/public/tags/{tagSlug}/posts` | none | `q`, `company`, `job`, `page`, `size` | `200 PageResponse<PostListItemResponse>` | `404` unknown tag | 태그별 글 목록 |

구독 API는 이메일 기반 double opt-in을 전제로 한다. MVP에서는 이메일 발송 provider가 없으므로 local/test 환경에서만 verification token을 응답에 포함할 수 있다.

| API | Auth | 주요 Query/Body | Success | Error | 보안 정책 |
| --- | --- | --- | --- | --- | --- |
| `POST /api/v1/subscriptions/requests` | none | `email`, `companySlugs` | `200 SubscriptionRequestResponse` | `400` invalid email/company | 이메일 마스킹, token 원문은 local/test 외 응답 금지 |
| `POST /api/v1/subscriptions/verify` | none | `token` | `200 SubscriptionVerifyResponse` | `400` invalid/expired/used token | token hash 비교 후 즉시 사용 처리 |
| `GET /api/v1/subscriptions/manage` | `Authorization: Bearer <manageToken>` | header token | `200 SubscriptionManageResponse` | `401/404` missing/invalid token | manage token은 URL과 화면 표시 데이터로 반환하지 않음 |
| `POST /api/v1/subscriptions/manage/companies` | `Authorization: Bearer <manageToken>` | `companySlugs` | `200 SubscriptionManageResponse` | `400/401/404` invalid company/token | active subscriber만 변경 가능 |
| `DELETE /api/v1/subscriptions/manage/companies/{companySlug}` | `Authorization: Bearer <manageToken>` | path company | `200 SubscriptionManageResponse` | `401/404` invalid token/company | 삭제 후 남은 구독 기업 목록 반환 |
| `POST /api/v1/subscriptions/manage/unsubscribe` | `Authorization: Bearer <manageToken>` | none | `200 SubscriptionManageResponse` | `401/404` invalid token | subscriber 상태를 `UNSUBSCRIBED`로 전환 |

관리자 API는 `Authorization: Bearer <accessToken>`을 사용한다. 현재 MVP 인증 구현은 full Spring Security filter chain이 아니라 `HandlerInterceptor`가 `/api/v1/admin/**`에서 token을 공통 검증하는 방식이다. 로그인은 interceptor 대상에서 제외한다. 로그인 성공/실패/잠금과 모든 상태 변경은 `admin_audit_log` 기록 대상이며, 실패 작업 재실행은 실제 batch/search 작업과 연결된다.

| API Group | Auth | Success | 핵심 책임 | Audit |
| --- | --- | --- | --- | --- |
| `/api/v1/admin/auth/login` | none | `200 AdminLoginResponse` | admin 계정 로그인, session token 발급, 실패 횟수 제한 | yes |
| `/api/v1/admin/auth/logout`, `/me` | bearer | `200 empty`, `200 AdminMeResponse` | session 폐기, 현재 관리자 확인 | logout yes |
| `/api/v1/admin/sources` | bearer | `200 PageResponse<AdminSourceListItemResponse>` | source 목록 조회 | no |
| `/api/v1/admin/sources/{sourceId}/review` | bearer | `200 AdminSourceResponse` | 승인, 일시정지, 거절 | yes |
| `/api/v1/admin/posts`, `/posts/{id}` | bearer | `200 PageResponse<AdminPostListItemResponse>`, `200 AdminPostDetailResponse` | 운영자용 글 목록/상세 | no |
| `/api/v1/admin/posts/{id}/visibility` | bearer | `200` | 게시/숨김/차단 | yes |
| `/api/v1/admin/posts/{id}/classification` | bearer | `200` | 직군/태그 수동 보정 | yes |
| `/api/v1/admin/posts/{postId}/summary/regenerate` | bearer | `200 AdminPostResponse` | 요약 재생성 요청 | yes |
| `/api/v1/admin/jobs/*` | bearer | `200 AdminJobRunResponse` | 실패 작업 조회, 수집/요약/색인 실행 | yes |

### 2.2 Persistence Ownership

| Table | Entity | Owner Package | 외부 노출 | 변경 주체 |
| --- | --- | --- | --- | --- |
| `company` | `Company` | `content` | public/admin | seed, admin, migration |
| `source_blog` | `SourceBlog` | `content` | admin/public company detail 일부 | admin, collection |
| `archived_post` | `ArchivedPost` | `content` | public/admin/search | collection, classification, admin |
| `post_source_occurrence` | `PostSourceOccurrence` | `content` | admin duplicate context | collection |
| `job_category` | `JobCategory` | `content` | public/admin | seed, admin |
| `topic_tag` | `TopicTag` | `content` | public/admin | seed, admin |
| `ai_summary` | `AiSummary` | `content` | public detail summary 일부 | summary worker, admin request |
| `subscriber` | `Subscriber` | `subscription` | subscription manage masked | subscription |
| `company_subscription` | `CompanySubscription` | `subscription` | subscription manage | subscription |
| `notification_event` | `NotificationEvent` | `subscription` | admin/job status | notification worker |
| `admin_user` | `AdminUser` | `admin` | admin auth only | seed, admin |
| `admin_audit_log` | `AdminAuditLog` | `admin` | admin audit | admin services |

### 2.3 State Transition Policy

`source_blog.status`:

| From | To | Trigger | Rule |
| --- | --- | --- | --- |
| `PROPOSED` | `APPROVED` | admin review | 수집 대상이 된다. feed URL이 필수다. |
| `PROPOSED` | `REJECTED` | admin review | 수집 대상에서 제외한다. reason/admin note를 남긴다. |
| `APPROVED` | `PAUSED` | admin review or repeated failure | 수집을 중단하지만 데이터는 유지한다. |
| `PAUSED` | `APPROVED` | admin review | 다음 batch부터 다시 수집한다. |
| `REJECTED` | `PROPOSED` | admin 재등록 | 기존 rejected를 직접 되살리기보다 새 검토 흐름으로 보낸다. |

`archived_post.processing_state`와 `visibility_state`는 분리한다. 수집/요약 실패는 공개 상태를 직접 변경하지 않는다.

| State | Trigger | Next | User Impact |
| --- | --- | --- | --- |
| `COLLECTED` | feed 수집 성공 | `CLASSIFIED`, `REVIEW_REQUIRED` | 아직 공개 전일 수 있다. |
| `CLASSIFIED` | rule 분류 성공 | `PUBLISHED` 후보 | 대표 기업, 직군/태그 연결 완료 |
| `REVIEW_REQUIRED` | near duplicate, 필수값 부족 | admin 보정 후 `CLASSIFIED` | 공개 목록에서 제외 |
| `PUBLISHED` | admin or auto publish | `HIDDEN`, `BLOCKED` | 공개 API 노출 |
| `HIDDEN` | admin hide | `PUBLISHED`, `BLOCKED` | 공개 API 제외 |
| `BLOCKED` | admin block | terminal by policy | 공개 API 제외, 재게시에는 명시적 운영 결정 필요 |

`subscriber.status`:

| From | To | Trigger | Rule |
| --- | --- | --- | --- |
| none | `PENDING_VERIFICATION` | subscription request | verify token hash 저장 |
| `PENDING_VERIFICATION` | `ACTIVE` | valid verify token | manage token hash 발급 |
| `ACTIVE` | `ACTIVE` | duplicate request | active를 pending으로 낮추지 않는다. 기업 구독만 upsert한다. |
| `ACTIVE` | `UNSUBSCRIBED` | unsubscribe | 알림 후보 생성 대상에서 제외 |
| `UNSUBSCRIBED` | `PENDING_VERIFICATION` | re-subscribe | 재확인 필요 |

### 2.4 Transaction, Validation, and Security Policy

- Public `GET` service method는 `readOnly=true` transaction을 기본으로 한다.
- Subscription/admin 상태 변경은 service 단위 write transaction으로 묶는다.
- Schema의 단일 진실 원천은 Flyway migration이다. 운영에서는 `spring.jpa.hibernate.ddl-auto=validate`만 허용한다.
- 요청 검증은 controller DTO의 Bean Validation과 service-level existence check를 함께 사용한다.
- Swagger 문서는 [API 문서화 기준](api-documentation-convention)을 따른다.
- 새 API는 같은 PR에서 docs interface, DTO schema, success example, endpoint별 error group을 함께 작성한다.
- Token은 원문 저장 금지, SHA-256 hash 저장을 MVP 기준으로 사용한다. 운영 전에는 application secret/pepper 또는 HMAC 기반 token hash로 강화한다.
- `techlog.subscription.expose-dev-tokens=true`는 local/test 전용이다. production profile에서는 허용하지 않는다.
- Admin password seed는 개발 편의 계정이다. production seed 제거, 초기 관리자 생성 절차, password rotation 문서가 필요하다.

### 2.5 Response, Error, and Pagination Contract

`PageResponse<T>`는 목록 API의 공통 응답이다. public 목록 기본값은 `page=0`, `size=24`, 최대 `100`이다. admin 글 목록 기본값은 `page=0`, `size=50`, 최대 `200`이다.

| Field | Rule |
| --- | --- |
| `page` | 0-based page number |
| `size` | 요청 size. controller validation으로 상한 제한 |
| `totalElements` | 검색 provider가 제공한 총 결과 수 |
| `totalPages` | `totalElements / size` 기준 |
| `items` | DTO 목록. entity 직접 노출 금지 |

공통 오류 응답은 `ErrorResponse`를 사용한다.

| Field | Example | Rule |
| --- | --- | --- |
| `code` | `INVALID_REQUEST` | `ErrorCode.code()` 값. 프론트 분기 기준 |
| `message` | `요청 값이 올바르지 않습니다.` | 사용자/운영자가 이해할 수 있는 짧은 메시지 |
| `errors` | `[{ "field": "page", "reason": "Integer 형식으로 입력해 주세요." }]` | validation/binding field별 메시지. 값이 없으면 생략 |
| `traceId` | `optional` | MDC의 `traceId` 또는 `requestId`. 값이 없으면 생략 |

HTTP status mapping:

| ErrorCode | HTTP | Usage |
| --- | --- | --- |
| `INVALID_REQUEST` | 400 | validation 실패, binding 실패, 잘못된 enum/path/query, malformed JSON |
| `RESOURCE_NOT_FOUND` | 404 | domain code가 필요 없는 공통 not found |
| `PUBLIC_POST_NOT_FOUND` | 404 | 공개되지 않은 글 또는 없는 공개 글 |
| `UNAUTHORIZED` | 401 | 관리자 Bearer token 없음 또는 invalid |
| `FORBIDDEN` | 403 | 향후 RBAC에서 권한 부족 |
| `CONFLICT` | 409 | 현재 상태에서 실행할 수 없는 변경 또는 batch launch 실패 |
| `METHOD_NOT_ALLOWED` | 405 | HTTP method 불일치 |
| `UNSUPPORTED_MEDIA_TYPE` | 415 | request content type 불일치 |
| `TOO_MANY_REQUESTS` | 429 | rate limit |
| `EXTERNAL_SERVICE_UNAVAILABLE` | 503 | OpenAI, Elasticsearch 등 외부 provider 실패 |
| `INTERNAL_ERROR` | 500 | 예상하지 못한 서버 오류 |

노출 금지:

- exception class name
- stack trace
- SQL, table, column, query
- token, password, secret, full email, phone number
- upstream raw error body
- fallback `Exception#getMessage()`

공통 utility는 `common.util`에 둔다. 현재 구현 범위는 문자열 정규화, collection helper, enum parser, URL 정규화, slug 검증/생성, SHA-256/HMAC, masking, cache key 생성이다. 특정 도메인 정책이 들어가는 helper는 `common.util`에 두지 않고 해당 feature package에 둔다.

API versioning:

- 현재 public/admin/subscription API는 `/api/v1` prefix를 고정한다.
- breaking change는 `/api/v2`로 분리한다.
- 같은 v1 안에서는 필드 추가는 허용하되 필드 제거, 타입 변경, 의미 변경은 금지한다.

## 3. Runtime Flow

```mermaid
flowchart LR
  Web[Next.js Web] --> PublicPostController
  Web --> PublicTaxonomyController
  Web --> SubscriptionController
  AdminUI[Admin UI] --> AdminAuthController
  AdminUI --> AdminSourceController
  AdminUI --> AdminPostController
  AdminUI --> AdminJobController
  PublicPostController --> PublicQueryService
  PublicTaxonomyController --> PublicQueryService
  PublicQueryService --> PostSearchService
  PostSearchService --> ArchivedPostRepository
  SubscriptionController --> SubscriptionService
  SubscriptionService --> SubscriberRepository
  SubscriptionService --> CompanySubscriptionRepository
  AdminPostController --> AdminPostService
  AdminSourceController --> AdminSourceService
  AdminJobController --> AdminJobService
  AdminJobService --> BatchJobLauncherService
```

```mermaid
sequenceDiagram
  participant User as Public User
  participant API as PublicPostController
  participant Query as PublicQueryService
  participant Search as PostSearchService
  participant DB as JPA/Flyway DB
  User->>API: GET /api/v1/public/posts?q=Kafka&company=naver
  API->>Query: searchPosts(q, company, job, tag, page, size)
  Query->>Search: search(PostSearchCriteria, Pageable)
  Search->>DB: published + token AND + group filters
  DB-->>Search: Page<ArchivedPost>
  Search-->>Query: Page<ArchivedPost>
  Query-->>API: PageResponse<PostListItemResponse>
  API-->>User: 200 OK
```

```mermaid
sequenceDiagram
  participant User as Subscriber
  participant API as SubscriptionController
  participant Service as SubscriptionService
  participant DB as Subscriber/CompanySubscription
  User->>API: POST /api/v1/subscriptions/requests
  API->>Service: request(email, companySlugs)
  Service->>DB: upsert subscriber with verify token hash
  Service->>DB: upsert company subscriptions
  API-->>User: maskedEmail, requestAccepted
  User->>API: POST /api/v1/subscriptions/verify
  Service->>DB: find verifyTokenHash and activate
  API-->>User: status=active, manageLinkSent=true
```

## 4. Configuration Contract

Production default:

- `spring.datasource.url=${SPRING_DATASOURCE_URL:jdbc:postgresql://localhost:5432/techlog_hub}`
- `spring.datasource.username=${SPRING_DATASOURCE_USERNAME:techlog}`
- `spring.datasource.password=${SPRING_DATASOURCE_PASSWORD:techlog}`
- `spring.jpa.hibernate.ddl-auto=validate`
- `spring.flyway.enabled=true`
- `spring.batch.job.enabled=false`
- `spring.batch.jdbc.initialize-schema=never`
- `techlog.search.provider=database`
- `techlog.ai.enabled=false`
- `management.endpoints.web.exposure.include=health,info,metrics`

Test profile:

- `application-test.yml` uses H2 PostgreSQL compatibility mode.
- Flyway migrations run in tests.
- Spring Batch metadata table도 Flyway `V3__create_spring_batch_schema.sql`로 생성한다.
- `techlog.subscription.expose-dev-tokens=true` so verification API flow can be tested without email delivery.

Local seed admin:

- Email: `admin@techloghub.local`
- Password: `admin1234`
- This account is seed-only and must be changed or removed for production.

### 4.1 Configuration Validation and Runtime Readiness

`TechlogProperties` is bound from the `techlog.*` namespace and uses `@Validated`. The spec follows Spring Boot's configuration properties validation model: invalid required values should fail fast during application startup rather than failing during a request.

| Property Group | Validation | Production Rule |
| --- | --- | --- |
| `techlog.subscription.*` | duration and boolean defaults | `expose-dev-tokens=false` must be enforced in production |
| `techlog.ai.*` | endpoint/model/prompt non-blank, token/input limits positive | `OPENAI_API_KEY` required only when `techlog.ai.enabled=true` |
| `techlog.batch.*` | cron non-blank, summary limit >= 1 | scheduler remains off unless explicitly enabled |
| `techlog.search.provider` | non-blank | allowed values should be restricted to `database` or `elasticsearch` in hardening |
| `techlog.elasticsearch.*` | index name non-blank, URI list configured | required only when ES provider is enabled |

Actuator readiness:

- Current implementation exposes `health`, `info`, and `metrics`.
- Production deployment should use `/actuator/health` for basic health.
- Kubernetes-style liveness/readiness probes require an explicit follow-up configuration such as health probes and readiness groups before claiming production readiness.
- Metrics naming and dashboard ownership are not finalized; they belong to infrastructure hardening, not public API behavior.

Flyway policy:

- Flyway migrations run on application startup.
- Spring Batch metadata tables are migration-owned, not auto-created by Spring Batch.
- Any new JPA entity field must be paired with a Flyway migration in the same change.

## 5. Extension and Migration Strategy

- API response shape should remain stable while search provider changes from DB to Elasticsearch.
- Email verification currently returns dev token only in test/local debug mode. Production should connect an email sender and keep token delivery out of JSON responses.
- Admin auth is a lightweight DB session token model. If full RBAC, refresh token, or OAuth is needed, introduce Spring Security in a dedicated migration rather than mixing partial filters into controllers.
- All schema changes must be Flyway migrations. Do not use Hibernate auto DDL outside tests.

## 6. Test and Handoff Matrix

| Area | Current Coverage | Required Next Coverage |
| --- | --- | --- |
| Public API | integration test for list/search/filter/detail seed flow | controller slice test for invalid query, pagination bounds, unpublished detail not found |
| Subscription | request and verify happy path | token expiry, used token, invalid token, active duplicate request, unsubscribe, company add/delete |
| Admin Auth | login happy path | wrong password, expired session, logout invalidation, audit side effect |
| Admin Content | endpoint implementation exists | visibility transition, classification overwrite, duplicate candidate, summary regenerate request |
| Persistence | Flyway migration + H2 compatibility test | PostgreSQL Testcontainers, unique constraint/idempotency, migration repeatability |
| Security | token hash not exposed in DTO, admin session token hash only stored | production profile guard for dev token exposure, password policy, admin RBAC decision |
| Search Contract | DB provider through public API | provider parity test between DB and ES fixture once ES is enabled |

## 7. Open Design Decisions

| Decision | Current MVP | Risk | Resolution Plan |
| --- | --- | --- | --- |
| Admin security stack | lightweight bearer session | 직접 구현 보안 로직이 커질 수 있음 | RBAC/refresh/OAuth 필요 시 Spring Security migration 작성 |
| Email delivery | not connected | 구독 UX가 production 수준이 아님 | provider 선정 후 sender module과 retry/outbox 추가 |
| Near duplicate | placeholder review model | 같은 글 변형이 공개될 수 있음 | fingerprint 외 title/url similarity 후보 테이블 추가 |
| OpenAPI | springdoc-openapi 구현 전 | 프론트 계약 drift 가능 | docs interface, DTO schema, error example 추가 |
| Production seed admin | dev seed | 보안 사고 위험 | 운영 bootstrap 절차와 seed 제거 migration 준비 |

## 8. Review Checklist

- `.\gradlew.bat :apps:api:test` passes from the repository root.
- New entity fields have matching Flyway columns.
- Public DTOs do not expose internal token hashes, admin session hashes, or original full text.
- Subscription manage responses mask email and never return manage token.
- Manage token must be sent through the `Authorization: Bearer <token>` header, not URL path or query string.
- 관리자 변경 API records `admin_audit_log` for state-changing operations.
- Search filters preserve token AND, same-group OR, cross-group AND semantics.

