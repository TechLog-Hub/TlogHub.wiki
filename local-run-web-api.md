# Run Web And Api Locally

## Prerequisites

- Node.js 22 이상
- npm 10 이상
- Java 21
- API 서버 실행 시 PostgreSQL 16 이상 또는 호환 DB

## Web

```bash
cd apps/web
npm install
npm run dev
```

기본적으로 Next.js 개발 서버는 `http://localhost:3000`에서 실행된다.

## Api

API는 기본 profile에서 PostgreSQL과 Flyway migration을 사용한다. 테스트는 `test` profile의 H2로 실행되므로 별도 DB가 필요 없다.

Windows PowerShell:

```powershell
$env:SPRING_DATASOURCE_URL="jdbc:postgresql://localhost:5432/techlog_hub"
$env:SPRING_DATASOURCE_USERNAME="techlog"
$env:SPRING_DATASOURCE_PASSWORD="techlog"
.\gradlew.bat :apps:api:test
.\gradlew.bat :apps:api:bootRun
```

macOS/Linux:

```bash
export SPRING_DATASOURCE_URL="jdbc:postgresql://localhost:5432/techlog_hub"
export SPRING_DATASOURCE_USERNAME="techlog"
export SPRING_DATASOURCE_PASSWORD="techlog"
./gradlew :apps:api:test
./gradlew :apps:api:bootRun
```

기본적으로 Spring Boot API는 `http://localhost:8080`에서 실행된다.
Actuator health endpoint는 `http://localhost:8080/actuator/health`다.

## Api Smoke Test

API 서버 실행 후 다음 응답을 확인한다.

```bash
curl http://localhost:8080/actuator/health
```

정상 응답:

```json
{"status":"UP"}
```

## Validation

Root hook 검증:

```bash
npm run validate:repo
```

Web 검증:

```bash
cd apps/web
npm run lint
npm run build
```

API 검증:

```powershell
.\gradlew.bat :apps:api:test
```

