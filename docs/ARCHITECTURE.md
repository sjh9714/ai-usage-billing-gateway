# Architecture: 네 개의 과금 위험 경계

이 프로젝트는 운영 배포 토폴로지를 재현하지 않습니다. 한 요청이 여러 번 도착했을 때 사용량, 결제 상태와 원장이 어긋나지 않는지를 네 경계로 나눠 검증합니다.

![API Key, usage retry, webhook, refund와 ledger의 위험 경계](assets/architecture/billing-risk-map.png)

[편집 가능한 diagrams.net 원본](assets/architecture/billing-risk-map.drawio)

## 그림 설명

1. API Key 원문은 생성 응답에서 한 번만 보이고 DB에는 prefix와 hash가 남습니다.
2. Usage request는 organization과 idempotency key로 reserve합니다. request hash가 같으면 기존 결과를, 다르면 conflict를 반환합니다.
3. Webhook은 HMAC signature를 확인한 뒤 provider event ID와 payload hash로 duplicate와 conflict를 나눕니다.
4. Refund는 invoice row를 잠그고 captured balance 안에서 처리합니다. ledger는 기존 row를 고치지 않고 reversal group을 추가합니다.
5. PostgreSQL unique constraint, transaction과 row lock이 위 경계의 최종 동시성 방어선입니다.

## 데이터 흐름

### Gateway / Usage

```text
Client
  → X-API-Key hash 인증
  → organization-scoped idempotency 확인
  → usage event + quota counter를 같은 transaction에서 기록
  → Redis fixed-window rate limit
  → mock response
```

Gateway retry와 명시적 usage ingestion은 key namespace를 분리합니다. duplicate는 quota와 rate limit 검사보다 먼저 기존 event를 찾습니다. 응답을 잃은 retry가 이미 기록된 요청 때문에 다른 실패로 바뀌지 않게 하기 위해서입니다.

### Invoice / Payment / Refund

```text
Stored usage
  → organization + billing period invoice
  → signed mock webhook
  → payment 상태
  → balanced ledger group
  → refund reversal group
```

Invoice 생성은 organization과 billing period unique constraint로 수렴합니다. Webhook은 provider event를 먼저 reserve하며, invoice의 amount와 currency를 확인합니다. 환불은 captured amount를 넘지 않는 범위에서만 새 reversal group을 기록합니다.

### Audit

조직 변경, API Key 생성·폐기, invoice, webhook과 ledger group 생성을 audit log에 남깁니다. 저장 직전 sanitizer가 API key, authorization, token, secret, password, signature, cookie 계열 metadata를 중첩 구조까지 순회해 `[REDACTED]`로 바꿉니다.

## 저장 경계

| 데이터 | 저장소 | 핵심 제약 |
| --- | --- | --- |
| API Key | PostgreSQL | raw key 미저장, prefix/hash 저장 |
| Usage | PostgreSQL | organization + idempotency key unique |
| Quota | PostgreSQL | organization + metric + UTC month counter |
| Webhook | PostgreSQL | provider event ID unique, payload hash 비교 |
| Ledger | PostgreSQL | append-only trigger, balanced group |
| Audit | PostgreSQL | append-only trigger, secret metadata redaction |
| Rate limit | Redis | API Key 단위 fixed window, 장애 시 fail-closed |

## 경계 밖

- 실제 AI provider와 PG 네트워크
- production cluster, multi-region topology, SLO
- distributed invoice scheduling과 quota reconciliation
- 회계 기준 준수

구현 세부는 [`DESIGN.md`](DESIGN.md), 테스트와 claim의 연결은 [`TESTING.md`](TESTING.md)에서 확인할 수 있습니다.
