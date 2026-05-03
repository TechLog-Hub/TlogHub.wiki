# 구독 API 구현 노트

## 목적

`feat/subscription-api` 작업에서 이메일 기반 기업 구독 API를 구현한다.
이 문서는 Controller, Service, Repository 조합과 MVP 보안 정책, 테스트 범위를 기록한다.

## 구현 API

| Method | Path | 책임 |
| --- | --- | --- |
| `POST` | `/api/v1/subscriptions/requests` | 이메일과 기업 목록으로 구독 확인 요청 생성 |
| `POST` | `/api/v1/subscriptions/verify` | 확인 token 검증 후 구독 활성화와 manage token 발급 |
| `GET` | `/api/v1/subscriptions/manage` | bearer manage token 기반 구독 상태 조회 |
| `POST` | `/api/v1/subscriptions/manage/companies` | 관리 화면에서 기업 구독 추가 |
| `DELETE` | `/api/v1/subscriptions/manage/companies/{companySlug}` | 관리 화면에서 기업 구독 삭제 |
| `POST` | `/api/v1/subscriptions/manage/unsubscribe` | 전체 구독 해지 |

## 패키지 구조

```text
subscription/
  api/
    SubscriptionController.java
  application/
    SecureTokenGenerator.java
    SubscriptionCommandService.java
  dto/
    SubscriptionRequestCreateRequest.java
    SubscriptionRequestResponse.java
    SubscriptionVerifyRequest.java
    SubscriptionVerifyResponse.java
    SubscriptionManageResponse.java
    SubscriptionCompanyAddRequest.java
    SubscriptionCompanyResponse.java
  error/
    SubscriptionErrorCode.java
  domain/
    Subscriber.java
    SubscriptionVerificationRequest.java
    CompanySubscription.java
  repository/
    SubscriberRepository.java
    SubscriptionVerificationRequestRepository.java
    CompanySubscriptionRepository.java
```

## 동작 정책

- 구독 요청은 double opt-in을 기본으로 한다.
- 확인 전 선택 기업은 `company_subscription.active=false`로 저장한다.
- 확인 token이 성공하면 subscriber를 `ACTIVE`로 전환하고 pending 기업 구독을 활성화한다.
- 기존 미사용 확인 요청은 새 요청 생성 시 즉시 무효화한다.
- manage token은 verify 응답에서만 원문을 반환하고, DB에는 SHA-256 hash만 저장한다.
- manage 조회 응답에는 manage token을 다시 포함하지 않는다.
- manage token은 API URL path/query에 포함하지 않고 `Authorization: Bearer <token>` header로만 전달한다.
- 이메일은 응답에서 항상 마스킹한다.
- `techlog.subscription.expose-dev-tokens=true`일 때만 구독 요청 응답에 verification token을 포함한다.
- production에서는 `TECHLOG_SUBSCRIPTION_EXPOSE_DEV_TOKENS=false`를 유지해야 한다.

## 요청 검증

- `email`은 `@NotBlank`, `@Email`, 최대 320자를 적용한다.
- `companySlugs`는 1개 이상, 최대 20개까지 허용한다.
- 회사 slug는 trim 후 lowercase로 정규화하고 중복 제거한다.
- 활성 상태가 아닌 기업이나 존재하지 않는 기업은 `SUBSCRIPTION_COMPANY_NOT_FOUND`로 거절한다.
- verify token이 없거나 이미 사용됐으면 `SUBSCRIPTION_VERIFICATION_TOKEN_INVALID`로 응답한다.
- 만료 token은 `SUBSCRIPTION_VERIFICATION_TOKEN_EXPIRED`로 응답한다.
- manage token이 없거나 subscriber가 active가 아니면 `SUBSCRIPTION_MANAGE_TOKEN_NOT_FOUND`로 응답한다.
- `Authorization` header가 없거나 bearer 형식이 아니면 `UNAUTHORIZED`로 응답한다.

## Repository 사용 기준

- 기업 조회는 `CompanyRepository.findBySlugInAndStatus`로 한 번에 조회한 뒤 service에서 입력 순서대로 재정렬한다.
- manage 응답의 기업 목록은 `CompanySubscriptionRepository.findBySubscriber_IdAndActiveTrueOrderByCompany_NameKoAsc`로 기업 fetch와 정렬을 함께 처리한다.
- 전체 해지는 subscriber의 모든 `CompanySubscription`을 조회한 뒤 비활성화한다.
- pending 구독 교체 시 기존 inactive 구독을 삭제하고 flush한 뒤 새 pending 구독을 저장해 unique 충돌을 피한다.
- 신규 subscriber 생성은 email unique 충돌 가능성을 고려해 `saveAndFlush` 후 `DataIntegrityViolationException` 발생 시 기존 subscriber를 재조회한다.
- 기업 구독 추가와 pending 구독 교체는 기존 구독 목록을 한 번에 조회한 뒤 in-memory map으로 비교해 루프 내부 단건 조회를 피한다.

## 테스트

- `SubscriptionApiIntegrationTests`
  - 구독 요청 생성
  - verification token 확인
  - manage token 기반 조회
  - 기업 추가
  - 기업 삭제
  - 전체 해지
  - 해지 후 manage token 접근 거절
  - 알 수 없는 기업과 invalid token 거절
- `SubscriptionRepositoryTests`
  - 구독자, 확인 요청, 기업 구독, 알림 이벤트 repository 조회 계약 검증

## 후속 보강

- 실제 이메일 provider가 붙으면 verification token 반환은 local/test 전용으로 더 강하게 제한한다.
- production profile에서 `techlog.subscription.expose-dev-tokens=true`면 startup fail 처리한다.
- manage token hash는 운영 전 HMAC 또는 application secret pepper 기반으로 강화한다.
- 구독 확인 요청과 기업 목록의 명시적 연결이 필요해지면 별도 pending selection 테이블을 추가한다.
