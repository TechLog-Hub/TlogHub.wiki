# 관리자 프론트 구현 설계

## 목적

관리자 API 1차 범위에 맞춰 Next.js 관리자 화면 구현 기준을 고정한다.

대상 API:

- `POST /api/v1/admin/auth/login`
- `POST /api/v1/admin/auth/logout`
- `GET /api/v1/admin/auth/me`
- `GET /api/v1/admin/sources`
- `GET /api/v1/admin/posts`
- `GET /api/v1/admin/posts/{postId}`
- `POST /api/v1/admin/jobs/collect/run`
- `GET /api/v1/admin/jobs/failures`

이번 설계는 화면 구현, API DTO, 표시 모델, 인증 흐름, 운영 action 처리, 오류 처리, 테스트 기준을 포함한다.

## 구현 범위

### MVP 포함

| 화면 | Route | API |
| --- | --- | --- |
| 관리자 로그인 | `/admin/login` | login |
| 관리자 홈 | `/admin` | me |
| 소스 목록 | `/admin/sources` | sources |
| 글 목록 | `/admin/posts` | posts |
| 글 상세 | `/admin/posts/[postId]` | post detail |
| 수집 작업 | `/admin/jobs` | collect run, failures |

### MVP 제외

| 기능 | 사유 |
| --- | --- |
| 소스 승인, 거절, 일시정지 | mutation API 미구현 |
| 글 게시, 숨김, 차단 | mutation API 미구현 |
| 분류 수정 | mutation API 미구현 |
| 요약 재생성 | mutation API 미구현 |
| 관리자 계정 생성 UI | seed/bootstrap 정책 미확정 |
| 실행 중 job polling | 상태 조회 API 미구현 |
| source별 상세 실패 drill-down | source 상세 API 미구현 |

MVP 화면에는 동작하지 않는 운영 액션을 기본 노출하지 않는다.
후속 API가 붙을 영역은 문서와 컴포넌트 slot만 남긴다.
RSS 수동 수집은 운영 API가 구현되었으므로 전역 실행과 source별 실행을 노출한다.

## Next.js 기준

Next.js App Router를 기준으로 한다.

- Server Component를 기본값으로 둔다.
- 검색, 필터, 페이지 이동은 URL query와 동기화한다.
- 클릭, 입력, dialog, toast 같은 상호작용만 Client Component로 분리한다.
- 관리자 token은 browser storage에 저장하지 않는다.
- Spring API token은 Next server code에서만 다룬다.
- login/logout은 Next Route Handler를 통해 cookie를 설정하거나 제거한다.
- `cookies()`는 server layout, server page, route handler에서만 사용한다.

## 라우트 구조

```text
apps/web/src/app/
  admin/
    login/
      page.tsx
    api/
      auth/
        logout/
          route.ts
    (console)/
      layout.tsx
      page.tsx
      sources/
        page.tsx
      jobs/
        page.tsx
      posts/
        page.tsx
        [postId]/
          page.tsx
    api/
      jobs/
        collect/
          run/
            route.ts
  api/
    admin/
      auth/
        login/
          route.ts
```

`admin/login`은 인증 전용 화면이다.
`admin/(console)`은 인증이 필요한 관리자 콘솔 group이다.
`/api/admin/auth/login`은 로그인과 cookie 발급을 담당한다.
logout은 cookie path를 `/admin`으로 제한하기 위해 UI에서 `/admin/api/auth/logout`을 호출한다.
수집 job 실행도 cookie path를 `/admin`으로 제한한 상태에서 token을 읽어야 하므로 UI는 `/admin/api/jobs/collect/run` Route Handler를 호출한다.

## 모듈 구조

```text
apps/web/src/
  app/
    admin/
    api/admin/auth/
  features/
    admin/
      api/
        admin-auth.api.ts
        admin-posts.api.ts
        admin-sources.api.ts
        admin-jobs.api.ts
        admin-fetch.ts
      auth/
        admin-session.ts
        admin-cookie.ts
      components/
        AdminShell.tsx
        AdminTopBar.tsx
        AdminSideNav.tsx
        AdminStatusBadge.tsx
        AdminPagination.tsx
        AdminEmptyState.tsx
        AdminErrorState.tsx
      login/
        AdminLoginForm.tsx
      sources/
        AdminSourceFilters.tsx
        AdminSourceTable.tsx
      jobs/
        AdminCollectionRunButton.tsx
        AdminFailureList.tsx
      posts/
        AdminPostFilters.tsx
        AdminPostTable.tsx
        AdminPostDetailPanel.tsx
      types/
        admin-api.dto.ts
        admin-view.model.ts
        admin-query.model.ts
      utils/
        admin-date.ts
        admin-status.ts
        admin-query-string.ts
        admin-view-mapper.ts
  shared/
    api/
      api-error.ts
    ui/
      Button.tsx
      Input.tsx
      Badge.tsx
```

