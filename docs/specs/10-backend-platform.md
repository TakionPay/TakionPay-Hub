# SPEC-PLT: Backend platform (intents, idempotency, outbox, reconciliation)

| Field | Value |
|---|---|
| Spec ID prefix | `PLT` |
| Status | Patterns **Decided** as spec to reuse from Cosmos Pay (PROJECT_PLAN §1, §5; research README §2 item 6; HANDOFF). Infrastructure choices (backend framework, RPC, storage, observability) **Open** (ADR-008 pending). |
| Phase | MVP |
| Related specs | every functional spec; [06 Ramp](06-fiat-ramp.md) for partner webhooks |

## 1. Purpose

A small, reliable backend whose core is a set of **financial intents** with declared, deny-by-default state machines, safe retries (Idempotency-Key), durable outbound events (outbox with signed webhooks), and reconciliation against the chain and partners. Balances are projections, never a second ledger.

## 2. Status

| Topic | Status | Source |
|---|---|---|
| Financial intents as core domain: `Payment`, `Receive`, `SavingsDeposit`, `SavingsWithdraw`, `RampIn`, `RampOut`, `Swap`; composite intents | Decided | PROJECT_PLAN §5 item 1 |
| Deny-by-default state machine + compare-and-swap; `EXPIRED→SUCCEEDED` heal | Decided (reuse) | cosmos-pay-deep-dive §C.1, §K #1 |
| Idempotency-Key with request-match check (409 on mismatch) | Decided (reuse) | cosmos-pay-deep-dive §C.6, §K #6 |
| Durable webhook outbox + Stripe-style `t=,v1=` HMAC + jittered retries + sweeper | Decided (reuse "verbatim as spec") | cosmos-pay-deep-dive §C.5, §K #5 |
| Domain events from the outbox; rules engine emits suggestions only in MVP | Decided | PROJECT_PLAN §5 item 2 |
| Postgres-only infra for MVP (locks, rate limits, outbox) | Decided (reuse) | cosmos-pay-deep-dive §K #17; research README §2 item 6 |
| Generated OpenAPI gated in CI; agent-ready docs | Decided (reuse) | research README §2 items 6, 9; cosmos-pay-deep-dive §K #15–#16 |
| Polling detection for MVP, then Helius webhooks + reconciliation | Decided direction | research README §2 item 7 |
| Repository layout | Proposal | PROJECT_PLAN §5b "Repository layout" |
| Backend, RPC, storage, observability vendors | **Open** | `docs/adr/README.md` ADR-008 |

## 3. Scope

In scope: intent store and state machines, HTTP API conventions (idempotency, errors, tenancy), outbound webhooks/outbox, inbound partner webhooks, chain detection and reconciliation, ledger projections, domain events, rules engine (suggestions only), rate limiting, OpenAPI.

Out of scope: Authentik self-hosting (ADR-012), multichain. The public third-party API, the APISIX gateway and `RequestIdentity` with `AUTH_MODE` are in scope (ADR-012); their requirements are not specified yet.

## 4. Components

Repositories ([ADR-011](../adr/ADR-011-repository-strategy.md): one repository per tool; map Proposed; replaces the single-repository layout of PROJECT_PLAN §5b):

```text
TakionPay-Community-Server   HTTP API (intents, ramp, sponsorship policy) + worker (reconciliation, outbox,
                   later the rules scheduler) + pure domain module (intents, state machines,
                   invariants) + ramp/venue adapters; publishes the OpenAPI document
takionpay-solana   @solana/kit transaction builders and verifiers; signing guard
TakionPay-Wallet   Expo app
TakionPay-SDK      SDK generated from the published OpenAPI document (ADR-011 G2)
TakionPay-Hub      research/pocs: isolated POCs, never imported by other repositories
```

Cross-repository rules that apply to this platform: OpenAPI generated, CI-gated and published per release (G1); consumers get automated upgrade PRs (G3) and run contract tests (G4).

