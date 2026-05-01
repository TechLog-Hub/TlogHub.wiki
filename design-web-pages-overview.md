# Techlog Hub 화면 디자인 테크스팩

## 1. 문서 목적

이 문서는 Techlog Hub 웹사이트의 화면 구성, 레이아웃, 시각 위계, UI/UX 디자인 기준을 정의한다.

대상 독자는 UI/UX 디자이너다. 이 문서만 보고도 Figma 와이어프레임, 고충실도 시안, 클릭 프로토타입을 만들 수 있어야 한다.

이 문서는 구현 코드 구조나 API 세부 구현을 설명하지 않는다. 구현 관점의 화면 테크스팩은 `docs/spec/tech/tech-search`를 기준으로 한다.

## 1.1 상세 문서 구성

이 `tech-search`는 전체 디자인 방향과 상위 구조를 정의한다. 실제 화면을 그릴 때는 아래 상세 스펙을 함께 확인한다.

- `design-common-layout-components`
  Header, Footer, Search Box, Feed Item, Chip, Sidebar, Toast, Empty/Error/Loading 상태를 정의한다.
- `design-main-page`
  메인 페이지의 Google식 단일 검색, 뉴스 피드형 최신 글, 오른쪽 보조 정보 sidebar를 상세 정의한다.
- `design-post-detail-page`
  글 상세 페이지의 돌아가기, 메타 정보, AI 요약, 원문 이동, 관련 글을 상세 정의한다.
- `design-exploration-pages`
  기업 목록, 기업 상세, 태그 목록, 태그 상세 화면을 상세 정의한다.
- `design-subscription-pages`
  구독 시작, 구독 확인, 구독 관리 화면을 상세 정의한다.
- `design-admin-pages`
  관리자 로그인, 대시보드, 소스 관리, 글 관리, 글 운영 상세 화면을 상세 정의한다.
- `design-consolidated-spec`
  상세 문서들의 내용을 하나로 합친 전체 통합 스펙이다.

## 2. 디자인 목표

### 2.1 서비스 인상

Techlog Hub는 기술 콘텐츠 탐색 서비스다. 사용자는 공부할 글, 트렌드를 파악할 글, 업무에 참고할 글을 빠르게 찾고 싶어 한다.

화면은 기술 블로그 메타데이터를 많이 보여주는 대시보드가 아니라, 검색과 최신 피드 중심의 가벼운 아카이브여야 한다.

### 2.2 디자인 키워드

- 간결함
- 명확한 탐색
- 낮은 인지 부하
- 빠른 판단
- 신뢰감
- 콘텐츠 중심

### 2.3 지양하는 방향

- 랜딩 페이지처럼 큰 히어로를 두지 않는다.
- 첫 화면에 설명 문구를 과하게 넣지 않는다.
- 카드 안에 카드가 중첩된 구조를 피한다.
- 운영 상태, 처리 상태, 관리자용 메타데이터를 공개 화면에 노출하지 않는다.
- 필터와 보조 기능을 한 번에 모두 보여줘 사용자를 압도하지 않는다.

## 3. 디자인 시스템 기준

### 3.1 기준 디자인 시스템

루트의 `Tech Blog Design System.zip`을 기준으로 한다.

핵심 방향:

- Toss식으로 명확하고 조용한 인터페이스
- Pretendard 기반의 읽기 좋은 타이포그래피
- 흰색과 연한 회색 배경을 중심으로 한 낮은 피로도
- 브랜드 블루는 행동과 선택 상태에만 제한적으로 사용

### 3.2 컬러

| 용도 | 값 | 사용 기준 |
| --- | --- | --- |
| Brand | `#4263d8` | 주요 CTA, 활성 상태, 강조 링크 |
| Brand soft | `#eef2ff` | 선택된 칩, AI 요약 박스, 구독 상태 |
| Text primary | `#0f0f0f` | 페이지 제목, 글 제목 |
| Text secondary | `#333333` | 본문 |
| Text muted | `#666666` | 설명, 보조 정보 |
| Text subtle | `#999999` | 날짜, 출처 보조 정보 |
| Border | `#e8e8e8` | 입력, 카드, 패널 경계 |
| Page background | `#fafafa` | 전체 배경 |
| Surface | `#ffffff` | 카드, 검색 박스, 패널 |

### 3.3 타이포그래피

