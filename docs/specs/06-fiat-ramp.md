# SPEC-RMP: Fiat ramp (add money and withdraw)

| Field | Value |
|---|---|
| Spec ID prefix | `RMP` |
| Status | Feature **Decided** (PROJECT_PLAN §3); partner **Open** (ADR-003 Proposed; decided by P05a/b/c/d). Pollar: **no ARS on Solana** (P05a). BlindPay: docs-level findings (P05c), live probes pending. Manteca, Ripio: not yet tested. |
| Phase | MVP |
| Validated by | P05a Pollar (offline, 58 tests), P05c BlindPay (offline, 59 tests); P05b Manteca and P05d Ripio not started |
| Related specs | [03 Balances](03-home-and-balances.md), [04 QR payments](04-send-receive-and-qr.md), [08 Fees](08-fees-and-sponsorship.md), [09 Signing guard](09-signing-guard-and-session.md), [10 Backend platform](10-backend-platform.md) |

## 1. Purpose

Let a user turn ARS into USDC on their own Solana address ("Add money") and USDC back into ARS in their bank account ("Withdraw"), through a licensed partner that runs KYC. Takion never holds fiat.

## 2. Status and decision context

| Topic | Status | Source |
|---|---|---|
| Add money (ARS → USDC) and withdraw (USDC → ARS) through one licensed partner | Decided | PROJECT_PLAN §3 |
| Stablecoin sandwich; never hold fiat | Decided | HANDOFF "Key technical conclusions"; research README §2 item 8 |
| Ramp behind a neutral adapter with internal states | Decided | PROJECT_PLAN §5 item 5; ADR-003 "Consequences" |
| Partner chosen by real tests, not ease of integration | Decided | PROJECT_PLAN §2 |
| Pollar first integration, limited to routes it supports | Decided (user), but **no Argentine flow on Pollar** | ADR-003 "User decision 2026-11-28", "P05a findings" |
| On/off-ramp partner: Manteca or BlindPay | **Open** | ADR-003 "Provisional direction" |
| Internal ramp state graph (edges) | **Open**: the two POCs implement different graphs (see §11 C1) | `research/pocs/p05a-pollar/src/ramp-states.ts`; `research/pocs/p05c-blindpay/src/ramp-states.ts` |
| AR regulatory posture | **Blocking for production**; needs counsel | `docs/adr/README.md` ADR-009 |

## 3. Scope

In scope: quotes, partner KYC hand-off, payin (ARS in), payout (USDC out), partner webhooks and polling, mapping to internal states, refunds, user-visible status.

Out of scope: holding fiat; Pollar-managed wallets; delivery to or withdrawal from a smart-account PDA (ADR-001 A1 uses a plain address; PDA support unproven, P06); cards.

## 4. Actors

| Actor | Role |
|---|---|
| User | Requests add/withdraw, completes partner KYC, sends the bank transfer, signs off-ramp transactions |
| Ramp partner | Runs KYC, receives/sends ARS, delivers/pulls USDC on Solana |
| Takion backend | Creates quotes and orders with an Idempotency-Key, verifies webhooks, maps states, reconciles with chain |
| Signing guard | Inspects any partner-prepared transaction before the user signs |

## 5. Partner facts that constrain the spec

