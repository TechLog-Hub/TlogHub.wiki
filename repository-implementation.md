# Repository 구현 노트

## 목적

이 문서는 `apps/api`의 1차 Spring Data JPA Repository 구현 기준과 검증 결과를 기록한다.
Repository는 API/서비스 구현 전에 persistence 조회 계약을 먼저 고정하기 위한 단계다.

## 참고 문서

- [백엔드 API 기술 스펙](tech-backend-api)
- [백엔드 구조와 언어 결정](decision-backend-structure-language)
- [도메인 엔티티 구현 노트](domain-entity-implementation)
- [핵심 ERD](erd-core-entities-relations)
- 하네스 Spring repository convention
- Spring Data JPA 공식 문서: repository interface, derived query, `@EntityGraph`, projection, modifying query 기준
- QueryDSL 공식 문서: `JPAQueryFactory`, constructor projection, offset/limit, 동적 조건 기준

## 구현 범위

- `content.repository`
  - `CompanyRepository`
  - `SourceBlogRepository`
  - `ArchivedPostRepository`
  - `ArchivedPostQueryRepository`
  - `ArchivedPostRepositoryImpl`
  - `ArchivedPostListQueryDto`
  - `ArchivedPostSearchCondition`
  - `JobCategoryRepository`
  - `TopicTagRepository`
  - `AiSummaryRepository`
  - `PostSourceOccurrenceRepository`
  - `CollectionRunRepository`
- `subscription.repository`
  - `SubscriberRepository`
  - `SubscriptionVerificationRequestRepository`
  - `CompanySubscriptionRepository`
  - `NotificationEventRepository`
- `admin.repository`
  - `AdminUserRepository`
  - `AdminAuditLogRepository`

## 구현 원칙

- Wiki 확정 구조에 따라 repository는 각 도메인 패키지의 `repository` 아래에 둔다.
- MVP에서는 별도 `infra` adapter를 만들지 않는다.
- 모든 repository는 `JpaRepository<Entity, Long>`을 상속한다.
- 단건 조회는 `Optional<Entity>`를 반환한다.
- 중복 검사는 `existsBy...` 메서드로 제공한다.
- 연관 엔티티 ID/slug 조회는 Spring Data 파서 의도를 명확히 하기 위해 `_` 구분자를 사용한다.
- 상세 조회처럼 N+1 가능성이 있는 조회는 `@EntityGraph`를 사용한다.
- `@EntityGraph`는 상세 조회에서도 기본적으로 `ManyToOne`, `OneToOne`까지만 우선 적용한다.
- 다중 collection은 Cartesian product 위험이 있으므로 global batch fetch 또는 2-step 조회로 처리한다.
- 공개 글 목록은 사용자 화면용 조회이므로 entity page 대신 QueryDSL projection을 사용한다.
- 공개 글 목록의 keyword는 MVP에서 제목 기준 token AND로 처리한다.
- 검색엔진 수준의 relevance, 요약 본문 검색, Elasticsearch 전환 경계는 후속 `search` 계층에서 처리한다.
- worker polling처럼 여러 인스턴스가 같은 row를 claim할 수 있는 조회는 pessimistic lock과 skip locked 정책을 함께 검토한다.
- 필터와 정렬이 함께 쓰이는 고빈도 조회는 migration과 entity annotation에 복합 인덱스를 함께 반영한다.
- Repository 상세 작성 기준은 하네스 `Spring Repository Design Convention`을 따른다.

## Persistence Context 기준

- T-Log API는 `open-in-view=false`를 유지한다.
- Controller/serializer에서 lazy association을 처음 접근하지 않는다.
- 외부 요청 ID는 service 계층에서 `findById` 또는 조건부 조회로 존재/권한을 확인한다.
- `getReferenceById`는 seed, 내부 batch, FK 연결 대상 존재가 이미 보장된 경우에만 제한적으로 사용한다.
- batch/worker에서 대량 entity를 처리할 때는 chunk 단위 `flush`/`clear`를 검토한다.

## N+1 대응 기준

MVP repository는 단순 단건/중복/상태 조회에는 파생 쿼리와 `@EntityGraph`를 사용한다.
공개 목록처럼 사용자 화면에 필요한 필드가 제한되고 필터 조합과 page/count 분리가 필요한 조회는 QueryDSL로 작성한다.

