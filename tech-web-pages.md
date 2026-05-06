# Techlog Hub 웹 화면 테크스팩

## 1. 배경과 목적

Techlog Hub 웹은 여러 기업 기술 블로그의 신규 글을 최신순으로 보여주고, 사용자가 관심 직군과 주제에 맞게 빠르게 좁혀 읽을 글을 선택하게 하는 인터페이스다.

이 문서는 Next.js 웹 클라이언트의 화면 구현 기준을 정의한다. 제품 요구사항은 `docs/requirements/`, 도메인 정책은 `docs/domain-tech-spec/`, API 계약은 `docs/api/`를 기준으로 하며, 이 문서는 실제 화면을 어떻게 구성하고 어떤 데이터를 어떤 상태로 표현할지에 집중한다.

## 2. 현재 상태와 목표 상태

### 2.1 현재 구현 상태

- `apps/web`는 Next.js App Router 기반이다.
- 2026-05-06 기준 공개 메인과 글 상세는 Spring 공개 API를 호출한다.
- 구현된 공개 라우트는 `/`, `/posts/[postSlug]`, `/companies`, `/tags`, `/subscribe`다.
- `/companies`, `/tags`, `/subscribe`는 메인/상세 우선 PR의 404 방지용 경량 화면이다.
- TBlog 시안의 토큰, Pretendard 폰트, Header, 검색창, Feed Item, Sidebar, Detail 구성을 Next.js 컴포넌트로 변환했다.
- 개인화, 마이페이지, 관리자 시안 전환은 이번 범위에서 제외한다.

### 2.2 목표 구현 상태

- 공개 화면은 Spring API의 공개 조회 API를 서버 컴포넌트에서 호출한다.
- 검색, 필터, 정렬, 페이지네이션은 URL 상태와 동기화한다.
- 메인 화면은 최신 기술 블로그 글을 최신순으로 제공한다.
- 사용자는 메인 화면에서 `Frontend`, `Backend` 같은 직군 필터를 빠르게 선택할 수 있다.
- 상세 화면은 AI 요약과 원문 이동에 집중하고 내부 처리 상태를 노출하지 않는다.
- 구독 화면은 이메일 기반 구독 생성과 관리 링크 흐름을 제공한다.
- 관리자 화면은 공개 화면과 분리된 인증 흐름과 내부 운영 상태 표시를 가진다.

## 3. 모듈 구조

### 3.1 현재 패키지 구조

```text
apps/web/src/
  app/
    layout.tsx
    page.tsx
    globals.css
    posts/[postSlug]/page.tsx
    companies/page.tsx
    tags/page.tsx
    subscribe/page.tsx
    api/subscriptions/requests/route.ts
    admin/**
  features/
    public/
      api/
      components/
      types/
      utils/
    admin/
```

### 3.2 목표 패키지 구조

```text
apps/web/src/
  app/
    layout.tsx
    page.tsx
    posts/[postSlug]/page.tsx
    companies/page.tsx
    companies/[companySlug]/page.tsx
    tags/page.tsx
    tags/[tagSlug]/page.tsx
    subscribe/page.tsx
    subscriptions/verify/page.tsx
    subscriptions/manage/[manageToken]/page.tsx
    admin/login/page.tsx
    admin/page.tsx
    admin/sources/page.tsx
    admin/posts/page.tsx
    admin/posts/[id]/page.tsx
  components/
    layout/
      SiteHeader.tsx
      SiteFooter.tsx
      PageContainer.tsx
    posts/
      PostList.tsx
      PostListItem.tsx
      PostDetailSummary.tsx
      RelatedPostList.tsx
    filters/
      SearchBox.tsx
      FilterPanel.tsx
      AppliedFilterBar.tsx
      SortSelect.tsx
      Pagination.tsx
    companies/
      CompanyCard.tsx
      CompanyHeader.tsx
    tags/
      TagCard.tsx
      TagHeader.tsx
    subscriptions/
      SubscribeForm.tsx
      SubscriptionCompanyPicker.tsx
      SubscriptionManagePanel.tsx
    feedback/
      EmptyState.tsx
      ErrorState.tsx
      LoadingState.tsx
  lib/
    api/
      public-posts.ts
      public-filters.ts
      public-companies.ts
      public-tags.ts
      subscriptions.ts
      admin.ts
    routing/
      search-params.ts
```

