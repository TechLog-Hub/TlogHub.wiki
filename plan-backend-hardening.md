# Backend Tech Spec Hardening Plan

## 1. Review Result

이번 1차 검토 기준은 "다른 개발자가 추가 질문 없이 API 서버, Batch Worker, Elasticsearch 전환 작업을 착수할 수 있는가"다.

결론:

- 기존 문서는 모듈 경계와 큰 흐름은 맞다.
- 구현된 코드와 문서의 방향도 대체로 일치한다.
- 다만 실제 개발 착수 기준으로는 API 계약, 상태 전이, 배치 실패 복구, AI 요약 계약, 검색 운영 전환 기준이 부족했다.
- 따라서 이번 보정에서는 기존 3개 테크스팩에 운영 정책, 테스트 기준, 미결정 사항, 후속 작업을 추가한다.

## 2. Gap Analysis

| Area | Gap | Impact | Applied Fix |
| --- | --- | --- | --- |
| Backend API | endpoint별 auth, success/error, DTO 책임이 부족함 | 프론트/API 병렬 개발 시 계약 drift 가능 | API contract matrix 추가 |
| Backend API | source/post/subscriber 상태 전이가 불명확함 | 관리자 기능과 batch worker가 상태를 다르게 해석할 위험 | 상태 전이 정책 추가 |
| Backend API | transaction/security/token 정책이 부족함 | 운영 전환 시 보안 판단 누락 | transaction, validation, security policy 추가 |
| Batch Worker | step별 input/output/idempotency가 부족함 | 수집/요약/알림 중복 생성 위험 | job and step contract 추가 |
| Batch Worker | Spring Batch restart/retry 정책이 부족함 | 실패 작업 복구 방식이 불명확 | repository/restart policy 추가 |
| Batch Worker | AI 요약 비용/스키마/실패 노출 정책이 부족함 | 비용 증가와 사용자 노출 정책 혼선 | AI summary contract 추가 |
| Search | provider contract와 DB/ES 의미 일치 기준이 부족함 | ES 전환 시 API 의미가 바뀔 수 있음 | provider contract와 DB semantics 추가 |
| Search | mapping/analyzer/reindex 운영 기준이 부족함 | 검색 품질과 장애 대응 판단 어려움 | mapping, reindex, failure matrix 추가 |
| Search | 품질 검증 기준이 부족함 | 감각 기반 검색 개선이 될 위험 | golden set과 metrics 추가 |

## 3. Applied Documentation Changes

### DOC-API-1. Backend API Tech Spec

Changed document:

- `docs/spec/tech/backend-api/tech-search`

Added:

- 공개/구독/관리자 API contract matrix.
- table/entity ownership matrix.
- `source_blog`, `archived_post`, `subscriber` 상태 전이 정책.
- transaction, validation, security policy.
- 테스트/핸드오프 매트릭스.
- production 전환 전 미결정 사항.

Acceptance criteria:

- 프론트 개발자는 public/subscription API 응답 책임을 문서만 보고 이해할 수 있다.
- 백엔드 개발자는 상태 변경 API가 어떤 상태 전이를 허용하는지 문서만 보고 구현할 수 있다.
- 보안/운영자는 token, seed admin, migration 정책의 MVP 한계를 확인할 수 있다.

### DOC-BW-1. Batch Worker Tech Spec

Changed document:

- `docs/spec/tech/batch-worker/tech-search`

Added:

- job/step별 input, output, idempotency key, failure policy.
- Spring Batch metadata, restart, retry, skip, concurrency policy.
- collection normalization and duplicate handling rules.
- AI summary input/output/persistence/failure/cost control contract.
- observability and failure matrix.
- 테스트/핸드오프 매트릭스.

Acceptance criteria:

- worker 개발자는 각 step의 책임과 중복 방지 기준을 문서만 보고 구현할 수 있다.
- 운영자는 실패가 재시도 대상인지 review 대상인지 판단할 수 있다.
- AI 요약 실패가 공개 글 상태에 영향을 주지 않는다는 정책이 명확하다.

### DOC-SEARCH-1. Search Tech Spec

Changed document:

- `docs/spec/tech/search/tech-search`

Added:

- `PostSearchService` provider contract.
- DB 검색 token/filter semantics.
- ES mapping field별 역할과 analyzer 정책.
- full reindex와 incremental sync lifecycle.
- failure/fallback matrix.
- golden set 기반 검색 품질 검증 계획.
- 테스트/핸드오프 매트릭스.

Acceptance criteria:

- ES 전환 시 public API 응답 shape와 filter semantics가 유지된다.
- 검색 품질은 golden set과 metric으로 비교 가능하다.
- reindex와 장애 대응의 현재 MVP 한계와 후속 방향이 명확하다.

## 4. Follow-up Implementation Plan

### P0. 구현과 문서 불일치 방지

- `.\gradlew.bat :apps:api:test`를 API 코드 변경 후 필수 실행한다.
- Flyway migration과 JPA entity field가 항상 같은 PR에서 변경되도록 한다.
- public DTO에는 token hash, admin metadata, internal processing failure reason을 노출하지 않는다.

### P1. API 서버 hardening

- Admin auth 실패/로그아웃/session invalidation 테스트 추가.
- Subscription token 만료/사용됨/invalid token 테스트 추가.
- Public API invalid query/page/unknown filter 정책 확정 및 테스트 추가.
- Production profile에서 `techlog.subscription.expose-dev-tokens=true`가 켜지면 fail-fast 처리.
- seed admin 제거 또는 production bootstrap 절차 문서화.

### P1. Batch Worker hardening

- `JobExplorer` 기반 동일 job 동시 실행 방지.
- `JobOperator` 기반 failed execution restart API 추가.
- Feed parsing fixture 테스트 추가.
- AI structured output parse 실패, retry limit, max input truncation 테스트 추가.
- Notification candidate idempotency 테스트 추가.

### P2. Search hardening

- ES Testcontainers 또는 Java client mock 기반 index/search 테스트 추가.
- Bulk reindex pagination과 partial failure 저장 추가.
- Search golden set fixture 작성.
- `q` 없는 최신순 요청의 DB fallback 여부 확정.
- Index alias 전략 문서화 및 구현.

## 5. Remaining Decisions

| Decision | Owner | Due Step | Default If Undecided |
| --- | --- | --- | --- |
| Email provider | Backend | API Step 1 production hardening | notification_event까지만 생성 |
| Admin security stack | Backend | API Step 1 hardening | lightweight bearer session 유지 |
| HTML scraping scope | Backend/Legal | Batch Step 2+ | RSS/Atom만 수집 |
| Korean analyzer | Backend/Search | ES Step 3 | default analyzer + keyword filter |
| ES fallback | Backend/Frontend | ES Step 3 | 검색 오류 표시, 최신순 DB 목록은 유지 여부 별도 결정 |

## 6. Completion Criteria

- 세 테크스팩 문서가 구현된 코드 경계와 일치한다.
- 문서가 요구사항, 구현 정책, 테스트 기준, 미결정 사항을 분리해서 설명한다.
- 개발자가 "무엇을 만들지", "어떤 상태 전이를 허용할지", "실패 시 어떻게 복구할지"를 문서만 보고 판단할 수 있다.
- 남은 불확실성은 숨기지 않고 follow-up implementation plan으로 추적한다.