| Partner | Fact | Level / source |
|---|---|---|
| Pollar | No ARS on Solana: Argentina is Anclap SEP-24 on Stellar; "No ramp provider settles natively on Solana"; "no bridge route is live yet" | L1/L3, P05a RESULTS |
| Pollar | A quote **creates the Pollar user record** | L3, P05a RESULTS |
| Pollar | Forbidden paths: social-login wallet creation, `set_up_wallet` rail wallet, wallet modes other than `EXTERNAL` | L1/L3, P05a RESULTS; ADR-003 |
| BlindPay | ARS payin: one shared collection account, no memo; matched by payer CUIT/CUIL + **exact** whole-peso `sender_amount`; `failed` after 30 min; a late matching deposit revives `failed` → `processing` | L3, P05c RESULTS §3 |
| BlindPay | ARS payin min $10.00, max $100,000, capped by customer limit (KYC Standard: $10k/tx, $50k/day, $100k/month) | L3, P05c RESULTS §1 |
| BlindPay | Quotes: amounts in integer cents; 5-minute `expires_at`; fees `flat_fee`, `partner_fee_amount`, `billing_fee_amount` + spread; binding quotes need a bank account or wallet id | L3, P05c RESULTS §1 |
| BlindPay | Solana payout: `POST /prepare-delegate-solana` returns a base64 tx the user signs **and submits**, then `POST /payouts/solana`; instructions, delegate, fee payer and revocation undocumented | L3/L6, P05c RESULTS §3 |
| BlindPay | Refunds on-chain to sender or `refund_wallet_address`; a `failed` payout does **not** auto-refund | L3, P05c RESULTS §5 and contradictions 4 |
| BlindPay | Webhooks via Svix; `svix-id` stable across retries; no ordering guarantee; event names inconsistent → map by `status` | L3, P05c RESULTS §5 |
| BlindPay | Dev instance: `solana_devnet`, test token USDB, KYC auto-approved, 40 req/min; amounts `66600` → failed, `77700` → refunded | L3, P05c RESULTS |
| Manteca | Ramp-on synthetic with per-user named CVU; ramp-off with `depositAddress`, deposit within 30 min, auto REFUND stage; webhook HMAC-SHA256 over sorted-key JSON in `md-webhook-signature`, 10 retries ≈ 17 h; AR limits ~8M–25M ARS/month | L3 (docs), ADR-003 "Findings" |
| Manteca | Licensed: CNV PSAV No. 21 (Sixalime SAU), PSP 34,533; runs end-user KYC | ADR-003 comparison; benchmarks §5 |

## 6. Requirements

### 6.1 General

| ID | Requirement | Source |
|---|---|---|
| RMP-001 | The app MUST offer "Add money" (ARS → USDC) and "Withdraw" (USDC → ARS). | PROJECT_PLAN §3, §3b plain-language row |
| RMP-002 | Every ramp operation MUST be a `RampIn` or `RampOut` financial intent behind the ramp adapter. | PROJECT_PLAN §5 items 1, 5 |
| RMP-003 | The adapter MUST map each partner's states to exactly these internal states: `QUOTED`, `AWAITING_KYC`, `AWAITING_PAYMENT`, `PROCESSING`, `ONCHAIN_CONFIRMED`, `COMPLETED`, `EXPIRED`, `FAILED`, `REQUIRES_REVIEW`, `REFUND_PENDING`, `REFUNDED`. | PROJECT_PLAN §5 item 5 |
| RMP-004 | Unknown partner statuses or steps MUST map to `REQUIRES_REVIEW`. | P05a and P05c `src/ramp-states.ts` (L2) |
| RMP-005 | Transitions MUST be deny-by-default; duplicates are no-ops; a snapshot older than the last applied `updatedAt`/`updated_at` is stale and ignored. | P05a/P05c RESULTS item 5 (L2); qr-payment §3 rule 3 |
| RMP-006 | `ONCHAIN_CONFIRMED` MUST come only from our own chain read, never from a partner hash alone. | P05a RESULTS item 5 ("Pollar treats a broadcast hash as non-final"); qr-payment §3 rule 1 |
| RMP-007 | Takion MUST NOT hold fiat; the partner runs KYC. | research README §2 item 8; benchmarks §7.3 item 4 |
| RMP-008 | The asset address for ramps MUST be the user's plain Solana address (A1). | ADR-001 "Provisional direction"; ADR-003 acceptance item 3 |
| RMP-009 | The adapter MUST NOT create or use any vendor-custodied wallet; with Pollar, any quote/leg wallet mode other than `EXTERNAL` MUST be refused, and `COSIGN_APPROVAL` maps to `REQUIRES_REVIEW`. | ADR-003; P05a RESULTS "Custody drift" |
| RMP-010 | Partner names MUST NOT appear in user-facing copy; partners are disclosed in legal terms. | cosmos-pay-deep-dive §K #8 |
| RMP-011 | Partner amounts MUST be parsed from exact JSON number text into integer atomic units (no floats); amounts with more precision than the unit allows MUST be rejected. | P05a `src/quote.ts`, P05c `src/quotes.ts` (L2) |
| RMP-012 | A quote's expiry MUST be read from the partner field (`expires_at`, `expiresAt`), never assumed. | P05c RESULTS §1 ("read the field, do not assume") |
| RMP-013 | Partner writes (create quote that creates a user, create order) MUST carry our Idempotency-Key; the row is written first, then the partner is called with the same key. | cosmos-pay-deep-dive §C.6 ("row first in `pending_provider`") |
| RMP-014 | Inbound partner webhooks MUST be authenticated with the partner's scheme before any processing: Svix (`svix-id`, `svix-timestamp`, `svix-signature`, 5-minute tolerance) for BlindPay; HMAC-SHA256 `md-webhook-signature` for Manteca. | P05c RESULTS §5; ADR-003 "Findings" |
| RMP-015 | Webhook bodies MUST be treated as a trigger to read the partner's current resource state (e.g. `GET /v3/ramps/orders/{id}`), with polling (`nextPollAfter`) as fallback. | P05a RESULTS item 5 |
| RMP-016 | Partner secret keys MUST live only in the backend and environment; never in the app, git, chat or logs. | ADR-002 "Consequences"; `odd/tasks/takion-phase1-pocs.md` S2 |

