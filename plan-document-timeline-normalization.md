# Document Timeline Normalization

## 1. Purpose

기존 문서 파일명의 날짜와 시간이 여러 날짜에 분산되어 있어, 현재 작업 흐름을 `2026-05-01` 하루 타임라인으로 정렬한다.

`index.md`와 `tech-search`는 문서 트리 진입점이므로 파일명을 변경하지 않는다. 그 외 날짜형 문서와 상세 디자인 문서는 `YYYY-MM-DD_HHMM_<slug>.md` 형식으로 맞춘다.

## 2. Timeline Rule

- 날짜는 모두 `2026-05-01`로 맞춘다.
- 시간은 오전부터 현재 시각 이전까지 자연스럽게 지터를 둔다.
- 문서 간 선후관계는 유지한다.
- 균등한 10분 간격 대신 실제 작업처럼 불규칙한 분 단위를 사용한다.

## 3. Applied Timeline

| Time | Document Group | Meaning |
| --- | --- | --- |
| 09:07 | initial bootstrap | 프로젝트 구조 부트스트랩 |
| 09:18 | convention | 문서 경로와 모노레포 규칙 |
| 09:29 | architecture | Web/API 모노레포 구조 |
| 09:41 | stack selection | Next.js와 Spring 선택 |
| 09:54 | local setup | 로컬 실행 문서 |
| 10:08 | sample API history | 제거된 샘플 API 이력 |
| 10:21 | references | 벤치마크 레퍼런스 |
| 10:36-12:06 | requirements | 제품/기능/운영/거버넌스/MVP 요구사항 |
| 12:23-12:54 | domain tech spec | 소스, 구독, taxonomy 도메인 정책 |
| 13:12-13:28 | API and ERD | API 표면과 핵심 ERD |
| 13:49 | design summary | 요구사항 통합 요약 |
| 14:07-15:33 | design spec | 화면 디자인 상세 스펙 |
| 15:51-16:31 | frontend requirements | 프론트 요구사항 상세화 |
| 16:42-16:47 | backend hardening plan | 백엔드 설계 1차/2차 검토 |
| 18:44 | document timeline normalization | 문서 시간 정렬 기록 |

## 4. Verification

- 날짜형 문서 파일명은 모두 `2026-05-01_*.md` 형식이다.
- `docs/spec/design/`의 상세 디자인 문서도 날짜형 파일명으로 변경했다.
- `docs/`와 `review/`의 Markdown 내부 파일명 참조를 새 파일명으로 갱신했다.
- 검토 스냅샷 내부 문서 파일명도 동일한 타임라인 기준으로 맞췄다.

