# Takion architecture

Target MVP architecture as decided or proposed so far, the trust boundaries, the key user flows, and the POC architectures. There is no production code yet; this document describes intent, and every statement points to the plan, ADR or design note that owns it.

Status markers used throughout:

| Marker | Meaning |
|---|---|
| **Decided** | Listed in `docs/plan/PROJECT_PLAN.md` §2 "Decided", or an ADR marked Accepted |
| **Proposed** | Written direction in an ADR or design note that a POC still has to confirm |
| **Open** | No direction yet; the named ADR / POC decides it |

Vocabulary follows [`CONTEXT.md`](../CONTEXT.md). Code-level detail for the POCs: [`docs/reference/README.md`](reference/README.md). Product specs: [`docs/specs/README.md`](specs/README.md).

---

## 1. Decision status at a glance

| Area | Status | What | Owner |
|---|---|---|---|
| Corridor | **Decided** | Argentina first | Plan §2 |
| Platform | **Decided** | Native Expo (iOS + Android) | Plan §2 |
| Scope | **Decided** | Payments and savings are equal MVP pillars; automation and AI agents later | Plan §2 |
| Ledger unit | **Proposed** (converged research recommendation) | USDC on Solana, shown in ARS; Solana only | `docs/research/README.md` §2 items 1; `docs/HANDOFF.md` |
| Wallet / recovery | **Decided as candidate** | R2 Lite (local BIP-39 wallet, biometric-bound vault key, user-held backup file); 12 words and encrypted backup file ship in the MVP. Para (R1) is the fallback. ADR-004 becomes Accepted only after P16 passes | Plan §2; ADR-004 "User decision 2026-11-28" |
| Signing provider | **Accepted provisionally** (Para), but see note | Para, conditional on P02/P09 (blocked: no API key). Superseded in practice by the R2 Lite candidate; ADR-002 not yet updated | ADR-002; `odd/tasks/takion-phase1-pocs.md` T5 |
| Alternative signer | **Proposed** | MWA / Seed Vault for Solana Mobile users (Android) | ADR-002 "Alternative signer" |
| Account architecture | **Proposed** | A1 (conventional wallet) for MVP, A3 (payments wallet + separate Swig savings account) as evolution; no A2 unless P06 + P07 pass | ADR-001 "Provisional direction" |
| Ramp partner(s) | **Proposed / Open** | Split by operation: QR via Manteca (just-in-time) or Ripio; ramps via Manteca or BlindPay. Pollar is the first integration but has no Argentine flow on Solana | ADR-003; P05a/P05c results |
| Yield venue | **Open** | Candidates Jupiter Lend USDC Earn, Kamino curated USDC; prefer transferable receipt tokens | ADR-005 (Pending, P07); Plan §3 |
| Fee sponsorship | **Open** | Kora v3 self-hosted with locked policy vs vendor sponsorship | ADR-006 (Pending, P10) |
| Backend, RPC, storage, observability | **Open** | Research recommends Postgres-only infra for MVP, polling then Helius webhooks + reconciliation | ADR-008 (Pending); `docs/research/README.md` §2 items 6–7 |
| Automation permissions | **Proposed** (Phase 2) | Subscriptions program + own leash on A1; Swig only for agents | ADR-007 (P08) |
| Regulatory posture | **Open, blocking for production** | Partner-operated vs own PSAV; needs counsel | ADR-009 |
| License | **Open** | Own code license | ADR-010 |
| Signing guard, idle auto-lock, fee breakdown | **Decided** | Trust features | Plan §2 (row "Signing guard and idle auto-lock..."), §5b |
| Evidence hierarchy | **Decided** | Levels 1–6 | Plan §2; `docs/research/README.md` |

---

## 2. System overview (target MVP)

