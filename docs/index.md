# Calibration-Resilient and Efficient Multi-Modal 3D Object Detection

**Benchmarking State-Space Global Fusion vs. Graph-Aligned BEV Fusion under Sensor Misalignment**

!!! info "Project Status — Milestone G1 (Proposal)"
    **Progress:** 🟨⬜⬜⬜⬜⬜ *(G1 In Progress · Due 24 December 2026, 23:59 Vietnam time)*  
    **Course:** Computer Vision & Perceptive AI (30% Weight) · Master Computer Science, Vietnamese-German University (VGU) · **Lecturer:** Thanh-Sach Le (`ltsach@hcmut.edu.vn`)

Autonomous vehicles rely on **LiDAR–Camera 3D sensor fusion** to pair metric 3D geometry with dense semantic context. Yet real-world deployments inevitably face **extrinsic calibration drift** (vibration, thermal expansion, mounting offsets) alongside tight embedded latency budgets. This group research project systematically reproduces and benchmarks **State-Space Global BEV Fusion (`MambaFusion`, ICCV 2025 Highlight)** against **Graph-Aligned BEV Fusion (`GraphBEV`, ECCV 2024)** and foundational **`BEVFusion` / `IS-Fusion`** baselines on **nuScenes** under clean and perturbed conditions.

---

## Explore the Project

<div class="grid cards" markdown>

-   :material-file-document-check-outline:{ .lg .middle } **G1 — Topic Proposal**

    ---

    Selected research topic (Option A), problem motivation, 5 verified core papers, datasets, benchmarks, and preliminary RQs.

    [:octicons-arrow-right-24: Read Proposal](overview/proposal.md)

-   :material-chart-box-outline:{ .lg .middle } **Canonical Results Report (G1–G5)**

    ---

    The single living 10-section academic report required by `group.pdf` Sec. 8–9, updated progressively across every milestone.

    [:octicons-arrow-right-24: Open Results Report](results/index.md)

-   :material-account-group-outline:{ .lg .middle } **Team & Plan Tracking**

    ---

    4-member VGU roster, four-way task division, G1–G6 colored progress schedule, compute plan, and risk matrix.

    [:octicons-arrow-right-24: View Team](overview/team.md) · [:octicons-arrow-right-24: View Plan Tracking](overview/plan.md)

-   :material-book-open-page-variant-outline:{ .lg .middle } **Literature, Experiments & Docs Guide**

    ---

    G2 8–12 paper survey matrix, 8-point close-reading templates, G3–G5 experimental protocols, and Markdown authoring guide.

    [:octicons-arrow-right-24: Literature](literature/index.md) · [:octicons-arrow-right-24: Experiments](experiments/index.md) · [:octicons-arrow-right-24: Docs Guide](docs-guide/index.md)

</div>

---

## Research Pipeline Overview

```mermaid
flowchart LR
    subgraph Inputs["Synchronized Inputs (nuScenes)"]
        LiDAR["32-Beam LiDAR Point Cloud"]
        Cam["6 Surround-View Cameras"]
        Calib["Extrinsic Matrix T (R, t)"]
    end

    subgraph Probing["Controlled Probing Suite (G3–G4)"]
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

## Official Submission Artefacts

Per Section 8 of the course brief (`group.pdf`), all graded work is hosted on GitHub and linked from every team member's personal GitHub Pages site:

| # | Artefact | Status | Location |
|---|---|---|---|
| 1 | **Results Page** (Full 10-section report, updated G1–G5) | 🟡 Active (v1.0 — G1) | [Canonical Results Report](results/index.md) |
| 2 | **Short PDF Report** (VGU record with clickable links) | ⚪ Planned (G5 — 2 Mar 2027) | `report/` *(to be added at G5)* |
| 3 | **Shared Team Code Repository** (Source, configs, scripts) | 🟡 Initialized (G1) | [github.com/tuoihm/MCS26_CVnPAI_SensorFusion](https://github.com/tuoihm/MCS26_CVnPAI_SensorFusion) |
| 4 | **YouTube Presentation Video** (~10 minutes) | ⚪ Planned (G5 — 2 Mar 2027) | *(to be published at G5)* |

---

## Milestone Progress (G1–G6)

*Legend: 🟢 Done · 🟡 In Progress · ⚪ Planned · 🔴 Blocked — All deadlines at 23:59 Vietnam time (UTC+7).*

| Code | Deadline | Milestone | Status |
|---|---|---|---|
| **G1** | 24 Dec 2026 | Group & Research Proposal | 🟡 In Progress |
| **G2** | 14 Jan 2027 | Literature Review & SOTA Analysis | ⚪ Planned |
| **G3** | 21 Jan 2027 | Research Questions & Experimental Design | ⚪ Planned |
| **G4** | 17 Feb 2027 | Implementation & Preliminary Results | ⚪ Planned |
| **G5** | 02 Mar 2027 | Final Submission | ⚪ Planned |
| **G6** | 03–04 Mar 2027 | Presentation & Individual Defence | ⚪ Planned |
