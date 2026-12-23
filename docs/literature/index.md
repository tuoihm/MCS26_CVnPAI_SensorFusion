# Literature Review & SOTA Survey (G2)

!!! info "Milestone G2 Target — 14 January 2027 (23:59 Vietnam time)"
    **Status:** ⚪ Planned (Survey portfolio curated & verified at G1)  
    **Requirements (`group.pdf` Sec. 4 & 11.2):** Survey **8–12 research papers**; complete an 8-point **close reading** of **≥3 papers**, of which **≥2 were published within the last 3 years (2024–2026)**; compare methods and articulate which differences matter and which open gaps remain.

---

## G2 Compliance Checklist

- [x] Curate and verify 8–12 multi-modal 3D sensor fusion papers (9 core papers + 3 dataset/benchmark references verified)
- [x] Verify ≥2 of the 3 close-reading papers are published in 2024–2026 (all 3 are 2024–2025)
- [ ] Complete 8-point close reading: [MambaFusion (ICCV 2025)](close-reading-mambafusion.md)
- [ ] Complete 8-point close reading: [GraphBEV (ECCV 2024)](close-reading-graphbev.md)
- [ ] Complete 8-point close reading: [IS-Fusion (CVPR 2024)](close-reading-isfusion.md)
- [ ] Complete cross-method comparison & open-gap synthesis and merge into Section 3 of [Results Report](../results/index.md)

---

## Verified Paper Survey Matrix (2023–2026)

*All metrics below are **author-reported** from the original publications.*

| ID | Short Name | Venue & Year | Modality | Fusion Paradigm | Author-Reported Key Results | Official Resources | Close-Reading Track |
|---|---|---|---|---|---|---|---|
| **P1** | **MambaFusion** | ICCV 2025 (Highlight) | LiDAR + Camera | Dense Global BEV Fusion (SSM / Mamba) | nuScenes val: 72.7% mAP / 75.0% NDS; test: 73.2% / 75.9% | [arXiv:2507.04369](https://arxiv.org/abs/2507.04369) · [Code](https://github.com/AutoLab-SAI-SJTU/MambaFusion) | [Close Reading #1](close-reading-mambafusion.md) |
| **P2** | **GraphBEV** | ECCV 2024 | LiDAR + Camera | Graph-Aligned BEV (`LocalAlign` + `GlobalAlign`) | nuScenes val: 70.1% mAP / 72.9% NDS (+8.3% mAP under misalignment) | [arXiv:2403.11848](https://arxiv.org/abs/2403.11848) · [Code](https://github.com/adept-thu/GraphBEV) | [Close Reading #2](close-reading-graphbev.md) |
| **P3** | **IS-Fusion** | CVPR 2024 (Highlight) | LiDAR + Camera | Hierarchical Scene + Instance BEV Fusion | nuScenes val: 72.8% mAP / 74.0% NDS; test: 73.0% / 75.2% | [arXiv:2403.15241](https://arxiv.org/abs/2403.15241) · [Code](https://github.com/yinjunbo/IS-Fusion) | [Close Reading #3](close-reading-isfusion.md) |
| **P4** | **BEVFusion** | ICRA 2023 | LiDAR + Camera | Unified Multi-Task BEV Pooling | Foundational unified BEV baseline (base of GraphBEV) | [arXiv:2205.13542](https://arxiv.org/abs/2205.13542) · [Code](https://github.com/mit-han-lab/bevfusion) | Baseline Reference |
| **P5** | **FastBEVFusion** | ROBOT 2026 / arXiv 2026 | LiDAR + Camera | Lightweight Real-Time BEV Fusion (>50 FPS) | nuScenes val: 62.0% mAP / 66.8% NDS (clean); 58.2% / 64.0% (misaligned) | [arXiv:2610.37153](https://arxiv.org/abs/2610.37153) | Efficiency Benchmark |
| **P6** | **CoreNet** | Info. Fusion 2025 | LiDAR + Camera | Dual-Stream 2D-to-BEV + Decoupled Queries | nuScenes test: 73.3% mAP / 75.6% NDS (no TTA/ensemble) | [arXiv:2501.06550](https://arxiv.org/abs/2501.06550) | Alignment Contrast |
| **P7** | **CCF** | CVPR 2026 | LiDAR + Camera | Domain-Generalized Collaborative Fusion | Cross-domain OOD mAP gains across unseen cities/weather | [arXiv:2603.23276](https://arxiv.org/abs/2603.23276) · [Code](https://github.com/IMPL-Lab/CCF) | Domain-Shift Gap |
| **P8** | **L4DR** | AAAI 2025 (Oral) | LiDAR + 4D Radar | Early Pillar + Multi-Scale Gated Fusion | Up to +20.0% 3D mAP over LiDAR-only under severe fog (VoD/K-Radar) | [arXiv:2408.03677](https://arxiv.org/abs/2408.03677) · [Code](https://github.com/hudson-xun/L4DR) | Modality Contrast |
| **P9** | **RCBEVDet / ++** | CVPR 2024 | Camera + Radar | RCS-Aware BEV + Deformable Cross-Attention | 21–28 FPS; RCBEVDet++: 67.3% mAP / 72.7% NDS on nuScenes | [arXiv:2403.16440](https://arxiv.org/abs/2403.16440) · [Code](https://github.com/VDIGPKU/RCBEVDet) | Low-Cost Contrast |

### Dataset & Robustness Benchmark References

- **nuScenes** (Caesar et al., CVPR 2020) — [arXiv:1903.11027](https://arxiv.org/abs/1903.11027)
- **Robo3D / nuScenes-C** (Kong et al., ICCV 2023) — [arXiv:2303.17597](https://arxiv.org/abs/2303.17597)
- **MultiCorrupt** (Beemelmanns et al., 2024) — [arXiv:2402.11677](https://arxiv.org/abs/2402.11677)

---

!!! tip "Adding Another Paper Analysis"
    To add a new paper review page (e.g., `close-reading-l4dr.md` or `survey-notes-corenet.md`), copy the template from [Templates](../docs-guide/templates.md) and save a new `.md` file directly in `docs/literature/`. It will appear in this sidebar automatically via `awesome-nav`.
