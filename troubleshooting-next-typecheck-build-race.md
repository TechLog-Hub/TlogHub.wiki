# Troubleshooting: Next.js typecheck/build race

## Meta

- Project: Techlog Hub
- First Recorded: 2026-05-03 17:58
- Last Updated: 2026-05-03 17:58
- Commit ID: N/A
- Environment: local
- Related Plan: [관리자 프론트 구현 설계](admin-frontend-implementation-spec)
- Related Docs: [CI Workflow](ci-workflow)

## Problem

관리자 프론트 검증 중 `npm run web:typecheck`와 `npm run web:build`를 로컬에서 병렬 실행했을 때 `tsc --noEmit`이 `.next/types/cache-life.d.ts`, `.next/types/validator.ts`를 찾지 못해 실패했다.
route file 삭제 후 stale `.next/types/validator.ts`가 삭제된 route를 계속 참조해 typecheck가 실패하는 경우도 같은 범주에 포함한다.

## Root Cause Analysis

`next build`는 `.next` 산출물을 재생성한다.
동시에 `tsc --noEmit`이 `tsconfig.json`의 `.next/types/**/*.ts` include를 읽으면, 타입 체크 중 참조된 `.next/types` 파일이 빌드 프로세스에 의해 삭제되거나 재생성될 수 있다.
또한 route 삭제 직후 `.next/types`가 오래된 route manifest를 들고 있으면 현재 source tree와 다른 타입 검증이 수행될 수 있다.

즉 코드 타입 오류가 아니라 로컬 검증 명령 병렬 실행으로 생긴 race condition이다.

## Resolution Process

1. `npm run web:build` 완료 후 `npm run web:typecheck`를 다시 단독 실행했다.
2. 재실행 결과 `npm run web:typecheck`가 성공했다.
3. CI의 `web-build` job은 `web:typecheck` 후 `web:build`를 순차 실행하도록 유지했다.
4. route 삭제 후 stale `.next/types`가 남아 있으면 `apps/web/.next`를 제거하고 순차 검증한다.

## Alternatives / Trade-offs

- `.next/types` include를 제거하면 race를 피할 수 있지만 Next.js가 생성하는 route type 검증을 약화시킬 수 있다.
- 로컬에서 빠르게 확인하고 싶더라도 `web:typecheck`와 `web:build`는 병렬 실행하지 않는다.

## Result / Outcome

CI 설계는 그대로 유지하고, 로컬 검증 명령 실행 순서만 명확히 했다.

## Insights

- Next.js App Router 프로젝트에서 `.next/types`를 참조하는 타입 체크와 `next build`는 같은 workspace에서 병렬 실행하지 않는다.
- route 파일을 삭제했다면 stale `.next/types`를 의심하고 `.next` 제거 후 재검증한다.
- CI는 빠른 피드백을 위해 job은 병렬화하되, 같은 산출물을 공유하는 명령은 job 내부에서 순차 실행한다.

## References / Appendix

- `npm run web:typecheck`
- `npm run web:build`
