# MCS26_CVnPAI_SensorFusion

## Introduction

**Calibration-Resilient and Efficient Multi-Modal 3D Object Detection: Benchmarking State-Space Global Fusion vs. Graph-Aligned BEV Fusion under Sensor Misalignment.**

Group research project for *Computer Vision & Perceptive AI* (VGU, MCS 2026–2027), evaluating linear-complexity state-space fusion (`MambaFusion`) against graph-aligned BEV fusion (`GraphBEV`) and `BEVFusion`/`IS-Fusion` baselines on `nuScenes` under extrinsic calibration drift and sensor corruptions.

## Status

**Progress:** 🟨⬜⬜⬜⬜⬜ *(G1 In Progress · 0 / 6 Completed)*  
*Legend: 🟢 Done · 🟡 In Progress · ⚪ Planned · 🔴 Blocked*

| Milestone | Target Date | Status |
|---|---|---|
| **G1** — Group & Research Proposal | 24 Dec 2026 | 🟡 In Progress |
| **G2** — Literature Review & SOTA Analysis | 14 Jan 2027 | ⚪ Planned |
| **G3** — Research Questions & Experimental Design | 21 Jan 2027 | ⚪ Planned |
| **G4** — Implementation & Preliminary Results | 17 Feb 2027 | ⚪ Planned |
| **G5** — Final Submission | 02 Mar 2027 | ⚪ Planned |
| **G6** — Presentation & Individual Defence | 03–04 Mar 2027 | ⚪ Planned |

Detailed deliverable, repository, and milestone tracking is maintained in [Plan Tracking](https://tuoihm.github.io/MCS26_CVnPAI_SensorFusion/overview/plan/).

## Navigation

### Documentation Site (Material for MkDocs)
- [Project Home](https://tuoihm.github.io/MCS26_CVnPAI_SensorFusion/) — Overview & research pipeline
- [Results Report](https://tuoihm.github.io/MCS26_CVnPAI_SensorFusion/results/) — Canonical 10-section report (G1–G5)
- [Topic Proposal (G1)](https://tuoihm.github.io/MCS26_CVnPAI_SensorFusion/overview/proposal/) — Topic, core papers, datasets & benchmarks
- [Team](https://tuoihm.github.io/MCS26_CVnPAI_SensorFusion/overview/team/) — Members & task division
- [Plan Tracking](https://tuoihm.github.io/MCS26_CVnPAI_SensorFusion/overview/plan/) — G1–G6 roadmap & deliverables
- [Literature (G2)](https://tuoihm.github.io/MCS26_CVnPAI_SensorFusion/literature/) — 8–12 paper survey & close readings
- [Experiments (G3–G5)](https://tuoihm.github.io/MCS26_CVnPAI_SensorFusion/experiments/) — Design, benchmarks & results
- [Docs Guide](https://tuoihm.github.io/MCS26_CVnPAI_SensorFusion/docs-guide/) — Markdown authoring & local preview (`mkdocs serve`)

### Repository Folders
- [`docs/`](docs/) — Pure Markdown documentation (`mkdocs-awesome-nav`)
- [`configs/`](configs/) — Model & perturbation configs
- [`src/`](src/) — Misalignment, corruption & profiling code
- [`scripts/`](scripts/) — Setup & reproduction scripts
- [`report/`](report/) — Short VGU PDF & defence slides
