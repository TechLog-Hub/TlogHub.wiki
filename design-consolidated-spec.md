# Techlog Hub 웹 화면 디자인 전체 통합 스펙

## 1. 문서 목적

이 문서는 Techlog Hub 웹 화면 디자인 스펙의 전체 통합본이다.

디자이너는 이 문서 하나만으로 Techlog Hub의 공개 화면, 구독 화면, 관리자 화면에 대한 정보 구조, 레이아웃, 컴포넌트 배치, 상태 디자인, 모바일 대응, Figma 산출물을 구상할 수 있어야 한다.

분리 문서는 개별 화면군을 빠르게 찾기 위한 보조 문서다. 이 문서가 통합본이며, 디자인 산출물 작성 시 우선 참조한다.

## 2. 참조 문서

○ 상세 분리 문서

■ `design-common-layout-components`

■ `design-main-page`

■ `design-post-detail-page`

■ `design-exploration-pages`

■ `design-subscription-pages`

■ `design-admin-pages`

○ 구현 관점 문서

■ `docs/spec/tech/tech-search`

○ 요구사항 문서

■ `docs/requirements/requirements-frontend-overview`

■ `docs/requirements/requirements-frontend-pages`

■ `docs/requirements/requirements-frontend-interactions`

■ `docs/requirements/requirements-frontend-quality`

## 3. 서비스와 화면의 역할

Techlog Hub는 여러 기업 기술 블로그의 글을 한 곳에서 모아 보고, AI 요약과 기업/직군/주제 태그를 통해 읽을 글을 빠르게 판단하게 하는 기술 콘텐츠 아카이브 서비스다.

사용자는 이 서비스를 다음 목적으로 사용한다.

○ 최신 기업 기술 블로그 글을 확인한다.

○ 특정 기업의 기술 글만 모아 본다.

○ Frontend, Backend, Data, Mobile, Infra 같은 직군 기준으로 글을 좁힌다.

○ Kafka, React, Observability 같은 주제 태그 기준으로 글을 탐색한다.

○ AI 요약을 읽고 원문을 열지 결정한다.

○ 관심 기업을 구독하고 새 글 알림을 받는다.

관리자는 이 서비스를 다음 목적으로 사용한다.

○ 수집 소스를 승인하고 관리한다.

○ 수집된 글의 게시 상태를 관리한다.

○ 태그와 직군 분류를 보정한다.

○ AI 요약 실패와 중복 후보를 처리한다.

## 4. 전체 디자인 목표

### 4.1 핵심 인상

Techlog Hub는 기술 콘텐츠 탐색 서비스다. 화면은 복잡한 대시보드가 아니라 검색과 최신 피드 중심의 조용하고 빠른 아카이브여야 한다.

사용자가 느껴야 하는 인상은 다음과 같다.

○ 필요한 글을 빠르게 찾을 수 있다.

○ 화면이 과하게 설명하지 않는다.

○ 콘텐츠가 먼저 보인다.

○ 정보가 믿을 만하게 정리되어 있다.

○ 원문으로 이동하기 전에 글의 핵심을 판단할 수 있다.

### 4.2 디자인 키워드

○ 간결함

○ 명확한 탐색

○ 낮은 인지 부하

○ 빠른 판단

○ 신뢰감

○ 콘텐츠 중심

○ 조용한 인터페이스

### 4.3 지양하는 방향

○ 랜딩 페이지처럼 큰 hero를 두지 않는다.

○ 첫 화면에 서비스 설명을 과하게 넣지 않는다.

○ 통계 카드와 운영 상태를 공개 화면의 주요 요소로 만들지 않는다.

○ 카드 안에 카드가 중첩된 구조를 피한다.

○ 보조 정보가 메인 피드보다 강하게 보이면 안 된다.

○ 공개 화면에 관리자용 상태와 내부 처리를 노출하지 않는다.

○ 검색창 주변을 필터 chip, 홍보 배너, 설명 문구로 채우지 않는다.

## 5. 디자인 시스템 기준

### 5.1 기준 디자인 시스템

루트의 `Tech Blog Design System.zip`을 기준으로 한다.

핵심 방향은 다음이다.

○ Toss식으로 명확하고 조용한 인터페이스

○ Pretendard 기반의 읽기 좋은 타이포그래피

○ 흰색과 연한 회색 배경 중심의 낮은 피로도

○ 브랜드 블루는 행동과 선택 상태에 제한적으로 사용

○ 콘텐츠와 검색 경험을 방해하지 않는 시각 요소

### 5.2 컬러

| 용도 | 값 | 사용 기준 |
| --- | --- | --- |
| Brand | `#4263d8` | 주요 CTA, 활성 상태, 강조 링크 |
| Brand soft | `#eef2ff` | 선택된 chip, AI 요약 박스, 구독 상태 |
| Brand border | `#dbe5ff` | 활성 chip border, hover border |
| Text primary | `#0f0f0f` | 페이지 제목, 글 제목 |
| Text secondary | `#333333` | 본문 |
| Text muted | `#666666` | 설명, 보조 정보 |
| Text subtle | `#999999` | 날짜, 출처 보조 정보 |
| Border | `#e8e8e8` | 입력, 카드, 패널 경계 |
| Page background | `#fafafa` | 전체 배경 |
| Surface | `#ffffff` | 카드, 검색 박스, 패널 |
| Panel | `#f5f6f8` | 보조 버튼, 약한 panel |

### 5.3 타이포그래피

○ 기본 폰트는 Pretendard다.

○ 본문 줄 높이는 1.65 이상을 기본으로 한다.

○ 긴 본문 또는 상세 요약은 line-height 1.8까지 허용한다.

| 요소 | Desktop | Mobile | Weight |
| --- | --- | --- | --- |
| Header logo | 18px | 17px | 700 |
| Main search input | 24px | 20px | 500 |
| Page title | 42px | 32px | 700 |
| Detail title | 42px-46px | 30px-34px | 700 |
| Section title | 24px | 22px | 700 |
| Feed item title | 22px | 20px | 700 |
| Body text | 16px-17px | 15px-16px | 400 |
| Metadata | 13px | 13px | 600 |
| Chip | 14px | 13px | 600 |
| Footer text | 13px | 13px | 400 |

### 5.4 Radius와 Shadow

| 요소 | Radius | Shadow |
| --- | --- | --- |
| Header logo mark | 9px | 없음 |
| Search box | 999px | 약한 그림자 허용 |
| Button | 8px | 없음 |
| Chip | 999px | 없음 |
| Feed item | 16px | hover 시 약한 그림자 |
| Sidebar panel | 20px | 없음 또는 매우 약함 |
| Detail summary box | 20px | 없음 |
| Company card | 20px | hover 시 약한 그림자 |
| Admin metric card | 16px | 약한 그림자 허용 |

그림자는 깊이를 만들기보다 hover와 focus를 구분하는 용도로만 사용한다.

## 6. 화면 폭과 레이아웃 시스템

### 6.1 기본 폭

| 영역 | 기준 |
| --- | --- |
| Header content max width | 1200px |
| Page max width | 1200px |
| Home search max width | 720px |
| Home feed column | 760px |
| Home right sidebar | 300px |
| Home grid gap | 32px |
| Detail reading width | 760px |
| Desktop horizontal padding | 24px |
| Mobile horizontal padding | 18px |

### 6.2 Breakpoint

| 이름 | 폭 | 디자인 기준 |
| --- | --- | --- |
| Mobile | 360px-767px | 단일 열, 검색 우선 |
| Tablet | 768px-1023px | 단일 열 또는 2열 카드 |
| Desktop | 1024px-1439px | 피드 + 우측 보조 정보 |
| Wide Desktop | 1440px 이상 | 1200px 중앙 고정 |

### 6.3 공통 여백

○ Header 아래 첫 콘텐츠는 기본적으로 48px 아래에서 시작한다.

○ 메인 페이지는 검색 집중을 위해 Header 하단 56px 아래에 검색창을 배치한다.

○ 섹션 간 vertical gap은 32px에서 48px 사이를 사용한다.

○ 카드 내부 padding은 20px에서 24px 사이를 사용한다.

