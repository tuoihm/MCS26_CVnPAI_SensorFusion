# MCS26 Computer Vision and Perceptive AI - Sensor Fusion

## Introduction

**Calibration-Resilient and Efficient Multi-Modal 3D Object Detection: Benchmarking State-Space Global Fusion vs. Graph-Aligned BEV Fusion under Sensor Misalignment.**

An open multi-modal 3D perception research project evaluating linear-complexity state-space fusion (`MambaFusion`) against graph-aligned BEV fusion (`GraphBEV`) and `BEVFusion`/`IS-Fusion` baselines on `nuScenes` under extrinsic calibration drift and sensor corruptions.

## Status

**Progress:** 🟨⬜⬜⬜⬜ *(Proposal Stage)*  
*Legend: 🟢 Done · 🟡 In Progress · ⚪ Planned · 🔴 Blocked*

| Stage | Status |
|---|---|
| **Research Proposal & Scope** | 🟡 In Progress |
| **Literature Survey & Paper Analysis** | ⚪ Planned |
| **Experimental Design & Perturbation Suite** | ⚪ Planned |
| **Reproduction & Benchmarking** | ⚪ Planned |
| **Final Technical Report & Release** | ⚪ Planned |

Full technical roadmap and reproducibility checklist: [Project Roadmap](https://tuoihm.github.io/MCS26_CVnPAI_SensorFusion/overview/plan/).

## Navigation

### Documentation
- [Home](https://tuoihm.github.io/MCS26_CVnPAI_SensorFusion/) — Overview & research pipeline
- [Technical Report](https://tuoihm.github.io/MCS26_CVnPAI_SensorFusion/results/) — Full research report
- [Research Proposal](https://tuoihm.github.io/MCS26_CVnPAI_SensorFusion/overview/proposal/) — Topic, problem & core references
- [Contributors](https://tuoihm.github.io/MCS26_CVnPAI_SensorFusion/overview/team/) — Contributors & research tracks
- [Project Roadmap](https://tuoihm.github.io/MCS26_CVnPAI_SensorFusion/overview/plan/) — Phases, stack & reproducibility
- [Literature](https://tuoihm.github.io/MCS26_CVnPAI_SensorFusion/literature/) — Survey matrix & paper analyses
- [Experiments](https://tuoihm.github.io/MCS26_CVnPAI_SensorFusion/experiments/) — Benchmarks, protocol & results
- [Docs Guide](https://tuoihm.github.io/MCS26_CVnPAI_SensorFusion/docs-guide/) — Markdown authoring & local preview (`mkdocs serve`)

### Repository Folders
- [`docs/`](docs/) — Pure Markdown documentation (`mkdocs-material`)
- [`configs/`](configs/) — Model & perturbation configs
- [`src/`](src/) — Misalignment, corruption & profiling code
- [`scripts/`](scripts/) — Setup & evaluation scripts
- [`report/`](report/) — Summary PDF & presentation slides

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
