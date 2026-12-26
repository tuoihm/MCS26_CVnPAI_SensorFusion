# Literature Review

!!! info "Phase 2 Status — 🟡 In Progress"
    **Literature Review & SOTA Analysis** is currently underway across all 4 PICs (4 Close Readings + 4 Literature Reviews). Track per-member status on the [Project Roadmap](../overview/plan.md).

## Initial Reading List (8 Curated Papers, 2024–2026)

Our 8 curated papers are divided evenly across 4 team members — each acting as **Person In Charge (PIC)** for **1 Close Reading paper** (all 4 focusing on LiDAR + Camera on `nuScenes`) and **1 Literature Review paper** providing real-time efficiency, cross-domain, and radar-modality context:

| ID | Short Name | Full Paper Title & Authors | Venue & Year | Modality | Review Track | PIC | Links |
|---|---|---|---|---|---|---|---|
| **P1** | **MambaFusion** | H. Wang, J. Gao, W. Hu, Z. Zhang, *"MambaFusion: Height-Fidelity Dense Global Fusion for Multi-modal 3D Object Detection"* | ICCV 2025 (Highlight) | LiDAR + Camera | **Close Reading** | Hoang Minh Tuoi | [arXiv:2507.04369](https://arxiv.org/abs/2507.04369) · [GitHub](https://github.com/AutoLab-SAI-SJTU/MambaFusion) |
| **P2** | **CCF** | Y. Wu, K. Wang, Y. Pan, N. Zhao, *"CCF: Complementary Collaborative Fusion for Domain Generalized Multi-Modal 3D Object Detection"* | CVPR 2026 | LiDAR + Camera | Literature Review | Nguyen Van Dung | [arXiv:2603.23276](https://arxiv.org/abs/2603.23276) · [GitHub](https://github.com/IMPL-Lab/CCF) |
| **P3** | **FastBEVFusion** | T. Sanitz, E. Gülsoylu, S. Frintrop, C. Wilms, *"FastBEVFusion: Simple Multi-Modal Fusion for 3D Object Detection at 50 FPS"* | ROBOT 2026 / arXiv 2026 | LiDAR + Camera | Literature Review | Trinh Minh Khoi | [arXiv:2610.37153](https://arxiv.org/abs/2610.37153) |
| **P4** | **CoreNet** | Y. Li, Y. Yang, Z. Lei, *"CoreNet: Conflict Resolution Network for Point-Pixel Misalignment and Sub-Task Suppression of 3D LiDAR-Camera Object Detection"* | Info. Fusion 2025 | LiDAR + Camera | **Close Reading** | Trinh Minh Khoi | [arXiv:2501.06550](https://arxiv.org/abs/2501.06550) · [GitHub](https://github.com/liyih/CoreNet) |
| **P5** | **L4DR** | X. Huang et al., *"L4DR: LiDAR-4DRadar Fusion for Weather-Robust 3D Object Detection"* | AAAI 2025 (Oral) | LiDAR + 4D Radar | Literature Review | Hoang Nguyen An Binh | [arXiv:2408.03677](https://arxiv.org/abs/2408.03677) · [GitHub](https://github.com/ylwhxht/L4DR) |
| **P6** | **GraphBEV** | Z. Song et al., *"GraphBEV: Towards Robust BEV Feature Alignment for Multi-Modal 3D Object Detection"* | ECCV 2024 | LiDAR + Camera | **Close Reading** | Hoang Nguyen An Binh | [arXiv:2403.11848](https://arxiv.org/abs/2403.11848) · [GitHub](https://github.com/adept-thu/GraphBEV) |
| **P7** | **IS-Fusion** | J. Yin et al., *"IS-Fusion: Instance-Scene Collaborative Fusion for Multimodal 3D Object Detection"* | CVPR 2024 (Highlight) | LiDAR + Camera | **Close Reading** | Nguyen Van Dung | [arXiv:2403.15241](https://arxiv.org/abs/2403.15241) · [GitHub](https://github.com/yinjunbo/IS-Fusion) |
| **P8** | **RCBEVDet / ++** | Z. Lin et al., *"RCBEVDet: Radar-camera Fusion in Bird's Eye View for 3D Object Detection"* (and extended *RCBEVDet++*) | CVPR 2024 (Ext. 2024) | Camera + Radar | Literature Review | Hoang Minh Tuoi | [arXiv:2403.16440](https://arxiv.org/abs/2403.16440) · [arXiv:2409.04979](https://arxiv.org/abs/2409.04979) · [GitHub](https://github.com/VDIGPKU/RCBEVDet) |

*(Foundational baseline referenced for `GraphBEV`: **BEVFusion**, Z. Liu et al., ICRA 2023 — [arXiv:2205.13542](https://arxiv.org/abs/2205.13542) · [GitHub](https://github.com/mit-han-lab/bevfusion).)*

---

## Close Readings

*In progress across all 4 PICs.*

---

## Comparative Analysis & Open Research Gaps

*In progress.*

---

!!! tip "Adding Paper Analyses"
    When ready, create new `.md` files directly inside `docs/literature/` (for example using [Starter Templates](../docs-guide/templates.md)). They will appear in the sidebar automatically.
