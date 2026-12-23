# Calibration-Resilient and Efficient Multi-Modal 3D Object Detection: Benchmarking State-Space Global Fusion vs. Graph-Aligned BEV Fusion under Sensor Misalignment

!!! info "Living Canonical Results Page — v1.0 (Milestone G1 — Proposal)"
    **Last Updated:** 23 December 2026 · **Course:** Computer Vision & Perceptive AI (VGU, MCS 2026–2027)  
    Per `group.pdf` Sections 8.1 and 9, this is the single canonical Results Page updated progressively from **G1 (Proposal)** through **G5 (Final Submission)** following the mandatory 10-section order. At G1, Sections 1–5 and 10 present our proposal scope and verified author-reported baseline context; Sections 6–9 hold structured placeholders awaiting G4–G5 experimental runs. **No experiments have been executed yet and no results are fabricated.**  
    Companion pages: [Topic Proposal](../overview/proposal.md) · [Team & Task Division](../overview/team.md) · [Plan Tracking](../overview/plan.md) · [Literature (G2)](../literature/index.md) · [Experiments (G3–G5)](../experiments/index.md)

---

## 1. Title and Abstract

**Title:** *Calibration-Resilient and Efficient Multi-Modal 3D Object Detection: Benchmarking State-Space Global Fusion vs. Graph-Aligned BEV Fusion under Sensor Misalignment*

**Abstract (G1 Proposal Version):**
Multi-modal 3D object detection combining LiDAR point clouds and multi-view camera imagery is a cornerstone of autonomous driving perception. Modern Bird's-Eye-View (BEV) fusion architectures achieve high accuracy on clean benchmarks such as nuScenes, yet face two persistent deployment barriers: (1) quadratic computational scaling or height-information loss during dense BEV encoding, and (2) severe accuracy degradation when real-world LiDAR-to-camera extrinsic calibration drifts due to vehicle vibration, thermal expansion, or mounting shifts. Recent state-of-the-art architectures tackle these bottlenecks from opposing directions: **MambaFusion** (ICCV 2025 Highlight) introduces Height-Fidelity LiDAR Encoding and linear-complexity selective state-space models (SSMs) for dense global BEV fusion, whereas **GraphBEV** (ECCV 2024) introduces KD-Tree local depth-graph alignment (`LocalAlign`) and learnable global BEV offset compensation (`GlobalAlign`) specifically to counter calibration misalignment. In this study, we propose a fair, reproducible comparative benchmark evaluating MambaFusion and GraphBEV—alongside foundational **BEVFusion** (ICRA 2023) and **IS-Fusion** (CVPR 2024 Highlight) baselines—on **nuScenes** under clean conditions, progressive extrinsic rotational/translational misalignment, and multi-modal sensor corruptions. Alongside detection accuracy (mAP, NDS, mATE, mAOE), we will quantify resilience rate (mRR) and deployment efficiency (batch-1 FPS, peak VRAM, parameter count) to characterize the accuracy–resilience–latency trade-off for safety-critical autonomous systems. *(Abstract will be updated with empirical findings at G4 and G5.)*

---

## 2. Introduction

Reliable 3D object detection is indispensable for autonomous vehicles (AVs) to localize vehicles, pedestrians, cyclists, and static obstacles in complex urban environments. Single-modality perception exhibits structural failure modes: cameras capture rich semantic textures and long-range appearance cues but lack direct metric depth and degrade in low light or glare, whereas LiDAR provides accurate metric 3D geometry but produces sparse returns at long range and lacks fine-grained semantic cues.

Unified **Bird's-Eye-View (BEV) multi-modal fusion**, popularized by **BEVFusion** [4], resolves the semantic-density loss of earlier point-decoration methods by projecting both LiDAR and multi-view camera features into a shared BEV grid. However, deploying BEV fusion in real-world autonomous systems exposes three open engineering and scientific challenges:

1. **Height Information Loss vs. Global Context Cost:** Compressing 3D LiDAR voxels into 2D BEV grids can discard Z-axis geometric alignment, while Transformer-based global fusion scales quadratically ($O(N^2)$) with spatial token count, constraining real-time execution on automotive compute platforms.
2. **Vulnerability to Extrinsic Calibration Drift:** Camera-to-BEV view transformation (e.g., Lift-Splat-Shoot) and LiDAR-assisted depth projection assume near-exact extrinsic calibration matrices $(R, t)$. On production vehicles, vibration, road shocks, and thermal variation routinely induce sub-degree to few-degree rotational errors and decimeter-level translational drift, causing spatial feature misalignment between camera and LiDAR BEV grids.
3. **Lack of Fair Accuracy–Resilience–Efficiency Benchmarks:** Newly published high-accuracy models such as **MambaFusion** [1] report top nuScenes scores using linear-complexity SSMs, while alignment-focused designs such as **GraphBEV** [2] explicitly optimize robustness under extrinsic noise. Whether sequence-based height-fidelity global SSM fusion retains its advantage over explicit graph-based BEV alignment once extrinsic calibration degrades remains an under-explored empirical question.

### Project Scope and Planned Contributions

- **G1–G2:** Conduct a structured literature review of 8–12 recent (2024–2026) multi-modal 3D sensor fusion papers with deep 8-point close readings of at least 3 core works (`MambaFusion`, `GraphBEV`, and `IS-Fusion`).
- **G3–G4:** Reproduce official pretrained evaluations of at least two contrasting LiDAR–Camera fusion methods (`MambaFusion` and `GraphBEV`, plus `BEVFusion`/`IS-Fusion` reference baselines) under a unified, fair evaluation protocol on `nuScenes`.
- **G4–G5:** Perform systematic probing experiments—progressive extrinsic rotation/translation perturbation, camera blackout/adverse-weather corruptions, and hardware efficiency profiling (FPS, VRAM, parameters)—coupled with qualitative failure-case analysis to evaluate our research hypotheses.

---

## 3. Related Work and State-of-the-Art Analysis

!!! note "Milestone Status"
    Below is our **G1 core selection (5 relevant papers)**. In **Milestone G2 (14 January 2027)**, this section will incorporate our complete **8–12 paper survey** and full 8-point close readings drafted in [Literature (G2)](../literature/index.md).

### 3.1 Core Papers Selected for G1 Proposal

*All numerical metrics below are **author-reported** from the original publications on nuScenes validation/test splits (not yet reproduced by our team).*

