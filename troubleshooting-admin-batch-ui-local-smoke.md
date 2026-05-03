# Troubleshooting: Admin Batch UI local smoke pitfalls

## Meta

- Project: Techlog Hub
- First Recorded: 2026-05-04 02:32
- Last Updated: 2026-05-04 02:32
- Commit ID: N/A
- Environment: local
- Related Plan: [관리자 프론트 구현 설계](admin-frontend-implementation-spec)
- Related Docs: [2026-05-04 Log](log-2026-05-04)

## Problem

관리자 Batch Job UI 로컬 스모크 중 다음 문제가 발생했다.

- `http://127.0.0.1:3000/admin/jobs`가 404를 반환했다.
- `next start` 기반 `http://127.0.0.1:3017`에서는 login cookie가 저장되어도 `/admin/api/jobs/collect/run`이 401을 반환했다.
- 기존 `8080` Spring API는 로그인은 됐지만 `/api/v1/admin/jobs/**`가 500을 반환했다.
- 임시 mock API를 `node -e`로 띄우려 했을 때 `Start-Process -ArgumentList`가 스크립트를 공백 단위로 잘라 Node syntax error가 발생했다.

## Root Cause Analysis

포트 `3000`과 `3007`에는 이전 프로세스가 떠 있었고, 현재 브랜치의 build가 아니었다.

`next start`는 production 모드로 실행된다. 이때 관리자 cookie 옵션은 `secure=true`가 되어 HTTP 환경의 `Invoke-WebRequest` 세션에서는 cookie가 다시 전송되지 않았다. 따라서 login route는 성공해도 `/admin` path의 인증 Route Handler는 세션을 읽지 못했다.

기존 `8080` Spring API 프로세스는 PR #13 머지 전 코드로 떠 있어 `AdminJobController`가 없었다. 그래서 `/api/v1/admin/jobs/failures`, `/api/v1/admin/jobs/collect/run` 요청이 static resource fallback으로 떨어졌다.

PowerShell `Start-Process -ArgumentList`에 긴 `node -e` 스크립트를 배열로 넘기면 공백/따옴표가 의도대로 보존되지 않는다.

## Resolution Process

1. 현재 브랜치 build 검증은 `npm run web:build`로 먼저 확인했다.
2. 인증 없는 `/admin/jobs` 접근은 현재 build 서버에서 `/admin/login` redirect로 확인했다.
3. 실제 admin cookie 흐름은 `next start`가 아니라 `next dev`에서 확인하기로 정리했다.
4. 기존 `8080` API가 stale process임을 확인하고, UI proxy 검증은 임시 mock Spring API로 분리했다.
5. mock API는 repository 밖 TEMP 경로의 임시 `.js` 파일로 실행했다.
6. `API_BASE_URL=http://127.0.0.1:8082`를 지정한 Next dev server로 로그인, `/admin/jobs`, `/admin/sources`, `/admin/api/jobs/collect/run`을 검증했다.
7. 스모크 후 임시 mock 파일과 테스트 프로세스를 삭제했다.

## Alternatives / Trade-offs

- 실제 Spring API를 현재 브랜치로 새 포트에 띄울 수 있지만, H2 test runtime과 seed data 구성이 필요해 프론트 proxy 검증보다 비용이 컸다.
- `next start`에서 HTTPS를 구성하면 Secure cookie까지 검증할 수 있지만, 이번 작업의 목적은 UI와 Route Handler 계약 검증이므로 dev server가 더 적합했다.
- `node -e`를 계속 사용할 수 있지만 PowerShell quoting 비용이 커서 TEMP 파일 방식이 더 안정적이었다.

## Result / Outcome

임시 mock API 기준으로 다음을 확인했다.

- login route: 200
- `/admin/jobs`: 200
- `/admin/jobs` 화면에 `RSS Batch 운영` 표시
- 실패 목록에 `FeedFetchException` 표시
- `/admin/sources` 화면에 수집 action 표시
- `/admin/api/jobs/collect/run`: 200
- 실행 응답: `rssFeedCollectionJob`, execution `77`, status `started`

## Insights

- 관리자 cookie path와 secure 옵션을 검증할 때는 `next dev`와 `next start`의 차이를 구분한다.
- 포트가 열려 있다는 사실만으로 현재 브랜치 서버라고 판단하지 않는다.
- API endpoint 500이 나오면 먼저 stale process와 controller 존재 여부를 확인한다.
- PowerShell에서 긴 Node inline script를 background process로 띄울 때는 TEMP 파일이 더 안전하다.
- 로컬 smoke에 사용한 임시 파일과 프로세스는 작업 후 즉시 삭제한다.

## References / Appendix

- Admin Frontend Spec: [admin-frontend-implementation-spec](admin-frontend-implementation-spec)
- Log: [2026-05-04 Log](log-2026-05-04)