- 검색 조건이 3개 이상 조합된다.
- 기업/직군/태그 필터가 OR/AND 그룹으로 결합된다.
- page 목록에서 태그, 직군, 요약, 알림 여부 같은 보조 데이터를 함께 보여줘야 한다.
- collection fetch join으로 pagination이 깨질 위험이 있다.
- 정확한 count 비용이 커져 content query와 count query를 분리해야 한다.

선택 기준:

| 상황 | 전략 |
| --- | --- |
| 목록에서 기업/소스 같은 `ManyToOne` 일부 필드 필요 | projection |
| 상세에서 필요한 단일 연관 필요 | `@EntityGraph` 또는 fetch join |
| 목록에서 `ManyToMany` 태그/직군 목록 필요 | root page 조회 후 ID 기반 보조 조회 + in-memory join |
| 목록에서 댓글 수/알림 수 같은 집계 필요 | `GROUP BY root_id` aggregate query + in-memory join |
| 내부 처리에서 반복 lazy access 발생 | `hibernate.default_batch_fetch_size` 또는 `@BatchSize` |

`findAll()`은 운영 API에서 사용하지 않는다.
작은 코드 테이블도 `findByActiveTrueOrderBy...`처럼 조건과 정렬을 명시한다.

현재 기본 batch fetch 설정:

```yaml
spring:
  jpa:
    properties:
      hibernate:
        default_batch_fetch_size: 50
```

## 인덱스 기준

PR review에서 지적된 고빈도 조회 인덱스는 초기 schema에 반영했다.

| 조회 | 인덱스 |
| --- | --- |
| 공개 최신 글 목록 | `idx_archived_post_visibility_published (visibility_state, published_at, id)` |
| 기업 목록 | `idx_company_status_name_ko (status, name_ko)` |
| 알림 발송 대상 claim | `idx_notification_event_status_requested (status, requested_at)` |
| 관리자 감사 로그 target 조회 | `idx_admin_audit_log_target_created (target_type, target_id, created_at)` |

초기 schema가 아직 배포되지 않은 PR 단계라 별도 `V2` migration 대신 `V1__create_core_domain_tables.sql`을 수정했다.

## 주요 조회 계약

`ArchivedPostRepository`:

- 공개 상세: `findDetailedBySlugAndVisibilityState`
- 수집 중복 검사: `existsByCanonicalFingerprint`

`ArchivedPostQueryRepository`:

- 공개 글 목록/필터/제목 token AND 검색: `searchPublished`
- 반환 타입: `Page<ArchivedPostListQueryDto>`
- 기본 정렬: `publishedAt desc`, `id desc`
- 허용 정렬 필드: `id`, `title`, `publishedAt`
- count query는 content query와 분리한다.

`SubscriberRepository`:

- 이메일 조회/중복 검사
- manage token hash 조회

`CompanySubscriptionRepository`:

- 구독자와 기업 slug 기준 구독 관계 조회
- 구독자의 활성 기업 목록 조회
- 기업 구독 중복 검사

`NotificationEventRepository`:

- `subscriber + archived_post` 기준 중복 알림 검사
- 발송 대기 이벤트 조회

`AdminAuditLogRepository`:

- target 기준 감사 로그 조회
- admin user 기준 감사 로그 조회

## 테스트

추가한 repository test:

- `ContentRepositoryTests`
  - 기업/소스/글/직군/태그/요약/수집 이력 repository 조회 검증
  - 공개 글 목록 QueryDSL projection, token AND 검색, 기업/직군/태그 필터, sort whitelist 검증
- `SubscriptionRepositoryTests`
  - 구독자, 확인 요청, 기업 구독, 알림 이벤트 조회 검증
  - token hash와 중복 알림 조회 계약 검증
- `AdminRepositoryTests`
  - 관리자 계정 조회와 감사 로그 페이지 조회 검증

검증 명령:

```powershell
.\gradlew.bat :apps:api:test
npm run validate:repo
```

## 보류한 결정

- 공개 검색의 token AND, 필터 그룹 OR/AND 조합은 `search` 계층 구현 시 확정한다.
- seed data는 repository 계약이 고정된 다음 PR에서 추가한다.
- 대량 상태 변경용 `@Modifying` query는 실제 use case가 생길 때 추가한다.
- Elasticsearch relevance 검색은 Step 3에서 `search` adapter로 분리한다.

## 다음 작업

- seed data 추가
- 공개 최신 글 목록 API 구현
- 공개 상세 API 구현
- 구독 요청/확인 API 구현
- 관리자 소스/글 목록 API 구현