### 6.2 Add money (payin)

| ID | Requirement | Source |
|---|---|---|
| RMP-020 | If the partner matches deposits by payer CUIT/CUIL and exact amount (BlindPay), the app MUST show the exact whole-peso amount and the collection account, and warn that a different amount or a transfer from another holder's account will not be matched. | P05c RESULTS §3; ADR-003 "Provisional direction" ("typos strand funds until manual support") |
| RMP-021 | Payin amounts MUST be whole pesos when the partner requires it (`request_amount_must_be_a_whole_currency_unit`). | P05c RESULTS §1 |
| RMP-022 | The internal state machine MUST allow a BlindPay ARS payin to move from `FAILED` back to processing when a late matching deposit revives it. | P05c RESULTS §3 and contradiction 3 |
| RMP-023 | Payin limits from the partner (min, max, KYC tier) MUST be enforced before quoting and shown to the user. | P05c RESULTS §1 |
| RMP-024 | Delivery MUST land on the user's plain Solana address; the received USDC is detected on-chain and reconciled with the order. | ADR-003 acceptance item 3; PROJECT_PLAN §5 item 6 |

### 6.3 Withdraw (payout)

| ID | Requirement | Source |
|---|---|---|
| RMP-030 | Any partner-prepared transaction (e.g. BlindPay `prepare-delegate-solana`) MUST be decoded and checked by the signing guard before the user signs: only Token / ComputeBudget programs; exactly one approval; authority = owner; source = owner ATA; mint matches; amount ≤ quote; delegate pinned; no unsigned non-owner signers. | P05c RESULTS §3 (`src/inspect-payout-tx.ts`); PROJECT_PLAN §5b item 2 |
| RMP-031 | Delegations (`Approve`) MUST be allowed only inside the flow that requires them, bounded to the quoted amount. | PROJECT_PLAN §5b item 2 (delegations "allowed only in the auto-save setup flow"); see §11 C2 |
| RMP-032 | A `failed` payout MUST NOT be assumed refunded; it goes to support/`REQUIRES_REVIEW` per partner rules. | P05c RESULTS contradiction 4 |
| RMP-033 | With a deposit-address off-ramp (Manteca ramp-off), the user's transfer MUST reach the `depositAddress` within the partner window (30 min). | ADR-003 "Findings" |
| RMP-034 | Round-ups MUST NOT be added to a partner-prepared transaction (`DEFERRED` only). | qr-payment §5b; SPEC-RUP RUP-006 |

## 7. State machine (internal ramp states)

The canonical edge set is **not decided** (§11 C1). The diagram below is the **Proposed** union of the two POC graphs, keeping deny-by-default and adding only the documented BlindPay revival edge.

