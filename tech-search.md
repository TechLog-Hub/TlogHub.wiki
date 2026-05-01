# Search Tech Spec

## 1. Background and Objective

검색 모듈은 공개 글 목록 API의 검색 저장소를 DB에서 Elasticsearch로 교체할 수 있게 만드는 경계다. 현재 기본 provider는 `database`이며, Step 3 전환을 위해 `PostSearchService` 인터페이스와 Elasticsearch indexer/search 구현을 함께 준비했다.

현재 구현 범위:

- `PostSearchService`: 공개 글 검색 추상화.
- `DatabasePostSearchService`: token AND, 필터 그룹 내 OR, 그룹 간 AND를 JPA Specification으로 처리.
- `ElasticsearchConfig`: `techlog.search.provider=elasticsearch`일 때 Java API Client 등록.
- `ElasticsearchPostIndexer`: published 글을 `techlog-posts-v1` index로 bulk reindex.
- `ElasticsearchPostSearchService`: 기존 공개 목록 계약을 유지하면서 ES 검색 결과 ID를 DB entity로 재조회.
- Mapping resource: `apps/api/src/main/resources/elasticsearch/techlog-posts-v1.json`.

향후 보완 범위:

- 한국어 analyzer 플러그인 검증.
- outbox/event 기반 incremental indexing.
- 검색어 로그, zero-result rate, golden set 평가.
- ES 장애 시 DB fallback 정책의 운영 토글화.

## 2. Module Structure

```text
content/application/
  PostSearchCriteria.java
  PostSearchService.java
  DatabasePostSearchService.java
search/
  config/ElasticsearchConfig.java
  application/
    PostSearchDocument.java
    ElasticsearchPostIndexer.java
    ElasticsearchPostSearchService.java
resources/elasticsearch/
  techlog-posts-v1.json
```

Boundary rules:

- Controller는 `PostSearchService`가 DB인지 ES인지 알지 않는다.
- ES 검색 결과는 `postId`만 신뢰하고 최종 응답 DTO는 DB entity에서 만든다.
- Public index에는 `visibilityState=published` 문서만 넣는다.
- Index mapping은 API DTO가 아니라 검색 품질에 필요한 최소 document shape를 기준으로 한다.

### 2.1 Provider Contract

`PostSearchService`는 public list API의 검색 저장소 경계다. 구현체가 DB인지 ES인지와 무관하게 아래 계약을 지켜야 한다.

| Contract | Rule |
| --- | --- |
| Input | `PostSearchCriteria(q, companySlugs, jobSlugs, tagSlugs)`와 Spring `Pageable` |
| Output | `Page<ArchivedPost>` |
| Visibility | `visibility_state=PUBLISHED`만 반환 |
| Sort | 기본은 `published_at desc`, 동률이면 `id desc` |
| Query semantics | 검색어 token AND, token은 title/summary/company/source/tag 중 하나에 매칭 |
| Filter semantics | 같은 그룹은 OR, 서로 다른 그룹은 AND |
| DTO creation | search service는 entity만 반환하고 public DTO 변환은 `PublicQueryService`가 담당 |
| Error | provider 장애는 domain error로 변환하고 controller 계약은 유지 |

### 2.2 DB Search Semantics

| Input | DB Provider Behavior |
| --- | --- |
| `q` empty | 최신순 published 목록 |
| `q="kafka lag"` | `kafka` token과 `lag` token을 모두 만족해야 함 |
| token field match | 각 token은 title, summary preview, company name, source name, tag slug/name 중 하나에 포함되면 통과 |
| `company=naver,kakao` | Naver 또는 Kakao |
| `job=backend&tag=kafka` | Backend 조건과 Kafka tag 조건을 동시에 만족 |
| unknown filter slug | 현재는 결과 없음 또는 validation error 중 API 정책으로 고정 필요. Public filters에서 제공된 slug 사용을 권장 |

DB provider는 Step 1/2의 기준 구현이다. ES provider는 이 의미를 깨지 않으면서 relevance ranking을 추가해야 한다.

