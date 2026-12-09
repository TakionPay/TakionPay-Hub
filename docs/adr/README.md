# Architecture decision records

Each ADR states the context, the criteria, the alternatives, the evidence with dates, and what POC result would change it. Rejected options stay in the file with their reason, so nobody repeats an experiment without new evidence.

| ADR | Question | Status |
|---|---|---|
| [ADR-001](ADR-001-account-architecture.md) | Conventional wallet, smart account, or both? | Proposed (A1 now, A3 as evolution) |
| [ADR-002](ADR-002-signing-provider.md) | Signing provider | Accepted provisionally: Para |
| [ADR-003](ADR-003-fiat-ramp-partner.md) | Fiat partners for Argentina, split by operation | Proposed: QR via Manteca (just-in-time) or Ripio; ramps via Manteca or BlindPay |
| [ADR-004](ADR-004-recovery.md) | Independent recovery | Blocking for real funds; open between R1 (Para), R2 (Cosmos Pay-inspired) and R2 Lite |

| ADR-005 | Yield venue and asset allowlist | Pending (P07) |
| ADR-006 | Fee sponsorship: Kora v3 vs vendor | Pending (P10) |
| [ADR-007](ADR-007-automation-permissions.md) | Automation permissions | Proposed: Subscriptions + own leash on A1; Swig for agents |
| ADR-008 | Backend, RPC, storage, observability | Pending |
| ADR-009 | AR regulatory posture and distribution | Blocking for production; needs counsel |
| ADR-010 | License for our own code | Pending; ADR-012 sets AGPL-3.0 for the server and MIT/Apache-2.0 for the SDK |
| [ADR-011](ADR-011-repository-strategy.md) | Repository strategy | Accepted: one repository per tool (polyrepo) with drift guards; repository map Proposed |
| [ADR-012](ADR-012-public-api-gateway-identity.md) | Public API, gateway and developer identity | Accepted: public API in the MVP, APISIX from day one, Better Auth, AGPL server |

Design notes: [QR payment and round-up](../design/qr-payment-and-round-up.md).
