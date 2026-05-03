# Techlog Hub MVP API 표면 정의서

## 1. 문서 목적

이 문서는 MVP 구현을 위해 필요한 API 모듈, 엔드포인트, 주요 요청/응답 필드를 정의한다. 상세 OpenAPI는 구현 단계에서 작성하되, 본 문서의 리소스 경계와 의미를 우선 기준으로 삼는다.

## 2. 공통 규칙

- Base path는 `/api/v1`로 시작한다.
- 공개 API와 관리자 API를 분리한다.
- 시간 값은 ISO-8601 UTC 문자열을 사용한다.
- 목록 API는 `page`, `size`, `totalElements`, `totalPages`를 포함한다.
- 에러 응답은 공통 구조를 사용한다.

### 2.1 공통 에러 응답

```json
{
  "code": "SUBSCRIPTION_ALREADY_EXISTS",
  "message": "이미 구독 중인 기업입니다.",
  "traceId": "2d6c2d0f2f...",
  "details": {}
}
```

## 3. 공개 조회 API

### 3.1 글 목록 조회

- `GET /api/v1/public/posts`

#### Query parameters

- `q`
  검색어
- `company`
  기업 slug, 다중 허용
- `job`
  직군 코드, 다중 허용
- `tag`
  태그 slug, 다중 허용
- `sort`
  `latest | relevance`
- `page`
  0부터 시작
- `size`
  기본값 24

#### Response shape

```json
{
  "content": [
    {
      "id": 101,
      "slug": "naver-kafka-ops-patterns-101",
      "title": "Kafka 운영 패턴 정리",
      "company": {
        "name": "네이버",
        "slug": "naver"
      },
      "publishedAt": "2026-05-01T12:00:00Z",
      "jobCategories": ["Backend", "Infra"],
      "topicTags": ["kafka", "observability"],
      "summaryState": "ready",
      "summaryPreview": "대규모 Kafka 운영에서 장애 전파를 줄이는 패턴을 설명한다.",
      "originUrl": "https://d2.naver.com/..."
    }
  ],
  "page": 0,
  "size": 24,
  "totalElements": 1240,
  "totalPages": 52
}
```

### 3.2 글 상세 조회

- `GET /api/v1/public/posts/{slug}`

#### Response shape

```json
{
  "id": 101,
  "slug": "naver-kafka-ops-patterns-101",
  "title": "Kafka 운영 패턴 정리",
  "company": {
    "name": "네이버",
    "slug": "naver"
  },
  "source": {
    "name": "네이버 D2",
    "domain": "d2.naver.com"
  },
  "publishedAt": "2026-05-01T12:00:00Z",
  "jobCategories": ["Backend", "Infra"],
  "topicTags": ["kafka", "observability"],
  "summaryState": "ready",
  "summary": {
    "headline": "Kafka 운영 안정성을 높이기 위한 실제 패턴을 소개한다.",
    "bullets": [
      "장애 격리 전략",
      "모니터링 지표 기준",
      "운영 자동화 포인트"
    ]
  },
  "originUrl": "https://d2.naver.com/...",
  "aiNotice": "AI가 원문을 바탕으로 생성한 요약입니다."
}
```

### 3.3 필터 메타데이터 조회

- `GET /api/v1/public/filters`

#### Response shape

```json
{
  "companies": [
    { "slug": "naver", "name": "네이버", "count": 210 }
  ],
  "jobs": [
    { "code": "Backend", "label": "백엔드", "count": 530 }
  ],
  "tags": [
    { "slug": "kubernetes", "label": "Kubernetes", "count": 121 }
  ]
}
```

### 3.4 기업별 글 조회

- `GET /api/v1/public/companies/{companySlug}/posts`
- 동작 규칙은 `GET /api/v1/public/posts`와 동일하되 기업 필터가 고정된다.

### 3.5 태그별 글 조회

- `GET /api/v1/public/tags/{tagSlug}/posts`
- 동작 규칙은 `GET /api/v1/public/posts`와 동일하되 태그 필터가 고정된다.

## 4. 구독 API

### 4.1 구독 요청 생성

- `POST /api/v1/subscriptions/requests`

#### Request

```json
{
  "email": "user@example.com",
  "companySlugs": ["naver", "kakao"]
}
```

#### Response

```json
{
  "requestAccepted": true,
  "maskedEmail": "u***@example.com",
  "verificationToken": "local_test_only_token"
}
```

`verificationToken`은 local/test 환경에서만 노출한다. 운영 응답에는 포함하지 않는다.

### 4.2 구독 확인 처리

- `POST /api/v1/subscriptions/verify`

#### Request

```json
{
  "token": "verify_token_here"
}
```

#### Response

```json
{
  "status": "active",
  "manageToken": "manage_token_here"
}
```

### 4.3 구독 관리 정보 조회