○ 상세 페이지의 주요 block 간 gap은 28px에서 40px 사이를 사용한다.

## 7. 공통 레이아웃

### 7.1 전체 페이지 구조

모든 공개 화면은 다음 구조를 따른다.

○ Header

○ Page content

○ Footer

전체 배경은 `#fafafa`이며, 주요 콘텐츠 surface는 `#ffffff`다.

### 7.2 Desktop 2열 구조

피드와 sidebar를 함께 쓰는 화면은 다음 구조를 사용한다.

```text
1200px Container
┌──────────────────────────────┐ 32px ┌────────────────────┐
│ Main feed 760px              │      │ Sidebar 300px      │
└──────────────────────────────┘      └────────────────────┘
```

적용 화면:

○ 메인 페이지

○ 기업 상세

○ 태그 상세

적용하지 않는 화면:

○ 글 상세

○ 구독 확인

○ 관리자 로그인

### 7.3 Mobile 구조

767px 이하에서는 모든 화면을 단일 열로 배치한다.

○ Sidebar는 오른쪽에 배치하지 않는다.

○ Sidebar 정보는 feed 하단 섹션으로 이동한다.

○ Header는 2줄까지 허용한다.

○ Search box는 header 아래에서 전체 폭을 사용한다.

○ Feed item은 단일 열 카드로 표시한다.

## 8. Header 디자인 스펙

### 8.1 역할

Header는 사이트 전역 이동과 구독 진입을 제공한다.

메인 페이지에서도 Header는 유일한 상단 영역이다. Header 아래에 hero, 서비스 설명 카드, 통계 배너를 추가하지 않는다.

### 8.2 Desktop 구성

Header에는 다음 요소가 노출되어야 한다.

○ 로고 마크

○ 서비스명 `Techlog Hub`

○ 주요 내비게이션

○ 구독 CTA

주요 내비게이션 순서:

○ 아카이브

○ 기업

○ 태그

○ 구독

우측 CTA:

○ 기본: `구독하기`

○ 메인 페이지에서는 Header에 별도 검색 CTA를 두지 않는다.

○ 메인 외 페이지에서는 `검색` 또는 `아카이브` 보조 CTA를 둘 수 있다.

### 8.3 Header 치수

○ Header 높이는 72px이다.

○ Header inner 최대 폭은 1200px이다.

○ Header inner 좌우 padding은 24px이다.

○ Logo mark는 28px x 28px이다.

○ Logo mark radius는 9px이다.

○ Navigation item 높이는 40px 내외이다.

○ Navigation item 좌우 padding은 14px이다.

### 8.4 Header 시각 상태

○ 기본 배경은 white 88%와 blur를 사용한다.

○ Header 하단에 1px border `#e8e8e8`를 둔다.

○ 활성 메뉴는 pill background `#f5f6f8` 또는 text color `#0f0f0f`로 표시한다.

○ 비활성 메뉴는 text color `#666666`을 사용한다.

○ Hover 상태는 white background 또는 `#f5f6f8` background로 표현한다.

○ Focus 상태는 brand color outline을 제공한다.

### 8.5 Mobile Header

○ Mobile Header는 2줄까지 허용한다.

○ 첫 줄에는 로고와 구독 CTA를 둔다.

○ 두 번째 줄에는 navigation을 둔다.

○ Navigation은 가로 스크롤을 허용한다.

○ 구독 CTA는 숨기지 않는다.

○ 보조 CTA는 390px 이하에서 숨길 수 있다.

## 9. Footer 디자인 스펙

### 9.1 역할

Footer는 서비스의 원문 출처 원칙과 최소 정책 링크를 제공한다.

Footer는 콘텐츠보다 시각적으로 약해야 한다.

### 9.2 구성

Footer에는 다음이 노출되어야 한다.

○ 안내 문구

○ 서비스 소개 링크

○ 개인정보 처리방침 링크

○ 문의 링크

○ 소스 제안 링크

안내 문구는 다음 의미를 포함한다.

○ Techlog Hub는 요약과 탐색 경험을 제공한다.

○ 원문은 각 기업 기술 블로그에서 확인한다.

### 9.3 디자인

○ Footer 최대 폭은 1200px이다.

○ Footer top margin은 최소 64px이다.

○ Footer bottom padding은 48px이다.

○ Footer text size는 13px이다.

○ Footer text color는 `#999999`이다.

○ Footer link hover는 brand color로 표시한다.

## 10. Search Box 디자인 스펙

### 10.1 역할

Search Box는 사용자가 가장 먼저 보는 핵심 행동 요소다.

검색은 사용자가 기업, 기술 키워드, 글 제목, 직군을 입력해 글을 찾는 시작점이다.

### 10.2 Desktop 디자인

○ Search Box는 중앙 정렬한다.

○ 기본 폭은 720px이다.

○ 최대 폭은 720px을 넘지 않는다.

○ 높이는 64px이다.

○ radius는 999px이다.

○ background는 white이다.

○ border는 `#e8e8e8` 1px이다.

○ focus 상태에서는 border를 brand color로 변경하고 3px soft outline을 둘 수 있다.

○ placeholder는 `회사, 기술, 글 제목 검색`이다.

○ 좌측에는 검색 아이콘을 둘 수 있다.

○ 검색 아이콘 크기는 20px을 넘지 않는다.

○ 아이콘 색은 `#999999`이다.

### 10.3 Mobile 디자인

○ 폭은 container 100%이다.

○ 높이는 56px이다.

○ input text size는 18px 내외다.

○ 검색창 양쪽 padding은 18px이다.

### 10.4 상태

○ Default

■ placeholder만 표시한다.

○ Focus

■ 커서와 focus outline을 표시한다.

■ 최근 검색어를 표시할 수 있지만 MVP 필수는 아니다.

○ Typing

■ 입력값을 표시한다.

■ 오른쪽에 clear button을 표시할 수 있다.

○ Submitted

■ 검색어는 유지된다.

■ 검색 결과 화면으로 feed title이 변경된다.

○ Error

■ 검색창 자체를 오류처럼 보이게 하지 않는다.

■ 결과 영역에서 오류를 안내한다.

### 10.5 메인 페이지 금지 요소

○ 검색창 바로 아래에 과도한 필터 chip을 배치하지 않는다.

○ 설명 문단, 통계 카드, 광고성 CTA를 검색창 주변에 배치하지 않는다.

○ 검색창 위에 큰 제목을 두지 않는다.

## 11. Feed Item 디자인 스펙

### 11.1 역할

Feed Item은 최신 기술 블로그 글을 뉴스 피드처럼 훑게 하는 기본 단위다.

사용자는 Feed Item에서 글을 읽을지 판단할 수 있어야 한다.

### 11.2 필수 표시 항목

Feed Item에는 다음이 노출되어야 한다.

○ 기업명

○ 출처 블로그명

○ 발행일

○ 제목

○ AI 요약 미리보기

○ 직군 카테고리

○ 주제 태그

선택 표시 항목:

○ 읽기 시간

○ 원문 도메인

○ 신규 글 표시

### 11.3 표시 금지 항목

공개 Feed Item에는 다음을 노출하지 않는다.

○ 수집 상태

○ 게시 상태

○ 요약 상태 원본값

○ 요약 실패 사유

○ 분류 신뢰도

○ 내부 ID

### 11.4 디자인

○ Feed Item은 카드형 row다.

○ background는 white다.

○ radius는 16px이다.

○ padding은 24px이다.

○ 카드 간 gap은 10px 또는 12px이다.

○ 기본 border는 transparent 또는 `#f1f1f1`이다.

○ hover 시 border는 brand soft 계열로 바뀐다.

○ hover 시 y축 -2px 이동 또는 약한 shadow를 사용할 수 있다.

○ 제목은 22px, 700 weight를 사용한다.

○ 제목은 최대 2줄이다.

○ 요약은 15px, `#666666`을 사용한다.

○ 요약은 최대 2줄이다.

○ 메타데이터는 13px, 600 weight를 사용한다.

### 11.5 인터랙션

○ Feed Item 전체는 상세 페이지로 이동 가능한 클릭 영역이다.