```mermaid
flowchart LR
  subgraph Device["User device (trust: user)"]
    App["Expo app<br/>TakionPay-Wallet"]
    Vault["Vault + VaultKey<br/>(expo-secure-store, biometric per use)"]
    Guard1["Signing guard"]
    App --- Vault
    App --- Guard1
  end
  subgraph Backend["Takion backend (trust: Takion, never holds user keys)"]
    API["HTTP API<br/>TakionPay-Community-Server: intents, ramp, sponsorship policy"]
    Worker["Worker<br/>TakionPay-Community-Server: reconciliation, outbox"]
    DB[("Postgres<br/>(proposed)")]
    Guard2["Signing guard"]
    Sponsor["Fee payer / Kora<br/>(Open: ADR-006)"]
    API --- DB
    Worker --- DB
    API --- Guard2
    API --- Sponsor
  end
  subgraph Partners["Partners (trust: licensed third parties)"]
    Ramp["Ramp partner(s)<br/>Manteca / BlindPay / Ripio / Pollar"]
    Venue["Savings venue<br/>Jupiter Lend / Kamino (Open: ADR-005)"]
  end
  Chain[("Solana")]
  Profile["Social login<br/>(profile only)"]

  App -- "intents (Idempotency-Key)" --> API
  App -- "signed tx (user key)" --> Chain
  Sponsor -- "fee-payer co-signature" --> Chain
  API -- "quotes, orders" --> Ramp
  Ramp -- "webhooks" --> API
  Ramp -- "USDC" --> Chain
  Chain --- Venue
  Worker -- "reads chain state" --> Chain
  Worker -- "outbox webhooks / domain events" --> API
  App --- Profile
```

Components and repositories. **Decided:** one repository per tool with mandatory drift guards ([ADR-011](adr/ADR-011-repository-strategy.md)); the repository map itself is **Proposed**. It replaces the earlier single-repository layout (`apps/*`, `packages/*`) in `docs/plan/PROJECT_PLAN.md` §5b.

| Repository | Responsibility | Was (old layout) | Status |
|---|---|---|---|
| `TakionPay-Hub` (this repo) | Research, plan, ADRs, specs, glossary, compatibility matrix, POCs (`research/pocs`, never imported by other repos) | — | Exists (as `HyNuwa/takion` until moved to the TakionPay organisation) |
| `TakionPay-Wallet` | Expo app: onboarding, recovery setup, Home (total / available / saving), send, receive, QR, add money, withdraw, savings, goals | `apps/mobile` | Proposed |
| `TakionPay-Community-Server` | HTTP API (intents, ramp, sponsorship policy) and worker (reconciliation, outbox, later the rules scheduler); pure domain module (intents, state machines, invariants); ramp and venue adapters; publishes the OpenAPI document | `apps/api`, `apps/worker`, `packages/domain`, `packages/adapters` | Proposed |
| `takionpay-solana` | `@solana/kit` transaction builders and verifiers; home of the signing guard (same minor version in wallet and server, ADR-011 G5) | `packages/solana` | Proposed |
| `TakionPay-Recover` | Offline recovery tool, verifiable on its own, plus the `@takionpay/keys` package (BIP-39, derivation, backup file v1) used by the wallet | P16 `recover/` and `core/` | Proposed |
| `TakionPay-SDK`, `TakionPay-MCP`, `TakionPay-Skill` | SDK generated from OpenAPI, MCP server, agent skill | — | Proposed |
| `TakionPay-Programs` | On-chain programs (Phase 2) | — | Proposed, later |
| `TakionPay-Developer-Platform` | Developer dashboard (API keys, webhooks, logs), docs, hosted checkout. The API is public for third-party developers (user decision 2026-12-05) in the MVP (ADR-012); no client request goes through this platform (ADR-011 "Request path") | — | Proposed, MVP |

Library direction: `@solana/kit` + Solana Pay reference keys, not a hand-rolled Solana stack (`docs/research/README.md` §2 item 2). Load the `solana-dev` skill before Solana code (`docs/HANDOFF.md`).

---

## 3. Architecture seams

From `docs/plan/PROJECT_PLAN.md` §5 (all **Proposed**; designed so Phase 2 does not need a rewrite).

### 3.1 Financial intents

Core domain objects: `Payment`, `Receive`, `SavingsDeposit`, `SavingsWithdraw`, `RampIn`, `RampOut`, `Swap`. Each has a deny-by-default state machine; intents can be composite (payment + round-up in one transaction).

Rules (`docs/design/qr-payment-and-round-up.md` §3):

1. Success states always need on-chain evidence (signature + balance delta), never only a webhook.
2. `MERCHANT_SETTLED` needs the partner's settled status **and** reconciliation of Takion's order ID.
3. Transitions are compare-and-swap; duplicate or out-of-order partner webhooks are no-ops.
4. One idempotency key per intent; a replay with a different payload returns 409.

### 3.2 Payment-intent state machine (QR payment)

