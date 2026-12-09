# API gateway and developer identity landscape for the Takion public API

Research date: 2026-12-08. Scope: which API gateway (if any) should sit in front of `TakionPay-Server` (NestJS + Postgres) when its API opens to third-party developers, and which identity provider should hold developer accounts on a future developer dashboard. Inputs: ADR-011 "Request path and the developer platform (Proposed)" and open questions 5–6; `cosmos-pay-deep-dive.md` §K #7.

Evidence labels (same as `benchmarks-and-solana-infra.md`):

| Label | Meaning |
|---|---|
| **[C]** | Confirmed from a primary source: repository LICENSE/README/releases via the GitHub API, official docs, official pricing pages, NVD or GitHub Security Advisories |
| **[CC]** | Company claim on its own page, not independently verifiable |
| **[I]** | Inference: my reasoning from confirmed facts |
| **[U]** | Unverified: could not be checked from a primary source |

Source IDs like (S12) refer to the Sources list at the end. All sources were accessed on 2026-12-08. Prices, release numbers and advisory counts change often.

---

## Summary and recommendation

1. **No dedicated gateway for the MVP.** Put Cloudflare (proxy, TLS, WAF, IP rate limiting) in front, and implement API-key authentication as a small, isolated "edge auth" module inside `TakionPay-Server`: keys hashed in Postgres, a prefix that decides the network (`dv_`/`prod_`-style), tenant and scopes resolved from the key record, per-key rate limits in Postgres (as Cosmos Pay already does) [I]. Reasons: every self-hosted gateway adds a stateful runtime to patch (APISIX shipped 35 NVD CVEs between 2025-06 and 2026-11, S13), the cheap managed options either lack per-consumer keys on non-Enterprise plans (Cloudflare, S21, S22) or are documented by their vendor as unsuitable for authorization (AWS, S23), and Kong's open-source line appears frozen at 3.9.x (S4, S5).
2. **This conflicts with ADR-011 item 4 as written** ("The server … never sees raw API keys"). An in-process module sees the raw key for the length of one hash comparison. Either amend item 4 to "only the edge-auth module sees raw keys; it stores and logs only hashes, and the rest of the server receives a resolved identity", or adopt a gateway now. This is a decision for the user, not something this research can settle [I].
3. **Keep the gateway seam.** The edge-auth module should produce exactly the identity a gateway would inject (tenant, network, scopes, plan, key id) and the rest of the server should read only that. Moving to a gateway later is then a deployment change, not a rewrite [I].
4. **Developer identity: Better Auth (library, MIT) inside the developer platform**, storing developer accounts in the platform's own Postgres, with email-verified account linking and passkeys on [I]. It keeps data in-house, adds no service to run, and Cosmos Pay already uses it (`cosmos-pay-deep-dive.md` §B). Its advisory rate is high (40 GHSA in 12 months, 4 critical, S34), so pin it, subscribe to its advisories and patch within days.
   - **Managed alternative: WorkOS AuthKit** (first 1M MAU free, enterprise SSO at $125/connection, S37) if the team prefers not to own auth patching. Data residency was not stated on the pricing page [U].
   - **Rejected for now:** self-hosted identity servers (Authentik, Keycloak, Zitadel, Ory). Each is one more critical stateful service; all had several high/critical advisories in the last year (S28–S33). Zitadel is AGPL-3.0 (S29); Ory says guaranteed CVE fixes require its Enterprise License (S31).

**When this would change:**

