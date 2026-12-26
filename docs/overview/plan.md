# Project Roadmap

!!! info "Current Stage"
    **Progress:** 🟨🟨⬜⬜⬜ *(Proposal + Literature Review & SOTA Analysis)* · *Legend: 🟢 Done · 🟡 In Progress · ⚪ To be updated · 🔴 Blocked*

```mermaid
flowchart LR
    P1["1. Research Proposal"] --> P2["2. Literature Review"]
    P2 --> P3["3. Experimental Design"]
    P3 --> P4["4. Implementation & Results"]
    P4 --> P5["5. Final Report & Release"]
```

---

## 1. Research Phases

| Phase | High-Level Scope | Status |
|---|---|---|
| **1. Research Proposal** | Team roster, proposed topic, problem & motivation, 4 core relevant papers, expected datasets & benchmarks, initial division of tasks. | 🟡 In Progress |
| **2. Literature Review & SOTA Analysis** | Survey of 8 papers (4 Close Readings + 4 Literature Reviews across 4 PICs), comparative analysis, and open research gaps. | 🟡 In Progress |
| **3. Research Questions & Experimental Design** | Formal research questions & hypotheses, baselines, fair evaluation protocol, and probing plan. | ⚪ To be updated |
| **4. Implementation & Preliminary Results** | Runnable shared codebase, published baseline reproduction, comparative experiments, and initial analysis. | ⚪ To be updated |
| **5. Final Report & Release** | Complete Technical Report, reproducible repository, summary PDF, slides, and presentation video. | ⚪ To be updated |

---

## 2. Paper Assignment Plan (PIC Matrix)

Each PIC is assigned **1 Close Reading paper** (all 4 strictly LiDAR + Camera on `nuScenes`) and **1 Literature Review paper** across our 8-paper reading list:

| PIC | Close Reading (Core Reference) | Literature Review Paper | Modality Coverage | Review Status |
|---|---|---|---|---|
| **Hoang Minh Tuoi** | **MambaFusion** (ICCV 2025) | **RCBEVDet / ++** (CVPR 2024) | LiDAR+Camera / Camera+Radar | 🟡 In Progress |
| **Hoang Nguyen An Binh** | **GraphBEV** (ECCV 2024) | **L4DR** (AAAI 2025) | LiDAR+Camera / LiDAR+4D Radar | 🟡 In Progress |
| **Nguyen Van Dung** | **IS-Fusion** (CVPR 2024) | **CCF** (CVPR 2026) | LiDAR+Camera / LiDAR+Camera | 🟡 In Progress |
| **Trinh Minh Khoi** | **CoreNet** (Info. Fusion 2025) | **FastBEVFusion** (ROBOT 2026) | LiDAR+Camera / LiDAR+Camera | 🟡 In Progress |

---

## 3. Repository Structure

```text
MCS26_CVnPAI_SensorFusion/
├── .github/workflows/pages.yml  # Automated MkDocs build & GitHub Pages deploy
├── mkdocs.yml                   # Material for MkDocs & awesome-nav configuration
├── requirements-docs.txt        # Documentation build dependencies
├── README.md                    # Repository entry point
├── docs/                        # Markdown documentation
│   ├── index.md                 # Project Home
│   ├── overview/                # Research Proposal, Contributors, Roadmap
│   ├── results/                 # Technical Report (/results/)
│   ├── literature/              # Literature Review (8-paper list & PIC matrix)
│   ├── experiments/             # Experiments & Results (To be updated)
│   └── docs-guide/              # Markdown authoring guide & templates
├── configs/                     # Model & experiment configs (To be updated)
├── src/                         # Source code (To be updated)
├── scripts/                     # Setup & evaluation scripts (To be updated)
└── report/                      # Summary PDF & slides (To be updated)
```

---

## 4. Technical Environment & Reproducibility Plan

*To be updated.*
