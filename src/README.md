# Source Code (`src/`)

Shared, model-agnostic evaluation, perturbation, and profiling modules:

- `misalignment/` — Deterministic LiDAR-to-camera extrinsic rotation/translation perturbation hooks.
- `corruptions/` — Multi-modal camera blackout and visual degradation wrappers (aligned with `MultiCorrupt` / `Robo3D nuScenes-C`).
- `profiling/` — Unified batch-size-1 latency (`FPS`), peak GPU `VRAM`, and parameter-count benchmarking utilities.
- `visualization/` — Multi-view camera projection and BEV 3D bounding-box plotting for qualitative and failure-case analysis.
