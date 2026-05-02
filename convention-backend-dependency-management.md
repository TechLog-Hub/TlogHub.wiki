# 백엔드 의존성 관리

## 기준

T-Log 백엔드는 Maven과 Spring Boot dependency management를 기준으로 의존성을 관리한다.

- Spring Boot parent는 `org.springframework.boot:spring-boot-starter-parent:3.5.9`를 사용한다.
- Java version은 `21`로 고정한다.
- Spring Boot가 관리하는 starter와 라이브러리에는 개별 version을 명시하지 않는다.
- 의존성은 기본적으로 Maven Central에서 가져온다.
- 추가 repository가 필요하면 이유와 보안 검토 근거를 Wiki에 남긴다.
- 테스트 전용 의존성에는 `test` scope를 명시한다.
- 런타임 드라이버는 필요한 경우 runtime scope로 분리한다.

## 현재 적용

현재 `apps/api`에는 다음 dependency를 포함한다.

- `spring-boot-starter-web`
- `spring-boot-starter-validation`
- `spring-boot-starter-actuator`
- `spring-boot-starter-data-jpa`
- `flyway-core`
- `flyway-database-postgresql`
- `postgresql` runtime driver
- `h2` test dependency
- `spring-boot-starter-test`

Batch, RSS/Atom parsing, OpenAI, Elasticsearch 관련 의존성은 해당 구현 단계에서 추가한다.

## 설정 파일 포맷

T-Log 백엔드는 Spring Boot 설정 파일 포맷으로 YAML을 사용한다.

- 기본 설정 파일은 `application.yml`이다.
- profile 설정 파일은 `application-local.yml`, `application-test.yml` 형식을 사용한다.
- `application.properties`와 `application-*.properties`는 사용하지 않는다.
- YAML과 properties를 같은 config 위치에서 혼용하지 않는다.

## 버전 명시 예외

개별 dependency version은 다음 경우에만 명시한다.

- Spring Boot BOM이 관리하지 않는 라이브러리
- 보안 취약점 대응을 위한 임시 override
- provider 공식 문서가 특정 버전을 요구하는 경우

예외를 추가하면 작업 문서 또는 PR 설명에 다음을 남긴다.

```text
Dependency override:
- dependency:
- version:
- reason:
- source:
- removal condition:
```

## 하네스 기준

공통 기준은 하네스 `stack/spring/convention/maven-dependency-convention.md`를 따른다.
