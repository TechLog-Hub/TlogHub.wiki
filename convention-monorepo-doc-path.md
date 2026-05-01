# Monorepo Layout And Doc Path Rule

## Rule

- 웹 프론트엔드는 `apps/web/` 아래에 둔다.
- Spring 백엔드는 `apps/api/` 아래에 둔다.
- 프로젝트 문서는 GitHub Wiki에 둔다.
- 메인 repo에는 `docs/`를 두지 않는다.
- 프로젝트 계획은 Wiki의 [계획과 검토](plans-and-reviews)에 둔다.
- 프로젝트 트러블슈팅은 Wiki 트러블슈팅 페이지에 둔다.
- 프론트엔드 전용 재사용 UI는 `apps/web/src/components/`와 `apps/web/src/data/`에서 관리한다.
- 백엔드 샘플 API는 `apps/api/src/main/java/com/techloghub/api/` 아래에서 계층별로 분리한다.
- 세부 문서 정책은 [문서 정책](documentation-policy)을 기준으로 한다.

## Intent

초기 단계부터 앱 경계를 분리해 두면 Next.js와 Spring Boot의 빌드, 실행, 배포 흐름을 서로 섞지 않고 확장할 수 있다.

문서는 repo와 분리해 Wiki에서 관리한다. 설계 변경과 계획 변경은 코드 커밋과 별도 이력으로 확인한다.

