# Troubleshooting: Gemini Review Timing After PR Merge

## Meta

- Project: Techlog Hub
- First Recorded: 2026-05-06 20:35
- Last Updated: 2026-05-06 20:35
- Commit ID: N/A
- Environment: GitHub PR
- Related Plan: TBlog 시안 기반 Next.js 공개 웹 구현 계획
- Related Docs:
  - [저장소 워크플로우](repository-workflow)
  - [2026-05-06 Log](log-2026-05-06)

## Problem

PR #15에서 Gemini Code Assist review/summary 확인 전에 PR이 merge/close됐다. 이후 Gemini가 summary 실패 댓글을 남겼고 review thread는 생성되지 않았다.

## Root Cause Analysis

- PR #15는 2026-05-06 19:23 KST에 merge/close됐다.
- Gemini Code Assist는 2026-05-06 19:25 KST에 summary 실패 댓글을 남겼다.
- PR이 이미 닫힌 뒤에는 Gemini review/summary가 정상적으로 이어지지 않을 수 있다.
- 수동 호출 댓글에 `/gemini review`와 `/gemini summary`를 함께 넣은 방식도 재현성과 추적성이 낮다.

## Resolution Process

1. PR timeline, issue comments, reviews, review comments, check runs를 GitHub API로 재조회했다.
2. CI check run은 모두 성공했고, PR은 merge된 상태임을 확인했다.
3. Gemini review thread가 없음을 확인했다.
4. 저장소 워크플로우에 Gemini 수동 호출과 merge 대기 규칙을 추가했다.

## Alternatives / Trade-offs

- merge된 PR에 Gemini를 다시 요청할 수는 있지만 실제 코드 리뷰 피드백 처리 흐름에는 적합하지 않다.
- 후속 PR부터 Gemini review를 먼저 단독 요청하고, summary는 필요할 때만 별도 요청한다.

## Result / Outcome

후속 PR에서는 CI 성공만으로 merge하지 않고 Gemini 1차 확인까지 작업 종료 조건으로 본다.

## Insights

- PR 자동 리뷰는 CI와 별도 타임라인으로 움직인다.
- 자동 리뷰 응답 전 merge는 review cancellation처럼 보이는 결과를 만들 수 있다.
- slash command는 하나의 댓글에 하나만 남긴다.

## References / Appendix

- PR #15: `https://github.com/TechLog-Hub/TlogHub/pull/15`