○ Tag chip도 클릭 가능하게 할 경우 event target이 상세 이동과 충돌하지 않게 디자인한다.

○ Hover 영역은 카드 전체다.

○ Keyboard focus 시 카드 외곽에 brand outline을 표시한다.

## 12. Chip 디자인 스펙

### 12.1 종류

Chip 종류는 다음이다.

○ 직군 Chip

○ 주제 태그 Chip

○ 기업 Chip

○ 선택 상태 Chip

○ 적용된 필터 Chip

### 12.2 디자인

○ 높이는 36px이다.

○ radius는 999px이다.

○ padding은 좌우 14px이다.

○ 기본 배경은 white이다.

○ 기본 border는 `#e8e8e8`이다.

○ 선택 상태는 brand soft background와 brand text를 사용한다.

○ 비활성 chip은 opacity를 낮추지 말고 muted text를 사용한다.

### 12.3 개수 제한

○ Feed Item 안에서는 chip을 최대 5개까지 노출한다.

○ 초과 태그는 `+N` 형태로 묶는다.

○ 상세 화면에서는 모든 주요 태그를 노출할 수 있다.

## 13. Sidebar Panel 디자인 스펙

### 13.1 역할

Sidebar Panel은 메인 피드의 보조 탐색 정보를 제공한다.

Sidebar는 주요 콘텐츠보다 시각적으로 약해야 한다.

### 13.2 Desktop 배치

○ Sidebar는 메인 페이지에서 오른쪽에 배치한다.

○ 폭은 300px이다.

○ Feed column과의 gap은 32px이다.

○ Sidebar 내부 panel 간 gap은 12px 또는 16px이다.

### 13.3 포함 가능한 패널

○ `오늘 많이 본 태그`

■ 인기 태그 5개 이하

■ 각 태그의 글 수 또는 짧은 설명

○ `자주 업데이트된 기업`

■ 기업 3개 이하

■ 최신 글 날짜

○ `구독 안내`

■ 짧은 문구

■ 구독 CTA

○ `이번 주 새 글`

■ 총 새 글 수

■ 대표 기업 수

### 13.4 금지 패널

공개 Sidebar에는 다음을 배치하지 않는다.

○ 수집 실패 건수

○ 요약 실패 건수

○ 관리자 검수 대기 수

○ 워커 처리 상태

○ 내부 운영 로그

## 14. Toast 디자인 스펙

### 14.1 역할

Toast는 사용자가 요청한 액션의 결과를 짧게 알려준다.

공개 화면에서는 Toast를 과도하게 사용하지 않는다.

### 14.2 타입

Toast 타입은 다음을 가진다.

○ success

○ error

○ info

○ warning

### 14.3 위치

○ 기본 위치는 bottom-center다.

○ Mobile에서도 bottom-center를 유지한다.

○ 하단 CTA와 겹칠 경우 CTA 위로 16px 띄운다.

### 14.4 닫힘 정책

○ 기본 자동 닫힘은 3초다.

○ error toast는 사용자가 읽을 수 있도록 5초까지 허용한다.

○ 사용자는 닫기 버튼으로 직접 닫을 수 있다.

### 14.5 사용처

○ 구독 요청 성공

○ 구독 기업 추가/삭제 성공

○ 네트워크 오류

○ 필터 초기화 완료는 Toast를 사용하지 않는다. 화면 상태 변화만으로 충분하다.

○ 이메일 형식 오류는 Toast가 아니라 inline error로 표시한다.

## 15. Empty, Error, Loading 상태

### 15.1 Empty State

Empty State에는 다음이 노출되어야 한다.

○ 짧은 제목

○ 현재 조건 설명

○ 조건 초기화 CTA

○ 대안 탐색 링크

디자인 기준:

○ 큰 일러스트를 필수로 두지 않는다.

○ 텍스트는 중앙 정렬 또는 콘텐츠 column 정렬을 따른다.

○ CTA는 1개를 기본으로 한다.

○ 보조 링크는 1개까지 허용한다.

### 15.2 Error State

Error State에는 다음이 노출되어야 한다.

○ 사용자 친화적 오류 문구

○ 다시 시도 CTA

○ 아카이브 이동 또는 이전 화면 이동 링크

공개 Error State에는 다음을 표시하지 않는다.

○ stack trace

○ trace id

○ raw API error code

○ internal server message

### 15.3 Loading State

Feed Loading:

○ Feed 영역은 skeleton row를 사용한다.

○ Skeleton row는 실제 Feed Item과 유사한 높이를 가진다.

○ 전체 화면 spinner만 단독으로 사용하지 않는다.

Detail Loading:

○ 제목 skeleton, meta skeleton, summary box skeleton을 순서대로 표시한다.

○ 원문 CTA는 데이터 준비 전까지 표시하지 않거나 disabled로 표시한다.

Subscribe Loading:

○ 제출 버튼에 loading 상태를 표시한다.

○ 중복 제출을 막기 위해 버튼을 disabled 처리한다.

○ 입력값은 유지한다.

## 16. 메인 페이지 상세 디자인 스펙

### 16.1 화면 목적

메인 페이지는 Techlog Hub의 기본 진입점이다.

사용자는 이 화면에서 다음을 수행한다.

○ 최신 기업 기술 블로그 글을 최신순으로 확인한다.

○ Google처럼 단일 검색창에 키워드를 입력해 글을 찾는다.

○ Feed 영역에서 Frontend, Backend 등 관심 직군으로 최신 글을 좁힌다.

○ 오른쪽 보조 정보 영역에서 인기 태그, 활발한 기업, 구독 진입을 확인한다.

### 16.2 핵심 디자인 제약

○ 메인 페이지 상단에는 Header만 둔다.

○ Header 아래에는 검색어 입력창 딱 하나만 배치한다.

○ 검색창 위에는 큰 제목, 설명 문구, 히어로 배너를 배치하지 않는다.

○ 검색창 바로 아래에는 기본 상태에서 필터 chip을 노출하지 않는다.

○ 최신 글 리스트는 뉴스 피드처럼 세로로 배치한다.

○ 메인 콘텐츠는 1200px 안쪽 중앙 정렬을 기준으로 한다.

○ 피드 오른쪽에는 보조 정보 sidebar를 배치한다.

○ sidebar는 피드를 보조해야 하며, 피드보다 강한 CTA나 대시보드처럼 보이면 안 된다.

### 16.3 Desktop 전체 레이아웃

```text
┌──────────────────────────────────────────────────────────────┐
│ Header 72px                                                  │
└──────────────────────────────────────────────────────────────┘

                         56px gap

                 ┌────────────────────────────┐
                 │ Search Box 720px x 64px     │
                 └────────────────────────────┘

                         48px gap

┌──────────────────────────────────────────────────────────────┐
│ 1200px content                                                │
│ ┌──────────────────────────────┐ 32px ┌────────────────────┐ │
│ │ Feed column 760px             │      │ Sidebar 300px      │ │
│ │                              │      │                    │ │
│ │ Feed toolbar                 │      │ Today tags         │ │
│ │ Latest post item             │      │ Active companies   │ │
│ │ Latest post item             │      │ Subscribe card     │ │
│ │ Latest post item             │      │ Weekly summary     │ │
│ └──────────────────────────────┘      └────────────────────┘ │
└──────────────────────────────────────────────────────────────┘

                         64px gap

┌──────────────────────────────────────────────────────────────┐
│ Footer                                                       │
└──────────────────────────────────────────────────────────────┘
```

### 16.4 Header 영역

Header에는 다음만 노출한다.

○ 로고

○ 아카이브

○ 기업

○ 태그

○ 구독

○ 구독하기 CTA

메인 Header에는 다음을 노출하지 않는다.

○ 별도 검색 버튼

○ 통계 배너

○ 운영 상태

○ 관리자 링크

○ 소스 수집 상태

### 16.5 Search Zone

위치:

○ Header 하단에서 56px 아래에 배치한다.

○ 화면 중앙에 단독 배치한다.

○ Search Zone의 최대 폭은 720px이다.

○ Search Zone 주변에는 충분한 여백을 둔다.

