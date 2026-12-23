# G1 — Group & Research Proposal

!!! info "Milestone G1 Deliverable"
    **Deadline:** 24 December 2026 (23:59 Vietnam time) · **Status:** 🟡 Ready for Lecturer Approval  
    This page covers all required Milestone G1 items per `group.pdf` Section 11.1. The same core proposal is integrated into v1.0 of our canonical [Results Report](../results/index.md).

---

## 1. Proposed Topic

**Title:** *Calibration-Resilient and Efficient Multi-Modal 3D Object Detection: Benchmarking State-Space Global Fusion vs. Graph-Aligned BEV Fusion under Sensor Misalignment*

- **Domain:** Computer Vision & Perceptive AI — Autonomous Vehicle 3D Multi-Modal Perception (LiDAR + Multi-View Camera Sensor Fusion).

### Candidate Topic Evaluation

During initial scoping, we evaluated three autonomous-vehicle 3D sensor fusion directions before locking **Option A**:

=== "Option A — Selected"

    **Calibration-Resilient & Efficient LiDAR–Camera BEV Fusion (`MambaFusion` vs. `GraphBEV`)**

    - **Core Tension:** Linear-complexity global SSM fusion (`MambaFusion`, ICCV 2025 Highlight) vs. explicit KD-Tree graph-aligned BEV fusion (`GraphBEV`, ECCV 2024), anchored by `BEVFusion` (ICRA 2023) and `IS-Fusion` (CVPR 2024 Highlight).
    - **Dataset:** `nuScenes` (`v1.0-mini` for fast development, `v1.0-val` for final fair benchmarking) under progressive extrinsic rotation/translation drift and camera corruptions.
    - **Why Selected:** Strongest scientific tension for G6 individual defence, high automotive safety relevance, and official open-source codebases with pretrained checkpoints.

=== "Option B — Considered"

    **Weather-Robust LiDAR + 4D mmWave Radar Fusion (`L4DR`, AAAI 2025 Oral)**

    - **Focus:** Evaluating adaptive multi-scale gated fusion on View-of-Delft (VoD) and K-Radar under simulated/real fog.
    - **Decision:** Retained in our [G2 Literature Survey](../literature/index.md) for cross-modality robustness contrast rather than as the main benchmark track.

=== "Option C — Considered"

    **Camera–Radar vs. LiDAR–Camera Edge Pareto Frontier (`RCBEVDet` vs. `IS-Fusion`)**

    - **Focus:** Accuracy–latency–cost trade-off across LiDAR-free Camera+Radar and dense LiDAR+Camera paradigms.
    - **Decision:** Retained in our [G2 Literature Survey](../literature/index.md) to inform our efficiency and deployment cost discussion.

---

## 2. Team Members & Initial Task Division

| No. | Student ID | Full Name | Email | Stated Work Track |
|---|---|---|---|---|
| 1 | `21026023` | Hoang Minh Tuoi | [21026023@student.vgu.edu.vn](mailto:21026023@student.vgu.edu.vn) | Project Lead, Repo/Docs Infrastructure & **MambaFusion** Track |
| 2 | `21026035` | Hoang Nguyen An Binh | [21026035@student.vgu.edu.vn](mailto:21026035@student.vgu.edu.vn) | **GraphBEV / BEVFusion** Track & G3 Experimental Design Lead |
| 3 | `21026009` | Nguyen Van Dung | [21026009@student.vgu.edu.vn](mailto:21026009@student.vgu.edu.vn) | **Robustness & Stress-Testing** Harness (`IS-Fusion`, Extrinsic Noise & Corruptions) |
| 4 | `21026039` | Trinh Minh Khoi | [21026039@student.vgu.edu.vn](mailto:21026039@student.vgu.edu.vn) | **G2 Literature Synthesis**, Qualitative Visualization & Final Deliverables |

See the complete milestone ownership matrix and collaboration norms on [Team Information](team.md).

---

## 3. Problem Definition and Why It Matters