`docs/design/qr-payment-and-round-up.md` §3 (**Proposed**; provider rows confirmed by P05/P14):

```mermaid
stateDiagram-v2
  [*] --> DRAFT
  DRAFT --> QUOTED
  QUOTED --> AWAITING_SIGNATURE
  AWAITING_SIGNATURE --> QUOTE_EXPIRED
  AWAITING_SIGNATURE --> SUBMITTED
  SUBMITTED --> FAILED
  SUBMITTED --> ONCHAIN_CONFIRMED
  ONCHAIN_CONFIRMED --> MERCHANT_SETTLED
  ONCHAIN_CONFIRMED --> MERCHANT_FAILED
  ONCHAIN_CONFIRMED --> REQUIRES_REVIEW: timeout, mismatch
  MERCHANT_FAILED --> REFUND_PENDING
  REFUND_PENDING --> REFUNDED
```

Round-up leg: `NONE | INCLUDED (same tx) | DEFERRED (separate tx after ONCHAIN_CONFIRMED)`, then `INCLUDED/DEFERRED → SAVED → KEPT | REVERSED`. With Manteca, refunds may need `REFUND_IN_PARTNER_BALANCE → REFUND_WITHDRAWING → REFUNDED` (design §5b).

### 3.3 Ramp adapter and internal ramp states

Internal states (`docs/plan/PROJECT_PLAN.md` §5 item 5): `QUOTED`, `AWAITING_KYC`, `AWAITING_PAYMENT`, `PROCESSING`, `ONCHAIN_CONFIRMED`, `COMPLETED`, `EXPIRED`, `FAILED`, `REQUIRES_REVIEW`, `REFUND_PENDING`, `REFUNDED`. Each partner's statuses map onto them; unknown values go to `REQUIRES_REVIEW`. Prototyped and tested offline in `research/pocs/p05a-pollar/src/ramp-states.ts` and `research/pocs/p05c-blindpay/src/ramp-states.ts`.

Partner-specific facts that shape the adapter:

| Fact | Consequence | Source |
|---|---|---|
| BlindPay `failed` ARS payin is revived to `processing` by a late matching deposit | `FAILED → PROCESSING` edge is allowed for that rail | `research/pocs/p05c-blindpay/RESULTS.md` §3, Contradictions 3 |
| BlindPay webhook event names are inconsistent | Map from `status`, not event name | same, Contradictions 1 |
| Pollar treats a broadcast hash as non-final | `ONCHAIN_CONFIRMED` only from Takion's own chain read | `research/pocs/p05a-pollar/RESULTS.md` item 5 |
| Pollar `COSIGN_APPROVAL` | Maps to `REQUIRES_REVIEW` | same, "Custody drift" |

### 3.4 Account adapter

Exposes the account kind and capabilities (`ed25519` vs `smart-account`, `delegate-policy`, `rotate-authority`, `independent-recovery`) instead of one `signTransaction()` (Plan §5 item 3). Signer kinds named in ADR-002: `para-mpc`, `mwa-external`. **Open**: the signer kind name for the R2 Lite local key is not defined in any document yet.

### 3.5 Savings venue adapter

Allowlist, concentration caps, and a "withdrawal may pause at 100% utilization" state (Plan §5 item 4). Venues that mint a fungible receipt token to the user's ATA are preferred for recovery and automation (ADR-004 "P09 extension"; ADR-007 "Venue constraint"). Venue choice: **Open** (ADR-005, P07).

### 3.6 Domain events, outbox and rules engine

Domain events (`PaymentSucceeded`, `FundsReceived`, `GoalReached`) are published from a durable outbox; outgoing webhooks are signed Stripe-style `t=,v1=` HMAC. A rules engine subscribes; in the MVP it only emits suggestions, in Phase 2 it emits intents under a delegation (Plan §5 item 2; `docs/research/README.md` §2 item 6).

### 3.7 Ledger projections

Available, saving and goals are projections reconciled against chain and provider state, not a second ledger. Amounts are integer atomic units (Plan §5 item 6). Payment detection: polling for MVP, then Helius webhooks + periodic reconciliation (`docs/research/README.md` §2 item 7) — **Proposed**, final infra in ADR-008.

### 3.8 Signing guard

**Decided** as a feature (Plan §2), design **Proposed** (Plan §5b item 2). A pure module in the `takionpay-solana` library (formerly `packages/solana`, ADR-011) with its own tests, run in both the app and the backend. It decodes every transaction before the user signs and checks, per intent type:

