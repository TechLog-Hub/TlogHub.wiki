# Techlog Hub 소스 및 아카이브 라이프사이클 스펙

## 1. 문서 목적

이 문서는 소스와 아카이브 글의 상태, 상태 전이, 게시 판정 규칙, 중복 대표 선정 규칙을 정의한다.

## 2. 소스 라이프사이클

### 2.1 소스 상태

- `proposed`
  등록 요청이 생성되었으나 아직 승인되지 않은 상태
- `approved`
  수집 대상에 포함된 상태
- `paused`
  일시적으로 수집 대상에서 제외된 상태
- `rejected`
  수집 대상에서 영구 제외된 상태

### 2.2 소스 상태 전이

- `proposed -> approved`
  운영자 승인 시
- `proposed -> rejected`
  운영자 거절 시
- `approved -> paused`
  구조 변경, 정책 이슈, 오류 누적 등으로 일시 정지 시
- `paused -> approved`
  정상화 후 재개 시
- `approved -> rejected`
  정책상 더 이상 허용하지 않기로 결정한 경우

### 2.3 소스 상태별 처리 규칙

- `proposed`
  수집하지 않는다.
- `approved`
  주기 수집 대상이다.
- `paused`
  신규 수집은 하지 않지만 기존 게시 글은 유지한다.
- `rejected`
  신규 수집하지 않으며 운영자 검토 후 기존 게시 글 처리 정책을 별도 적용한다.

## 3. 아카이브 글 라이프사이클

아카이브 글은 하나의 단일 상태값으로 관리하지 않는다. 구현 시에는 최소한 아래 세 축을 분리한다.

- 처리 상태 `processing_state`
- 공개 상태 `visibility_state`
- 요약 상태 `summary_state`

### 3.1 처리 상태 `processing_state`

- `collected`
  수집과 기본 저장이 완료된 상태
- `classified`
  대표 기업 판별과 기본 태깅이 완료된 상태
- `review_required`
  자동 처리만으로 게시 여부를 결정하기 어려운 상태

### 3.2 공개 상태 `visibility_state`

- `draft`
  아직 공개되지 않은 상태
- `published`
  공개 목록과 상세에서 노출되는 상태
- `hidden`
  일시 비노출 상태
- `blocked`
  정책 또는 품질 이유로 공개 차단된 상태

### 3.3 요약 상태 `summary_state`

- `pending`
  요약 생성 대기 또는 생성 중 상태
- `ready`
  요약이 준비된 상태
- `failed`
  요약 생성이 실패한 상태
- `hidden`
  요약 자체를 비노출하기로 한 상태

### 3.4 기본 상태 전이

#### 처리 상태 전이

- `collected -> classified`
  기업 분류와 기본 태깅 완료 시
- `collected -> review_required`
  대표 기업 판별 실패 또는 메타데이터 불완전 시
- `classified -> review_required`
  중복 판정 불명확 또는 정책 검토 필요 시

#### 공개 상태 전이

- `draft -> published`
  자동 게시 조건 또는 운영자 게시 조건 충족 시
- `draft -> blocked`
  정책상 공개 차단 시
- `published -> hidden`
  일시 비노출 처리 시
- `hidden -> published`
  재게시 시
- `published -> blocked`
  정책상 차단 시

#### 요약 상태 전이

- `pending -> ready`
  요약 생성 성공 시
- `pending -> failed`
  재시도 기준 초과 시
- `failed -> pending`
  운영자 재생성 요청 시
- `ready -> hidden`
  운영자 비노출 처리 시

## 4. 게시 판정 규칙

### 4.1 자동 게시 가능 조건

다음 조건을 모두 만족하면 자동 게시 가능 상태로 본다.

- 소스 상태가 `approved`다.
- 원문 URL과 제목이 정상 저장되었다.
- 대표 기업이 1개 판별되었다.
- 정책 차단 플래그가 없다.

### 4.2 자동 게시 보류 조건

다음 조건 중 하나라도 만족하면 `review_required`로 보낸다.

- 대표 기업을 판별할 수 없다.
- 중복 여부가 불명확하다.
- 정책 위반 가능성이 있다.
- 원문 메타데이터가 불완전하다.

### 4.3 요약과 게시 관계

- 요약 완료는 바람직하지만 절대적인 게시 선행조건이 아니다.
- 게시 가능 조건을 충족하면 `summary_state = pending` 또는 `failed`여도 `visibility_state = published`가 될 수 있다.
- 단, UI는 요약 부재를 사용자에게 명시해야 한다.

## 5. 중복 및 대표 글 선정 규칙

### 5.1 중복 유형

- `exact_duplicate`
  canonical URL 또는 원문 URL이 동일한 경우
- `near_duplicate`
  제목과 발행 시각, 본문 유사도가 높아 실질적으로 같은 글로 볼 수 있는 경우

### 5.2 exact duplicate 처리

- 같은 글로 판단되면 기존 대표 글에 수집 이력만 추가한다.
- 신규 공개 글을 별도로 만들지 않는다.

### 5.3 near duplicate 대표 선정 우선순위

대표 글은 다음 우선순위로 선택한다.

1. 공식 기업 블로그 원문
2. 가장 먼저 발행된 글
3. 메타데이터가 더 완전한 글
4. 기존에 이미 공개 중인 글

### 5.4 중복 후보의 운영 처리

- 시스템이 확정하지 못한 near duplicate는 `review_required` 후보로 묶는다.
- 운영자는 대표 글과 병합 대상을 선택할 수 있다.

## 6. 슬러그 및 공개 주소 기준

- 공개 글의 slug는 기본적으로 제목 기반 slug를 사용한다.
- 제목 중복 시 고유 식별자를 suffix로 붙인다.
- 대표 글이 변경되더라도 기존 공개 주소는 가능하면 유지한다.

## 7. 개발 시사점

- 게시 상태와 요약 상태를 하나의 값으로 뭉개지 않고 분리 구현해야 한다.
- 중복 판정은 수집 단계와 게시 단계 모두에 영향을 주므로 별도 정책 모듈로 다룬다.
- `processing_state = review_required`는 운영자 큐의 핵심 상태다.

