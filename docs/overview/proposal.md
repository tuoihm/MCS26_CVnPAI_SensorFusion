# Research Proposal

!!! abstract "Research Focus"
    **Title:** *Calibration-Resilient and Efficient Multi-Modal 3D Object Detection: Benchmarking State-Space Global Fusion vs. Graph-Aligned BEV Fusion under Sensor Misalignment*  
    **Domain:** Multi-Modal 3D Perception for Autonomous Vehicles (LiDAR + Multi-View Camera Sensor Fusion)

---

## 1. Research Direction & Scope

During scoping, we evaluated three autonomous-vehicle 3D sensor fusion directions before selecting **Calibration-Resilient LiDAR–Camera BEV Fusion** as our primary benchmark focus:

=== "Selected Direction — LiDAR + Camera Alignment vs. SSM"

    **State-Space Global BEV Fusion (`MambaFusion`) vs. Graph-Aligned BEV Fusion (`GraphBEV`)**

    - **Core Scientific Tension:** Linear-complexity global SSM fusion (`MambaFusion`, ICCV 2025 Highlight) vs. explicit KD-Tree graph-aligned BEV fusion (`GraphBEV`, ECCV 2024), anchored by `BEVFusion` (ICRA 2023) and `IS-Fusion` (CVPR 2024 Highlight).
    - **Benchmark:** `nuScenes` (`v1.0-mini` for rapid prototyping, `v1.0-val` for fair benchmarking) under progressive extrinsic rotation/translation drift and multi-modal camera corruptions.
    - **Rationale:** Directly targets real-world automotive calibration safety while offering official open-source codebases and pretrained checkpoints for reproducible comparison.

=== "Alternative — LiDAR + 4D Radar Weather Robustness"

    **Adaptive Gated Multi-Modal Fusion (`L4DR`, AAAI 2025 Oral)**

    - **Focus:** Evaluating LiDAR + 4D mmWave Radar fusion on View-of-Delft (VoD) and K-Radar under simulated and real adverse weather (fog/rain).
    - **Role in Study:** Retained in our [Literature Survey](../literature/index.md) as a cross-modality robustness reference.

=== "Alternative — Edge Accuracy–Latency Pareto Frontier"

    **Camera–Radar vs. LiDAR–Camera Trade-Offs (`RCBEVDet` vs. `IS-Fusion`)**

    - **Focus:** Accuracy–latency–cost trade-offs across LiDAR-free Camera+Radar and dense LiDAR+Camera paradigms.
    - **Role in Study:** Retained in our [Literature Survey](../literature/index.md) to inform deployment cost and efficiency discussions.

---

## 2. Problem Definition and Motivation

### Formal Problem Statement

Given synchronized multi-view RGB camera images $\{I_1, \dots, I_K\}$ and a 3D LiDAR point cloud $P \in \mathbb{R}^{N \times d}$ together with calibrated camera intrinsics and LiDAR-to-camera extrinsic matrices $T_{\text{lidar}\to\text{cam}} = [R \mid t]$, multi-modal 3D object detection predicts oriented 3D bounding boxes $(x, y, z, w, l, h, \theta)$, velocities, and semantic class labels for surrounding traffic agents.

### Why It Matters for Autonomous Systems

1. **Real-World Calibration Drift Is Inevitable:** Autonomous driving suites are calibrated in controlled depot environments, yet mechanical vibration, road shocks, chassis flex, and thermal expansion gradually perturb extrinsic matrices $(R, t)$. Even a $1^\circ\text{–}3^\circ$ angular offset or $0.1\text{–}0.5\,\text{m}$ translational shift projects camera features onto the wrong BEV cells, degrading small-object localization (pedestrians, cyclists) at medium-to-long range.
2. **Global Context Efficiency vs. Local Geometric Alignment:**
   - **MambaFusion** (ICCV 2025 Highlight) preserves Z-axis LiDAR height fidelity and replaces $O(N^2)$ attention with linear-complexity $O(N)$ selective state-space blocks to reach strong clean nuScenes accuracy (75.0% val NDS). However, its sensitivity to extrinsic calibration drift remains under-explored against alignment-specialized architectures.
   - **GraphBEV** (ECCV 2024) directly addresses feature misalignment via KD-Tree $k$-NN local depth-graph encoding (`LocalAlign`) and learnable BEV offset modules (`GlobalAlign`), reporting +8.3% mAP gains over BEVFusion under misalignment noise—yet introduces neighbor-search overhead and trails newer global SSM designs on clean scenes.
3. **Deployment Trade-Offs Under Real-Time Budgets:** Measuring detection accuracy, perturbation resilience, and single-frame compute cost (`FPS`, peak `VRAM`, parameter count) jointly provides practical guidance for safety-critical automotive perception stacks.

---

## 3. Core References

!!! note "Author-Reported Baseline Reference"
    All numerical metrics below are **author-reported** from the original publications and verified against arXiv / conference records. Team reproduction runs will be published in [Experiments](../experiments/reproduction-and-results.md) and the [Technical Report](../results/index.md).

