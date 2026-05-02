# API 문서화 기준

## 기준

T-Log API 문서는 GitHub Wiki와 Swagger/OpenAPI를 함께 사용한다.

- Wiki: 요구사항, API 의미, 정책, 구현 노트
- Swagger UI: 실제 요청/응답 계약, 파라미터, schema, error example
- OpenAPI JSON: 프론트 연동과 계약 검증 기준

하네스 공통 Spring Swagger 기준을 따른다.

- `springdoc-openapi` 사용
- Controller 구현체와 Swagger annotation 분리
- `*ApiDocs` interface 작성
- DTO `@Schema` 작성
- 현실적인 request/response example 작성
- endpoint별 error group 작성

## 패키지

```text
common/
  swagger/
    SwaggerConfig.java
    SwaggerTagOrder.java
    CustomErrorResponseDescription.java
    SwaggerErrorResponseDescription.java
publicapi/
  api/
    PublicPostController.java
  docs/
    PublicPostApiDocs.java
  dto/
    PublicPostSearchRequest.java
    PublicPostListItemResponse.java
```

## 작성 규칙

- 새 API를 추가하면 같은 PR에서 Swagger 문서를 작성한다.
- Controller는 docs interface를 구현한다.
- Swagger annotation은 가능하면 docs interface에 둔다.
- `@Operation.summary`만 작성하지 않는다.
- `@Operation.description`에는 화면, 호출 시점, 필터, 기본값, 빈 결과, 인증, 프론트 처리 기준을 적는다.
- query object는 `@ParameterObject`로 펼친다.
- request/response DTO field에는 `@Schema` 설명과 example을 작성한다.
- example은 실제 서비스와 유사한 값으로 작성한다.
- error response는 공통 `ErrorResponse` schema를 사용한다.
- endpoint별로 발생 가능한 error code와 발생 상황을 문서화한다.

## 공개 조회 API 적용

| API | Swagger tag | Docs interface | Error group |
| --- | --- | --- | --- |
| `GET /api/v1/public/posts` | Public Posts | `PublicPostApiDocs` | `PUBLIC_POST_LIST` |
| `GET /api/v1/public/posts/{slug}` | Public Posts | `PublicPostApiDocs` | `PUBLIC_POST_DETAIL` |
| `GET /api/v1/public/filters` | Public Posts | `PublicPostApiDocs` | `PUBLIC_FILTERS` |

목록 설명 필수 항목:

- `q`는 공백 기준 token AND 검색
- `company`, `job`, `tag`는 반복 query parameter
- 필터 그룹 내부는 OR, 그룹 간은 AND
- `page=0`, `size=24`, `max size=100`
- `sort=latest|relevance`
- 빈 목록은 정상 응답

상세 설명 필수 항목:

- 원문 전문은 제공하지 않는다.
- 원문 링크와 AI 요약을 제공한다.
- 요약이 준비되지 않거나 실패할 수 있다.
- slug가 없거나 공개 상태가 아니면 `PUBLIC_POST_NOT_FOUND`

## DTO Schema

| DTO | 설명 |
| --- | --- |
| `PageResponse<T>` | offset page 목록 응답 |
| `ListResponse<T>` | count 없는 단순 목록 응답 |
| `SliceResponse<T>` | cursor/feed 응답 |
| `ErrorResponse` | 모든 API 공통 error 응답 |
| `FieldErrorResponse` | validation/binding field error |

DTO field 예시는 placeholder를 쓰지 않는다.

| Field | Example |
| --- | --- |
| company slug | `naver` |
| post slug | `naver-spring-boot-ops-20260502` |
| title | `Spring Boot 3.5 운영 체크리스트` |
| URL | `https://engineering.naver.com/posts/spring-boot-ops` |
| datetime | `2026-05-02T10:15:30Z` |

## Error 문서화

| Code | HTTP | 발생 상황 | 프론트 처리 |
| --- | --- | --- | --- |
| `INVALID_REQUEST` | 400 | page, size, sort, filter validation 실패 | 입력 유지, validation 메시지 표시 |
| `PUBLIC_POST_NOT_FOUND` | 404 | slug 없음, hidden/blocked 글 접근 | Not Found 화면 또는 목록 복귀 CTA |
| `INTERNAL_ERROR` | 500 | 예상하지 못한 서버 오류 | 일시적 오류 안내, 재시도 CTA |

validation error example에는 field와 reason을 포함한다.

```json
{
  "code": "INVALID_REQUEST",
  "message": "요청 값이 올바르지 않습니다.",
  "errors": [
    {
      "field": "size",
      "reason": "size must be between 1 and 100"
    }
  ]
}
```

## 검증

- `/v3/api-docs` 생성
- `/swagger-ui.html` 노출
- public/admin group 분리
- tag와 operation description 누락 없음
- request/response DTO schema example 확인
- endpoint별 error example 확인
- Controller test와 실제 response shape 일치

## 상태

현재 공개 조회 API 구현에는 Swagger 코드가 아직 반영되지 않았다.
다음 API 문서화 작업에서 `springdoc-openapi` dependency, `SwaggerConfig`, `PublicPostApiDocs`, DTO `@Schema`, error group을 추가한다.