| 요소 | Desktop | Mobile | Weight |
| --- | --- | --- | --- |
| Header logo | 18px | 17px | 700 |
| Main search input | 24px | 20px | 500 |
| Page title | 42px | 32px | 700 |
| Section title | 24px | 22px | 700 |
| Feed item title | 22px | 20px | 700 |
| Body text | 16px | 15px | 400 |
| Metadata | 13px | 13px | 600 |
| Chip | 14px | 13px | 600 |

본문 줄 높이는 1.65 이상을 기본으로 한다.

### 3.4 Radius와 Shadow

| 요소 | Radius | Shadow |
| --- | --- | --- |
| Header logo mark | 9px | 없음 |
| Search box | 999px | 약한 그림자 허용 |
| Button | 8px | 없음 |
| Chip | 999px | 없음 |
| Feed item | 16px | hover 시 약한 그림자 |
| Sidebar panel | 20px | 없음 또는 매우 약함 |
| Detail summary box | 20px | 없음 |

그림자는 깊이를 만들기보다 hover와 focus 구분 용도로만 사용한다.

## 4. 화면 폭과 레이아웃 시스템

### 4.1 기본 폭

| 영역 | 기준 |
| --- | --- |
| Header content max width | 1200px |
| Page max width | 1200px |
| Home search max width | 720px |
| Home feed column | 760px |
| Home right sidebar | 300px |
| Home grid gap | 32px |
| Detail reading width | 760px |
| Mobile horizontal padding | 18px |
| Desktop horizontal padding | 24px |

### 4.2 Breakpoint

| 이름 | 폭 | 디자인 기준 |
| --- | --- | --- |
| Mobile | 360px-767px | 단일 열, 검색 우선 |
| Tablet | 768px-1023px | 단일 열 또는 2열 카드 |
| Desktop | 1024px-1439px | 피드 + 우측 보조 정보 |
| Wide Desktop | 1440px 이상 | 1200px 중앙 고정 |

### 4.3 페이지 공통 여백

- Header 아래 첫 콘텐츠는 48px 아래에서 시작한다.
- 메인 검색 화면은 상단 설명을 제거하므로 검색 영역이 첫 콘텐츠다.
- 섹션 사이 vertical gap은 32px에서 48px 사이를 사용한다.
- 카드 내부 padding은 20px에서 24px 사이를 사용한다.

## 5. 공통 컴포넌트 디자인

### 5.1 Header

#### 역할

사이트 전역 탐색과 구독 진입을 제공한다.

#### 구성

```text
┌──────────────────────────────────────────────────────────────┐
│ Logo                 Archive  Companies  Tags        Subscribe│
└──────────────────────────────────────────────────────────────┘
```

#### 디자인 기준

- 높이: 72px
- 배경: white 88%, backdrop blur
- 하단 구분선: 1px `#e8e8e8`
- 내부 최대 폭: 1200px
- 좌우 padding: 24px
- logo mark: 28px x 28px, brand color, white `T`
- navigation: 중앙 또는 우측 정렬 가능하나 desktop에서는 균형 있게 배치한다.

#### 메인 페이지 제한

메인 페이지 상단에는 header만 둔다. Header 아래에 히어로 카피, 서비스 설명 카드, 통계 배너를 두지 않는다.

### 5.2 Footer

#### 역할

서비스의 역할과 원문 출처 원칙을 짧게 안내한다.

#### 구성

- 짧은 안내 문구
- 서비스 소개
- 개인정보 처리방침
- 문의
- 소스 제안

#### 디자인 기준

- 전체 폭은 1200px 중앙 정렬
- 상단 border는 선택 사항
- 텍스트는 13px muted color
- footer는 콘텐츠보다 시각적으로 약해야 한다.

### 5.3 Search Box

#### 역할

사용자가 가장 먼저 보는 핵심 행동 요소다.

#### 디자인 기준

- 메인 페이지에서는 단일 검색창만 크게 배치한다.
- 폭: desktop 720px, mobile 100%
- 높이: desktop 64px, mobile 56px
- radius: 999px
- background: white
- border: `#e8e8e8`
- placeholder: `회사, 기술, 글 제목 검색`
- 검색 아이콘은 왼쪽에 둘 수 있지만 텍스트보다 강하면 안 된다.
- 검색 버튼은 검색창 내부 우측 아이콘 또는 Enter 동작으로 처리한다.

#### 메인 페이지 금지 요소

- 검색창 바로 아래에 과도한 필터 칩을 배치하지 않는다.
- 설명 문단, 통계 카드, 광고성 CTA를 검색창 주변에 배치하지 않는다.
- 검색창 위에 큰 제목을 두지 않는다.

