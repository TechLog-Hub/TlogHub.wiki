# 관리자 API 구현 노트

## 목적

`feat/admin-management-api` 작업에서 관리자 인증 기반과 1차 관리자 읽기 API를 구현한다.
MVP 첫 관리자 PR 범위는 로그인, 로그아웃, 현재 관리자 조회, 소스 목록, 글 목록/상세 조회까지다.
소스 승인, 글 게시 상태 변경, 분류 수정, 요약 재생성 요청은 후속 PR에서 구현한다.

## 구현 API

| Method | Path | 책임 |
| --- | --- | --- |
| `POST` | `/api/v1/admin/auth/login` | 관리자 이메일/비밀번호 검증 후 bearer token 발급 |
| `POST` | `/api/v1/admin/auth/logout` | 현재 bearer token 폐기 |
| `GET` | `/api/v1/admin/auth/me` | 현재 관리자 정보 조회 |
| `GET` | `/api/v1/admin/sources` | 관리자 소스 목록 조회 |
| `GET` | `/api/v1/admin/posts` | 관리자 글 목록 조회 |
| `GET` | `/api/v1/admin/posts/{postId}` | 관리자 글 상세 조회 |

## 인증 정책

- 관리자 API는 `Authorization: Bearer <accessToken>` header를 사용한다.
- 로그인 응답의 token 원문은 DB에 저장하지 않는다.
- DB에는 SHA-256 token hash, 발급 시각, 만료 시각만 저장한다.
- MVP에서는 관리자 1명당 단일 active session만 유지한다.
- 다시 로그인하면 기존 session token은 새 token으로 교체된다.
- 로그아웃하면 session token hash와 만료 시각을 제거한다.
- session TTL 기본값은 `techlog.admin.session-ttl=PT12H`다.
- 비밀번호 검증은 Spring Security Crypto `BCryptPasswordEncoder`를 사용한다.
- 관리자 로그인 실패가 누적되면 계정을 일시 잠금한다.
- 로그인 실패 제한 기본값은 `techlog.admin.max-failed-login-attempts=5`다.
- 로그인 잠금 기본 시간은 `techlog.admin.login-lock-duration=PT15M`이다.
- 로그인 성공, 로그인 실패, 로그인 잠금, 로그아웃은 `admin_audit_log`에 기록한다.
- 전체 Spring Security filter chain은 아직 도입하지 않고, `HandlerInterceptor`에서 관리자 bearer token을 공통 검증한다.
- 시간 의존 로직은 `Clock` bean을 주입받아 처리한다.

## 패키지 구조

```text
admin/
  api/
    AdminAuthController.java
    AdminSourceController.java
    AdminPostController.java
  application/
    AdminAuthenticationService.java
    AdminSessionTokenGenerator.java
    AdminSourceQueryService.java
    AdminPostQueryService.java
  config/
    AdminAuthenticationInterceptor.java
    AdminPasswordConfiguration.java
    AdminWebMvcConfiguration.java
  dto/
    AdminLoginRequest.java
    AdminLoginResponse.java
    AdminMeResponse.java
    AdminSourceSearchRequest.java
    AdminSourceListItemResponse.java
    AdminPostSearchRequest.java
    AdminPostListItemResponse.java
    AdminPostDetailResponse.java
  error/
    AdminErrorCode.java
```

## Persistence 변경

`admin_user`에 관리자 세션 컬럼을 추가했다.

```text
session_token_hash
session_issued_at
session_expires_at
failed_login_count
login_locked_until
```

마이그레이션은 `V2__add_admin_session_columns.sql`, `V3__add_admin_login_protection_columns.sql`이다.

## 관리자 소스 조회

`GET /api/v1/admin/sources`

Query:

- `q`: 기업명, 소스명, homepage URL, feed URL 검색
- `status`: `proposed | approved | paused | rejected`
- `page`: 기본 `0`
- `size`: 기본 `50`, 최대 `200`

조회는 `SourceBlogQueryRepository`의 QueryDSL projection을 사용한다.
응답에는 기업, 소스 URL, feed URL, source type, status, review reason, last collected time을 포함한다.

## 관리자 글 조회

`GET /api/v1/admin/posts`

Query:

- `q`: 제목 또는 원문 URL 검색
- `company`: 기업 slug
- `processingState`: `collected | classified | review_required`
- `visibilityState`: `draft | published | hidden | blocked`
- `summaryState`: `pending | ready | failed | hidden`
- `page`: 기본 `0`
- `size`: 기본 `50`, 최대 `200`

조회는 `AdminArchivedPostQueryRepository`의 QueryDSL projection을 사용한다.
현재 AI 요약은 `ai_summary.is_current=true` 기준으로 left join한다.
요약이 없으면 응답의 `summaryState`는 `none`으로 내려간다.

## 테스트

- `AdminApiIntegrationTests`
  - BCrypt hash 기반 관리자 로그인
  - bearer token으로 `me` 조회
  - 소스 목록 상태/q 필터
  - 글 목록 company/visibility/processing/summary 필터
  - 글 상세 조회
  - 로그아웃 후 token 무효화
  - 잘못된 비밀번호와 인증 누락 거절
  - 로그인 실패 5회 이후 일시 잠금
  - 로그인 성공/실패/잠금/로그아웃 감사 로그 기록

## 후속 작업

- 관리자 seed/bootstrap 절차를 production profile guard와 함께 확정한다.
- 소스 등록, 승인, 거절, 일시정지 API를 추가한다.
- 글 게시/숨김/차단, 분류 수정 API를 추가한다.
- 실제 Spring Security filter chain 도입 여부는 관리자 mutation API 이후 다시 판단한다.
- 관리자 API 트래픽이 늘거나 다중 인스턴스 운영으로 전환하면 Redis 기반 session cache 또는 중앙 session store를 검토한다.