Search Box 구성:

○ 검색 아이콘

○ 검색 입력 placeholder

○ 입력값 clear 버튼

○ 제출 상태 표시 또는 enter 안내는 선택 사항

placeholder:

○ `회사, 기술, 글 제목 검색`

검색어 예시는 placeholder가 아니라 focus 상태의 suggestion으로만 제공할 수 있다.

상태:

○ 기본 상태

■ placeholder만 보인다.

■ 검색창 주변은 비어 있다.

○ focus 상태

■ border가 brand color로 바뀐다.

■ soft focus outline을 표시한다.

■ 최근 검색어 또는 추천 검색어 panel을 표시할 수 있다.

○ 입력 상태

■ 입력값이 표시된다.

■ 오른쪽에 clear button을 표시한다.

○ 검색 제출 상태

■ 검색어가 유지된다.

■ Feed toolbar에 `검색 결과`와 결과 수를 표시한다.

○ 검색 결과 없음 상태

■ 검색창은 유지한다.

■ Feed column 영역에 empty state를 표시한다.

### 16.6 검색 추천 Panel

○ MVP 필수는 아니다.

○ 표시할 경우 Search Box 바로 아래에 뜨는 floating panel로 구성한다.

○ 추천 항목은 최대 5개다.

○ 추천 항목 유형은 최근 검색어, 인기 태그, 기업명이다.

○ panel은 feed 시작 위치를 밀어내지 않는 overlay로 처리한다.

### 16.7 Feed Zone

위치:

○ Search Box 하단에서 48px 아래에 시작한다.

○ Feed column 폭은 760px이다.

○ Feed column은 왼쪽에 배치한다.

○ 오른쪽 Sidebar와 32px gap을 둔다.

Feed Toolbar:

○ Feed Toolbar는 feed list 바로 위에 배치한다.

○ Feed Toolbar에는 섹션 제목, 결과 수, 직군 quick filter, 정렬 control을 둔다.

○ 기본 섹션 제목은 `최신 기술 블로그`다.

○ 검색어가 있을 때 섹션 제목은 `검색 결과`로 바꿀 수 있다.

○ 결과 수는 `총 128개` 형태로 표시한다.

직군 Quick Filter:

○ 직군 Quick Filter는 검색창 바로 아래가 아니라 Feed Toolbar 안에 둔다.

○ 기본 항목은 전체, Frontend, Backend, Data, Mobile, Infra다.

○ 선택 방식은 단일 선택 또는 복수 선택 중 하나를 선택한다.

○ MVP 디자인 기준은 단일 선택을 우선한다.

○ 선택된 직군은 brand soft chip으로 표시한다.

○ 직군 선택 시 feed list가 갱신된다.

○ 검색어가 있는 상태에서 직군을 선택하면 검색어는 유지된다.

Sort Control:

○ 기본 정렬은 최신순이다.

○ 검색어가 있는 경우 관련도순을 기본으로 할 수 있다.

○ Sort Control 옵션은 최신순, 관련도순이다.

○ Sort Control은 작은 select 또는 segmented button으로 표시한다.

○ Sort Control은 Feed Toolbar 오른쪽에 배치한다.

Feed Item 반복:

○ Feed Item은 최신순으로 세로 배치한다.

○ 각 Feed Item은 동일한 구조를 유지한다.

○ 카드 간 간격은 10px 또는 12px이다.

○ 첫 화면에서는 최소 3개 이상의 Feed Item이 보여야 한다.

○ 피드가 카드형 대시보드처럼 보이지 않도록 카드 테두리와 그림자는 약하게 둔다.

Feed Item 필드:

○ 기업명

○ 출처 블로그명

○ 발행일

○ 제목

○ AI 요약 미리보기

○ 직군 chip

○ 주제 tag chip

발행일은 `YYYY.MM.DD` 형식이다.

최신 글임을 강조할 때도 `NEW` 배지는 남발하지 않는다. `NEW` 배지는 24시간 이내 글에만 사용한다.

Feed Item 클릭:

○ Feed Item을 클릭하면 글 상세 페이지로 이동한다.

○ 제목만 클릭 가능하게 하지 말고 카드 전체를 클릭 영역으로 본다.

○ Tag chip을 클릭 가능한 요소로 만들 경우 chip hover와 card hover를 시각적으로 구분한다.

Pagination:

○ MVP는 무한 스크롤을 사용하지 않는다.

○ Feed 하단에 pagination을 배치한다.

○ Pagination 구성은 이전, 페이지 번호, 다음이다.

○ 현재 페이지는 brand soft background로 표시한다.

○ 첫 페이지에서 이전 버튼은 disabled 상태다.

### 16.8 Right Sidebar

위치:

○ Sidebar는 Desktop에서 Feed 오른쪽에 배치한다.

○ Sidebar 폭은 300px이다.

○ Sidebar는 Feed 시작선과 같은 y 위치에서 시작한다.

○ Sidebar는 첫 화면에서 Feed보다 위로 올라오지 않는다.

Sidebar 섹션:

○ 오늘 많이 본 태그

○ 자주 업데이트된 기업

○ 구독 안내

○ 이번 주 새 글

Desktop 기본 시안에는 최소 3개 섹션을 배치한다.

오늘 많이 본 태그:

○ 제목은 `오늘 많이 본 태그`다.

○ 태그는 최대 5개 노출한다.

○ 각 태그는 태그명과 글 수를 가진다.

○ 태그 클릭 시 태그 상세 또는 태그 필터 목록으로 이동한다.

자주 업데이트된 기업:

○ 제목은 `자주 업데이트된 기업`이다.

○ 기업은 최대 3개 노출한다.

○ 각 기업은 기업명, 최신 글 날짜, 이번 주 글 수를 가진다.

○ 기업 클릭 시 기업 상세로 이동한다.

구독 안내:

○ 제목은 `관심 기업 새 글 받기`다.

○ 설명은 1-2줄로 제한한다.

○ CTA는 `구독 설정`이다.

○ 이 카드는 sidebar에서 가장 강한 CTA가 될 수 있지만 feed item보다 크면 안 된다.

이번 주 새 글:

○ 제목은 `이번 주 새 글`이다.

○ 숫자는 1개 또는 2개까지만 표시한다.

○ 예시는 `새 글 42개`, `업데이트 기업 12곳`이다.

○ 운영 상태처럼 보이는 수치는 사용하지 않는다.

### 16.9 Mobile 메인 페이지

Mobile 구조:

```text
Header
Search Box
Feed Toolbar
Feed List
Pagination
Popular Tags
Active Companies
Subscribe Card
Footer
```

Search:

○ Header 하단 32px 아래에 배치한다.

○ 폭은 100%이다.

○ 검색창 높이는 56px이다.

Feed:

○ Feed Item은 단일 열이다.

○ 카드 padding은 20px이다.

○ 제목은 최대 2줄이다.

○ 요약은 최대 2줄이다.

Sidebar 변환:

○ Sidebar는 오른쪽에 배치하지 않는다.

○ Sidebar 섹션은 Feed 하단에 순서대로 배치한다.

○ `구독 안내`는 너무 빨리 등장하지 않게 Feed 이후로 배치한다.

### 16.10 메인 페이지 상태 디자인

기본 상태:

○ Search Box가 중앙에 있다.

○ Feed에는 최신 글이 최신순으로 보인다.

○ Sidebar에는 보조 탐색 정보가 보인다.

검색 결과 상태:

○ Search Box에는 검색어가 유지된다.

○ Feed Toolbar 제목이 `검색 결과`로 바뀐다.

○ 결과 수를 표시한다.

○ 정렬은 `관련도순`을 기본으로 할 수 있다.

직군 선택 상태:

○ 선택된 직군 chip은 brand soft background를 사용한다.

○ Feed Toolbar 아래에 적용 조건 요약을 작게 표시할 수 있다.

○ 검색창 주변에는 필터 chip을 표시하지 않는다.

빈 결과 상태:

○ Feed column 안에 Empty State를 표시한다.

○ Empty State에는 `조건에 맞는 글이 없어요`, 현재 검색어 또는 필터 요약, `조건 초기화` CTA, 인기 태그 보기 링크가 있다.