| Paper | Venue & Year | Modality | Fusion Paradigm | Key Technical Mechanism | Author-Reported nuScenes Results | Official Code |
|---|---|---|---|---|---|---|
| **MambaFusion** [1] | ICCV 2025 (Highlight) | LiDAR + Camera | Dense Global BEV Fusion (SSM / Mamba) | Height-Fidelity LiDAR Encoding + Hybrid Mamba Block ($O(N)$ local-global fusion) | Val: 72.7% mAP / 75.0% NDS; Test: 73.2% mAP / 75.9% NDS | [AutoLab-SAI-SJTU/MambaFusion](https://github.com/AutoLab-SAI-SJTU/MambaFusion) |
| **GraphBEV** [2] | ECCV 2024 | LiDAR + Camera | Graph-Aligned BEV Fusion | `LocalAlign` (KD-Tree $k$-NN depth graph) + `GlobalAlign` (learnable BEV offset compensation) | Val: 70.1% mAP / 72.9% NDS (+8.3% mAP over BEVFusion under misalignment) | [adept-thu/GraphBEV](https://github.com/adept-thu/GraphBEV) |
| **IS-Fusion** [3] | CVPR 2024 (Highlight) | LiDAR + Camera | Hierarchical Scene + Instance BEV Fusion | Hierarchical Scene Fusion (HSF) + Instance-Guided Fusion (IGF) | Val: 72.8% mAP / 74.0% NDS; Test: 73.0% mAP / 75.2% NDS | [yinjunbo/IS-Fusion](https://github.com/yinjunbo/IS-Fusion) |
| **BEVFusion** [4] | ICRA 2023 | LiDAR + Camera | Unified Multi-Task BEV Fusion | Optimized BEV pooling unifying LiDAR and camera BEV streams (base of GraphBEV) | Foundational unified BEV baseline | [mit-han-lab/bevfusion](https://github.com/mit-han-lab/bevfusion) |
| **FastBEVFusion** [5] | ROBOT 2026 / arXiv 2026 | LiDAR + Camera | Lightweight Real-Time BEV Fusion | Streamlined BEV projection without heavy depth lifting; dynamic cross-attention (>50 FPS) | Val: 62.0% mAP / 66.8% NDS (clean); 58.2% mAP / 64.0% NDS (misaligned) | Preprint (`arXiv:2610.37153`) |

### 3.2 Planned G2 Survey Expansion (8–12 Papers)

To contextualize our LiDAR–Camera calibration study within the broader 2024–2026 AV sensor fusion landscape at **G2**, we survey additional frontier works spanning alignment conflict resolution, domain generalization, and radar modalities:

- **CoreNet** [6] (Information Fusion 2025) — Dual-stream ray/point transformation for 1-to-many point-pixel misalignment and decoupled classification/regression queries.
- **CCF** [7] (CVPR 2026) — Complementary Collaborative Fusion for cross-domain generalization across unseen weather/cities and mitigating LiDAR dominance.
- **L4DR** [8] (AAAI 2025 Oral) — LiDAR + 4D mmWave Radar adaptive multi-scale gated fusion for fog/adverse-weather resilience.
- **RCBEVDet** [9] (CVPR 2024) — LiDAR-free Camera + Radar BEV fusion with RCS-aware encoding and deformable cross-attention for cost-efficient real-time perception.
- **Robo3D / nuScenes-C** [11] (ICCV 2023) & **MultiCorrupt** [12] (2024) — Standardized out-of-distribution corruption and misalignment robustness benchmarks for 3D perception.

---

## 4. Research Questions and Hypotheses

!!! note "Milestone Status"
    Preliminary G1 research questions and hypotheses; formal quantitative controls and acceptance thresholds will be finalized in **Milestone G3 (21 January 2027)**.

### Research Question 1 (Calibration Misalignment Resilience)
**RQ1:** *Does linear-complexity state-space global BEV fusion (`MambaFusion`) retain its clean-benchmark accuracy advantage over explicit graph-aligned BEV fusion (`GraphBEV`) when LiDAR-to-camera extrinsic calibration suffers progressive real-world rotational and translational drift?*

- **Hypothesis H1:** While `MambaFusion` outperforms `GraphBEV` on clean `nuScenes` validation scenes due to height-fidelity encoding and global receptive fields, its sequence-ordered dense feature alignment will degrade more steeply than `GraphBEV`'s `LocalAlign` + `GlobalAlign` modules under increasing extrinsic rotational ($0.5^\circ\text{–}3.0^\circ$) and translational ($0.1\text{–}0.5\,\text{m}$) noise, yielding a lower Mean Resilience Rate ($\text{mRR}$).

### Research Question 2 (Accuracy–Resilience–Efficiency Trade-off)
**RQ2:** *How do global state-space fusion (`MambaFusion`), graph-aligned BEV fusion (`GraphBEV`), and scene-instance fusion (`IS-Fusion`) compare along the joint frontier of 3D localization accuracy (`mAP`/`NDS`/`mATE`), sensor-corruption robustness (camera dropout/fog), and single-sample inference cost (`FPS`, peak `VRAM`, parameter count)?*

- **Hypothesis H2:** Explicit alignment modules (`GraphBEV`) incur measurable geometric neighbor-search latency overhead compared to streamlined or linear-SSM fusion (`MambaFusion`), creating a clear operating-point trade-off between peak clean accuracy/throughput and calibration-drift safety margin.

---

## 5. Methodology and Experimental Design

!!! note "Milestone Status"
    High-level G1 plan of datasets, baselines, perturbation benchmarks, and metrics. Exact hyperparameter pinning, checkpoint hashes, random seeds, and hardware specs will be locked in **Milestone G3 (21 January 2027)** and documented in [Experiments & Benchmarks](../experiments/index.md).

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
  - `v1.0-mini` (10 scenes): Rapid environment verification, debugging, and unit testing of perturbation wrappers.
  - `v1.0-val` (150 scenes, 6,019 keyframes): Final fair quantitative and qualitative benchmark across all compared models.
- **Robustness & Probing Benchmarks:**
  1. **Extrinsic Calibration Misalignment Suite** (following `GraphBEV` [2] and `MultiCorrupt` [12]): Controlled injection of progressive 3D rotational perturbations ($\pm 0.5^\circ, \pm 1.0^\circ, \pm 2.0^\circ, \pm 3.0^\circ$) and translational offsets ($0.1\,\text{m}, 0.25\,\text{m}, 0.5\,\text{m}$) into the LiDAR-to-camera extrinsic transformation matrix during inference.
  2. **Multi-Modal Sensor Corruption Suite** (following `Robo3D / nuScenes-C` [11] and `MultiCorrupt` [12]): Partial/full camera dropout (blackout) and camera visual degradation (fog/blur) to probe modality over-reliance and graceful degradation.

### 5.2 Methods to Reproduce and Compare
1. **MambaFusion** [1] (`OpenPCDet`-based official repository & pretrained checkpoints) — Primary SSM global fusion candidate.
2. **GraphBEV** [2] (`BEVFusion`-MIT official repository & pretrained checkpoints) — Primary calibration-resilient graph alignment candidate.
3. **Reference Baselines:** **BEVFusion** [4] (direct architectural predecessor of GraphBEV) and/or **IS-Fusion** [3] (pretrained evaluation on the same `nuScenes v1.0-val` split) to anchor clean accuracy and degradation curves.

### 5.3 Fair Evaluation Protocol and Metrics
All compared models will be evaluated on the **identical `nuScenes v1.0-val` split**, with **Test-Time Augmentation (TTA) and model ensembling disabled**, and identical seeded perturbation draws across methods on the same GPU hardware.

- **Detection Accuracy:** `mAP` (mean Average Precision), `NDS` (nuScenes Detection Score), and True Positive error components (`mATE`, `mASE`, `mAOE`, `mAVE`, `mAAE`).
- **Robustness / Resilience:** Mean Resilience Rate ($\text{mRR}$):

$$
\text{mRR} = \frac{1}{|C|} \sum_{c \in C} \frac{\text{Metric}_{\text{corrupted}}(c)}{\text{Metric}_{\text{clean}}} \times 100\%
$$

along with absolute performance drops ($\Delta\text{mAP}, \Delta\text{NDS}$) across noise severity levels.

- **Computational Efficiency:** Batch-size-1 inference throughput (`FPS` and mean latency in ms), peak GPU memory (`VRAM`, GB), and total parameter count (`Params`, M).

---

## 6. Experimental Results

!!! warning "Planned for Milestone G4 (17 February 2027) & Milestone G5 (2 March 2027)"
    No experiments have been executed yet at Milestone G1. This section will present verified team runs covering:

    - **6.1 Baseline Reproduction Verification:** Author-reported vs. team-reproduced clean `nuScenes` scores (`mAP`, `NDS`).
    - **6.2 Extrinsic Misalignment Stress-Test Results:** Degradation curves across rotation ($0.5^\circ\text{–}3.0^\circ$) and translation ($0.1\text{–}0.5\,\text{m}$) severities.
    - **6.3 Sensor Corruption & Modality Dropout Probing:** Camera blackout and visual-corruption resilience (`mRR`).
    - **6.4 Computational Cost & Efficiency Profile:** `FPS` (batch=1), latency, peak `VRAM`, and parameter counts.
    - **6.5 Qualitative Visualizations:** Multi-view camera + BEV 3D bounding-box overlays highlighting success and failure cases.

---

## 7. Analysis and Discussion

*Planned for Milestone G4 (initial discussion) and Milestone G5 (complete critical synthesis).*

This section will explicitly evaluate whether empirical observations support or refute **H1** and **H2**, analyze per-class sensitivity (vulnerable road users such as pedestrians/cyclists vs. large vehicles) and range-dependent degradation, and dissect concrete failure modes.

---

## 8. Limitations and Ethical Considerations

*Initial G1 scope notes; to be expanded with empirical limitations at G5.*

- **Safety-Critical Deployment Risk:** 3D perception errors under uncalibrated sensors can cause missed detections of pedestrians/cyclists or phantom braking in autonomous vehicles; synthetic perturbation tests approximate—but do not replace—closed-loop on-road validation.
- **Dataset Geographic & Weather Bias:** `nuScenes` is collected exclusively in Boston and Singapore with a fixed 32-beam LiDAR and 6-camera rig; findings may not directly transfer to other sensor topologies, high-speed highways, or extreme snow/heavy-fog climates.
- **Privacy:** Multi-view urban street imagery contains identifiable pedestrians and license plates; our study relies strictly on publicly released, anonymized academic benchmark splits (`nuScenes`) and collects no new personal data.

---

## 9. Conclusion and Future Work

*Planned for Milestone G5 (2 March 2027).*

Will summarize core scientific findings, practical recommendations for calibration-resilient AV perception pipelines, and credible next steps (e.g., online self-calibration or lightweight hybrid SSM–graph alignment).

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

## Appendix A — Team & Individual Contribution Statement

*Initial division of work at Milestone G1 (detailed role matrix and milestone log maintained on [Team Information](../overview/team.md)):*

| Member | Student ID | G1 Contribution & Stated Project Ownership |
|---|---|---|
| **Hoang Minh Tuoi** | `21026023` | Project lead; initialized team GitHub repository & Material for MkDocs CI/CD pipeline; drafted G1 proposal framing; owns **MambaFusion** close reading, reproduction, and efficiency profiling (`FPS`/`VRAM`/`Params`). |
| **Hoang Nguyen An Binh** | `21026035` | Co-designed topic scope and baseline selection; owns **GraphBEV** & **BEVFusion** close reading, reproduction, alignment analysis, and **G3 Experimental Design** leadership. |
| **Nguyen Van Dung** | `21026009` | Scoped corruption/misalignment probing benchmarks; owns **IS-Fusion** & **MultiCorrupt/Robo3D** close reading, unified extrinsic perturbation & sensor corruption evaluation harness, and `mRR` metrics. |
| **Trinh Minh Khoi** | `21026039` | Curated broader 2024–2026 sensor-fusion literature landscape; owns G2 broader survey synthesis (8–12 papers), BEV/3D qualitative & failure-case visualizations, Short VGU PDF, slides, and video production. |

---

## Appendix B — AI Disclosure Statement

In compliance with Section 12 of the course project brief (*Integrity*), we disclose the use of AI assistance during Milestone G1:

- **Tools Used:** AI coding and writing assistants were used to help organize literature matrices, configure the Material for MkDocs documentation structure, proofread English academic prose, and cross-check bibliographic links.
- **Human Verification & Responsibility:** All research decisions, topic selection, paper vetting, and task allocations were reviewed and verified by the team members. Every paper citation, arXiv identifier, GitHub repository URL, and author-reported benchmark metric was cross-checked against public sources. **No experimental results, citations, or runs were fabricated.** All team members take full academic responsibility for the content of this submission.

---

## Appendix C — Lecturer Feedback & Revision Log

| Milestone | Date Received | Lecturer Comment Summary | Team Action & Where Addressed |
|---|---|---|---|
| **G1** | *Pending* | *Awaiting lecturer review & topic approval (submission due 24 Dec 2026)* | *Will be addressed in Milestone G2 (14 Jan 2027)* |
