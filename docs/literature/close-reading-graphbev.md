# Paper Analysis — GraphBEV (ECCV 2024)

!!! info "Paper Metadata"
    - **Title:** *GraphBEV: Towards Robust BEV Feature Alignment for Multi-Modal 3D Object Detection*
    - **Authors:** Ziying Song, Lei Yang, Shaoqing Xu, Lin Liu, Dongyang Xu, Caiyan Jia, Feiyang Jia, Li Wang
    - **Venue & Year:** ECCV 2024 · [arXiv:2403.11848](https://arxiv.org/abs/2403.11848) · [Official Code](https://github.com/adept-thu/GraphBEV)
    - **Status:** ⚪ Template *(In Preparation)*

---

## 1. Problem Definition
*Template — formalize LiDAR–Camera BEV feature misalignment caused by imperfect LSS depth estimation and extrinsic calibration drift.*

## 2. Motivation and Research Gap
*Template — explain why vanilla `BEVFusion` degrades rapidly under slight rotational/translational calibration errors.*

## 3. Main Idea and Scientific Contribution
*Template — detail `LocalAlign` (KD-Tree $k$-NN local depth-graph encoding) and `GlobalAlign` (learnable BEV offset compensation).*

## 4. Model Architecture and Mathematical Formulation
*Template — present graph construction equations, neighbor aggregation, and global deformable BEV alignment formulation.*

## 5. Training Strategy and Loss Functions
*Template — document synthetic misalignment noise injection during training, base BEVFusion schedule, and loss functions.*

## 6. Datasets and Evaluation Protocol
*Template — specify nuScenes 3D detection and BEV map segmentation protocols plus misalignment noise injection settings.*

## 7. Experimental Results and Ablations
*Author-reported reference: 70.1% mAP / 72.9% NDS (nuScenes val clean), +1.6% mAP over BEVFusion clean, and +8.3% mAP over BEVFusion under misalignment noise. Add detailed ablation breakdown here.*

## 8. Strengths, Limitations, and Open Questions
*Template — analyze strong calibration resilience vs. KD-Tree neighbor-search runtime overhead and older PyTorch/MMCV stack dependencies.*
