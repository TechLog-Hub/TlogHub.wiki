# 공통 레이아웃 및 컴포넌트 상세 디자인 스펙

## 1. 문서 목적

이 문서는 Techlog Hub 웹사이트의 모든 화면에서 공통으로 사용하는 레이아웃, 컴포넌트, 상태 표현, 인터랙션 디자인 요구사항을 정의한다.

디자이너는 이 문서를 기준으로 Figma component set과 variant를 구성한다.

## 2. 공통 레이아웃

### 2.1 전체 페이지

○ 모든 공개 화면은 다음 기본 구조를 따른다.

■ Header

■ Page content

■ Footer

○ 전체 배경은 `#fafafa`를 사용한다.

○ 콘텐츠 표면은 흰색 `#ffffff`를 사용한다.

○ 최대 콘텐츠 폭은 `1200px`를 기준으로 한다.

○ 좌우 여백은 다음을 따른다.

■ Desktop: 24px

■ Mobile: 18px

○ 페이지 상단의 첫 콘텐츠는 Header 하단에서 48px 아래에 배치한다.

○ 단, 메인 페이지는 검색 집중을 위해 Header 하단에서 56px 아래에 검색창을 배치한다.

### 2.2 Desktop 레이아웃 그리드

○ 기본 그리드는 12 column 개념을 사용하되, 실제 디자인은 고정 폭 중심으로 잡는다.

○ 최대 폭은 `1200px`이다.

○ 주요 콘텐츠와 사이드바가 함께 있는 화면은 다음 폭을 사용한다.

■ Main feed: 760px

■ Sidebar: 300px

■ Gap: 32px

○ 남는 폭은 좌우 내부 여백 또는 정렬 보정에 사용한다.

### 2.3 Mobile 레이아웃

○ 767px 이하에서는 모든 페이지를 단일 열로 배치한다.

○ Desktop sidebar는 Mobile에서 오른쪽에 배치하지 않는다.

○ Sidebar 정보는 다음 중 하나로 전환한다.

■ 콘텐츠 하단 섹션

■ 접힌 accordion

■ 필터/보조정보 바텀시트

○ 모바일에서 주요 CTA는 화면 하단 fixed button으로 만들지 않는다. 콘텐츠 흐름 안에서 자연스럽게 배치한다.

## 3. Header

### 3.1 목적

○ Header는 사이트 전역 이동과 구독 진입을 담당한다.

○ Header는 메인 페이지에서도 유일한 상단 영역이다.

○ Header 아래에 별도 hero, 배너, 서비스 소개 영역을 추가하지 않는다.

### 3.2 Desktop 구성

○ Header에는 다음 요소가 노출되어야 한다.

■ 로고 마크

■ 서비스명 `Techlog Hub`

■ 주요 내비게이션

■ 구독 CTA

○ 주요 내비게이션 항목은 다음 순서를 기본으로 한다.

■ 아카이브

■ 기업

■ 태그

■ 구독

○ 우측 CTA는 `구독하기`를 기본으로 한다.

○ 검색 CTA는 메인 페이지에서는 Header에 두지 않는다. 메인 페이지는 본문 검색창이 핵심이기 때문이다.

○ 메인 외 페이지에서는 Header 우측에 `검색` 또는 `아카이브` 보조 CTA를 둘 수 있다.

### 3.3 Header 치수

○ Header 높이는 72px이다.

○ Header inner 최대 폭은 1200px이다.

○ Header inner 좌우 padding은 24px이다.

○ Logo mark는 28px x 28px이다.

○ Logo mark radius는 9px이다.

○ Navigation item 높이는 40px 내외이다.

○ Navigation item 좌우 padding은 14px이다.

### 3.4 Header 시각 상태

○ 기본 배경은 white 88%와 blur를 사용한다.

○ Header 하단에 1px border `#e8e8e8`를 둔다.

○ 활성 메뉴는 다음 중 하나로 표시한다.

■ pill background `#f5f6f8`

■ text color `#0f0f0f`

○ 비활성 메뉴는 text color `#666666`을 사용한다.

○ Hover 상태는 white background 또는 `#f5f6f8` background로 표현한다.

