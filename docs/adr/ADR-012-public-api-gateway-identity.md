# ADR-012 — Public API, gateway and identity

- Status: **Accepted** (open items listed below)
- Date: 2026-12-08
- Supersedes: ADR-011 open question 5; the "APISIX/Authentik self-hosting" entry in `PROJECT_PLAN.md` §1 "What we do not adopt" (for APISIX only)

## Context

The user decided that Takion's payments API is public for third-party developers (2026-12-05) and that it is part of the MVP, because there is no deadline and the goal is to build the foundations right from the start (2026-12-08). The user also decided that the payments server is **self-hostable under an open-source license**, which is why the repository is named `TakionPay-Community-Server`.

Cosmos Pay runs Apache APISIX (`key-auth`) in front of its NestJS server, Authentik for OIDC, and Better Auth on its developer platform. We checked why before copying it:

- All its main repositories are public, but `CosmosPay-Community-Server`, `CosmosPay-Wallet` and `CosmosPay-Developer-Platform` have no license file (GitHub license API returns 404 on 2026-12-08); only some building blocks such as `Stellar-Snap` (MIT) are licensed. Their server is therefore not self-hostable by others.
- "Community" there is also the name of a pricing plan: the shared public key used by their open-source wallet pays the `community` plan commission (65 bps), which APISIX injects as a header (`CosmosPay-Community-Server` README, "The shared public API key").
- Their split into a payments API and a developer platform exists so that payments keep working when the platform is down. ADR-011 "Request path" item 1 already adopts that rule.

The landscape research (`docs/research/api-gateway-identity-landscape.md`, 2026-12-08) recommended no gateway for the MVP. The user chose APISIX from day one so that ADR-011 item 4 ("the server never sees raw API keys") holds literally in the hosted deployment.

## Decision

1. **The public third-party API is in the MVP.** `PROJECT_PLAN.md` §3 no longer lists the merchant API as out of scope.
2. **Apache APISIX sits in front of `TakionPay-Community-Server` from day one** in the hosted deployment, with these limits:
   - Only the plugins we need: `key-auth` with `hide_credentials: true`, `limit-count`, `proxy-rewrite`. Each extra plugin needs a reason in this ADR, because most APISIX CVEs from 2025-06 to 2026-11 are in authentication plugins (`jwt-auth`, `forward-auth`, `openid-connect`; research §Gateways).
   - The Admin API is never public. Preferred: standalone mode (configuration file in git, no etcd, Admin API disabled). See open item 1.
   - The server port accepts traffic only from the gateway's private network and checks a shared gateway secret (or mTLS). The gateway strips any identity header a client sends.
   - Cloudflare stays in front of APISIX for TLS, WAF and per-IP limits.
3. **The server depends on one identity object, never on a credential.** A single resolver builds an immutable `RequestIdentity` (`tenantId`, `network`, `scopes`, `keyId`); controllers and services never read `Authorization` or key headers. The resolver is chosen by configuration:
   - `AUTH_MODE=gateway` (hosted Takion, default): reads the identity headers APISIX injects and verifies the gateway secret. The server never sees a raw key.
   - `AUTH_MODE=env-key` (single-tenant self-hosting): compares the request key with one hashed key from the environment in constant time and assigns the `default` tenant. No gateway or Redis required.
4. **Multi-tenant always.** Every record carries a tenant; a single-tenant instance is the `default` tenant. No `if (multiTenant)` branches in business code.
5. **The core stays free of SaaS concerns.** Plans, quotas, billing, organisations, human users and key issuance live in `TakionPay-Developer-Platform`. The server knows `Tenant` and `RequestIdentity` only.
6. **Developer accounts use Better Auth** (MIT library) in the developer platform's own Postgres, with email-verified account linking. WorkOS AuthKit is the managed fallback. Self-hosted identity servers (Authentik, Keycloak, Zitadel, Ory) are not adopted: each is one more critical service to patch, and the research found recent critical advisories in all of them. Wallet users do not use this identity: they authenticate with their own keys (ADR-004).
7. **Licenses** (input to ADR-010): `TakionPay-Community-Server` under **AGPL-3.0**; `TakionPay-SDK` and examples under **MIT or Apache-2.0**, so integrating the SDK does not bind third parties to the AGPL. A contributor license agreement is required from the first external contribution, to keep dual licensing possible.

## Alternatives

| Alternative | Why not chosen |
|---|---|
| No gateway; API keys validated in an isolated server module (research recommendation) | Keeps fewer services, but the server would see raw keys and ADR-011 item 4 would have to be rewritten. The user preferred the literal rule from day one |
| APISIX in traditional mode (etcd + Admin API) | Adds etcd and an admin key that "can rewrite every route" (Cosmos Pay README). Kept only as the fallback for open item 1 |
| Kong OSS, KrakenD CE, Tyk OSS, Traefik Proxy, Envoy Gateway | Open-source Kong releases stop at 3.9.x; API keys are Enterprise-only in KrakenD; Tyk needs Redis and has an `ee/` folder; Traefik's API management is Traefik Hub; Envoy Gateway targets Kubernetes (research §Gateways) |
| Authentik or Keycloak for developer accounts | One more service to run and patch; recent critical advisories (research §Identity) |
| A closed server with a free hosted tier (Cosmos Pay's model) | The user wants a self-hostable, licensed server |

## Consequences

- One more component to operate and patch from day one: APISIX releases and advisories must be tracked (G3, Renovate).
- Self-hosters get a single container with `AUTH_MODE=env-key`; the hosted SaaS runs `AUTH_MODE=gateway`. Both modes need contract tests.
- Ramp partners (BlindPay, Manteca) require their own contracts and KYB: self-hosters must bring their own partner credentials or run without ramps.

## Open items

1. **How the developer platform creates consumers** with APISIX in standalone mode (regenerate and reload the configuration file from a key-minting job) versus traditional mode with the Admin API on a private network only. Decide before the first developer key is issued.
2. **Tenancy model and scopes**: ADR-011 open question 6, still needed before the server stores its first record.
3. **Key prefixes** (`tk_test_`/`tk_live_` or similar) and whether one instance serves both networks per request.
4. ADR-010 must record the licenses in decision 7 for every repository.
5. Questions for Cosmos Pay (research §Open questions): why APISIX over in-server keys, traditional or standalone mode, why API pods hold the admin key.

## Sources

- `docs/research/api-gateway-identity-landscape.md` (2026-12-08): licenses, CVE counts, plugin and mode details, sources S1–S40
- `docs/research/cosmos-pay-deep-dive.md` §B (API keys `dv_`/`prod_` minted into APISIX consumers, line 164), §K #7
- GitHub API, 2026-12-08: `gh repo list CosmosPay`, `repos/CosmosPay/<repo>/license`; organisation profile README ("Open source building blocks"); `CosmosPay-Community-Server` README ("The shared public API key", wallet keys under plan `community`)
- GitHub license API, 2026-12-08: `btcpayserver/btcpayserver` MIT, `juspay/hyperswitch` Apache-2.0 (references for self-hostable payment servers)
- User decisions: "publico para developers de terceros" (2026-12-05); "estoy haciendo bien las bases desde el inicio y no hay una restriccion de tiempo o fecha, asi q si lo incluiria ... en el MVP"; "creo que iremos por la licencia AGPL"; "lo llamaremos a TakionPay-Community-Server para q sea mas explcito"; "iremos con APISIX desde el primer dia" (2026-12-08)