## 의존성 경계

| Layer | 책임 | 금지 |
| --- | --- | --- |
| `app/admin/**` | route 조립, searchParams 수신, redirect | Spring 응답 직접 가공 남발 |
| `features/admin/api/**` | Spring API 호출, DTO 반환 | React hook 사용 |
| `features/admin/auth/**` | cookie 이름, 만료, session 조회 | localStorage/sessionStorage 저장 |
| `features/admin/components/**` | 관리자 공통 UI | Spring API 직접 호출 |
| `features/admin/*/` | 화면별 filter/table/detail | token 접근 |
| `features/admin/types/**` | DTO와 표시 모델 | 런타임 side effect |

## 운영 Action 흐름

```mermaid
sequenceDiagram
  participant Admin as 관리자
  participant Button as "AdminCollectionRunButton"
  participant Route as "/admin/api/jobs/collect/run"
  participant Cookie as "HttpOnly admin cookie"
  participant Spring as "Spring Admin Job API"
  participant Page as "/admin/jobs"

  Admin->>Button: 수집 실행 클릭
  Button->>Route: POST sourceId, reason
  Route->>Cookie: token 조회
  Route->>Spring: POST /api/v1/admin/jobs/collect/run
  Spring-->>Route: jobName, executionId, status, requestedAt
  Route-->>Button: 실행 접수 결과
  Button->>Page: router.refresh()
```

규칙:

- client component는 Spring API token을 직접 알 수 없다.
- 운영 mutation은 Next Route Handler를 통해 Spring API에 위임한다.
- Route Handler는 Spring 응답에서 token, 내부 stack trace, raw exception을 노출하지 않는다.
- 실행 성공 후 화면은 `router.refresh()`로 최신 실패 목록과 source 수집 시각을 다시 읽는다.
- running 상태 polling은 상태 조회 API가 생긴 뒤 추가한다.

## 인증 흐름

```mermaid
sequenceDiagram
  participant Admin as 관리자
  participant LoginPage as "/admin/login"
  participant LoginRoute as "Next Route Handler<br />/api/admin/auth/login"
  participant Spring as "Spring Admin API"
  participant Cookie as "HttpOnly Cookie"
  participant Console as "Admin Console"

  Admin->>LoginPage: 이메일과 비밀번호 입력
  LoginPage->>LoginRoute: POST credentials
  LoginRoute->>Spring: POST /api/v1/admin/auth/login
  Spring-->>LoginRoute: accessToken, expiresAt, admin
  LoginRoute->>Cookie: admin token 저장
  LoginRoute-->>LoginPage: 성공 응답
  LoginPage->>Console: /admin 이동
```

```mermaid
sequenceDiagram
  participant Browser
  participant Layout as "admin/(console)/layout.tsx"
  participant Cookie as "HttpOnly Cookie"
  participant API as "admin-fetch"
  participant Spring as "Spring Admin API"

  Browser->>Layout: /admin/posts 진입
  Layout->>Cookie: token 조회
  Layout->>API: getAdminMe
  API->>Spring: GET /api/v1/admin/auth/me
  alt valid
    Spring-->>API: admin
    Layout-->>Browser: AdminShell 렌더링
  else invalid
    Spring-->>API: ADMIN_SESSION_INVALID
    Layout-->>Browser: /admin/login redirect
  end
```

## Cookie 정책

| 항목 | 값 |
| --- | --- |
| 이름 | `tlog_admin_token` |
| 저장 위치 | HttpOnly cookie |
| `httpOnly` | `true` |
| `secure` | production에서 `true` |
| `sameSite` | `lax` |
| `path` | `/admin` |
| 만료 | Spring `expiresAt` 기준 |