```mermaid
stateDiagram-v2
    [*] --> QUOTED
    QUOTED --> AWAITING_KYC
    QUOTED --> AWAITING_PAYMENT
    QUOTED --> EXPIRED
    AWAITING_KYC --> AWAITING_PAYMENT
    AWAITING_KYC --> FAILED: KYC rejected
    AWAITING_KYC --> EXPIRED
    AWAITING_PAYMENT --> PROCESSING
    AWAITING_PAYMENT --> EXPIRED
    AWAITING_PAYMENT --> FAILED: e.g. 30-min no match
    PROCESSING --> ONCHAIN_CONFIRMED: our chain read
    PROCESSING --> FAILED
    PROCESSING --> REFUND_PENDING
    ONCHAIN_CONFIRMED --> COMPLETED
    ONCHAIN_CONFIRMED --> REFUND_PENDING
    FAILED --> PROCESSING: BlindPay late matching deposit
    REFUND_PENDING --> REFUNDED
    QUOTED --> REQUIRES_REVIEW
    AWAITING_PAYMENT --> REQUIRES_REVIEW
    PROCESSING --> REQUIRES_REVIEW
    ONCHAIN_CONFIRMED --> REQUIRES_REVIEW
    REFUND_PENDING --> REQUIRES_REVIEW
    COMPLETED --> [*]
    REFUNDED --> [*]
    EXPIRED --> [*]
```

BlindPay status mapping (P05c RESULTS §5, L2 for our code):

| BlindPay | Internal |
|---|---|
| customer `verifying`, `pending_review`, `compliance_request` | `AWAITING_KYC` |
| customer `rejected` | `FAILED` |
| payin `processing`, fiat leg pending | `AWAITING_PAYMENT` |
| payin `processing`/`on_hold`, `tracking_transaction` completed | `PROCESSING` |
| payin `processing`, `tracking_complete.transaction_hash` set | `ONCHAIN_CONFIRMED` |
| payout `processing`/`on_hold` | `PROCESSING` |
| payout `processing`, `tracking_transaction.step = completed` | `ONCHAIN_CONFIRMED` |
| any `tracking_*.step = pending_refund_review` | `REFUND_PENDING` |
| `completed` / `failed` / `refunded` | `COMPLETED` / `FAILED` / `REFUNDED` |
| anything else | `REQUIRES_REVIEW` |
| quote `expires_at` passed before execution (local) | `EXPIRED` |

Pollar order `state` values (`created`, `awaiting_payment`, `processing`, `settling_onchain`, `completed`, `failed`, `refunded`) map in `research/pocs/p05a-pollar/src/ramp-states.ts`; `REFUND_PENDING` has no Pollar equivalent.

## 8. Data model: RampOrder (Proposed)

| Field | Type | Constraint / source |
|---|---|---|
| `intentId` | UUID | |
| `direction` | enum `IN` \| `OUT` | PROJECT_PLAN §5 (`RampIn`, `RampOut`) |
| `partner` | enum | ADR-003 |
| `partnerOrderId`, `partnerQuoteId` | string | |
| `idempotencyKey` | string | RMP-013 |
| `state` | internal ramp state | RMP-003 |
| `partnerStatusRaw` | string | kept for audit and mapping |
| `lastAppliedPartnerUpdatedAt` | timestamp | RMP-005 staleness |
| `appliedEventIds` | set of strings (e.g. `svix-id`) | dedupe, P05c |
| `amountInMinor`, `amountOutMinor` | integer | RMP-011 |
| `fees` | list `{kind, amountMinor, currency}` | flat, partner, billing, spread (P05c) |
| `quoteExpiresAt` | timestamp | RMP-012 |
| `walletAddress` | base58 | plain address (RMP-008) |
| `payerTaxId` | string (CUIT/CUIL) | BlindPay payin rule; PII, see NFR |
| `onchainSignature` | string | RMP-006 |
| `version` | integer | compare-and-swap |

## 9. Error and edge cases

