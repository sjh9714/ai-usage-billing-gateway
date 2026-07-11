# AI Usage Billing Gateway

![CI](https://github.com/sjh9714/ai-usage-billing-gateway/actions/workflows/ci.yml/badge.svg)

> API Key 발급부터 사용량 적재, webhook 재전달, 환불 ledger까지 과금 경계에서 생기는 중복과 불일치를 재현한 Spring Boot 시뮬레이터입니다.

실제 AI provider나 PG를 연결한 서비스는 아닙니다. 과금 기능을 많이 나열하기보다, 같은 요청이 다시 와도 금액과 사용량이 한 번만 바뀌는지 테스트하는 데 초점을 맞췄습니다.

## 무엇이 깨질 수 있는가

![API Key, usage retry, webhook, refund와 ledger의 위험 경계](docs/assets/architecture/billing-risk-map.png)

1. **API Key**: 원문이 DB나 audit log에 남으면 저장소 유출이 곧 인증 정보 유출이 됩니다.
2. **Usage retry**: 응답을 받지 못한 클라이언트가 다시 호출하면 사용량과 quota가 두 번 늘 수 있습니다.
3. **Webhook**: 같은 provider event가 재전달되거나, 같은 ID에 다른 payload가 오면 결제 상태가 어긋날 수 있습니다.
4. **Refund / Ledger**: 동시에 들어온 환불이 결제 금액을 넘거나 원장 차변·대변이 맞지 않을 수 있습니다.

[편집 가능한 diagrams.net 원본](docs/assets/architecture/billing-risk-map.drawio)과 [그림 설명](docs/ARCHITECTURE.md)을 함께 보관합니다.

## 설계한 네 가지 경계

| 경계 | 판단 | 재현되는 결과 |
| --- | --- | --- |
| API Key | 원문은 생성 응답에서만 반환하고 DB에는 prefix와 hash만 저장 | 목록 응답과 DB에 원문이 남지 않음 |
| Usage | `organization + idempotency key`로 reserve하고 request hash를 비교 | 같은 payload는 기존 event, 다른 payload는 `409` |
| Webhook | signature 검증 뒤 `providerEventId + payload hash`로 duplicate와 conflict 분리 | 재전달은 payment와 audit를 늘리지 않음 |
| Refund / Ledger | invoice row를 잠그고 captured balance 안에서 append-only reversal 기록 | 병렬 환불 합계가 결제 금액을 넘지 않고 ledger group이 balance를 유지 |

조직 경계가 섞이지 않도록 organization-scoped API마다 membership을 확인합니다. 다른 조직의 ID를 알아도 조회할 수 없는 시나리오를 별도 통합 테스트로 고정했습니다.

## 요청이 다시 왔을 때

### 1. Gateway와 명시적 사용량 적재

```text
X-API-Key + Idempotency-Key
  → API Key hash 인증
  → 기존 request hash 확인
  → usage event와 월별 quota counter를 같은 transaction에서 기록
  → 동일 retry는 기존 결과 반환
```

Gateway retry key에는 `gateway:` scope를 붙여 `POST /api/usage/events`의 key와 분리합니다. 같은 key와 같은 payload는 duplicate로 수렴하고, payload가 바뀌면 conflict로 거절합니다. 이는 DB constraint를 이용한 idempotent storage이며 분산 시스템 전체의 exactly-once 처리를 뜻하지 않습니다.

### 2. 결제 Webhook과 환불

```text
HMAC signature
  → provider event reserve
  → invoice amount·currency·captured balance 확인
  → payment 상태 변경
  → append-only ledger와 audit 기록
```

같은 event가 다시 오면 기존 처리를 돌려줍니다. 같은 event ID에 다른 payload가 오면 `409`로 중단합니다. 환불은 invoice row를 잠근 뒤 이미 환불된 금액을 포함해 확인하며, 각 부분 환불은 원 결제 ledger group을 가리키는 별도 reversal group으로 남깁니다.

## 대표 근거

아래 링크는 문서 변경 전 merge SHA에 고정되어 있습니다. README가 바뀌어도 검증한 코드와 테스트가 움직이지 않습니다.

| 확인할 질문 | 공개 테스트 |
| --- | --- |
| 다른 organization의 데이터를 읽을 수 있는가 | [Cross-tenant 접근 거부][tenant-test] |
| API Key 원문이 DB와 목록에 남는가 | [원문 1회 반환·hash 저장][api-key-test] |
| Gateway retry가 usage와 quota를 두 번 늘리는가 | [Gateway idempotency][gateway-retry-test] |
| 같은 usage key에 다른 payload가 오면 어떻게 되는가 | [Duplicate와 conflict 분리][usage-idempotency-test] |
| Webhook 재전달이 payment와 audit를 늘리는가 | [Webhook duplicate 수렴][webhook-test] |
| 부분 환불은 원 ledger를 어떻게 되돌리는가 | [별도 balanced reversal group][partial-refund-test] |
| 병렬 환불이 captured amount를 넘을 수 있는가 | [동시 환불 상한][parallel-refund-test] |

전체 테스트와 k6 artifact의 해석 경계는 [`docs/TESTING.md`](docs/TESTING.md)에 있습니다.

## 실행

Java 21과 Docker가 필요합니다.

```bash
docker compose up -d
./gradlew bootRun
```

통합 테스트는 PostgreSQL과 Redis Testcontainers를 사용합니다.

```bash
./gradlew test --no-daemon
./gradlew build --no-daemon
```

핵심 API:

| 목적 | 요청 |
| --- | --- |
| 사용자 인증 | `POST /api/auth/signup`, `POST /api/auth/login` |
| API Key 생성·폐기 | `/api/organizations/{orgId}/api-keys` |
| Gateway retry 시뮬레이션 | `POST /v1/gateway/mock-completion` |
| 사용량 적재 | `POST /api/usage/events` |
| Invoice 생성 | `POST /api/organizations/{orgId}/invoices/generate` |
| Mock payment webhook | `POST /api/webhooks/payments` |

요청 형식과 세부 정책은 [`docs/DESIGN.md`](docs/DESIGN.md)를 참고하세요.

## 기술

- Java 21, Spring Boot, Spring Security
- PostgreSQL, Flyway, Spring Data JPA
- Redis
- JUnit 5, Testcontainers
- Docker Compose, Gradle Kotlin DSL

## 문서

| 문서 | 내용 |
| --- | --- |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | 네 위험 경계와 데이터 흐름 |
| [`docs/DESIGN.md`](docs/DESIGN.md) | tenant, idempotency, quota, webhook, ledger 상세 정책 |
| [`docs/TESTING.md`](docs/TESTING.md) | 테스트와 주장 연결 |
| [`docs/RUNBOOK.md`](docs/RUNBOOK.md) | 로컬 장애 확인과 대응 절차 |
| [`docs/PERF_RESULT.md`](docs/PERF_RESULT.md) | 부하 artifact와 성능 주장 경계 |
| [`docs/LIMITATIONS.md`](docs/LIMITATIONS.md) | 구현하지 않았거나 주장하지 않는 범위 |

## 이 저장소가 주장하지 않는 것

- 실제 AI provider 호출 또는 실제 PG 연동
- 회계 기준을 충족하는 원장·정산 시스템
- production 배포, 운영 사용자, throughput·latency·SLO
- distributed invoice scheduler와 quota reconciliation 운영 체계
- local k6 실행 결과를 production 성능으로 일반화한 수치

[tenant-test]: https://github.com/sjh9714/ai-usage-billing-gateway/blob/7bb677447b01573d3b294215d184b3675872b041/src/test/java/io/github/sungjh/aiusagebillinggateway/AuthTenantSecurityIT.java#L32-L41
[api-key-test]: https://github.com/sjh9714/ai-usage-billing-gateway/blob/7bb677447b01573d3b294215d184b3675872b041/src/test/java/io/github/sungjh/aiusagebillinggateway/ApiKeyUsageQuotaIT.java#L23-L42
[gateway-retry-test]: https://github.com/sjh9714/ai-usage-billing-gateway/blob/7bb677447b01573d3b294215d184b3675872b041/src/test/java/io/github/sungjh/aiusagebillinggateway/ApiKeyUsageQuotaIT.java#L78-L110
[usage-idempotency-test]: https://github.com/sjh9714/ai-usage-billing-gateway/blob/7bb677447b01573d3b294215d184b3675872b041/src/test/java/io/github/sungjh/aiusagebillinggateway/ApiKeyUsageQuotaIT.java#L214-L253
[webhook-test]: https://github.com/sjh9714/ai-usage-billing-gateway/blob/7bb677447b01573d3b294215d184b3675872b041/src/test/java/io/github/sungjh/aiusagebillinggateway/BillingPaymentLedgerAuditIT.java#L81-L138
[partial-refund-test]: https://github.com/sjh9714/ai-usage-billing-gateway/blob/7bb677447b01573d3b294215d184b3675872b041/src/test/java/io/github/sungjh/aiusagebillinggateway/BillingPaymentLedgerAuditIT.java#L343-L437
[parallel-refund-test]: https://github.com/sjh9714/ai-usage-billing-gateway/blob/7bb677447b01573d3b294215d184b3675872b041/src/test/java/io/github/sungjh/aiusagebillinggateway/BillingPaymentLedgerAuditIT.java#L499-L591
