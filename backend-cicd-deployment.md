# Backend CI/CD

## 범위

백엔드 API 서버를 Docker image로 빌드하고 GitHub Container Registry에 발행한 뒤, SSH로 원격 서버의 Docker Compose 배포 단위를 갱신한다.

이번 범위는 Spring API 서버다.
Web 배포는 별도 workflow로 분리한다.

## 결정

- CI/CD provider: GitHub Actions
- Image registry: GitHub Container Registry
- Image name: `ghcr.io/techlog-hub/tloghub/api`
- Runtime: Docker Compose
- Deploy transport: SSH
- Deployment config: GitHub Environment secret
- `develop` push: `staging`
- `main` push: `production`
- 수동 실행: `workflow_dispatch`에서 target 선택

## Workflow

```text
push develop/main
  -> select-target
  -> backend-test
  -> build-image
  -> deploy
```

```mermaid
flowchart TD
  Push["develop/main push<br />manual dispatch"] --> Target["target 선택"]
  Target --> Test["unit/integration test"]
  Test --> Jar["bootJar"]
  Jar --> Image["Docker image build"]
  Image --> Registry["GHCR push"]
  Registry --> Deploy["SSH deploy"]
  Deploy --> Compose["docker compose pull/up"]
  Compose --> Health["actuator health"]

  classDef primary fill:#f8fafc,stroke:#334155,color:#0f172a,stroke-width:1px
  classDef accent fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a,stroke-width:1px
  classDef note fill:#eff6ff,stroke:#60a5fa,color:#1e3a8a,stroke-dasharray:3 2
  class Push,Target,Test,Jar primary
  class Image,Registry,Deploy accent
  class Compose,Health note
```

## Files

- `.github/workflows/backend-cd.yml`
- `apps/api/Dockerfile`
- `.dockerignore`
- `deploy/backend/docker-compose.yml`
- `deploy/backend/.env.example`

## Image Build

Spring Boot 3.5 layered jar extraction을 사용한다.

- Gradle에서 `:apps:api:bootJar`를 먼저 실행한다.
- Docker build context에는 `apps/api/build/libs/*.jar`만 포함한다.
- Dockerfile은 `java -Djarmode=tools -jar application.jar extract --layers`로 layer를 분리한다.
- Runtime image는 Java 21 JRE 기반이다.
- 컨테이너는 non-root user로 실행한다.
- health check는 `/actuator/health`를 사용한다.

## Deploy Contract

GitHub Environment `staging`, `production`에 같은 이름의 secret을 둔다.

| Secret | Required | 설명 |
| --- | --- | --- |
| `BACKEND_DEPLOY_HOST` | yes | 배포 서버 host |
| `BACKEND_DEPLOY_PORT` | no | SSH port, 기본 `22` |
| `BACKEND_DEPLOY_USER` | yes | SSH user |
| `BACKEND_DEPLOY_SSH_KEY` | yes | private key |
| `BACKEND_DEPLOY_PATH` | yes | 서버의 compose 배포 디렉터리 |
| `BACKEND_ENV_FILE` | yes | 서버에 업로드할 API `.env` 내용 |
| `BACKEND_REGISTRY_USERNAME` | no | GHCR pull 사용자 |
| `BACKEND_REGISTRY_TOKEN` | no | GHCR pull token |

GitHub Environment variable:

| Variable | Required | 설명 |
| --- | --- | --- |
| `BACKEND_BASE_URL` | no | GitHub deployment URL 표시 |

## Server Requirements

원격 서버에는 다음이 필요하다.

- Docker Engine
- Docker Compose v2
- `BACKEND_DEPLOY_USER`의 Docker 실행 권한
- API가 접근 가능한 PostgreSQL
- inbound API port 허용
- outbound `ghcr.io` 접근

## Runtime Env

`BACKEND_ENV_FILE`에는 아래 값이 포함되어야 한다.

```text
SPRING_PROFILES_ACTIVE=prod
SPRING_DATASOURCE_URL=jdbc:postgresql://<host>:5432/techlog_hub
SPRING_DATASOURCE_USERNAME=<username>
SPRING_DATASOURCE_PASSWORD=<password>
TECHLOG_BATCH_SCHEDULE_ENABLED=false
```

workflow는 배포 시점의 immutable image digest를 `TLOG_API_IMAGE`로 추가한다.
사용자가 secret에 `TLOG_API_IMAGE`를 넣어도 workflow가 마지막 값으로 덮어쓴다.

## Deploy Behavior

원격 서버에서 실행되는 명령:

```bash
docker compose --env-file .env -f docker-compose.yml pull api
docker compose --env-file .env -f docker-compose.yml up -d api
docker compose --env-file .env -f docker-compose.yml ps api
docker image prune -f
```

필수 secret이 없으면 `deploy` job은 실패한다.
배포는 skip하지 않는다.

## Rollback

GitHub Actions에서 이전 successful run의 image digest를 확인한다.
서버의 `.env`에서 `TLOG_API_IMAGE`를 이전 digest로 바꾸고 다음 명령을 실행한다.

```bash
docker compose --env-file .env -f docker-compose.yml pull api
docker compose --env-file .env -f docker-compose.yml up -d api
```

## 검증

로컬 검증 결과:

- `.\gradlew.bat :apps:api:bootJar --build-cache --configuration-cache --no-daemon`: success
- `docker build -f apps/api/Dockerfile -t tlog-api:ci-smoke .`: success
- `docker run ... tlog-api:ci-smoke`: actuator health `UP`

남은 GitHub 검증:

- PR CI 통과
- Backend CI/CD workflow syntax 확인
- Environment secret 설정 후 `workflow_dispatch` staging 배포
- staging health 확인 후 production 배포
