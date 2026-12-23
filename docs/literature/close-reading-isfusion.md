# Close Reading #3 — IS-Fusion (CVPR 2024 Highlight)

!!! info "Paper Metadata & Ownership"
    - **Title:** *IS-Fusion: Instance-Scene Collaborative Fusion for Multimodal 3D Object Detection*
    - **Authors:** Junbo Yin, Jianbing Shen, Runnan Chen, Wei Li, Ruigang Yang, Pascal Frossard, Wenguan Wang
    - **Venue & Year:** CVPR 2024 (Highlight) · [arXiv:2403.15241](https://arxiv.org/abs/2403.15241) · [Official Code](https://github.com/yinjunbo/IS-Fusion)
    - **Owner:** Nguyen Van Dung (`21026009`) · **Status:** ⚪ Template Ready for G2 (Due 14 Jan 2027)

---

## 1. Problem Definition
*To be completed in G2: define scene-level vs. instance-level multi-modal 3D object detection in BEV space.*

## 2. Motivation and Research Gap
*To be completed in G2: explain why uniform dense BEV fusion dilutes small foreground objects (pedestrians, cyclists) under sparse LiDAR returns.*

## 3. Main Idea and Scientific Contribution
*To be completed in G2: summarize Hierarchical Scene Fusion (HSF) and Instance-Guided Fusion (IGF) collaboration.*

## 4. Model Architecture and Mathematical Formulation
*To be completed in G2: document Point-to-Grid / Grid-to-Region transformers (HSF) and instance candidate mining/interaction (IGF).*

## 5. Training Strategy and Loss Functions
*To be completed in G2: specify 10-epoch training schedule, optimizer, and detection/instance supervision losses.*

## 6. Datasets and Evaluation Protocol
*To be completed in G2: detail nuScenes validation/test protocol and evaluation splits.*

## 7. Experimental Results and Ablations
*Author-reported reference: 72.8% mAP / 74.0% NDS (nuScenes val), 73.0% mAP / 75.2% NDS (nuScenes test). Complete full ablation breakdown in G2.*

## 8. Strengths, Limitations, and Open Questions
*To be completed in G2: assess strong small-object accuracy and clean checkpoint reproducibility vs. memory footprint and sensitivity to uncalibrated sensors.*