○ Focus 상태는 brand color outline을 제공한다.

### 3.5 Mobile Header

○ Mobile Header는 2줄까지 허용한다.

○ 첫 줄에는 로고와 구독 CTA를 둔다.

○ 두 번째 줄에는 navigation을 둔다.

○ Navigation은 가로 스크롤을 허용한다.

○ 구독 CTA는 숨기지 않는다.

○ 보조 CTA는 390px 이하에서 숨길 수 있다.

## 4. Footer

### 4.1 목적

○ Footer는 서비스의 원문 출처 원칙과 최소 정책 링크를 제공한다.

○ Footer는 콘텐츠보다 시각적으로 약해야 한다.

### 4.2 구성

○ Footer에는 다음이 노출되어야 한다.

■ 안내 문구

■ 서비스 소개 링크

■ 개인정보 처리방침 링크

■ 문의 링크

■ 소스 제안 링크

○ 안내 문구는 다음 의미를 포함해야 한다.

■ Techlog Hub는 요약과 탐색 경험을 제공한다.

■ 원문은 각 기업 기술 블로그에서 확인한다.

### 4.3 디자인

○ Footer 최대 폭은 1200px이다.

○ Footer top margin은 최소 64px이다.

○ Footer bottom padding은 48px이다.

○ Footer text size는 13px이다.

○ Footer text color는 `#999999`이다.

○ Footer link hover는 brand color로 표시한다.

## 5. Search Box

### 5.1 목적

○ Search Box는 메인 페이지의 가장 중요한 행동 요소다.

○ 검색은 사용자가 기업, 기술 키워드, 글 제목, 직군을 입력해 글을 찾는 시작점이다.

### 5.2 Desktop 디자인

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

### 5.3 Mobile 디자인

○ 폭은 컨테이너 100%이다.

○ 높이는 56px이다.

○ input text size는 18px 내외다.

○ 검색창 양쪽 padding은 18px이다.

### 5.4 상태

○ Default

■ placeholder만 표시한다.

○ Focus

■ 커서와 focus outline을 표시한다.

■ 최근 검색어를 표시할 수 있지만 MVP 필수는 아니다.

○ Typing

■ 입력값을 표시한다.

■ clear button을 오른쪽에 표시할 수 있다.

○ Submitted

■ 검색어는 유지된다.

■ 검색 결과 화면으로 feed title이 변경된다.

○ Error

■ 검색창 자체를 오류처럼 보이게 하지 않는다.

■ 결과 영역에서 오류를 안내한다.

## 6. Feed Item

### 6.1 목적

○ Feed Item은 최신 기술 블로그 글을 뉴스 피드처럼 훑게 하는 기본 단위다.

○ 사용자는 Feed Item에서 글을 읽을지 판단할 수 있어야 한다.

### 6.2 필수 표시 항목

○ Feed Item에는 다음이 노출되어야 한다.

■ 기업명

■ 출처 블로그명

■ 발행일

■ 제목

■ AI 요약 미리보기

■ 직군 카테고리

■ 주제 태그

○ 선택 표시 항목은 다음이다.

■ 읽기 시간

■ 원문 도메인

■ 신규 글 표시

### 6.3 표시 금지 항목

○ 공개 Feed Item에는 다음을 노출하지 않는다.

■ 수집 상태

■ 게시 상태

■ 요약 상태 원본값

■ 요약 실패 사유

■ 분류 신뢰도

■ 내부 ID

### 6.4 디자인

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

### 6.5 인터랙션

○ Feed Item 전체는 상세 페이지로 이동 가능한 클릭 영역이다.

○ Tag chip도 클릭 가능하게 할 경우, event target이 상세 이동과 충돌하지 않게 디자인한다.

○ Hover 영역은 카드 전체다.

○ Keyboard focus 시 카드 외곽에 brand outline을 표시한다.

## 7. Chip

### 7.1 종류

○ Chip 종류는 다음이다.

■ 직군 Chip

■ 주제 태그 Chip

■ 기업 Chip

■ 선택 상태 Chip

■ 적용된 필터 Chip

