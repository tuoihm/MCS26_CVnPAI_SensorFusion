# Reproduction Log & Results (G4–G5)

!!! warning "Planned for Milestone G4 (17 February 2027) & Milestone G5 (2 March 2027)"
    No runs have been executed yet at Milestone G1. All tables below are structured templates to be populated strictly with verified, reproducible team runs from `scripts/`.

---

## 1. Clean Baseline Reproduction (`nuScenes v1.0-val`)

| Method | Checkpoint Source | Author mAP / NDS | Reproduced mAP / NDS | Batch-1 FPS | Peak VRAM (GB) | Params (M) | Run Script |
|---|---|---|---|---|---|---|---|
| `MambaFusion` | Official OpenPCDet | 72.7 / 75.0 | *TBD (G4)* | *TBD* | *TBD* | *TBD* | *TBD* |
| `GraphBEV` | Official BEVFusion-MIT | 70.1 / 72.9 | *TBD (G4)* | *TBD* | *TBD* | *TBD* | *TBD* |
| `BEVFusion` | Official MIT | *Ref* | *TBD (G4)* | *TBD* | *TBD* | *TBD* | *TBD* |
| `IS-Fusion` | Official CVPR'24 | 72.8 / 74.0 | *TBD (G4)* | *TBD* | *TBD* | *TBD* | *TBD* |

---

## 2. Extrinsic Misalignment Sweep Results

| Method | Clean NDS | Rot $0.5^\circ$ | Rot $1.0^\circ$ | Rot $2.0^\circ$ | Rot $3.0^\circ$ | Trans $0.25\,\text{m}$ | Trans $0.50\,\text{m}$ | Mean $\text{mRR}$ (%) |
|---|---|---|---|---|---|---|---|---|
| `MambaFusion` | *TBD* | *TBD* | *TBD* | *TBD* | *TBD* | *TBD* | *TBD* | *TBD* |
| `GraphBEV` | *TBD* | *TBD* | *TBD* | *TBD* | *TBD* | *TBD* | *TBD* | *TBD* |
| `BEVFusion` | *TBD* | *TBD* | *TBD* | *TBD* | *TBD* | *TBD* | *TBD* | *TBD* |

---

## 3. Qualitative Analysis & Failure Cases

*Save rendered BEV and multi-view camera overlays under `docs/assets/figures/` and embed them here with scene tokens, perturbation settings, and root-cause analysis.*
