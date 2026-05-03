# 관리자 프론트 화면 설계

## 방향

관리자 화면은 공개 화면보다 밀도가 높다.
다만 한 화면에 모든 운영 정보를 넣지 않고, 현재 API가 제공하는 정보만 명확하게 배치한다.

디자인 방향:

- 깔끔한 흰색 기반
- 작은 카드와 테이블 중심
- 상태 badge로 빠른 판단
- 위험 액션은 후속 API 전까지 미노출
- 내부 상태는 노출하되 민감 정보는 숨김
- 토스식 간결한 문장과 명확한 CTA

## 공통 레이아웃

### Admin Shell

```text
┌──────────────────────────────────────────────────────────────┐
│ Top bar 64px                                                  │
├───────────────┬──────────────────────────────────────────────┤
│ Side nav 232px│ Content max 1180px                            │
│               │                                              │
│ 홈            │ Page title                                   │
│ 소스          │ Filter bar                                   │
│ 글            │ Main table / detail                          │
│               │ Pagination / side panel                      │
└───────────────┴──────────────────────────────────────────────┘
```

| 항목 | 기준 |
| --- | --- |
| Top bar height | `64px` |
| Side nav width | `232px` |
| Content max width | `1180px` |
| Content padding desktop | `32px` |
| Content padding mobile | `20px` |
| Table row height | `64px` |
| Card radius | `18px` |
| Input height | `44px` |
| Button height | `40px` |

### 색상

| Token | 값 | 용도 |
| --- | --- | --- |
| Admin blue | `#2563eb` | 활성 메뉴, primary CTA |
| Surface | `#ffffff` | card/table |
| Page | `#f7f8fa` | 전체 배경 |
| Text strong | `#111827` | 제목 |
| Text default | `#374151` | 본문 |
| Text muted | `#6b7280` | 보조 정보 |
| Border | `#e5e7eb` | 경계 |
| Success | `#16a34a` | 승인, 게시, 완료 |
| Warning | `#d97706` | 검수 필요, 요약 실패 |
| Danger | `#dc2626` | 차단, 거절 |
| Info | `#2563eb` | 수집됨, 대기 |
| Neutral | `#64748b` | 초안, 없음 |

### Typography

| 용도 | 크기 | 굵기 |
| --- | --- | --- |
| Page title | `28px` | `700` |
| Section title | `18px` | `700` |
| Table header | `13px` | `600` |
| Table body | `14px` | `500` |
| Caption | `12px` | `500` |
| Form label | `13px` | `600` |

## 공통 컴포넌트

### Admin Top Bar

표시:

- 좌측 서비스명: `T-Log Admin`
- 현재 환경 badge: `Local`, `Preview`, `Production`
- 우측 관리자 이메일
- 로그아웃 버튼

동작:

- 로그아웃 클릭 시 확인 없이 즉시 실행한다.
- 로그아웃 실패 시에도 local cookie를 제거하고 로그인으로 이동한다.

### Side Nav

메뉴:

| Label | Route | 상태 |
| --- | --- | --- |
| 홈 | `/admin` | MVP |
| 소스 | `/admin/sources` | MVP |
| 글 | `/admin/posts` | MVP |
| 실패 작업 | `/admin/jobs` | 후속 |

후속 메뉴는 기본 숨김 처리한다.
보여야 한다면 disabled 상태와 `후속 API` tooltip을 사용한다.

### Status Badge

형태:

- 높이 `26px`
- 좌우 padding `10px`
- radius `999px`
- text `12px`

색상:

| Tone | Background | Text |
| --- | --- | --- |
| success | `#dcfce7` | `#166534` |
| warning | `#fef3c7` | `#92400e` |
| danger | `#fee2e2` | `#991b1b` |
| info | `#dbeafe` | `#1e40af` |
| neutral | `#f1f5f9` | `#475569` |

### Table

규칙:

- header는 sticky 처리하지 않는다.
- desktop에서는 full table 사용.
- 900px 이하에서는 table을 card list로 전환.
- 긴 제목은 2줄에서 말줄임.
- URL은 원문 domain 또는 `원문 열기` 링크로 축약.
- row click은 상세 이동에 사용.
- row 안 외부 링크 클릭은 row click과 충돌하지 않게 event 처리.

### Pagination

표시:

- 현재 페이지
- 전체 페이지
- 이전/다음
- 첫/마지막 이동은 MVP에서 생략 가능

규칙:

- UI page는 1부터 표시.
- API page는 0부터 전달.

### Empty State

구성:

- 짧은 제목
- 조건 요약
- 필터 초기화 CTA

예시:

- `조건에 맞는 소스가 없습니다.`
- `조건에 맞는 글이 없습니다.`

### Error State

구성:

- 짧은 제목
- 사용자 문구
- 재시도 CTA

traceId는 기본 숨김.
개발 환경에서만 접힘 영역에 표시한다.

## `/admin/login`

### 목적

관리자 계정으로 콘솔에 진입한다.

### 레이아웃

```text
┌────────────────────────────────────────────┐
│                                            │
│                  T-Log Admin               │
│          기술 블로그 운영 콘솔             │
│                                            │
│          ┌──────────────────────┐          │
│          │ 이메일               │          │
│          │ 비밀번호             │          │
│          │ 로그인               │          │
│          └──────────────────────┘          │
│                                            │
└────────────────────────────────────────────┘
```

### 표시 요소

| 요소 | 기준 |
| --- | --- |
| 서비스명 | `T-Log Admin` |
| 설명 | `기술 블로그 운영 콘솔` |
| 이메일 input | `admin@techloghub.local` placeholder 금지 |
| 비밀번호 input | password type |
| 로그인 버튼 | primary |
| 오류 메시지 | form 하단 |

placeholder는 실제 계정을 유추하게 만들지 않는다.
예시는 label이나 도움말에도 넣지 않는다.

### 상태

| 상태 | 화면 |
| --- | --- |
| 초기 | 빈 form |
| 입력 오류 | input 하단 field message |
| 로그인 중 | 버튼 loading, form disabled |
| 인증 실패 | `이메일 또는 비밀번호가 올바르지 않습니다.` |
| 잠금 | `로그인이 잠시 제한되었습니다. 잠시 후 다시 시도해 주세요.` |
| 서버 오류 | `일시적으로 로그인할 수 없습니다.` |

### 수용 기준

- 로그인 실패 시 계정 존재 여부를 구분하지 않는다.
- 성공 후 `/admin`으로 이동한다.
- 이미 로그인된 상태로 접근하면 `/admin`으로 이동한다.
- 토큰은 화면과 client storage에 남지 않는다.

## `/admin`

### 목적

운영자가 현재 가능한 관리자 기능으로 빠르게 이동한다.
현재 backend dashboard metric API가 없으므로 MVP에서는 링크 중심 홈으로 구성한다.

### 레이아웃

```text
Page title: 운영 홈

┌──────────────┐ ┌──────────────┐
│ 소스 관리     │ │ 글 관리       │
│ 승인 상태 확인│ │ 게시 상태 확인 │
└──────────────┘ └──────────────┘

최근 운영 기준
┌────────────────────────────────────────────┐
│ 현재 제공 API: 인증, 소스 목록, 글 목록/상세 │
└────────────────────────────────────────────┘
```

### 카드

| 카드 | CTA | 설명 |
| --- | --- | --- |
| 소스 관리 | 소스 보기 | 기업 기술 블로그 소스 상태 확인 |
| 글 관리 | 글 보기 | 수집 글의 게시/요약/분류 상태 확인 |

### 후속 metric

Metric API가 생기면 아래 순서로 추가한다.

1. 검수 필요 글 수
2. 요약 실패 글 수
3. 승인 대기 소스 수
4. 최근 수집 실패 수

### 수용 기준

- 없는 API의 수치를 임의 mock으로 표시하지 않는다.
- 사용자는 소스와 글 목록으로 1클릭 이동할 수 있다.

## `/admin/sources`

### 목적

수집 소스 상태를 검색하고 확인한다.

### 레이아웃

```text
Page title: 소스 관리
Description: 수집 대상 기술 블로그 소스를 확인합니다.

┌────────────────────────────────────────────────────────────┐
│ 검색 input                  상태 select        초기화      │
└────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────┐
│ 기업 │ 소스명 │ 타입 │ 상태 │ RSS │ 마지막 수집 │ 생성일 │
├────────────────────────────────────────────────────────────┤
│ ...                                                        │
└────────────────────────────────────────────────────────────┘

Pagination
```

### 필터

| UI | URL query | API query | 기본 |
| --- | --- | --- | --- |
| 검색어 | `q` | `q` | 없음 |
| 상태 | `status` | `status` | 전체 |
| 페이지 | `page` | `page - 1` | 1 |
| 페이지 크기 | `size` | `size` | 50 |