### 2.3 Provider Parity Gaps

2차 검토 기준으로 DB provider와 ES provider는 같은 인터페이스를 구현하지만 운영 전환 가능 수준은 다르다.

| Behavior | DB Provider | Current ES Provider | Required Before ES Enablement |
| --- | --- | --- | --- |
| Visibility filter | `PUBLISHED` only | `visibilityState=published` filter | 유지 |
| Search token AND | whitespace token AND | `multi_match` on full query | token별 `must` query로 변경 |
| Field relevance | LIKE semantics | `title^3`, `summaryPreview^2` boost | golden set으로 boost 보정 |
| Same-group OR | JPA Specification | `terms` filter | 유지 |
| Cross-group AND | combined specification | bool filter accumulation | 유지 |
| Sort | repository/pageable 최신순 | ES relevance default when `q` exists | `q` 없음: `publishedAt desc`, `q` 있음: score then publishedAt |
| Total count | DB exact count | ES total hit value | approximate relation 처리 정책 추가 |
| Stale hit handling | 없음 | DB 재조회에서 누락된 id 제외 | stale document delete task 추가 |

따라서 `techlog.search.provider=elasticsearch`는 Step 3 검증 전 production default가 될 수 없다. Step 1/2 운영 기본값은 `database`다.

## 3. Runtime Flow

```mermaid
flowchart LR
  PublicPostController --> PublicQueryService
  PublicQueryService --> PostSearchService
  PostSearchService --> DatabasePostSearchService
  PostSearchService --> ElasticsearchPostSearchService
  ElasticsearchPostSearchService --> ElasticsearchClient
  ElasticsearchPostSearchService --> ArchivedPostRepository
  ElasticsearchPostIndexer --> ElasticsearchClient
  ElasticsearchPostIndexer --> ArchivedPostRepository
```

```mermaid
sequenceDiagram
  participant Admin as AdminJobController
  participant Job as AdminJobService
  participant Indexer as ElasticsearchPostIndexer
  participant DB as ArchivedPostRepository
  participant ES as Elasticsearch
  Admin->>Job: POST /api/v1/admin/jobs/search/reindex
  Job->>Indexer: reindexPublishedPosts()
  Indexer->>ES: ensure index techlog-posts-v1
  Indexer->>DB: find published posts
  Indexer->>ES: bulk index documents
  ES-->>Indexer: bulk response
  Indexer-->>Job: indexed count
  Job-->>Admin: completed
```

```mermaid
sequenceDiagram
  participant User as Public User
  participant API as GET /api/v1/public/posts
  participant Search as ElasticsearchPostSearchService
  participant ES as Elasticsearch
  participant DB as JPA
  User->>API: q=kafka lag&job=Backend
  API->>Search: PostSearchCriteria
  Search->>ES: bool query + filters
  ES-->>Search: hits with postId
  Search->>DB: findByIdIn(postIds)
  DB-->>Search: ArchivedPost entities
  Search-->>API: ordered Page<ArchivedPost>
  API-->>User: unchanged PageResponse
```

## 4. Configuration Contract

Default DB search:

- `techlog.search.provider=database`

Elasticsearch mode:

- `techlog.search.provider=elasticsearch`
- `techlog.elasticsearch.index-name=techlog-posts-v1`
- `techlog.elasticsearch.uris=http://localhost:9200`

Index fields:

- `postId`
- `slug`
- `title`
- `summaryPreview`
- `companySlug`
- `companyName`
- `sourceName`
- `jobCategories`
- `topicTags`
- `publishedAt`
- `visibilityState`

Current MVP failure policy:

- DB provider는 ES 없이 항상 동작한다.
- ES provider에서 ES 검색 실패 시 `EXTERNAL_PROVIDER_FAILED`를 반환한다.
- 최신순 DB 목록 fallback은 별도 운영 토글로 후속 구현한다.

## 5. Index Mapping and Analyzer Policy