`/admin` path cookie는 `/api/**` route handler 요청에는 자동 전송되지 않는다.
따라서 로그아웃 UI는 `/admin/api/auth/logout`을 호출해 Spring logout API까지 처리한다.
혼동을 막기 위해 `/api/admin/auth/logout` fallback route는 두지 않는다.

금지:

- access token을 localStorage에 저장
- access token을 client state에 저장
- access token을 URL query에 포함
- access token을 console 또는 error toast에 출력

## API Client

### Server fetch 공통 함수

```ts
type AdminFetchOptions = {
  method?: "GET" | "POST" | "PATCH" | "DELETE";
  query?: Record<string, string | number | undefined | null>;
  body?: unknown;
  cache?: RequestCache;
};

async function adminFetch<T>(
  path: string,
  options?: AdminFetchOptions,
): Promise<T>;
```

규칙:

- `API_BASE_URL`은 server 환경 변수다.
- `Authorization: Bearer <token>`은 server code에서만 붙인다.
- 관리자 조회 API는 기본 `cache: "no-store"`를 사용한다.
- 401은 `AdminSessionExpiredError`로 변환한다.
- 400은 field error를 form 또는 filter error로 변환한다.
- 429는 로그인 잠금 안내로 변환한다.
- 5xx는 일반 오류 문구와 재시도 CTA로 변환한다.

### Auth Route Handler

```ts
// POST /api/admin/auth/login
type LoginRouteRequest = {
  email: string;
  password: string;
};

type LoginRouteResponse = {
  admin: AdminMeDto;
  expiresAt: string;
};
```

Route Handler 책임:

- 입력값 기본 검증
- Spring login API 호출
- token을 HttpOnly cookie로 저장
- browser 응답에서 `accessToken` 제거
- 오류 코드를 사용자 메시지로 정규화

### Logout Route Handler

```ts
// POST /api/admin/auth/logout
type LogoutRouteResponse = {
  ok: true;
};
```

Route Handler 책임:

- cookie token으로 Spring logout API 호출
- Spring logout 실패 여부와 관계없이 local cookie 제거
- 세션 만료 상태에서도 `/admin/login`으로 이동 가능하게 처리

### Job Run Route Handler

```ts
// POST /admin/api/jobs/collect/run
type AdminCollectionRunRouteRequest = {
  sourceId?: number;
  reason?: string;
};

type AdminCollectionRunRouteResponse = AdminJobRunDto;
```

Route Handler 책임:

- HttpOnly admin cookie에서 token을 읽는다.
- `sourceId`는 양수 number일 때만 Spring query로 전달한다.
- `reason`이 없으면 `manual-admin-ui`를 기본값으로 사용한다.
- Spring `409 ADMIN_BATCH_JOB_ALREADY_RUNNING`은 사용자에게 "이미 실행 중" 메시지로 표시할 수 있게 그대로 code를 반환한다.
- 성공 응답에는 `jobName`, `executionId`, `status`, `requestedAt`만 포함한다.

## API DTO

### 공통 Page

```ts
export type PageResponse<T> = {
  content: T[];
  page: number;
  size: number;
  totalElements: number;
  totalPages: number;
};
```

### 공통 Error

```ts
export type ApiErrorResponse = {
  code: string;
  message: string;
  errors?: Array<{
    field: string;
    reason: string;
    rejectedValue?: string;
  }>;
  traceId?: string;
};
```

### Auth DTO

```ts
export type AdminLoginRequestDto = {
  email: string;
  password: string;
};

export type AdminLoginResponseDto = {
  accessToken: string;
  tokenType: "Bearer";
  expiresAt: string;
  admin: AdminMeDto;
};

export type AdminMeDto = {
  id: number;
  email: string;
  role: "admin";
};
```

### Source DTO

```ts
export type AdminSourceStatus =
  | "proposed"
  | "approved"
  | "paused"
  | "rejected";

export type AdminSourceType =
  | "rss"
  | "atom"
  | "html";

export type AdminSourceListItemDto = {
  id: number;
  companySlug: string;
  companyName: string;
  name: string;
  homepageUrl: string;
  feedUrl: string | null;
  sourceType: AdminSourceType;
  status: AdminSourceStatus;
  reviewReason: string | null;
  lastCollectedAt: string | null;
  createdAt: string;
};

export type AdminSourceSearchQuery = {
  q?: string;
  status?: AdminSourceStatus;
  page?: number;
  size?: number;
};
```

