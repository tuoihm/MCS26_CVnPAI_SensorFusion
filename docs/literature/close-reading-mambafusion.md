# Close Reading #1 — MambaFusion (ICCV 2025 Highlight)

!!! info "Paper Metadata & Ownership"
    - **Title:** *MambaFusion: Height-Fidelity Dense Global Fusion for Multi-modal 3D Object Detection*
    - **Authors:** Hanshi Wang, Jin Gao, Weiming Hu, Zhipeng Zhang
    - **Venue & Year:** ICCV 2025 (Highlight) · [arXiv:2507.04369](https://arxiv.org/abs/2507.04369) · [Official Code](https://github.com/AutoLab-SAI-SJTU/MambaFusion)
    - **Owner:** Hoang Minh Tuoi (`21026023`) · **Status:** ⚪ Template Ready for G2 (Due 14 Jan 2027)

---

## 1. Problem Definition
*To be completed in G2: formalize LiDAR + multi-view camera inputs, 3D detection outputs, and dense BEV global fusion scope.*

## 2. Motivation and Research Gap
*To be completed in G2: analyze Z-axis height compression loss in standard BEV flattening and $O(N^2)$ scaling limits of Transformer global fusion.*

## 3. Main Idea and Scientific Contribution
*To be completed in G2: summarize Height-Fidelity LiDAR Encoding and Hybrid Mamba Block contributions.*

## 4. Model Architecture and Mathematical Formulation
*To be completed in G2: include architecture diagram (Mermaid or figure in `docs/assets/figures/`) and selective state-space model (SSM) equations.*

## 5. Training Strategy and Loss Functions
*To be completed in G2: document backbone pretraining, optimizer, learning-rate schedule, data augmentations, and detection loss formulation.*

## 6. Datasets and Evaluation Protocol
*To be completed in G2: specify nuScenes train/val/test setup, voxel resolution, image resolution, and TTA/non-TTA reporting.*

## 7. Experimental Results and Ablations
*Author-reported reference: 72.7% mAP / 75.0% NDS (nuScenes val), 73.2% mAP / 75.9% NDS (nuScenes test). Complete full ablation breakdown in G2.*

## 8. Strengths, Limitations, and Open Questions
*To be completed in G2: evaluate linear-time speed gains vs. custom CUDA `mamba_ssm` dependencies and unprobed sensitivity to extrinsic calibration drift.*
