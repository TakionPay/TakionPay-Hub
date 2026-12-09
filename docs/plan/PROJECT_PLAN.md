# Takion — project plan (consumer payments + savings for LATAM on Solana)

Last updated: 2026-11-28. Status: **planning; account architecture open until POCs report**.
Decisions live in `docs/adr/`. Research lives in `docs/research/`.

## 1. Vision

A mobile-first consumer fintech for LATAM that joins two pillars of **equal weight**:

1. **Everyday wallet (payments)**: balance, send, receive, QR, swaps, local fiat in and out.
2. **Savings with yield**: flexible savings with variable yield, personal goals, gamification.

Web3 stays invisible: no seed phrase in the normal path, no gas, no network or token jargon. The balance is USDC on Solana, shown in local currency.

Inspirations, in order:

| # | Product | What we adopt | What we do not adopt |
|---|---|---|---|
| 1 | **Cosmos Pay** | Modular payments infrastructure: payment intents with a deny-by-default state machine, rails behind neutral adapters (plugins), idempotency, durable webhook outbox, self-custodial wallet posture, transfers, QR, swaps, separation of responsibilities, room for merchant services later, provider-neutral copy, agent-ready docs | 36-network multichain, hand-rolled Solana stack, payer-pays-gas, checkout that shows network/memo, Authentik self-hosting (APISIX adopted by ADR-012) |
| 2 | **Vaquita** | Savings experience: personal goals, gamification (streaks, rewards), brand identity and mascot, DeFi complexity hidden, "principal is never at risk from our own mechanics" | Its exact pooled-penalty mechanic (payout depends on withdrawal order), Stellar stack |

Evidence: `docs/research/cosmos-pay-deep-dive.md` §K, `docs/research/benchmarks-and-solana-infra.md` §2 and §7.

## 2. Decided

| Date | Decision | Source |
|---|---|---|
| 2026-11-28 | First corridor: Argentina | User |
| 2026-11-28 | Platform: native Expo (iOS + Android) | User |
| 2026-11-28 | Payments **and** savings are both MVP pillars; advanced automation and AI agents come later | User (supersedes "payments first, savings later") |
| 2026-11-28 | Para is the **provisional** signing provider, subject to POCs P02/P09 | User, ADR-002 |
| 2026-11-28 | The account architecture stays **open** until the comparison and POCs finish | User, ADR-001 |
| 2026-11-28 | Ramp partner chosen by real tests among Pollar, Manteca and BlindPay, not by ease of integration | User, ADR-003 |
| 2026-11-28 | Wallet: **R2 Lite** is the candidate architecture; Para (R1) stays the fast fallback until P16 | User, ADR-004 |
| 2026-11-28 | Recovery: **12 words and encrypted backup file from the MVP** | User, ADR-004 |
| 2026-11-28 | Pollar limited to routes it actually supports; ARS operations through alternative providers | User, ADR-003 |
| 2026-11-28 | Signing guard and idle auto-lock; transparent fee breakdown before confirming | User, §5b |
| 2026-11-28 | Evidence hierarchy adopted (`docs/research/README.md`) | User |
| 2026-11-29 | Project name: **Takion** | User |

## 2b. Long-term differentiation (goals beyond the MVP)

| Area | Goal |
|---|---|
| Recovery | Recover funds even if our company disappears |
| Savings | Integrated DeFi yield, goals and fund availability |
| Payments | Spend the available balance without managing tokens or gas |
| Automation | Savings rules and recurring payments with limited permissions |
| Providers | Replace providers without rebuilding the app |
| Transparency | Show costs, net yield and real risks |
| Security | Independent transaction validation before signing |
| UX/UI | Hide technical complexity without taking control away from the user |
| Portability | No irreversible dependency on our infrastructure |
| Reliability | Reconciliation, operation tracking and recovery from failures |

## 3. MVP scope

In scope:

- Onboarding with a familiar login, mandatory recovery setup before the first send (Vaquita/Pollar rule: "until one method exists the wallet signs nothing but its own setup").
- Home: total balance in ARS (with source and time of the rate), split into **available** and **saving**.
- Add money (ARS → USDC) and withdraw (USDC → ARS) through one licensed partner.
- Send and receive USDC between users (alias or contact), Solana Pay QR to pay and to charge.
- Flexible savings: deposit into and withdraw from one or two allowlisted yield venues (candidates: Jupiter Lend USDC Earn, Kamino curated USDC). Yield is shown as "variable, not guaranteed".
- Goals as labels over the saving balance (not segregated on-chain in the MVP).
- **Round-up on payments** (see §4): the only bridge feature in the MVP, because it needs no delegation.
- Sponsored fees and token-account rent (Kora v3 self-hosted with a locked policy, or the vendor's sponsorship).

Out of scope for the MVP: recurring auto-save, auto-save on receive, AI agents, rebalancing, swaps beyond USDC↔USDT if needed, cards. The public third-party API is in the MVP (ADR-012).

## 3b. Savings experience (Vaquita reference, integral to the MVP)

Savings is not a settings screen; it is half of the product. MVP elements:

| Element | MVP behaviour |
|---|---|
| Flexible yield | Deposit and withdraw any time; yield shown as "variable, not guaranteed", with the rate's date and source |
| Goals | Name, target, optional date, progress bar; goals are labels over the saving balance |
| Progress | Visible on Home and per goal; celebrate milestones (25/50/75/100%) |
| Gamification | Streaks for saving weeks and simple milestones; no money-based penalties in the MVP |
| Visual identity and mascot | **Our own** brand and mascot. Vaquita is a reference for the role a mascot plays (warmth, guidance, progress), not for its art, name or look |
| Plain language | "Add money", "Save", "Your savings grow with a variable rate", never "deposit to vault", "APY" without explanation, "PDA" |
| Honesty | USDC is not a bank deposit in dollars; yield can change; withdrawals can pause briefly when the venue is fully used (Jupiter Lend utilization) |

Not in the MVP: Vaquita's pooled early-withdrawal penalty (payout depends on withdrawal order, `docs/research/benchmarks-and-solana-infra.md` §2.2). If commitment terms come later, use epoch snapshots or index-based accrual.

## 4. Bridge features between the two pillars

| Feature | How it works | Needs delegation? | Phase |
|---|---|---|---|
| **Round-up on payments** | When the user pays, the same transaction adds a second transfer of the round-up into their savings position. The user signs the payment anyway, so no standing permission is needed. | No | MVP |
| **Rewards into savings** | Promotions or cashback are paid straight into the saving balance, not the available one. | No (we send to the user) | MVP+ |
| **Goals linked to purchases** | A goal ("new phone, 300 USD") shows progress and, when reached, offers a one-tap move from saving to available plus the payment. | No | MVP+ |
| **Smart balances** | One balance with two buckets. If a payment exceeds available, the app offers to withdraw the gap from savings in the same flow (user signs once). | No | MVP+ |
| **Auto-save on receive** | When money arrives, a rule moves X% into savings. MVP+: suggestion with one tap. Later: standing permission with a cap per period. | Later, yes | Phase 2 |
| **Recurring auto-save** | Weekly amount into savings without the user signing each time. | Yes | Phase 2 |
| **AI agent** | Proposes savings plans; a deterministic validator and on-chain limits decide what runs. | Yes (scoped roles) | Phase 3+ |

Key finding: **automation does not by itself require a smart account.** A conventional wallet can grant a capped recurring delegation through the Solana Foundation Subscriptions program (`De1egAFM…`, Cantina-audited), as Sprouts does with its "leash" (`docs/research/benchmarks-and-solana-infra.md` §1.3). A smart account (Swig, Squads) adds richer roles, authority rotation and agent scopes. This changes how much weight "automation" should carry in ADR-001.

## 5. Architecture seams (so Phase 2 does not need a rewrite)

1. **Financial intents** as the core domain (Cosmos Pay pattern): `Payment`, `Receive`, `SavingsDeposit`, `SavingsWithdraw`, `RampIn`, `RampOut`, `Swap`. Each has a deny-by-default state machine. Intents can be **composite** (payment + round-up in one transaction).
2. **Domain events** (`PaymentSucceeded`, `FundsReceived`, `GoalReached`) published from the outbox. A **rules engine** subscribes to them; in the MVP it only emits suggestions. In Phase 2 the same rules emit intents that run under a delegation.
3. **Account adapter** that exposes the account kind and its capabilities (`ed25519` vs `smart-account`, `delegate-policy`, `rotate-authority`, `independent-recovery`) instead of hiding them behind one `signTransaction()`.
4. **Savings venue adapter** with an allowlist, concentration caps and a "withdrawal may pause at 100% utilization" state.
5. **Ramp adapter** with internal states mapped to each provider (`QUOTED`, `AWAITING_KYC`, `AWAITING_PAYMENT`, `PROCESSING`, `ONCHAIN_CONFIRMED`, `COMPLETED`, `EXPIRED`, `FAILED`, `REQUIRES_REVIEW`, `REFUND_PENDING`, `REFUNDED`).
6. **Ledger projections, not a second ledger**: available, saving and goals are projections reconciled against chain and provider state. Amounts are integer atomic units.

### 5b. Trust features adopted from the competitive report

From `docs/research/cosmos-pay-competitive-report.es.md` (checked against code; see its errata header):

1. **Fee breakdown before signing**: every confirmation shows network fee (sponsored or not), partner spread/fee, our fee and the final ARS amount, with the quote's expiry.
2. **Signing guard** (Solana version of Cosmos Pay's `assertSafeToSign`). It decodes every transaction before the user signs and checks, per flow (intent type):
   - allowed Solana programs;
   - expected recipients and token mints;
   - account-close instructions (`CloseAccount`) and where rent goes;
   - delegations and authority changes (`Approve`, `SetAuthority`), allowed only in the auto-save setup flow;
   - unexpected fees (priority fee caps, fee payer, extra transfers);
   - extra instructions unrelated to the operation;
   - amounts bounded by the confirmed quote;
   - simulation with expected balance deltas per account.
   Simulation is an extra layer, not a guarantee. The guard is a pure module in `packages/solana` (now the `takionpay-solana` library, ADR-011) with its own tests, and runs both in the app and in the backend.
3. **Idle auto-lock** of the vault session.
4. **Plain naming** of recovery material ("recovery words", "backup file"), never "private key" or "seed" in normal flows.

Repository layout: **superseded by [ADR-011](../adr/ADR-011-repository-strategy.md)** (one repository per tool). The original single-repository proposal is kept below for history; ADR-011 maps each folder to its repository (`apps/mobile` → `TakionPay-Wallet`; `apps/api` + `apps/worker` + `packages/domain` + `packages/adapters` → `TakionPay-Community-Server`; `packages/solana` → `takionpay-solana`).

```text
apps/mobile        Expo app
apps/api           HTTP API (intents, ramp, sponsorship policy)
apps/worker        reconciliation, outbox, later the rules scheduler
packages/domain    intents, state machines, invariants (pure)
packages/solana    @solana/kit transaction builders and verifiers
packages/adapters  account, ramp, savings venue (only the chosen ones)
research/pocs      isolated POCs, never imported by apps
```

## 6. POCs that decide the open ADRs

| ID | Question | Decides |
|---|---|---|
| P02 | Para on Expo: Solana signing, recovery on a second device, export or exit path | ADR-002, ADR-004 |
| P05a/b/c/d | Pollar / Manteca / BlindPay / Ripio: ARS in and out for USDC on Solana, QR 3.0 (Manteca, Ripio), KYC flow, real quote, settlement time, just-in-time QR funding | ADR-003 |
| P06 | Can the chosen ramp deliver to and withdraw from a smart-account asset address (PDA)? | ADR-001 |
| P07 | Deposit and withdraw on the chosen yield venue from (a) a conventional wallet and (b) a Swig PDA | ADR-001, ADR-005 |
| P03 | Para as an authority of a Swig smart account, signing from Expo | ADR-001 |
| P08 | Subscriptions recurring delegation on a conventional wallet: allowed pull works, over-cap and wrong destination fail | ADR-001 (automation without smart account) |
| P09 | Exit with our backend off and Para unavailable | ADR-004 |
| P10 | Fee sponsorship: user with no SOL completes payment, round-up and savings deposit; abuse is rejected | ADR-006 |
| P16 | R1 (Para) vs R2 (Cosmos Pay-style) vs R2 Lite (local wallet + backup file): funds and DeFi position recovery, biometric change, lost device, backend gone, Phantom/Solflare compatibility, Seeker — `docs/design/recovery-r2-lite.md` §9 | ADR-004 |
| P14 | Round-up composite transaction fits the size limit with sponsorship and the yield venue's deposit | MVP round-up |

Order: P05 (fiat is the hardest dependency) and P02 in parallel → P07 → P14/P10 → P03/P06/P08 → ADR-001 decision.

## 7. Next steps

1. Run P05 a/b/c (request sandbox access from Manteca and BlindPay; check Pollar for Argentina on Solana).
2. Run P02 (Para Expo) and P07 (yield venue from a conventional wallet).
3. Phase 1 POCs are tracked in `odd/tasks/takion-phase1-pocs.md`.
