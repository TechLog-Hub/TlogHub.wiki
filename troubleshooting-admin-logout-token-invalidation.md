# Troubleshooting: Admin logout token invalidation

## Meta

- Project: Techlog Hub
- First Recorded: 2026-05-03 23:14
- Last Updated: 2026-05-03 23:24
- Commit ID: ed1840e
- Environment: local
- Related Plan: [관리자 프론트 구현 설계](admin-frontend-implementation-spec)
- Related Docs: [2026-05-03 Log](log-2026-05-03)

## Problem

관리자 화면 로컬 검증 중 Spring API 직접 호출에서 로그아웃 후에도 같은 Bearer token으로 `/api/v1/admin/auth/me`가 성공했다.

영향 범위:

- 브라우저 UI는 cookie 삭제로 로그인 화면으로 이동한다.
- Spring API session token hash가 DB에 남으면 token을 가진 호출자는 세션 만료 전까지 API를 계속 사용할 수 있다.

## Root Cause Analysis

관리자 인증 인터셉터가 read-only 트랜잭션에서 session token으로 관리자 계정을 조회하고 request attribute에 엔티티를 저장했다.

로그아웃 controller는 이 request attribute 엔티티를 그대로 서비스에 넘겼다. 실제 HTTP 요청에서는 인증 조회 트랜잭션과 로그아웃 쓰기 트랜잭션이 분리된다. 이때 request attribute 엔티티는 로그아웃 쓰기 트랜잭션의 managed entity가 아니어서 `clearSession()` 변경이 DB에 반영되지 않았다.

기존 MockMvc 통합 테스트는 클래스 단위 `@Transactional` 환경이라 같은 문제가 가려졌다.

## Resolution Process

1. 로컬 H2 test profile API를 실행하고 seed admin 계정으로 로그인했다.
2. `/api/v1/admin/auth/logout` 호출 후 같은 Bearer token으로 `/api/v1/admin/auth/me`를 호출했다.
3. 실제 HTTP 호출에서 200 OK가 반환되는 것을 확인했다.
4. 로그아웃 서비스가 관리자 ID로 쓰기 트랜잭션 안에서 다시 조회한 엔티티의 session field를 지우도록 수정했다.
5. 클래스 단위 트랜잭션 없이 실제 요청 간 persistence 반영을 검증하는 통합 테스트를 추가했다.

## Alternatives / Trade-offs

- request attribute에 엔티티 대신 admin principal DTO를 저장하는 방식도 가능하다.
- 이번 수정은 변경 범위를 줄이기 위해 로그아웃 쓰기 경계에서 재조회하는 방식으로 제한했다.
- 인증 인터셉터 구조 자체는 유지한다.

## Result / Outcome

수정 후 같은 Bearer token으로 `/api/v1/admin/auth/me`를 다시 호출하면 401 `ADMIN_SESSION_INVALID`가 반환된다.

검증:

- `.\gradlew.bat :apps:api:integrationTest --tests "com.techloghub.api.admin.api.*"`
- 로컬 Spring API 직접 호출
- 관리자 브라우저 플로우 재확인

## Insights

- request attribute에는 JPA entity보다 principal DTO를 저장하는 편이 안전하다.
- 트랜잭션 경계가 중요한 인증/세션 테스트는 클래스 단위 `@Transactional`만으로 검증하지 않는다.
- 로그아웃, 잠금, 권한 변경은 실제 요청 간 DB 반영까지 검증한다.

## References / Appendix

- Hub PR #12: https://github.com/TechLog-Hub/TlogHub/pull/12
