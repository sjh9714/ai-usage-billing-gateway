# 테스트와 공개 주장

README의 기술 주장은 코드와 통합 테스트로 다시 확인할 수 있는 범위에만 둡니다. 성능 artifact는 별도 문서에 남기되 correctness 근거와 섞지 않습니다.

## 대표 통합 테스트

| 질문 | 테스트 | 확인하는 결과 |
| --- | --- | --- |
| 다른 조직의 ID를 알면 접근할 수 있는가 | `AuthTenantSecurityIT.userCannotAccessAnotherOrganizationsData` | HTTP 403 |
| API Key 원문이 저장되는가 | `ApiKeyUsageQuotaIT.apiKeyRawValueIsShownOnceAndNotStored` | 원문은 생성 응답에서만 반환, DB와 목록에 없음 |
| 같은 Gateway 요청이 재시도되면 어떻게 되는가 | `gatewayRetryWithSameIdempotencyKeyDoesNotCreateDuplicateUsage` | usage event와 quota counter가 각각 1 |
| 같은 key에 payload가 달라지면 어떻게 되는가 | `usageEventIngestionIsIdempotentAndRejectsPayloadMismatch` | 같은 payload는 duplicate, 다른 payload는 409 |
| 동시에 들어온 usage가 quota를 넘을 수 있는가 | `parallelExplicitUsageEventsCannotOvershootMonthlyQuota` | 허용량 안에서만 commit |
| webhook이 다시 오면 중복 결제되는가 | `webhookSignatureIdempotencyPaymentStatusAndLedgerAreEnforced` | payment와 audit 한 건, invoice PAID |
| 부분 환불은 원장을 어떻게 되돌리는가 | `partialRefundsCreateSeparateBalancedReversalGroupsWithinCapturedAmount` | 환불별 reversal group과 debit/credit balance |
| 병렬 환불이 결제 금액을 넘을 수 있는가 | `parallelRefundWebhooksCannotExceedCapturedPaymentAmount` | captured amount 상한 유지 |
| ledger와 audit row를 고칠 수 있는가 | `BillingPaymentLedgerAuditIT` | PostgreSQL trigger가 update/delete 거부 |

README의 대표 링크는 merge commit `7bb677447b01573d3b294215d184b3675872b041`에 고정되어 있습니다.

## 실행

Docker가 실행 중이어야 PostgreSQL과 Redis Testcontainers 통합 테스트가 동작합니다.

```bash
./gradlew test --no-daemon
./gradlew build --no-daemon
```

문서와 k6 도구를 함께 확인할 때:

```bash
node --check k6/mixed-usage-test.js
bash -n scripts/run-full-mixed-evidence.sh
node --check scripts/validate-k6-full-mixed-summary.mjs
node --check scripts/summarize-full-mixed-evidence.mjs
node scripts/test-k6-evidence-tools.mjs
```

## 부하 artifact 해석

`docs/evidence/`에는 로컬 mixed-flow 실행 결과가 남아 있습니다. 이는 스크립트 경로가 실행되고 assertion이 통과했음을 확인하는 자료입니다.

- 실행 환경이 production과 같다는 주장이 아닙니다.
- local VU와 HTTP 결과를 운영 처리량·latency로 일반화하지 않습니다.
- README의 대표 결과로 사용하지 않습니다.
- 환경, dataset, command와 raw artifact가 모두 고정된 뒤에만 별도의 benchmark claim을 검토합니다.

세부 artifact와 current/superseded 구분은 [`evidence/K6_EVIDENCE_MANIFEST.md`](evidence/K6_EVIDENCE_MANIFEST.md), 성능 수치 해석은 [`PERF_RESULT.md`](PERF_RESULT.md)에 있습니다.

## 용어

- **시나리오 검증**: 특정 입력과 실패 조건에서 불변식이 유지되는지 테스트로 확인했습니다.
- **측정 artifact**: 명령과 실행 결과를 보존했지만 production 성능을 뜻하지 않습니다.
- **미검증**: 코드가 있더라도 공개 claim을 뒷받침하는 테스트나 운영 근거가 없습니다.