1. allowed Solana programs;
2. expected recipients and token mints;
3. account-close instructions (`CloseAccount`) and where rent goes;
4. delegations and authority changes (`Approve`, `SetAuthority`), allowed only in the auto-save setup flow;
5. unexpected fees (priority fee caps, fee payer, extra transfers);
6. extra instructions unrelated to the operation;
7. amounts bounded by the confirmed quote;
8. simulation with expected balance deltas per account (an extra layer, not a guarantee).

Prototype: `research/pocs/p05c-blindpay/src/inspect-payout-tx.ts` flags non Token/ComputeBudget programs, any token instruction other than one approval, authority ≠ owner, source ≠ owner ATA, mint mismatch, amount > quote, unexpected delegate, unsigned non-owner signers (`research/pocs/p05c-blindpay/RESULTS.md` §3).

### 3.9 Fee sponsorship

**Decided** that fees and token-account rent are sponsored (Plan §3 in-scope list); **Open** how (ADR-006, P10). Constraints from research: Kora v3.0.0 has breaking changes and audit coverage only through `8c592591`; run `free` or `fixed` pricing with fee-payer outflow flags off, narrow `allowed_programs`/`allowed_tokens`, low `max_allowed_lamports`, backend-only auth, KMS/Keychain signer, pin and diff against the audited commit; ATA rent is the main cost (`docs/research/benchmarks-and-solana-infra.md` §4.1, §7.3 item 2). MWA users sign with `signTransactions` so the fee payer can co-sign (ADR-002).

---

## 4. Trust boundaries and custody model

### 4.1 Non-negotiable criteria (ADR-001)

1. Takion and its backend never hold unilateral, unlimited authority over user funds.
2. Recovery is tested before real money (ADR-004).
3. The ramp partner can deliver to and withdraw from the asset address (P05/P06).
4. The yield venue accepts deposits and withdrawals from the asset address (P07).

### 4.2 Who holds what

| Party | Holds | Never holds | Source |
|---|---|---|---|
| User device | Recovery-word entropy in the vault (AES-256-GCM) under a VaultKey in Keystore/Keychain, biometric-bound per use | — | `docs/design/recovery-r2-lite.md` §4 |
| User (offline) | 12 words and/or the backup file + backup password | — | same §4–§5 |
| Takion backend | Intents, partner references, sponsorship fee-payer key (Open: ADR-006) | User keys, key material, fiat | ADR-001 criterion 1; `docs/research/README.md` §2 item 8 |
| Social login | Profile only: name, contacts, goals, preferences, partner KYC references | Any key material or fund authority | `docs/design/recovery-r2-lite.md` §7 |
| Ramp partner | Fiat, KYC; transiently USDC during an order | Standing authority over the wallet (one BlindPay delegation per quote, amount-bounded) | ADR-003; `research/pocs/p05c-blindpay/RESULTS.md` §3 |
| Manteca (QR) | Custodial balance for seconds under just-in-time funding; possibly refunds | — | ADR-003 "Custody consequence" |
| Pollar | Nothing of the user's: only `EXTERNAL` mode; Pollar-managed and rail wallets forbidden | — | `research/pocs/p05a-pollar/RESULTS.md` "Custody drift" |
| Para (R1 fallback only) | MPC shares (by default both on Para infrastructure) | — | ADR-004 "Can Para produce..." |

### 4.3 Recovery model (R2 Lite, candidate)

```text
12 words (entropy, 128 bits)
 ├─ device vault: AES-256-GCM(entropy) under VaultKey (random 32 bytes, AAD = header)
 │    └─ VaultKey lives only in expo-secure-store, biometric-bound, per use
 └─ backup file: AES-256-GCM(entropy) under scrypt(backup password, salt), AAD = header
```

(`docs/design/recovery-r2-lite.md` §4.) Exit material is standard (BIP-39, path `m/44'/501'/0'/0'`), so Phantom, Solflare or `solana-keygen` restore without Takion; the open-source `recover.html` / `r2lite-recover` opens the backup file offline (§6).

Rules: no send until the backup file is saved (password confirmed once) or the 12 words are confirmed (§8); at least two recovery methods, one not a passkey; support staff never gain spending authority through recovery (ADR-004 "Product rules").

