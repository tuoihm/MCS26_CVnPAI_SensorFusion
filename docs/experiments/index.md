# Experimental Protocol

This section defines our research questions, testable hypotheses, fair comparison controls, and probing experiments. Finalized tables and plots are summarized into the [Technical Report](../results/index.md).

---

## Research Questions & Hypotheses

| ID | Research Question | Testable Hypothesis | Evaluation Criterion |
|---|---|---|---|
| **RQ1** | Does linear-complexity SSM fusion (`MambaFusion`) retain its accuracy lead over graph-aligned BEV fusion (`GraphBEV`) under progressive extrinsic calibration drift? | **H1:** `MambaFusion` leads on clean `nuScenes`, but degrades steeper than `GraphBEV` under rotational ($0.5^\circ\text{–}3.0^\circ$) and translational ($0.1\text{–}0.5\,\text{m}$) extrinsic errors, yielding lower $\text{mRR}$. | Compare $\text{mRR}$, $\Delta\text{mAP}$, and $\Delta\text{NDS}$ across identical seeded perturbation levels. |
| **RQ2** | What is the accuracy–resilience–efficiency Pareto frontier across `MambaFusion`, `GraphBEV`, and `BEVFusion`/`IS-Fusion`? | **H2:** `GraphBEV`'s KD-Tree alignment incurs measurable batch-1 latency overhead relative to `MambaFusion`, creating a distinct clean-speed vs. drift-resilience trade-off. | Profile identical GPU batch-1 `FPS`, latency (ms), peak `VRAM`, and `Params` alongside clean & corrupted `NDS`. |

---

## Fair Comparison Controls

- [ ] **Identical Evaluation Split:** Same `nuScenes v1.0-val` (150 scenes, 6,019 keyframes) and identical sample ordering across all compared models.
- [ ] **No TTA / No Ensembling:** Disable Test-Time Augmentation and multi-model ensembling for every method.
- [ ] **Deterministic Perturbations:** Fixed random seeds stored in `configs/perturbations/` so every detector sees the exact same corrupted extrinsics and images.
- [ ] **Uniform Hardware Timing:** Measure batch-size-1 inference latency (`FPS`) and peak `VRAM` on the same GPU after identical warm-up iterations.

---

## Subpages

- [Datasets, Perturbations & Metrics](datasets-and-benchmarks.md)
- [Benchmark Results & Failure Cases](reproduction-and-results.md)
