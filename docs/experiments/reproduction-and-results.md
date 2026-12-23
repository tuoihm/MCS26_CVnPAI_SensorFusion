# Benchmark Results & Failure Cases *(Template)*

!!! note "Template Status"
    No benchmark runs have been executed yet. All tables below are structured templates to be populated strictly with verified, reproducible runs from `scripts/`.

---

## 1. Clean Baseline Reproduction (`nuScenes v1.0-val`)

| Method | Checkpoint Source | Author mAP / NDS | Reproduced mAP / NDS | Batch-1 FPS | Peak VRAM (GB) | Params (M) | Run Script |
|---|---|---|---|---|---|---|---|
| `MambaFusion` | Official OpenPCDet | 72.7 / 75.0 | — | — | — | — | — |
| `GraphBEV` | Official BEVFusion-MIT | 70.1 / 72.9 | — | — | — | — | — |
| `BEVFusion` | Official MIT | *Ref* | — | — | — | — | — |
| `IS-Fusion` | Official CVPR 2024 | 72.8 / 74.0 | — | — | — | — | — |

---

## 2. Extrinsic Misalignment Sweep

| Method | Clean NDS | Rot $0.5^\circ$ | Rot $1.0^\circ$ | Rot $2.0^\circ$ | Rot $3.0^\circ$ | Trans $0.25\,\text{m}$ | Trans $0.50\,\text{m}$ | Mean $\text{mRR}$ (%) |
|---|---|---|---|---|---|---|---|---|
| `MambaFusion` | — | — | — | — | — | — | — | — |
| `GraphBEV` | — | — | — | — | — | — | — | — |
| `BEVFusion` | — | — | — | — | — | — | — | — |

---

## 3. Sensor Corruption Sweep

| Method | Clean NDS | 1-Cam Blackout | 3-Cam Blackout | 6-Cam Blackout | Fog / Blur | Mean $\text{mRR}$ (%) |
|---|---|---|---|---|---|---|
| `MambaFusion` | — | — | — | — | — | — |
| `GraphBEV` | — | — | — | — | — | — |
| `BEVFusion` | — | — | — | — | — | — |

---

## 4. Qualitative Analysis & Failure Cases

*Save rendered BEV and multi-view camera overlays under `docs/assets/figures/` and embed them here with scene tokens, perturbation settings, and root-cause analysis.*
