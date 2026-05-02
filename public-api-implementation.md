# 공개 조회 API 구현 노트

## 목적

`feat/public-posts-api` 작업에서 공개 사용자가 사용하는 1차 조회 API를 구현한다.
이 문서는 Controller, Service, Repository 조합과 응답 계약, 테스트 범위를 기록한다.

## 구현 API

| Method | Path | 책임 |
| --- | --- | --- |
| `GET` | `/api/v1/public/posts` | 최신 공개 글 목록, 제목 token AND 검색, 기업/직군/태그 필터 |
| `GET` | `/api/v1/public/posts/{slug}` | 공개 글 상세, AI 요약, 원문 링크 |
| `GET` | `/api/v1/public/filters` | 기업, 직군, 주제 태그 필터 메타데이터 |

## 패키지 구조

```text
publicapi/
  api/
    PublicPostController.java
  application/
    PublicPostQuery.java
    PublicPostQueryService.java
    PublicPostSort.java
  dto/
    PublicPostSearchRequest.java
    PublicPostListItemResponse.java
    PublicPostDetailResponse.java
    PublicFilterMetadataResponse.java
  error/
    PublicApiErrorCode.java
common/
  dto/
    PageResponse.java
  error/
    ErrorCode.java
    ErrorLogLevel.java
    CommonErrorCode.java
    BusinessException.java
    ErrorResponse.java
    FieldErrorResponse.java
    FieldErrorMapper.java
    ErrorResponseFactory.java
    TraceIdResolver.java
    GlobalExceptionHandler.java
  util/
    StringNormalizer.java
    CollectionSupport.java
    EnumParser.java
    UrlSupport.java
    SlugSupport.java
    CryptoSupport.java
    MaskingSupport.java
    KeySupport.java
```

## Controller 기준

- Controller는 `publicapi.api`에 둔다.
- Base path는 `/api/v1/public`이다.
- Controller는 request binding과 기본값 확정만 수행하고 business logic은 `PublicPostQueryService`에 위임한다.
- Swagger 문서는 [API 문서화 기준](api-documentation-convention)에 따라 `publicapi.docs.PublicPostApiDocs` interface로 분리한다.
- Controller는 `PublicPostApiDocs`를 구현한다.
- `PublicPostSearchRequest`는 query parameter를 받아 `PublicPostQuery`로 변환한다.
- page 기본값은 `0`, size 기본값은 `24`, 최대 size는 `100`이다.
- sort는 `latest`, `relevance`만 허용한다. MVP에서는 둘 다 DB 최신순 정렬로 처리하고, relevance는 Elasticsearch 단계에서 고도화한다.
- 필터 query parameter는 반복 입력을 허용한다. 예: `company=toss&company=naver`.

## 조회 전략

목록 조회는 하네스 Repository 기준을 따른다.

1. `ArchivedPostQueryRepository.searchPublished`가 root page를 QueryDSL projection으로 조회한다.
2. page 안의 post id 목록으로 직군과 태그를 별도 조회한다.
3. 현재 AI 요약을 `AiSummaryRepository.findByArchivedPost_IdInAndCurrentTrue`로 조회한다.
4. service에서 in-memory join으로 `PublicPostListItemResponse`를 만든다.

이 방식은 collection fetch join pagination 문제와 list entity 반환 부담을 피하기 위한 선택이다.

## 응답 계약

목록 응답은 `PageResponse<T>`를 사용한다.
DTO의 list 필드는 `null`을 빈 배열로 통일하고, 불변 list로 복사한다.
이 처리는 `CollectionSupport.nullToEmptyList`를 기준으로 맞춘다.

```json
{
  "content": [],
  "page": 0,
  "size": 24,
  "totalElements": 0,
  "totalPages": 0
}
```

공개 상세는 내부 processing state, review reason, token/hash, 원문 전문을 노출하지 않는다.
요약이 준비되지 않은 경우 `summary`는 `null`이고 `summaryState`와 안내 문구를 제공한다.

## Error 계약

공통 오류 응답:

```json
{
  "code": "INVALID_REQUEST",
  "message": "요청 값이 올바르지 않습니다.",
  "errors": [
    {
      "field": "size",
      "reason": "Integer 형식으로 입력해 주세요."
    }
  ],
  "traceId": "optional"
}
```

현재 공개 API 오류:

| Code | HTTP | 발생 조건 |
| --- | --- | --- |
| `INVALID_REQUEST` | 400 | page, size, sort, binding, type mismatch, malformed body 오류 |
| `PUBLIC_POST_NOT_FOUND` | 404 | slug가 없거나 공개 상태가 아닌 글 |
| `METHOD_NOT_ALLOWED` | 405 | 지원하지 않는 HTTP method |
| `UNSUPPORTED_MEDIA_TYPE` | 415 | 지원하지 않는 Content-Type |
| `INTERNAL_ERROR` | 500 | 예상하지 못한 서버 오류 |

공통 오류 응답은 `code`, `message`를 기본 contract로 사용한다. `errors`는 validation/binding 오류가 있을 때만 포함하고, `traceId`는 MDC에 `traceId` 또는 `requestId`가 있을 때만 포함한다. 내부 exception class, stack trace, SQL, token, secret, full email은 응답하지 않는다.

## 공통 helper 적용 기준

- 요청 문자열 정규화는 `StringNormalizer.trimToNull`과 `StringNormalizer.normalizeWhitespaceToNull`을 우선 사용한다.
- 응답 list null 방어는 `CollectionSupport.nullToEmptyList`를 사용한다.
- filter count처럼 key 중복이 데이터 오류인 map 변환은 `CollectionSupport.toValueMapStrict`를 사용한다.
- 중복 key를 허용해야 하는 map 변환은 service 메서드 안에서 명시적인 merge rule을 작성한다.

## 테스트

- `PublicPostControllerTests`
  - query parameter binding
  - 기본 page/size
  - 반복 필터 parameter
  - invalid size error
  - 상세 not found error
  - filter metadata response
- `PublicPostApiIntegrationTests`
  - H2/Flyway 기반 실제 DB seed
  - 목록, 상세, 비공개 글 404, 필터 count 검증
- 기존 `ContentRepositoryTests`
  - QueryDSL 조건과 projection 조회 검증

검증 명령:

```powershell
.\gradlew.bat :apps:api:test
npm run validate:repo
```

## 보류한 결정

- `relevance` 정렬은 DB MVP에서 최신순 fallback으로 처리한다.
- 요약 본문 검색, 태그 relevance, analyzer 전략은 Elasticsearch 단계에서 구현한다.
- 회사별/태그별 전용 endpoint는 공개 API 2차 slice에서 구현한다.
- seed data는 별도 작업으로 분리한다.
- Swagger docs interface, DTO `@Schema`, endpoint별 error example은 API 문서화 작업으로 분리한다.
