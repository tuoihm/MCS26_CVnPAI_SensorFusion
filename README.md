# MCS26 Computer Vision and Perceptive AI - Sensor Fusion

## Introduction

**Calibration-Resilient and Efficient Multi-Modal 3D Object Detection: Benchmarking State-Space Global Fusion vs. Graph-Aligned BEV Fusion under Sensor Misalignment.**

An open multi-modal 3D perception research project proposing a comparative study of state-space global BEV fusion (`MambaFusion`) and graph-aligned BEV fusion (`GraphBEV`) alongside foundational LiDAR–Camera baselines on `nuScenes`.

## Status

**Progress:** 🟨🟨⬜⬜⬜ *(Proposal + Literature Review & SOTA Analysis)*  
*Legend: 🟢 Done · 🟡 In Progress · ⚪ To be updated · 🔴 Blocked*

| Stage | Status |
|---|---|
| **Research Proposal** | 🟡 In Progress |
| **Literature Review & State-of-the-Art Analysis** | 🟡 In Progress |
| **Research Questions & Experimental Design** | ⚪ To be updated |
| **Implementation & Preliminary Results** | ⚪ To be updated |
| **Final Report & Release** | ⚪ To be updated |

See [Project Roadmap](https://tuoihm.github.io/MCS26_CVnPAI_SensorFusion/overview/plan/) for full stage status.

## Navigation

### Documentation
- [Home](https://tuoihm.github.io/MCS26_CVnPAI_SensorFusion/) — Overview & resources
- [Technical Report](https://tuoihm.github.io/MCS26_CVnPAI_SensorFusion/results/) — Structured 10-section report
- [Research Proposal](https://tuoihm.github.io/MCS26_CVnPAI_SensorFusion/overview/proposal/) — Topic, problem, core papers & expected datasets
- [Contributors](https://tuoihm.github.io/MCS26_CVnPAI_SensorFusion/overview/team/) — Members & initial task division
- [Project Roadmap](https://tuoihm.github.io/MCS26_CVnPAI_SensorFusion/overview/plan/) — Phases & repository structure
- [Literature](https://tuoihm.github.io/MCS26_CVnPAI_SensorFusion/literature/) — Initial 8-paper reading list & assignments *(Close readings & SOTA analysis in progress)*
- [Experiments](https://tuoihm.github.io/MCS26_CVnPAI_SensorFusion/experiments/) — Experiments & results *(To be updated)*
- [Docs Guide](https://tuoihm.github.io/MCS26_CVnPAI_SensorFusion/docs-guide/) — Markdown authoring, Git/review workflow & local preview

### Repository Folders
- [`docs/`](docs/) — Pure Markdown documentation (`mkdocs-material`)
- [`configs/`](configs/) — Model & experiment configs *(To be updated)*
- [`src/`](src/) — Source code *(To be updated)*
- [`scripts/`](scripts/) — Setup & evaluation scripts *(To be updated)*
- [`report/`](report/) — Summary PDF & slides *(To be updated)*

## Local Preview

Start a local live-reload server to preview the documentation site:

```bash
python3 -m venv .venv-docs
source .venv-docs/bin/activate   # Windows: .venv-docs\Scripts\activate
pip install -r requirements-docs.txt
mkdocs serve
```

Then open **http://127.0.0.1:8000** in your browser.  
To validate all links and build output strictly (same check as CI):

```bash
mkdocs build --strict
```
