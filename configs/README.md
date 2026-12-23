# Configurations (`configs/`)

*Planned for Milestones G3 (21 Jan 2027) and G4 (17 Feb 2027).*

This directory stores version-controlled configuration files for fair, reproducible evaluations across all compared 3D sensor-fusion methods:

- `mambafusion/` — Inference & evaluation configs for MambaFusion (`OpenPCDet`, TTA disabled).
- `graphbev/` — Clean and misalignment-perturbed configs for GraphBEV and BEVFusion.
- `isfusion/` — Reference baseline configs for IS-Fusion.
- `perturbations/` — Seeded extrinsic rotation (0.5°–3.0°), translation (0.1–0.5 m), and camera corruption schedules shared across all methods.