### 5.4 Feed Item

#### 역할

뉴스 피드처럼 최신 기술 블로그 글을 빠르게 훑게 한다.

#### 구성

```text
기업명 · 출처 · 날짜 · 읽기시간
글 제목
AI 요약 미리보기 1-2줄
직군 칩  주제 칩  주제 칩
```

#### 디자인 기준

- 카드형 row
- 배경 white
- radius 16px
- padding 22px-24px
- 카드 간 gap 10px-12px
- border는 기본 transparent 또는 아주 연한 선
- hover 시 border brand soft와 약한 shadow
- 제목은 최대 2줄
- 요약은 최대 2줄
- 태그는 3-5개까지만 노출하고 초과분은 `+N`으로 처리한다.

### 5.5 Sidebar Panel

#### 역할

메인 피드를 방해하지 않으면서 추가 탐색 정보를 제공한다.

#### 배치

- Desktop에서만 오른쪽에 노출한다.
- 폭은 300px 기준이다.
- 피드와 gap은 32px이다.
- scroll sticky 적용은 가능하지만 과하게 움직이면 안 된다.

#### 포함 가능한 정보

- 오늘 많이 본 태그
- 자주 업데이트된 기업
- 구독 유도 카드
- 이번 주 새 글 수
- 추천 기업 3개

#### 금지 정보

- 수집 실패 건수
- 요약 실패 건수
- 관리자 검수 대기 수
- 내부 상태 통계

## 6. 메인 페이지 디자인 스펙

### 6.1 화면 목적

메인 페이지는 최신 기술 블로그 글을 최신순으로 보는 공간이다. 검색은 가장 강한 진입점이며, 최신 피드는 그 다음 정보다.

### 6.2 Desktop 레이아웃

```text
Viewport
┌──────────────────────────────────────────────────────────────┐
│ Header                                                       │
└──────────────────────────────────────────────────────────────┘

                 ┌────────────────────────────┐
                 │         Search Box          │
                 └────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│  760px Feed Column                 300px Sidebar             │
│ ┌──────────────────────────────┐   ┌──────────────────────┐ │
│ │ Latest Post Item             │   │ Today Tags           │ │
│ └──────────────────────────────┘   └──────────────────────┘ │
│ ┌──────────────────────────────┐   ┌──────────────────────┐ │
│ │ Latest Post Item             │   │ Active Companies     │ │
│ └──────────────────────────────┘   └──────────────────────┘ │
│ ┌──────────────────────────────┐   ┌──────────────────────┐ │
│ │ Latest Post Item             │   │ Subscribe Card       │ │
│ └──────────────────────────────┘   └──────────────────────┘ │
└──────────────────────────────────────────────────────────────┘
```

### 6.3 영역별 상세

#### Header

- 메인 페이지에서는 header 아래에 히어로 영역을 두지 않는다.
- 로고, 내비게이션, 구독 CTA만 유지한다.

#### Search Zone

- Header 하단 56px 지점에 배치한다.
- 검색창은 화면 중앙에 단독으로 둔다.
- 검색창 아래에는 선택 상태가 있을 때만 적용된 검색어 또는 필터 요약을 작게 표시한다.
- 기본 상태에서는 검색창 주변을 비워둔다.

#### Feed Zone

- 검색창 아래 48px 지점에서 시작한다.
- 왼쪽 주 영역은 최신 블로그 글 리스트다.
- 섹션 제목은 `최신 기술 블로그` 정도로 짧게 쓴다.
- 리스트 정렬은 최신순이다.
- 사용자가 검색을 수행하면 섹션 제목은 `검색 결과`로 바꿀 수 있다.

#### Right Sidebar

- 피드 오른쪽에 추가 정보를 배치한다.
- sidebar는 피드보다 시각적으로 약해야 한다.
- 첫 화면에서 sidebar가 피드보다 더 강한 CTA처럼 보이면 안 된다.

### 6.4 메인 페이지 콘텐츠 우선순위

1. 검색창
2. 최신 글 제목
3. AI 요약 미리보기
4. 기업/출처/날짜
5. 태그
6. 우측 보조 정보
7. footer

### 6.5 메인 페이지 모바일

```text
Header
Search Box
Latest Feed
Sidebar sections folded into feed bottom
Footer
```