오류 상태:

○ Feed column 안에 Error State를 표시한다.

○ Error State에는 `글 목록을 불러오지 못했어요`, `다시 시도` CTA가 있다.

○ 검색창은 오류 상태로 표시하지 않는다.

로딩 상태:

○ Search Box는 유지된다.

○ Feed Item 영역에는 skeleton row 5개를 표시한다.

○ Sidebar는 기존 정보를 유지하거나 skeleton panel을 표시한다.

## 17. 글 상세 페이지 상세 디자인 스펙

### 17.1 화면 목적

글 상세 페이지는 사용자가 원문을 열기 전에 해당 글이 읽을 가치가 있는지 판단하도록 돕는 화면이다.

이 화면은 원문 전문을 제공하지 않는다. AI 요약, 핵심 포인트, 태그, 원문 링크를 중심으로 구성한다.

### 17.2 진입과 이탈

사용자는 다음 경로로 상세 페이지에 진입한다.

○ 메인 페이지 Feed Item 클릭

○ 기업 상세의 글 목록 클릭

○ 태그 상세의 글 목록 클릭

○ 검색 결과 클릭

상세 페이지에는 목록으로 돌아가는 액션이 있어야 한다.

돌아가기 액션 문구는 진입 맥락에 따라 다르게 표현할 수 있다.

○ `목록으로 돌아가기`

○ `검색 결과로 돌아가기`

○ `네이버 글 목록으로 돌아가기`

진입 맥락을 알 수 없으면 `아카이브로 돌아가기`를 사용한다.

### 17.3 Desktop 레이아웃

```text
Header

760px Reading Container
┌──────────────────────────────────────────────┐
│ Back link                                    │
│ Company · Source · Published date · Read time│
│ Title                                        │
│ Job chips · Topic chips                      │
│ Primary CTA: 원문 보기                       │
│ Secondary CTA: 이 기업 구독                  │
│ Divider                                      │
│ AI Summary Box                               │
│ Key Points                                   │
│ Useful For                                   │
│ Related Posts                                │
└──────────────────────────────────────────────┘

Footer
```

### 17.4 필수 표시 정보

상세 페이지에는 다음이 노출되어야 한다.

○ 글 제목

○ 기업명

○ 출처 블로그명

○ 정확한 발행일

○ 직군 카테고리

○ 주제 태그

○ AI 요약

○ 핵심 포인트

○ 원문 링크

○ 관련 글

선택 표시 정보:

○ 예상 읽기 시간

○ AI 요약 안내 문구

○ 원문 도메인

### 17.5 표시 금지 정보

공개 상세 페이지에는 다음을 노출하지 않는다.

○ `summaryState`

○ `processingState`

○ `visibilityState`

○ 수집 실패 여부

○ 요약 실패 내부 사유

○ 운영자 검수 여부

○ 분류 신뢰도

○ 내부 글 ID

### 17.6 상세 상단

Back Link:

○ 상세 콘텐츠 최상단에는 back link를 둔다.

○ 위치는 meta 정보 위다.

○ 텍스트 크기는 14px이다.

○ 색은 `#666666`이다.

○ Hover 시 brand color로 바뀐다.

Metadata Row:

○ Metadata Row에는 기업명, 출처 블로그명, 발행일, 읽기 시간을 한 줄로 배치한다.

○ 각 항목은 dot 또는 spacing으로 구분한다.

○ 기업명은 brand color로 표시할 수 있다.

○ 발행일은 `YYYY.MM.DD HH:mm`까지 표시할 수 있다.

○ 날짜의 정확성이 중요하므로 상대 시간만 단독 표시하지 않는다.

Title:

○ 제목은 상세 화면에서 가장 강한 요소다.

○ Desktop font size는 42px-46px이다.

○ Mobile font size는 30px-34px이다.

○ 줄 높이는 1.18 내외다.

○ 제목은 최대 3줄까지 자연스럽게 허용한다.

Tag Row:

○ 제목 아래에 직군과 주제 태그를 배치한다.

○ 직군 chip을 먼저 배치한다.

○ 주제 tag chip을 그 다음에 배치한다.

○ chip은 줄바꿈을 허용한다.

CTA Row:

○ Primary: `원문 보기`

○ Secondary: `이 기업 구독`

○ `원문 보기`는 brand button이다.

○ `원문 보기`는 외부 링크임을 시각적으로 약하게 표시할 수 있다.

○ `이 기업 구독`은 secondary button이다.

○ Mobile에서는 두 버튼을 세로로 쌓거나 같은 행에서 50% 폭으로 배치한다.

### 17.7 AI Summary Box

역할:

○ AI Summary Box는 사용자가 원문을 열지 않고도 글의 핵심을 파악하게 한다.

○ 단, 원문을 대체하는 본문처럼 보이면 안 된다.

구성:

○ 섹션 제목 `AI 요약`

○ 요약 본문 또는 headline

○ bullet 요약

○ AI 요약 안내 문구

디자인:

○ background는 brand soft `#eef2ff`를 사용한다.

○ radius는 20px이다.

○ padding은 28px이다.

○ 제목은 24px, 700 weight다.

○ 본문은 17px, line-height 1.85다.

○ 안내 문구는 13px, muted color다.

요약 상태별 표시:

○ ready

■ 요약 본문과 bullet을 표시한다.

○ pending

■ `AI 요약을 준비하고 있어요. 원문은 바로 확인할 수 있습니다.`를 표시한다.

○ failed

■ `요약을 준비하고 있어요. 원문은 바로 확인할 수 있습니다.`를 표시한다.

○ hidden

■ AI Summary Box를 숨기거나 `요약을 제공하지 않는 글입니다.`라고 표시한다.

어떤 경우에도 내부 상태명은 표시하지 않는다.

### 17.8 Key Points

○ Key Points 섹션에는 핵심 포인트를 3개 내외로 표시한다.

○ 각 포인트는 한 문장으로 작성한다.

○ 포인트가 5개를 넘으면 접힘 처리하거나 3개만 우선 표시한다.

○ 섹션 제목은 `읽기 전에 알면 좋은 점`이다.

○ 목록은 bullet list를 사용한다.

○ bullet 간격은 10px 이상이다.

### 17.9 Useful For

○ 이 글이 유용한 사용자를 설명한다.

○ 예시는 `Kafka 기반 비동기 처리 시스템을 운영하는 백엔드 개발자에게 적합합니다.`다.

○ 1문단 이내로 제한한다.

### 17.10 Related Posts

노출 조건:

○ 관련 글이 1개 이상 있으면 섹션을 표시한다.

○ 관련 글이 없으면 섹션을 숨긴다.

정렬 기준:

○ 같은 기업

○ 같은 직군

○ 같은 주제 태그

○ 최신 글

디자인:

○ 관련 글은 Feed Item compact variant를 사용한다.

○ 관련 글은 상세 본문보다 시각적으로 약하게 표현한다.

### 17.11 원문 보기 인터랙션

○ `원문 보기` 클릭 시 새 탭에서 원문을 연다.

○ 외부 링크는 `새 탭에서 열림`을 screen reader label로 제공한다.

○ 원문 링크가 없으면 버튼을 표시하지 않는다.

○ 원문 링크 오류 상태는 `원문 링크를 확인할 수 없어요`로 표시한다.

### 17.12 Tag 인터랙션

○ 직군 chip 클릭 시 해당 직군이 적용된 아카이브 목록으로 이동한다.

○ 주제 tag chip 클릭 시 해당 태그 상세 또는 태그 필터 목록으로 이동한다.

○ 클릭 가능한 chip과 단순 표시 chip은 hover 상태가 달라야 한다.

### 17.13 Mobile 상세

○ Reading container는 100% 폭을 사용한다.

○ 좌우 padding은 18px이다.

○ 제목은 30px-34px이다.

○ CTA button은 full width로 쌓을 수 있다.

○ AI Summary Box padding은 22px이다.

○ 관련 글은 단일 열로 표시한다.

### 17.14 상세 페이지 상태

Loading:

○ Back Link 위치는 유지한다.

