# Contributors & Roles

This page lists the project contributors, primary engineering and research tracks, and collaboration conventions for `MCS26_CVnPAI_SensorFusion`.

---

## 1. Contributors

| Contributor | GitHub | Primary Research & Engineering Track |
|---|---|---|
| **Hoang Minh Tuoi** | [@tuoihm](https://github.com/tuoihm) | Project Lead, Repository/Docs Infrastructure & **MambaFusion** Track |
| **Hoang Nguyen An Binh** | *TBD* | **GraphBEV / BEVFusion** Track & Experimental Protocol Lead |
| **Nguyen Van Dung** | *TBD* | **Robustness, Misalignment & Corruption Harness** Track |
| **Trinh Minh Khoi** | *TBD* | **Literature Synthesis**, Qualitative Visualization & Final Publication Track |

---

## 2. Research Tracks

=== "MambaFusion & Profiling Track"

    **Lead:** Hoang Minh Tuoi

    - Repository architecture, Material for MkDocs CI/CD (`pages.yml`), and [Technical Report](../results/index.md) integration.
    - Deep paper analysis of **MambaFusion** (Height-Fidelity LiDAR Encoding & Hybrid Mamba Block SSM formulation).
    - `OpenPCDet` + Mamba/SSM environment setup, clean baseline reproduction on `nuScenes`, and unified latency/memory profiling (`FPS`, peak `VRAM`, `Params`).

=== "GraphBEV & Experimental Design Track"

    **Lead:** Hoang Nguyen An Binh

    - Formalizing research questions, testable hypotheses, and fair evaluation controls (shared splits, TTA disabled, fixed perturbation seeds).
    - Deep paper analysis of **GraphBEV** (`LocalAlign` KD-Tree $k$-NN depth graph & `GlobalAlign` learnable BEV offset) vs. **BEVFusion**.
    - Isolated `BEVFusion`/`GraphBEV` environment setup, baseline reproduction, and localization/orientation error analysis (`mATE`, `mAOE`).

=== "Robustness & Probing Harness Track"

    **Lead:** Nguyen Van Dung

    - Deep paper analysis of **IS-Fusion**, **MultiCorrupt**, and **Robo3D / nuScenes-C**.
    - Building the unified, model-agnostic **extrinsic misalignment injector** (rotation $0.5^\circ\text{–}3.0^\circ$, translation $0.1\text{–}0.5\,\text{m}$) and **camera corruption / blackout suite** in `src/`.
    - Computing standardized resilience metrics (`mRR`, $\Delta\text{mAP}$, $\Delta\text{NDS}$, per-class & distance-stratified breakdown).

=== "Literature Synthesis & Visualization Track"

    **Lead:** Trinh Minh Khoi

    - Comparative multi-modal 3D fusion literature synthesis across `FastBEVFusion`, `CoreNet`, `CCF`, `L4DR`, and `RCBEVDet`.
    - BEV and multi-view camera 3D bounding-box visualization scripts and failure-case curation.
    - Compiling the summary PDF report, presentation slides, and overview video.

---

## 3. Collaboration Workflow

- **Markdown-First Documentation:** Add or edit `.md` files directly under `docs/` — see the [Docs Authoring Guide](../docs-guide/index.md) for local preview and formatting guidelines.
- **Branching & Pull Requests:** Use focused feature branches (e.g., `docs/lit-mambafusion`, `feat/misalignment-harness`) merged to `main` after peer review.
- **Reproducible Experiments:** Commit exact configuration files (`configs/`), random seeds, and evaluation scripts (`scripts/`); keep large datasets and model weights out of Git via `.gitignore`.

---

## 4. Contributions Summary *(Template)*

*To be updated as each research stage completes:*

| Contributor | Key Completed Contributions |
|---|---|
| **Hoang Minh Tuoi** | Repository & MkDocs CI/CD setup, Research Proposal framing, Technical Report structure |
| **Hoang Nguyen An Binh** | Baseline selection, GraphBEV/BEVFusion scoping, experimental protocol draft |
| **Nguyen Van Dung** | Extrinsic misalignment & sensor corruption benchmark scoping |
| **Trinh Minh Khoi** | Multi-modal 3D sensor fusion literature portfolio & taxonomy setup |
