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

## 구현 범위

- `content.repository`
  - `CompanyRepository`
  - `SourceBlogRepository`
  - `ArchivedPostRepository`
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
- 복잡한 검색, token AND 검색, Elasticsearch 전환 경계는 후속 `search` 계층에서 처리한다.

## 주요 조회 계약

`ArchivedPostRepository`:

- 공개 상세: `findDetailedBySlugAndVisibilityState`
- 최신 공개 목록: `findByVisibilityStateOrderByPublishedAtDesc`
- 기업별 목록: `findByCompany_SlugAndVisibilityStateOrderByPublishedAtDesc`
- 직군별 목록: `findDistinctByJobCategories_CodeAndVisibilityStateOrderByPublishedAtDesc`
- 태그별 목록: `findDistinctByTopicTags_SlugAndVisibilityStateOrderByPublishedAtDesc`
- 수집 중복 검사: `existsByCanonicalFingerprint`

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
  - 공개 글 목록, 기업/직군/태그 필터 파생 쿼리 검증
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
- Querydsl, Specification, custom repository는 MVP 검색 복잡도가 올라갈 때 도입한다.

## 다음 작업

- seed data 추가
- 공개 최신 글 목록 API 구현
- 공개 상세 API 구현
- 구독 요청/확인 API 구현
- 관리자 소스/글 목록 API 구현
