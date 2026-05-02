# T-Log 압축 MVP 스프린트 일정

## 기준

- 작성일: 2026-05-02
- 일정: 2026-05-02 ~ 2026-05-08
- 목표: 2026-05-08 안에 MVP 배포까지 완료
- 범위 원칙: 5월 8일 목표는 MVP이며 Elasticsearch 고도화는 후속 일정으로 분리한다.
- 진행 방식: 백엔드와 프론트엔드 병렬 진행
- 프론트엔드 시작: 2026-05-04
- 전제: AI 에이전트를 활용해 구현, 테스트, 문서, 검토 작업을 병렬화한다.
- 구현 기준: Wiki 요구사항과 테크스팩을 기준으로 구현한다.
- 검토 기준: 검토 폴더의 앱 초안은 참고 자료이며 그대로 반영하지 않는다.

## 범위

| 구분 | 이번 배포 포함 | 이번 배포 제외 |
| --- | --- | --- |
| 공개 화면 | 메인 피드, 검색, 필터, 글 상세, 기업, 태그 | 개인화 추천 |
| 콘텐츠 | RSS/Atom 수집, 아카이브 저장, 중복 제거 | HTML scraping |
| AI | 글 요약 생성, 실패 상태 처리, 재생성 요청 기반 | 요약 품질 대시보드 |
| 구독 | 기업 단위 이메일 구독, 확인, 관리, 해지 | 모바일 푸시 |
| 관리자 | 소스 승인, 글 게시 상태, 태그 보정, 요약 재생성 요청 | 복잡한 권한 체계 |
| 검색 | DB 기반 기본 검색과 필터 | Elasticsearch 운영 적용 |
| 배포 | API, Web, DB, 환경 변수, smoke test | 대규모 부하 테스트 |

## 일정 요약

| 날짜 | 핵심 목표 | Backend | Frontend | QA/Ops |
| --- | --- | --- | --- | --- |
| 2026-05-02 | 착수와 백엔드 기반 | repo 정리, DB/API 계약, entity/migration 시작 | 요구사항 확인 | 이슈 분해, 배포 환경 결정 |
| 2026-05-03 | 공개 API 1차 | 공개 목록/상세/필터 API, seed, 테스트 | 디자인 스펙 확정 | API 계약 검토 |
| 2026-05-04 | 프론트 착수 | 구독/관리자 API, batch skeleton | Next 앱 구조, 공통 레이아웃, 메인 shell | CI, env 초안 |
| 2026-05-05 | 탐색 기능 연결 | 검색/필터 보정, 관리자 글/소스 API | 메인, 상세, 기업, 태그 화면 | 통합 smoke |
| 2026-05-06 | 수집과 요약 | RSS 수집, 중복 제거, AI 요약, 알림 이벤트 | 구독 화면, 관리자 MVP | fixture, 실패 케이스 |
| 2026-05-07 | 통합 안정화 | 보안, 검증, batch idempotency | 반응형, 상태 처리, 접근성 | staging 배포, E2E |
| 2026-05-08 | MVP 배포 | production 설정, migration, API 배포 | web 배포, metadata 점검 | smoke, rollback, 릴리즈 로그 |

## 작업 레인

| 레인 | 책임 |
| --- | --- |
| Backend API | DB, migration, 공개 API, 구독 API, 관리자 API |
| Batch Worker | RSS 수집, 정규화, 중복 제거, AI 요약, 알림 이벤트 |
| Frontend Public | 메인, 상세, 기업, 태그, 검색/필터 UI |
| Frontend Ops | 구독 화면, 관리자 화면, 오류/빈/로딩 상태 |
| QA/Ops | 테스트 시나리오, 배포 환경, smoke test, 릴리즈 체크 |
| Docs/Issue | Wiki 기준 정합성, GitHub issue, 작업 로그 |

## 2026-05-02

