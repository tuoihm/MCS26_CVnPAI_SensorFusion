# Paper Analysis — MambaFusion (ICCV 2025 Highlight)

!!! info "Paper Metadata"
    - **Title:** *MambaFusion: Height-Fidelity Dense Global Fusion for Multi-modal 3D Object Detection*
    - **Authors:** Hanshi Wang, Jin Gao, Weiming Hu, Zhipeng Zhang
    - **Venue & Year:** ICCV 2025 (Highlight) · [arXiv:2507.04369](https://arxiv.org/abs/2507.04369) · [Official Code](https://github.com/AutoLab-SAI-SJTU/MambaFusion)
    - **Status:** ⚪ Template *(In Preparation)*

---

## 1. Problem Definition
*Template — formalize LiDAR + multi-view camera inputs, 3D bounding-box outputs, and dense BEV global fusion scope.*

## 2. Motivation and Research Gap
*Template — analyze Z-axis height compression loss in standard BEV flattening and $O(N^2)$ scaling limits of Transformer global fusion.*

## 3. Main Idea and Scientific Contribution
*Template — summarize Height-Fidelity LiDAR Encoding and Hybrid Mamba Block contributions.*

## 4. Model Architecture and Mathematical Formulation
*Template — include architecture diagram (Mermaid or figure in `docs/assets/figures/`) and selective state-space model (SSM) equations.*

## 5. Training Strategy and Loss Functions
*Template — document backbone pretraining, optimizer, learning-rate schedule, data augmentations, and detection loss formulation.*

## 6. Datasets and Evaluation Protocol
*Template — specify nuScenes train/val/test setup, voxel resolution, image resolution, and TTA/non-TTA reporting.*

## 7. Experimental Results and Ablations
*Author-reported reference: 72.7% mAP / 75.0% NDS (nuScenes val), 73.2% mAP / 75.9% NDS (nuScenes test). Add detailed ablation breakdown here.*

## 8. Strengths, Limitations, and Open Questions
*Template — evaluate linear-time speed gains vs. custom CUDA `mamba_ssm` dependencies and unprobed sensitivity to extrinsic calibration drift.*
