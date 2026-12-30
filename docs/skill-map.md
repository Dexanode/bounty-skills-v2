# Skill Map — Index Peta Skill Bug Bounty

> **PENTING — ini referensi, bukan isi repo.** File ini adalah index/peta dari library **~415 skill yang ter-install di Hermes instance** (dari backup bounty-archive). Skill-skill yang disebut di sini TIDAK ada di repo ini — satu-satunya skill yang di-bundle di repo adalah `skills/battle-tested-bounty-workflow/`. Pakai file ini sebagai: (1) peta buat manusia — skill mana yang ke-load kapan; (2) panduan pruning library; (3) checklist skill mana yang worth di-bundle ke repo berikutnya.
>
> 415 skill ter-install, tapi cuma ~15 yang rutin kepakai. Legenda: ★ = terbukti kepakai di live hunt (Des 2026, 15+ targets). Sisanya = depth yang ke-load saat vuln class-nya muncul.

## 1. WORKFLOW INTI — yang beneran kepakai tiap sesi
| Skill | Kapan | Status |
|---|---|---|
| `bb-workflow` | Workflow end-to-end + submission gates + post-mortem NOTTE/SPLITS | ★ tiap sesi |
| `battle-tested-bounty-workflow` | Distil 15+ target live hunt (6 phase + pitfalls) | ★ tiap sesi |
| `gh-cli` | Dedupe via GitHub advisories/issues API, research program | ★ tiap sesi |
| `evidence-hygiene` | Standar bukti PoC sebelum capture/attach | ★ |
| `report-writing` | Format report setelah finding tervalidasi | ★ |
| `cvss-scoring` | Vektor CVSS v3.1/v4 | ★ |
| `triage-validation` / `pa-triage-validation` | Gate sebelum nulis report | ★ |
| `fp-check` | Real vs false positive | implisit |

## 2. RECON & ASSET MAPPING
| Skill | Kapan |
|---|---|
| `web2-recon`, `recon-methodology`, `recon-scope-triage` | Target baru, fase recon |
| `osint-methodology`, `offensive-osint`, `techstack-identification` | Perlu OSINT dalam |
| `subdomain-takeover` | Ada subdomain mati/dangling CNAME |
| `jsmax` ★ | Secrets + endpoints dari JS bundle (Birdeye 118 chunks, Agicap 116 chunks) |
| `spa-api-recon` ★ | API map dari SPA lazy chunks + runtime config.json |
| `api-recon-and-docs` ★ | Swagger/OpenAPI exposed (Agicap spec 915KB) |
| `insecure-source-code-management` | .git/.env/sourcemap leaks |
| `supply-chain-attack-recon` | Surface pihak ketiga |

## 3. AUTHZ / API — permukaan paling sering hit
| Skill | Kapan |
|---|---|
| `hunt-idor`, `idor-broken-object-authorization`, `api-authorization-and-bola`, `pa-hunt-idor` ★ | IDOR/BOLA/cross-tenant (Agicap, confura) |
| `authentication`, `authbypass-authentication-flaws` | Auth flow, reset, MFA |
| `api-auth-and-jwt-abuse`, `hunt-jwt-crypto` | Ada JWT (alg:none, key confusion) |
| `oauth-oidc-misconfiguration`, `hunt-oauth`, `pa-hunt-oauth`, `hunt-saml`, `saml-sso-assertion-attacks` | Target SSO (Kiteworks!) |
| `hunt-session` | Session fixation/invalidation |
| `cors-cross-origin-misconfiguration`, `hunt-cors` | CORS quick-check |
| `api-security`, `graphql-audit`, `hunt-graphql`, `hunt-shadow-api` | REST/GraphQL/undocumented API |
| `hunt-llm-ai`, `pa-hunt-llm-ai`, `llm-redteam`, `agentic-app-audit` | Target punya fitur AI/agent |

## 4. VULN CLASS PLAYBOOKS — load saat class-nya muncul
| Skill | Kapan |
|---|---|
| `ssrf-server-side-request-forgery`, `hunt-ssrf` | SSRF + bypass tabel + metadata |
| `sqli-sql-injection`, `hunt-sqli`, `nosql-injection` | DB sink ketemu |
| `cmdi-command-injection` | exec sink |
| `ssti-server-side-template-injection` | Template engine |
| `xxe-xml-external-entity`, `hunt-xxe` ★ | Excel/XML import parser (Agicap import) |
| `upload-insecure-files`, `hunt-file-upload` | Upload endpoint |
| `path-traversal-lfi`, `hunt-lfi` | File include |
| `deserialization-insecure`, `hunt-deserialization` | Deser sink |
| `expression-language-injection`, `jndi-injection` | Java (SpEL/Log4Shell) |
| `prototype-pollution`, `hunt-nodejs` | Node backend |
| `request-smuggling`, `http2-specific-attacks` | Front proxy |
| `race-condition`, `business-logic-vulnerabilities` | Payment/transfer logic |
| `xss-cross-site-scripting`, `hunt-xss`, `pa-hunt-xss` | HTML sink |
| `waf-bypass-techniques`, `security-arsenal`, `patt-fetcher` | Kena WAF / butuh payload |
| `hunt-open-redirect`, `open-redirect` | Redirect service (Sentiq link.website) |
| `web-cache-deception`, `hunt-cache-poison` | CDN targets |
| `hunt-info-disclosure`, `pii-hunter` ★ | Creds/.env/PII saat recon |
| `crlf-injection`, `email-header-injection`, `http-host-header-attacks`, `http-parameter-pollution` | Header/param abuse |
| `clickjacking`, `csrf-cross-site-request-forgery`, `client-side` | Kebanyakan EXCLUDED di program — jarang worth |