### Post DTO

```ts
export type ProcessingState =
  | "collected"
  | "classified"
  | "review_required";

export type VisibilityState =
  | "draft"
  | "published"
  | "hidden"
  | "blocked";

export type SummaryState =
  | "none"
  | "pending"
  | "ready"
  | "failed"
  | "hidden";

export type AdminPostListItemDto = {
  id: number;
  slug: string;
  title: string;
  originUrl: string;
  companySlug: string;
  companyName: string;
  sourceName: string;
  publishedAt: string;
  collectedAt: string;
  processingState: ProcessingState;
  visibilityState: VisibilityState;
  summaryState: SummaryState;
  reviewReason: string | null;
};

export type AdminPostDetailDto = {
  id: number;
  slug: string;
  title: string;
  originUrl: string;
  canonicalUrl: string;
  companySlug: string;
  companyName: string;
  sourceName: string;
  publishedAt: string;
  collectedAt: string;
  processingState: ProcessingState;
  visibilityState: VisibilityState;
  reviewReason: string | null;
  jobCategories: string[];
  topicTags: string[];
};

export type AdminPostSearchQuery = {
  q?: string;
  company?: string;
  processingState?: ProcessingState;
  visibilityState?: VisibilityState;
  summaryState?: Exclude<SummaryState, "none">;
  page?: number;
  size?: number;
};
```

### Job DTO

```ts
export type AdminJobRunDto = {
  jobName: string;
  executionId: number;
  status: "starting" | "started" | "completed" | "failed" | "stopped" | "unknown";
  requestedAt: string;
};

export type AdminFailureDto = {
  collectionRunId: number;
  sourceBlogId: number;
  sourceName: string;
  status: "failed";
  startedAt: string;
  finishedAt: string | null;
  failureReason: string | null;
};
```

## 표시 모델

### Source 표시 모델

```ts
export type AdminSourceRow = {
  id: number;
  companyLabel: string;
  sourceLabel: string;
  homepageUrl: string;
  feedUrlLabel: string;
  sourceTypeLabel: string;
  status: {
    value: AdminSourceStatus;
    label: string;
    tone: "info" | "success" | "warning" | "danger" | "neutral";
  };
  lastCollectedAtLabel: string;
  reviewReasonLabel?: string;
};
```

### Post 표시 모델

```ts
export type AdminPostRow = {
  id: number;
  title: string;
  companyLabel: string;
  sourceLabel: string;
  publishedAtLabel: string;
  collectedAtLabel: string;
  processingBadge: AdminStatusBadgeModel;
  visibilityBadge: AdminStatusBadgeModel;
  summaryBadge: AdminStatusBadgeModel;
  reviewReasonLabel?: string;
  detailHref: string;
  originHref: string;
};
```

### Job 표시 모델

```ts
export type AdminFailureRow = {
  id: number;
  sourceLabel: string;
  status: AdminStatusBadgeModel;
  startedAtLabel: string;
  finishedAtLabel: string;
  failureReasonLabel: string;
};

export type AdminJobRunResult = {
  executionLabel: string;
  status: AdminStatusBadgeModel;
  requestedAtLabel: string;
};
```

## 상태 라벨

### Source

| API | Label | Tone |
| --- | --- | --- |
| `proposed` | 승인 대기 | info |
| `approved` | 승인됨 | success |
| `paused` | 일시 정지 | warning |
| `rejected` | 거절됨 | danger |

### Processing

| API | Label | Tone |
| --- | --- | --- |
| `collected` | 수집됨 | info |
| `classified` | 분류 완료 | success |
| `review_required` | 검수 필요 | warning |

### Visibility

| API | Label | Tone |
| --- | --- | --- |
| `draft` | 초안 | neutral |
| `published` | 게시됨 | success |
| `hidden` | 숨김 | warning |
| `blocked` | 차단됨 | danger |

### Summary

| API | Label | Tone |
| --- | --- | --- |
| `none` | 요약 없음 | neutral |
| `pending` | 요약 대기 | info |
| `ready` | 요약 완료 | success |
| `failed` | 요약 실패 | warning |
| `hidden` | 요약 숨김 | neutral |

### Job