### 3.3 의존성 경계

- `app/**/page.tsx`는 라우트 진입점이며 데이터 조회와 화면 조립을 담당한다.
- `components/**`는 표시와 상호작용을 담당하며 Spring API를 직접 호출하지 않는다.
- `lib/api/**`는 API 호출, 응답 정규화, 오류 매핑을 담당한다.
- `lib/routing/**`는 URL query parameter 파싱과 직렬화를 담당한다.
- 공개 컴포넌트와 관리자 컴포넌트는 재사용 가능한 원자 컴포넌트만 공유하고 상태 노출 정책은 분리한다.

## 4. 화면 설계 기준

### 4.1 너비와 그리드

| 항목 | 기준 |
| --- | --- |
| Header inner max width | `1200px` |
| Main content max width | `1200px` |
| Reading content max width | `760px` |
| Desktop side panel width | `320px` |
| Desktop horizontal padding | `24px` |
| Mobile horizontal padding | `18px` |
| Desktop page top padding | `48px` |
| Mobile page top padding | `32px` |

### 4.2 디자인 토큰

| Token | 값 | 용도 |
| --- | --- | --- |
| Brand | `#4263d8` | 주요 CTA, 활성 칩, 강조 텍스트 |
| Brand soft | `#eef2ff` | 선택된 필터 배경, AI 요약 박스 |
| Text strong | `#0f0f0f` | 제목, 핵심 문구 |
| Text default | `#333333` | 본문 |
| Text muted | `#666666` | 설명 |
| Border | `#e8e8e8` | 카드, 입력, 패널 구분선 |
| Page background | `#fafafa` | 전체 배경 |
| Card background | `#ffffff` | 카드와 패널 |
| Radius small | `8px` | 버튼 |
| Radius medium | `12px` | 글 목록 행 |
| Radius large | `20px` | 검색 패널, 사이드 패널 |

### 4.3 타이포그래피

- 기본 폰트는 Pretendard다.
- 메인 제목은 42px에서 52px 범위의 responsive clamp를 사용한다.
- 섹션 제목은 24px에서 28px 범위를 사용한다.
- 본문은 15px에서 17px 범위를 사용한다.
- 카드 설명은 14px에서 15px 범위를 사용한다.
- 줄 간격은 본문 기준 `1.65` 이상을 유지한다.

## 5. 공통 레이아웃 스펙

### 5.1 Header

#### 목적

사용자가 핵심 탐색 경로를 잃지 않게 하고, 언제든 아카이브와 구독으로 이동할 수 있게 한다.

#### Desktop 구조

```text
1200px max
┌────────────────────────────────────────────────────────────┐
│ Logo                 Nav: Archive Companies Tags Subscribe │
│                                      Search CTA Subscribe CTA│
└────────────────────────────────────────────────────────────┘
```

#### 표시 요소

- 좌측: 로고 마크와 `Techlog Hub`
- 중앙: 주요 내비게이션
- 우측: `탐색` 보조 CTA, `구독하기` 주요 CTA

#### 디자인

- 높이는 72px를 기본으로 한다.
- 배경은 흰색 88% 투명도와 blur를 적용할 수 있다.
- 하단에는 1px border를 둔다.
- header inner는 `max-width: 1200px`, `padding: 0 24px`를 사용한다.
- 로고 마크는 28px 정사각형, 9px radius, 브랜드 색상을 사용한다.
- 네비게이션은 pill 형태의 배경 위에 14px semibold 텍스트를 사용한다.

#### Mobile 구조