| 항목 | 내용 |
| --- | --- |
| 목표 | 구현 가능한 범위를 고정하고 백엔드 기반 작업을 시작한다. |
| Backend | repo 구조 확정, Spring Boot 앱 반영 여부 결정, PostgreSQL/Flyway/JPA 기반 구성 |
| Backend | company, source_blog, archived_post, job_category, topic_tag, ai_summary, subscriber 기본 migration 작성 |
| Backend | 공개 API response contract 초안 작성 |
| Frontend | 화면 스펙 재확인, 디자인 시스템 적용 기준 확인 |
| QA/Ops | GitHub issue epic 생성, 배포 타깃 결정, 환경 변수 목록 초안 작성 |
| 완료 기준 | 백엔드가 DB migration과 seed 데이터를 실행할 수 있다. |

## 2026-05-03

| 항목 | 내용 |
| --- | --- |
| 목표 | 프론트 착수 전에 공개 조회 API의 1차 계약을 고정한다. |
| Backend | 최신 글 목록, 글 상세, 필터 목록, 기업 목록, 태그 목록 API 구현 |
| Backend | 검색어 token AND, 필터 그룹 내 OR, 그룹 간 AND 규칙 1차 구현 |
| Backend | controller/service/repository 테스트 작성 |
| Frontend | 구현 시작 전 화면 우선순위와 컴포넌트 단위 확정 |
| QA/Ops | API 계약 문서와 실제 응답 샘플 비교 |
| 완료 기준 | 공개 탐색 화면이 사용할 API가 mock 없이 응답한다. |

## 2026-05-04

| 항목 | 내용 |
| --- | --- |
| 목표 | 프론트엔드 구현을 시작하고 백엔드는 구독/관리자 기반으로 확장한다. |
| Backend | 구독 요청, 확인, 관리, 해지 API 구현 |
| Backend | 관리자 로그인, 소스 목록, 글 목록 API 구현 |
| Backend | Batch Worker package skeleton과 job 실행 구조 작성 |
| Frontend | Next.js 앱 구조 확정, 공통 layout, header, footer, page container 구현 |
| Frontend | 메인 검색 영역과 feed shell 구현 |
| QA/Ops | CI 명령, lint/test/build 명령 확인 |
| 완료 기준 | 프론트 앱이 공개 API를 호출해 메인 화면 shell을 렌더링한다. |

## 2026-05-05

| 항목 | 내용 |
| --- | --- |
| 목표 | 공개 탐색 기능을 사용자 플로우로 연결한다. |
| Backend | 검색/필터 API 보정, 기업 상세/태그 상세 API 구현 |
| Backend | 관리자 소스 승인, 글 게시/숨김, 태그 수정 API 구현 |
| Frontend | 메인 최신 글 피드, 검색, 필터, 사이드바 구현 |
| Frontend | 글 상세, AI 요약 영역, 원문 이동, 관련 글 UI 구현 |
| Frontend | 기업 목록/상세, 태그 목록/상세 구현 |
| QA/Ops | 공개 탐색 smoke test |
| 완료 기준 | 사용자가 메인에서 검색/필터 후 상세로 이동하고 원문 링크를 열 수 있다. |

## 2026-05-06

| 항목 | 내용 |
| --- | --- |
| 목표 | 수집, AI 요약, 구독, 관리자 MVP를 연결한다. |
| Backend | RSS/Atom source collector 구현 |
| Backend | canonical fingerprint 기반 중복 제거 구현 |
| Backend | AI 요약 생성, 실패 상태, 재생성 요청 처리 |
| Backend | published 글 기준 notification_event 생성 |
| Frontend | 구독 시작, 확인, 관리 화면 구현 |
| Frontend | 관리자 로그인, 소스 관리, 글 관리 MVP 구현 |
| QA/Ops | 수집 fixture, 요약 실패, 중복 수집 테스트 |
| 완료 기준 | 승인된 RSS 소스에서 신규 글이 들어오고 요약 또는 실패 상태로 상세 화면에 연결된다. |