!!! abstract "Formal Problem Statement"
    Given synchronized multi-view RGB camera images $\{I_1, \dots, I_K\}$ and a 3D LiDAR point cloud $P \in \mathbb{R}^{N \times d}$ together with calibrated camera intrinsics and LiDAR-to-camera extrinsic matrices $T_{\text{lidar}\to\text{cam}} = [R \mid t]$, multi-modal 3D object detection predicts oriented 3D bounding boxes $(x, y, z, w, l, h, \theta)$, velocities, and semantic class labels for surrounding traffic agents.

### Why It Matters for Autonomous Systems

1. **Real-World Calibration Drift Is Inevitable:** Autonomous driving suites are calibrated in controlled factory or depot settings, yet mechanical vibration, road impacts, chassis flex, and thermal expansion gradually perturb extrinsic matrices $(R, t)$. Even a $1^\circ\text{–}3^\circ$ angular offset or $0.1\text{–}0.5\,\text{m}$ translational shift projects camera features onto the wrong BEV cells, severely degrading small-object localization (pedestrians, cyclists) at medium-to-long range.
2. **Tension Between Global Context Efficiency and Local Geometric Alignment:**
   - **MambaFusion** (ICCV 2025 Highlight) preserves Z-axis LiDAR height fidelity and replaces $O(N^2)$ attention with linear-complexity $O(N)$ selective state-space blocks to reach top nuScenes accuracy (75.0% val NDS). However, its sensitivity to extrinsic calibration drift has not been rigorously benchmarked head-to-head against explicit alignment-aware architectures.
   - **GraphBEV** (ECCV 2024) specifically targets feature misalignment via KD-Tree $k$-NN local depth-graph encoding (`LocalAlign`) and learnable BEV offset modules (`GlobalAlign`), reporting +8.3% mAP gains over BEVFusion under misalignment noise—yet introduces geometric neighbor-search overhead and lower clean-scene peak NDS than newer global SSM designs.
3. **Deployment Trade-Offs Under Real-Time Budgets:** Understanding when global state-space fusion fails versus when explicit graph alignment pays off—while jointly measuring batch-1 `FPS`, peak `VRAM`, and parameter count—provides actionable guidance for designing safe, embedded autonomous perception stacks.

---

## 4. Five Core Relevant Papers (G1 Requirement: 3–5 Papers)

!!! warning "Citation Integrity Notice"
    All numerical metrics reported below are **author-reported** from the original publications and verified against arXiv / conference records. No team experiments have been run at Milestone G1.