| # | Paper | Venue & Year | Core Mechanism | Author-Reported nuScenes Results | Links |
|---|---|---|---|---|---|
| 1 | **MambaFusion** (Wang et al.) | ICCV 2025 (Highlight) | Height-Fidelity LiDAR Encoding + Hybrid Mamba Block ($O(N)$ dense global BEV fusion) | Val: 72.7% mAP / 75.0% NDS; Test: 73.2% mAP / 75.9% NDS | [arXiv:2507.04369](https://arxiv.org/abs/2507.04369) · [GitHub](https://github.com/AutoLab-SAI-SJTU/MambaFusion) |
| 2 | **GraphBEV** (Song et al.) | ECCV 2024 | `LocalAlign` (KD-Tree $k$-NN depth graph) + `GlobalAlign` (learnable BEV offset) | Val: 70.1% mAP / 72.9% NDS (+8.3% mAP over BEVFusion under misalignment) | [arXiv:2403.11848](https://arxiv.org/abs/2403.11848) · [GitHub](https://github.com/adept-thu/GraphBEV) |
| 3 | **IS-Fusion** (Yin et al.) | CVPR 2024 (Highlight) | Hierarchical Scene Fusion (HSF) + Instance-Guided Fusion (IGF) | Val: 72.8% mAP / 74.0% NDS; Test: 73.0% mAP / 75.2% NDS | [arXiv:2403.15241](https://arxiv.org/abs/2403.15241) · [GitHub](https://github.com/yinjunbo/IS-Fusion) |
| 4 | **BEVFusion** (Liu et al.) | ICRA 2023 | Unified multi-task BEV pooling (foundational baseline & base of GraphBEV) | Foundational LiDAR–Camera BEV benchmark | [arXiv:2205.13542](https://arxiv.org/abs/2205.13542) · [GitHub](https://github.com/mit-han-lab/bevfusion) |
| 5 | **FastBEVFusion** (Sanitz et al.) | ROBOT 2026 / arXiv 2026 | Streamlined real-time (>50 FPS) BEV fusion with calibration-error resilience | Val: 62.0% mAP / 66.8% NDS (clean); 58.2% mAP / 64.0% NDS (misaligned) | [arXiv:2610.37153](https://arxiv.org/abs/2610.37153) |

See the extended multi-modal 3D fusion survey in [Literature](../literature/index.md).

---

## 4. Datasets, Benchmarks, and Metrics

- **Primary Dataset:** **nuScenes** (Caesar et al., CVPR 2020, [arXiv:1903.11027](https://arxiv.org/abs/1903.11027)) — 6 surround-view cameras, 32-beam LiDAR, 5 radars, 10 object classes (`v1.0-mini` for rapid prototyping; `v1.0-val` for full evaluation).
- **Probing Suite:**
  1. **Extrinsic Calibration Misalignment:** Controlled injection of progressive rotational errors ($0.5^\circ, 1.0^\circ, 2.0^\circ, 3.0^\circ$) and translational offsets ($0.1\,\text{m}, 0.25\,\text{m}, 0.5\,\text{m}$) into LiDAR-to-camera extrinsics at inference time.
  2. **Multi-Modal Sensor Corruptions:** Partial/full camera dropout (blackout) and visual degradation (fog/blur aligned with `Robo3D / nuScenes-C` and `MultiCorrupt`).
- **Metrics:** Detection accuracy (`mAP`, `NDS`, `mATE`, `mASE`, `mAOE`, `mAVE`, `mAAE`), resilience ($\text{mRR}$, $\Delta\text{mAP}$, $\Delta\text{NDS}$), and computational cost (batch-1 `FPS`, latency, peak `VRAM`, `Params`).

Full specifications are documented in [Datasets & Benchmarks](../experiments/datasets-and-benchmarks.md).

---

## 5. Research Questions and Hypotheses

- **RQ1 (Calibration Resilience):** Does linear-complexity state-space global fusion (`MambaFusion`) maintain its accuracy lead over graph-aligned BEV fusion (`GraphBEV`) under progressive LiDAR–camera extrinsic rotation and translation errors?
  - *Hypothesis H1:* `MambaFusion` leads on clean `nuScenes`, but exhibits steeper accuracy degradation than `GraphBEV` under extrinsic misalignment because `GraphBEV` explicitly compensates local depth projection errors (`LocalAlign`) and global BEV shifts (`GlobalAlign`).
- **RQ2 (Accuracy–Resilience–Efficiency Frontier):** What is the quantitative trade-off between detection accuracy, corruption resilience, and batch-1 computational cost (`FPS`, `VRAM`, `Params`) across `MambaFusion`, `GraphBEV`, and `BEVFusion`/`IS-Fusion`?
  - *Hypothesis H2:* Explicit KD-Tree graph alignment improves resilience under calibration drift at the expense of measurable inference latency overhead relative to linear-SSM global fusion.
