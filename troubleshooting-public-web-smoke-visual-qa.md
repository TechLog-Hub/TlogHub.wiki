# Troubleshooting: Public Web Smoke And Visual QA

## Meta

- Project: Techlog Hub
- First Recorded: 2026-05-06 19:42
- Last Updated: 2026-05-06 20:08
- Commit ID: 3ac9fe3
- Environment: local
- Related Plan: TBlog 시안 기반 Next.js 공개 웹 구현 계획
- Related Docs:
  - [웹 화면 테크스팩](tech-web-pages)
  - [2026-05-06 Log](log-2026-05-06)

## Problem

TBlog 시안 기반 공개 웹 구현 검증 중 세 가지 문제가 확인됐다.

- React Compiler 린트가 JSX를 `try/catch` 내부에서 반환하는 구조를 차단했다.
- Browser Use 검증 도구가 로컬 Node 런타임 버전 미충족으로 실행되지 않았다.
- 메인 화면 검색 입력에 브라우저 기본 입력 테두리가 보이고, 태그 집계가 비어 있을 때 오른쪽 사이드 패널이 빈 카드처럼 보였다.

## Root Cause Analysis

- React Compiler 규칙은 예외 경계와 렌더링 경계를 분리하도록 요구한다. 데이터 조회 예외 처리와 JSX 반환이 같은 블록에 있어 린트가 실패했다.
- Browser Use의 `node_repl`은 Node `>=22.22.0`을 요구했지만 로컬 번들 런타임은 `22.20.0`이었다.
- 검색 input에 `type`이 없어서 기존 CSS 선택자가 적용되지 않았다.
- 실제 수집 데이터에는 기업 집계는 있었지만 태그 집계가 비어 있을 수 있다. 이 상태를 별도로 처리하지 않아 빈 패널처럼 보였다.

## Resolution Process

1. 데이터 로딩 함수와 JSX 렌더링을 분리해 React Compiler 린트를 통과시켰다.
2. Browser Use 대신 Playwright MCP로 브라우저 검증을 대체했다.
3. 검색 input에 명시적인 `type="text"`를 추가하고, 입력 기본 스타일 제거 CSS를 적용했다.
4. 태그와 기업 집계가 비어 있을 때 사이드바 빈 상태 문구를 표시하도록 변경했다.
5. HTTP smoke, Playwright 화면 검증, 타입체크, 린트, 빌드를 다시 수행했다.

## Alternatives / Trade-offs

- Browser Use 런타임을 즉시 업그레이드할 수도 있지만 이번 PR 범위는 공개 웹 구현이다. 프로젝트 검증은 Playwright MCP로 대체하고 런타임 문제는 별도 환경 보정 후보로 남긴다.
- 태그 패널을 숨길 수도 있었지만, 데이터가 아직 집계되지 않았다는 상태를 명확히 보여주는 편이 화면 안정성이 높다.

## Result / Outcome

공개 메인과 상세 화면은 로컬 API와 연동된 상태로 정상 렌더링된다.

- API health: `UP`
- `/`: 200
- `/?q=AI&sort=relevance`: 200
- `/posts/line-ai-id-jag`: 200
- `/companies`: 200
- `/tags`: 200
- `/subscribe?company=line`: 200

## Insights

- Server Component에서 데이터 조회 예외 처리와 JSX 반환은 분리한다.
- 시안 변환 후에는 실제 DB 데이터가 비어 있는 상태도 반드시 확인한다.
- 브라우저 자동화 도구가 실패하면 원인과 대체 검증 수단을 로그와 트러블슈팅 문서에 남긴다.

## References / Appendix

- Commit: `3ac9fe3` `✨ feat(web): 공개 메인 화면 품질 보정`
- Local screenshot: `tlog-public-home-after-ui-fix.png`
