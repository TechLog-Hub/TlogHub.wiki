# Monorepo Web And Api Structure

## Summary

Techlog Hub는 단일 저장소 안에 `apps/web`과 `apps/api`를 둔 모노레포 구조로 시작한다.
프론트는 Next.js App Router 기반이고, 백엔드는 Spring Boot API 애플리케이션이다.

## Repository Layout

- `apps/web`
  Next.js + TypeScript 프론트엔드다. 현재는 정적 데모 데이터를 사용해 큐레이션 목록을 렌더링한다.
- `apps/api`
  Spring Boot 백엔드다. 현재는 Flyway/JPA 기반 공개 조회, 구독, 관리자, RSS/AI Batch Worker, 검색 추상화가 포함되어 있다.
- `docs/`
  프로젝트 전용 설계, 스택 선택, 로컬 실행, 계획, 트러블슈팅 문서를 둔다.

## Runtime Shape

- `apps/web/src/app/page.tsx`
  홈 라우트의 엔트리다.
- `apps/web/src/components/curation-explorer.tsx`
  검색과 토픽 필터가 있는 인터랙티브 UI 경계다.
- `apps/api/src/main/java/com/techloghub/api/publicapi/api/PublicPostController.java`
  공개 글 목록과 상세 API를 노출한다.
- `apps/api/src/main/java/com/techloghub/api/worker/batch/BatchJobConfiguration.java`
  RSS 수집, 분류, 요약, 알림 후보 생성 batch job을 정의한다.

## Integration Direction

1. 현재 웹 프로토타입은 정적 데이터를 사용한다.
2. 다음 단계에서 웹이 `/api/v1/public/*` Spring API를 조회하도록 교체한다.
3. 이후 Batch Worker hardening, 구독 알림 발송, Elasticsearch provider 전환을 순차적으로 확장한다.