현재 `techlog-posts-v1` mapping은 MVP 검색 전환을 위한 최소 field set이다.

| Field | Type | Search Role | Notes |
| --- | --- | --- | --- |
| `postId` | keyword/long equivalent | DB 재조회 key | ES 결과 정렬 후 DB entity로 재조회 |
| `slug` | keyword | detail URL reference | public DTO source of truth는 DB |
| `title` | text | primary relevance | boost 후보 |
| `summaryPreview` | text | semantic preview search | AI summary READY일 때 품질 향상 |
| `companySlug` | keyword | exact filter | group OR |
| `companyName` | text + keyword candidate | company name search/filter | analyzer 정책 보완 필요 |
| `sourceName` | text | source search | 기업 블로그명 검색 |
| `jobCategories` | keyword/text candidate | job filter/search | slug exact filter 우선 |
| `topicTags` | keyword/text candidate | tag filter/search | slug exact filter 우선 |
| `publishedAt` | date | latest sort | timezone UTC |
| `visibilityState` | keyword | safety filter | index에는 published만 넣어도 query에서 재확인 |

Analyzer policy:

- MVP mapping은 Elasticsearch 기본 analyzer 중심으로 시작한다.
- 한국어/영어 혼합 검색 품질은 별도 golden set으로 검증한다.
- 한국어 형태소 검색이 필요하면 Elasticsearch Nori analyzer 도입을 검토한다. 플러그인 설치/운영 부담이 있으므로 Step 3의 별도 결정으로 둔다.
- 태그, 직군, 기업 slug는 analyzer에 의존하지 않고 keyword exact filter로 처리한다.
- synonym dictionary는 검색 로그와 zero-result query를 모은 뒤 도입한다.

## 6. Reindex and Incremental Sync Lifecycle

| Trigger | Current MVP | Required Step 3 Hardening |
| --- | --- | --- |
| Initial deployment | admin API `POST /api/v1/admin/jobs/search/reindex` | pagination/chunked bulk reindex, dry-run, progress tracking |
| Post published | manual/full reindex | outbox event or domain event incremental index |
| Post hidden/blocked | manual/full reindex | delete or update ES document immediately |
| Classification changed | manual/full reindex | update document tags/job/company fields |
| Summary changed | manual/full reindex | update `summaryPreview` and searchable summary fields |
| Mapping changed | create new versioned index | alias switch: `techlog-posts-read` -> new index |

Bulk indexing policy:

- Bulk request는 published 글만 대상으로 한다.
- 하나의 bulk item 실패가 전체 API 서버를 중단시키면 안 된다.
- 현재 구현은 bulk response의 첫 실패 reason을 `EXTERNAL_PROVIDER_FAILED`로 반환한다.
- Step 3 hardening에서는 실패 item의 `postId`, operation type, reason을 admin job result 또는 failed job table에서 조회 가능해야 한다.
- 대량 데이터에서는 한 번에 500개 고정 조회가 아니라 pageable/chunk 기반으로 실행한다.

Alias migration policy:

| Name | Purpose | Current | Target |
| --- | --- | --- | --- |
| `techlog-posts-v1` | physical index | direct read/write | physical index |
| `techlog-posts-read` | public search read alias | not implemented | API search reads alias |
| `techlog-posts-write` | indexing write alias | not implemented | indexer writes alias |

Mapping 변경 절차:

1. `techlog-posts-v2` 같은 새 physical index를 만든다.
2. DB published 글을 새 index에 full reindex한다.
3. golden set과 count parity를 검증한다.
4. read alias를 새 index로 전환한다.
5. 이전 index는 rollback window 동안 보존한 뒤 삭제한다.

## 7. Failure and Fallback Matrix