- 로고와 주요 CTA를 첫 줄에 둔다.
- 내비게이션은 두 번째 줄로 내려가거나 가로 스크롤을 허용한다.
- 화면 너비가 좁으면 보조 CTA는 숨길 수 있다.
- 주요 CTA `구독하기`는 유지한다.

#### 상태

- 현재 라우트에 해당하는 메뉴는 활성 상태를 표시한다.
- hover는 데스크톱에서만 명확히 보이게 한다.
- keyboard focus outline을 제거하지 않는다.

### 5.2 Footer

#### 목적

원문 저작권과 서비스 역할을 명확히 안내하고, 최소한의 정책 링크를 제공한다.

#### 표시 요소

- 서비스 설명: `Techlog Hub는 기업 기술 블로그의 요약과 탐색 경험을 제공합니다. 원문은 각 출처에서 확인합니다.`
- 링크: `서비스 소개`, `개인정보 처리방침`, `문의`, `소스 제안`
- 저작권 또는 연도 표시

#### 디자인

- max width는 1200px를 사용한다.
- 상단 여백은 48px 이상을 둔다.
- 텍스트는 13px, muted color를 사용한다.
- 공개 화면 footer에는 내부 운영 링크를 노출하지 않는다.

### 5.3 PageContainer

- 기본 컨테이너는 `max-width: 1200px`다.
- 글 상세는 `max-width: 760px` reading container를 사용한다.
- 목록 + 필터 구조는 desktop에서 `1fr 320px` grid를 사용한다.
- 900px 이하에서는 단일 열로 전환한다.

## 6. 런타임 아키텍처

```mermaid
flowchart TD
  Browser[Browser] --> NextApp[Next.js App Router]
  NextApp --> Layout[app/layout.tsx]
  NextApp --> PublicPages[Public route pages]
  PublicPages --> ServerFetch[lib/api public fetchers]
  ServerFetch --> SpringPublicAPI[Spring API /api/v1/public]
  SpringPublicAPI --> DB[(PostgreSQL)]
  SpringPublicAPI --> Search[(Elasticsearch - future)]
  PublicPages --> ClientIslands[Client components: SearchBox, FilterPanel, SubscribeForm]
  ClientIslands --> URLState[URL search params]
  ClientIslands --> MutationAPI[Subscription mutation API]
  MutationAPI --> SpringSubscriptionAPI[Spring API /api/v1/subscriptions]
```

```mermaid
sequenceDiagram
  participant User
  participant Browser
  participant NextPage as app/page.tsx
  participant SearchParams as lib/routing/search-params
  participant PublicPosts as lib/api/public-posts
  participant Spring as Spring /api/v1/public/posts

  User->>Browser: 메인 화면 진입 또는 필터 선택
  Browser->>NextPage: URL query 전달
  NextPage->>SearchParams: q, companies, jobs, tags, sort, page 파싱
  NextPage->>PublicPosts: fetchPosts(query)
  PublicPosts->>Spring: GET /api/v1/public/posts
  Spring-->>PublicPosts: page content + pagination
  PublicPosts-->>NextPage: normalized post list
  NextPage-->>Browser: 최신순/검색결과 목록 렌더링
```

## 7. 페이지별 테크스팩

### 7.1 `/` 메인 아카이브 화면

#### 목적

최신 기술 블로그 글을 최신순으로 보여주고, 사용자가 관심 직군과 주제로 빠르게 좁혀보게 한다.

#### 기본 데이터 조회

- API: `GET /api/v1/public/posts`
- 기본 query:
  - `sort=latest`
  - `page=0`
  - `size=24`
- 검색어가 있을 때:
  - `sort` 기본값은 `relevance`
  - 관련도 동점은 최신순으로 처리한다.

#### URL query

| Query | UI | Backend parameter |
| --- | --- | --- |
| `q` | 검색어 | `q` |
| `companies` | 기업 다중 필터 | `company` |
| `jobs` | 직군 다중 필터 | `job` |
| `tags` | 주제 태그 다중 필터 | `tag` |
| `sort` | 정렬 | `sort` |
| `page` | 페이지 번호 | `page` |