| ID | Requirement | Source |
|---|---|---|
| PLT-001 | `research/pocs` MUST never be imported by apps. | PROJECT_PLAN §5b layout; `odd/tasks/takion-phase1-pocs.md` header |
| PLT-002 | State machines and invariants MUST live in the pure domain module of `TakionPay-Community-Server` (no framework imports, boundary enforced by lint) with tests on the graph. | PROJECT_PLAN §5b; cosmos-pay-deep-dive §K #1; ADR-011 |
| PLT-003 | Solana transaction builders and verifiers MUST use `@solana/kit` (no hand-rolled serializers). | PROJECT_PLAN §5b; research README §2 item 2 |
| PLT-004 | Account, ramp and savings venue adapters MUST be capability-based: the account adapter exposes the account kind and capabilities (`ed25519` vs `smart-account`, `delegate-policy`, `rotate-authority`, `independent-recovery`) instead of one `signTransaction()`. | PROJECT_PLAN §5 item 3; ADR-001 "Consequences" |

## 5. Requirements

### 5.1 Financial intents and state machines

| ID | Requirement | Source |
|---|---|---|
| PLT-010 | Each intent type MUST declare its allowed transitions; any undeclared transition MUST be rejected (deny-by-default). | PROJECT_PLAN §5 item 1; cosmos-pay-deep-dive §C.1 |
| PLT-011 | Status changes MUST be compare-and-swap (conditional update on the expected current state/version). | cosmos-pay-deep-dive §C.1; qr-payment §3 rule 3 |
| PLT-012 | A success state MUST require on-chain evidence (signature + balance delta), never only a webhook. | qr-payment §3 rule 1; cosmos-pay-deep-dive §C.1 ("`SUCCEEDED` always requires a txHash") |
| PLT-013 | `FAILED` MUST be set only with intent-bound evidence (e.g. a failed transaction carrying the intent's reference). | cosmos-pay-deep-dive §C.1 |
| PLT-014 | Before marking `EXPIRED`, the system MUST re-check the chain; a late verified on-chain payment MAY heal `EXPIRED → SUCCEEDED` (only with verified on-chain evidence). | cosmos-pay-deep-dive §C.1, §C.2, §K #1 |
| PLT-015 | Intents MAY be composite (e.g. payment + round-up), with one state machine per leg. | PROJECT_PLAN §5 item 1; qr-payment §3 |

Generic intent state machine (reuse baseline, cosmos-pay-deep-dive §C.1). Intent-specific machines (QR, ramp, round-up) are in their specs.

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> SUBMITTED
    PENDING --> SUCCEEDED
    PENDING --> FAILED
    PENDING --> CANCELLED
    PENDING --> EXPIRED
    SUBMITTED --> SUCCEEDED
    SUBMITTED --> FAILED
    SUBMITTED --> CANCELLED
    SUBMITTED --> EXPIRED
    EXPIRED --> SUCCEEDED: late payment, verifiedOnChain only
    SUCCEEDED --> [*]
    FAILED --> [*]
    CANCELLED --> [*]
```

### 5.2 API conventions

| ID | Requirement | Source |
|---|---|---|
| PLT-020 | Every mutating endpoint MUST accept an `Idempotency-Key` header; a replay with the same key MUST return the stored result; a replay whose request differs MUST return `409 idempotency_conflict`. | cosmos-pay-deep-dive §C.6; qr-payment §3 rule 4 |
| PLT-021 | When an operation calls a partner, the intent row MUST be written first (pending provider state), then the partner is called with the same idempotency key. | cosmos-pay-deep-dive §C.6 |
| PLT-022 | Every query MUST be scoped to the owning user; a foreign record MUST answer 404, not 403. | cosmos-pay-deep-dive §C.6 "Multi-tenancy" |
| PLT-023 | Rate limits MUST be enforced per route with IETF `RateLimit-*` and `Retry-After` headers. | cosmos-pay-deep-dive §C.6 |
| PLT-024 | Error messages and OpenAPI MUST NOT expose partner or provider names. | cosmos-pay-deep-dive §F.1, §K #8 |
| PLT-025 | The OpenAPI document MUST be generated from code and checked in CI. | cosmos-pay-deep-dive §K #16 |
| PLT-026 | Agent-ready docs (`llms.txt`, OpenAPI, MCP, SKILL.md) SHOULD exist from day one and stay version-synced. | research README §2 item 9; HANDOFF; cosmos-pay-deep-dive §K #15 |

### 5.3 Outbox and outbound webhooks

| ID | Requirement | Source |
|---|---|---|
| PLT-030 | Domain events (`PaymentSucceeded`, `FundsReceived`, `GoalReached`, …) MUST be written to an outbox in the same database transaction as the state change. | PROJECT_PLAN §5 item 2; cosmos-pay-deep-dive §C.5 |
| PLT-031 | A terminal event MUST claim a unique `(eventType, resourceId, settlementEpoch)` row, so it is emitted once even if the state is re-applied. | cosmos-pay-deep-dive §C.5 |
| PLT-032 | Outbound webhook payloads MUST have the shape `{ id, type, createdAt, data }`. | cosmos-pay-deep-dive §C.5 |
| PLT-033 | Outbound webhooks MUST be signed with a header of the form `t=<unixSeconds>,v1=<hex HMAC-SHA256(secret, "${t}.${body}")>` (Stripe-style). | cosmos-pay-deep-dive §C.5; HANDOFF |
| PLT-034 | Delivery MUST retry with jittered backoff (Cosmos Pay: 3 in-process attempts, base 2,000 ms) and a sweeper (every 60 s) MUST re-send undelivered rows. | cosmos-pay-deep-dive §C.5 |
| PLT-035 | Webhook destinations MUST pass an SSRF guard (blocked hostnames / private ranges). | cosmos-pay-deep-dive §C.5 |
| PLT-036 | In the MVP the rules engine MUST subscribe to domain events and emit **suggestions only**; it MUST NOT execute intents. | PROJECT_PLAN §5 item 2 |
| PLT-037 | **Proposed (not decided):** the signature header name SHOULD be `Takion-Signature`, with `Takion-Event`, `Takion-Event-Id` and `Takion-Delivery` headers. Rationale: mirrors Cosmos Pay (`X-Cosmos-Signature`, `x-cosmos-event`, …); the name is not decided. Outbound webhooks have no external consumer in the MVP (no merchant API), so they serve internal workers and future integrations. | cosmos-pay-deep-dive §C.5 |

### 5.4 Inbound partner webhooks

| ID | Requirement | Source |
|---|---|---|
| PLT-040 | Inbound webhooks MUST be verified with the partner's scheme before parsing (Svix for BlindPay; HMAC `md-webhook-signature` for Manteca). | SPEC-RMP RMP-014 |
| PLT-041 | Inbound events MUST be deduplicated by the partner's stable id (e.g. `svix-id`) and ordered by the resource's `updated_at`; older snapshots are stale. | P05c RESULTS §5 |
| PLT-042 | The partner's resource MUST be re-read as the source of truth when a webhook arrives, with polling fallback. | P05a RESULTS item 5 |

### 5.5 Detection and reconciliation

| ID | Requirement | Source |
|---|---|---|
| PLT-050 | MVP detection MUST work by polling with a Postgres advisory lock so one replica works per tick (Cosmos Pay: 15,000 ms interval). | cosmos-pay-deep-dive §C.2, §K #3 |
| PLT-051 | Solana detection MUST read `getSignaturesForAddress(reference)` and verify like Solana Pay `validateTransfer`. | cosmos-pay-deep-dive §C.2, §D |
| PLT-052 | A periodic reconciliation by `getSignaturesForAddress` MUST run even when a webhook provider is added, because webhooks can miss events. | benchmarks §4.7; research README §2 item 7 |
| PLT-053 | Available, saving and goal balances MUST be projections reconciled against chain and provider state; amounts are integer atomic units. | PROJECT_PLAN §5 item 6 |
| PLT-054 | Every RPC endpoint MUST be checked against the Solana genesis hash before use. | cosmos-pay-deep-dive §C.2 |
| PLT-055 | Reads SHOULD use `confirmed` commitment (finalized adds ~13 s). | cosmos-pay-deep-dive §D "Commitment" |
| PLT-056 | Reconciliation mismatches (amount, asset, missing order) MUST move the intent to `REQUIRES_REVIEW` and never auto-close. | qr-payment §3, §4 |
| PLT-057 | A production RPC provider MUST be used instead of public endpoints. | cosmos-pay-deep-dive §C.2 (README warns), §J item 5 |

### 5.6 Trust boundary

| ID | Requirement | Source |
|---|---|---|
| PLT-060 | The company and backend MUST never hold unilateral, unlimited authority over user funds. | ADR-001 non-negotiable criterion 1 |
| PLT-061 | The backend MUST never store or receive key material (mnemonic, entropy, private keys, vault keys, backup passwords). | recovery-r2-lite §2, §7 |
| PLT-062 | Secrets (partner keys, webhook secrets, fee-payer keys) MUST live only in backend environment/KMS; scripts read env vars by name and never print values. | `odd/tasks/takion-phase1-pocs.md` S2; ADR-002 "Consequences" |

## 6. Data model

### Intent (common columns, Proposed; field ideas from cosmos-pay-deep-dive §C.1)

| Field | Type | Constraint |
|---|---|---|
| `id` | UUID | |
| `type` | enum `Payment`\|`Receive`\|`SavingsDeposit`\|`SavingsWithdraw`\|`RampIn`\|`RampOut`\|`Swap`\|`QrPayment` | PROJECT_PLAN §5 |
| `ownerProfileId` | UUID | tenancy (PLT-022) |
| `state` | enum per type | declared graph |
| `version` | integer | CAS |
| `idempotencyKey` | string | unique per owner |
| `requestHash` | bytes | for 409 conflict check |
| `amountAtomic` | integer | |
| `mint` | base58 | |
| `reference` | base58 | Solana Pay reference key |
| `txSignature` | string | required for success |
| `expiresAt` | timestamp | |
| `createdAt`, `updatedAt` | timestamp | |

### Outbox row (from cosmos-pay-deep-dive §C.5)

| Field | Type | Constraint |
|---|---|---|
| `eventId` | UUID | |
| `eventType` | string | |
| `resourceId` | UUID | |
| `settlementEpoch` | integer | unique with type + resource |
| `payload` | JSON `{id,type,createdAt,data}` | |
| `attempts` | integer | |
| `nextAttemptAt` | timestamp | jittered |
| `deliveredAt` | timestamp nullable | |

## 7. Acceptance criteria

- **AC-PLT-1** Given an intent in `SUCCEEDED`, when any transition is requested, then it is rejected.
- **AC-PLT-2** Given two workers applying the same transition concurrently, when both run, then exactly one succeeds (CAS).
- **AC-PLT-3** Given a POST with `Idempotency-Key: k` and body A, when the same key is sent with body B, then the response is `409 idempotency_conflict`; with body A, the stored response is returned.
- **AC-PLT-4** Given a state change and its event, when the database transaction rolls back, then no outbox row exists.
- **AC-PLT-5** Given an outbound webhook, when the receiver recomputes `HMAC-SHA256(secret, "${t}.${body}")`, then it equals `v1`.
- **AC-PLT-6** Given a webhook delivery failing three times, when the sweeper runs, then the row is retried.
- **AC-PLT-7** Given an intent about to expire, when the chain shows a matching payment, then it becomes `SUCCEEDED` instead of `EXPIRED`.
- **AC-PLT-8** Given a request for another user's intent id, when fetched, then the API answers 404.

## 8. Open questions

| # | Question | Decided by |
|---|---|---|
| Q1 | Backend framework, hosting, RPC provider, observability stack | ADR-008 |
| Q2 | Polling interval and when to add Helius webhooks | ADR-008 |
| Q3 | Who consumes outbound webhooks in the MVP (internal worker only?) | ADR-008 |
| Q4 | License for our code (affects publishing the recovery tool and guard) | ADR-010 |

## 9. Sources

- `docs/plan/PROJECT_PLAN.md` §1, §5, §5b
- `docs/adr/ADR-001-account-architecture.md` "Non-negotiable criteria", "Consequences"
- `docs/design/qr-payment-and-round-up.md` §3
- `docs/research/cosmos-pay-deep-dive.md` §C.1–§C.6, §D, §F.1, §J, §K
- `docs/research/README.md` §2
- `docs/research/benchmarks-and-solana-infra.md` §4.7
- `docs/HANDOFF.md` "Key technical conclusions to carry forward"
- `research/pocs/p05a-pollar/RESULTS.md`, `research/pocs/p05c-blindpay/RESULTS.md`