○ Title skeleton을 표시한다.

○ Summary Box skeleton을 표시한다.

○ CTA는 데이터 준비 후 표시한다.

Not Found:

○ `글을 찾을 수 없어요`를 표시한다.

○ `아카이브로 돌아가기` CTA를 제공한다.

Error:

○ `글을 불러오지 못했어요`를 표시한다.

○ `다시 시도` CTA를 제공한다.

## 18. 기업 목록 페이지 상세 디자인 스펙

### 18.1 화면 목적

기업 목록 페이지는 사용자가 관심 기업을 찾고, 기업별 기술 블로그 성격을 파악하고, 기업 상세 또는 구독 화면으로 이동하게 하는 화면이다.

### 18.2 레이아웃

```text
Header

1200px Container
Page title
Short description
Company search input
Company filter chips
Company card grid

Footer
```

### 18.3 필수 표시 정보

기업 목록 페이지에는 다음이 노출되어야 한다.

○ 기업명

○ 출처 블로그명

○ 기업 설명

○ 대표 태그

○ 아카이브된 글 수

○ 최신 글 발행일

선택 표시 정보:

○ 구독자 수

○ 구독 CTA

○ 최근 업데이트 빈도

### 18.4 검색 영역

○ 기업 검색 input을 Page title 아래에 둔다.

○ placeholder는 `기업명 또는 블로그명 검색`이다.

○ 검색 input은 메인 페이지 검색창보다 작게 표현한다.

○ 검색 결과가 없으면 Empty State를 표시한다.

### 18.5 기업 카드

기업 카드는 다음 구조를 가진다.

○ 출처 블로그명

○ 기업명

○ 짧은 설명

○ 대표 태그 chip 3개

○ 글 수

○ 최신 글 날짜

디자인:

○ 카드 높이는 190px-220px 내외를 목표로 한다.

○ Desktop은 3열 grid다.

○ Tablet은 2열 grid다.

○ Mobile은 1열 list다.

○ 카드 클릭 시 기업 상세로 이동한다.

상태:

○ Default: white background, gray border

○ Hover: border brand soft, 약한 shadow

○ Focus: brand outline

○ Empty: `조건에 맞는 기업이 없어요`, `검색어 지우기` CTA

## 19. 기업 상세 페이지 상세 디자인 스펙

### 19.1 화면 목적

기업 상세 페이지는 특정 기업의 최신 글을 모아 보여주고, 해당 기업이 자주 다루는 주제를 알려주며, 사용자가 기업 구독을 시작하게 하는 화면이다.

### 19.2 레이아웃

```text
Header

1200px Container
Company Header
  Company name
  Blog name
  Description
  Subscribe CTA
  Representative tags

Content grid
  Left: Company feed 760px
  Right: Company sidebar 300px

Footer
```

### 19.3 Company Header

Company Header에는 다음이 노출되어야 한다.

○ 기업명

○ 출처 블로그명

○ 기업 설명

○ 대표 태그

○ 구독 CTA

○ 아카이브된 글 수

디자인:

○ Company Header는 white surface 또는 매우 연한 background를 사용한다.

○ radius는 24px 내외다.

○ padding은 32px이다.

○ 기업명은 42px 내외다.

### 19.4 Company Feed

○ Company Feed는 메인 Feed Item과 같은 구조를 사용한다.

○ Feed Toolbar 제목은 `{기업명} 최신 글`이다.

○ 정렬 control을 제공한다.

○ 페이지네이션을 제공한다.

○ 해당 기업 글이 없으면 Empty State를 표시한다.

### 19.5 Company Sidebar

Sidebar에는 다음을 표시할 수 있다.

○ 많이 연결된 태그

○ 이 기업의 최근 업데이트

○ 비슷한 기업

○ 구독 안내

공개 sidebar에는 수집 실패 같은 운영 정보를 표시하지 않는다.

## 20. 태그 목록 페이지 상세 디자인 스펙

### 20.1 화면 목적

태그 목록 페이지는 사용자가 기술 주제를 기준으로 글을 발견하고, 태그의 의미와 연결 직군을 파악하게 하는 화면이다.

### 20.2 레이아웃

```text
Header

1200px Container
Page title
Tag search input
Tag group quick filters
Tag card grid
Popular tag feed preview

Footer
```

### 20.3 필수 표시 정보

태그 목록에는 다음이 노출되어야 한다.

○ 태그명

○ 태그 설명

○ 연결된 글 수

○ 연결 직군

### 20.4 태그 검색

○ 태그 검색 input placeholder는 `기술 태그 검색`이다.

○ 검색 input은 기업 검색 input과 같은 크기 체계를 따른다.

○ 검색 결과가 없으면 Empty State를 표시한다.

### 20.5 태그 카드

태그 카드는 다음 구조를 가진다.

○ 글 수

○ 태그명

○ 짧은 설명

○ 연결 직군 chip

디자인:

○ 태그 카드 설명은 최대 2줄이다.

○ Desktop은 3열 grid다.

○ Tablet은 2열 grid다.

○ Mobile은 1열 list다.

○ 카드 클릭 시 태그 상세로 이동한다.

밀도:

○ 태그 카드는 기업 카드보다 더 단순해야 한다.

○ 한 카드에 태그를 추가로 많이 넣지 않는다.

○ 유사 태그를 같은 화면에서 중복 노출하지 않도록 정규화된 이름을 사용한다.

## 21. 태그 상세 페이지 상세 디자인 스펙

### 21.1 화면 목적

태그 상세 페이지는 특정 태그에 연결된 글을 최신순 또는 관련도순으로 보여주고, 사용자가 해당 주제의 기업과 직군 흐름을 파악하게 하는 화면이다.

### 21.2 레이아웃

```text
Header

1200px Container
Tag Header
  Tag name
  Description
  Connected post count
  Related jobs

Content grid
  Left: Tag feed 760px
  Right: Related companies / related tags 300px

Footer
```

### 21.3 Tag Header

Tag Header에는 다음이 노출되어야 한다.

○ 태그명

○ 태그 설명

○ 연결 글 수

○ 연결 직군

○ 조건 해제 또는 전체 글 보기 CTA

### 21.4 Tag Feed

○ Feed Item은 메인 Feed Item과 같은 구조를 사용한다.

○ Feed Toolbar 제목은 `{태그명} 글`이다.

○ 기업 필터와 직군 필터를 추가로 적용할 수 있다.

○ 조건이 추가되면 applied condition을 표시한다.

### 21.5 Related Sidebar

Sidebar에는 다음을 표시할 수 있다.

○ 이 태그를 많이 쓰는 기업

○ 함께 쓰이는 태그

○ 관련 직군

각 항목은 5개 이하로 제한한다.

## 22. 구독 시작 화면 상세 디자인 스펙

### 22.1 화면 목적

구독 시작 화면은 사용자가 계정 생성 없이 이메일과 관심 기업만으로 새 글 알림을 신청하게 하는 화면이다.

설정 화면처럼 복잡해 보이면 안 된다. 입력해야 할 것은 이메일과 기업 선택뿐이라는 인상을 줘야 한다.

### 22.2 Desktop 레이아웃

```text
Header

1200px Container
Page title
Short description

┌──────────────────────────────┐ 32px ┌────────────────────┐
│ Left panel                    │      │ Right panel         │
│ Email input                   │      │ Selected companies  │
│ Company picker                │      │ Notice              │
│ Submit CTA                    │      │ Privacy hint        │
└──────────────────────────────┘      └────────────────────┘

Footer
```

### 22.3 표시 정보

구독 시작 화면에는 다음이 노출되어야 한다.

○ 페이지 제목

○ 짧은 설명

○ 이메일 입력

○ 기업 선택 목록

○ 선택된 기업 목록

○ 알림 방식 안내

○ 개인정보 사용 안내

○ 구독 요청 CTA

### 22.4 페이지 제목

○ 제목은 짧게 작성한다.

○ 권장 문구는 `새 글 알림을 가볍게 받습니다.`다.

○ 설명은 1문장으로 제한한다.

### 22.5 이메일 입력

○ label은 `이메일`이다.

