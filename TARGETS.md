# Public target register

This is the public intake register. It is not a claim that listed targets have been selected, reverse engineered, or implemented.

## Status definitions

- **Proposed:** nominated; not yet assessed.
- **Assessing:** demand, sources, rights, feasibility, and alternatives are being reviewed.
- **Researching:** a documented research dossier is in progress.
- **Building:** an independent implementation is underway.
- **Validating:** tests and reproducibility checks are underway.
- **Released:** public source and release documentation are available.
- **Paused:** blocked by resources, rights, authorization, or technical constraints.
- **Closed:** not proceeding; rationale documented.

## Nomination format

| Field | Details |
|---|---|
| Target ID | T-0001, T-0002, etc. |
| Product / capability | What should be investigated? |
| User problem | Who is blocked and how? |
| Public sources | Documentation, papers, demos, permitted APIs |
| Desired outcome | What should an independent implementation do? |
| Constraints | Rights, safety, data, hardware, maintenance |
| Status | Proposed / Assessing / Researching / Building / Validating / Released |

## Initial flagship project

| Field | Details |
|---|---|
| Project | [OPEN-CAPABILITY-LAB](https://github.com/HuffmanMainNode/OPEN-CAPABILITY-LAB) |
| Role | Reusable framework for capability investigation and independent reconstruction |
| Status | IN DEVELOPMENT — scaffold and initial CI verified; no target reconstruction is claimed |
| Platform direction | Linux-first |
| First proof | One narrow, independently implemented capability with reproducible tests and a benchmark |
| Tracking | Public milestones mirrored in the private Base Camp |

## Campaign workstreams

These repositories provide campaign infrastructure and research workstreams. They are not claims that the technologies they study have already been independently reproduced.

| Workstream | Repository | Verified public state |
|---|---|---|
| Research workflow | [OPEN-RESEARCH-GRID](https://github.com/HuffmanMainNode/OPEN-RESEARCH-GRID) | Python CLI and registry tests; 1 MiB bounded record reads, duplicate-key rejection, final-component no-follow open where supported, modification checks, and strict HTTP(S) URL validation; Linux/Windows Python 3.10–3.12 matrix passed [run #53084336662](https://github.com/HuffmanMainNode/OPEN-RESEARCH-GRID/actions/runs/53084336662). |
| Target registry | [REVERSE-ENGINEERING-TARGETS](https://github.com/HuffmanMainNode/REVERSE-ENGINEERING-TARGETS) | Local validator with strict URL/date/symlink validation, duplicate-key rejection, and bounded reads (1 MiB + 1 byte); Linux/Windows Python 3.11–3.13 matrix passed [run #53084292196](https://github.com/HuffmanMainNode/REVERSE-ENGINEERING-TARGETS/actions/runs/53084292196); no automated collection or multi-user service. |
| Distributed agent architecture | [OPEN-DISTRIBUTED-AGENT-FABRIC](https://github.com/HuffmanMainNode/OPEN-DISTRIBUTED-AGENT-FABRIC) | Architecture and ecosystem documentation; no runtime released. |
| Binary reverse-engineering workbench | [Huffman Reverse Intelligence](https://github.com/HuffmanMainNode/Huffman-Reverse-Intelligence) | Pre-alpha design PR; EGIR and benchmark methodology specifications only; no analysis engine released. |

### Existing ZERG execution foundations

These are separate reusable infrastructure components. They do not yet form a networked, decentralized swarm.

| Component | Repository | Verified public state |
|---|---|---|
| Task contracts | [ZERG-TASK-CONTRACTS](https://github.com/HuffmanMainNode/ZERG-TASK-CONTRACTS) | JSON Schema contract/receipt validation and write-conflict checks; Linux/Windows Python 3.11–3.13 matrix passed all six jobs: [run #53075893393](https://github.com/HuffmanMainNode/ZERG-TASK-CONTRACTS/actions/runs/53082729954). |
| Local scheduler | [ZERG-HIVE-CORE](https://github.com/HuffmanMainNode/ZERG-HIVE-CORE) | SQLite task queue, worker registry, dependencies, leases, conflict-aware claims, signed receipt acceptance; Linux/Windows Python 3.11–3.13 matrix passed all six jobs: [run #53075898258](https://github.com/HuffmanMainNode/ZERG-HIVE-CORE/actions/runs/53082734018). Not a peer-to-peer network. |
| Process supervision | [ZERG-RESOURCE-GOVERNOR](https://github.com/HuffmanMainNode/ZERG-RESOURCE-GOVERNOR) | Local subprocess wall-clock supervision and POSIX CPU/address-space limits; Linux/Windows Python 3.11–3.13 matrix passed all six jobs: [run #53076008106](https://github.com/HuffmanMainNode/ZERG-RESOURCE-GOVERNOR/actions/runs/53082738476). Windows hard CPU/memory limits, filesystem isolation, and network egress controls are not implemented. |
| Agent continuity | [ZERG-AGENT-CONTINUITY-CENTER](https://github.com/HuffmanMainNode/ZERG-AGENT-CONTINUITY-CENTER) | Schema and documentation foundation; no executable continuity service in the inspected tree. |
| Worker kit | [ZERG-WORKER-KIT](https://github.com/HuffmanMainNode/ZERG-WORKER-KIT) | Skill/manifest schemas and examples; no worker runtime in the inspected tree. |

The private Base Camp integration map records the current component boundaries and HRI integration sequence. Public status remains limited to what is verified.

## Current register

No individual commercial or technical product target has yet been formally assessed. The repositories above are campaign infrastructure and research workstreams, not completed target reconstructions. Submit target nominations through GitHub Issues.


## 2026-12-31 verification refresh

The research and target registries received additional untrusted-input hardening. The exact Linux/Windows CI runs linked above passed their configured Python matrices. These checks establish the behavior exercised by those tests; they do not establish that registry contents are true, that target access is authorized, or that every filesystem race is eliminated.

The ZERG evidence links above now point to the newer recorded Linux/Windows Python 3.11–3.13 matrix runs. Their roles remain distinct: contract validation, local SQLite scheduling, and local process supervision. Together they are not yet a distributed swarm.
