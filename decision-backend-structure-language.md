# 백엔드 구조와 언어 결정

## 결정

- 백엔드는 `apps/api`에 둔다.
- 언어는 MVP 기준 `Java 21`로 간다.
- Spring Boot는 `3.5.9`를 기준으로 유지한다.
- 문서는 repo 안 `docs/`가 아니라 Wiki에 둔다.
- 검토 폴더의 백엔드 초안은 참고하되 그대로 복사하지 않는다.

## Repo 구조

```text
techlog-hub/
  apps/
    api/
    web/
  README.md
```

| 경로 | 역할 |
| --- | --- |
| `apps/api` | Spring Boot 백엔드 |
| `apps/web` | Next.js 프론트엔드 |
| `검토-필요/apps/api` | 백엔드 초안 검토 보관 |
| `검토-필요/apps/web` | 프론트엔드 초안 검토 보관 |

`검토-필요/`는 Git 추적 대상이 아니다.

## API 패키지 구조

```text
apps/api/src/main/java/com/techloghub/api/
  common/
    config/
    domain/
    dto/
    error/
    util/

  content/
    domain/
    repository/
    application/

  search/
    application/

  publicapi/
    api/
    application/
    dto/

  subscription/
    api/
    application/
    domain/
    dto/
    repository/

  admin/
    api/
    application/
    domain/
    dto/
    repository/

  worker/
    batch/
    collection/
    classification/
    summary/
    ai/
    notification/
```

## 패키지 책임

| 패키지 | 책임 |
| --- | --- |
| `common` | 설정, 공통 엔티티, 공통 응답, 오류, 유틸 |
| `content` | 기업, 소스, 글, 태그, 요약 도메인과 저장소 |
| `search` | 공개 글 검색 추상화와 DB 검색 구현 |
| `publicapi` | 공개 조회 API와 공개 화면 DTO |
| `subscription` | 이메일 구독, 확인, 관리 토큰, 알림 이벤트 |
| `admin` | 관리자 인증, 소스 관리, 글 관리, 작업 실행 |
| `worker` | RSS 수집, 정규화, 분류, AI 요약, 알림 후보 생성 |

## 기존 초안과 차이

| 항목 | 검토 폴더 초안 | 확정 구조 |
| --- | --- | --- |
| `curation` | 과거 샘플 API 잔재 패키지 존재 | 제거 |
| `search` | Elasticsearch 구현 포함 | MVP는 DB 검색만 포함 |
| pagination DTO | `publicapi.dto.PageResponse`를 admin에서도 사용 | `common.dto.PageResponse`로 이동 |
| repository | 각 도메인 패키지 안에 위치 | MVP에서는 유지 |
| infra 분리 | 별도 `infra` 없음 | MVP에서는 만들지 않음 |
| Batch Worker | API 앱 안에 통합 | MVP에서는 유지 |

## 구조 판단

검토 폴더 초안은 도메인 경계가 이미 나쁘지 않다. `publicapi`, `subscription`, `admin`, `content`, `worker`로 나눈 구조는 유지한다.

바꿔야 할 부분은 세 가지다.

- 샘플 잔재인 `curation` 제거
- Elasticsearch 구현 제거 또는 후속 폴더로 격리
- 공통 pagination DTO를 `common`으로 이동

`infra`를 지금 나누지 않는 이유는 일정이다. 2026-05-08 MVP 배포가 목표이므로 repository를 port/adapter로 분리하면 구조는 더 정교해지지만 구현 속도가 떨어진다. MVP에서는 Spring Data repository를 각 도메인 경계에 두고, 서비스 의존 방향만 관리한다.

## 의존 방향

```text
api controller -> application service -> domain/repository
worker -> content/subscription repository
admin -> content/subscription/worker application
publicapi -> search application + content read model
search -> content repository
```

금지한다.

- `domain`에서 controller DTO 참조
- `domain`에서 worker, admin, publicapi 참조
- `publicapi`에서 admin DTO 참조
- `subscription`에서 admin DTO 참조
- `common`에 특정 도메인 정책 넣기

## 언어 선택

MVP는 Java 21로 간다.

| 기준 | Java | Kotlin |
| --- | --- | --- |
| 기존 초안 재사용 | 높음 | 낮음 |
| 5월 8일 일정 적합성 | 높음 | 중간 |
| Spring Boot 설정 단순성 | 높음 | 중간 |
| 팀/AI 에이전트 산출 안정성 | 높음 | 중간 |
| null-safety | 낮음 | 높음 |
| DTO 간결성 | 중간 | 높음 |
| JPA proxy 이슈 | 낮음 | Kotlin plugin 설정 필요 |
| 장기 유지보수 | 안정적 | 팀 숙련도에 따라 좋음 |

Spring Boot 3.5.9 공식 문서는 Kotlin을 지원한다. Kotlin 프로젝트는 `kotlin-stdlib`, `kotlin-reflect`, Spring proxy를 위한 `kotlin-spring` compiler plugin, JSON 처리를 위한 Jackson Kotlin module이 필요하다.

이번 일정에서는 이 설정과 관용구 전환이 리스크다. 이미 검토 폴더의 백엔드 초안도 Java로 작성되어 있다. 따라서 Java로 MVP를 끝내고, Kotlin 전환은 MVP 이후 별도 결정으로 둔다.

## Java 선택 기준

- 2026-05-08 MVP 배포가 최우선이다.
- 검토 폴더의 구현 초안이 Java다.
- Spring Boot/JPA/Flyway/Batch 조합에서 설정이 단순하다.
- 세션을 나눠 병렬 작업할 때 언어 혼합 리스크를 줄인다.
- 프론트엔드가 2026-05-04에 늦게 시작하므로 백엔드 API 계약 안정성이 더 중요하다.

## Kotlin 재검토 조건

아래 조건이 충족되면 MVP 이후 Kotlin 전환을 다시 검토한다.

- 백엔드 팀이 Kotlin/Spring/JPA 운영 경험을 가진다.
- API DTO와 테스트 코드의 생산성 개선이 필요하다.
- JPA entity와 proxy 설정 기준을 문서화한다.
- Java/Kotlin 혼합 빌드 전략을 정한다.
- MVP 기능 안정화와 배포가 완료된다.

## 최종 기준

- 5월 8일 MVP 배포 전까지 `apps/api`에는 Java만 사용한다.
- Kotlin 파일을 섞지 않는다.
- Elasticsearch 구현은 MVP 코드에 넣지 않는다.
- 검색 추상화와 DB 검색 구현은 유지한다.
- Batch Worker는 `apps/api` 안에 통합한다.
- Wiki 구조와 실제 패키지 구조가 다르면 Wiki를 먼저 갱신한 뒤 구현한다.
