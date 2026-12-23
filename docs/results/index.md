# Calibration-Resilient and Efficient Multi-Modal 3D Object Detection: Benchmarking State-Space Global Fusion vs. Graph-Aligned BEV Fusion under Sensor Misalignment

!!! info "Living Technical Report"
    This document is updated continuously as literature analyses, benchmark reproductions, and stress-test experiments are completed. Sections awaiting experimental runs are marked as clean templates; **all currently reported numbers are explicitly labeled as author-reported from cited publications.**  
    Related pages: [Research Proposal](../overview/proposal.md) · [Contributors](../overview/team.md) · [Roadmap](../overview/plan.md) · [Literature](../literature/index.md) · [Experiments](../experiments/index.md)

---

## 1. Title and Abstract

**Title:** *Calibration-Resilient and Efficient Multi-Modal 3D Object Detection: Benchmarking State-Space Global Fusion vs. Graph-Aligned BEV Fusion under Sensor Misalignment*

**Abstract:**
Multi-modal 3D object detection combining LiDAR point clouds and multi-view camera imagery is a cornerstone of autonomous driving perception. Modern Bird's-Eye-View (BEV) fusion architectures achieve high accuracy on clean benchmarks such as nuScenes, yet face two persistent deployment barriers: (1) quadratic computational scaling or height-information loss during dense BEV encoding, and (2) severe accuracy degradation when real-world LiDAR-to-camera extrinsic calibration drifts due to vehicle vibration, thermal expansion, or mounting shifts. Recent state-of-the-art architectures address these bottlenecks from opposing directions: **MambaFusion** (ICCV 2025 Highlight) introduces Height-Fidelity LiDAR Encoding and linear-complexity selective state-space models (SSMs) for dense global BEV fusion, whereas **GraphBEV** (ECCV 2024) introduces KD-Tree local depth-graph alignment (`LocalAlign`) and learnable global BEV offset compensation (`GlobalAlign`) specifically to counter calibration misalignment. In this study, we establish a fair, reproducible comparative benchmark evaluating MambaFusion and GraphBEV—alongside foundational **BEVFusion** (ICRA 2023) and **IS-Fusion** (CVPR 2024 Highlight) baselines—on **nuScenes** under clean conditions, progressive extrinsic rotational/translational misalignment, and multi-modal sensor corruptions. Alongside detection accuracy (`mAP`, `NDS`, `mATE`, `mAOE`), we measure resilience rate (`mRR`) and single-sample compute efficiency (`FPS`, peak `VRAM`, parameter count) to characterize the accuracy–resilience–latency trade-off for safety-critical autonomous systems. *(Empirical findings will be added upon completion of benchmarking runs.)*

---

## 2. Introduction

Reliable 3D object detection is indispensable for autonomous vehicles (AVs) to localize vehicles, pedestrians, cyclists, and static obstacles in complex urban environments. Single-modality perception exhibits structural failure modes: cameras capture rich semantic textures and long-range appearance cues but lack direct metric depth and degrade in low light or glare, whereas LiDAR provides accurate metric 3D geometry but produces sparse returns at long range and lacks fine-grained semantic cues.

Unified **Bird's-Eye-View (BEV) multi-modal fusion**, popularized by **BEVFusion** [4], resolves the semantic-density loss of earlier point-decoration methods by projecting both LiDAR and multi-view camera features into a shared BEV grid. However, deploying BEV fusion in real-world autonomous systems exposes three open engineering and scientific challenges:

1. **Height Information Loss vs. Global Context Cost:** Compressing 3D LiDAR voxels into 2D BEV grids can discard Z-axis geometric alignment, while Transformer-based global fusion scales quadratically ($O(N^2)$) with spatial token count, constraining real-time execution on automotive compute platforms.
2. **Vulnerability to Extrinsic Calibration Drift:** Camera-to-BEV view transformation (e.g., Lift-Splat-Shoot) and LiDAR-assisted depth projection assume near-exact extrinsic calibration matrices $(R, t)$. On production vehicles, vibration, road shocks, and thermal variation routinely induce sub-degree to few-degree rotational errors and decimeter-level translational drift, causing spatial feature misalignment between camera and LiDAR BEV grids.
3. **Lack of Fair Accuracy–Resilience–Efficiency Benchmarks:** Newly published high-accuracy models such as **MambaFusion** [1] report top nuScenes scores using linear-complexity SSMs, while alignment-focused designs such as **GraphBEV** [2] explicitly optimize robustness under extrinsic noise. Whether sequence-based height-fidelity global SSM fusion retains its advantage over explicit graph-based BEV alignment once extrinsic calibration degrades remains an under-explored empirical question.