| # | Paper | Venue & Year | Core Mechanism | Author-Reported nuScenes Results | Official Resources |
|---|---|---|---|---|---|
| 1 | **MambaFusion** (Wang et al.) | ICCV 2025 (Highlight) | Height-Fidelity LiDAR Encoding + Hybrid Mamba Block ($O(N)$ dense global BEV fusion) | Val: 72.7% mAP / 75.0% NDS; Test: 73.2% mAP / 75.9% NDS | [arXiv:2507.04369](https://arxiv.org/abs/2507.04369) · [GitHub](https://github.com/AutoLab-SAI-SJTU/MambaFusion) |
| 2 | **GraphBEV** (Song et al.) | ECCV 2024 | `LocalAlign` (KD-Tree $k$-NN depth graph) + `GlobalAlign` (learnable BEV offset) | Val: 70.1% mAP / 72.9% NDS (+8.3% mAP over BEVFusion under misalignment) | [arXiv:2403.11848](https://arxiv.org/abs/2403.11848) · [GitHub](https://github.com/adept-thu/GraphBEV) |
| 3 | **IS-Fusion** (Yin et al.) | CVPR 2024 (Highlight) | Hierarchical Scene Fusion (HSF) + Instance-Guided Fusion (IGF) | Val: 72.8% mAP / 74.0% NDS; Test: 73.0% mAP / 75.2% NDS | [arXiv:2403.15241](https://arxiv.org/abs/2403.15241) · [GitHub](https://github.com/yinjunbo/IS-Fusion) |
| 4 | **BEVFusion** (Liu et al.) | ICRA 2023 | Unified multi-task BEV pooling (foundational baseline & base of GraphBEV) | Foundational LiDAR–Camera BEV benchmark | [arXiv:2205.13542](https://arxiv.org/abs/2205.13542) · [GitHub](https://github.com/mit-han-lab/bevfusion) |
| 5 | **FastBEVFusion** (Sanitz et al.) | ROBOT 2026 / arXiv 2026 | Streamlined real-time (>50 FPS) BEV fusion with calibration-error resilience | Val: 62.0% mAP / 66.8% NDS (clean); 58.2% mAP / 64.0% NDS (misaligned) | [arXiv:2610.37153](https://arxiv.org/abs/2610.37153) |

For the full **8–12 paper G2 survey pipeline** (including `CoreNet`, `CCF`, `L4DR`, `RCBEVDet`, `Robo3D`, and `MultiCorrupt`), see [Literature Review (G2)](../literature/index.md).

---

## 5. Expected Datasets, Benchmarks, and Evaluation Metrics

- **Primary Dataset:** **nuScenes** (Caesar et al., CVPR 2020, [arXiv:1903.11027](https://arxiv.org/abs/1903.11027)) — 6 surround-view cameras, 32-beam LiDAR, 5 radars, 10 object classes.
  - `v1.0-mini` (10 scenes): Rapid environment verification, debugging, and perturbation unit tests.
  - `v1.0-val` (150 scenes, 6,019 keyframes): Final fair quantitative and qualitative benchmark.
- **Probing & Stress-Test Benchmarks:**
  1. **Extrinsic Calibration Misalignment:** Controlled injection of progressive rotational errors ($0.5^\circ, 1.0^\circ, 2.0^\circ, 3.0^\circ$) and translational offsets ($0.1\,\text{m}, 0.25\,\text{m}, 0.5\,\text{m}$) into LiDAR-to-camera extrinsics during inference (aligned with `GraphBEV` and `MultiCorrupt`).
  2. **Multi-Modal Sensor Corruptions:** Single/multi-camera blackout and camera visual degradation (fog/blur following `Robo3D / nuScenes-C` and `MultiCorrupt`).
- **Evaluation Metrics:**
  - **Accuracy:** `mAP`, `NDS`, `mATE`, `mASE`, `mAOE`, `mAVE`, `mAAE`, and per-class AP (especially pedestrians & cyclists).
  - **Resilience:** Mean Resilience Rate ($\text{mRR} = \text{Metric}_{\text{perturbed}} / \text{Metric}_{\text{clean}}$) and relative drops ($\Delta\text{mAP}, \Delta\text{NDS}$).
  - **Efficiency:** Batch-1 inference speed (`FPS`, ms/frame), peak GPU `VRAM`, and total parameter count (`Params`).

Full experimental details are maintained in [Experiments & Benchmarks](../experiments/datasets-and-benchmarks.md).

---

## 6. Preliminary Research Questions and Hypotheses

- **RQ1 (Calibration Resilience):** Does linear-complexity state-space global fusion (`MambaFusion`) maintain its accuracy lead over graph-aligned BEV fusion (`GraphBEV`) under progressive LiDAR–camera extrinsic rotation and translation errors?
  - *Hypothesis H1:* `MambaFusion` leads on clean `nuScenes`, but exhibits steeper accuracy degradation than `GraphBEV` under extrinsic misalignment because `GraphBEV` explicitly compensates local depth projection errors (`LocalAlign`) and global BEV shifts (`GlobalAlign`).
- **RQ2 (Accuracy–Resilience–Efficiency Frontier):** What is the quantitative trade-off between detection accuracy, corruption resilience, and batch-1 computational cost (`FPS`, `VRAM`, `Params`) across `MambaFusion`, `GraphBEV`, and `BEVFusion`/`IS-Fusion`?
  - *Hypothesis H2:* Explicit KD-Tree graph alignment improves resilience under calibration drift at the expense of measurable inference latency overhead relative to linear-SSM global fusion.

---

## 7. AI Disclosure Statement (G1)

!!! note "AI Disclosure (per `group.pdf` Section 12)"
    AI coding and writing assistants were used during Milestone G1 preparation to help organize repository documentation, configure the Material for MkDocs framework, and proofread English academic prose. All research decisions, topic selection, paper vetting, citations, and task assignments were reviewed and verified by the four team members. All numerical metrics cited in this proposal are explicitly labeled as author-reported from verified publications; no experimental results or citations have been fabricated.