프론트 URL의 `page`는 사용자 기준 1부터 시작할 수 있다. 백엔드 API는 0부터 시작하므로 `lib/routing/search-params`에서 변환한다.

#### 주요 UI 영역

1. Page intro
   - 제목: `기업 기술 글을 빠르게 찾습니다.`
   - 설명: 여러 기업 기술 블로그, AI 요약, 직군/기업/주제 필터를 안내한다.
2. Search panel
   - 검색 input
   - 빠른 필터 칩
   - 빠른 필터에는 `전체`, `Backend`, `Frontend`, 주요 기업, 인기 태그를 우선 배치한다.
3. Applied filter bar
   - 현재 검색어와 필터를 표시한다.
   - 각 조건은 개별 삭제 가능해야 한다.
4. Main list
   - 최신 글 목록을 카드 또는 row 형태로 표시한다.
   - 기본 정렬은 최신순이다.
5. Side filter panel
   - 기업
   - 직군
   - 주제 태그
6. Pagination
   - 24건 단위 페이지 이동을 제공한다.

#### 글 목록 아이템 표시 필드

| UI field | Source field | 표시 기준 |
| --- | --- | --- |
| 기업명 | `company.name` | 브랜드색 텍스트 |
| 출처명 | `source.name` 또는 목록 응답의 source summary | muted 텍스트 |
| 발행일 | `publishedAt` | `YYYY.MM.DD` |
| 읽기 시간 | 프론트 계산 또는 API 제공 | 없으면 숨김 |
| 제목 | `title` | 2줄 이하 권장 |
| 요약 미리보기 | `summaryPreview` | 없으면 준비 중 문구 |
| 직군 | `jobCategories` | 칩 |
| 태그 | `topicTags` | 칩 |

#### 프론트 책임

- URL query 파싱과 직렬화
- 입력값 debounce 또는 submit 처리
- 선택된 필터 UI 표현
- 빈 상태, 로딩 상태, 오류 상태 표현
- 모바일 필터 UI 전환
- API 응답을 표시 모델로 정규화

#### 백엔드 책임

- 최신순 정렬
- 관련도 정렬
- 검색어 token AND 처리
- 필터 그룹 내 OR, 그룹 간 AND 처리
- 페이지네이션
- 총 결과 수 제공

#### 상태 처리

| 상태 | 화면 처리 |
| --- | --- |
| initial | 최신순 글 목록 표시 |
| loading | 기존 목록 유지 또는 skeleton 표시 |
| empty | 적용 조건 요약 + 조건 초기화 CTA |
| error | 재시도 CTA + 일반 오류 문구 |
| invalid query | 잘못된 필터는 무시하고 정규화된 URL로 대체 |

#### 수용 기준

- 첫 진입 시 최신 글이 최신순으로 보인다.
- 사용자는 `Backend`, `Frontend`를 빠르게 선택할 수 있다.
- 검색어와 필터는 새로고침 후에도 유지된다.
- 공개 화면에 `summaryState`, `processingState` 같은 내부 이름이 직접 보이지 않는다.

### 7.2 `/posts/{postSlug}` 글 상세 화면

#### 목적

사용자가 원문으로 이동하기 전에 AI 요약과 핵심 포인트로 글의 가치를 판단하게 한다.

#### 데이터 조회

- API: `GET /api/v1/public/posts/{slug}`
- 관련 글 API는 후속으로 `GET /api/v1/public/posts/{slug}/related`를 추가할 수 있다.
- MVP에서는 같은 기업 또는 같은 태그 기반으로 목록 API를 재사용할 수 있다.

#### 주요 UI 영역

1. Detail header
   - 기업명
   - 출처명
   - 발행일
   - 제목
   - 직군/태그 칩
   - 원문 보기 CTA
   - 이 기업 구독 CTA
2. AI summary
   - headline 또는 요약 본문
   - bullet list
   - AI 요약 안내 문구
3. Helpful context
   - 이 글이 유용한 사람
   - 함께 보면 좋은 글