○ placeholder는 `name@example.com`이다.

○ input 높이는 52px이다.

○ 이메일 형식이 잘못되면 input 아래에 오류 문구를 표시한다.

○ 오류 문구 예시는 `이메일 형식을 확인해주세요.`다.

### 22.6 기업 선택

○ 기업 선택 영역에는 검색 input을 제공할 수 있다.

○ 기업 목록은 checkbox list 또는 selectable card list를 사용한다.

○ 기업 항목에는 기업명, 출처 블로그명, 대표 태그 2-3개가 노출된다.

○ 이미 선택된 기업은 selected 상태로 표시한다.

○ 선택 기업이 없으면 CTA는 disabled 상태로 둘 수 있다.

### 22.7 선택된 기업 패널

○ 오른쪽 패널에는 현재 선택된 기업을 표시한다.

○ 선택 기업이 없으면 `관심 기업을 선택해주세요`를 표시한다.

○ 각 선택 기업에는 삭제 버튼이 있다.

○ 삭제 버튼은 너무 강하게 보이면 안 된다.

### 22.8 알림 방식 안내

○ MVP에서는 이메일 알림만 지원한다.

○ 문구 예시는 `새 글이 올라오면 AI 요약과 원문 링크를 이메일로 보내드립니다.`다.

○ 아직 지원하지 않는 Slack, Web Push를 주요 기능처럼 노출하지 않는다.

### 22.9 개인정보 안내

○ 이메일 사용 목적을 짧게 표시한다.

○ 개인정보 처리방침 링크를 제공한다.

○ 안내 문구는 secondary text로 표시한다.

### 22.10 제출 CTA

○ CTA 문구는 `확인 메일 받기`다.

○ CTA는 brand button이다.

○ 제출 중에는 loading 상태를 표시한다.

○ 제출 중 중복 클릭을 막는다.

## 23. 구독 상태와 관리 화면 디자인 스펙

### 23.1 구독 시작 상태

기본 상태:

○ 이메일 input은 비어 있다.

○ 선택된 기업은 없다.

○ CTA는 disabled 또는 비활성 안내 상태다.

이메일 오류:

○ input border는 warning 또는 error color로 표시한다.

○ input 아래에 오류 문구를 표시한다.

○ Toast만으로 오류를 알리지 않는다.

기업 미선택 오류:

○ 기업 선택 영역 상단 또는 CTA 근처에 오류 문구를 표시한다.

○ 문구 예시는 `알림 받을 기업을 1개 이상 선택해주세요.`다.

중복 구독:

○ 이미 구독 중인 기업이 있으면 해당 기업 항목에 `구독 중` 상태를 표시한다.

○ 중복 구독 시도 시 inline 안내 또는 warning toast를 표시한다.

제출 성공:

○ 성공 시 화면은 확인 안내 상태로 전환한다.

○ 확인 메일을 보냈고, 메일의 링크를 눌러야 구독이 활성화되며, 메일이 오지 않으면 스팸함을 확인하라는 의미를 포함한다.

○ CTA는 `아카이브로 돌아가기`, `다른 기업 추가하기`를 제공한다.

### 23.2 구독 확인 화면 `/subscriptions/verify`

목적:

○ 이메일 확인 링크로 진입한 사용자의 구독 활성화 결과를 보여준다.

성공:

○ 제목: `구독이 완료되었습니다.`

○ 활성화된 기업 목록

○ 아카이브 이동 CTA

○ 구독 관리 이동 CTA

만료:

○ 제목: `확인 링크가 만료되었습니다.`

○ 재발송 CTA

이미 사용됨:

○ 제목: `이미 확인된 구독입니다.`

○ 아카이브 이동 CTA

유효하지 않음:

○ 제목: `확인 링크를 사용할 수 없습니다.`

○ 구독 다시 시작 CTA

금지 정보:

○ token 원문을 표시하지 않는다.

○ 내부 검증 오류를 표시하지 않는다.

○ trace id를 표시하지 않는다.

### 23.3 구독 관리 화면 `/subscriptions/manage/{manageToken}`

목적:

○ 로그인 없이 관리 링크로 구독 기업을 추가, 삭제, 해지한다.

표시 정보:

○ 마스킹된 이메일

○ 현재 구독 중인 기업

○ 기업 추가 목록

○ 전체 해지 CTA

○ 관리 링크 재발송 안내

이메일 마스킹 예시는 `te***@example.com`이다.

구독 기업 목록:

○ 각 기업 항목에는 기업명, 출처 블로그명, 최근 글 제목, 삭제 버튼이 노출된다.

○ 삭제 버튼 클릭 시 확인 dialog를 표시한다.

○ 삭제 성공 시 success toast를 표시한다.

기업 추가:

○ 추가 가능한 기업 목록을 표시한다.

○ 이미 구독 중인 기업은 disabled 또는 `구독 중` 상태로 표시한다.

○ 기업 추가 성공 시 선택 상태가 즉시 반영된다.

전체 해지:

○ 전체 해지는 danger action이다.

○ 화면 하단 또는 별도 danger zone에 배치한다.

○ 클릭 시 확인 dialog를 표시한다.

○ 확인 dialog 문구는 되돌릴 수 없음을 명확히 말한다.

관리 토큰 보호:

○ URL token은 화면 본문에 표시하지 않는다.

○ token을 복사하는 UI를 제공하지 않는다.

○ token 만료 시 재발송 CTA를 제공한다.

### 23.4 Mobile 구독 화면

○ 모든 panel은 단일 열로 배치한다.

○ 이메일 input이 먼저 나온다.

○ 기업 선택이 그 다음이다.

○ 선택된 기업 요약은 기업 선택 아래에 둔다.

○ 제출 CTA는 콘텐츠 흐름 하단에 둔다.

○ fixed bottom CTA는 MVP 기본으로 사용하지 않는다.

## 24. 관리자 화면 상세 디자인 스펙

### 24.1 화면 목적

관리자 화면은 수집 소스, 게시 글, 태그, 요약, 실패 항목을 운영자가 관리하는 내부 도구다.

공개 화면은 사용자 탐색에 집중하지만, 관리자 화면은 상태와 액션이 명확해야 한다.

### 24.2 공통 원칙

○ 관리자 화면은 공개 화면과 별도 정보 구조를 가진다.

○ 관리자 화면에는 내부 상태를 노출할 수 있다.

○ 단, 민감 정보는 노출하지 않는다.

○ 관리자 액션은 실수 방지를 위해 확인 단계를 제공한다.

○ 관리자 화면은 테이블과 dense list를 사용할 수 있다.

○ 공개 화면에서는 table 중심 UI를 사용하지 않는다.

### 24.3 관리자 레이아웃

```text
Admin Header
┌──────────────────────────────────────────────────────────────┐
│ Side navigation 220px │ Admin content                        │
│ Dashboard             │                                      │
│ Sources               │                                      │
│ Posts                 │                                      │
│ Failed Jobs           │                                      │
└──────────────────────────────────────────────────────────────┘
```

### 24.4 관리자 로그인 `/admin/login`

표시 정보:

○ 서비스명

○ 관리자 로그인 제목

○ 이메일 또는 관리자 ID input

○ 비밀번호 input

○ 로그인 CTA

○ 오류 문구

디자인:

○ 로그인 form은 중앙 정렬한다.

○ form width는 360px-420px이다.

○ 공개 사이트 Header를 그대로 사용하지 않아도 된다.

○ 로그인 실패 문구는 일반적으로 표시한다.

금지 정보:

○ 계정 존재 여부를 구체적으로 알려주지 않는다.

○ 인증 내부 오류를 노출하지 않는다.

### 24.5 관리자 대시보드 `/admin`

목적:

○ 운영자가 오늘 확인해야 할 문제와 대기 작업을 빠르게 파악한다.

표시 정보:

○ 최근 수집 결과

○ 수집 실패 건수

○ 게시 대기 글 수

○ 요약 실패 글 수

○ 신규 소스 요청 수

○ 최근 게시 글

○ 빠른 이동 링크

카드 구성:

○ 상단 metric card는 4개 이하로 제한한다.

