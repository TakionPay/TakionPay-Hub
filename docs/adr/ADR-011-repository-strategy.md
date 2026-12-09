# ADR-011 — Repository strategy: one repository per tool (polyrepo), with drift guards

- Status: **Accepted** (strategy, organisation name and naming convention: user decisions 2026-12-05); the repository map is **Proposed**
- Date: 2026-12-05
- Supersedes: the single-repository layout in `docs/plan/PROJECT_PLAN.md` §5b "Repository layout" (`apps/*`, `packages/*`)
- Review trigger: a second team joins, or drift guards fail twice in a quarter (see "Consequences")

## Context

Takion is not limited to the MVP. The vision includes several independently consumable tools besides the consumer app: a payments server, a public SDK, an MCP server for AI agents, an agent skill, an offline recovery tool and, later, on-chain programs and a developer platform. There is no fixed deadline, so the structure should be the right one from the start rather than the fastest.

The main reference, Cosmos Pay, is a TypeScript polyrepo: 12 public repositories (developer platform, JS SDK, wallet, community server, MCP, skill, Stellar Snap, app bridge, app runtime, Arc contract, summary, `.github`) plus private ones (`docs/research/cosmos-pay-deep-dive.md` §A).

The same research records what that structure cost Cosmos Pay when nothing forced repositories to move together (`cosmos-pay-deep-dive.md` §J items 7 and 9):

- the skill was pinned to SDK 2.3 while the SDK was at 2.5;
- the MCP install command pointed to an unpublished package;
- wallet versions disagreed across site (v1.8.0), extension (1.23.1) and repository (1.25.0).

Their best mitigation was a generated OpenAPI document gated in CI (`cosmos-pay-deep-dive.md` §B.1, "API contract"), but it only protected the server repository.

The Takion API will be **public for third-party developers** (user decision 2026-12-05), as Cosmos Pay's is: businesses integrate with API keys through the SDK, the MCP server or plain HTTP. This does not change the MVP: `PROJECT_PLAN.md` §3 keeps the merchant API out of MVP scope, and the plan's Cosmos Pay row already leaves "room for merchant services later". It does change how the server is built from the start (see "Request path and the developer platform").

## Decision

1. **One repository per tool** (polyrepo), following Cosmos Pay's split by product surface.
2. **Shared code lives in versioned library repositories**, never copied between repositories.
3. **Drift guards are part of the decision, not an afterthought** (next section). A repository is not created without them.

## Drift guards (mandatory)

| # | Guard | What it prevents |
|---|---|---|
| G1 | **Contract first.** The server's OpenAPI document is generated from code, gated in CI (fails on diff), and published as a versioned artifact on every server release. | Hand-written, diverging API descriptions |
| G2 | **Generated SDK.** The SDK's transport and types are generated from the published OpenAPI version it declares; hand-written code sits on top. | SDK types drifting from the API |
| G3 | **Automated upgrade PRs.** Every consumer repository runs an update bot (Renovate or Dependabot) on internal packages; a new upstream release opens a PR in each consumer within a day. | Consumers silently lagging (the Cosmos Pay skill pinned to 2.3) |
| G4 | **Contract tests in consumers.** SDK CI runs against the declared OpenAPI version and a mock server; MCP CI runs its tools against the SDK; the skill's examples are type-checked against the latest SDK. | Breaking changes discovered by users |
| G5 | **Version parity for security code.** The signing guard library (`takionpay-solana`) is used by the wallet and the server; both must run the same minor version. Server CI and wallet release checks fail when their versions differ. | App and backend validating transactions with different rules |
| G6 | **Reusable CI workflows** in the organisation's `.github` repository (lint, test, build, semver release, publish to npm/Docker); each repository calls them with a few lines. | Copy-pasted, diverging pipelines |
| G7 | **Semver + Conventional Commits + generated changelogs** in every published repository. | Unclear upgrade impact |
| G8 | **Compatibility matrix** maintained in the hub repository: which server, SDK, MCP, skill and wallet versions work together. | Unknown supported combinations |
| G9 | **Every repository has an `AGENTS.md`** that links to the hub's `CONTEXT.md`, specs and ADRs, and states its own scope. | Agents and contributors losing the shared vocabulary |

## Naming

- GitHub organisation: **TakionPay** (user decision 2026-12-05). npm scope: `@takionpay/*` (subject to availability).
- Main product repositories: `TakionPay-<Tool>`, capitalised (for example `TakionPay-MCP`), like Cosmos Pay's `CosmosPay-Wallet` and `CosmosPay-MCP`.
- Internal libraries: lowercase `takionpay-<name>`, like Cosmos Pay's `cosmos-app-bridge`.

## Separation review: what gets its own repository

