# RSS 자동 수집과 발행 플로우 계획

## 목표

- 실제 기업 기술 블로그 feed를 주기적으로 수집한다.
- 수집된 entry 원천 데이터를 보존한다.
- 신규 글은 중복 없이 `archived_post`로 형성한다.
- MVP에서는 AI 요약 생성 전이라도 글을 공개 가능 상태로 전환한다.
- 요약 작업은 `ai_summary.PENDING` 상태로 큐잉한다.
- 관리자 화면에서 수집 상태와 발행 상태를 확인한다.

## 현재 갭

- 2026-05-05 구현으로 자동 발행, snapshot 저장, 요약 대기 생성, source당 100건 기본값은 반영됐다.
- 실제 feed별 100건 수집 가능 여부는 feed 제공자가 노출하는 entry 수에 좌우된다.
- RSS/Atom이 100건 미만만 제공하는 source는 MVP 수집 한계로 기록하고, HTML archive crawling 또는 source별 archive API를 후속 backfill 작업으로 분리한다.

## MVP 정책

| 항목 | 결정 |
| --- | --- |
| source당 최대 수집 | 기본 100건 |
| 신규 글 공개 상태 | `PUBLISHED` |
| 신규 글 처리 상태 | `COLLECTED` |
| 요약 상태 | current `PENDING` 생성 |
| feed 원천 저장 | source URL 단위 snapshot 저장 |
| 중복 글 | canonical fingerprint 기준 신규 글 생성 금지 |
| 같은 source URL 재수집 | occurrence와 snapshot 중복 생성 금지 |
| AI 요약 실패 | 게시 실패로 처리하지 않음 |

## 저장 모델

`feed_entry_snapshot`을 추가한다.

| 필드 | 설명 |
| --- | --- |
| `archived_post_id` | 연결된 대표 글 |
| `source_blog_id` | 수집 source |
| `collection_run_id` | 최초 저장 collection run |
| `title` | feed entry title |
| `origin_url` | feed entry link |
| `canonical_url` | 정규화 URL |
| `canonical_fingerprint` | 중복 판단 fingerprint |
| `published_at` | 원문 발행 시각 |
| `collected_at` | 수집 시각 |
| `summary_text` | feed description/content에서 정제한 텍스트 |
| `duplicate_type` | original 또는 exact duplicate |

중복 방지 키:

- `source_blog_id + origin_url`

## 자동 플로우

```mermaid
flowchart TD
  Scheduler["Scheduler or Admin"] --> Job["rssFeedCollectionJob"]
  Job --> Source["Approved RSS/Atom source"]
  Source --> Feed["Fetch feed"]
  Feed --> Normalize["Normalize entries"]
  Normalize --> Fingerprint["Canonical fingerprint"]
  Fingerprint --> UpsertPost["Create or reuse archived post"]
  UpsertPost --> Snapshot["Save feed entry snapshot"]
  Snapshot --> SummaryPending["Create ai_summary PENDING"]
  SummaryPending --> Publish["Set visibility PUBLISHED"]
  Publish --> Admin["Admin posts list"]

  classDef primary fill:#f8fafc,stroke:#334155,color:#0f172a,stroke-width:1px
  classDef accent fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a,stroke-width:1px
  classDef note fill:#eff6ff,stroke:#60a5fa,color:#1e3a8a,stroke-dasharray:3 2
  class Job,UpsertPost,Publish accent
  class Admin note
```

## 복구와 재실행

- 같은 job running execution이 있으면 새 실행을 거절한다.
- source별 수집 실패는 `collection_run.FAILED`로 남긴다.
- 한 source 실패가 다른 source 수집을 막지 않는다.
- 실패 source는 관리자 수동 재실행으로 복구한다.
- 같은 source를 재실행해도 `archived_post`, `post_source_occurrence`, `feed_entry_snapshot`, current `ai_summary`가 중복 생성되지 않아야 한다.

## 실제 feed 검증 기준

- 대상 feed가 HTTP 200을 반환하는지 확인한다.
- parser가 후보 entry를 반환하는지 확인한다.
- source당 최대 100건 설정으로 Batch job을 실행한다.
- 신규 저장 수, 재실행 후 신규 저장 수, 중복 수를 확인한다.
- 공개 글 목록 또는 관리자 글 목록에서 `published`, `pending` 상태를 확인한다.
- feed 제공자가 100건 미만만 노출하면 해당 수치를 기록하고 HTML archive crawling 후속 과제로 분리한다.

## 2026-05-05 검증 결과

실제 RSS/Atom 9개 source 기준으로 로컬 PostgreSQL, API, Admin Web을 함께 실행해 검증했다.

| Source | Feed 노출/수집 수 |
| --- | ---: |
| NAVER D2 | 20 |
| Toss Tech | 20 |
| Kakao Tech | 10 |
| Woowa Tech | 10 |
| Banksalad | 78 |
| Danggeun Medium | 10 |
| LINE Engineering | 50 |
| Yogiyo | 10 |
| Kakao Pay | 100 |

검증 요약:

- 최초 수집: `archived_post=308`, `feed_entry_snapshot=308`, `post_source_occurrence=308`, `ai_summary.PENDING=308`.
- 수동 API 재실행: 신규 글 수는 증가하지 않고 `collection_run.collected_count`만 누적됐다.
- 관리자 UI 실행: `/admin/jobs`에서 전체 수집 실행 후 실패 이력 0건을 확인했다.
- 관리자 글 목록: `/admin/posts`에서 `processing_state=collected`, `visibility_state=published`, `summary_state=pending` 상태를 확인했다.
- scheduler smoke: 10초 주기로 반복 실행 후 `collection_run.SUCCESS=72`, 누적 `new_post_count=308`, 누적 `collected_count=2464`를 확인했다.
- 최종 데이터 중복 확인: 반복 실행 후에도 `archived_post`, `feed_entry_snapshot`, `post_source_occurrence`, current `ai_summary`는 각각 308건으로 유지됐다.
