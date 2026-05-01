# 메인 페이지 상세 디자인 스펙

## 1. 화면 목적

메인 페이지는 Techlog Hub의 기본 진입점이다.

사용자는 이 화면에서 다음을 수행한다.

○ 최신 기업 기술 블로그 글을 최신순으로 확인한다.

○ Google처럼 단일 검색창에 키워드를 입력해 글을 찾는다.

○ Feed 영역에서 Frontend, Backend 등 관심 직군으로 최신 글을 좁힌다.

○ 오른쪽 보조 정보 영역에서 인기 태그, 활발한 기업, 구독 진입을 확인한다.

## 2. 핵심 디자인 제약

○ 메인 페이지 상단에는 Header만 둔다.

○ Header 아래에는 검색어 입력창 딱 하나만 배치한다.

○ 검색창 위에는 큰 제목, 설명 문구, 히어로 배너를 배치하지 않는다.

○ 검색창 바로 아래에는 기본 상태에서 필터 칩을 노출하지 않는다.

○ 최신 글 리스트는 뉴스 피드처럼 세로로 배치한다.

○ 메인 콘텐츠는 1200px 안쪽 중앙 정렬을 기준으로 한다.

○ 피드 오른쪽에는 보조 정보 sidebar를 배치한다.

○ sidebar는 피드를 보조해야 하며, 피드보다 강한 CTA나 대시보드처럼 보이면 안 된다.

## 3. Desktop 전체 레이아웃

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

## 4. Header 영역

### 4.1 노출 요소

○ Header에는 다음만 노출한다.

■ 로고

■ 아카이브

■ 기업

■ 태그

■ 구독

■ 구독하기 CTA

### 4.2 금지 요소

○ 메인 Header에는 다음을 노출하지 않는다.

■ 별도 검색 버튼

■ 통계 배너

■ 운영 상태

■ 관리자 링크

■ 소스 수집 상태

## 5. Search Zone

### 5.1 위치

○ Header 하단에서 56px 아래에 배치한다.

○ 화면 중앙에 단독 배치한다.

○ Search Zone의 최대 폭은 720px이다.

○ Search Zone 주변에는 충분한 여백을 둔다.

### 5.2 Search Box 구성

○ Search Box에는 다음이 포함된다.

■ 검색 아이콘

■ 검색 입력 placeholder

■ 입력값 clear 버튼

■ 제출 상태 표시 또는 enter 안내는 선택 사항

○ placeholder는 다음을 사용한다.

■ `회사, 기술, 글 제목 검색`

○ 검색어 예시는 placeholder가 아니라 focus 상태의 suggestion으로만 제공할 수 있다.

### 5.3 Search Box 상태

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

### 5.4 검색 추천 panel

○ MVP 필수는 아니다.

○ 표시할 경우 Search Box 바로 아래에 뜨는 floating panel로 구성한다.

○ 추천 항목은 최대 5개다.

○ 추천 항목 유형은 다음이다.

■ 최근 검색어

■ 인기 태그

■ 기업명

○ panel은 feed 시작 위치를 밀어내지 않는 overlay로 처리한다.

## 6. Feed Zone

### 6.1 위치

○ Search Box 하단에서 48px 아래에 시작한다.

○ Feed column 폭은 760px이다.

○ Feed column은 왼쪽에 배치한다.

○ 오른쪽 Sidebar와 32px gap을 둔다.

### 6.2 Feed Toolbar

○ Feed Toolbar는 feed list 바로 위에 배치한다.

○ Feed Toolbar에는 다음이 노출되어야 한다.

■ 섹션 제목

■ 결과 수

■ 직군 quick filter

■ 정렬 control

○ 기본 섹션 제목은 `최신 기술 블로그`다.

○ 검색어가 있을 때 섹션 제목은 `검색 결과`로 바꿀 수 있다.

○ 결과 수는 `총 128개` 형태로 표시한다.

