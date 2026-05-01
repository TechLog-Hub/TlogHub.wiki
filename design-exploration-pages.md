# 기업 및 태그 탐색 페이지 상세 디자인 스펙

## 1. 문서 목적

이 문서는 기업 목록, 기업 상세, 태그 목록, 태그 상세 화면의 디자인 요구사항을 정의한다.

탐색 페이지의 목적은 사용자가 검색어 없이도 관심 기업과 주제로 글을 발견하게 하는 것이다.

## 2. 공통 탐색 페이지 원칙

○ 탐색 페이지는 메인 페이지보다 설명을 조금 더 제공할 수 있다.

○ 그러나 큰 마케팅 히어로는 사용하지 않는다.

○ Page title은 짧고 명확해야 한다.

○ 탐색 페이지의 카드들은 정보 탐색용이며, feed보다 과하게 화려하면 안 된다.

○ 모든 탐색 카드는 클릭 가능한 영역과 비클릭 영역을 명확히 구분한다.

## 3. 기업 목록 페이지

### 3.1 화면 목적

○ 사용자가 관심 기업을 찾는다.

○ 기업별 기술 블로그 성격을 파악한다.

○ 기업 상세 또는 구독 화면으로 이동한다.

### 3.2 레이아웃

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

### 3.3 필수 표시 정보

○ 기업 목록 페이지에는 다음이 노출되어야 한다.

■ 기업명

■ 출처 블로그명

■ 기업 설명

■ 대표 태그

■ 아카이브된 글 수

■ 최신 글 발행일

○ 선택 표시 정보는 다음이다.

■ 구독자 수

■ 구독 CTA

■ 최근 업데이트 빈도

### 3.4 검색 영역

○ 기업 검색 input을 Page title 아래에 둔다.

○ placeholder는 `기업명 또는 블로그명 검색`이다.

○ 검색 input은 메인 페이지 검색창보다 작게 표현한다.

○ 검색 결과가 없으면 Empty State를 표시한다.

### 3.5 기업 카드

○ 기업 카드는 다음 구조를 가진다.

■ 출처 블로그명

■ 기업명

■ 짧은 설명

■ 대표 태그 chip 3개

■ 글 수

■ 최신 글 날짜

○ 카드 높이는 190px-220px 내외를 목표로 한다.

○ Desktop은 3열 grid다.

○ Tablet은 2열 grid다.

○ Mobile은 1열 list다.

○ 카드 클릭 시 기업 상세로 이동한다.

### 3.6 기업 카드 상태

○ Default

■ white background

■ gray border

○ Hover

■ border brand soft

■ 약한 shadow

○ Focus

■ brand outline

○ Empty

■ `조건에 맞는 기업이 없어요`

■ `검색어 지우기` CTA

## 4. 기업 상세 페이지

### 4.1 화면 목적

○ 특정 기업의 최신 글을 모아 보여준다.

○ 해당 기업이 자주 다루는 주제를 알려준다.

○ 사용자가 기업 구독을 시작하게 한다.

### 4.2 레이아웃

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

### 4.3 Company Header

○ Company Header에는 다음이 노출되어야 한다.

■ 기업명

■ 출처 블로그명

■ 기업 설명

■ 대표 태그

■ 구독 CTA

■ 아카이브된 글 수

○ Company Header는 white surface 또는 매우 연한 background를 사용한다.

○ radius는 24px 내외다.

○ padding은 32px이다.

○ 기업명은 42px 내외다.

### 4.4 Company Feed

○ Company Feed는 메인 Feed Item과 같은 구조를 사용한다.

○ Feed Toolbar 제목은 `{기업명} 최신 글`이다.

○ 정렬 control을 제공한다.

○ 페이지네이션을 제공한다.

○ 해당 기업 글이 없으면 Empty State를 표시한다.

### 4.5 Company Sidebar

○ Sidebar에는 다음을 표시할 수 있다.

■ 많이 연결된 태그

■ 이 기업의 최근 업데이트

■ 비슷한 기업

■ 구독 안내

○ 공개 sidebar에는 수집 실패 같은 운영 정보를 표시하지 않는다.

## 5. 태그 목록 페이지

### 5.1 화면 목적

○ 사용자가 기술 주제를 기준으로 글을 발견하게 한다.

○ 태그의 의미와 연결 직군을 파악하게 한다.

### 5.2 레이아웃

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

### 5.3 필수 표시 정보

○ 태그 목록에는 다음이 노출되어야 한다.

■ 태그명

■ 태그 설명

■ 연결된 글 수

■ 연결 직군

### 5.4 태그 검색

○ 태그 검색 input placeholder는 `기술 태그 검색`이다.

○ 검색 input은 기업 검색 input과 같은 크기 체계를 따른다.

○ 검색 결과가 없으면 Empty State를 표시한다.

### 5.5 태그 카드

○ 태그 카드는 다음 구조를 가진다.

■ 글 수

■ 태그명

■ 짧은 설명

■ 연결 직군 chip

○ 태그 카드 설명은 최대 2줄이다.

○ Desktop은 3열 grid다.

○ Tablet은 2열 grid다.

○ Mobile은 1열 list다.

○ 카드 클릭 시 태그 상세로 이동한다.

### 5.6 태그 카드 밀도

○ 태그 카드는 기업 카드보다 더 단순해야 한다.

○ 한 카드에 태그를 추가로 많이 넣지 않는다.

○ 유사 태그를 같은 화면에서 중복 노출하지 않도록 정규화된 이름을 사용한다.

## 6. 태그 상세 페이지

### 6.1 화면 목적

○ 특정 태그에 연결된 글을 최신순 또는 관련도순으로 보여준다.

○ 사용자가 해당 주제의 기업과 직군 흐름을 파악하게 한다.

### 6.2 레이아웃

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

### 6.3 Tag Header

○ Tag Header에는 다음이 노출되어야 한다.

■ 태그명

■ 태그 설명

■ 연결 글 수

■ 연결 직군

■ 조건 해제 또는 전체 글 보기 CTA

### 6.4 Tag Feed

○ Feed Item은 메인 Feed Item과 같은 구조를 사용한다.

○ Feed Toolbar 제목은 `{태그명} 글`이다.

○ 기업 필터와 직군 필터를 추가로 적용할 수 있다.

○ 조건이 추가되면 applied condition을 표시한다.

### 6.5 Related Sidebar

○ Sidebar에는 다음을 표시할 수 있다.

■ 이 태그를 많이 쓰는 기업

■ 함께 쓰이는 태그

■ 관련 직군

○ 각 항목은 5개 이하로 제한한다.

## 7. 탐색 페이지 공통 상태

### 7.1 Loading

○ 검색 input은 유지한다.

○ card grid에는 skeleton card를 표시한다.

○ feed에는 skeleton row를 표시한다.

### 7.2 Empty

○ 조건에 맞는 결과가 없다는 문구를 표시한다.

○ 검색어 또는 조건을 함께 표시한다.

○ 조건 초기화 CTA를 제공한다.

### 7.3 Error

○ 데이터를 불러오지 못했다는 문구를 표시한다.

○ 다시 시도 CTA를 제공한다.

## 8. 디자인 리뷰 체크리스트

○ 기업 목록에서 기업을 선택할 근거가 충분한가?

○ 기업 상세에서 특정 기업에 고정된 화면임이 명확한가?

○ 태그 목록에서 태그 의미가 짧게 이해되는가?

○ 태그 상세에서 조건 해제가 가능한가?

○ 탐색 페이지 카드가 메인 feed보다 과하게 튀지 않는가?

○ 공개 화면에 운영 상태가 노출되지 않는가?

