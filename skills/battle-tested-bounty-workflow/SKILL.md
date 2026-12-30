---
name: battle-tested-bounty-workflow
description: Use when hunting any web/API bug bounty target end to end. Battle-tested workflow distilled from live hunts (conflux, birdeye, mattermost, agicap, notte, merkl, splits).
---

# Battle-Tested Bug Bounty Workflow

Distilled from live hunting sessions (Dec 2026): 15+ targets, 1 validated Critical 10.0 (confura unauth node-management RPC), multiple closed/parked targets. CVSS >= 7.0 gate, focus RCE/SQLi/CMDi/authz, first-reporter discipline.

## Phase 0 — Target screening (before touching anything)

1. **Reward-band history is a signal**: a program whose Critical dropped $50k -> $15k -> $5k is heavily mined. Deprioritize.
2. **EV math before gas**: reward band (published?) x surface freshness x dedupe risk. Reward "at discretion" + invoice-required + small company = low EV, park early.
3. **Deadlines create priority**: free windows (GitHub advisory before portal+stake), triage holidays. A validated Critical beats new recon.
4. Prefer: self-hosted products (GitLab/Mattermost/confura-class infra), newest features (plugins shipped <60d), dedicated test instances.
5. Skip: VDP-only, paused programs, reward placeholders, KYC/deposit-gated programs.

## Phase 1 — Recon (2-3 hours max, then decide)

1. Passive first: crt.sh (retry, it 502s often), hackertarget hostsearch, urlscan. Seldom need more.
2. Probe every host: 1 HEAD/GET each, note code + headers (`x-envoy`, `x-server`, `x-guploader` = cloud run/GCS).
3. SPA targets: pull ALL lazy chunks (chunklist from index.html), grep for: runtime config (`/assets/config.json` often maps ~45 undocumented backend hosts), feature-flag endpoints, endpoint path templates, admin routes, source maps (.js.map -> often 302 fake-200 HTML).
4. Swagger/OpenAPI exposed = gold: download spec, extract every path + ID param + auth scheme per operation. `security: GLOBAL` at top-level lies sometimes.
5. Check CORS allow-list headers in responses — they leak the real auth header names (`X-Auth-Token` etc).
6. Write STATE.md at the target workspace root with: program bands, exclusions, scope pins (commit hashes!), lane plan, verdict log. Patch it after every round. Never keep state in your head.

## Phase 2 — Unauth sweeps (parallel lanes)

Split into lanes and run in parallel subagents (swarm):
- Lane A: static source/bundle audit (Sprintf+SQL sinks, os/exec, nil-middleware RPC registrations, deserialize, template render, XXE in parsers). Read docker-compose: every PUBLISHED port = what listens there.
- Lane B: unauth API probe of every documented endpoint (1 request each, expect 401/403; a 200-with-data = immediate Critical). Check fail-closed + auth failure differential (missing vs garbage token).
- Lane C: perimeter (link shorteners/redirect services, webhook receivers, file import parsers, dev hosts from prod config, directly-exposed Cloud Run URLs).
- Lane D: SPA/bundle static (above).
Rules per lane: <=120 requests, <=5 req/s, read-only, no DoS/brute, honest clean-coverage lists (what was checked and found nothing) — coverage lists are what survive dedupe disputes.

## Phase 3 — Authed lanes (the highest-yield phase)