- `GET /api/v1/subscriptions/manage`

#### Headers

```http
Authorization: Bearer manage_token_here
```

#### Response

```json
{
  "maskedEmail": "u***@example.com",
  "status": "active",
  "companies": [
    { "slug": "naver", "name": "네이버" },
    { "slug": "kakao", "name": "카카오" }
  ]
}
```

### 4.4 구독 기업 추가

- `POST /api/v1/subscriptions/manage/companies`

#### Headers

```http
Authorization: Bearer manage_token_here
```

#### Request

```json
{
  "companySlugs": ["woowahan"]
}
```

### 4.5 구독 기업 삭제

- `DELETE /api/v1/subscriptions/manage/companies/{companySlug}`

#### Headers

```http
Authorization: Bearer manage_token_here
```

### 4.6 전체 구독 해지

- `POST /api/v1/subscriptions/manage/unsubscribe`

#### Headers

```http
Authorization: Bearer manage_token_here
```

## 5. 관리자 인증 API

### 5.1 관리자 로그인

- `POST /api/v1/admin/auth/login`

#### Request

```json
{
  "email": "admin@techloghub.local",
  "password": "********"
}
```

#### Response

```json
{
  "accessToken": "admin_session_token",
  "tokenType": "Bearer",
  "expiresAt": "2026-05-04T12:00:00Z",
  "admin": {
    "id": 1,
    "email": "admin@techloghub.local",
    "role": "admin"
  }
}
```

### 5.2 관리자 로그아웃

- `POST /api/v1/admin/auth/logout`

#### Headers

```http
Authorization: Bearer admin_session_token
```

### 5.3 현재 관리자 조회

- `GET /api/v1/admin/auth/me`

#### Headers

```http
Authorization: Bearer admin_session_token
```

## 6. 관리자 소스 API

### 6.1 소스 목록 조회

- `GET /api/v1/admin/sources`

#### Headers

```http
Authorization: Bearer admin_session_token
```

#### Query parameters

- `status`
  `proposed | approved | paused | rejected`
- `q`
  기업명, 블로그명, 도메인 검색

### 6.2 소스 등록

- `POST /api/v1/admin/sources`

### 6.3 소스 리뷰

- `PATCH /api/v1/admin/sources/{sourceId}/review`

#### Request

```json
{
  "decision": "approved",
  "reason": "공식 기업 기술 블로그 확인"
}
```

## 7. 관리자 글 API

### 7.1 글 목록 조회

- `GET /api/v1/admin/posts`

#### Headers

```http
Authorization: Bearer admin_session_token
```

#### Query parameters

- `visibilityState`
- `processingState`
- `summaryState`
- `company`
- `q`

### 7.2 글 상세 조회

- `GET /api/v1/admin/posts/{postId}`

#### Headers

```http
Authorization: Bearer admin_session_token
```

### 7.3 게시 상태 변경

- `PATCH /api/v1/admin/posts/{postId}/visibility`

#### Request

```json
{
  "visibilityState": "hidden",
  "reason": "중복 게시 확인"
}
```

### 7.4 분류 수정

- `PATCH /api/v1/admin/posts/{postId}/classification`

#### Request

```json
{
  "companySlug": "naver",
  "jobCategories": ["Backend", "Infra"],
  "topicTagSlugs": ["kafka", "observability"]
}
```

### 7.5 요약 재생성 요청

- `POST /api/v1/admin/posts/{postId}/summary/regenerate`

### 7.6 중복 후보 조회

- `GET /api/v1/admin/posts/{postId}/duplicates`

## 8. 관리자 운영 API

### 8.1 실패 작업 조회

- `GET /api/v1/admin/jobs/failures`

### 8.2 수집 재실행

- `POST /api/v1/admin/jobs/collect/run`

### 8.3 요약 재실행

- `POST /api/v1/admin/jobs/summarize/run`

## 9. 워커/이벤트 경계

### 9.1 내부 이벤트

- `source_collected`
- `post_deduplicated`
- `post_classified`
- `summary_generation_requested`
- `summary_generation_failed`
- `post_published`
- `notification_requested`
- `notification_sent`

### 9.2 워커 책임 분리

- collector worker
  소스 수집과 원본 엔트리 감지 담당
- normalization worker
  URL 정규화, 메타데이터 추출 담당
- classification worker
  기업/직군/태그 분류 담당
- summarization worker
  AI 요약 생성 담당
- notification worker
  알림 발송 담당

## 10. 구현 시 결론

- 프론트엔드는 공개 API, 구독 API, 관리자 API를 병렬로 모킹할 수 있다.
- 백엔드는 읽기 API와 관리자 API를 분리된 모듈로 설계할 수 있다.
- 워커는 API와 별도 배치/이벤트 경계로 구현해야 한다.

