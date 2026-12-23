# Datasets, Probing Benchmarks & Metrics

## 1. Primary Dataset — nuScenes

- **Citation:** H. Caesar et al., *"nuScenes: A Multimodal Dataset for Autonomous Driving,"* CVPR 2020 ([arXiv:1903.11027](https://arxiv.org/abs/1903.11027)).
- **Sensor Rig:** 6 surround-view RGB cameras, 1 32-beam spinning LiDAR (20 Hz), 5 mmWave radars.
- **Splits Used:**
  - `v1.0-mini` (10 scenes): Fast environment validation, unit testing of perturbation hooks, and visualization prototyping.
  - `v1.0-val` (150 scenes, 6,019 keyframes, 10 object classes): Final comparative benchmark.

---

## 2. Probing & Stress-Test Suite

### 2.1 Extrinsic Calibration Misalignment
Inject controlled perturbations into the LiDAR-to-camera extrinsic matrix $T_{\text{lidar}\to\text{cam}} = [R \mid t]$ at inference time (aligned with `GraphBEV` and `MultiCorrupt`):

| Perturbation Type | Severity Levels | Physical Motivation |
|---|---|---|
| **3D Rotation Error ($\Delta\theta$)** | $\pm 0.5^\circ,\ \pm 1.0^\circ,\ \pm 2.0^\circ,\ \pm 3.0^\circ$ | Sensor bracket vibration, chassis torsion, mounting tolerance |
| **3D Translation Error ($\Delta t$)** | $0.10\,\text{m},\ 0.25\,\text{m},\ 0.50\,\text{m}$ | Thermal expansion, post-impact calibration offset |
| **Combined Drift** | Joint rotation + translation sweep | Compounded real-world miscalibration |

### 2.2 Multi-Modal Sensor Corruptions
Aligned with **Robo3D / nuScenes-C** ([arXiv:2303.17597](https://arxiv.org/abs/2303.17597)) and **MultiCorrupt** ([arXiv:2402.11677](https://arxiv.org/abs/2402.11677)):

- **Camera Dropout (Blackout):** Zeroing out 1, 3, or all 6 camera views to test graceful fallback to LiDAR.
- **Visual Degradation:** Synthetic camera fog / motion blur to evaluate cross-modal feature interference.

---

## 3. Evaluation Metrics

| Category | Metrics | Purpose |
|---|---|---|
| **Detection Accuracy** | `mAP`, `NDS`, `mATE`, `mASE`, `mAOE`, `mAVE`, `mAAE`, per-class AP | Standard 3D detection and localization/orientation precision |
| **Robustness / Resilience** | $\text{mRR} = \frac{1}{|C|} \sum_{c \in C} \frac{\text{Metric}_{\text{corrupted}}(c)}{\text{Metric}_{\text{clean}}} \times 100\%$, $\Delta\text{mAP}$, $\Delta\text{NDS}$ | Relative retention under calibration drift & corruptions |
| **Computational Cost** | Batch-1 `FPS`, mean latency (ms), peak `VRAM` (GB), `Params` (M) | Real-time automotive ECU deployment feasibility |