ADR-004 scenarios that must all have observed results before real funds: new phone; phone + email lost; Para unavailable; Takion backend off; fee sponsor down (user can still exit, possibly paying the fee).

---

## 5. Key flows

Steps cite their source. Where a flow depends on an open choice, the alternatives are named.

### 5.1 Onboarding and recovery setup (R2 Lite)

1. Familiar login (Google / Apple / email) creates the **profile** only (Plan §3; `docs/design/recovery-r2-lite.md` §7).
2. App generates 12 words on device with `expo-crypto` randomness and derives account 0 at `m/44'/501'/0'/0'` (design §2–§3).
3. App seals the entropy into the vault under a fresh VaultKey stored in `expo-secure-store` with `requireAuthentication` (biometric prompt) (design §3–§4).
4. User sets a backup password; app writes **backup file v1** (scrypt N=2^17, r=8, p=1 + AES-256-GCM, AAD = canonical header, `addressCheck`) and opens the share sheet to save it to Files / iCloud Drive / Google Drive (design §5; Plan §3).
5. Alternatively or additionally, user confirms the 12 words (P16 asks for 3 random positions) (`research/pocs/p16-r2-lite/RESULTS.md` deviation 6).
6. Until step 4 or 5 is done, the wallet signs nothing but its own setup ("recovery-before-money"; Plan §3; design §8).
7. Seeker users may instead connect their Seed Vault wallet via MWA; recovery is then owned by their wallet (ADR-002).

```mermaid
sequenceDiagram
  actor U as User
  participant A as App
  participant S as SecureStore (Keystore/Keychain)
  participant F as Files / Drive
  U->>A: Sign in (profile only)
  A->>A: Generate 12 words, derive address
  A->>S: Store VaultKey (biometric)
  A->>A: Seal vault (AES-GCM)
  U->>A: Choose backup password
  A->>F: Share backup file v1
  U->>A: "Yes, I saved it" / confirm 3 words
  A->>A: Unlock Send
```

### 5.2 Add money (RampIn, ARS → USDC)

Partner **Open** (ADR-003: Manteca or BlindPay; Pollar has no ARS on Solana).

BlindPay shape (`research/pocs/p05c-blindpay/RESULTS.md` §1, §3):

1. User's Solana address is registered as a blockchain wallet (`is_account_abstraction: true`).
2. Backend requests a binding payin quote with `payment_method: "transfers"` and the payer's CUIT/CUIL (5-minute expiry, integer cents, whole pesos).
3. App shows the fee breakdown and the exact ARS amount to transfer to the shared collection account (no memo).
4. User transfers from their bank; BlindPay matches by CUIT + exact amount within 30 minutes (late matches revive `failed`).
5. BlindPay sends USDC on-chain; webhook (Svix, deduped by `svix-id`) moves the intent through `AWAITING_PAYMENT → PROCESSING → ONCHAIN_CONFIRMED → COMPLETED`; `ONCHAIN_CONFIRMED` is confirmed by Takion's own chain read.

Manteca shape (ADR-003): per-user named CVU, ramp-on synthetic, Solana withdrawal. ADR-003 notes Manteca's named CVU is friendlier than BlindPay's exact-amount matching, where typos strand funds until manual support.

### 5.3 Withdraw (RampOut, USDC → ARS)

BlindPay shape (`research/pocs/p05c-blindpay/RESULTS.md` §3):

1. Backend gets a binding payout quote (`bank_account_id`, 5 minutes).
2. Backend calls `POST /prepare-delegate-solana {owner_address, quote_id}` and receives a base64 transaction.
3. **Signing guard** decodes it (instructions, delegate, fee payer are undocumented) and rejects anything outside one bounded approval.
4. User approves with biometrics; app signs **and submits** the transaction.
5. Backend calls `POST /payouts/solana` with the signature; BlindPay pulls and pays ARS. Any round-up is `DEFERRED`.

Manteca shape (ADR-003): ramp-off synthetic, deposit to a `depositAddress` within 30 minutes, automatic REFUND stage on failure.

### 5.4 Send and receive (USDC between users)

Scope: by alias or contact, Solana Pay QR to pay and to charge (Plan §3). Steps derivable from the seams:

1. App creates a `Payment` intent with an idempotency key.
2. Transaction built with `@solana/kit`, fee payer sponsored (ADR-006 Open).
3. Signing guard checks recipient, mint and amount; fee breakdown shown.
4. User approves (one biometric prompt = one VaultKey read; design §2 item 4).
5. Worker confirms on chain; `PaymentSucceeded` / `FundsReceived` published from the outbox.