1. Need 2 throwaway accounts (owner each) BEFORE starting authed work. Cross-account tests are the money tests.
2. Extract tokens properly: DevTools localStorage AND sessionStorage AND Application->IndexedDB (OIDC libs hide access_token in sessionStorage under `my-account`/`oidc.user:*` keys). HAR exports often miss auth headers when a Service Worker injects them — replay from curl gets 401 and confuses you; extract the real token from storage dumps instead.
3. Tenant-selector headers (`CompanyId`, `EntrepriseId`, `X-Entity-*`): test own token + neighbor/sequential IDs. Verdict only counts if a 200-with-data returns another tenant's content; 403-uniform and 200-with-static-public-config are NON-findings — do not report.
4. Sequential numeric IDs (entity 233958 -> try 233959) beat UUID IDs for probing; UUID v4 in path is usually the auth itself — test if a replayed UUID pair from YOUR session works from a different IP (if yes = capability token flaw).
5. OAuth/OIDC: check issuer scheme (http:// issuer in production = observation), JWKS over https, refresh-token rotation (single-use vs reusable).

## Phase 4 — Dedup (ALWAYS before writing the report)

1. GitHub: per-repo `/security-advisories` API + issue search for the exact method/param names. Zero hits = first-reporter confirmed.
2. H1/Bugcrowd public disclosures for same name-confusions (e.g. "Conflux" the Tor feature vs Conflux-Chain).
3. Check what's ALREADY FIXED at HEAD (prior reports merged) — report only what reproduces at your pinned commit.
4. Note honest negatives in the report (no SQLi because sinks interpolate constants; no CMDi because no production exec) — this is what makes triage trust the finding.

## Phase 5 — Live validation (NEVER submit a static-only finding)

1. Build/run the target locally: docker-compose with stubbed upstreams (python JSON-RPC stand-ins), local listener as "attacker". Document every container/env/config — reproducibility is the report's backbone.
2. Prove EACH impact dimension separately: exfil (captured payload verbatim), forgery (attacker response returned to user), outage (error observed), persistence (survives restart via DB row).
3. Proven-vs-inferred table: every claim gets "proven live" or "inferred from code". gRPC siblings you didn't exercise = inferred, stated as such.
4. If validation downgrades the finding (8.6 SSRF -> 5.4 blind SSRF), accept it. Below gate = do not submit, no padding. A rejected Medium costs reputation.
5. Deliverable set: VALIDATION.md (env setup exact, repro commands, evidence excerpts, final CVSS), poc_f1.sh/poc_f2.sh (runnable), evidence/ dir, SHA256SUMS. Zip as one validation pack for external validator review.

## Phase 6 — Report + submission gates

1. One issue per report. Two findings = two submissions.
2. Mandatory VALIDATION PACK block in the report:
   - REPO/PIN (exact commit), ENVIRONMENT (how built/run), SUDAH-DIJALANKAN vs BELUM-DIJALANKAN separated, SEVERITY = KLAIM (vector + number), no tokens/credentials in text.
3. Read the external validator's FULL verdict file before submitting — verbal "validator confirmed" is not a green light. Claim-class discipline: test the claim IN THE CLASS YOU CLAIM (a High submitted as Critical gets downgraded publicly).
4. Check exposure honestly: if the vulnerable ports are firewalled in production (probe them — 1 read-only request), report both vectors (AV:N 10.0 if compose-publishes them / AV:A 8.x if firewalled) and use the chain narrative (SSRF amplifier reaches the firewalled service via the server itself) rather than inflating.
5. GitHub private advisory limits exist (draft quotas). Fallbacks: clean old drafts, retry after 24h, SECURITY.md email with explicit "concurrent submission" note to avoid duplicate-classification.
6. After submission: keep evidence + hashes; log the submission ID in STATE.md.

## Recurring pitfalls (each cost real time once)

- delegate_task template markers `<PLACEHOLDER>` crash the dispatch — substitute real values.
- HAR exports: Chrome's "Save all as HAR" may omit SW-injected headers; "Copy as cURL" from DevTools has the same hole.
- go test cache fakes evidence — always `-count=1`.
- go builds in sandboxes: redirect GOTMPDIR/GOCACHE to /workspace, /tmp tmpfs is small; mysql:8 layers may fail to unpack — use mariadb as stand-in.
- crt.sh 502s — retry loop, fall back to hackertarget.
- WAFs escalate 403 after ~4 rapid JSON POSTs — that IS the rate limit; space requests.
- Session tokens: auth header name is discoverable from CORS `Access-Control-Allow-Headers`, or by trying the header-name matrix (Authorization variants, token:, X-Auth-Token).
- `go test`/`go build` output "BUILD_OK" means the binary exists, not that the bug reproduces — separate build success from finding success in your notes.

## Target-status hygiene

Maintain per-target STATE.md + a master pipeline: ACTIVE (with next action + deadline) / PARKED (with exact blocker) / CLOSED (with verdict + evidence paths). Every session starts by reading the pipeline, not by re-deriving it.