- **Adopt Apache APISIX in standalone (file-driven) mode** if a second upstream service appears, if per-consumer quotas must be enforced before traffic reaches Node, or if ADR-011 item 4 must hold literally. Standalone mode needs no etcd and can disable the Admin API (S10), which removes the "admin key held by API pods" risk Cosmos Pay has (deep dive §J #4).
- **Consider Zuplo** (managed, API keys + developer portal on every plan, S24) once it publishes self-serve pricing; today its Free plan is not available for self-serve signup and Pay-as-you-go is "coming soon" (S24).
- **Consider Cloudflare Enterprise with Advanced Rate Limiting** if traffic and budget justify it: only that tier can count requests by header (S22).
- **Consider a managed IdP (WorkOS/Clerk)** when business customers ask for SAML/OIDC SSO into the dashboard.

---

## Gateway comparison

| Candidate | License today | API keys / per-consumer limits / header injection / metadata | Runtime deps & ops for 2 people | Security record (recent) | Activity / backing | Fit |
|---|---|---|---|---|---|---|
| **Apache APISIX** | Apache-2.0 [C] (S1) | `key-auth` on Consumer credentials; adds `X-Consumer-Username`, `X-Credential-Identifier` and Consumer custom headers upstream; `hide_credentials`; anonymous consumer with its own limits [C] (S11). Keys AES-encrypted in etcd only if `enable_encrypt_fields` is on [C] (S11) | Traditional/decoupled modes need **etcd**; standalone mode uses a YAML/JSON file, no etcd, Admin API optional [C] (S10). Cluster-wide counters need Redis for `limit-count` [U] | **35 NVD CVEs published 2025-06 → 2026-11**, many in auth plugins (jwt-auth bypass CVE-2026-39999, forward-auth header spoofing CVE-2026-39998, openid-connect signature bypass CVE-2026-94212, request smuggling CVE-2026-74848) [C] (S13). `key-auth` itself not named in those titles [I] | 3.18–3.21 released 2026-08 → 2026-11 [C] (S1); ASF project | Best self-hosted fit; Cosmos Pay precedent. Keep only `key-auth` + `limit-count` enabled to shrink attack surface [I] |
| **Kong Gateway (OSS)** | Apache-2.0 [C] (S4) | `key-auth`, consumers, rate limiting in OSS [U for current OSS docs] | Postgres or DB-less | OSS hybrid-mode SQLi CVE-2026-1907; most 2026 CVEs target Enterprise 3.10–3.14 [C] (S14) | **Last OSS GitHub releases are 3.9.x (3.9.5, 2026-11-19); only `release/3.9.x` branches exist, while Enterprise is at 3.14** [C] (S4, S14). No official end-of-OSS statement found; community reports say OSS images stopped at 3.10 [U] (S5) | **Avoid**: the open-source line looks frozen |
| **KrakenD CE** | Apache-2.0 [C] (S2) | **API keys and tier/plan rate limits are Enterprise-only** [C] (S12) | Stateless single binary | KrakenD CVE-2026-3206 (circuit breaker resource release) [C] (S15) | v3.0.3–3.0.6 in Nov 2026 [C] (S2) | **Poor**: CE lacks the core feature |
| **Tyk OSS** | **MPL-2.0 except `ee/` folder (commercial)**; GitHub reports `NOASSERTION` [C] (S3) | Bearer tokens, per-consumer rate limits and quotas [C] (S16) | **Redis required in production; rate limits stop if Redis is down** [C] (S16). Dashboard and Developer Portal need a paid license [C] (S17) | No repository GHSA published in the window; NVD keyword search found none for the gateway [C] (S15) | v5.16.0 2026-10, LTS 5.8.x patched [C] (S3) | Viable but adds Redis; portal paid |
| **Envoy Gateway** | Apache-2.0 [C] (S6) | `SecurityPolicy.apiKeyAuth`, keys in Kubernetes Secrets [C] (S18) | **Kubernetes-only** in practice; global rate limit needs Envoy Ratelimit + **Redis** [C] (S18, S19) | 17 GHSA in 12 months, 2 critical (e.g. GHSA-gmx8-fhfh-mgjx privilege escalation to cluster Secret reader) [C] (S6) | v1.10.0 2026-11 [C] (S6); CNCF Envoy project [U] | Poor: we do not plan Kubernetes |
| **Traefik Proxy / Hub** | Proxy MIT [C] (S7); Hub commercial, price on request [C] (S20) | API key auth and distributed rate limiting listed as **Hub** features, not Proxy [C] (S20) | Proxy is light; Hub adds a SaaS control plane [I] | Proxy: 73 GHSA in 12 months, 2 critical [C] (S7) | Very active (v3.8.1 2026-12-07) [C] (S7) | Good as a TLS edge, not as a key gateway without Hub |
| **Cloudflare (Workers / API Shield / WAF)** | Proprietary SaaS | API Shield features "require the paid API Shield add-on on an Enterprise plan" [C] (S21). Rate limiting by **header** only on Enterprise Advanced Rate Limiting; Free/Pro/Business count by IP only [C] (S22). A Worker could validate keys itself [I] | None to run. Workers Paid $5/month, 10M requests then $0.30/M [C] (S25) | Not assessed | — | Use as the edge (TLS, WAF, IP limits, bot rules) in every option. Cosmos Pay saw Cloudflare challenges break server-to-server calls (deep dive §J #10) |
| **AWS API Gateway** | Proprietary SaaS | Usage plans with per-key throttling and quotas, but AWS says: **"Don't use API keys for authentication or authorization"** and quotas are "best-effort" [C] (S23) | None to run; ties us to AWS | Not assessed | — | Poor: needs a Lambda authorizer anyway. REST $3.50/M requests (US regions) [C] (S26) |
| **Zuplo** | Proprietary SaaS | API key management and developer portal "included in every plan" [C] (S24) | None to run | Not assessed | — | Attractive later; **no self-serve pricing today** (Free not self-serve, PAYG "coming soon", Enterprise quoted) [C] (S24). Self-hosted is an Enterprise add-on [C] (S24) |
| **Unkey** (keys as a service) | Main repo `unkeyed/unkey` returns **404** on GitHub today [C] (S8); earlier AGPL self-hosting claims are secondary [U] (S9) | Key issuance + verification; Free 150K valid requests/month and 1k keys; Pro from $25/month [C] (S27) | None to run, but **every request depends on Unkey** [I] | Not assessed | Active product pricing page (Deploy + API Management) [C] (S27) | Breaks the spirit of ADR-011 item 1 (a third party in every request) [I] |
| **No gateway** (NestJS guard + Cloudflare) | Our code | Whatever we build: hashed keys, prefix → network, tenant, scopes, plan, per-key limits | Postgres only (already required) | Our own bugs; small surface [I] | — | **Recommended for MVP**; see next section |

---

## Identity provider comparison (developer accounts)

The developer dashboard is **not in the request path** (ADR-011 item 1), so its IdP affects who can mint and revoke keys, not whether payments work. A compromise is still serious: whoever controls a developer account can mint production keys [I].

| Candidate | License today | Ops for 2 people | Security record (GHSA, last 12 months) | Activity | Fit |
|---|---|---|---|---|---|
| **Better Auth** (TS library) | MIT [C] (S33) | No extra service; tables in our Postgres [I] | **40 advisories, 4 critical**, e.g. CVE-2026-114607 "OAuth state can be used as a Magic Link to sign in as another user", GHSA-9hm7-xhfp-cx58 "OAuth sign-in can treat an unverified provider email as verified" [C] (S34) | Releases every few days (v1.7.30, v1.8.0-beta.13, 2026-12-07) [C] (S33) | **Recommended.** Has an API-key plugin with prefixes, per-key rate limits, metadata and permissions (S35), but key verification must stay in `TakionPay-Server`, not the platform [I] |
| **Authentik** | MIT core; `authentik/enterprise/` under a separate license [C] (S28). Enterprise $5/user/month workforce, $0.02/user/month customer; Directory sync, audit logging, mTLS etc. are Enterprise [C] (S36) | Python server + worker + Postgres [U] | **35 advisories, 6 critical** (e.g. GHSA-55mc-jpww-xm3p unauthenticated access via nginx forward-auth path normalization, GHSA-6v2c-352p-ghmw federated JWTs matched by username) [C] (S28) | 2026.11.0 released 2026-12-03 [C] (S28) | Not for MVP; Cosmos Pay had an account takeover via unverified email linking (deep dive §J #10) |
| **Keycloak** | Apache-2.0 [C] (S30); CNCF project (README uses CNCF code of conduct and Slack) [C] (S30) | JVM server + DB; heavier [I] | 19 advisories, 1 critical (CVE-2026-18963 unauthenticated account takeover via reset-credentials) [C] (S30) | 26.8.x monthly [C] (S30) | Solid but heavy for 2 people |
| **Zitadel** | **AGPL-3.0-only** since v3 (LICENSE changed 2025-04-02); commercial license on request [C] (S29) | Go server + Postgres | **61 advisories, 8 critical** (e.g. GHSA-68mv-8rxc-2rrr cross-organization privilege escalation) [C] (S29) | v4.21.0 2026-12-01 [C] (S29) | AGPL plus advisory rate: avoid |
| **Ory Kratos / Hydra** | Apache-2.0 [C] (S31, S32) | Several services | 1 advisory each (SQL injection via forged pagination tokens, CVE-2026-33503/33504) [C] (S31, S32) | **Last OSS release v26.2.0 on 2026-03-20**; README: "For guaranteed CVE fixes, current enterprise builds … Ory Enterprise License" [C] (S31) | OSS cadence slowed; patching tied to paid license |
| **Clerk** (managed) | Proprietary | None | Not assessed | — | Free to 50k monthly retained users; Pro $25/month; B2B orgs free to 100; API keys 1k creations + 100k verifications/month included [C] (S38). Data residency not on pricing page [U] |
| **WorkOS AuthKit** (managed) | Proprietary | None | Not assessed | — | First 1M MAU free; SSO $125/connection (1–15) [C] (S37). **Best managed alternative** for a B2B developer dashboard [I] |
| **Auth0** (managed) | Proprietary | None | Not assessed | — | Free to 25k MAU; B2B Essentials $300/month at 1k MAU [C] (S39). Most expensive for B2B [I] |

---

## The "no gateway" option

What it is: Cloudflare in front for TLS, WAF and IP-based rate limiting (S22), then `TakionPay-Server`, where a global NestJS guard is the only code that reads the `Authorization`/`x-api-key` header [I].

Design sketch [I]:

- **Key format:** `<env>_<key id>_<secret>` (e.g. `tk_test_…` / `tk_live_…`). The environment prefix decides the network (ADR-011 item 3). The key id allows an indexed lookup; the secret is compared as a hash.
- **Storage:** one `api_key` table: id, tenant id, network, scopes, plan, SHA-256 (or HMAC with a server pepper) of the secret, created/revoked/last-used timestamps. High-entropy random secrets do not need a slow password hash [I].
- **Resolution:** the guard sets a request-scoped identity `{tenantId, network, scopes, plan, keyId}`; every repository query takes the tenant from it (ADR-011 item 2). Constant-time comparison; never log the raw header.
- **Rate limits:** per key in Postgres (Cosmos Pay pattern, deep dive §A "No Redis/queues"), behind an interface so Redis can replace it later.
- **Developer platform:** creates and revokes keys by calling server admin routes; payments never call the platform (ADR-011 item 1).

Pros [I]: no new runtime; one place to test tenancy; key logic in TypeScript under our tests; no gateway admin key to protect; fits a 2-person team.

Cons [I]: abuse traffic reaches Node before being rejected (Cloudflare IP limits only partly cover this); ADR-011 item 4 must be reworded; we own a security-critical module; a second upstream service would need to reuse the same guard (or a gateway at that point).

---

## Risks and tradeoffs

1. **Self-hosted gateway vs in-process auth.** A gateway keeps raw keys out of the server and stops abuse earlier, but APISIX alone had 35 CVEs in about 18 months, many in auth plugins (S13). In-process auth has a smaller surface but puts security-critical code in our repo [I].
2. **Library vs managed identity.** Better Auth keeps data in our Postgres and costs nothing, but we must patch quickly (40 advisories/year, S34). WorkOS/Clerk move patching to the vendor but add lock-in and unverified data residency (S37, S38) [I].
3. **Edge vendor capabilities are plan-gated.** Header-based rate limiting and API Shield need Cloudflare Enterprise (S21, S22). Without them, per-key limits must live in the server [C/I].
4. **Open-core drift.** Kong OSS appears frozen at 3.9.x (S4), KrakenD CE excludes API keys (S12), Tyk ships an `ee/` folder (S3), Ory ties guaranteed CVE fixes to a paid license (S31), Zitadel moved to AGPL (S29). Any choice should be re-checked yearly [I].
5. **Vendor in the request path.** Unkey or Clerk API-key verification would make a third party a dependency of every payment request, which contradicts the reasoning behind ADR-011 item 1 [I].

---

## Open questions to ask Cosmos Pay

1. Why APISIX over in-server key auth: was it for raw-key isolation, per-consumer quotas, or something else? Do you run traditional (etcd) or standalone mode?
2. How do you handle the APISIX CVE stream (S13)? Which plugins are enabled, and how fast do you upgrade?
3. Why do API pods hold the APISIX admin key (deep dive §J #4)? Have you considered a separate key-minting job or standalone mode?
4. With rate limits in Postgres, what is the measured overhead per request, and has it caused lock contention?
5. Would you choose Authentik again after the account-takeover incident, or move developer accounts to Better Auth's built-in providers only?
6. Has the Cloudflare-challenges-break-server-to-server issue (deep dive §J #10) been solved with WAF skip rules or mTLS?

---

## Gaps

- Kong has no official statement found on OSS packaging after 3.9 (S5) [U].
- Unkey's self-hosting status today: the main repo returns 404 (S8); whether it moved, went private or was renamed is unknown [U].
- Data residency for Clerk, WorkOS and Auth0 was not on their pricing pages [U].
- Tyk OSS key metadata/policies and Traefik Hub prices were not on the pages read [U].
- NVD keyword searches can miss CVEs filed under other names; GHSA counts include only advisories the project publishes in its own repository (APISIX, Kong, KrakenD and Tyk publish none there) [I].

---

## Sources (all accessed 2026-12-08)

| ID | Source |
|---|---|
| S1 | GitHub API `repos/apache/apisix` and releases: https://github.com/apache/apisix |
| S2 | GitHub API `repos/krakend/krakend-ce` and releases: https://github.com/krakend/krakend-ce |
| S3 | Tyk LICENSE.md and releases: https://github.com/TykTechnologies/tyk/blob/master/LICENSE.md |
| S4 | Kong repository, README, releases and branches: https://github.com/Kong/kong |
| S5 | Kong OSS 3.10 image discussion (community, [U]): https://github.com/Kong/kong/discussions/14405 ; https://discuss.konghq.com/t/is-opensource-support-for-kong-ceased/13529 |
| S6 | Envoy Gateway repository, releases, security advisories: https://github.com/envoyproxy/gateway/security/advisories |
| S7 | Traefik repository, releases, security advisories: https://github.com/traefik/traefik/security/advisories |
| S8 | `gh api repos/unkeyed/unkey` → 404; https://github.com/unkeyed/unkey → 404 |
| S9 | Unkey wiki snippet via search ([U]): https://github.com/unkeyed/unkey/wiki |
| S10 | APISIX deployment modes: https://apisix.apache.org/docs/apisix/deployment-modes/ |
| S11 | APISIX key-auth plugin: https://apisix.apache.org/docs/apisix/plugins/key-auth/ |
| S12 | KrakenD features (CE vs EE): https://www.krakend.io/features/ |
| S13 | NVD API keyword "apache apisix": https://services.nvd.nist.gov/rest/json/cves/2.0?keywordSearch=apache%20apisix |
| S14 | NVD API keyword "kong gateway": https://services.nvd.nist.gov/rest/json/cves/2.0?keywordSearch=kong%20gateway |
| S15 | NVD API keywords "krakend", "tyk": https://services.nvd.nist.gov/rest/json/cves/2.0?keywordSearch=krakend |
| S16 | Tyk OSS gateway: https://tyk.io/docs/tyk-oss-gateway/ |
| S17 | Tyk open source overview: https://tyk.io/docs/apim/open-source/ |
| S18 | Envoy Gateway API key auth: https://gateway.envoyproxy.io/docs/tasks/security/apikey-auth/ |
| S19 | Envoy Gateway global rate limit: https://gateway.envoyproxy.io/docs/tasks/traffic/global-rate-limit/ |
| S20 | Traefik pricing: https://traefik.io/pricing/ |
| S21 | Cloudflare API Shield plans: https://developers.cloudflare.com/api-shield/plans/ |
| S22 | Cloudflare rate limiting rules: https://developers.cloudflare.com/waf/rate-limiting-rules/ |
| S23 | AWS API Gateway usage plans: https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-api-usage-plans.html |
| S24 | Zuplo pricing: https://zuplo.com/pricing |
| S25 | Cloudflare Workers pricing: https://developers.cloudflare.com/workers/platform/pricing/ |
| S26 | AWS API Gateway pricing: https://aws.amazon.com/api-gateway/pricing/ |
| S27 | Unkey pricing: https://www.unkey.com/pricing |
| S28 | Authentik LICENSE, releases, advisories: https://github.com/goauthentik/authentik/security/advisories |
| S29 | Zitadel LICENSING.md, LICENSE history, releases, advisories: https://github.com/zitadel/zitadel/blob/main/LICENSING.md |
| S30 | Keycloak README, releases, advisories: https://github.com/keycloak/keycloak/security/advisories |
| S31 | Ory Kratos README, releases, advisories: https://github.com/ory/kratos |
| S32 | Ory Hydra releases, advisories: https://github.com/ory/hydra |
| S33 | Better Auth repository and releases: https://github.com/better-auth/better-auth |
| S34 | Better Auth security advisories: https://github.com/better-auth/better-auth/security/advisories |
| S35 | Better Auth API key plugin: https://www.better-auth.com/docs/plugins/api-key |
| S36 | Authentik pricing: https://goauthentik.io/pricing/ |
| S37 | WorkOS pricing: https://workos.com/pricing |
| S38 | Clerk pricing: https://clerk.com/pricing |
| S39 | Auth0 pricing: https://auth0.com/pricing |

Advisory counts were taken with `gh api repos/<owner>/<repo>/security-advisories`, filtered to `published_at > 2025-12-08`.