### 6.3 직군 Quick Filter

○ 직군 Quick Filter는 검색창 바로 아래가 아니라 Feed Toolbar 안에 둔다.

○ 기본 항목은 다음이다.

■ 전체

■ Frontend

■ Backend

■ Data

■ Mobile

■ Infra

○ 선택 방식은 단일 선택 또는 복수 선택 중 하나를 선택한다.

○ MVP 디자인 기준은 단일 선택을 우선한다.

○ 선택된 직군은 brand soft chip으로 표시한다.

○ 직군 선택 시 feed list가 갱신된다.

○ 검색어가 있는 상태에서 직군을 선택하면 검색어는 유지된다.

### 6.4 Sort Control

○ 기본 정렬은 최신순이다.

○ 검색어가 있는 경우 관련도순을 기본으로 할 수 있다.

○ Sort Control에는 다음 옵션이 있다.

■ 최신순

■ 관련도순

○ Sort Control은 작은 select 또는 segmented button으로 표시한다.

○ Sort Control은 Feed Toolbar 오른쪽에 배치한다.

### 6.5 Feed Item 반복

○ Feed Item은 최신순으로 세로 배치한다.

○ 각 Feed Item은 동일한 구조를 유지한다.

○ 카드 간 간격은 10px 또는 12px이다.

○ 첫 화면에서는 최소 3개 이상의 Feed Item이 보여야 한다.

○ 피드가 너무 카드형 대시보드처럼 보이지 않도록 카드 테두리와 그림자는 약하게 둔다.

### 6.6 Feed Item 필드

○ 각 Feed Item에는 다음이 노출되어야 한다.

■ 기업명

■ 출처 블로그명

■ 발행일

■ 제목

■ AI 요약 미리보기

■ 직군 chip

■ 주제 tag chip

○ 발행일은 `YYYY.MM.DD` 형식이다.

○ 최신 글임을 강조할 때도 `NEW` 배지는 남발하지 않는다.

○ `NEW` 배지는 24시간 이내 글에만 사용한다.

### 6.7 Feed Item 클릭

○ Feed Item을 클릭하면 글 상세 페이지로 이동한다.

○ 제목만 클릭 가능하게 하지 말고 카드 전체를 클릭 영역으로 본다.

○ Tag chip을 클릭 가능한 요소로 만들 경우, chip hover와 card hover를 시각적으로 구분한다.

### 6.8 Feed 페이지네이션

○ MVP는 무한 스크롤을 사용하지 않는다.

○ Feed 하단에 pagination을 배치한다.

○ Pagination 구성은 다음이다.

■ 이전

■ 페이지 번호

■ 다음

○ 현재 페이지는 brand soft background로 표시한다.

○ 첫 페이지에서 이전 버튼은 disabled 상태다.

## 7. Right Sidebar

### 7.1 위치

○ Sidebar는 Desktop에서 Feed 오른쪽에 배치한다.

○ Sidebar 폭은 300px이다.

○ Sidebar는 Feed 시작선과 같은 y 위치에서 시작한다.

○ Sidebar는 첫 화면에서 Feed보다 위로 올라오지 않는다.

### 7.2 Sidebar 섹션

○ Sidebar에는 다음 섹션을 배치한다.

■ 오늘 많이 본 태그

■ 자주 업데이트된 기업

■ 구독 안내

■ 이번 주 새 글

○ 섹션은 모두 필수는 아니지만, desktop 기본 시안에는 최소 3개를 배치한다.

### 7.3 오늘 많이 본 태그

○ 제목은 `오늘 많이 본 태그`다.

○ 태그는 최대 5개 노출한다.

○ 각 태그는 다음 정보를 가진다.

■ 태그명

■ 글 수

○ 태그 클릭 시 태그 상세 또는 태그 필터 목록으로 이동한다.

### 7.4 자주 업데이트된 기업

○ 제목은 `자주 업데이트된 기업`이다.