#### 표시 금지

- `summaryState`
- `processingState`
- `visibilityState`
- 요약 실패 내부 사유
- 수집 실패 로그
- 운영자 메모

#### 요약 상태 UI 매핑

| API state | 사용자 표시 |
| --- | --- |
| `ready` | 요약 본문 표시 |
| `pending` | `AI 요약을 준비하고 있어요.` |
| `failed` | `요약을 준비하고 있어요. 원문은 바로 확인할 수 있습니다.` |
| `hidden` | 요약 섹션 숨김 또는 원문 CTA만 표시 |

#### 수용 기준

- 원문 보기 CTA가 첫 화면 안에 있어야 한다.
- 상세 화면 reading width는 760px 내외다.
- 사용자는 원문 전문 없이도 글 주제를 이해할 수 있어야 한다.

### 7.3 `/companies` 기업 목록 화면

#### 목적

사용자가 관심 기업을 찾고 기업 상세 또는 구독으로 이동하게 한다.

#### 데이터 조회

- API 후보: `GET /api/v1/public/companies`
- 필터 메타데이터 API `GET /api/v1/public/filters`의 companies를 임시로 재사용할 수 있다.

#### 표시 필드

- 기업명
- 출처 블로그명
- 기업 설명
- 아카이브 글 수
- 최신 글 발행일
- 대표 직군/태그
- 구독 CTA

#### 레이아웃

- desktop: 3열 grid
- tablet: 2열 grid
- mobile: 1열 list
- 카드 높이는 내용에 따라 늘어나되 같은 행에서 과도한 편차가 없게 한다.

#### 수용 기준

- 기업 카드에는 운영 상태를 노출하지 않는다.
- 기업 검색 또는 필터를 통해 관심 기업을 찾을 수 있다.

### 7.4 `/companies/{companySlug}` 기업 상세 화면

#### 목적

특정 기업의 최신 글과 대표 태그를 제공한다.

#### 데이터 조회

- 기업 정보: `GET /api/v1/public/companies/{companySlug}`
- 기업 글 목록: `GET /api/v1/public/companies/{companySlug}/posts`

#### 주요 UI 영역

- 기업 header
- 대표 태그
- 구독 CTA
- 최신 글 목록
- 관련 태그 또는 함께 보는 기업

#### 수용 기준

- 사용자는 해당 화면이 특정 기업에 고정된 목록임을 명확히 인지한다.
- 목록 정렬과 페이지네이션은 메인 화면과 동일한 규칙을 따른다.

### 7.5 `/tags` 태그 목록 화면

#### 목적

사용자가 기술 주제를 먼저 선택해 글을 탐색하게 한다.

#### 데이터 조회

- API 후보: `GET /api/v1/public/tags`
- MVP에서는 `GET /api/v1/public/filters`의 tags를 재사용할 수 있다.

#### 표시 필드

- 태그명
- 설명
- 연결된 글 수
- 연결 직군
- 인기 여부

#### 수용 기준

- 태그명은 정규화된 공식 명칭을 사용한다.
- 태그 카드는 짧고 읽기 쉬워야 한다.

### 7.6 `/tags/{tagSlug}` 태그 상세 화면

#### 목적

특정 태그에 해당하는 글만 모아 보여준다.

#### 데이터 조회

- 태그 정보: `GET /api/v1/public/tags/{tagSlug}`
- 태그 글 목록: `GET /api/v1/public/tags/{tagSlug}/posts`

#### 주요 UI 영역

- 태그 header
- 연결 글 수
- 관련 기업
- 함께 쓰이는 태그
- 글 목록

#### 수용 기준

- 태그 조건은 URL에 드러나고 해제 가능해야 한다.
- 기업과 직군 필터를 추가로 조합할 수 있다.

### 7.7 `/subscribe` 구독 시작 화면

#### 목적

사용자가 이메일과 관심 기업을 선택해 구독을 시작하게 한다.

#### 데이터 조회와 mutation