| Case | Behaviour | Source |
|---|---|---|
| ARS transfer with wrong amount or from another CUIT | Not matched; funds "stay with BlindPay"; support case | P05c RESULTS §3 |
| Late matching deposit after `failed` | Revive to processing | P05c RESULTS §3 |
| Duplicate webhook (same `svix-id`) | No-op | P05c RESULTS §5 |
| Out-of-order webhook (older `updated_at`) | Ignored as stale | P05c RESULTS §5 |
| Unknown status/step | `REQUIRES_REVIEW` | P05c/P05a code |
| Pollar credits exhausted | 402 `SDK_CREDITS_INSUFFICIENT` | P05a RESULTS |
| Partner rate limit | 429 with `Retry-After`; honour it | P05a RESULTS |
| Docs' sample webhook signature | Must be rejected (illustrative only) | P05c RESULTS contradiction 2 |

## 10. Acceptance criteria

- **AC-RMP-1** Given a quote for USD 10 and USD 100 in both directions, when it is parsed, then amounts, fees, spread and expiry are stored as integers with the partner's `expires_at`.
- **AC-RMP-2** Given a BlindPay webhook with an invalid Svix signature, when received, then it is rejected before any state change.
- **AC-RMP-3** Given the same webhook delivered twice, when processed, then the state changes once.
- **AC-RMP-4** Given a payin in `FAILED` after 30 minutes, when a matching deposit arrives, then it moves to processing.
- **AC-RMP-5** Given a prepared payout transaction with an extra instruction from an unknown program, when the guard inspects it, then signing is refused.
- **AC-RMP-6** Given a partner status not in the mapping table, when received, then the order goes to `REQUIRES_REVIEW`.
- **AC-RMP-7** Given a partner snapshot reporting a transaction hash, when our chain read has not confirmed it, then the order is not `ONCHAIN_CONFIRMED`.

## 11. Contradictions and open questions

| # | Item | Sources | Decided by |
|---|---|---|---|
| C1 | The two POCs implement **different** internal edge sets: in P05a `REQUIRES_REVIEW` and `FAILED` are terminal except `FAILED → REFUND_*`; in P05c `REQUIRES_REVIEW` can move to any non-initial state, `AWAITING_KYC → QUOTED` exists, and `FAILED` is terminal except the revival edge. | `research/pocs/p05a-pollar/src/ramp-states.ts:79-91`; `research/pocs/p05c-blindpay/src/ramp-states.ts` `EDGES` | ADR-003 or `TakionPay-Community-Server` domain module design (ADR-011) |
| C2 | PROJECT_PLAN §5b allows `Approve` "only in the auto-save setup flow", but the BlindPay off-ramp is a per-quote delegation the user must sign. | PROJECT_PLAN §5b; P05c RESULTS §3 | Signing guard policy per intent type (SPEC-SGD) |
| C3 | ADR-003 index row still says "QR via Manteca or Ripio; ramps via Manteca or BlindPay" while the user decision names Pollar first; P05a shows Pollar cannot do AR. | `docs/adr/README.md`; ADR-003 | ADR-003 revision |
| C4 | Plan §5 ramp states (11) do not include Manteca refund states `REFUND_IN_PARTNER_BALANCE`, `REFUND_WITHDRAWING` used for QR. | PROJECT_PLAN §5; qr-payment §5b | ADR-003 after P05b |
| Q1 | Manteca or BlindPay for on/off-ramp (UX, real quotes) | ADR-003; live P05b/P05c probes |
| Q2 | Exact BlindPay payout tx instructions, delegate, revocation | BlindPay in writing (P05c RESULTS open questions 1–2) |
| Q3 | Unmatched ARS deposit SLA and return path | BlindPay (P05c open question 8) |
| Q4 | Regulatory posture: partner-operated vs own PSAV | ADR-009, counsel |
| Q5 | Pollar webhooks live? signature scheme? | Pollar (P05a questions) |

## 12. Sources

- `docs/plan/PROJECT_PLAN.md` §2, §3, §5, §5b
- `docs/adr/ADR-003-fiat-ramp-partner.md` (all sections)
- `docs/adr/ADR-001-account-architecture.md` "Provisional direction"
- `research/pocs/p05a-pollar/RESULTS.md`, `README.md`, `src/ramp-states.ts`
- `research/pocs/p05c-blindpay/RESULTS.md`, `README.md`, `src/ramp-states.ts`
- `docs/research/cosmos-pay-deep-dive.md` §C.5, §C.6, §K
- `docs/research/benchmarks-and-solana-infra.md` §5, §7.3