### Scope and Contributions

- **Literature Synthesis:** Structured survey of recent (2023–2026) multi-modal 3D sensor fusion architectures with in-depth analyses of `MambaFusion`, `GraphBEV`, and `IS-Fusion`.
- **Reproducible Benchmarking:** Unified clean evaluation of `MambaFusion` and `GraphBEV` (alongside `BEVFusion`/`IS-Fusion` baselines) on `nuScenes` under identical non-TTA controls.
- **Robustness & Efficiency Probing:** Systematic evaluation under progressive extrinsic rotation/translation drift, camera blackout/visual corruptions, and batch-1 hardware profiling (`FPS`, `VRAM`, `Params`), paired with qualitative failure-case inspection.

---

## 3. Related Work and State-of-the-Art Analysis

### 3.1 Core Compared Architectures

*All numerical metrics below are **author-reported** from the original publications on nuScenes validation/test splits.*

| Paper | Venue & Year | Modality | Fusion Paradigm | Key Technical Mechanism | Author-Reported nuScenes Results | Official Code |
|---|---|---|---|---|---|---|
| **MambaFusion** [1] | ICCV 2025 (Highlight) | LiDAR + Camera | Dense Global BEV Fusion (SSM / Mamba) | Height-Fidelity LiDAR Encoding + Hybrid Mamba Block ($O(N)$ local-global fusion) | Val: 72.7% mAP / 75.0% NDS; Test: 73.2% mAP / 75.9% NDS | [AutoLab-SAI-SJTU/MambaFusion](https://github.com/AutoLab-SAI-SJTU/MambaFusion) |
| **GraphBEV** [2] | ECCV 2024 | LiDAR + Camera | Graph-Aligned BEV Fusion | `LocalAlign` (KD-Tree $k$-NN depth graph) + `GlobalAlign` (learnable BEV offset compensation) | Val: 70.1% mAP / 72.9% NDS (+8.3% mAP over BEVFusion under misalignment) | [adept-thu/GraphBEV](https://github.com/adept-thu/GraphBEV) |
| **IS-Fusion** [3] | CVPR 2024 (Highlight) | LiDAR + Camera | Hierarchical Scene + Instance BEV Fusion | Hierarchical Scene Fusion (HSF) + Instance-Guided Fusion (IGF) | Val: 72.8% mAP / 74.0% NDS; Test: 73.0% mAP / 75.2% NDS | [yinjunbo/IS-Fusion](https://github.com/yinjunbo/IS-Fusion) |
| **BEVFusion** [4] | ICRA 2023 | LiDAR + Camera | Unified Multi-Task BEV Fusion | Optimized BEV pooling unifying LiDAR and camera BEV streams (base of GraphBEV) | Foundational unified BEV baseline | [mit-han-lab/bevfusion](https://github.com/mit-han-lab/bevfusion) |
| **FastBEVFusion** [5] | ROBOT 2026 / arXiv 2026 | LiDAR + Camera | Lightweight Real-Time BEV Fusion | Streamlined BEV projection without heavy depth lifting; dynamic cross-attention (>50 FPS) | Val: 62.0% mAP / 66.8% NDS (clean); 58.2% mAP / 64.0% NDS (misaligned) | Preprint (`arXiv:2610.37153`) |

### 3.2 Broader Multi-Modal 3D Perception Context

Additional surveyed works contextualizing alignment conflict resolution, domain generalization, and radar modalities (detailed in [Literature](../literature/index.md)):

- **CoreNet** [6] (Information Fusion 2025) — Dual-stream ray/point transformation for 1-to-many point-pixel misalignment and decoupled classification/regression queries.
- **CCF** [7] (CVPR 2026) — Complementary Collaborative Fusion for cross-domain generalization across unseen weather/cities and mitigating LiDAR dominance.
- **L4DR** [8] (AAAI 2025 Oral) — LiDAR + 4D mmWave Radar adaptive multi-scale gated fusion for fog/adverse-weather resilience.
- **RCBEVDet** [9] (CVPR 2024) — LiDAR-free Camera + Radar BEV fusion with RCS-aware encoding and deformable cross-attention for cost-efficient real-time perception.
- **Robo3D / nuScenes-C** [11] (ICCV 2023) & **MultiCorrupt** [12] (2024) — Standardized out-of-distribution corruption and misalignment robustness benchmarks for 3D perception.

### 3.3 Detailed Method Comparison *(Template)*

*To be expanded with architectural equations, loss comparisons, and open-gap synthesis from our close readings:*

- [MambaFusion Analysis](../literature/close-reading-mambafusion.md)
- [GraphBEV Analysis](../literature/close-reading-graphbev.md)
- [IS-Fusion Analysis](../literature/close-reading-isfusion.md)

---

## 4. Research Questions and Hypotheses

### Research Question 1 (Calibration Misalignment Resilience)
**RQ1:** *Does linear-complexity state-space global BEV fusion (`MambaFusion`) retain its clean-benchmark accuracy advantage over explicit graph-aligned BEV fusion (`GraphBEV`) when LiDAR-to-camera extrinsic calibration suffers progressive real-world rotational and translational drift?*

- **Hypothesis H1:** While `MambaFusion` outperforms `GraphBEV` on clean `nuScenes` validation scenes due to height-fidelity encoding and global receptive fields, its sequence-ordered dense feature alignment will degrade more steeply than `GraphBEV`'s `LocalAlign` + `GlobalAlign` modules under increasing extrinsic rotational ($0.5^\circ\text{–}3.0^\circ$) and translational ($0.1\text{–}0.5\,\text{m}$) noise, yielding a lower Mean Resilience Rate ($\text{mRR}$).

### Research Question 2 (Accuracy–Resilience–Efficiency Trade-off)
**RQ2:** *How do global state-space fusion (`MambaFusion`), graph-aligned BEV fusion (`GraphBEV`), and scene-instance fusion (`IS-Fusion`) compare along the joint frontier of 3D localization accuracy (`mAP`/`NDS`/`mATE`), sensor-corruption robustness (camera dropout/fog), and single-sample inference cost (`FPS`, peak `VRAM`, parameter count)?*

- **Hypothesis H2:** Explicit alignment modules (`GraphBEV`) incur measurable geometric neighbor-search latency overhead compared to streamlined or linear-SSM fusion (`MambaFusion`), creating a clear operating-point trade-off between peak clean accuracy/throughput and calibration-drift safety margin.

---

## 5. Methodology and Experimental Design

```mermaid
flowchart TB
    Data["nuScenes v1.0-val (150 scenes, 6,019 keyframes)"] --> Clean["Clean Evaluation (TTA Off, Batch=1)"]
    Data --> Misalign["Extrinsic Perturbation: Rot ±0.5°..3.0° & Trans 0.1..0.5 m"]
    Data --> Corrupt["Sensor Corruption: Camera Blackout & Synthetic Fog/Blur"]
    Clean --> Models["MambaFusion | GraphBEV | BEVFusion / IS-Fusion"]
    Misalign --> Models
    Corrupt --> Models
    Models --> Report["Quant: mAP, NDS, mATE, mAOE, mRR | Cost: FPS, VRAM, Params | Qual: BEV Failure Cases"]
```

### 5.1 Datasets and Benchmarks
- **Primary Dataset:** **nuScenes** [10] (6 surround-view cameras, 32-beam LiDAR, 5 radars; 10 object detection classes).
  - `v1.0-mini` (10 scenes): Environment verification, debugging, and unit testing of perturbation wrappers.
  - `v1.0-val` (150 scenes, 6,019 keyframes): Final fair quantitative and qualitative benchmark across all compared models.
- **Robustness & Probing Suite:**
  1. **Extrinsic Calibration Misalignment** (following `GraphBEV` [2] and `MultiCorrupt` [12]): Controlled injection of progressive 3D rotational perturbations ($\pm 0.5^\circ, \pm 1.0^\circ, \pm 2.0^\circ, \pm 3.0^\circ$) and translational offsets ($0.1\,\text{m}, 0.25\,\text{m}, 0.5\,\text{m}$) into the LiDAR-to-camera extrinsic matrix at inference time.
  2. **Multi-Modal Sensor Corruptions** (following `Robo3D / nuScenes-C` [11] and `MultiCorrupt` [12]): Partial/full camera dropout (blackout) and visual degradation (fog/blur).

### 5.2 Fair Evaluation Protocol and Metrics
All compared models are evaluated on the **identical `nuScenes v1.0-val` split**, with **Test-Time Augmentation (TTA) and ensembling disabled**, identical seeded perturbations, and uniform GPU hardware timing.

- **Detection Accuracy:** `mAP`, `NDS`, and True Positive errors (`mATE`, `mASE`, `mAOE`, `mAVE`, `mAAE`).
- **Resilience:** Mean Resilience Rate ($\text{mRR}$):

$$
\text{mRR} = \frac{1}{|C|} \sum_{c \in C} \frac{\text{Metric}_{\text{corrupted}}(c)}{\text{Metric}_{\text{clean}}} \times 100\%
$$

along with absolute performance drops ($\Delta\text{mAP}, \Delta\text{NDS}$).

- **Computational Cost:** Batch-size-1 throughput (`FPS` and latency in ms), peak GPU `VRAM` (GB), and parameter count (`Params`, M).

---

## 6. Experimental Results *(Template)*

!!! note "Section Template"
    Tables below will be populated strictly with verified, reproducible runs once benchmarking completes.

### 6.1 Clean Baseline Reproduction (`nuScenes v1.0-val`)

| Method | Author mAP / NDS | Reproduced mAP / NDS | Batch-1 FPS | Peak VRAM (GB) | Params (M) |
|---|---|---|---|---|---|
| `MambaFusion` | 72.7 / 75.0 | — | — | — | — |
| `GraphBEV` | 70.1 / 72.9 | — | — | — | — |
| `BEVFusion` | *Ref* | — | — | — | — |
| `IS-Fusion` | 72.8 / 74.0 | — | — | — | — |

### 6.2 Extrinsic Misalignment Stress-Test

| Method | Clean NDS | Rot $0.5^\circ$ | Rot $1.0^\circ$ | Rot $2.0^\circ$ | Rot $3.0^\circ$ | Trans $0.25\,\text{m}$ | Trans $0.50\,\text{m}$ | Mean $\text{mRR}$ (%) |
|---|---|---|---|---|---|---|---|---|
| `MambaFusion` | — | — | — | — | — | — | — | — |
| `GraphBEV` | — | — | — | — | — | — | — | — |
| `BEVFusion` | — | — | — | — | — | — | — | — |

### 6.3 Sensor Corruption & Qualitative Failure Cases

*To be populated with camera blackout/fog resilience tables and side-by-side BEV + multi-view 3D bounding-box visualizations from `docs/assets/figures/`.*

---

## 7. Analysis and Discussion *(Template)*

*To be completed once empirical results are collected:*

- **Hypothesis Verdict (H1 & H2):** *Evaluate whether empirical degradation curves and latency profiles support or refute H1 and H2.*
- **Per-Class & Range Sensitivity:** *Compare vulnerable road users (pedestrians, cyclists) vs. large vehicles across near/mid/far ranges.*
- **Failure Mode Dissection:** *Analyze root causes of representative missed detections and false positives under misalignment.*

---

## 8. Limitations and Ethical Considerations

- **Safety-Critical Deployment Risk:** 3D perception errors under uncalibrated sensors can cause missed detections of pedestrians/cyclists or phantom braking in autonomous vehicles; synthetic perturbation tests approximate—but do not replace—closed-loop on-road validation.
- **Dataset Geographic & Weather Bias:** `nuScenes` is collected exclusively in Boston and Singapore with a fixed 32-beam LiDAR and 6-camera rig; findings may not directly transfer to other sensor topologies, high-speed highways, or extreme snow/heavy-fog climates.
- **Privacy:** Multi-view urban street imagery contains identifiable pedestrians and license plates; this study relies strictly on publicly released, anonymized academic benchmark splits (`nuScenes`) and collects no new personal data.

---

## 9. Conclusion and Future Work *(Template)*

*To be completed with key empirical takeaways, practical deployment guidelines for calibration-resilient autonomous perception, and next research directions (e.g., online self-calibration or hybrid SSM–graph alignment).*

---

## 10. References

1. H. Wang, J. Gao, W. Hu, and Z. Zhang, *"MambaFusion: Height-Fidelity Dense Global Fusion for Multi-modal 3D Object Detection,"* in **ICCV 2025 (Highlight)**, [arXiv:2507.04369](https://arxiv.org/abs/2507.04369). Code: [AutoLab-SAI-SJTU/MambaFusion](https://github.com/AutoLab-SAI-SJTU/MambaFusion).
2. Z. Song, L. Yang, S. Xu, L. Liu, D. Xu, C. Jia, F. Jia, and L. Wang, *"GraphBEV: Towards Robust BEV Feature Alignment for Multi-Modal 3D Object Detection,"* in **ECCV 2024**, [arXiv:2403.11848](https://arxiv.org/abs/2403.11848). Code: [adept-thu/GraphBEV](https://github.com/adept-thu/GraphBEV).
3. J. Yin, J. Shen, R. Chen, W. Li, R. Yang, P. Frossard, and W. Wang, *"IS-Fusion: Instance-Scene Collaborative Fusion for Multimodal 3D Object Detection,"* in **CVPR 2024 (Highlight)**, [arXiv:2403.15241](https://arxiv.org/abs/2403.15241). Code: [yinjunbo/IS-Fusion](https://github.com/yinjunbo/IS-Fusion).
4. Z. Liu, H. Tang, A. Amini, X. Yang, H. Mao, D. Rus, and S. Han, *"BEVFusion: Multi-Task Multi-Sensor Fusion with Unified Bird's-Eye View Representation,"* in **IEEE ICRA 2023**, [arXiv:2205.13542](https://arxiv.org/abs/2205.13542). Code: [mit-han-lab/bevfusion](https://github.com/mit-han-lab/bevfusion).
5. T. Sanitz, E. Gülsoylu, S. Frintrop, and C. Wilms, *"FastBEVFusion: Simple Multi-Modal Fusion for 3D Object Detection at 50 FPS,"* in **ROBOT 2026 / arXiv 2026**, [arXiv:2610.37153](https://arxiv.org/abs/2610.37153).
6. Y. Li, Y. Yang, and Z. Lei, *"CoreNet: Conflict Resolution Network for Point-Pixel Misalignment and Sub-Task Suppression of 3D LiDAR-Camera Object Detection,"* **Information Fusion**, 2025, [arXiv:2501.06550](https://arxiv.org/abs/2501.06550).
7. Y. Wu, K. Wang, Y. Pan, and N. Zhao, *"CCF: Complementary Collaborative Fusion for Domain Generalized Multi-Modal 3D Object Detection,"* in **CVPR 2026**, [arXiv:2603.23276](https://arxiv.org/abs/2603.23276). Code: [IMPL-Lab/CCF](https://github.com/IMPL-Lab/CCF).
8. X. Huang, Z. Xu, H. Wu, J. Wang, Q. Xia, Y. Xia, J. Li, K. Gao, C. Wen, and C. Wang, *"L4DR: LiDAR-4DRadar Fusion for Weather-Robust 3D Object Detection,"* in **AAAI 2025 (Oral)**, [arXiv:2408.03677](https://arxiv.org/abs/2408.03677). Code: [hudson-xun/L4DR](https://github.com/hudson-xun/L4DR).
9. Z. Lin, Z. Liu, Z. Xia, X. Wang, and Y. Wang, *"RCBEVDet: Radar-camera Fusion in Bird's Eye View for 3D Object Detection,"* in **CVPR 2024**, [arXiv:2403.16440](https://arxiv.org/abs/2403.16440). Code: [VDIGPKU/RCBEVDet](https://github.com/VDIGPKU/RCBEVDet).
10. H. Caesar et al., *"nuScenes: A Multimodal Dataset for Autonomous Driving,"* in **CVPR 2020**, [arXiv:1903.11027](https://arxiv.org/abs/1903.11027).
11. L. Kong, Y. Liu, X. Li, R. Chen, W. Zhang, J. Ren, L. Pan, K. Chen, and Z. Liu, *"Robo3D: Towards Robust and Reliable 3D Perception against Corruptions,"* in **ICCV 2023**, [arXiv:2303.17597](https://arxiv.org/abs/2303.17597).
12. T. Beemelmanns, Q. Zhang, C. Geller, and L. Eckstein, *"MultiCorrupt: A Multi-Modal Robustness Dataset and Benchmark of LiDAR-Camera Fusion for 3D Object Detection,"* 2024, [arXiv:2402.11677](https://arxiv.org/abs/2402.11677).

---

## Author Contributions

| Contributor | Research & Engineering Ownership |
|---|---|
| **Hoang Minh Tuoi** | Project lead; repository & documentation architecture; `MambaFusion` analysis, reproduction, and efficiency profiling (`FPS`/`VRAM`/`Params`). |
| **Hoang Nguyen An Binh** | `GraphBEV` & `BEVFusion` analysis, reproduction, alignment error breakdown, and experimental protocol design. |
| **Nguyen Van Dung** | `IS-Fusion` & `MultiCorrupt`/`Robo3D` analysis; unified extrinsic perturbation & sensor corruption harness; resilience metrics (`mRR`). |
| **Trinh Minh Khoi** | Multi-modal 3D fusion survey synthesis; BEV/3D qualitative visualizations & failure cases; summary PDF, slides, and video. |

---

## AI Disclosure

AI coding and writing assistants were used to assist with repository scaffolding, Material for MkDocs configuration, proofreading English prose, and verifying bibliographic links. All research decisions, topic selection, paper verification, and technical analyses are authored and reviewed by the contributors. No experimental results or citations are fabricated.