- 기업 선택 목록: `GET /api/v1/public/companies` 또는 `GET /api/v1/public/filters`
- 구독 생성 요청: `POST /api/v1/subscriptions/requests`

#### 주요 UI 영역

- 이메일 입력
- 관심 기업 선택
- 선택 기업 요약
- 알림 방식 안내
- 개인정보 안내
- 구독 요청 CTA

#### 상태 처리

| 상태 | 화면 처리 |
| --- | --- |
| invalid email | 이메일 형식 안내 |
| no company selected | 최소 1개 기업 선택 안내 |
| duplicate subscription | 이미 구독 중인 기업 안내 |
| submitted | 확인 메일 발송 완료 안내 |
| error | 재시도 CTA |

#### 수용 기준

- 로그인 없이 구독을 요청할 수 있다.
- 확인 메일을 누르기 전에는 활성 구독으로 표현하지 않는다.
- 이메일은 화면에서 필요한 경우 외에는 마스킹한다.

### 7.8 `/subscriptions/verify` 구독 확인 화면

#### 목적

이메일 확인 링크 처리 결과를 보여준다.

#### 데이터 처리

- API 후보: `POST /api/v1/subscriptions/verify`
- URL query: `token`

#### 상태 처리

- 성공
- 만료
- 이미 사용됨
- 유효하지 않음

#### 수용 기준

- 토큰 원문을 화면에 표시하지 않는다.
- 실패 시 재발송 또는 구독 화면 이동 CTA를 제공한다.

### 7.9 `/subscriptions/manage/{manageToken}` 구독 관리 화면

#### 목적

로그인 없이 관리 링크로 구독 기업을 관리한다.

#### 데이터 조회와 mutation

- 조회: `GET /api/v1/subscriptions/manage`
- 추가: `POST /api/v1/subscriptions/manage/companies`
- 삭제: `DELETE /api/v1/subscriptions/manage/companies/{companySlug}`
- 전체 해지: `POST /api/v1/subscriptions/manage/unsubscribe`
- 프론트 route의 `{manageToken}`은 API path에 다시 넣지 않고 `Authorization: Bearer <manageToken>` header로 전달한다.

#### 표시 정보

- 마스킹된 이메일
- 구독 중인 기업
- 추가 가능한 기업
- 저장 결과
- 전체 해지 CTA

#### 수용 기준

- 삭제와 전체 해지는 확인 단계를 가진다.
- 관리 토큰은 표시 텍스트나 로그에 노출하지 않는다.

### 7.10 관리자 화면

#### 목적

운영자가 수집 소스, 글 게시 상태, 요약 실패, 태그 보정을 관리한다.

상세 구현 설계는 [관리자 프론트 구현 설계](admin-frontend-implementation-spec)와 [관리자 프론트 화면 설계](admin-frontend-screen-design-spec)를 기준으로 한다.

#### 대상 라우트

- `/admin/login`
- `/admin`
- `/admin/sources`
- `/admin/posts`
- `/admin/posts/{id}`

#### 공개 화면과의 차이

- 관리자 화면은 내부 상태를 노출할 수 있다.
- 관리자 화면은 인증이 필수다.
- 관리자 화면 액션은 실수 방지를 위해 확인 단계를 제공한다.
- 공개 화면 컴포넌트를 그대로 가져와 내부 상태를 노출하는 방식은 금지한다.

## 8. 데이터 표시 모델

### 8.1 PublicPostListItem

```ts
type PublicPostListItem = {
  slug: string;
  title: string;
  companyName: string;
  companySlug: string;
  sourceName: string;
  publishedAtLabel: string;
  readingTimeLabel?: string;
  summaryPreview: string;
  jobCategories: Array<{ code: string; label: string }>;
  topicTags: Array<{ slug: string; label: string }>;
};
```

### 8.2 PublicPostDetail

```ts
type PublicPostDetail = PublicPostListItem & {
  originUrl: string;
  summary: {
    headline?: string;
    bullets: string[];
    body?: string;
    notice: string;
  } | null;
  summaryDisplayState: "ready" | "preparing" | "hidden";
};
```