**Open**: alias/contact resolution and receive detail are not specified in any document; see `docs/specs/README.md`.

### 5.5 QR pay (Argentine QR 3.0)

`docs/design/qr-payment-and-round-up.md`; partner **Proposed**: Manteca with just-in-time funding, Ripio Sell-and-Pay as alternative if it supports Solana.

```mermaid
sequenceDiagram
  actor U as User
  participant A as App
  participant B as Takion backend
  participant M as Manteca
  participant C as Solana
  U->>A: Scan QR
  A->>B: Create QrPaymentIntent
  B->>M: payment-lock (raw QR, against USDC)
  M-->>B: Locked amount
  B-->>A: Quote + fee breakdown
  U->>A: Approve (biometric)
  A->>C: Funding tx: USDC to Manteca + round-up to savings venue
  C-->>B: Deposit confirmed (chain read)
  B->>M: Execute QR payment (debits partner balance)
  M-->>B: Webhook: merchant settled / failed
  B-->>A: MERCHANT_SETTLED or REFUND path
```

1. Quote expires before signing → rebuild quote, never auto-sign at a new rate.
2. Not enough for payment + round-up → drop the round-up first.
3. On-chain failure → payment `FAILED`, round-up `NONE`, safe retry with fresh blockhash.
4. Merchant payment fails and refund arrives → payment `REFUNDED`, round-up default `KEPT` with one-tap undo.
5. Refund in different asset/amount → `REQUIRES_REVIEW`.

Open questions for P05b (ADR-003 item 7): static vs per-deposit address, multi-instruction deposits credited, lock TTL, refund destination.

### 5.6 Save and withdraw savings

1. `SavingsDeposit` / `SavingsWithdraw` intent; user signs each (Plan §3, ADR-001 "Savings types").
2. Deposit into the allowlisted venue; the receipt token lands in the user's ATA.
3. Withdrawal may pause at 100% utilization; the app shows that state (Plan §3b, §5 item 4).
4. Goals are labels over the saving balance; reaching one offers a one-tap move to available (MVP+, Plan §4).

Venue **Open** (ADR-005, P07).

### 5.7 Round-up

1. When the user pays, the same transaction adds a transfer of the round-up into their savings position (`INCLUDED`) (Plan §4).
2. If the partner requires a transaction signed as-is (BlindPay) or rejects the shape, use `DEFERRED`: a second transaction after `ONCHAIN_CONFIRMED`; MWA users batch deferred round-ups into the next signed action (design §5; ADR-002).
3. Size must stay under 1,232 bytes with fee payer, payment and venue deposit (address lookup tables if needed) — P14.

### 5.8 Restore

1. **Biometric change or screen lock removed**: VaultKey read returns `null` → "Confirm it's you" → restore (design §8).
2. **Lost device**: new device imports the backup file + password, or types the 12 words.
3. App re-seals under a new VaultKey; the old vault is replaced only after the new seal is read back (P16 correction B1; `odd/tasks/takion-phase1-pocs.md` L8–L9).
4. **Takion gone**: open `recover.html` offline or run `r2lite-recover`; or import the words in Phantom/Solflare; or `solana-keygen pubkey 'prompt://?key=0/0'` (`research/pocs/p16-r2-lite/README.md`).
5. **Savings position with Takion gone**: import words in a standard wallet and redeem the receipt token (design §9 row 3; not built in P16).

---

## 6. Phase 2+ (not MVP)

| Capability | Direction | Status | Source |
|---|---|---|---|
| Recurring auto-save, auto-save on receive, daily batched round-ups | Subscriptions program delegation + own leash program on A1; X% enforced off-chain | Proposed | ADR-007 |
| Leash requirements | Squads multisig + timelock upgrade authority, per-user caps, recent blockhash (no durable nonces), collectability check, mutation-tested guards, external audit, pinned Subscriptions version | Proposed | ADR-007 "Requirements" |
| AI agents, authority rotation, segregated savings | Swig smart account (A3) | Proposed | ADR-001, ADR-007 |
| Agent-ready docs (`llms.txt`, OpenAPI, MCP, SKILL.md) | From day one | Proposed (research) | `docs/research/README.md` §2 item 9 |

