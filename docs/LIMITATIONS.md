# 현재 한계

이 저장소는 과금 시스템의 correctness 경계를 연습하고 검증하기 위한 시뮬레이터입니다. 아래 영역은 구현 범위 밖이거나 공개 근거가 부족합니다.

| 영역 | 현재 경계 |
| --- | --- |
| AI provider | 실제 provider 호출 없이 mock completion을 반환합니다. |
| Payment provider | HMAC webhook 계약을 흉내 냈으며 실제 PG와 연결하지 않았습니다. |
| Identity | JWT와 API Key 범위입니다. refresh token, OAuth, SSO와 전체 IAM lifecycle은 없습니다. |
| Rate limit | Redis fixed window라 경계 시점 burst 가능성이 있습니다. Redis 장애는 fail-closed 503으로 처리합니다. |
| Invoice scheduler | 이전 달 invoice 생성의 idempotency를 확인했습니다. distributed lock, partitioned batch, 영속 retry queue는 없습니다. |
| Quota operations | transaction 안의 월별 counter까지 구현했습니다. reconciliation job, 운영 dashboard와 수동 보정 절차는 없습니다. |
| Refund / Ledger | captured amount 상한과 append-only reversal을 검증했습니다. 세금, 환율, credit adjustment와 회계 기준은 다루지 않습니다. |
| Observability | low-cardinality counter 등록 수준입니다. alert, trace, dashboard와 SLO는 운영하지 않습니다. |
| Performance | 로컬 k6 artifact가 있지만 production throughput·latency를 주장하지 않습니다. |

## 다음 검증 순서

1. invoice scheduler에 실행 lease와 persistent retry state를 추가하고 여러 instance에서 중복 실행을 재현합니다.
2. quota counter와 usage event를 대조하는 reconciliation 경로를 만들고 불일치 복구를 검증합니다.
3. refund 외의 credit adjustment 정책을 별도 ledger event로 모델링합니다.
4. 고정된 hardware·dataset·명령으로 benchmark를 다시 실행한 뒤 공개할 수 있는 지표인지 판단합니다.

우선순위는 기능 수를 늘리는 것보다 실패 시나리오를 재현할 수 있는 테스트와 복구 경계를 추가하는 데 둡니다.