## 2026-05-07

| 항목 | 내용 |
| --- | --- |
| 목표 | 통합 안정화와 staging 배포를 완료한다. |
| Backend | 입력 검증, 인증 보호, audit log, token 보호 점검 |
| Backend | batch 재실행 idempotency, 실패 재시도, 장애 로그 점검 |
| Frontend | 모바일 반응형, 로딩/빈/오류 상태, 접근성, metadata 점검 |
| Frontend | API 오류 메시지와 사용자 표시 문구 보정 |
| QA/Ops | staging 배포, 공개 탐색/구독/관리자/batch E2E |
| 완료 기준 | staging에서 MVP 핵심 시나리오가 통과한다. |

## 2026-05-08

| 항목 | 내용 |
| --- | --- |
| 목표 | production 배포와 릴리즈 검증을 완료한다. |
| Backend | production DB migration, API 배포, batch 실행 확인 |
| Frontend | web production build, 배포, SEO metadata 확인 |
| QA/Ops | production smoke test, rollback 절차 확인, release note 작성 |
| QA/Ops | 배포 후 장애 확인, 로그 확인, 주요 URL 확인 |
| 완료 기준 | 배포 URL에서 공개 탐색, 상세, 구독, 관리자 최소 흐름이 확인된다. |

## MVP 배포 완료 기준

- 메인 화면이 최신 글 목록을 표시한다.
- 검색어와 필터 조합이 동작한다.
- 글 상세에서 AI 요약 또는 사용자용 준비 문구가 표시된다.
- 원문 링크가 새 창으로 열린다.
- 기업 구독 요청과 확인 흐름이 동작한다.
- 관리자가 소스를 승인하고 글 상태를 변경할 수 있다.
- 승인된 RSS 소스의 신규 글 수집이 동작한다.
- AI 요약 실패가 글 상세 실패로 이어지지 않는다.
- production smoke test 결과가 남아 있다.
- rollback 기준과 환경 변수 목록이 문서화되어 있다.

## 병렬화 규칙

| 병렬 작업 | 의존 조건 |
| --- | --- |
| Backend API와 Batch Worker | archived_post와 source_blog 모델 확정 |
| Frontend shell과 Backend API | response contract 초안 |
| 구독 화면과 관리자 화면 | 인증/토큰 API 초안 |
| AI 요약과 알림 이벤트 | published 상태 전이 확정 |
| QA와 구현 | fixture와 seed 데이터 |

## 컷라인

2026-05-08 배포를 지키기 위해 아래 항목은 일정 위험 발생 시 제외한다.

- 관련 글 추천
- 관리자 대시보드 통계 카드
- 태그 자동 추천 고도화
- 이메일 본문 디자인 고도화
- AI 요약 품질 운영 화면
- Elasticsearch
- HTML scraping

## 리스크

| 리스크 | 영향 | 대응 |
| --- | --- | --- |
| 7일 안에 MVP 배포 | 품질 저하 | P0 기능만 유지하고 컷라인 즉시 적용 |
| 프론트 착수 지연 | 통합 시간 감소 | 2026-05-04 오전 API contract 고정 |
| RSS 소스별 포맷 차이 | 수집 실패 | 3~5개 대표 소스 fixture 우선 |
| AI 요약 API 비용/실패 | 요약 누락 | 실패 상태 허용, 재생성 요청만 남김 |
| 배포 환경 미정 | 5월 8일 배포 실패 | 5월 2일 배포 타깃과 환경 변수 확정 |
| 관리자 범위 확대 | 일정 초과 | 소스 승인, 글 상태, 태그 보정만 포함 |

## 후속

5월 8일 MVP 배포 후 다음 순서로 고도화한다.

- Elasticsearch 검색 적용
- 검색 품질 지표와 golden set 운영
- 요약 품질 검수 화면
- 소스 품질 대시보드
- 제외 필터와 저장된 검색
- 구독 조건 세분화
