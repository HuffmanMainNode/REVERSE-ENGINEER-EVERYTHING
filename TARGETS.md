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
| Research workflow | [OPEN-RESEARCH-GRID](https://github.com/HuffmanMainNode/OPEN-RESEARCH-GRID) | Python CLI and registry tests; latest observed CI run passed. |
| Target registry | [REVERSE-ENGINEERING-TARGETS](https://github.com/HuffmanMainNode/REVERSE-ENGINEERING-TARGETS) | Local validator and initial CI passed; no automated collection or multi-user service. |
| Distributed agent architecture | [OPEN-DISTRIBUTED-AGENT-FABRIC](https://github.com/HuffmanMainNode/OPEN-DISTRIBUTED-AGENT-FABRIC) | Architecture and ecosystem documentation; no runtime released. |
| Binary reverse-engineering workbench | [Huffman Reverse Intelligence](https://github.com/HuffmanMainNode/Huffman-Reverse-Intelligence) | Pre-alpha design PR; EGIR algorithm specification only; no analysis engine released. |

## Current register

No individual commercial or technical product target has yet been formally assessed. The repositories above are campaign infrastructure and research workstreams, not completed target reconstructions. Submit target nominations through GitHub Issues.
