# bounty-skills

Battle-tested bug bounty skills & references, distilled from live hunting (Dec 2026): 15+ targets, 1 validated Critical CVSS 10.0 (confura unauth node-management RPC → tx exfiltration), plus closed/parked programs (Birdeye, Mattermost, Agicap, Notte, Merkl, Splits, JetBackup, Sentiq).

## Contents

```
skills/battle-tested-bounty-workflow/SKILL.md   # installable skill: 6-phase workflow + pitfalls
docs/skill-map.md                               # index: 400+ skills → kategori, kapan dipakai, kandidat prune
```

## Install the skill

Copy `skills/battle-tested-bounty-workflow/` into your agent's skills directory (Hermes, Claude Code, etc. — any SKILL.md-compatible loader), or register it via the agent's skill manager. The file uses the standard frontmatter format:

```
---
name: battle-tested-bounty-workflow
description: Use when hunting any web/API bug bounty target end to end.
---
```

## What the skill covers

1. **Phase 0** — target screening (reward-band history = mined signal, EV math, deadline priority)
2. **Phase 1** — recon (SPA runtime-config goldmine, CORS header leaks, STATE.md hygiene)
3. **Phase 2** — unauth sweeps as 4 parallel lanes (static / API / perimeter / bundle)
4. **Phase 3** — authed lanes (token extraction incl. OIDC sessionStorage, tenant-header BOLA testing)
5. **Phase 4** — dedup (advisories API, name-confusion checks, honest negatives)
6. **Phase 5** — live validation (stubbed upstreams, proven-vs-inferred, accept downgrades)
7. **Phase 6** — submission gates (validation pack format, validator verdict discipline, exposure honesty)
8. **Pitfalls** — each one cost real time once (HAR SW-header omission, go cache, WAF escalation, ...)

## Ethics baked in

Read-only probes, ≤5 req/s, no DoS/brute, no touching other users' data, honest below-gate verdicts (no padding), dedupe before submission, validator verdict read in full before submit.

## License

MIT — use freely, attribution appreciated.
