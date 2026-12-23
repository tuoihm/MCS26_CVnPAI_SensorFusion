# Literature Survey

A structured survey of recent multi-modal 3D object detection architectures (2023–2026) spanning LiDAR–Camera BEV fusion, calibration-alignment networks, domain generalization, LiDAR–4D Radar weather-robust fusion, and Camera–Radar real-time perception.

---

## Verified Paper Matrix

*All numerical metrics below are **author-reported** from the original publications.*

| ID | Method | Venue & Year | Modality | Fusion Paradigm | Author-Reported Key Results | Links | Deep Analysis |
|---|---|---|---|---|---|---|---|
| **P1** | **MambaFusion** | ICCV 2025 (Highlight) | LiDAR + Camera | Dense Global BEV Fusion (SSM / Mamba) | nuScenes val: 72.7% mAP / 75.0% NDS; test: 73.2% / 75.9% | [arXiv:2507.04369](https://arxiv.org/abs/2507.04369) · [Code](https://github.com/AutoLab-SAI-SJTU/MambaFusion) | [Analysis](close-reading-mambafusion.md) |
| **P2** | **GraphBEV** | ECCV 2024 | LiDAR + Camera | Graph-Aligned BEV (`LocalAlign` + `GlobalAlign`) | nuScenes val: 70.1% mAP / 72.9% NDS (+8.3% mAP under misalignment) | [arXiv:2403.11848](https://arxiv.org/abs/2403.11848) · [Code](https://github.com/adept-thu/GraphBEV) | [Analysis](close-reading-graphbev.md) |
| **P3** | **IS-Fusion** | CVPR 2024 (Highlight) | LiDAR + Camera | Hierarchical Scene + Instance BEV Fusion | nuScenes val: 72.8% mAP / 74.0% NDS; test: 73.0% / 75.2% | [arXiv:2403.15241](https://arxiv.org/abs/2403.15241) · [Code](https://github.com/yinjunbo/IS-Fusion) | [Analysis](close-reading-isfusion.md) |
| **P4** | **BEVFusion** | ICRA 2023 | LiDAR + Camera | Unified Multi-Task BEV Pooling | Foundational unified BEV baseline (base of GraphBEV) | [arXiv:2205.13542](https://arxiv.org/abs/2205.13542) · [Code](https://github.com/mit-han-lab/bevfusion) | Baseline |
| **P5** | **FastBEVFusion** | ROBOT 2026 / arXiv 2026 | LiDAR + Camera | Lightweight Real-Time BEV Fusion (>50 FPS) | nuScenes val: 62.0% mAP / 66.8% NDS (clean); 58.2% / 64.0% (misaligned) | [arXiv:2610.37153](https://arxiv.org/abs/2610.37153) | Efficiency Ref. |
| **P6** | **CoreNet** | Info. Fusion 2025 | LiDAR + Camera | Dual-Stream 2D-to-BEV + Decoupled Queries | nuScenes test: 73.3% mAP / 75.6% NDS (no TTA/ensemble) | [arXiv:2501.06550](https://arxiv.org/abs/2501.06550) | Alignment Ref. |
| **P7** | **CCF** | CVPR 2026 | LiDAR + Camera | Domain-Generalized Collaborative Fusion | Cross-domain OOD mAP gains across unseen cities/weather | [arXiv:2603.23276](https://arxiv.org/abs/2603.23276) · [Code](https://github.com/IMPL-Lab/CCF) | Domain Shift |
| **P8** | **L4DR** | AAAI 2025 (Oral) | LiDAR + 4D Radar | Early Pillar + Multi-Scale Gated Fusion | Up to +20.0% 3D mAP over LiDAR-only under severe fog (VoD/K-Radar) | [arXiv:2408.03677](https://arxiv.org/abs/2408.03677) · [Code](https://github.com/hudson-xun/L4DR) | Modality Contrast |
| **P9** | **RCBEVDet / ++** | CVPR 2024 | Camera + Radar | RCS-Aware BEV + Deformable Cross-Attention | 21–28 FPS; RCBEVDet++: 67.3% mAP / 72.7% NDS on nuScenes | [arXiv:2403.16440](https://arxiv.org/abs/2403.16440) · [Code](https://github.com/VDIGPKU/RCBEVDet) | Low-Cost Contrast |

---

## Dataset & Robustness Benchmark References

- **nuScenes** (Caesar et al., CVPR 2020) — [arXiv:1903.11027](https://arxiv.org/abs/1903.11027)
- **Robo3D / nuScenes-C** (Kong et al., ICCV 2023) — [arXiv:2303.17597](https://arxiv.org/abs/2303.17597)
- **MultiCorrupt** (Beemelmanns et al., 2024) — [arXiv:2402.11677](https://arxiv.org/abs/2402.11677)

---

## Deep Paper Analyses

- [MambaFusion (ICCV 2025 Highlight)](close-reading-mambafusion.md) *(Template)*
- [GraphBEV (ECCV 2024)](close-reading-graphbev.md) *(Template)*
- [IS-Fusion (CVPR 2024 Highlight)](close-reading-isfusion.md) *(Template)*

!!! tip "Adding a New Paper Review"
    Copy the paper-analysis starter from [Templates](../docs-guide/templates.md) and save a new `.md` file inside `docs/literature/`. It appears automatically in the sidebar via `awesome-nav`.
