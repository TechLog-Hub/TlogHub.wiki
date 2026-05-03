# Backend Tech Spec Hardening Plan v2

## 1. Second Review Result

2차 검토 기준은 1차 보강 문서가 실제 코드와 1:1로 맞는지, 그리고 운영/구현 착수에 필요한 결정이 충분히 닫혔는지다.

결론:

- 1차 보강으로 큰 설계 공백은 줄었다.
- 그러나 일부 API 계약이 실제 controller 구현과 달랐다.
- Spring Boot 운영 설정, Spring Batch 운영 복구, Elasticsearch 전환 조건은 더 명시해야 했다.
- README도 현재 API 서버 상태를 아직 샘플 API 골격으로 설명하고 있어 drift가 있었다.

## 2. Corrected Drift

| Area | Drift | Correction |
| --- | --- | --- |
| Public API | company/tag posts query가 `page`, `size`만 있는 것처럼 문서화됨 | 실제 구현 기준으로 `q`, company/job/tag 보조 필터 추가 |
| Public DTO | `FilterCatalogResponse`, `CompanyDetailResponse`, `TagDetailResponse`로 문서화됨 | 실제 DTO인 `FilterMetadataResponse`, `CompanyResponse`, `TagResponse`로 수정 |
| Subscription API | request는 `202`, delete는 `204`로 문서화됨 | 실제 controller 기준 `200` 응답으로 수정 |
| Admin Auth | logout은 `204`로 문서화됨 | 실제 void response 기준 `200 empty`로 수정 |
| Admin Post | `/summaries/regenerate`, `202`로 문서화됨 | 실제 `/summary/regenerate`, `200 AdminPostResponse`로 수정 |
| Search | ES provider가 token AND parity를 만족하는 것처럼 읽힐 수 있음 | 현재 ES는 `multi_match` 기반 preview이며 Step 3 전 token별 `must` 보정 필요하다고 명시 |
| Repository README | API가 샘플 큐레이션 골격이라고 설명 | Flyway/JPA 기반 API, Batch Worker, Search 추상화 상태로 갱신 |
| Architecture doc | `CurationController` 샘플 API를 런타임 경계로 설명 | `PublicPostController`, `BatchJobConfiguration` 기준으로 수정 |
| Web page spec | 구독 전체 해지 endpoint가 `DELETE /manage/{token}`으로 표기됨 | 실제 API는 `POST /api/v1/subscriptions/manage/unsubscribe` + `Authorization: Bearer <manageToken>`로 수정 |

## 3. Added Detail

### Backend API

- 공통 pagination contract.
- `ErrorResponse` schema와 `ErrorCode` HTTP status mapping.
- `/api/v1` versioning rule.
- `TechlogProperties` validation policy.
- Actuator health/info/metrics 노출 상태와 readiness/liveness 후속 조건.
- Flyway migration ownership rule.

### Batch Worker

- 현재 구현과 목표 hardening 차이.
- `JobLauncher` 현재 상태와 `JobOperator` 목표 상태.
- `requestedAt` job parameter의 현재 한계.
- 동시 실행 방지 미구현 상태.
- Admin job endpoint별 현재 응답과 책임.

### Search

- DB provider와 ES provider parity gap.
- ES production enablement 전 필수 수정 사항.
- Bulk indexing partial failure 기록 정책.
- physical index와 read/write alias 목표 전략.
- mapping 변경 시 versioned index 전환 절차.

## 4. Remaining Implementation Plan

### P0. Contract Parity

- API 문서와 controller mapping을 자동 검증할 수 있도록 OpenAPI 또는 controller slice test를 추가한다.
- 문서에 적힌 status code와 실제 응답 status가 달라지면 테스트가 실패하도록 한다.
- README의 현재 상태 섹션은 major backend change 후 같이 갱신한다.

### P1. Spring Boot Production Readiness

- `techlog.search.provider` allowed value validation을 추가한다.
- production profile에서 `techlog.subscription.expose-dev-tokens=true`면 startup fail 처리한다.
- Actuator liveness/readiness probe 설정을 infrastructure 문서와 application config에 반영한다.
- seed admin 계정 제거 또는 bootstrap admin 생성 절차를 확정한다.

### P1. Spring Batch Operations

- `JobExplorer` 또는 `JobOperator.getRunningExecutions()`로 같은 job 동시 실행을 차단한다.
- 실패 execution을 새 실행으로만 재시도하지 말고 `JobOperator.restart(executionId)`를 지원한다.
- job parameter에 `requestedBy`, `reason`, `sourceScope`, `retryOfExecutionId`를 추가한다.
- source 단위 transaction 경계를 분리해 하나의 source crash가 전체 수집 rollback으로 번지지 않게 한다.

### P2. Elasticsearch Enablement

- ES provider의 `q` 처리를 token별 `must` query로 변경해 DB provider 의미와 맞춘다.
- `q` 없음 정렬은 `publishedAt desc`, `q` 있음 정렬은 score 후 최신순으로 고정한다.
- full reindex를 pageable/chunk 기반으로 바꾸고 partial failure item을 기록한다.
- `techlog-posts-read`와 `techlog-posts-write` alias 전략을 구현한다.
- golden set fixture와 zero-result metric을 추가한다.

## 5. Completion Criteria

- 문서의 endpoint path, method, response status가 controller와 일치한다.
- DB provider와 ES provider의 의미 차이가 숨겨져 있지 않다.
- Batch Worker 운영자는 실행, 실패 조회, 재시작, 동시 실행 정책을 문서만 보고 판단할 수 있다.
- Production readiness 항목은 "현재 구현"과 "운영 전 필수 hardening"으로 구분된다.