- 모바일에서는 sidebar를 오른쪽에 두지 않는다.
- `오늘 많이 본 태그`, `추천 기업`은 피드 하단 섹션으로 이동한다.
- 검색창은 header 바로 아래에서 전체 폭을 사용한다.
- feed item은 1열로 배치한다.

### 6.6 메인 페이지 상태 디자인

| 상태 | 디자인 |
| --- | --- |
| 기본 | 검색창 + 최신 피드 |
| 검색 중 | 검색창 유지, 피드 영역 skeleton |
| 검색 결과 | 검색어 요약 + 결과 리스트 |
| 빈 결과 | 조건 문장 + 조건 초기화 버튼 |
| 오류 | 짧은 오류 문구 + 다시 시도 버튼 |

## 7. 상세 페이지 디자인 스펙

### 7.1 화면 목적

사용자가 원문을 읽을지 결정하기 전에 글의 핵심 내용을 이해하게 한다.

### 7.2 레이아웃

```text
Header

760px Reading Container
기업 · 출처 · 날짜 · 읽기시간
Title
Tag Row
Primary CTA: 원문 보기
Secondary CTA: 이 기업 구독
Divider
AI Summary Box
Key Points
Useful For
Related Posts

Footer
```

### 7.3 디자인 기준

- 상세 본문은 760px 중앙 정렬이다.
- 제목은 크게 두되, 주변 정보는 작고 조용하게 둔다.
- AI 요약 박스는 brand soft 배경을 사용한다.
- 원문 보기 CTA는 첫 화면에서 발견 가능해야 한다.
- 관련 글은 상세 본문보다 시각적으로 약해야 한다.

### 7.4 표시 정보

- 기업
- 출처
- 발행일
- 읽기 시간
- 제목
- 직군
- 주제 태그
- AI 요약
- 핵심 포인트
- 원문 보기
- 관련 글

### 7.5 표시 금지

- 요약 상태 원문값
- 처리 상태
- 수집 상태
- 운영자 메모
- 내부 ID

## 8. 기업 목록 페이지 디자인 스펙

### 8.1 화면 목적

사용자가 관심 기업을 찾고, 기업별 최신 글 또는 구독으로 이동하게 한다.

### 8.2 레이아웃

- Header
- Page title
- 기업 검색 input
- 기업 카드 grid
- Footer

### 8.3 기업 카드 구성

```text
출처 블로그명
기업명
짧은 설명
대표 태그 3개
글 수 · 최신 글 날짜
```

### 8.4 디자인 기준

- Desktop 3열 grid
- Tablet 2열 grid
- Mobile 1열
- 기업 카드는 글 카드보다 약간 더 정적인 느낌을 준다.
- 구독자 수는 MVP에서 선택 정보다. 숫자가 신뢰를 해치면 숨긴다.

## 9. 기업 상세 페이지 디자인 스펙

### 9.1 화면 목적

특정 기업의 글과 주제를 집중해서 보여준다.

### 9.2 레이아웃

- Header
- 기업 정보 header
- 구독 CTA
- 대표 태그
- 최신 글 feed
- 보조 sidebar 또는 하단 추천 태그
- Footer

### 9.3 디자인 기준

- 기업 header는 페이지 제목 역할을 한다.
- 최신 글 feed는 메인 페이지 feed item과 같은 구조를 사용한다.
- 기업 상세에서는 해당 기업에 고정된 상태를 명확히 보여준다.

## 10. 태그 목록 페이지 디자인 스펙

### 10.1 화면 목적

사용자가 주제 중심으로 글을 탐색하게 한다.

### 10.2 레이아웃

- Header
- Page title
- 태그 검색 input
- 태그 카드 grid
- 인기 태그 기반 글 리스트
- Footer

### 10.3 태그 카드 구성

```text
글 수
태그명
짧은 설명
연결 직군 칩
```

### 10.4 디자인 기준

- 태그 카드는 단순해야 한다.
- 태그 설명은 한 줄에서 두 줄로 제한한다.
- 너무 많은 태그를 한 화면에 뿌리지 않는다.

## 11. 태그 상세 페이지 디자인 스펙

### 11.1 화면 목적

특정 태그에 해당하는 글을 뉴스 피드처럼 보여준다.

### 11.2 레이아웃

- Header
- 태그 header
- 관련 기업 또는 관련 태그
- 글 feed
- Footer

### 11.3 디자인 기준