---

## 7. POC architectures

High level only; module-level detail is in [`docs/reference/README.md`](reference/README.md).

### 7.1 P05a Pollar (`research/pocs/p05a-pollar/`)

```mermaid
flowchart LR
  Env["env.ts<br/>(names only)"] --> SA["server-api.ts<br/>Server API v3 fetch"]
  SA --> Probes["scripts/probe-capabilities.ts<br/>scripts/probe-quotes.ts (gated)"]
  Q["quote.ts<br/>atomic units, forbidden wallet modes"]
  RS["ramp-states.ts<br/>order state → internal ramp state"]
  ES["external-signer.ts<br/>@solana/kit keypair as ramp signing handler + WalletAdapter"]
  T["test/ (58 offline)"] --> Q & RS & ES & Env
```

Finding: Pollar can sign with Takion's own signer (`EXTERNAL` mode, any v0-signing key including R2 Lite), but offers no ARS flow on Solana (`research/pocs/p05a-pollar/RESULTS.md`).

### 7.2 P05c BlindPay (`research/pocs/p05c-blindpay/`)

```mermaid
flowchart LR
  C["client.ts<br/>refuses writes unless allowed"] --> S["scripts/*<br/>probe-capabilities, probe-quotes,<br/>probe-delegation-tx, sandbox-writes"]
  G["sandbox-gate.ts<br/>flag + development instance"] --> S
  QS["quotes.ts<br/>exact JSON → bigint"]
  RS["ramp-states.ts<br/>status → internal state, dedupe, ordering"]
  W["webhook.ts<br/>Svix verification"]
  I["inspect-payout-tx.ts<br/>signing-guard checks"] --> IT["scripts/inspect-tx.ts"]
  T["test/ (59 offline)"] --> C & QS & RS & W & I & G
```

### 7.3 P16 R2 Lite (`research/pocs/p16-r2-lite/`)

```mermaid
flowchart TB
  subgraph core["core/ (@takion/p16-core)"]
    m["mnemonic"] --> d["derive (SLIP-0010)"]
    v["vault"]
    b["backup v1 + canonical"]
    s["solana (devnet transfer)"]
    r["random (injected)"]
    bn["bench (scrypt)"]
  end
  subgraph recover["recover/"]
    html["dist/recover.html<br/>CSP default-src 'none'"]
    cli["dist/recover-cli.mjs"]
  end
  subgraph app["app/ (Expo SDK 58)"]
    sc["screens.tsx<br/>Welcome, Create, Backup, Home,<br/>Send, Restore, RevealWords, Bench"]
    vs["vaultStore.ts<br/>expo-secure-store requireAuthentication"]
    io["backupIO.ts"]
  end
  core -->|"file:../core"| app
  core -->|"bundled at build"| recover
```

State: automated layers pass (core 69 tests, recover 6, app tsc + `expo-doctor` 20/20); device and manual rows pending; Android build blocked by disk space (`research/pocs/p16-r2-lite/RESULTS.md`; `odd/tasks/takion-phase1-pocs.md` L12).

---

## 8. Open questions that change this architecture

| Question | Decides | POC / ADR |
|---|---|---|
| Does R2 Lite pass on a real device (biometric invalidation, per-op prompt, Hermes scrypt ≤ ~1 s, Phantom/Solflare address match)? | Wallet and recovery model | P16 → ADR-004 |
| Can Para export and exit without Takion and Para? | Whether R1 remains a viable fallback | P02, P09 → ADR-002, ADR-004 |
| Which partner per operation (ramp in, ramp out, QR)? | Ramp adapters to build | P05a–d → ADR-003 |
| Can ramps and venues use a PDA? | A2 viability | P06, P07 → ADR-001 |
| Which yield venue? | Savings venue adapter | P07 → ADR-005 |
| Kora vs vendor sponsorship; abuse rejection | Fee payer design | P10 → ADR-006 |
| Does payment + round-up + venue deposit fit one transaction? | `INCLUDED` vs `DEFERRED` round-up default | P14 |
| Backend, RPC, storage, observability | Infra | ADR-008 |
| Partner-operated vs own PSAV | Production launch | ADR-009 (counsel) |

POC order from the plan: P05 and P02 in parallel → P07 → P14/P10 → P03/P06/P08 → ADR-001 decision (`docs/plan/PROJECT_PLAN.md` §6).