상태 옵션:

- 전체
- 승인 대기
- 승인됨
- 일시 정지
- 거절됨

### 컬럼

| 컬럼 | 표시 |
| --- | --- |
| 기업 | `companyName` |
| 소스명 | `name`, homepage link |
| 타입 | `RSS`, `Atom`, `HTML` |
| 상태 | status badge |
| Feed | feed URL domain 또는 없음 |
| 마지막 수집 | 상대/절대 시각 |
| 생성일 | `YYYY.MM.DD HH:mm` |

### Row 상세 표시

row 확장 또는 모바일 카드에서는 다음을 추가 표시한다.

- homepage URL
- feed URL
- review reason

### 액션

현재 API 기준 활성 액션:

- homepage 열기
- feed URL 복사

후속 API 전까지 비활성 액션:

- 승인
- 일시 정지
- 거절
- 테스트 수집

비활성 액션은 화면 기본 영역에 두지 않는다.
상세 action menu가 생긴 뒤 `후속 API` tooltip으로 표시한다.

### 상태 처리

| 상태 | 화면 |
| --- | --- |
| loading | table skeleton 8 rows |
| empty | `조건에 맞는 소스가 없습니다.` |
| invalid status | filter error, 전체로 재설정 CTA |
| 401 | login redirect |
| 500 | error state와 재시도 |

### 모바일

900px 이하:

- table 대신 source card list 사용.
- 카드 상단에 기업과 상태 badge.
- URL은 한 줄 말줄임.
- 필터는 상단 sheet 또는 접힘 패널.

## `/admin/posts`

### 목적

수집된 글의 운영 상태를 검색하고 상세로 이동한다.

### 레이아웃

```text
Page title: 글 관리
Description: 수집 글의 게시, 분류, 요약 상태를 확인합니다.

┌────────────────────────────────────────────────────────────┐
│ 검색 input                                                 │
│ 기업 input │ 게시 상태 │ 처리 상태 │ 요약 상태 │ 초기화   │
└────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────┐
│ 제목 │ 기업 │ 출처 │ 발행일 │ 게시 │ 처리 │ 요약 │ 원문 │
├────────────────────────────────────────────────────────────┤
│ ...                                                        │
└────────────────────────────────────────────────────────────┘
```

### 필터

| UI | URL query | API query |
| --- | --- | --- |
| 검색어 | `q` | `q` |
| 기업 slug | `company` | `company` |
| 처리 상태 | `processing` | `processingState` |
| 게시 상태 | `visibility` | `visibilityState` |
| 요약 상태 | `summary` | `summaryState` |
| 페이지 | `page` | `page - 1` |
| 페이지 크기 | `size` | `size` |

기업 필터는 MVP에서 text input 또는 combobox로 시작한다.
기업 목록 API가 붙으면 combobox를 기본으로 전환한다.

### 컬럼

| 컬럼 | 표시 |
| --- | --- |
| 제목 | title, slug 보조 표시 |
| 기업 | companyName |
| 출처 | sourceName |
| 발행일 | `YYYY.MM.DD` |
| 수집일 | `YYYY.MM.DD HH:mm` |
| 게시 | visibility badge |
| 처리 | processing badge |
| 요약 | summary badge |
| 원문 | 외부 링크 |

제목 row click은 상세 이동이다.
원문 링크는 새 탭으로 연다.

### 우선 정렬 표시

API는 최신 발행일 순으로 내려온다.
프론트에서는 별도 정렬 UI를 제공하지 않는다.
정렬 API가 생기면 `sort` query를 추가한다.

### 상태 처리

| 상태 | 화면 |
| --- | --- |
| loading | table skeleton |
| empty | 조건 요약과 초기화 CTA |
| invalid enum | 해당 필터를 제거하는 CTA |
| 401 | login redirect |
| 404 | 목록에서는 발생하지 않음 |
| 500 | 재시도 |

### 모바일

카드 구성:

```text
제목
기업 · 출처 · 발행일
[게시 badge] [처리 badge] [요약 badge]
원문 열기  상세 보기
```

카드는 클릭 영역을 분리한다.
외부 링크와 상세 이동이 겹치면 안 된다.

## `/admin/posts/[postId]`

### 목적

하나의 글 메타데이터와 운영 상태를 확인한다.

### 현재 API 표시 범위

현재 상세 API는 아래만 제공한다.

