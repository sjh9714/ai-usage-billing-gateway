# AI Usage Billing Gateway

![CI](https://github.com/sjh9714/ai-usage-billing-gateway/actions/workflows/ci.yml/badge.svg)

**재시도가 중복 과금이 되지 않도록.**
API Key 발급부터 사용량 계량, webhook, 정산 원장까지 —
돈이 걸린 경계 4개의 정합성을 검증하는 멀티테넌트 과금 게이트웨이입니다.

`Java 21` `Spring Boot` `Spring Security` `PostgreSQL` `Redis` `JPA` `Flyway` `Testcontainers` `k6`

![아키텍처 — API Key 인증, 멱등 계량, HMAC webhook, append-only ledger](docs/assets/architecture/overview-2026.svg)

## 핵심 결과

### 1. 중복 계량 방지 — 체크 150/150

- **문제** — 클라이언트 재시도·네트워크 중복 전송이 그대로 중복 과금으로 이어질 수 있다.
- **해결** — 사용량 기록에 Idempotency-Key 강제(같은 키 재요청 = 같은 결과, 같은 키 다른 본문 = conflict),
  조직 단위 쿼터·rate limit 결합.
- **결과** — k6 혼합 시나리오(게이트웨이 70% · 계량 20% · 인보이스 5% · webhook 5%) 3회 반복에서
  체크 150/150 통과 · HTTP 실패 0건 · 중복 계량 0건. → [PERF_RESULT](docs/PERF_RESULT.md)

### 2. webhook은 재전달·위조가 전제 조건

- **문제** — PG webhook은 같은 이벤트가 두 번 오고, 서명 없는 요청은 위조일 수 있다.
- **해결** — HMAC 서명 검증 + `providerEventId` 기반 중복 제거.
- **결과** — duplicate delivery가 결제 상태를 두 번 바꾸지 않음을 통합 테스트와 k6 branch로 검증.

### 3. 원장은 덮어쓰지 않는다

- **문제** — 환불·조정이 섞이면 "지금 잔액이 왜 이 값인지" 추적할 수 없게 된다.
- **해결** — 잔액 UPDATE 대신 모든 금액 변화를 append-only ledger에 기록. 환불도 반대 방향 엔트리.
  감사 로그로 이력화.
- **결과** — 환불 흐름 포함 원장 정합성을 Testcontainers 통합 테스트로 고정.

### 4. 테넌트 격리

- **문제** — 한 조직의 API Key가 다른 조직 데이터에 닿으면 안 된다.
- **해결** — API Key는 해시만 저장, 모든 조회·기록 경로를 조직 스코프로 격리.
- **결과** — 교차 테넌트 접근 차단을 통합 테스트로 검증.

## 실행

```bash
docker compose up -d
./gradlew bootRun
./gradlew test                          # Testcontainers 통합 테스트

# k6 혼합 시나리오 (사전 seed 절차는 PERF_RESULT 참고)
BASE_URL=http://localhost:8080 API_KEY=<rawApiKey> K6_VUS=1 K6_DURATION=30s \
  k6 run k6/mixed-usage-test.js
```

## 문서

| 문서 | 내용 |
| --- | --- |
| [PERF_RESULT](docs/PERF_RESULT.md) | 검증 결과와 claim boundary — 벤치마크 승격 조건 포함 |
| [ARCHITECTURE](docs/ARCHITECTURE.md) | 구조와 설계 결정 |
| [TESTING](docs/TESTING.md) | 테스트 전략 |
| [RUNBOOK](docs/RUNBOOK.md) | 운영 절차 |
| [LIMITATIONS](docs/LIMITATIONS.md) | 한계 |
| [LEGACY_README](docs/LEGACY_README.md) | 이전 상세 README (전체 서사) |

## 주장하지 않는 것

- **처리량·지연시간 벤치마크 수치를 주장하지 않습니다.** 공개 가능한 production benchmark가
  없음을 [PERF_RESULT](docs/PERF_RESULT.md)에 명시했으며, 이 README의 수치는 전부
  동작 검증(불변식) 결과입니다.
- webhook branch는 duplicate delivery/idempotency 검증이며 fresh payment throughput이 아닙니다.
- 합성 수치나 추정 벤치마크는 추가하지 않습니다.