| API | Label | Tone |
| --- | --- | --- |
| `starting` | 시작 중 | info |
| `started` | 실행 중 | info |
| `completed` | 완료 | success |
| `failed` | 실패 | danger |
| `stopped` | 중지 | warning |
| `unknown` | 알 수 없음 | neutral |

### Collection Run

| API | Label | Tone |
| --- | --- | --- |
| `failed` | 실패 | danger |

## URL Query

### Sources

| URL query | Type | Default | API query |
| --- | --- | --- | --- |
| `q` | string | none | `q` |
| `status` | source status | none | `status` |
| `page` | number, 1-base UI | `1` | `page - 1` |
| `size` | number | `50` | `size` |

### Posts

| URL query | Type | Default | API query |
| --- | --- | --- | --- |
| `q` | string | none | `q` |
| `company` | string | none | `company` |
| `processing` | processing state | none | `processingState` |
| `visibility` | visibility state | none | `visibilityState` |
| `summary` | summary state | none | `summaryState` |
| `page` | number, 1-base UI | `1` | `page - 1` |
| `size` | number | `50` | `size` |

프론트 URL은 사람이 읽기 쉬운 이름을 쓴다.
API 호출 직전에 backend parameter로 변환한다.

## 오류 처리

| Code | HTTP | 화면 |
| --- | --- | --- |
| `ADMIN_INVALID_CREDENTIALS` | 401 | 이메일 또는 비밀번호가 올바르지 않습니다. |
| `ADMIN_LOGIN_LOCKED` | 429 | 로그인이 잠시 제한되었습니다. 15분 후 다시 시도해 주세요. |
| `ADMIN_SESSION_INVALID` | 401 | 로그인 화면으로 이동 |
| `INVALID_REQUEST` | 400 | 잘못된 필터 또는 입력값 안내 |
| `RESOURCE_NOT_FOUND` | 404 | 대상 없음 화면 |
| `ADMIN_BATCH_JOB_ALREADY_RUNNING` | 409 | 이미 수집 작업이 실행 중임을 안내 |
| `ADMIN_BATCH_JOB_LAUNCH_FAILED` | 500 | 수집 작업 실행 실패와 재시도 안내 |
| `INTERNAL_ERROR` | 500 | 일시 오류와 재시도 CTA |

오류 화면에는 traceId를 기본 노출하지 않는다.
개발 환경에서는 접힘 영역으로 traceId를 표시할 수 있다.

## 런타임 흐름

```mermaid
flowchart TD
  Login["/admin/login"] --> LoginRoute["/api/admin/auth/login"]
  LoginRoute --> SpringLogin["Spring login API"]
  SpringLogin --> Cookie["HttpOnly admin cookie"]
  Cookie --> AdminLayout["admin/(console)/layout"]
  AdminLayout --> MeAPI["GET /api/v1/admin/auth/me"]
  AdminLayout --> Shell["AdminShell"]
  Shell --> Sources["/admin/sources"]
  Shell --> Posts["/admin/posts"]
  Posts --> PostDetail["/admin/posts/[postId]"]

  classDef primary fill:#f8fafc,stroke:#334155,color:#0f172a,stroke-width:1px
  classDef accent fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a,stroke-width:1px
  classDef note fill:#eff6ff,stroke:#60a5fa,color:#1e3a8a,stroke-dasharray:3 2
  class Login,Sources,Posts,PostDetail primary
  class LoginRoute,AdminLayout,Shell accent
  class Cookie,SpringLogin,MeAPI note
```

## 데이터 조회 정책

| 화면 | Fetch 위치 | Cache |
| --- | --- | --- |
| `/admin/login` | 없음 | none |
| `/admin` | Server layout/page | no-store |
| `/admin/sources` | Server page | no-store |
| `/admin/jobs` | Server page | no-store |
| `/admin/posts` | Server page | no-store |
| `/admin/posts/[postId]` | Server page | no-store |

관리자 데이터는 운영 상태가 바뀔 수 있으므로 기본 캐시하지 않는다.
필터 변경은 URL 이동으로 처리한다.

## Client Component 기준

Client Component:

- 로그인 form
- 수집 job 실행 버튼
- 검색 input
- 필터 select
- 페이지네이션 click handler
- toast provider
- 모바일 side navigation toggle

Server Component:

- console layout
- 목록 page
- 상세 page
- 실패 작업 목록 page
- 관리자 세션 확인
- API fetch

## 접근 제어

| 상태 | 처리 |
| --- | --- |
| token 없음 | `/admin/login` redirect |
| token 만료 | cookie 제거 후 `/admin/login` redirect |
| login 상태에서 `/admin/login` 접근 | `/admin` redirect |
| logout 성공 | cookie 제거 후 `/admin/login` 이동 |
| Spring 401 | cookie 제거 후 `/admin/login` 이동 |

## 보안 기준

- 관리자 API token은 client bundle에 포함되지 않는다.
- login form error는 계정 존재 여부를 구분하지 않는다.
- 429 잠금 오류는 계정 존재 여부를 추가로 드러내지 않는다.
- 외부 원문 링크는 `target="_blank"`와 `rel="noreferrer"`를 사용한다.
- 관리자 상세 화면에서도 token, hash, audit raw JSON은 노출하지 않는다.
- 운영 액션 도입 시 확인 dialog와 audit 사유 입력을 기본값으로 둔다.
- 수집 실행 사유는 내부 운영 audit 용도이며 사용자 입력을 그대로 긴 문자열로 보내지 않는다.
- 실패 사유는 운영자가 원인을 파악할 수 있을 정도로만 표시하고 raw response body 전체는 노출하지 않는다.

## 테스트 기준

### Unit

- DTO to view model mapper
- status label mapper
- query parser
- API error mapper
- date formatter
- job status mapper

### Component

- login form validation
- collection run button success/error/pending
- source filter UI
- post filter UI
- status badge tone
- empty/error state

### Route Handler

- login success cookie set
- login response에서 accessToken 제거
- logout cookie clear
- collect run success response
- collect run 409 response
- Spring 401 처리
- Spring 429 처리

### E2E

- 로그인 성공 후 `/admin` 이동
- 잘못된 로그인에서 일반 오류 표시
- 로그인 잠금 오류 표시
- 인증 없이 `/admin/posts` 접근 시 login redirect
- 소스 필터 적용 시 URL query 변경
- 글 목록 필터 적용 시 URL query 변경
- 글 상세에서 원문 링크 제공
- `/admin/jobs`에서 전체 수집 실행 버튼 제공
- `/admin/sources`에서 승인된 RSS/Atom source별 수집 실행 버튼 제공
- 수집 실패 목록에서 source, 실패 시각, 실패 사유 확인

## 구현 순서

1. `apps/web` 신규 Next.js 앱 생성
2. 관리자 route group과 shell 구성
3. admin DTO와 API client 작성
4. login route handler와 cookie policy 구현
5. admin console layout의 session guard 구현
6. sources 목록 화면 구현
7. posts 목록 화면 구현
8. post detail 화면 구현
9. error/empty/loading 상태 구현
10. route handler, mapper, page 테스트 작성
11. Wiki 설계와 실제 구현 차이 검토
12. jobs 운영 화면과 수동 수집 action 구현
13. source별 수동 수집 action 구현

## 리뷰 체크리스트

- [ ] access token이 browser storage에 저장되지 않는다.
- [ ] login route handler 응답에 accessToken이 포함되지 않는다.
- [ ] 관리자 console page는 server에서 session guard를 통과해야 렌더링된다.
- [ ] 목록 query는 URL과 동기화된다.
- [ ] 프론트 page 번호와 API page 번호 변환이 분리되어 있다.
- [ ] 상태 badge 라벨이 API enum을 그대로 노출하지 않는다.
- [ ] 아직 구현되지 않은 mutation action을 활성 버튼으로 노출하지 않는다.
- [ ] 수집 실행 mutation은 `/admin/api/**` Route Handler를 통해 처리한다.
- [ ] source별 실행 버튼은 `approved` 상태이고 feed URL이 있는 RSS/Atom source에만 활성화한다.
- [ ] job 실행 결과는 execution ID와 상태만 노출하고 내부 parameter 전체를 노출하지 않는다.
- [ ] batch 실패 사유는 운영자에게 필요한 범위로 표시하되 raw upstream body 전체를 노출하지 않는다.
- [ ] traceId와 내부 오류는 기본 노출하지 않는다.
- [ ] `npm run lint`, `npm run build`, admin E2E가 통과한다.