- 메인 피드와 동일한 feed item을 사용한다.
- 태그 조건이 적용 중임을 상단에서 명확히 보여준다.
- 조건 해제 버튼을 제공한다.

## 12. 구독 페이지 디자인 스펙

### 12.1 화면 목적

사용자가 이메일과 관심 기업만으로 간단히 구독을 시작하게 한다.

### 12.2 레이아웃

```text
Header

Page title
Description

Left: Email + Company Picker
Right: Selected Companies + Notice

Footer
```

### 12.3 디자인 기준

- 구독 화면은 설정 화면처럼 보이면 안 된다.
- 단계는 많아 보여도 실제 입력은 이메일과 기업 선택뿐이어야 한다.
- 오른쪽 패널에는 선택된 기업과 알림 설명만 둔다.
- 모바일에서는 오른쪽 패널이 입력 영역 아래로 내려간다.

### 12.4 상태 디자인

- 이메일 오류는 input 아래에 짧게 표시한다.
- 기업 미선택 오류는 기업 선택 영역 상단에 표시한다.
- 제출 성공 시 확인 메일 발송 완료 화면으로 전환한다.

## 13. 관리자 화면 디자인 스펙

### 13.1 디자인 원칙

관리자 화면은 공개 화면과 다른 제품이다. 공개 화면의 간결함은 유지하되 내부 상태, 실패 사유, 운영 액션을 명확히 보여준다.

### 13.2 관리자 대시보드

구성:

- 최근 수집 결과
- 게시 대기 글
- 요약 실패 글
- 신규 소스 요청
- 빠른 이동 링크

### 13.3 관리자 글 목록

구성:

- 상태 필터
- 기업/태그 필터
- 글 목록 table 또는 dense list
- 게시/숨김/차단 액션

관리자 화면에서는 table 사용이 가능하다. 공개 화면에는 table을 사용하지 않는다.

## 14. 컴포넌트 상태 디자인

### 14.1 Loading

- 검색 결과와 피드는 skeleton row를 사용한다.
- 검색창은 로딩 중에도 유지한다.
- 전체 화면 spinner만 단독으로 두지 않는다.

### 14.2 Empty

구성:

- 짧은 제목
- 현재 조건 설명
- 조건 초기화 CTA
- 대안 탐색 링크

### 14.3 Error

구성:

- 사용자가 이해할 수 있는 오류 문장
- 다시 시도 CTA
- 홈 또는 이전 화면 이동 링크

내부 오류 코드와 trace id는 공개 화면에 표시하지 않는다.

### 14.4 Focus

- keyboard focus는 브랜드 색상 outline으로 표시한다.
- focus outline을 제거하지 않는다.
- 칩, 버튼, 링크, 검색창 모두 focus 상태가 필요하다.

## 15. Figma 산출물 기준

### 15.1 필수 프레임

- Home desktop 1440
- Home mobile 390
- Post detail desktop 1440
- Companies desktop 1440
- Company detail desktop 1440
- Tags desktop 1440
- Subscribe desktop 1440
- Subscribe mobile 390
- Empty state
- Error state
- Loading state

### 15.2 컴포넌트 세트

- Header
- Footer
- Search box
- Feed item
- Tag chip
- Company card
- Sidebar panel
- Primary button
- Secondary button
- Empty state
- Error state

### 15.3 네이밍 규칙

- Page frame: `Page / Home / Desktop`
- Component: `Component / Feed Item`
- Variant: `State=Default`, `State=Hover`, `State=Focus`, `State=Selected`

## 16. 디자인 리뷰 체크리스트

- [ ] 메인 페이지 상단은 header만 존재한다.
- [ ] header 아래 첫 핵심 요소는 단일 검색창이다.
- [ ] 메인 페이지에 큰 히어로 카피가 없다.
- [ ] 최신 글 feed가 화면의 중심이다.
- [ ] desktop에서 feed 오른쪽에 보조 정보 sidebar가 있다.
- [ ] sidebar가 feed보다 시각적으로 강하지 않다.
- [ ] 메인 콘텐츠 폭은 1200px 안에서 안정적으로 중앙 정렬된다.
- [ ] feed column은 760px 내외로 읽기 쉽다.
- [ ] 상세 페이지는 760px reading width를 유지한다.
- [ ] 공개 화면에 내부 운영 상태가 없다.
- [ ] 모바일에서 sidebar 정보는 하단 섹션으로 이동한다.
- [ ] 검색, 빈 결과, 오류, 로딩 상태가 각각 디자인되어 있다.

