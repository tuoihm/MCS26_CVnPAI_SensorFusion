# Technical Report

!!! info "Current Stage — Proposal & Literature Review (SOTA Analysis)"
    This report is updated progressively across project phases. **Research Proposal** and **Literature Review & SOTA Analysis** are currently *In Progress* (with Proposal deliverables populated and full literature close readings underway). Sections belonging to upcoming phases are marked *To be updated*.  
    Companion pages: [Research Proposal](../overview/proposal.md) · [Contributors & Roles](../overview/team.md) · [Project Roadmap](../overview/plan.md) · [Literature Review](../literature/index.md) · [Experiments](../experiments/index.md)

---

## 1. Title and Abstract

**Proposed Title:** *Calibration-Resilient and Efficient Multi-Modal 3D Object Detection: Benchmarking State-Space Global Fusion vs. Graph-Aligned BEV Fusion under Sensor Misalignment*

**Abstract:** *To be updated.*

---

## 2. Introduction

Autonomous vehicles depend on accurate 3D object detection to localize surrounding vehicles, pedestrians, cyclists, and static obstacles. Cameras provide dense semantic and appearance cues but lack direct metric depth, whereas LiDAR provides accurate 3D geometry but becomes sparse at long range and lacks rich semantic texture. Unified **Bird's-Eye-View (BEV) LiDAR–Camera fusion** bridges both modalities in a shared spatial representation, yet two practical challenges limit reliable on-road deployment:

1. **Calibration Drift in Real-World Operation:** Multi-sensor camera-to-BEV projection relies on accurate LiDAR-to-camera extrinsic calibration. During real-world driving, mechanical vibration, road shocks, mounting tolerances, and thermal variation gradually perturb extrinsic parameters, causing cross-modal feature misalignment that degrades 3D detection—especially for small and vulnerable road users.
2. **Global Context Efficiency vs. Alignment Resilience:** Recent state-space global fusion approaches such as **MambaFusion** [1] pursue high clean-scene accuracy with linear computational complexity, whereas alignment-focused designs tackle cross-modal projection failures from complementary angles—**GraphBEV** [2] explicitly compensates for local depth and global BEV misalignment under extrinsic calibration noise, while **CoreNet** [4] resolves 1-to-many point–pixel ray projection ambiguity and classification-versus-regression sub-task suppression. Comparing how these contrasting LiDAR–Camera paradigms behave under clean and misaligned conditions—alongside their computational cost—is directly relevant to designing safe, real-time autonomous perception systems.

---

## 3. Related Work and State-of-the-Art Analysis

### 3.1 Initial Relevant Papers (4 Core References)

All 4 core references focus on **LiDAR + Camera 3D object detection on `nuScenes`**, with 1 close-reading **Person In Charge (PIC)** assigned per paper:

| # | Paper | Venue & Year | Relevance to Proposed Topic | PIC | Links |
|---|---|---|---|---|---|
| 1 | **MambaFusion** [1] — H. Wang, J. Gao, W. Hu, Z. Zhang | ICCV 2025 (Highlight) | Linear-complexity state-space (SSM) dense global LiDAR–Camera BEV fusion preserving Z-axis height cues. | Hoang Minh Tuoi | [arXiv:2507.04369](https://arxiv.org/abs/2507.04369) · [GitHub](https://github.com/AutoLab-SAI-SJTU/MambaFusion) |
| 2 | **GraphBEV** [2] — Z. Song et al. | ECCV 2024 | Explicitly addresses LiDAR–Camera feature misalignment via local depth-graph alignment (`LocalAlign`) and learnable global BEV offset compensation (`GlobalAlign`). | Hoang Nguyen An Binh | [arXiv:2403.11848](https://arxiv.org/abs/2403.11848) · [GitHub](https://github.com/adept-thu/GraphBEV) |
| 3 | **IS-Fusion** [3] — J. Yin et al. | CVPR 2024 (Highlight) | Combines hierarchical scene-level BEV context with instance-guided foreground fusion; strong multi-modal reference baseline. | Nguyen Van Dung | [arXiv:2403.15241](https://arxiv.org/abs/2403.15241) · [GitHub](https://github.com/yinjunbo/IS-Fusion) |
| 4 | **CoreNet** [4] — Y. Li, Y. Yang, Z. Lei | Info. Fusion 2025 | Dual-stream 2D-to-BEV transformation resolving 1-to-many point–pixel ray misalignment and decoupled classification/regression queries. | Trinh Minh Khoi | [arXiv:2501.06550](https://arxiv.org/abs/2501.06550) · [GitHub](https://github.com/liyih/CoreNet) |

*(Foundational baseline referenced for `GraphBEV`: **BEVFusion** [9]. For the full 8-paper initial reading list—adding **FastBEVFusion** [5], **CCF** [6], **L4DR** [7], and **RCBEVDet / ++** [8]—and PIC assignments, see [Literature Review](../literature/index.md).)*

### 3.2 Full Literature Survey, Close Readings, and Comparative Analysis

*In progress — see [Literature Review](../literature/index.md) for the 8-paper reading list and PIC assignments.*

---

## 4. Research Questions and Hypotheses

*To be updated.*

---

## 5. Methodology and Experimental Design

### 5.1 Expected Datasets and Benchmarks

- **Expected Dataset:** **nuScenes** [10] — large-scale autonomous driving benchmark with 6 surround-view cameras, 32-beam LiDAR, and 3D bounding-box annotations across 10 object classes (`v1.0-mini` expected for initial setup and `v1.0-val` for evaluation).
- **Expected Benchmarks & Evaluation Axes:**
    - **3D Detection Accuracy:** Standard nuScenes detection metrics (`mAP`, `NDS`, and localization/orientation error components).
    - **Calibration-Misalignment & Sensor-Corruption Robustness:** Controlled evaluation under LiDAR-to-camera extrinsic perturbations and camera degradation.
    - **Computational Efficiency:** Inference speed (`FPS`), GPU memory footprint (`VRAM`), and model parameter count.

### 5.2 Detailed Experimental Protocol and Baselines

*To be updated.*

---

## 6. Experimental Results

*To be updated.*

---

## 7. Analysis and Discussion

*To be updated.*

---

## 8. Limitations and Ethical Considerations

*To be updated.*

---

## 9. Conclusion and Future Work

*To be updated.*

---

## 10. References

1. H. Wang, J. Gao, W. Hu, and Z. Zhang, *"MambaFusion: Height-Fidelity Dense Global Fusion for Multi-modal 3D Object Detection,"* in **ICCV 2025 (Highlight)**, [arXiv:2507.04369](https://arxiv.org/abs/2507.04369). Code: [AutoLab-SAI-SJTU/MambaFusion](https://github.com/AutoLab-SAI-SJTU/MambaFusion).
2. Z. Song, L. Yang, S. Xu, L. Liu, D. Xu, C. Jia, F. Jia, and L. Wang, *"GraphBEV: Towards Robust BEV Feature Alignment for Multi-Modal 3D Object Detection,"* in **ECCV 2024**, [arXiv:2403.11848](https://arxiv.org/abs/2403.11848). Code: [adept-thu/GraphBEV](https://github.com/adept-thu/GraphBEV).
3. J. Yin, J. Shen, R. Chen, W. Li, R. Yang, P. Frossard, and W. Wang, *"IS-Fusion: Instance-Scene Collaborative Fusion for Multimodal 3D Object Detection,"* in **CVPR 2024 (Highlight)**, [arXiv:2403.15241](https://arxiv.org/abs/2403.15241). Code: [yinjunbo/IS-Fusion](https://github.com/yinjunbo/IS-Fusion).
4. Y. Li, Y. Yang, and Z. Lei, *"CoreNet: Conflict Resolution Network for Point-Pixel Misalignment and Sub-Task Suppression of 3D LiDAR-Camera Object Detection,"* **Information Fusion**, 2025, [arXiv:2501.06550](https://arxiv.org/abs/2501.06550). Code: [liyih/CoreNet](https://github.com/liyih/CoreNet).
5. T. Sanitz, E. Gülsoylu, S. Frintrop, and C. Wilms, *"FastBEVFusion: Simple Multi-Modal Fusion for 3D Object Detection at 50 FPS,"* in **ROBOT 2026 / arXiv 2026**, [arXiv:2610.37153](https://arxiv.org/abs/2610.37153).
6. Y. Wu, K. Wang, Y. Pan, and N. Zhao, *"CCF: Complementary Collaborative Fusion for Domain Generalized Multi-Modal 3D Object Detection,"* in **CVPR 2026**, [arXiv:2603.23276](https://arxiv.org/abs/2603.23276). Code: [IMPL-Lab/CCF](https://github.com/IMPL-Lab/CCF).
7. X. Huang et al., *"L4DR: LiDAR-4DRadar Fusion for Weather-Robust 3D Object Detection,"* in **AAAI 2025 (Oral)**, [arXiv:2408.03677](https://arxiv.org/abs/2408.03677). Code: [ylwhxht/L4DR](https://github.com/ylwhxht/L4DR).
8. Z. Lin et al., *"RCBEVDet: Radar-camera Fusion in Bird's Eye View for 3D Object Detection"* (and extended *RCBEVDet++*), in **CVPR 2024** / arXiv 2024, [arXiv:2403.16440](https://arxiv.org/abs/2403.16440) · [arXiv:2409.04979](https://arxiv.org/abs/2409.04979). Code: [VDIGPKU/RCBEVDet](https://github.com/VDIGPKU/RCBEVDet).
9. Z. Liu, H. Tang, A. Amini, X. Yang, H. Mao, D. Rus, and S. Han, *"BEVFusion: Multi-Task Multi-Sensor Fusion with Unified Bird's-Eye View Representation,"* in **IEEE ICRA 2023**, [arXiv:2205.13542](https://arxiv.org/abs/2205.13542). Code: [mit-han-lab/bevfusion](https://github.com/mit-han-lab/bevfusion).
10. H. Caesar et al., *"nuScenes: A Multimodal Dataset for Autonomous Driving,"* in **CVPR 2020**, [arXiv:1903.11027](https://arxiv.org/abs/1903.11027).

---

## Author Contributions (Initial Division of Tasks)

| PIC | Close Reading (1 Paper) | Literature Review (1 Paper) | Initial Division of Tasks |
|---|---|---|---|
| **Hoang Minh Tuoi** | **MambaFusion** [1] (ICCV 2025) | **RCBEVDet / ++** [8] (CVPR 2024) | Project lead; repository & documentation setup; `MambaFusion` close reading, reproduction, and efficiency profiling |
| **Hoang Nguyen An Binh** | **GraphBEV** [2] (ECCV 2024) | **L4DR** [7] (AAAI 2025) | `GraphBEV` close reading (`BEVFusion` [9] baseline reference), reproduction, and experimental design lead |
| **Nguyen Van Dung** | **IS-Fusion** [3] (CVPR 2024) | **CCF** [6] (CVPR 2026) | `IS-Fusion` close reading & baseline reference; calibration-misalignment and sensor-corruption evaluation setup |
| **Trinh Minh Khoi** | **CoreNet** [4] (Info. Fusion 2025) | **FastBEVFusion** [5] (ROBOT 2026) | LiDAR–Camera alignment & real-time BEV literature synthesis (`CoreNet`, `FastBEVFusion`), qualitative visualizations, and final report/presentation packaging |

---

## AI Disclosure Statement

AI writing and coding assistants were used during proposal preparation to assist with documentation structuring, English language editing, and verifying public citation links. All topic decisions, paper selections, and task assignments were reviewed and approved by the contributors. No experimental results or citations have been fabricated.