A piece gets its own repository only when at least one holds: it has **two or more consumers** in different repositories, it has its **own release or audit cycle**, or it must be **verifiable on its own**. Otherwise it is a module inside the repository that uses it, with its boundary enforced by lint rules, and it is extracted when a second consumer appears.

| Piece | Consumers | Own cycle / verifiable alone | Verdict |
|---|---|---|---|
| Server (API + worker) | Wallet, SDK (over HTTP) | Own deploys | **Separate**: `TakionPay-Community-Server` |
| Domain (intents, state machines, invariants) | Server only; the wallet and SDK see states through the OpenAPI contract, not through this code | No | **Module inside `TakionPay-Community-Server`** (`src/domain`, pure, no framework imports, enforced by lint). Extract to `takionpay-domain` when a second consumer exists |
| Solana (transaction builders, verifiers, signing guard) | Wallet **and** Server (`PROJECT_PLAN.md` §5b item 2) | Security code that should be auditable | **Separate library**: `takionpay-solana`, with version parity G5 |
| Recover tool | End users, with no dependency on Takion | Must be verifiable, buildable and forkable alone (`PROJECT_PLAN.md` §2b "Recover funds even if our company disappears") | **Separate**: `TakionPay-Recover` |
| Keys and backup format (BIP-39, SLIP-10 derivation, backup file v1, from P16 `core/`) | Wallet **and** Recover (P16: `app` imports `@takion/p16-core`; `recover` imports `core/src/backup`) | Format specification | **Inside `TakionPay-Recover`**, published from there as `@takionpay/keys`; the wallet depends on that package. Keeping the format and its reference decoder in one repository means a forked recover tool builds from a single repository. Independent test vectors (not produced by this code) stay mandatory |

## Repository map (Proposed)

Mapping from the previous single-repository layout (`PROJECT_PLAN.md` §5b "Repository layout") and the Cosmos Pay equivalent:

| Repository | Contents | Replaces | Cosmos Pay equivalent | Visibility (license per ADR-010) |
|---|---|---|---|---|
| `TakionPay-Hub` (this repository, renamed) | Research, plan, ADRs, specs, glossary, compatibility matrix, POCs | — | `cosmos-pay-summary` (partly) | Public |
| `TakionPay-Community-Server` | Payments API and worker (two processes, one codebase): intents, domain module, ramp and venue adapters, sponsorship policy, reconciliation, webhook outbox; publishes the OpenAPI document | `apps/api`, `apps/worker`, `packages/domain`, `packages/adapters` | `CosmosPay-Community-Server` | Open (ADR-010) |
| `TakionPay-Wallet` | Expo app (iOS + Android) | `apps/mobile` | `CosmosPay-Wallet` | Open (ADR-010) |
| `TakionPay-Recover` | Offline recovery tool (from P16 `recover/`) and the `@takionpay/keys` package (from P16 `core/`) | — | (inside their wallet) | Public |
| `TakionPay-SDK` | TypeScript SDK generated from OpenAPI (G2) | — | `CosmosJS_SDK` | Public |
| `TakionPay-MCP` | MCP server for AI agents, built on the SDK | — | `CosmosPay-MCP` | Public |
| `TakionPay-Skill` | Agent skill (`SKILL.md` and references) | — | `CosmosPay-Skill` | Public |
| `TakionPay-Programs` | On-chain programs, e.g. the Phase 2 leash program (ADR-007) | — | `cosmos-pay-arc` | Public; audits pinned to commits |
| `takionpay-solana` | `@solana/kit` transaction builders, verifiers and the **signing guard** | `packages/solana` | (inside their server and wallet) | Public, for auditability |
| `.github` | Organisation profile, reusable workflows (G6), community health files | — | `.github` | Public |
| `TakionPay-Developer-Platform` | Developer dashboard (organisations, API keys, webhooks, request logs), developer docs and hosted checkout pages; part of the MVP (ADR-012) | — | `CosmosPay-Developer-Platform` | Open (ADR-010) |

Created when needed, not up front: `TakionPay-Programs` (Phase 2), `takionpay-domain` (only on a second consumer).

## Request path and the developer platform (Proposed)

Taken from the Cosmos Pay server, SDK and wallet READMEs the user shared on 2026-12-05:

1. **No client request depends on the developer platform.** The wallet, the SDK, the MCP server and third-party integrations call an API gateway, and the gateway calls `TakionPay-Community-Server`. The developer platform issues keys and shows data; it calls the server's admin routes, never the other way round. If it is down, nobody can create a key, but payments keep working. Cosmos Pay learned this the hard way: sign-in used to pass through their platform and failed with it.
2. **The server is multi-tenant from day one.** Every record is scoped to the tenant that the gateway authenticated, even while the wallet is the only tenant. Retrofitting tenancy after a public launch means a data migration and a security review of every query.
3. **The key decides the network.** A development key reaches devnet and a production key reaches mainnet, as with Cosmos Pay's `dv_`/`prod_` keys. Records read by id follow the key's network.
4. **The server trusts only the gateway** (ADR-012: APISIX in the hosted deployment; a single-tenant self-hosted instance uses one environment key instead). It never sees raw API keys. It accepts identity headers only when they come from the gateway, and the gateway strips any copy a client sends.
5. **Partner adapters are switchable modules inside the server**, like Cosmos Pay's native plugins (BlindPay, Manteca, El Dorado). A partner that is not enabled has no routes and no jobs, and core code never imports one. This fits item 4 of "Open questions".
6. **The public contract is stable.** Error codes are machine-readable and never renamed once published. Scopes are declared per route in the OpenAPI document (G1). The SDK ships a server entry point and a browser entry point, has zero runtime dependencies, and includes agent-readable docs (`llms.txt`) in the package (G9).

Not adopted for now: Cosmos Pay's app bridge (`cosmos-app-bridge`, an iframe `postMessage` bridge for third-party apps embedded in their dashboard). Takion has no embedded apps planned.

## Alternatives

| Alternative | Why not chosen |
|---|---|
| Single monorepo (`apps/*`, `packages/*`, the previous plan layout) | Soft boundaries between packages; mixing public and private code needs extra tooling; the user's vision is separate tools like Cosmos Pay |
| Hybrid: one platform monorepo (server + domain + SDK + MCP + skill) plus separate wallet, recover and programs repositories | Proposed during the 2026-12-05 discussion to keep tightly coupled pieces in one PR; the user chose one repository per tool. G1–G5 cover the coupling risk instead |
| Polyrepo without drift guards (Cosmos Pay as observed) | Reproduces the recorded drift (skill on SDK 2.3, unpublished MCP package, three wallet versions) |

## Consequences

- A change that crosses repositories ships in order: library release → automated upgrade PRs (G3) → consumer releases. Contract tests (G4) catch breaking changes before merge.
- The signing guard is a release-coordinated library (G5); a guard fix is not done until wallet and server both run it.
- More repositories means more setup. G6 (reusable workflows) and a repository template keep each new repository at a few lines of CI.
- With one developer today, the "small team per repository" benefit does not exist yet; the decision pays off as tools and contributors grow.

## Open questions

1. **Organisation setup.** The organisation **TakionPay** exists on GitHub (2026-12-08); the hub was transferred and renamed to `TakionPay/TakionPay-Hub` the same day. Created on 2026-12-08: `TakionPay-Community-Server` (AGPL-3.0), `TakionPay-Wallet`, `TakionPay-Developer-Platform`, `TakionPay-SDK`, `TakionPay-MCP` and `TakionPay-Skill` (names reserved, built on the SDK later), `.github`. `TakionPay-Recover` and `takionpay-solana` are created when their code is extracted from P16.
2. **Package scope** `@takionpay/*` on npm, subject to availability.
3. **Licenses** per repository: ADR-010.
4. **Ramp/venue adapters** and the **domain module** stay inside `TakionPay-Community-Server` until a second consumer needs them.
5. **API gateway.** Resolved by ADR-012: Apache APISIX from day one, Better Auth for developer accounts.
6. **Tenancy model and scopes**: organisation vs account as the tenant, the list of key scopes, and how wallet users map to tenants. This needs its own ADR before `TakionPay-Community-Server` stores its first record.

## Sources

- `docs/research/cosmos-pay-deep-dive.md` §A (repository map), §B.1 (API contract), §B.4 (SDK, MCP, skill), §J items 7 and 9 (version and docs drift), §K #15–#16 (agent-ready docs, CI-gated OpenAPI)
- `docs/plan/PROJECT_PLAN.md` §5b item 2 (signing guard runs in app and backend), §5b "Repository layout" (previous layout)
- Cosmos Pay READMEs shared by the user on 2026-12-05: `CosmosPay-Community-Server` ("No request depends on the developer platform", APISIX gate, native plugins, error envelope), `CosmosJS_SDK` (two entry points, `llms/` docs), `CosmosPay-Wallet`, `cosmos-app-bridge`, `CosmosPay-Arc`, `CosmosPay-Developer-Platform`
- User decisions, 2026-12-05: "por herramientas como cosmopay"; "publico para developers de terceros"; "TakionPay es el nombre de la organizacion que los contendra y tambien el principal de los repos como TakionPay-MCP"; separation of server, domain, solana and recover reviewed on request; external advice from a senior engineer shared by the user the same day (PR ownership per repository, library projects with clear boundaries, mixed public/private repositories, reusable CI workflows).