## 5. SELF-HOSTED / INFRA — biasanya band Critical paling tinggi
| Skill | Kapan |
|---|---|
| `hunt-springboot` | Java/actuator |
| `hunt-aspnet` ★ | ASP.NET (Agicap myaccount) |
| `hunt-laravel` | Laravel debug page |
| `hunt-sharepoint`, `vmware-vcenter-attack`, `enterprise-vpn-attack`, `network-appliance-offensive` | Infra appliance |
| `kubernetes-pentesting`, `hunt-k8s`, `container-escape-techniques` | Cloud-native |
| `cloud-pentest`, `cloud-iam-deep`, `cloud-defense` | Dapet cloud cred |
| `m365-entra-attack`, `okta-attack` | SSO tenant |
| `infrastructure`, `unauthorized-access-common-services` | Redis/Rsync/PHP-FPM exposed |
| `firebase-apk-scanner`, `mobile-pentest`, `mobile-security`, `mobile-ssl-pinning-bypass` | Scope ada mobile |

## 6. WEB3 — load kalau program blockchain
`web3-audit`, `solidity-bounty-audit`, `smart-contract-vulnerabilities`, `defi-attack-patterns`, `web3-bounty-ops`, `solana-*` (bounty/framework/vulnerability-scanner), `ton-vulnerability-scanner`, `cosmos-vulnerability-scanner`, `substrate-vulnerability-scanner`, `algorand-vulnerability-scanner`, `cairo-vulnerability-scanner`, `meme-coin-audit`, `token-integration-analyzer`, `foundry-invariant-harness`, `secure-workflow-guide`, `entry-point-analyzer`, `epoch-lock-scoping-audit`, `blockchain-security`, crypto-depth (`cryptography`, `rsa-attack-techniques`, `lattice-crypto-attacks`, `hash-attack-techniques`, `wycheproof`, `constant-time-*`, `vector-forge`)

## 7. SOURCE AUDIT & TOOLING
- **Per bahasa**: `source-code-scanning`, `rust-review`, `c-review`, `zeroize-audit`, `modern-cpp`, `dimensional-analysis`
- **SAST**: `codeql`, `semgrep`, `semgrep-rule-creator`, `semgrep-rule-variant-creator`, `sarif-parsing`
- **Fuzzing**: `aflpp`, `libfuzzer`, `libafl`, `cargo-fuzz`, `ossfuzz`, `atheris`, `harness-writing`, `fuzzing-dictionary`, `fuzzing-obstacles`, `coverage-analysis`, `mutation-testing`, `property-based-testing`
- **Deep static**: `sast-methodology`, `variant-analysis`, `taint-trace`, `spec-to-code-compliance`, `slicing-code-context`
- **RE/binary/CTF depth** (gak perlu untuk web bounty): `symbolic-execution-tools`, `vm-and-bytecode-reverse`, `reverse-engineering`, `heap-exploitation`, `stack-overflow-and-rop`, `kernel-exploitation`, `browser-exploitation-v8`, `binary-protection-bypass`, `anti-debugging-techniques`, `code-obfuscation-deobfuscation`, `dwarf-expert`, `format-string-exploitation`, `sandbox-escape-techniques`, `macos-*`, `windows-*`, `linux-*`, `traffic-analysis-pcap`, `memory-forensics-volatility`, `dfir`, `yara-rule-authoring`, `steganography-techniques`

## 8. PLATFORM & REPORTING
| Skill | Kapan |
|---|---|
| `hackerone` | Program di HackerOne |
| `bugcrowd-reporting`, `abh-bugcrowd-reporting` | Program di Bugcrowd (Mattermost) |
| `pa-report-writing`, `bounty-report-review`, `vulnerability-triage-brocards` | Quality gate sebelum submit |
| `regression-*` suite, `post-patch-validation`, `patching-bugs`, `implement-patch`, `reproduce-bug`, `validate-bug`, `prove-patch`, `differential-review` | Program ada retest/patch review |
| `skill-update`, `skill-improver`, `skill-prune`, `skill-library-migration` | Maintenance library (★ baru kepakai) |
| `pdf`, `microsoft-office`, `powerpoint`, `google-workspace` ★ | Invoice bounty + report delivery |
| `protect-with-password` | Encrypt deliverable sensitif |

## 9. KANDIDAT PRUNE (duplikat workflow, deskripsi sama → cuma 1 yang ke-load)
`bb-methodology`, `abh-bb-methodology`, `johnwick`, `omni-killchain`, `bug-bounty`, `for-bugs-bounty`, `abh-bug-bounty`, `hunting-methodology`, `hunt-dispatch`, `redteam-mindset`, `bb-local-toolkit`, `grill-me`, `goal-prompt`, `let-fate-decide`
→ semua "hunt end to end / when lost" — bb-workflow + battle-tested-bounty-workflow udah cover. Prune = hemat index routing.

## Prinsip pakai
1. **Router**: deskripsi skill = trigger. Skill duplikat → cuma satu yang menang; sisanya perlu dipanggil eksplisit.
2. **Nabrak vuln class → load playbook-nya dulu** sebelum eksekusi manual (SSRF → `hunt-ssrf`, XXE → `hunt-xxe`).
3. **Kategori kosong hari ini ≠ tidak berguna**: web3/RE/fuzzing baru kepakai saat program-nya muncul.
