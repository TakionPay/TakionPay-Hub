## Project docs (read first)

Takion is a consumer payments + savings app for Argentina on Solana, currently in the research and proof-of-concept phase. Before any task, read in this order:

1. `README.md`: what Takion is, current status, repository map, how to run each POC, secrets rules.
2. `CONTEXT.md`: domain glossary. Use its terms; do not drift to synonyms it lists as avoided.
3. `docs/plan/PROJECT_PLAN.md` and `docs/ARCHITECTURE.md`: vision, MVP scope, target architecture (Decided / Proposed / Open).
4. `docs/specs/`: functional specs with stable requirement IDs and acceptance criteria. Cite IDs in issues, commits and tests.
5. `docs/adr/` and `docs/design/`: decisions and designs the specs derive from.
6. `docs/reference/`: code reference for each POC under `research/pocs/`.
7. `odd/tasks/`: active feature logbooks.

Never read or print the repo-root `.env`. Live partner calls are run by the user, not by agents.

## Agent skills

### Issue tracker

Issues are tracked in GitHub Issues for TakionPay/TakionPay-Hub via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Default vocabulary: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one root `CONTEXT.md` plus `docs/adr/`. See `docs/agents/domain.md`.
