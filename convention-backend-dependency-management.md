# 백엔드 의존성 관리

## 기준

T-Log 백엔드는 Gradle과 Spring Boot Gradle Plugin을 기준으로 의존성을 관리한다.

- repository root의 Gradle wrapper를 사용한다.
- Spring Boot Gradle Plugin은 `org.springframework.boot:3.5.9`를 사용한다.
- dependency management는 `io.spring.dependency-management:1.1.7`을 사용한다.
- Java toolchain은 `21`로 고정한다.
- Spring Boot가 관리하는 starter와 라이브러리에는 개별 version을 명시하지 않는다.
- 의존성은 기본적으로 `mavenCentral()`에서 가져온다.
- 추가 repository가 필요하면 이유와 보안 검토 근거를 Wiki에 남긴다.
- 테스트 전용 의존성은 `testImplementation` 또는 `testRuntimeOnly`로 분리한다.
- 런타임 드라이버는 `runtimeOnly`로 분리한다.

## 빌드 파일 구조

```text
techlog-hub/
  settings.gradle
  build.gradle
  gradlew
  gradlew.bat
  gradle/wrapper/
  apps/api/build.gradle
```

API 실행과 검증은 repository root에서 수행한다.

```powershell
.\gradlew.bat :apps:api:test
.\gradlew.bat :apps:api:bootRun
```

macOS/Linux:

```bash
./gradlew :apps:api:test
./gradlew :apps:api:bootRun
```

`apps/api/pom.xml`, `apps/api/mvnw`, `apps/api/.mvn/`은 사용하지 않는다.

## 현재 적용

현재 `apps/api`에는 다음 dependency를 포함한다.

- `spring-boot-starter-web`
- `spring-boot-starter-validation`
- `spring-boot-starter-actuator`
- `spring-boot-starter-data-jpa`
- `flyway-core`
- `flyway-database-postgresql`
- `querydsl-jpa:5.1.0:jakarta`
- `querydsl-apt:5.1.0:jakarta` annotation processor
- `postgresql` runtime driver
- `h2` test dependency
- `spring-boot-starter-test`

Batch, RSS/Atom parsing, OpenAI, Elasticsearch 관련 의존성은 해당 구현 단계에서 추가한다.

QueryDSL은 Spring Boot BOM이 직접 관리하지 않는 외부 조회 DSL이므로 version을 한 곳에서 명시한다.
Jakarta Persistence 기반 Spring Boot 3.x와 맞추기 위해 `jakarta` classifier를 사용한다.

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

공통 기준은 하네스 `stack/spring/convention/gradle-build-convention.md`를 따른다.
