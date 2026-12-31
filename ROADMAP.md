# 2027 campaign roadmap

This roadmap is intentionally broad. Work is selected through evidence, feasibility, lawful access, and community need—not simply because a target is prominent.

## Flagship foundation — OPEN-CAPABILITY-LAB

**Public repository:** [OPEN-CAPABILITY-LAB](https://github.com/HuffmanMainNode/OPEN-CAPABILITY-LAB)

Purpose: develop a reusable, Linux-first framework for investigating documented technology capabilities and independently implementing, testing, benchmarking, and releasing legitimate open alternatives.

The initial repository scaffold has been created. It includes a Python CLI for generating and structurally validating capability dossiers, a test suite, Ubuntu-based CI configuration, architecture and methodology documentation, contribution and security guidance, and a project license.

**Current status:** initial implementation committed; CI and test results must be observed before the scaffold is described as validated. No proprietary capability has yet been independently reconstructed. The first demonstration target remains to be selected.

### Flagship milestones

- [x] Create public repository
- [x] Establish initial project documentation and license
- [x] Add initial dossier generator and structural validator
- [x] Add automated tests
- [x] Configure Ubuntu-only CI
- [ ] Verify CI passes on the default branch
- [ ] Add machine-readable dossier schema and evidence provenance
- [ ] Select one narrow, high-value capability for reconstruction
- [ ] Build and validate the first independent implementation
- [ ] Publish reproducible benchmark results and a versioned release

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

## Selection criteria

Targets are considered using:
- Number and type of people who could benefit
- Severity of the access or cost barrier
- Feasibility of an independent implementation
- Technical and legal research constraints
- Potential to run locally or on modest hardware
- Maintenance burden and long-term usefulness
- Relevance to other open-source work

## Campaign tracking rule

Every material project decision, target selection, build milestone, validation result, release, pause, or change in direction must be reflected in this public roadmap and in the private Base Camp execution records. Public entries must distinguish proposed, in-progress, verified, and released work. The private lab may hold operational detail; the public roadmap must contain an accurate public summary and links where appropriate.

## Current status

The campaign has moved from repository setup into the first foundational implementation. OPEN-CAPABILITY-LAB has an initial CLI scaffold. CI validation and selection of the first capability target are next. No reverse-engineering target is marked complete until an independent implementation and supporting evidence are publicly available.

## Propose a target

Open a GitHub issue describing the product or capability, the problem it creates for users, public research sources, and the behavior an open implementation should provide.
