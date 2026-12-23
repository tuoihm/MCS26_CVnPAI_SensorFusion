# Research Proposal

## 1. Proposed Topic

**Calibration-Resilient and Efficient Multi-Modal 3D Object Detection: Benchmarking State-Space Global Fusion vs. Graph-Aligned BEV Fusion under Sensor Misalignment**

- **Domain:** Computer Vision & Perceptive AI — Multi-Modal 3D Perception for Autonomous Vehicles (LiDAR + Multi-View Camera Sensor Fusion).

---

## 2. Problem and Why It Matters

Autonomous vehicles depend on accurate 3D object detection to localize surrounding vehicles, pedestrians, cyclists, and static obstacles. Cameras provide dense semantic and appearance cues but lack direct metric depth, whereas LiDAR provides accurate 3D geometry but becomes sparse at long range and lacks rich semantic texture. Unified **Bird's-Eye-View (BEV) LiDAR–Camera fusion** bridges both modalities in a shared spatial representation, yet two practical challenges limit reliable on-road deployment:

1. **Calibration Drift in Real-World Operation:** Multi-sensor camera-to-BEV projection relies on accurate LiDAR-to-camera extrinsic calibration. During real-world driving, mechanical vibration, road shocks, mounting tolerances, and thermal variation gradually perturb extrinsic parameters, causing cross-modal feature misalignment that degrades 3D detection—especially for small and vulnerable road users.
2. **Global Context Efficiency vs. Alignment Resilience:** Recent state-space global fusion approaches such as **MambaFusion** pursue high clean-scene accuracy with linear computational complexity, whereas alignment-focused designs tackle cross-modal projection failures from complementary angles—**GraphBEV** explicitly compensates for local depth and global BEV misalignment under extrinsic calibration noise, while **CoreNet** resolves 1-to-many point–pixel ray projection ambiguity and classification-versus-regression sub-task suppression. Comparing how these contrasting LiDAR–Camera paradigms behave under clean and misaligned conditions—alongside their computational cost—is directly relevant to designing safe, real-time autonomous perception systems.

---

## 3. Relevant Papers (4 Core References)

All 4 core references focus on **LiDAR + Camera 3D object detection on `nuScenes`**, with 1 close-reading **Person In Charge (PIC)** assigned per paper:

| # | Paper | Venue & Year | Relevance to Proposed Topic | PIC | Links |
|---|---|---|---|---|---|
| 1 | **MambaFusion** — H. Wang, J. Gao, W. Hu, Z. Zhang, *"MambaFusion: Height-Fidelity Dense Global Fusion for Multi-modal 3D Object Detection"* | ICCV 2025 (Highlight) | Linear-complexity state-space (SSM) dense global LiDAR–Camera BEV fusion preserving Z-axis height cues. | Hoang Minh Tuoi | [arXiv:2507.04369](https://arxiv.org/abs/2507.04369) · [GitHub](https://github.com/AutoLab-SAI-SJTU/MambaFusion) |
| 2 | **GraphBEV** — Z. Song et al., *"GraphBEV: Towards Robust BEV Feature Alignment for Multi-Modal 3D Object Detection"* | ECCV 2024 | Explicitly addresses LiDAR–Camera feature misalignment via local depth-graph alignment (`LocalAlign`) and learnable global BEV offset compensation (`GlobalAlign`). | Hoang Nguyen An Binh | [arXiv:2403.11848](https://arxiv.org/abs/2403.11848) · [GitHub](https://github.com/adept-thu/GraphBEV) |
| 3 | **IS-Fusion** — J. Yin et al., *"IS-Fusion: Instance-Scene Collaborative Fusion for Multimodal 3D Object Detection"* | CVPR 2024 (Highlight) | Combines hierarchical scene-level BEV context with instance-guided foreground fusion; strong multi-modal reference baseline. | Nguyen Van Dung | [arXiv:2403.15241](https://arxiv.org/abs/2403.15241) · [GitHub](https://github.com/yinjunbo/IS-Fusion) |
| 4 | **CoreNet** — Y. Li, Y. Yang, Z. Lei, *"CoreNet: Conflict Resolution Network for Point-Pixel Misalignment and Sub-Task Suppression of 3D LiDAR-Camera Object Detection"* | Info. Fusion 2025 | Dual-stream 2D-to-BEV transformation resolving 1-to-many point–pixel ray misalignment and decoupled classification/regression queries. | Trinh Minh Khoi | [arXiv:2501.06550](https://arxiv.org/abs/2501.06550) · [GitHub](https://github.com/liyih/CoreNet) |

*(Foundational baseline referenced for `GraphBEV`: **BEVFusion**, Z. Liu et al., ICRA 2023 — [arXiv:2205.13542](https://arxiv.org/abs/2205.13542) · [GitHub](https://github.com/mit-han-lab/bevfusion).)*

For the full **8-paper initial reading list (2024–2026)** and per-member review assignments (including `FastBEVFusion`, `CCF`, `L4DR`, and `RCBEVDet / ++`), see [Literature Review](../literature/index.md).

---

## 4. Expected Datasets and Benchmarks

- **Expected Dataset:** **nuScenes** (H. Caesar et al., CVPR 2020, [arXiv:1903.11027](https://arxiv.org/abs/1903.11027)) — large-scale autonomous driving benchmark with 6 surround-view cameras, 32-beam LiDAR, and 3D bounding-box annotations across 10 object classes (`v1.0-mini` expected for initial setup and `v1.0-val` for evaluation).
- **Expected Benchmarks & Evaluation Axes:**
    - **3D Detection Accuracy:** Standard nuScenes detection metrics (`mAP`, `NDS`, and localization/orientation error components).
    - **Calibration-Misalignment & Sensor-Corruption Robustness:** Controlled evaluation under LiDAR-to-camera extrinsic perturbations and camera degradation.
    - **Computational Efficiency:** Inference speed (`FPS`), GPU memory footprint (`VRAM`), and model parameter count.
- **Detailed Experimental Protocol:** *To be updated.*

---

## 5. Team Members & First Division of Tasks

Each team member acts as **Person In Charge (PIC)** for **1 Close Reading paper (Core Reference)** and **1 Literature Review paper**, covering all 8 curated papers:

| PIC | Close Reading (1 Paper) | Literature Review (1 Paper) | Initial Division of Tasks |
|---|---|---|---|
| **Hoang Minh Tuoi** | **MambaFusion** (ICCV 2025) | **RCBEVDet / ++** (CVPR 2024) | Project lead; repository & documentation setup; `MambaFusion` close reading, reproduction, and efficiency profiling |
| **Hoang Nguyen An Binh** | **GraphBEV** (ECCV 2024) | **L4DR** (AAAI 2025) | `GraphBEV` close reading (`BEVFusion` baseline reference), reproduction, and experimental design lead |
| **Nguyen Van Dung** | **IS-Fusion** (CVPR 2024) | **CCF** (CVPR 2026) | `IS-Fusion` close reading & baseline reference; calibration-misalignment and sensor-corruption evaluation setup |
| **Trinh Minh Khoi** | **CoreNet** (Info. Fusion 2025) | **FastBEVFusion** (ROBOT 2026) | LiDAR–Camera alignment & real-time BEV literature synthesis (`CoreNet`, `FastBEVFusion`), qualitative visualizations, and final report/presentation packaging |

Full contributor details are listed on [Contributors & Roles](team.md).

---

## 6. AI Disclosure Statement

AI writing and coding assistants were used during proposal preparation to assist with documentation structuring, English language editing, and verifying public citation links. All topic decisions, paper selections, and task assignments were reviewed and approved by the contributors. No experimental results or citations have been fabricated.
