# Configurations (`configs/`)

Version-controlled configuration files for fair, reproducible evaluation across all compared 3D sensor-fusion models:

- `mambafusion/` — Inference & evaluation configs for `MambaFusion` (`OpenPCDet`, TTA disabled).
- `graphbev/` — Clean and misalignment-perturbed configs for `GraphBEV` and `BEVFusion`.
- `isfusion/` — Reference baseline configs for `IS-Fusion`.
- `perturbations/` — Seeded extrinsic rotation (0.5°–3.0°), translation (0.1–0.5 m), and camera corruption schedules shared across all methods.
