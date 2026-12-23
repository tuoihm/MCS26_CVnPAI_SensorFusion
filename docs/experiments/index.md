# Experimental Design & Fair Comparison Protocol (G3)

!!! info "Milestone G3 Target — 21 January 2027 (23:59 Vietnam time)"
    **Status:** ⚪ Planned (Preliminary structure prepared at G1)  
    **Lead Owners:** Hoang Nguyen An Binh (`21026035`) & Nguyen Van Dung (`21026009`)

This section defines our research questions, testable hypotheses, fair comparison controls, and probing experiments. All finalized tables and plots will be summarized into Sections 4–7 of the [Canonical Results Report](../results/index.md).

---

## Research Questions & Hypotheses (Draft)

| ID | Research Question | Testable Hypothesis | Pass / Refute Criterion |
|---|---|---|---|
| **RQ1** | Does linear-complexity SSM fusion (`MambaFusion`) retain its accuracy lead over graph-aligned BEV fusion (`GraphBEV`) under progressive extrinsic calibration drift? | **H1:** `MambaFusion` leads on clean `nuScenes`, but degrades steeper than `GraphBEV` under rotational ($0.5^\circ\text{–}3.0^\circ$) and translational ($0.1\text{–}0.5\,\text{m}$) extrinsic errors, yielding lower $\text{mRR}$. | Compare $\text{mRR}$, $\Delta\text{mAP}$, and $\Delta\text{NDS}$ across identical seeded perturbation levels. |
| **RQ2** | What is the accuracy–resilience–efficiency Pareto frontier across `MambaFusion`, `GraphBEV`, and `BEVFusion`/`IS-Fusion`? | **H2:** `GraphBEV`'s KD-Tree alignment incurs measurable batch-1 latency overhead relative to `MambaFusion`, creating a distinct clean-speed vs. drift-resilience trade-off. | Profile identical GPU batch-1 `FPS`, latency (ms), peak `VRAM`, and `Params` alongside clean & corrupted `NDS`. |

---

## Fair Comparison Controls

To guarantee scientific fairness (`group.pdf` Section 6):

- [ ] **Identical Evaluation Split:** Same `nuScenes v1.0-val` (150 scenes, 6,019 keyframes) and identical sample ordering across all compared models.
- [ ] **No TTA / No Ensembling:** Disable Test-Time Augmentation and multi-model ensembling for every method.
- [ ] **Deterministic Perturbations:** Fixed random seeds stored in `configs/perturbations/` so every detector sees the exact same corrupted extrinsics and images.
- [ ] **Uniform Hardware Timing:** Measure batch-size-1 inference latency (`FPS`) and peak `VRAM` on the same GPU after identical warm-up iterations.

---

## Subpages

- [Datasets, Perturbations & Metrics](datasets-and-benchmarks.md)
- [Reproduction Log & Preliminary Results (G4–G5)](reproduction-and-results.md)
