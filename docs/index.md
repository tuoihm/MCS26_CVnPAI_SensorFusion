# Calibration-Resilient and Efficient Multi-Modal 3D Object Detection

**Benchmarking State-Space Global Fusion vs. Graph-Aligned BEV Fusion under Sensor Misalignment**

!!! info "Project Overview"
    An open multi-modal 3D perception research project evaluating how modern LiDAR–Camera Bird's-Eye-View (BEV) fusion architectures behave under real-world extrinsic calibration drift, sensor corruptions, and strict inference latency budgets.

Autonomous vehicles rely on **LiDAR–Camera 3D sensor fusion** to pair metric 3D geometry with dense semantic context. In practical deployments, however, sensor rigs experience **extrinsic calibration drift** (caused by mechanical vibration, thermal expansion, and mounting tolerances) alongside tight embedded compute constraints. This project reproduces and benchmarks **State-Space Global BEV Fusion (`MambaFusion`, ICCV 2025 Highlight)** against **Graph-Aligned BEV Fusion (`GraphBEV`, ECCV 2024)** and foundational **`BEVFusion` / `IS-Fusion`** baselines on **nuScenes** under clean and perturbed conditions.

---

## Explore the Project

<div class="grid cards" markdown>

-   :material-file-document-check-outline:{ .lg .middle } **Research Proposal**

    ---

    Problem statement, candidate research directions, 5 core references, planned datasets, probing benchmarks, and research hypotheses.

    [:octicons-arrow-right-24: Read Proposal](overview/proposal.md)

-   :material-chart-box-outline:{ .lg .middle } **Technical Report**

    ---

    Living 10-section research paper covering background, related work, experimental protocol, empirical results, analysis, and references.

    [:octicons-arrow-right-24: Open Technical Report](results/index.md)

-   :material-book-open-page-variant-outline:{ .lg .middle } **Literature & Experiments**

    ---

    Multi-modal 3D sensor fusion survey matrix, paper analysis notes, dataset specifications, perturbation suite, and benchmark tables.

    [:octicons-arrow-right-24: Literature](literature/index.md) · [:octicons-arrow-right-24: Experiments](experiments/index.md)

-   :material-account-group-outline:{ .lg .middle } **Contributors, Roadmap & Docs**

    ---

    Project contributors and research tracks, technical roadmap, reproducibility checklist, and Markdown authoring guide.

    [:octicons-arrow-right-24: Contributors](overview/team.md) · [:octicons-arrow-right-24: Roadmap](overview/plan.md) · [:octicons-arrow-right-24: Docs Guide](docs-guide/index.md)

</div>

---

## Research Pipeline

```mermaid
flowchart LR
    subgraph Inputs["Synchronized Inputs (nuScenes)"]
        LiDAR["32-Beam LiDAR Point Cloud"]
        Cam["6 Surround-View Cameras"]
        Calib["Extrinsic Matrix T (R, t)"]
    end

    subgraph Probing["Controlled Probing Suite"]
        Noise["Extrinsic Drift: Rot 0.5°–3.0° / Trans 0.1–0.5 m"]
        Corrupt["MultiCorrupt / Robo3D: Camera Blackout & Fog"]
    end

    subgraph Models["Contrasting Fusion Paradigms"]
        Mamba["MambaFusion (ICCV 2025) — Linear O(N) SSM Global BEV"]
        Graph["GraphBEV (ECCV 2024) — LocalAlign + GlobalAlign BEV"]
        Base["Baselines: BEVFusion (ICRA 2023) & IS-Fusion (CVPR 2024)"]
    end

    subgraph Eval["Unified Fair Evaluation (No TTA, Batch=1)"]
        Metrics["Accuracy: mAP, NDS, mATE, mAOE | Robustness: mRR | Cost: FPS, VRAM, Params"]
    end

    LiDAR --> Models
    Cam --> Corrupt --> Models
    Calib --> Noise --> Models
    Mamba --> Eval
    Graph --> Eval
    Base --> Eval
```

---

## Project Resources

| Resource | Status | Link |
|---|---|---|
| **Technical Report** | 🟡 Active | [Read Full Report](results/index.md) |
| **Summary PDF** | ⚪ Coming Soon | `report/` |
| **Source Code Repository** | 🟡 Active | [github.com/tuoihm/MCS26_CVnPAI_SensorFusion](https://github.com/tuoihm/MCS26_CVnPAI_SensorFusion) |
| **Presentation Video** | ⚪ Coming Soon | *To be published* |

---

## Research Progress

**Progress:** 🟨⬜⬜⬜⬜ *(Proposal Stage)* · *Legend: 🟢 Done · 🟡 In Progress · ⚪ Planned · 🔴 Blocked*

| Stage | Status |
|---|---|
| **Research Proposal & Scope** | 🟡 In Progress |
| **Literature Survey & Paper Analysis** | ⚪ Planned |
| **Experimental Design & Perturbation Suite** | ⚪ Planned |
| **Reproduction & Benchmarking** | ⚪ Planned |
| **Final Technical Report & Release** | ⚪ Planned |