`summaryDisplayState`는 프론트 표시 모델이다. API의 내부 상태명을 그대로 공개 UI에 전달하지 않는다.

## 9. 설정 계약

### 9.1 환경 변수

| Name | Scope | Required | 설명 |
| --- | --- | --- | --- |
| `API_BASE_URL` | server | yes | Spring API base URL |
| `NEXT_PUBLIC_SITE_URL` | browser/server | yes | canonical URL, 공유 링크 생성 |
| `NEXT_PUBLIC_ENABLE_ADMIN` | browser/server | no | 로컬 또는 preview에서 관리자 UI 노출 제어 |
| `NEXT_PUBLIC_PROTOTYPE_MODE` | browser/server | no | 정적 프로토타입 데이터 사용 여부 |

### 9.2 API 호출 규칙

- 서버 컴포넌트에서 호출 가능한 공개 조회는 `API_BASE_URL`을 사용한다.
- 브라우저에서 직접 호출하는 mutation은 Next route handler를 경유하거나 CORS와 CSRF 정책을 명확히 한다.
- API 오류는 공통 `ErrorState` 표시 모델로 변환한다.

## 10. 확장과 마이그레이션 전략

### 10.1 프로토타입에서 API 연동으로 전환

1. `prototype.ts` 데이터를 유지한 상태에서 `lib/api/public-posts.ts`를 추가한다.
2. 동일한 표시 모델을 반환하도록 정규화 함수를 작성한다.
3. 각 page는 정적 데이터 import 대신 API fetcher를 호출한다.
4. API 장애 시 프로토타입 fallback은 production에서 사용하지 않는다.

### 10.2 검색 고도화

- MVP는 Spring API 검색을 사용한다.
- Elasticsearch 도입 후에도 프론트 URL query와 표시 모델은 유지한다.
- 관련도 점수는 공개 화면에 노출하지 않는다.
- 검색 설명이 필요한 경우 `관련도순` 정도로만 표현한다.

### 10.3 관리자 화면 확장

- 관리자 화면은 MVP 이후 권한 세분화 가능성을 고려해 route group을 분리한다.
- 운영 액션은 audit log와 연결될 수 있도록 action result를 명확히 표시한다.

## 11. 검증 기준

### 11.1 정적 검증

```bash
cd apps/web
npm run lint
npm run build
```

### 11.2 화면 검증

필수 캡처 화면:

- `/`
- `/posts/{postSlug}`
- `/companies`
- `/companies/{companySlug}`
- `/tags`
- `/subscribe`

캡처는 `docs/references/prototype-screenshots/` 또는 버전 디렉터리에 저장한다.

### 11.3 E2E 후보

- 메인 화면에서 `Backend` 필터를 선택하면 URL과 목록이 갱신된다.
- 메인 화면에서 검색어 입력 후 관련도순 목록이 표시된다.
- 글 상세에서 원문 링크가 표시된다.
- 기업 상세에서 해당 기업 글만 표시된다.
- 구독 화면에서 이메일 형식 오류가 표시된다.
- 구독 화면에서 기업 미선택 오류가 표시된다.

## 12. 리뷰 체크리스트

- [ ] header와 main container max width가 1200px 기준으로 유지된다.
- [ ] 글 상세 reading width가 760px 내외로 유지된다.
- [ ] 공개 화면에 내부 상태명이 노출되지 않는다.
- [ ] 메인 화면 기본 정렬은 최신순이다.
- [ ] `Frontend`, `Backend` 직군 필터가 빠르게 선택 가능하다.
- [ ] 검색, 필터, 정렬, 페이지네이션이 URL과 동기화된다.
- [ ] 모바일에서 필터와 CTA가 가려지지 않는다.
- [ ] 원문 링크는 명확하고 안전한 외부 링크 속성을 가진다.
- [ ] 구독 관리 토큰이 화면에 노출되지 않는다.
- [ ] `npm run lint`와 `npm run build`가 통과한다.

