# Team Information & Task Division

!!! info "Team Composition & Individual Defence Policy"
    Per Section 2 and Section 11.1 of the course brief (`group.pdf`), a team consists of 3–4 students and **every member has a stated part of the work**. Per Section 10 (*Presentation and defence*), **every member is individually responsible** for mastering all studied papers, mathematical formulations, experimental designs, codebase modules, and scientific conclusions.

---

## 1. Team Roster

| No. | Student ID | Full Name | VGU Email | GitHub / Personal Site | Primary Project Track |
|---|---|---|---|---|---|
| 1 | `21026023` | **Hoang Minh Tuoi** | [21026023@student.vgu.edu.vn](mailto:21026023@student.vgu.edu.vn) | [@tuoihm](https://github.com/tuoihm) · [Site](https://tuoihm.github.io/courses/cv-perceptive-ai/) | Project Lead, Infrastructure & **MambaFusion** Track |
| 2 | `21026035` | **Hoang Nguyen An Binh** | [21026035@student.vgu.edu.vn](mailto:21026035@student.vgu.edu.vn) | *TBD* | **GraphBEV / BEVFusion** Track & G3 Experimental Design Lead |
| 3 | `21026009` | **Nguyen Van Dung** | [21026009@student.vgu.edu.vn](mailto:21026009@student.vgu.edu.vn) | *TBD* | **Robustness, Misalignment & Corruption Harness** Track |
| 4 | `21026039` | **Trinh Minh Khoi** | [21026039@student.vgu.edu.vn](mailto:21026039@student.vgu.edu.vn) | *TBD* | **G2 Literature Synthesis**, Qualitative Analysis & Deliverables Track |

*(Teammate GitHub handles and personal GitHub Pages URLs will be added here as each member publishes their personal course landing page.)*

---

## 2. Four-Way Division of Work (G1–G6)

=== "Hoang Minh Tuoi (21026023)"

    **Project Lead, Infrastructure & MambaFusion Track**

    - **Coordination & Infrastructure:** Repository governance (`MCS26_CVnPAI_SensorFusion`), Material for MkDocs CI/CD (`pages.yml`), progressive [Results Report](../results/index.md) integration (G1–G5), and milestone compliance audits.
    - **Literature (G2):** Deep 8-point close reading of **MambaFusion** (ICCV 2025 Highlight) — Height-Fidelity LiDAR Encoding, Hybrid Mamba Block SSM formulation, training losses, and ablations.
    - **Experiments (G3–G4):** Set up reproducible `OpenPCDet` + Mamba/SSM CUDA environment; reproduce clean `MambaFusion` pretrained evaluation on `nuScenes`; lead computational cost profiling (`FPS` at batch=1, peak `VRAM`, parameter counts).
    - **Analysis (G5):** Synthesize accuracy-vs-efficiency comparisons and lead G1–G4 lecturer feedback integration.

=== "Hoang Nguyen An Binh (21026035)"

    **GraphBEV / BEVFusion Track & Experimental Design Lead**

    - **Experimental Design Lead (G3):** Define formal research questions, testable hypotheses, fair comparison controls (shared splits, TTA off, fixed random seeds), and reproduction checklist.
    - **Literature (G2):** Deep 8-point close reading of **GraphBEV** (ECCV 2024) and architectural comparison with **BEVFusion** (ICRA 2023) — `LocalAlign` KD-Tree $k$-NN depth graph and `GlobalAlign` learnable offset formulation.
    - **Experiments (G3–G4):** Set up reproducible `BEVFusion`/`GraphBEV` environment; reproduce clean and misaligned `GraphBEV` & `BEVFusion` baselines on `nuScenes`.
    - **Analysis (G5):** Dissect alignment-module impact on localization/orientation errors (`mATE`, `mAOE`) and author methodology/discussion sections.

=== "Nguyen Van Dung (21026009)"

    **Robustness & Probing Harness Track**

    - **Literature (G2):** Deep 8-point close reading of **IS-Fusion** (CVPR 2024 Highlight) plus benchmark review of **MultiCorrupt** (2024) and **Robo3D / nuScenes-C** (ICCV 2023).
    - **Engineering & Probing (G3–G4):** Implement the unified, model-agnostic **extrinsic calibration misalignment injector** (progressive rotation $0.5^\circ\text{–}3.0^\circ$, translation $0.1\text{–}0.5\,\text{m}$) and **camera corruption / blackout suite** in `src/` so every compared model sees identical perturbed inputs.
    - **Evaluation (G4–G5):** Run `IS-Fusion` pretrained reference baseline (where compute permits) and compute standardized robustness metrics (`mRR`, $\Delta\text{mAP}$, $\Delta\text{NDS}$, per-class & distance-stratified breakdown).

=== "Trinh Minh Khoi (21026039)"

    **Literature Synthesis, Visualization & Final Deliverables Track**

    - **Literature (G2):** Lead broader 8–12 paper comparative synthesis covering **FastBEVFusion** (ROBOT 2026), **CoreNet** (Info. Fusion 2025), **CCF** (CVPR 2026), **L4DR** (AAAI 2025 Oral), and **RCBEVDet** (CVPR 2024), producing comparative taxonomy tables and identifying open gaps.
    - **Qualitative Analysis (G4–G5):** Build BEV and multi-view camera 3D bounding-box visualization scripts; curate side-by-side failure cases (occluded pedestrians, calibration-shifted false positives, low-light/fog errors) and draft Limitations & Ethical Considerations (Sec. 8).
    - **Final Artefacts (G5–G6):** Coordinate the **Short VGU PDF Report** (with clickable links to Results, Code, and Video), slide deck for the 15-minute defence, and the **~10-minute YouTube team presentation video**.

---

## 3. Milestone Ownership Matrix

| Milestone | Lead Owner(s) | Supporting Contributors | Joint Team Responsibilities |
|---|---|---|---|
| **G1 — Proposal** (24 Dec 2026) | Hoang Minh Tuoi | All members | Topic lock, task split sign-off, repo & personal site link verification |
| **G2 — Literature Review** (14 Jan 2027) | Trinh Minh Khoi & All Members | Each member owns ≥1 close reading | Cross-review all 3 close readings & comparative synthesis table |
| **G3 — Experimental Design** (21 Jan 2027) | Hoang Nguyen An Binh & Nguyen Van Dung | Hoang Minh Tuoi, Trinh Minh Khoi | Lock fair evaluation protocol, metrics, and perturbation seeds |
| **G4 — Preliminary Results** (17 Feb 2027) | Hoang Minh Tuoi, An Binh & Van Dung | Trinh Minh Khoi (visualizations) | Verify clean repo reproducibility & publish first results on Results Page |
| **G5 — Final Submission** (02 Mar 2027) | All Members (PDF/Video: Trinh Minh Khoi) | All members | Verify all 4 live links on every member's personal site + AI Disclosure |
| **G6 — Defence** (03–04 Mar 2027) | All Members (Individual Q&A) | Mock defence session across all 4 | Every member masters all papers, math, code internals & conclusions |

---

## 4. Collaboration Norms & Contribution Log

### Collaboration Workflow
- **Markdown-First Docs:** Add or edit `.md` files inside `docs/` — see [Docs Authoring Guide](../docs-guide/index.md) for conventions and local preview commands.
- **Branching & PRs:** Feature branches per milestone/module (e.g., `g2/lit-review`, `g4/misalignment-harness`), merged to `main` via pull request after at least one peer review.
- **Reproducibility First:** Every experiment commits its exact config file (`configs/`), random seed, and command-line script (`scripts/`); large weights and datasets stay excluded via `.gitignore`.

### Individual Contribution Log (Updated per Milestone)

| Milestone | Hoang Minh Tuoi (`21026023`) | Hoang Nguyen An Binh (`21026035`) | Nguyen Van Dung (`21026009`) | Trinh Minh Khoi (`21026039`) |
|---|---|---|---|---|
| **G1** | Repo/MkDocs CI setup, Results v1.0 & Proposal integration | Baseline & GraphBEV scoping, G3 plan draft | Misalignment/corruption benchmark scoping | 8-paper survey portfolio & G2 taxonomy prep |
| **G2–G5** | *To be recorded upon completion of each milestone* | *To be recorded* | *To be recorded* | *To be recorded* |