○ 기업은 최대 3개 노출한다.

○ 각 기업은 다음 정보를 가진다.

■ 기업명

■ 최신 글 날짜

■ 이번 주 글 수

○ 기업 클릭 시 기업 상세로 이동한다.

### 7.5 구독 안내

○ 제목은 `관심 기업 새 글 받기`다.

○ 설명은 1-2줄로 제한한다.

○ CTA는 `구독 설정`이다.

○ 이 카드는 sidebar에서 가장 강한 CTA가 될 수 있지만, feed item보다 크면 안 된다.

### 7.6 이번 주 새 글

○ 제목은 `이번 주 새 글`이다.

○ 숫자는 1개 또는 2개까지만 표시한다.

○ 예시는 다음이다.

■ `새 글 42개`

■ `업데이트 기업 12곳`

○ 운영 상태처럼 보이는 수치는 사용하지 않는다.

## 8. Mobile 메인 페이지

### 8.1 레이아웃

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

### 8.2 Search

○ Header 하단 32px 아래에 배치한다.

○ 폭은 100%이다.

○ 검색창 높이는 56px이다.

### 8.3 Feed

○ Feed Item은 단일 열이다.

○ 카드 padding은 20px이다.

○ 제목은 최대 2줄이다.

○ 요약은 최대 2줄이다.

### 8.4 Sidebar 변환

○ Sidebar는 오른쪽에 배치하지 않는다.

○ Sidebar 섹션은 Feed 하단에 순서대로 배치한다.

○ `구독 안내`는 너무 빨리 등장하지 않게 Feed 이후로 배치한다.

## 9. 메인 페이지 상태 디자인

### 9.1 기본 상태

○ Search Box가 중앙에 있다.

○ Feed에는 최신 글이 최신순으로 보인다.

○ Sidebar에는 보조 탐색 정보가 보인다.

### 9.2 검색 결과 상태

○ Search Box에는 검색어가 유지된다.

○ Feed Toolbar 제목이 `검색 결과`로 바뀐다.

○ 결과 수를 표시한다.

○ 정렬은 `관련도순`을 기본으로 할 수 있다.

### 9.3 직군 선택 상태

○ 선택된 직군 chip은 brand soft background를 사용한다.

○ Feed Toolbar 아래에 적용 조건 요약을 작게 표시할 수 있다.

○ 검색창 주변에는 필터 chip을 표시하지 않는다.

### 9.4 빈 결과 상태

○ Feed column 안에 Empty State를 표시한다.

○ Empty State에는 다음이 있다.

■ `조건에 맞는 글이 없어요`

■ 현재 검색어 또는 필터 요약

■ `조건 초기화` CTA

■ 인기 태그 보기 링크

### 9.5 오류 상태

○ Feed column 안에 Error State를 표시한다.

○ Error State에는 다음이 있다.

■ `글 목록을 불러오지 못했어요`

■ `다시 시도` CTA

○ 검색창은 오류 상태로 표시하지 않는다.

### 9.6 로딩 상태

○ Search Box는 유지된다.

○ Feed Item 영역에는 skeleton row 5개를 표시한다.

○ Sidebar는 기존 정보를 유지하거나 skeleton panel을 표시한다.

## 10. 메인 페이지 디자인 리뷰 체크리스트

○ Header 아래 첫 요소가 단일 검색창인가?

○ 검색창 위에 히어로 문구가 없는가?

○ 기본 상태에서 검색창 아래에 과도한 필터 chip이 없는가?

○ Feed가 최신 글 중심으로 보이는가?

○ Frontend, Backend 선택이 Feed Toolbar 안에서 자연스럽게 가능한가?

○ Sidebar가 보조 정보로 보이는가?

○ Sidebar에 운영 상태가 노출되지 않는가?

○ Mobile에서 Sidebar가 하단 섹션으로 자연스럽게 이동하는가?

