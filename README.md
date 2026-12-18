# Kemal Codes (@techkayacodes)

DevOps-focused software & open-source engineer building **Cloud/IaC/CI-CD**, **Kubernetes/Container**, **Observability (Prometheus / OpenTelemetry / Grafana Loki)**, and **DevSecOps** tooling alongside developer productivity utilities, **Claude Code** & **Model Context Protocol (MCP)** integrations, cross-platform keystroke overlays, and Web Audio libraries. Co-maintainer on [`agentest`](https://github.com/srpadmanabhuni/agentest) · CNCF EasyCLA signed. Available for remote DevOps/SRE roles, freelance contracts, paid OSS bounties, and security-hardening sprints.

🌐 **Website:** [keyboardcheat.codes](https://keyboardcheat.codes) · 📦 **npm:** [`mech-switch-synth`](https://www.npmjs.com/package/mech-switch-synth) · 🔎 **Merged External PRs:** [200 merged (191 strictly OSI)](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Atechkayacodes+-user%3Atechkayacodes+is%3Apublic)

---

### 📊 Verified Open-Source Snapshot *(updated Dec 18, 2026)*

- **200 merged external public PRs** across **117 unique repositories** ([live GitHub search](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Atechkayacodes+-user%3Atechkayacodes+is%3Apublic)) — **32 repeat-contributor repos (2+ merged)**
- **191 strictly OSI-licensed merged PRs** across **108 OSI repositories** (MIT, MIT-0, Apache-2.0, GPL/AGPL, BSD, ISC, MPL-2.0)
- **Primary Stack:** **Python** (`109` PRs / `60` repos) · **TypeScript** (`70` PRs / `40` repos) · **JavaScript** (`19` PRs / `15` repos) · **PowerShell** (`1` PR / `1` repo)
- **DevOps & Career Stack:** `Terraform`, `OpenTofu`, `Ansible`, `Kubernetes`, `OpenShift`, `Docker`, `Prometheus`, `OpenMetrics`, `OpenTelemetry (OTLP)`, `Grafana Loki`, `GitHub Actions`, `DevSecOps` (`33` active DevOps/Cloud/SRE repos)
- **Maintainership:** Co-maintainer on [srpadmanabhuni/agentest](https://github.com/srpadmanabhuni/agentest) (write access & README credit) · Creator/maintainer of [keyboard-cheat-codes](https://github.com/techkayacodes/keyboard-cheat-codes)

---

### ⚙️ DevOps, Cloud, IaC & Observability Highlights

#### Merged DevOps, SRE & Infrastructure PRs

| Repository | Stack & License | Merged PR & Highlight |
| :--- | :--- | :--- |
| **[mattrobinsonsre/terrapod](https://github.com/mattrobinsonsre/terrapod)** | Terraform / OpenTofu / Ansible / Pulumi GitOps (`MPL-2.0` · `295★`) | [#2800](https://github.com/mattrobinsonsre/terrapod/pull/2800) — Persisted GitOps auto-merge outcome/reason on `PRSession` with expand-only Alembic migration & race-safe SQL updates *(unblocked Terrapod 2.0.0)* |
| **[openshift-psap/inference-playbooks](https://github.com/openshift-psap/inference-playbooks)** | Red Hat OpenShift / Kubernetes AI Infra (`MIT`) | [#286](https://github.com/openshift-psap/inference-playbooks/pull/286) — Added `--working-tree` (`--current`) mode & strict mode validation to OpenShift AI playbook CI validator |
| **[stoa-platform/stoa](https://github.com/stoa-platform/stoa)** | Kubernetes Probes & API/MCP Gateway (`Apache-2.0`) | [#3671](https://github.com/stoa-platform/stoa/pull/3671) — Added 17-test Kubernetes `/health/live`, `/health/startup`, `/health/ready` & Vault readiness suite (`94.74%` coverage) |
| **[rknightion/meraki-dashboard-exporter](https://github.com/rknightion/meraki-dashboard-exporter)** | Prometheus & OpenTelemetry Network Exporter (`Apache-2.0`) | [#1295](https://github.com/rknightion/meraki-dashboard-exporter/pull/1295) — Checked structured HTTP status before caching 404 no-repeaters in mesh collector |
| **[Kamer96/agent-ram-gate](https://github.com/Kamer96/agent-ram-gate)** | Prometheus / OpenMetrics CLI (`MIT`) | [#12](https://github.com/Kamer96/agent-ram-gate/pull/12) — Added `status --format prometheus` text exposition (`# HELP` / `# TYPE` gauges) & parser/live-slot tests |
| **[AWeber-Imbi/imbi](https://github.com/AWeber-Imbi/imbi)** | Service Catalog / Platform Engineering (`BSD-3-Clause`) | [#1570](https://github.com/AWeber-Imbi/imbi/pull/1570) — Isolated inherited `POSTHOG_*` telemetry env vars across platform service catalog test suites |
| **[Siddhant-K-code/agent-trace](https://github.com/Siddhant-K-code/agent-trace)** | GitHub Actions CI/CD Verification (`MIT` · `136★`) | [#751](https://github.com/Siddhant-K-code/agent-trace/pull/751) — Annotated check runs and commit statuses completing after PR `merged_at` across JSON/cache/text/Markdown |
| **[aniketatgithub/oncall-skills](https://github.com/aniketatgithub/oncall-skills)** | SRE Change-Safety Scanner (`MIT`) | [#11](https://github.com/aniketatgithub/oncall-skills/pull/11) — Added 5 deterministic SQL migration plan-text risk rules with comment & multi-line `WHERE` guards |
| **[esploro-group/bondfoundry](https://github.com/esploro-group/bondfoundry)** | Docker Compose Hardening (`MIT`) | [#25](https://github.com/esploro-group/bondfoundry/pull/25) — Bound all 9 host-published Docker Compose service ports explicitly to `127.0.0.1` loopback |
| **[esploro-group/regulog](https://github.com/esploro-group/regulog)** | DevSecOps FastAPI Auth Hardening (`MIT` / `Apache-2.0`) | [#76](https://github.com/esploro-group/regulog/pull/76) — Switched `AuthMiddleware` bearer token verification to constant-time `hmac.compare_digest` with full auth test suite |
| **[zb-ss/servonaut](https://github.com/zb-ss/servonaut)** | Cloud / SSH Server Vault TUI (`MIT` · `33★`) | [#417](https://github.com/zb-ss/servonaut/pull/417) — Kept requester details & changed-identity security warning visible in `VaultMemberApprovalModal` at 100×30 |
| **[reillywalter/win-dev-doctor](https://github.com/reillywalter/win-dev-doctor)** | DevOps Workstation & Docker Diagnostics (`MIT`) | [#608](https://github.com/reillywalter/win-dev-doctor/pull/608) — Added `--process <name>` filter to `wdd ports` across table/JSON/count/docker/verbose/watch modes |
| **[aws-samples/sample-collaborative-ai-dlc](https://github.com/aws-samples/sample-collaborative-ai-dlc)** | AWS Terraform / ECR (`MIT-0`) | [#858](https://github.com/aws-samples/sample-collaborative-ai-dlc/pull/858) — Configured ECR `force_delete` for all non-prod Terraform environments |

#### Active DevOps, Cloud & SRE PRs *(In Review)*

| Repository | Stack & Domain | Open PR |
| :--- | :--- | :--- |
| **[HolmesGPT/holmesgpt](https://github.com/HolmesGPT/holmesgpt)** | CNCF Sandbox SRE Agent · Grafana Loki (`Apache-2.0` · `4.1k★`) | [#2836](https://github.com/HolmesGPT/holmesgpt/pull/2836) — Preserve `"metric"` series labels for LogQL matrix/vector queries *(CNCF EasyCLA & DCO green)* |
| **[ansible-collections/cloud.terraform](https://github.com/ansible-collections/cloud.terraform)** | Official Ansible Collection · Terraform/OpenTofu (`GPL-3.0` · `140★`) | [#231](https://github.com/ansible-collections/cloud.terraform/pull/231) — Add air-gapped `lockfile` & `plugin_paths` options to `terraform_state` inventory plugin *(Zuul CI green)* |
| **[loophalt/loophalt](https://github.com/loophalt/loophalt)** | DevSecOps / CI-CD Supply-Chain Scanner (`MIT` · `53★`) | [#1202](https://github.com/loophalt/loophalt/pull/1202) — New rule `GHA004` (`CWE-829`) detecting GitHub Actions `uses:` pinned to mutable branches (`@main`/`@master`) |
| **[graalsystems/tranibor](https://github.com/graalsystems/tranibor)** | Kubernetes API Pod · Prometheus `/metrics` (`Apache-2.0`) | [#3257](https://github.com/graalsystems/tranibor/pull/3257) — Initialize valid zero-count `+Inf` histogram buckets on startup so `/metrics` returns 200 on first scrape |
| **[prawalpokharel/dsb-criticality](https://github.com/prawalpokharel/dsb-criticality)** | OpenTelemetry Distributed Tracing (`MIT`) | [#5](https://github.com/prawalpokharel/dsb-criticality/pull/5) — Add OTLP JSON (`resourceSpans`) trace loader matching Jaeger microservice criticality rankings |
| **[srtab/daiv](https://github.com/srtab/daiv)** | DevSecOps Container Sandbox Security (`Apache-2.0`) | [#1981](https://github.com/srtab/daiv/pull/1981) — Preserve `is_secret` env shadowing & redact secrets in `bash_tool` without mutating container fingerprints |
| **[shipmill/shipmill](https://github.com/shipmill/shipmill)** | GitHub Actions CI/CD PR Gate (`MIT`) | [#2971](https://github.com/shipmill/shipmill/pull/2971) — Deduplicate `statusCheckRollup` via `newest_entries()` so concurrency-cancelled runs don't trip `CHECKS_FAILED` |
| **[containerbase/base](https://github.com/containerbase/base)** | Docker Base Image Tooling (`MIT` · `63★`) | [#8728](https://github.com/containerbase/base/pull/8728) — Initialize `DockerPrepareService` before symlinking `~/.docker` & preserve `cli-plugins` errors |
| **[dstackai/dstack](https://github.com/dstackai/dstack)** | Cloud / Kubernetes / GPU Orchestration (`MPL-2.0` · `2.3k★`) | [#4643](https://github.com/dstackai/dstack/pull/4643) — Classify delayed JarvisLabs capacity failures as `NoCapacityError` for `no-capacity` retries |
| **[stoa-platform/stoa](https://github.com/stoa-platform/stoa)** | Kubernetes API & MCP Gateway (`Apache-2.0`) | [#3753](https://github.com/stoa-platform/stoa/pull/3753) — Add 12 unit tests for Control Plane API global exception handlers (`409`/`503`/`502`/`500`/`422` credential redaction) |
| **[xaviercallens/SocrateAI-Scientific-CryptoShield](https://github.com/xaviercallens/SocrateAI-Scientific-CryptoShield)** | Terraform / GCP Cloud KMS DevSecOps (`MIT`) | [#29](https://github.com/xaviercallens/SocrateAI-Scientific-CryptoShield/pull/29) — Flag Terraform `google_kms_crypto_key` symmetric keys missing or exceeding 365-day `rotation_period` |
| **[ShashankS1011/advanced-hybrid-rag](https://github.com/ShashankS1011/advanced-hybrid-rag)** | Prometheus / Grafana Alloy Observability (`MIT`) | [#62](https://github.com/ShashankS1011/advanced-hybrid-rag/pull/62) — Add Prometheus text exposition format (`0.0.4`) and content negotiation to `GET /metrics` |
| **[Konfirm-xyz/konfirm-backend](https://github.com/Konfirm-xyz/konfirm-backend)** | Docker Container Security Hardening (`MIT`) | [#548](https://github.com/Konfirm-xyz/konfirm-backend/pull/548) — Harden API (`USER node`) and Rust reconciler (`USER reconciler` UID 10001) runtime Dockerfiles |
| **[Dfunder/stellarAid-api](https://github.com/Dfunder/stellarAid-api)** | Kubernetes Liveness/Readiness Probes (`MIT`) | [#1403](https://github.com/Dfunder/stellarAid-api/pull/1403) — Memoize `package.json` metadata in `getAppIdentity()` to eliminate synchronous disk I/O on health probes |

---

### 🌍 Selected External Open-Source Contributions

#### Institutional & High-Star Repositories

| Repository | License | Merged PRs & Highlights |
| :--- | :--- | :--- |
| **[ChrisTitusTech/winutil](https://github.com/ChrisTitusTech/winutil)** | MIT | [#5320](https://github.com/ChrisTitusTech/winutil/pull/5320) — Re-added WinDirStat to the Windows Install catalog with 48×48 icon & WPF catalog validation *(34k+★)* |
| **[jeremyckahn/chitchatter](https://github.com/jeremyckahn/chitchatter)** | GPL-2.0 | [#704](https://github.com/jeremyckahn/chitchatter/pull/704), [#688](https://github.com/jeremyckahn/chitchatter/pull/688) — Download-origin spoofing fix across file offers/inline media & canonical infohash magnet URI comparison *(2.3k★)* |
| **[Nano-Collective/nanocoder](https://github.com/Nano-Collective/nanocoder)** | Open | [#2391](https://github.com/Nano-Collective/nanocoder/pull/2391) — Record auto-compacted and malformed-retry model calls in `/usage` and `/stats` |
| **[ClawBio/ClawBio](https://github.com/ClawBio/ClawBio)** | Open | [#1020](https://github.com/ClawBio/ClawBio/pull/1020) — Count non-ref alleles accurately in `parse_vcf_matrix` for multi-allelic VCF calls |
| **[Cygnux-Labs/Tracekit](https://github.com/Cygnux-Labs/Tracekit)** | MIT | [#1264](https://github.com/Cygnux-Labs/Tracekit/pull/1264) — Optional `notices.view_url` for remote channel links & regression tests *(1k★)* |
| **[open-nvr/open-nvr](https://github.com/open-nvr/open-nvr)** | AGPL-3.0 | [#1080](https://github.com/open-nvr/open-nvr/pull/1080) — Case-insensitive substring matching for audit-log filters |
| **[brekkylab/backlot](https://github.com/brekkylab/backlot)** | Apache-2.0 | **8 merged PRs** ([#1880](https://github.com/brekkylab/backlot/pull/1880), [#1822](https://github.com/brekkylab/backlot/pull/1822), [#1734](https://github.com/brekkylab/backlot/pull/1734)–[#1671](https://github.com/brekkylab/backlot/pull/1671)) — Real-API parity for GitHub, Gmail, Google Drive, Jira JQL dates, and Confluence `expand=homepage` & CQL search |
| **[prapaa-ai/agav](https://github.com/prapaa-ai/agav)** | Apache-2.0 | **4 merged PRs** ([#1058](https://github.com/prapaa-ai/agav/pull/1058), [#1057](https://github.com/prapaa-ai/agav/pull/1057), [#1055](https://github.com/prapaa-ai/agav/pull/1055), [#1014](https://github.com/prapaa-ai/agav/pull/1014)) — GitHub tool pagination limits, `/skills info`, Windows path grouping, Vitest config detection |
| **[Vette1123/movies-streaming-platform](https://github.com/Vette1123/movies-streaming-platform)** | MIT | **3 merged PRs** ([#327](https://github.com/Vette1123/movies-streaming-platform/pull/327), [#322](https://github.com/Vette1123/movies-streaming-platform/pull/322), [#314](https://github.com/Vette1123/movies-streaming-platform/pull/314)) — Vitest suites for filter options, subtitle languages, and `onIdle`/`onIdleAfterLoad` scheduling |
| **[bloomberg/causal-ts](https://github.com/bloomberg/causal-ts)** | GPL-3.0 | [#140](https://github.com/bloomberg/causal-ts/pull/140) — Fix NumPy 2 `DeprecationWarning` in RCOT permutation path |
| **[unicef/adt-studio](https://github.com/unicef/adt-studio)** | AGPL-3.0 | [#1235](https://github.com/unicef/adt-studio/pull/1235) — Accessibility & frontend pipeline cleanup |
| **[srpadmanabhuni/agentest](https://github.com/srpadmanabhuni/agentest)** | Apache-2.0 | **4 merged PRs + Co-Maintainer** ([#926](https://github.com/srpadmanabhuni/agentest/pull/926), [#757](https://github.com/srpadmanabhuni/agentest/pull/757), [#743](https://github.com/srpadmanabhuni/agentest/pull/743), [#715](https://github.com/srpadmanabhuni/agentest/pull/715), Casebook [#853](https://github.com/srpadmanabhuni/agentest/issues/853)) — OTLP quickstart docs, structured tool-result recipients (`T4-003`), failure-disclosure rules |
| **[PureCutCNC/purecutcnc](https://github.com/PureCutCNC/purecutcnc)** | Apache-2.0 | [#1299](https://github.com/PureCutCNC/purecutcnc/pull/1299), [#1298](https://github.com/PureCutCNC/purecutcnc/pull/1298) — Project-unit drilling clearance conversion & trochoidal minimum cut width rounding |
| **[FROWNINGdev/orm-lens](https://github.com/FROWNINGdev/orm-lens)** | MIT | [#331](https://github.com/FROWNINGdev/orm-lens/pull/331) — Recognize `django-solo`, `django-tree-queries`, and `django-treebeard` model bases |
| **[FranciscoJBrito/WizardJS](https://github.com/FranciscoJBrito/WizardJS)** | MIT | **3 merged PRs** ([#51](https://github.com/FranciscoJBrito/WizardJS/pull/51), [#49](https://github.com/FranciscoJBrito/WizardJS/pull/49), [#42](https://github.com/FranciscoJBrito/WizardJS/pull/42)) — Electron Help menu links, renderer-to-main i18n locale sync, dev-only i18next logging |

#### Repeat-Contributor Streaks & Active Developer Tools

| Repository | License | Merged PRs & Highlights |
| :--- | :--- | :--- |
| **[cre8tivoz/cauldron](https://github.com/cre8tivoz/cauldron)** | MIT | **10 merged PRs** ([#104](https://github.com/cre8tivoz/cauldron/pull/104)–[#80](https://github.com/cre8tivoz/cauldron/pull/80)) — Layout insertion, parser/diff edge cases, schema hashing, atomic temp files, axe-core accessibility |
| **[omarelshamy25x/shamy-arabic-nlp](https://github.com/omarelshamy25x/shamy-arabic-nlp)** & **[shamy-hijri](https://github.com/omarelshamy25x/shamy-hijri)** | MIT | **8 merged PRs** ([shamy-hijri#61](https://github.com/omarelshamy25x/shamy-hijri/pull/61), [shamy-arabic-nlp#282](https://github.com/omarelshamy25x/shamy-arabic-nlp/pull/282)–[#238](https://github.com/omarelshamy25x/shamy-arabic-nlp/pull/238)) — Arabizi lexicon expansion, classifier validation, normalizer guards, Hijri CLI |
| **[ClientCaptain/clientcaptain](https://github.com/ClientCaptain/clientcaptain)** | MIT | **7 merged PRs** ([#32](https://github.com/ClientCaptain/clientcaptain/pull/32), [#30](https://github.com/ClientCaptain/clientcaptain/pull/30)–[#10](https://github.com/ClientCaptain/clientcaptain/pull/10)) — CLI export, exponential backoff retries (SDK & CLI), `--csv` export, `--version` flag |
| **[AndManGames/SaldoLens](https://github.com/AndManGames/SaldoLens)** | MIT | **6 merged PRs** ([#38](https://github.com/AndManGames/SaldoLens/pull/38)–[#32](https://github.com/AndManGames/SaldoLens/pull/32)) — English contributor quickstart, synthetic DKB demo CSV fixture, PII-safe German CSV errors, cp1252 & Chrome suites |
| **[himanshu5trpth/test-the-tests](https://github.com/himanshu5trpth/test-the-tests)** | MIT | **5 merged PRs** ([#10](https://github.com/himanshu5trpth/test-the-tests/pull/10)–[#6](https://github.com/himanshu5trpth/test-the-tests/pull/6)) — `ttt import` `mutmut`/`cosmic-ray` SQLite adapters, `--jobs` parallel sandbox worker pool, AST mutation operators |
| **[thomaslrw/breachflag](https://github.com/thomaslrw/breachflag)** | MIT | **5 merged PRs** ([#120](https://github.com/thomaslrw/breachflag/pull/120)–[#77](https://github.com/thomaslrw/breachflag/pull/77)) — Security check guides & compliance scanner docs |
| **[gadshushan3030/pacebeep](https://github.com/gadshushan3030/pacebeep)** | MIT | **5 merged PRs** ([#82](https://github.com/gadshushan3030/pacebeep/pull/82)–[#74](https://github.com/gadshushan3030/pacebeep/pull/74)) — iOS VoiceOver accessibility, configurable timezone, workout notes, OAuth MCP resource URL |
| **[matteoespo/omni-local-llm](https://github.com/matteoespo/omni-local-llm)** | MIT | **4 merged PRs** ([#70](https://github.com/matteoespo/omni-local-llm/pull/70), [#58](https://github.com/matteoespo/omni-local-llm/pull/58), [#57](https://github.com/matteoespo/omni-local-llm/pull/57), [#51](https://github.com/matteoespo/omni-local-llm/pull/51)) — `pick --markdown`, multi-GPU NVIDIA VRAM aggregation, `models --json`, `fit --plain` *(shipped in `v0.7.1`)* |
| **[Ammmae0x/asyncvet](https://github.com/Ammmae0x/asyncvet)** | MIT | **4 merged PRs** ([#38](https://github.com/Ammmae0x/asyncvet/pull/38), [#36](https://github.com/Ammmae0x/asyncvet/pull/36), [#34](https://github.com/Ammmae0x/asyncvet/pull/34), [#21](https://github.com/Ammmae0x/asyncvet/pull/21)) — Deterministic stdlib AST fuzz suite, `anyio`/`trio`/executor offloads, runtime DNS guard |
| **[JheysonJhordyHuarauyaRiquelme/sprocguard](https://github.com/JheysonJhordyHuarauyaRiquelme/sprocguard)** | MIT | **4 merged PRs** ([#40](https://github.com/JheysonJhordyHuarauyaRiquelme/sprocguard/pull/40), [#36](https://github.com/JheysonJhordyHuarauyaRiquelme/sprocguard/pull/36), [#35](https://github.com/JheysonJhordyHuarauyaRiquelme/sprocguard/pull/35), [#30](https://github.com/JheysonJhordyHuarauyaRiquelme/sprocguard/pull/30)) — `capture_cases` MCP tool, `--table` filter & MCP `explain_errors` *(shipped in `v0.4.0`)* |
| **[caudal-labs/caudal](https://github.com/caudal-labs/caudal)** | Apache-2.0 | **2 merged PRs** ([#64](https://github.com/caudal-labs/caudal/pull/64), [#51](https://github.com/caudal-labs/caudal/pull/51)) — Shared `recall()` API across `Store`/`Server` & LangGraph score-seeding fix |
| **[evalvcr/evalvcr](https://github.com/evalvcr/evalvcr)** | MIT | **2 merged PRs** ([#52](https://github.com/evalvcr/evalvcr/pull/52), [#38](https://github.com/evalvcr/evalvcr/pull/38)) — SARIF 2.1.0 SSRF URL guard & adversarial hardening *(v0.2 Roadmap shout-out)* |
| **More Recent Merges** | MIT / Apache-2.0 | [grokmap#67](https://github.com/Aadithya-kl/grokmap/pull/67) (`status --top 0` unlimited mode), [Omnix-CLI#196](https://github.com/Omnix-hq/Omnix-CLI/pull/196) (`MemoryManager` zero-limit fix), [wordtide#196](https://github.com/Jatinprajapati7869/wordtide/pull/196) (`hidden` subtree skip), [tonoplast#24](https://github.com/tonoplast-labs/tonoplast/pull/24) (DuckDB SQL multi-GRN reconciliation), [review-ledger#11](https://github.com/javadzareei/review-ledger/pull/11) (JSON Schema export), [fastify6-check#6](https://github.com/jesusborobia3/fastify6-check/pull/6), [deckstream#146](https://github.com/hffgzktbcc-blip/deckstream/pull/146), [faultwire#22](https://github.com/Malbeck100/faultwire/pull/22), [Zentro-#168](https://github.com/Ayaan-20-11/Zentro-/pull/168), [flypi#37](https://github.com/kestrel-research/flypi/pull/37), [OpenWick#15](https://github.com/openwickhq/OpenWick/pull/15) *(adopted in `v0.6.0`)* |

---

### 🚀 Open-Source Ecosystem & Packages

| Project | Category | Description |
| :--- | :--- | :--- |
| **[keyboard-cheat-codes](https://github.com/techkayacodes/keyboard-cheat-codes)** | Flagship Web App | Interactive 3D mechanical keyboard playground, procedural Web Audio switch synthesizer, and developer shortcut trainer ([keyboardcheat.codes](https://keyboardcheat.codes)). |
| **[keycast-overlay](https://github.com/techkayacodes/keycast-overlay)** · **[Windows](https://github.com/techkayacodes/keycast-overlay-windows)** · **[macOS](https://github.com/techkayacodes/keycast-overlay-macos)** | Cross-Platform Desktop | Translucent, click-through live keystroke HUD overlays built natively for Wayland/Linux (Python), Windows (Python), and macOS (Swift). |
| **[claude-code-mech-hooks](https://github.com/techkayacodes/claude-code-mech-hooks)** | Claude Code Utility | Drop-in Claude Code (`~/.claude/settings.json`) hooks generator with mechanical keyboard switch acoustic cues (`thock`, `clack`, `clicky`) for `Stop` and `Notification` events. |
| **[mcp-keymap-inspector](https://github.com/techkayacodes/mcp-keymap-inspector)** | MCP Server & Tooling | Keybinding conflict auditor and Model Context Protocol (MCP) tool helper for inspecting VS Code, Cursor, and Windsurf `keybindings.json` files. |
| **[mech-switch-synth](https://github.com/techkayacodes/mech-switch-synth)** | npm Audio Library | Zero-dependency procedural Web Audio synthesizer for realistic mechanical keyboard switch acoustics ([`npm i mech-switch-synth`](https://www.npmjs.com/package/mech-switch-synth)). |
| **[hotkey-shield](https://github.com/techkayacodes/hotkey-shield)** | JavaScript Library | Cross-platform keyboard shortcut normalizer (`Mod+Shift+P`), OS-aware keycap symbol formatter, and browser-reserved shortcut collision detector. |
| **[dev-shortcuts-cli](https://github.com/techkayacodes/dev-shortcuts-cli)** | CLI & Registry | Terminal keyboard shortcut cheat-sheet CLI and programmatic registry for **Claude Code**, **VS Code**, **Vim/Neovim**, **tmux**, and **Chrome DevTools**. |
| **[astro-kbd](https://github.com/techkayacodes/astro-kbd)** | UI Component | Zero-dependency 3D mechanical `<kbd>` keycap HTML/CSS renderer for Astro and modern web documentation. |
| **[qmk-svg-card](https://github.com/techkayacodes/qmk-svg-card)** | CLI & SVG Generator | Zero-dependency QMK / VIA keymap JSON-to-SVG keyboard layout diagram generator for documentation and GitHub READMEs. |

---

### 🤝 Contributing & Collaboration

Looking for a welcoming open-source project to contribute to? Check out our open [`good first issue`](https://github.com/techkayacodes/keyboard-cheat-codes/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) tickets on **Keyboard Cheat Codes** — or reach out for remote DevOps/SRE roles, freelance sprints, OSS maintenance, and developer-tooling collaborations!
