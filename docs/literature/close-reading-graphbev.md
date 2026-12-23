# Close Reading #2 — GraphBEV (ECCV 2024)

!!! info "Paper Metadata & Ownership"
    - **Title:** *GraphBEV: Towards Robust BEV Feature Alignment for Multi-Modal 3D Object Detection*
    - **Authors:** Ziying Song, Lei Yang, Shaoqing Xu, Lin Liu, Dongyang Xu, Caiyan Jia, Feiyang Jia, Li Wang
    - **Venue & Year:** ECCV 2024 · [arXiv:2403.11848](https://arxiv.org/abs/2403.11848) · [Official Code](https://github.com/adept-thu/GraphBEV)
    - **Owner:** Hoang Nguyen An Binh (`21026035`) · **Status:** ⚪ Template Ready for G2 (Due 14 Jan 2027)

---

## 1. Problem Definition
*To be completed in G2: formalize LiDAR–Camera BEV feature misalignment caused by imperfect LSS depth estimation and extrinsic calibration drift.*

## 2. Motivation and Research Gap
*To be completed in G2: explain why vanilla `BEVFusion` degrades rapidly under slight rotational/translational calibration errors.*

## 3. Main Idea and Scientific Contribution
*To be completed in G2: detail `LocalAlign` (KD-Tree $k$-NN local depth-graph encoding) and `GlobalAlign` (learnable BEV offset compensation).*

## 4. Model Architecture and Mathematical Formulation
*To be completed in G2: present graph construction equations, neighbor aggregation, and global deformable BEV alignment formulation.*

## 5. Training Strategy and Loss Functions
*To be completed in G2: document synthetic misalignment noise injection during training, base BEVFusion schedule, and loss functions.*

## 6. Datasets and Evaluation Protocol
*To be completed in G2: specify nuScenes 3D detection and BEV map segmentation protocols plus misalignment noise injection settings.*

## 7. Experimental Results and Ablations
*Author-reported reference: 70.1% mAP / 72.9% NDS (nuScenes val clean), +1.6% mAP over BEVFusion clean, and +8.3% mAP over BEVFusion under misalignment noise. Complete full ablation breakdown in G2.*

## 8. Strengths, Limitations, and Open Questions
*To be completed in G2: analyze strong calibration resilience vs. KD-Tree neighbor-search runtime overhead and older PyTorch/MMCV stack dependencies.*
