# 2027 campaign roadmap

This roadmap is intentionally broad. Work is selected through evidence, feasibility, lawful access, and community need—not simply because a target is prominent.

## Public portfolio — HUFFMANMAINNODE-2027

**Master portfolio:** https://github.com/HuffmanMainNode/HUFFMANMAINNODE-2027

The public portfolio is now established as the master directory for 2027 projects, status definitions, engineering standards, release policy, research pipeline, community participation, and public accountability. It is public by design. It excludes private operational notes and internal records.

The portfolio is not a substitute for project repositories. Each software project retains its own source, tests, documentation, issue history, and releases. The portfolio records links and accurate status.

## Flagship foundation — OPEN-CAPABILITY-LAB

**Public repository:** [OPEN-CAPABILITY-LAB](https://github.com/HuffmanMainNode/OPEN-CAPABILITY-LAB)

Purpose: develop a reusable, Linux-first framework for investigating documented technology capabilities and independently implementing, testing, benchmarking, and releasing legitimate open alternatives.

### Initial scaffold — verified

The initial repository includes a Python CLI for creating and structurally validating research dossiers, automated tests, Ubuntu CI, and project documentation. The initial CI run [#1](https://github.com/HuffmanMainNode/OPEN-CAPABILITY-LAB/actions/runs/53041729284) passed all Python 3.11, 3.12, and 3.13 matrix jobs.

### Hardening increment — CI verified

The repository has since received:
- Safer dossier creation: exclusive file creation, refusal to overwrite existing files and symlinks, restrictive file permissions, and explicit I/O error handling.
- Additional regression tests for symlink protection and invalid UTF-8.
- A cryptographic engineering standard covering threat models, vetted primitives, key lifecycle, nonce rules, signature verification, algorithm agility, and adversarial testing.
- A security assurance pack defining evidence requirements, release gates, failure handling, and supply-chain controls.
- An evidence provenance data pack for source identity, access basis, claims, confidence, integrity references, and limitations.
- Expanded CI smoke checks for the installed CLI and dossier lifecycle.

**Verification evidence:** hardening commit [41eb24f](https://github.com/HuffmanMainNode/OPEN-CAPABILITY-LAB/commit/41eb24fb996e25f41884cd4eb29831a75c79d3a1) passed GitHub Actions run [#17](https://github.com/HuffmanMainNode/OPEN-CAPABILITY-LAB/actions/runs/53042089767). All three Ubuntu matrix jobs (Python 3.11, 3.12, and 3.13) passed installation, dependency consistency, tests, and installed-command/dossier smoke checks.

### Flagship milestones

- [x] Create public repository
- [x] Establish initial project documentation and license
- [x] Add initial dossier generator and structural validator
- [x] Add initial automated tests
- [x] Verify initial Ubuntu CI matrix on Python 3.11, 3.12, and 3.13
- [x] Add cryptographic engineering, security assurance, and evidence provenance standards
- [x] Harden dossier creation and add regression tests
- [x] Expand CI with installed-command smoke checks
- [x] Verify the latest hardening commit in CI; all matrix jobs and smoke checks passed
- [ ] Run installation and CLI checks in a separate clean Linux environment
- [ ] Implement machine-readable dossier schema and evidence provenance validation
- [ ] Select one narrow, high-value capability for reconstruction
- [ ] Build and validate the first independent implementation
- [ ] Publish reproducible benchmark results and a versioned release

## Repository-wide engineering baseline

Every campaign repository must have an explicit threat model, secure defaults, documented data handling, dependency and license review, meaningful negative tests, reproducible build/test instructions, and a complete evidence pack. Cryptography must be designed and reviewed to established standards where relevant; custom cryptographic primitives are prohibited. A project must not add cryptography gratuitously when it does not serve a real security requirement.

A release is blocked by unresolved critical or high-severity defects, failing required checks, unresolved sensitive-data exposure, unclear rights or provenance, or public claims unsupported by evidence. Failures must be recorded, root-caused, fixed, regression-tested, and rerun. A green badge is evidence only for the checks that actually ran, not a security certification.

## Workstream A — Everyday developer capabilities

Investigate coding assistance, code review, debugging, testing, repository intelligence, documentation, API tooling, and development environments.

## Workstream B — AI access and infrastructure

Investigate local inference, model quantization, model evaluation, routing, retrieval, memory, and efficient deployment.

## Workstream C — Agents and swarm systems

Investigate agent orchestration, coordination, messaging, task delegation, tool interfaces, persistence, and distributed execution.

## Workstream D — Enterprise and automation

Investigate workflow automation, scheduling, integration, monitoring, data pipelines, and operational tooling.

## Workstream E — Research and intelligence

Investigate reproducible research workflows, public-source intelligence tooling, data normalization, knowledge graphs, and reporting systems.

## Workstream F — Infrastructure and interoperability

Investigate deployment, observability, configuration management, APIs, protocols, formats, and documented hardware interfaces.

## Workstream G — Defensive security

Investigate authorized security testing, dependency analysis, software supply-chain verification, configuration auditing, and defensive monitoring.

## Delivery stages

1. **Nominate:** collect a concrete capability and user problem.
2. **Qualify:** assess demand, feasibility, lawful research basis, and existing alternatives.
3. **Research:** publish a concise dossier with sources and known limitations.
4. **Build:** create an independent implementation with a narrow acceptance scope.
5. **Validate:** test on Linux, document commands and results, and review security and licensing.
6. **Release:** publish source, license, installation, tests, and limitations.
7. **Improve:** accept issues, contributions, independent benchmarks, and alternative implementations.

## Campaign tracking rule

Every material project decision, target selection, build milestone, validation result, release, pause, or change in direction must be reflected in this public roadmap and in the private Base Camp execution records. Public entries must distinguish proposed, in-progress, verified, and released work. The private lab may hold operational detail; the public roadmap must contain an accurate public summary and links where appropriate.

## Propose a target

Open a GitHub issue describing the product or capability, the problem it creates for users, public research sources, and the behavior an open implementation should provide.


## 2026-12-31 verification update

The public project index and target register were refreshed with newer evidence:

- OPEN-RESEARCH-GRID commit `6df1935a1706516714c71a3c0423240f27b8e775` passed run [#53084336662](https://github.com/HuffmanMainNode/OPEN-RESEARCH-GRID/actions/runs/53084336662): six Linux/Windows jobs across Python 3.10–3.12. The registry now bounds JSON reads to 1 MiB, rejects duplicate keys, uses a no-follow final-component open where supported, checks record metadata for changes during reads, and validates HTTP(S) source URLs more strictly.
- REVERSE-ENGINEERING-TARGETS commit `7b904285f639ca9a7e3b36a188953868544009a2` passed run [#53084292196](https://github.com/HuffmanMainNode/REVERSE-ENGINEERING-TARGETS/actions/runs/53084292196): six Linux/Windows jobs across Python 3.11–3.13. The registry rejects duplicate JSON keys and reads at most 1 MiB + 1 byte before rejecting oversized records.
- ZERG Task Contracts, Hive Core, and Resource Governor now link to newer Linux/Windows Python 3.11–3.13 matrix runs #53082729954, #53082734018, and #53082738476 in the public project index and target register.
- HRI's public repository remains pre-alpha design/documentation-only. Private parser work is not represented as a public implementation or release.

These results verify the tested registry behaviors only. They do not prove that submitted research claims are true, eliminate every filesystem race, authorize target access, or turn the ZERG local components into a distributed network.


### Target registry follow-up — exact-head verification

The target registry advanced again after the earlier public status update. Commit `83debe01dc6957d7834c8e268f71d216944f31e8` uses descriptor-based bounded reads, requests final-component no-follow opening where supported, checks regular-file status and modification metadata, and rejects duplicate JSON keys. Exact-head CI [#53084911647](https://github.com/HuffmanMainNode/REVERSE-ENGINEERING-TARGETS/actions/runs/53084911647) passed all six Linux/Windows Python 3.11–3.13 jobs. The change reduces final-component link and input-size risks but does not prove every parent-path or filesystem race is eliminated.


## Open development team program

The OPEN-DISTRIBUTED-AGENT-FABRIC workstream now has a published operating-model specification: [Open Development Team Operating System](https://github.com/HuffmanMainNode/OPEN-DISTRIBUTED-AGENT-FABRIC/blob/main/docs/OPEN-DEVELOPMENT-TEAM-OPERATING-SYSTEM.md).

The objective is an open, self-hostable engineering organization for human developers and transparent agent workers—not an agent marketplace. It defines specialist work cells across architecture, product intake, engineering, DevOps, security, cryptography, QA, independent review, documentation, community, release/supply chain, and reliability/agent care.

Core requirements:
- Capability-aware and explainable task allocation, concurrency control, queue fairness, cooldown, maintenance, handoff, and quarantine.
- Task contracts with acceptance criteria, budgets, permissions, evidence, and review gates.
- Independent code review and release verification; no agent can self-approve protected work.
- Linux-first reproducible DevOps, test evidence, SBOM, provenance, checksums, and rollback.
- Discord and Telegram for community/support workflows; X for human-approved outbound announcements. These adapters cannot bypass internal authorization or trigger arbitrary execution.
- Honest identity: agents are disclosed as agents and never impersonate human developers.
- Provider independence and self-hostable/local options; no mandatory paid orchestration platform.

Implementation must extend the existing ZERG Task Contracts, Hive Core, Resource Governor, Observatory, OIX, and Open-Swarm foundations after an interface consolidation audit. Avoid a second competing scheduler.

**Current status:** architecture/documentation only. No enterprise team runtime, scheduler expansion, or social adapter has been implemented. ODAF still lacks an OSI-approved license; license selection and third-party notice review are prerequisites to describing it as open-source redistribution-ready.


## Community operations and developer-team communications

The OIX shared layer now has a bounded community message normalizer, reusable webhook verification primitives for Discord/Telegram/X, and a local SQLite review inbox. The public design and limits are documented in [OIX Community Channel Adapters](https://github.com/HuffmanMainNode/Open-Intelligence-Exchange/blob/main/docs/COMMUNITY-CHANNEL-ADAPTERS.md).

Implemented in the current working branch, pending exact-head CI:
- Discord HTTP interaction Ed25519 signature verification and timestamp freshness.
- Telegram webhook secret-token constant-time comparison.
- X raw-body HMAC verification and signed CRC challenge validation.
- Idempotent local community inbox with pending/approved/rejected review states.
- Every normalized message remains untrusted and execution-disabled, even after review approval.

Not yet implemented:
- Live HTTP webhook server, Discord PING/PONG endpoint, Telegram webhook/polling service, X webhook endpoint.
- Authenticated moderator identity and role-based moderation.
- Platform event replay/deduplication integration and attachment handling.
- Outbound notifications or publishing adapters.

X API access is pay-per-use under current official pricing. The platform must keep X API automation optional and preserve a manual, human-approved publishing path. Discord and Telegram bot credentials are operator-managed secrets and must never enter repository content or task prompts.
