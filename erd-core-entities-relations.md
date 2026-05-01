# Techlog Hub 핵심 엔티티 및 관계 초안

## 1. 문서 목적

이 문서는 MVP 구현에 필요한 핵심 데이터 모델과 관계를 정의한다. 상세 DDL은 구현 단계에서 작성하되, 본 문서의 엔티티 경계를 기준으로 삼는다.

## 2. 핵심 엔티티

### 2.1 `company`

- 목적
  대표 기업 정보 관리
- 주요 필드
  - `id`
  - `slug`
  - `name_ko`
  - `name_en`
  - `status`
- 제약
  - `slug` unique

### 2.2 `source_blog`

- 목적
  수집 대상 블로그 소스 관리
- 주요 필드
  - `id`
  - `company_id`
  - `name`
  - `homepage_url`
  - `feed_url`
  - `source_type`
  - `status`
  - `review_reason`
  - `last_collected_at`
- 제약
  - `feed_url` unique
  - `company_id` not null

### 2.3 `archived_post`

- 목적
  공개 아카이브 단위 관리
- 주요 필드
  - `id`
  - `source_blog_id`
  - `company_id`
  - `slug`
  - `title`
  - `origin_url`
  - `canonical_url`
  - `canonical_fingerprint`
  - `published_at`
  - `collected_at`
  - `processing_state`
  - `visibility_state`
  - `review_reason`
- 제약
  - `slug` unique
  - `canonical_fingerprint` unique
  - `company_id` not null

### 2.4 `post_source_occurrence`

- 목적
  하나의 대표 글에 연결된 중복 수집 이력 보존
- 주요 필드
  - `id`
  - `archived_post_id`
  - `source_blog_id`
  - `origin_url`
  - `published_at`
  - `duplicate_type`
- 제약
  - `archived_post_id` not null

### 2.5 `job_category`

- 목적
  직군 카테고리 사전 관리
- 주요 필드
  - `id`
  - `code`
  - `label_ko`
  - `display_order`
  - `active`
- 제약
  - `code` unique

### 2.6 `topic_tag`

- 목적
  공개 태그 사전 관리
- 주요 필드
  - `id`
  - `slug`
  - `label`
  - `normalized_label`
  - `active`
  - `merged_to_tag_id`
- 제약
  - `slug` unique

### 2.7 `archived_post_job_category`

- 목적
  글과 직군 카테고리 연결
- 주요 필드
  - `archived_post_id`
  - `job_category_id`
- 제약
  - composite unique(`archived_post_id`, `job_category_id`)

### 2.8 `archived_post_topic_tag`

- 목적
  글과 주제 태그 연결
- 주요 필드
  - `archived_post_id`
  - `topic_tag_id`
- 제약
  - composite unique(`archived_post_id`, `topic_tag_id`)

### 2.9 `ai_summary`

- 목적
  글의 요약 이력과 현재 요약 관리
- 주요 필드
  - `id`
  - `archived_post_id`
  - `version`
  - `summary_state`
  - `headline`
  - `bullets_json`
  - `model_name`
  - `prompt_version`
  - `generated_at`
  - `is_current`
- 제약
  - 한 글에 current summary는 최대 1개

### 2.10 `subscriber`

- 목적
  이메일 기반 구독 주체 관리
- 주요 필드
  - `id`
  - `email`
  - `status`
  - `manage_token`
  - `created_at`
  - `verified_at`
- 제약
  - `email` unique
  - `manage_token` unique

### 2.11 `subscription_verification_request`

- 목적
  이메일 확인 요청과 토큰 관리
- 주요 필드
  - `id`
  - `subscriber_id`
  - `token`
  - `expires_at`
  - `used_at`
- 제약
  - `token` unique

### 2.12 `company_subscription`

- 목적
  이메일과 기업 구독 관계 관리
- 주요 필드
  - `id`
  - `subscriber_id`
  - `company_id`
  - `active`
  - `created_at`
- 제약
  - composite unique(`subscriber_id`, `company_id`)

### 2.13 `notification_event`

- 목적
  알림 발송 이력 및 중복 방지 관리
- 주요 필드
  - `id`
  - `subscriber_id`
  - `archived_post_id`
  - `channel`
  - `status`
  - `requested_at`
  - `sent_at`
  - `failure_reason`
- 제약
  - composite unique(`subscriber_id`, `archived_post_id`)

### 2.14 `collection_run`

- 목적
  수집 배치 실행 기록
- 주요 필드
  - `id`
  - `source_blog_id`
  - `started_at`
  - `finished_at`
  - `status`
  - `collected_count`
  - `new_post_count`
  - `failure_reason`

### 2.15 `admin_user`

- 목적
  관리자 인증 주체
- 주요 필드
  - `id`
  - `email`
  - `password_hash`
  - `role`
  - `active`
- 제약
  - `email` unique

### 2.16 `admin_audit_log`

- 목적
  운영자 주요 행위 감사 로그
- 주요 필드
  - `id`
  - `admin_user_id`
  - `action_type`
  - `target_type`
  - `target_id`
  - `before_json`
  - `after_json`
  - `created_at`

## 3. 관계 요약

- `company 1 - N source_blog`
- `company 1 - N archived_post`
- `source_blog 1 - N archived_post`
- `archived_post 1 - N post_source_occurrence`
- `archived_post N - N job_category`
- `archived_post N - N topic_tag`
- `archived_post 1 - N ai_summary`
- `subscriber 1 - N subscription_verification_request`
- `subscriber N - N company` through `company_subscription`
- `subscriber N - N archived_post` through `notification_event`

## 4. 상태 필드 기준

### 4.1 `source_blog.status`

- `proposed`
- `approved`
- `paused`
- `rejected`

### 4.2 `archived_post.processing_state`

- `collected`
- `classified`
- `review_required`

### 4.3 `archived_post.visibility_state`

- `draft`
- `published`
- `hidden`
- `blocked`

### 4.4 `ai_summary.summary_state`

- `pending`
- `ready`
- `failed`
- `hidden`

### 4.5 `subscriber.status`

- `pending_verification`
- `active`
- `unsubscribed`
- `bounced`

## 5. 설계상 핵심 제약

- 공개 글은 대표 기업 1개를 반드시 가진다.
- 구독은 이메일 주소 기반이며 계정 테이블과 분리한다.
- 게시 상태와 요약 상태는 별도 테이블/필드로 분리한다.
- 중복 방지는 `canonical_fingerprint`와 `notification_event` 유니크 제약으로 보조한다.
- 태그는 자유 문자열 집합이 아니라 관리 가능한 사전을 기본으로 한다.

## 6. 후속 상세화 필요 항목

- 실제 DBMS 기준 컬럼 타입과 인덱스
- canonical_fingerprint 생성 규칙
- duplicate candidate 테이블 추가 여부
- ai_summary 버전 승격 규칙
- soft delete 정책