- id
- slug
- title
- originUrl
- canonicalUrl
- companySlug
- companyName
- sourceName
- publishedAt
- collectedAt
- processingState
- visibilityState
- reviewReason
- jobCategories
- topicTags

현재 API에는 AI 요약 본문과 summary state가 없다.
상세 화면에서 요약 본문을 임의 생성하거나 mock으로 표시하지 않는다.

### 레이아웃

```text
┌───────────────────────────────────────────────┬──────────────┐
│ Main                                          │ Side panel   │
│ 제목                                          │ 상태         │
│ 원문 URL                                      │ 게시 badge   │
│ canonical URL                                 │ 처리 badge   │
│ 기업, 출처, 발행/수집 시각                    │ 원문 열기    │
│ 직군, 태그                                    │              │
│ 검토 사유                                     │              │
└───────────────────────────────────────────────┴──────────────┘
```

### Main 영역

| 섹션 | 표시 |
| --- | --- |
| Header | title, company, source |
| URL | origin URL, canonical URL |
| Time | publishedAt, collectedAt |
| Taxonomy | job category chips, topic tag chips |
| Review | reviewReason가 있을 때만 표시 |

### Side panel

| 요소 | 표시 |
| --- | --- |
| 게시 상태 | visibility badge |
| 처리 상태 | processing badge |
| 원문 열기 | primary link |
| 목록으로 | secondary link |

### 후속 영역

아래 영역은 API가 구현되면 추가한다.

- 요약 본문
- 요약 재생성
- 게시/숨김/차단
- 직군/태그 수정
- 운영자 메모
- 중복 후보

현재 화면에서는 `후속 API 준비 중` 같은 내부 안내를 과하게 노출하지 않는다.
필요하면 문서 또는 개발 preview에서만 확인한다.

### 상태 처리

| 상태 | 화면 |
| --- | --- |
| loading | detail skeleton |
| 401 | login redirect |
| 404 | `글을 찾을 수 없습니다.` |
| 500 | error state와 재시도 |

## Dialog와 Toast

### Toast

MVP 사용처:

- 로그인 성공 후 toast 생략
- 로그아웃 완료
- feed URL 복사
- error 재시도 실패

형식:

```text
작업 결과를 짧게 표시합니다.
```

예시:

- `로그아웃했습니다.`
- `Feed URL을 복사했습니다.`
- `목록을 불러오지 못했습니다.`

### Dialog

MVP에서는 위험 mutation이 없으므로 확인 dialog를 최소화한다.
후속 mutation API부터 아래 기준을 적용한다.

| 액션 | Dialog |
| --- | --- |
| 소스 거절 | 사유 입력 필수 |
| 글 차단 | 사유 입력 필수 |
| 요약 재생성 | 확인 |
| 전체 재수집 | 확인 |

## 접근성

- 모든 filter control은 label을 가진다.
- badge 색상만으로 상태를 구분하지 않는다.
- table row click 외에 명시적 상세 링크를 제공한다.
- 외부 링크는 `새 탭` 안내를 screen reader label에 포함한다.
- keyboard focus ring을 제거하지 않는다.
- error message는 form control과 연결한다.

## 빈 값 표시

| 값 | 표시 |
| --- | --- |
| `null` feed URL | `없음` |
| `null` lastCollectedAt | `수집 전` |
| 빈 jobCategories | `미분류` |
| 빈 topicTags | `태그 없음` |
| `null` reviewReason | 표시하지 않음 |

## 날짜 표시

| 값 | 표시 |
| --- | --- |
| 오늘 | `오늘 HH:mm` |
| 올해 | `MM.DD HH:mm` |
| 과거 연도 | `YYYY.MM.DD HH:mm` |
| 상세 tooltip | ISO 원본 또는 `YYYY.MM.DD HH:mm:ss` |

시간대는 사용자 locale 기준으로 표시한다.
API 원본은 UTC ISO 문자열이다.

## 구현 검수

- 로그인 화면에서 token이 노출되지 않는다.
- 인증이 없으면 `/admin/posts`가 login으로 이동한다.
- sources table이 status, q, page를 URL에 유지한다.
- posts table이 q, company, processing, visibility, summary, page를 URL에 유지한다.
- 상세 화면은 현재 API가 제공하지 않는 요약 본문을 표시하지 않는다.
- 모바일에서 table이 가로 스크롤만으로 방치되지 않는다.
- 상태 badge는 label과 color가 모두 의미를 가진다.
- 없는 mutation action이 활성 버튼으로 보이지 않는다.