○ 각 metric card는 제목, 숫자, 전일 대비 또는 짧은 보조 문구, 관련 목록 이동 CTA를 포함한다.

우선순위:

○ 실패와 검수 대기 항목을 가장 먼저 보이게 한다.

○ 정상 수집 수치는 보조 정보로 둔다.

### 24.6 소스 관리 `/admin/sources`

목적:

○ 수집 대상 기술 블로그 소스를 승인, 일시 정지, 거절한다.

표시 정보:

○ 기업명

○ 블로그명

○ RSS URL

○ 상태

○ 마지막 수집 시각

○ 최근 수집 결과

○ 액션

상태 필터:

○ 전체

○ 승인 대기

○ 승인됨

○ 일시 정지

○ 거절됨

액션:

○ 승인

○ 일시 정지

○ 재개

○ 거절

○ 테스트 수집

승인과 거절은 확인 dialog를 제공한다. 거절 시 사유 입력을 제공한다.

### 24.7 글 관리 `/admin/posts`

목적:

○ 수집된 글의 게시 상태, 태그, 요약 상태, 중복 후보를 관리한다.

표시 정보:

○ 제목

○ 기업

○ 출처

○ 발행일

○ 게시 상태

○ 요약 상태

○ 직군

○ 태그

○ 중복 후보 여부

○ 액션

필터:

○ 게시 상태

○ 요약 상태

○ 기업

○ 직군

○ 태그

○ 중복 후보

액션:

○ 게시

○ 숨김

○ 차단

○ 태그 수정

○ 요약 재생성

○ 상세 보기

차단은 danger action이다. 요약 재생성은 확인 dialog를 제공한다.

### 24.8 글 운영 상세 `/admin/posts/{id}`

목적:

○ 운영자가 하나의 글에 대한 메타데이터, 태그, 요약, 게시 상태를 세밀하게 관리한다.

표시 정보:

○ 원문 제목

○ 원문 URL

○ 기업

○ 출처

○ 발행일

○ 수집 시각

○ 게시 상태

○ 요약 상태

○ 현재 AI 요약

○ 직군 카테고리

○ 주제 태그

○ 중복 후보

○ 운영자 메모

액션:

○ 원문 열기

○ 게시

○ 숨김

○ 차단

○ 태그 저장

○ 요약 재생성

○ 운영자 메모 저장

디자인:

○ 화면은 2 column으로 구성할 수 있다.

○ 왼쪽은 원문 메타, 요약, 태그를 배치한다.

○ 오른쪽은 상태, 액션, 운영자 메모를 배치한다.

○ danger action은 오른쪽 하단 danger zone에 모은다.

### 24.9 관리자 상태 디자인

상태 Badge:

○ 상태는 badge로 표시한다.

○ published는 success를 사용한다.

○ hidden은 neutral을 사용한다.

○ blocked는 danger를 사용한다.

○ summary failed는 warning을 사용한다.

○ pending은 info를 사용한다.

실패 사유:

○ 관리자 화면에서는 실패 사유를 표시할 수 있다.

○ 실패 사유는 접힘 영역으로 제공할 수 있다.

○ stack trace는 기본 노출하지 않는다.

관리자 Toast:

○ 저장 성공 시 success toast를 표시한다.

○ 저장 실패 시 error toast를 표시한다.

○ 위험 액션 완료 시 warning 또는 success toast를 사용한다.

○ Toast에는 action 결과만 짧게 표시한다.

## 25. Figma 산출물 기준

### 25.1 필수 페이지 프레임

○ `Page / Home / Desktop`

○ `Page / Home / Mobile`

○ `Page / Post Detail / Desktop`

○ `Page / Post Detail / Mobile`

○ `Page / Companies / Desktop`

○ `Page / Company Detail / Desktop`

○ `Page / Tags / Desktop`

○ `Page / Tag Detail / Desktop`

○ `Page / Subscribe / Desktop`

○ `Page / Subscribe / Mobile`

○ `Page / Subscription Verify / State`

○ `Page / Subscription Manage / Desktop`

○ `Page / Admin Login / Desktop`

○ `Page / Admin Dashboard / Desktop`

○ `State / Empty`

○ `State / Error`

○ `State / Loading`

### 25.2 필수 컴포넌트 세트

○ Header

○ Footer

○ Search Box

○ Feed Item

○ Tag Chip

○ Company Card

○ Sidebar Panel

○ Primary Button

○ Secondary Button

○ Danger Button

○ Empty State

○ Error State

○ Loading Skeleton

○ Toast

○ Admin Status Badge

### 25.3 컴포넌트 Variant

Header:

○ Desktop

○ Mobile

○ Active route

Search Box:

○ Default

○ Focus

○ Typing

○ Submitted

Feed Item:

○ Default

○ Hover

○ Focus

○ Compact

Chip:

○ Default

○ Selected

○ Removable

○ Disabled

Button:

○ Primary

○ Secondary

○ Ghost

○ Danger

○ Loading

○ Disabled

Toast:

○ Success

○ Error

○ Info

○ Warning

### 25.4 네이밍 규칙

○ Page frame: `Page / Home / Desktop`

○ Component: `Component / Feed Item`

○ Variant: `State=Default`, `State=Hover`, `State=Focus`, `State=Selected`

## 26. 최종 디자인 리뷰 체크리스트

### 26.1 공통

○ Header와 page content max width가 1200px 기준으로 정리되어 있는가?

○ 전체 배경과 surface가 디자인 시스템 기준을 따르는가?

○ Pretendard 기반 타이포그래피가 적용되어 있는가?

○ Focus 상태가 제거되지 않았는가?

○ Loading, Empty, Error, Toast 상태가 모두 디자인되어 있는가?

### 26.2 메인 페이지

○ 메인 페이지 상단에는 Header만 존재하는가?

○ Header 아래 첫 핵심 요소가 단일 검색창인가?

○ 검색창 위에 큰 제목, 설명 문구, hero banner가 없는가?

○ 기본 상태에서 검색창 아래에 과도한 filter chip이 없는가?

○ 최신 글 feed가 화면의 중심인가?

○ Desktop에서 feed 오른쪽에 보조 정보 sidebar가 있는가?

○ Sidebar가 feed보다 시각적으로 강하지 않은가?

○ `Frontend`, `Backend` 선택이 Feed Toolbar 안에서 자연스럽게 가능한가?

○ Sidebar에 운영 상태가 노출되지 않는가?

○ Mobile에서 sidebar 정보가 하단 섹션으로 이동하는가?

### 26.3 글 상세

○ 목록으로 돌아가는 액션이 있는가?

○ 원문 보기 CTA가 첫 화면에서 발견되는가?

○ AI 요약이 원문 대체처럼 보이지 않는가?

○ 내부 상태명이 공개 화면에 노출되지 않는가?

○ 상세 본문 폭이 760px 내외로 유지되는가?

○ 관련 글이 본문보다 과하게 강하지 않은가?

### 26.4 탐색 화면

○ 기업 목록에서 기업을 선택할 근거가 충분한가?

○ 기업 상세에서 특정 기업에 고정된 화면임이 명확한가?

○ 태그 목록에서 태그 의미가 짧게 이해되는가?

○ 태그 상세에서 조건 해제가 가능한가?

○ 탐색 페이지 카드가 메인 feed보다 과하게 튀지 않는가?

### 26.5 구독 화면

○ 구독 화면이 설정 화면처럼 복잡해 보이지 않는가?

○ 사용자가 입력해야 하는 것이 이메일과 기업 선택뿐임이 명확한가?

○ 확인 메일을 눌러야 활성화된다는 점이 명확한가?

○ 관리 token이 화면에 표시되지 않는가?

○ 삭제와 전체 해지에 확인 단계가 있는가?

### 26.6 관리자 화면

○ 공개 화면과 관리자 화면의 정보 노출 기준이 분리되어 있는가?

○ 실패와 검수 대기 항목이 우선적으로 보이는가?

○ 위험 액션에 확인 단계가 있는가?

○ 테이블 컬럼이 과도하게 많아 가독성이 깨지지 않는가?

○ 민감 정보가 노출되지 않는가?