| Scenario | DB Provider | ES Provider Current | Required Decision |
| --- | --- | --- | --- |
| ES down | 영향 없음 | search API가 `EXTERNAL_PROVIDER_FAILED` | `q` 없는 최신순은 DB fallback 허용 여부 결정 |
| ES timeout | 영향 없음 | provider error | timeout 설정과 사용자 오류 문구 정의 |
| Reindex partial failure | 해당 없음 | 실패 count 반환 후보 | failed items 저장 및 재시도 API |
| DB entity missing after ES hit | 해당 없음 | missing id 제외 | stale document delete task |
| Mapping incompatible | 해당 없음 | index creation/search failure | versioned index + alias migration |
| Analyzer quality low | LIKE 검색 수준 | relevance 저하 | golden set 기반 analyzer 개선 |

## 8. Search Quality Plan

검색 품질은 감각이 아니라 대표 질의 세트와 지표로 비교한다.

| Query | Expected Intent | Expected Signals |
| --- | --- | --- |
| `kafka lag` | 메시징 지연/운영 글 | Backend/Infra tag, Kafka topic, title/summary match |
| `spring batch retry` | Spring Batch 재시도 구현 | Backend job category, Spring/Scheduler tags |
| `react design system` | 프론트 디자인 시스템 | Frontend job category, Design System tag |
| `postgres index` | DB 성능/인덱스 | Backend/Database tags |
| `장애 회고` | incident/postmortem | Incident, SRE, Observability tags |

Core metrics:

- 검색 응답 시간 p50/p95.
- query별 결과 수와 zero-result rate.
- top 5 결과의 수동 relevance score.
- 검색어 + 필터 조합의 filter accuracy.
- DB provider와 ES provider의 결과 차이.

## 9. Extension and Migration Strategy

- Step 1과 Step 2는 DB provider를 기본으로 유지한다.
- Step 3 운영 전환 순서:
1. `techlog.search.provider=database` 상태에서 published 데이터 정합성을 검증한다.
2. Elasticsearch를 띄우고 `POST /api/v1/admin/jobs/search/reindex`로 초기 색인을 수행한다.
3. 대표 검색어 golden set으로 결과 품질을 비교한다.
4. `techlog.search.provider=elasticsearch`로 전환한다.
5. 장애 대응 정책을 정한 뒤 fallback 또는 사용자 오류 메시지를 확정한다.

## 10. Test and Handoff Matrix

| Area | Current Coverage | Required Next Coverage |
| --- | --- | --- |
| DB provider | public API integration | token AND, OR/AND filter matrix, unknown slug behavior |
| ES config | conditional bean implementation | Testcontainers Elasticsearch or mocked Java client |
| Mapping | JSON resource | mapping compatibility test and index creation test |
| Reindex | admin endpoint calls indexer | bulk partial failure, pagination, hidden post exclusion |
| Search relevance | implementation exists | golden set score comparison |
| Fallback | error policy documented | provider failure integration test |

## 11. Open Design Decisions

| Decision | Current MVP | Risk | Resolution Plan |
| --- | --- | --- | --- |
| Korean analyzer | default analyzer | 한국어 검색 recall 부족 | Nori analyzer 운영 가능성 검증 |
| DB fallback | not automatic | ES 장애 시 검색 UX 저하 | query 없는 최신순 fallback부터 단계 도입 |
| Incremental sync | full reindex/manual | 색인 freshness 저하 | outbox/event table 추가 |
| Index alias | direct index name | mapping 변경 시 downtime 위험 | `techlog-posts-read/write` alias 전략 도입 |
| Search logging | not implemented | 품질 개선 근거 부족 | query log table 또는 observability event 추가 |

## 12. Review Checklist

- Public API 응답 shape가 provider 변경 전후 동일하다.
- `q` 검색은 title, summaryPreview, companyName, sourceName, topicTags를 대상으로 한다.
- company/job/tag filter는 ES bool filter로 동시에 적용된다.
- DB provider는 token AND와 필터 조합을 JPA Specification으로 검증한다.
- Bulk indexing 실패 reason은 관리자 작업 실패에서 추적할 수 있게 확장 가능해야 한다.
- Index에는 hidden/blocked/draft 글이 들어가면 안 된다.

