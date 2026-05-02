# 문서 정책

## 원천

- Techlog Hub 문서는 GitHub Wiki를 단일 원천으로 둔다.
- 메인 repo에는 `docs/`를 두지 않는다.
- 요구사항, 설계, API, 화면, 운영 계획, 트러블슈팅은 Wiki에 작성한다.
- repo에는 실행 코드, 설정, 테스트, README의 Wiki 링크만 둔다.
- API 문서화 기준과 화면/API 의미는 Wiki에 둔다.
- Swagger/OpenAPI 생성 코드와 schema annotation은 메인 repo에 둔다.

## 예외

- 코드와 함께 버전 관리되어야 하는 짧은 설명은 가까운 `README.md`에 둔다.
- API schema, migration, seed, fixture처럼 실행에 필요한 파일은 코드 저장소에 둔다.
- `springdoc-openapi` 설정, Swagger docs interface, OpenAPI 검증 테스트는 코드 저장소에 둔다.
- 대용량 디자인 원본이나 검토 스냅샷은 별도 보관 위치를 사용하고, Wiki에는 링크와 검토 기준만 남긴다.

## 작업 규칙

- 새 문서는 Wiki 루트 페이지로 작성한다.
- `Home.md`는 링크 인덱스로 유지한다.
- 페이지 이름은 slug가 예측되게 작성한다.
- Wiki 링크는 `[표시 텍스트](slug)` 형식을 사용한다.
- 메인 repo에서 문서가 필요하면 README에 Wiki 링크를 추가한다.

## 기존 하네스 규칙과의 관계

하네스 공통 규칙은 문서를 `docs/`에 남기는 방향을 기본값으로 둔다.

Techlog Hub에서는 프로젝트 규칙이 이를 덮어쓴다.

- 공통 규칙의 `docs/plan/` 역할은 Wiki의 [계획과 검토](plans-and-reviews)가 맡는다.
- 공통 규칙의 `docs/troubleshooting/` 역할은 Wiki 트러블슈팅 페이지가 맡는다.
- 공통 규칙의 `docs/spec/` 역할은 Wiki의 [기술 스펙](technical-specs)과 [화면 디자인](screen-design)이 맡는다.
- Spring Swagger, Controller, Repository 같은 공통 구현 컨벤션은 하네스 공통 문서를 따르고, T-Log 적용 기준은 Wiki에 남긴다.

## 확인

- 메인 repo에 `docs/`가 없어야 한다.
- `.gitignore`는 `docs/`와 `review/`를 무시한다.
- README는 Wiki와 문서 정책 링크를 포함한다.
