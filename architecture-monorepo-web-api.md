# Monorepo Web And Api Structure

## Summary

Techlog Hub는 단일 저장소 안에 `apps/web`과 `apps/api`를 둔 모노레포 구조로 간다.
프론트는 Next.js App Router 기반이고, 백엔드는 Spring Boot API 애플리케이션이다.
백엔드는 MVP 기준 Java 21을 사용한다.

## Repository Layout

- `apps/web`
  Next.js + TypeScript 프론트엔드다.
- `apps/api`
  Spring Boot + Java 21 백엔드다.
- `검토-필요/`
  검토 전 구현 초안을 보관한다. Git 추적 대상이 아니다.
- Wiki
  요구사항, 설계, 계획, 트러블슈팅 문서의 단일 원천이다.

## Runtime Shape

- `apps/web/src/app/page.tsx`
  홈 라우트의 엔트리다.
- `apps/web/src/features/public-feed/`
  메인 피드, 검색, 필터 UI 경계다.
- `apps/api/src/main/java/com/techloghub/api/publicapi/api/PublicPostController.java`
  공개 글 목록과 상세 API를 노출한다.
- `apps/api/src/main/java/com/techloghub/api/worker/batch/BatchJobConfiguration.java`
  RSS 수집, 분류, 요약, 알림 후보 생성 batch job을 정의한다.

## Integration Direction

1. `apps/api`를 Java 21 기반 Spring Boot API로 복원한다.
2. 공개 조회, 구독, 관리자, Batch Worker MVP를 먼저 구현한다.
3. `apps/web`은 `/api/v1/public/*` Spring API를 조회한다.
4. Elasticsearch provider 전환은 MVP 배포 이후 진행한다.