### 7.2 디자인

○ 높이는 36px이다.

○ radius는 999px이다.

○ padding은 좌우 14px이다.

○ 기본 배경은 white이다.

○ 기본 border는 `#e8e8e8`이다.

○ 선택 상태는 brand soft background와 brand text를 사용한다.

○ 비활성 chip은 opacity를 낮추지 말고 muted text를 사용한다.

### 7.3 개수 제한

○ Feed Item 안에서는 chip을 최대 5개까지 노출한다.

○ 초과 태그는 `+N` 형태로 묶는다.

○ 상세 화면에서는 모든 주요 태그를 노출할 수 있다.

## 8. Sidebar Panel

### 8.1 목적

○ Sidebar Panel은 메인 피드의 보조 탐색 정보를 제공한다.

○ Sidebar는 주요 콘텐츠보다 시각적으로 약해야 한다.

### 8.2 Desktop 배치

○ Sidebar는 메인 페이지에서 오른쪽에 배치한다.

○ 폭은 300px이다.

○ Feed column과의 gap은 32px이다.

○ Sidebar 내부 panel 간 gap은 12px 또는 16px이다.

### 8.3 포함 가능한 패널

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

### 8.4 금지 패널

○ 공개 Sidebar에는 다음을 배치하지 않는다.

■ 수집 실패 건수

■ 요약 실패 건수

■ 관리자 검수 대기 수

■ 워커 처리 상태

■ 내부 운영 로그

## 9. Toast

### 9.1 목적

○ Toast는 사용자가 요청한 액션의 결과를 짧게 알려준다.

○ 공개 화면에서는 Toast를 과도하게 사용하지 않는다.

### 9.2 타입

○ Toast 타입은 다음을 가진다.

■ success

■ error

■ info

■ warning

### 9.3 위치

○ 기본 위치는 bottom-center다.

○ Mobile에서도 bottom-center를 유지한다.

○ 하단 CTA와 겹칠 경우 CTA 위로 16px 띄운다.

### 9.4 닫힘 정책

○ 기본 자동 닫힘은 3초다.

○ error toast는 사용자가 읽을 수 있도록 5초까지 허용한다.

○ 사용자는 닫기 버튼으로 직접 닫을 수 있다.

### 9.5 사용처

○ 구독 요청 성공

○ 구독 기업 추가/삭제 성공

○ 네트워크 오류

○ 필터 초기화 완료는 Toast를 사용하지 않는다. 화면 상태 변화만으로 충분하다.

## 10. Empty State

### 10.1 구성

○ Empty State에는 다음이 노출되어야 한다.

■ 짧은 제목

■ 현재 조건 설명

■ 조건 초기화 CTA

■ 대안 탐색 링크

### 10.2 디자인

○ 큰 일러스트를 필수로 두지 않는다.

○ 텍스트는 중앙 정렬 또는 콘텐츠 column 정렬을 따른다.

○ CTA는 1개를 기본으로 한다.

○ 보조 링크는 1개까지 허용한다.

## 11. Error State

### 11.1 구성

○ Error State에는 다음이 노출되어야 한다.

■ 사용자 친화적 오류 문구

■ 다시 시도 CTA

■ 아카이브 이동 또는 이전 화면 이동 링크

### 11.2 금지

○ 공개 Error State에는 다음을 표시하지 않는다.

■ stack trace

■ trace id

■ raw API error code

■ internal server message

## 12. Loading State

### 12.1 Feed Loading

○ Feed 영역은 skeleton row를 사용한다.

○ Skeleton row는 실제 Feed Item과 유사한 높이를 가진다.

○ 전체 화면 spinner만 단독으로 사용하지 않는다.

### 12.2 Detail Loading

○ 제목 skeleton, meta skeleton, summary box skeleton을 순서대로 표시한다.

○ 원문 CTA는 데이터 준비 전까지 표시하지 않거나 disabled로 표시한다.

### 12.3 Subscribe Loading

○ 제출 버튼에 loading 상태를 표시한다.

○ 중복 제출을 막기 위해 버튼을 disabled 처리한다.

○ 입력값은 유지한다.

