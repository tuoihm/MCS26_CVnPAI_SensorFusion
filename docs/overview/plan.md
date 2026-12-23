# Proposal Plan & Tracking (G1–G6)

!!! info "Master Progress Tracker"
    **Progress:** 🟨⬜⬜⬜⬜⬜ *(G1 In Progress · 0 / 6 Completed)* · **Timeline:** December 2026 – March 2027 · All deadlines at **23:59 Vietnam time (UTC+7)**  
    *Status Legend: 🟢 Done · 🟡 In Progress · ⚪ Planned · 🔴 Blocked*

```mermaid
flowchart LR
    G1["G1 Proposal (24 Dec)"] --> G2["G2 Lit Review (14 Jan)"]
    G2 --> G3["G3 Exp Design (21 Jan)"]
    G3 --> G4["G4 Prelim Results (17 Feb)"]
    G4 --> G5["G5 Final Submit (02 Mar)"]
    G5 --> G6["G6 Defence (03–04 Mar)"]
```

---

## 1. Six-Milestone Master Schedule & Progress Tracking

| Code | Deadline (23:59 VN) | Milestone | Status | Required Deliverables (per `group.pdf` Sec. 11) | Key Quality Checkpoints |
|---|---|---|---|---|---|
| **G1** | **24 Dec 2026** | Group & Research Proposal | 🟡 In Progress | Team roster, proposed topic, problem & significance, 3–5 relevant papers, expected datasets/benchmarks, first task division, AI Disclosure. | Obtain lecturer topic approval; verify live links from personal sites to project repo & Results Page v1.0. |
| **G2** | **14 Jan 2027** | Literature Review & SOTA Analysis | ⚪ Planned | Survey of 8–12 papers; deep 8-point close reading of ≥3 papers (≥2 published in 2024–2026); comparative method analysis, strengths/limitations & open gaps. | Include explicit mathematical formulations, loss functions, ablations, and comparative tables; answer G1 comments. |
| **G3** | **21 Jan 2027** | Research Questions & Experimental Design | ⚪ Planned | Finalized RQ(s) & testable hypotheses, experimental protocol, datasets & metrics, baselines, reproduction & probing run plan. | Lock fair evaluation protocol (same split, same GPU, TTA off, fixed perturbation seeds); verify dataset access. |
| **G4** | **17 Feb 2027** | Implementation & Preliminary Results | ⚪ Planned | Shared repository in a runnable state, reproduction of ≥1 published result, initial quant/qual comparisons of ≥2 methods, first discussion & open-issues plan. | Log `mAP`, `NDS`, `mRR`, `FPS`, peak `VRAM`, `Params`, and early failure cases; publish update on canonical Results Page. |
| **G5** | **02 Mar 2027** | Final Submission *(no-class day)* | ⚪ Planned | Finished 10–15p Results Page (10 sections), Short VGU PDF (clickable links), final Code Repo, ~10-min YouTube Video, Presentation Slides. | Verify all 4 links live on **every** member's landing page + Individual Contribution Statement + AI Disclosure Statement. |
| **G6** | **03–04 Mar 2027** | Presentation & Individual Defence | ⚪ Planned | 15-minute team presentation + individual Q&A defence across 3–4 March 2027 class meetings. | Conduct full team mock defence covering paper math, code internals, ablation insights, and failure cases. |

---

## 2. Deliverable, Repository & Reproducibility Tracking

### 2.1 Official Submission Artefacts (per `group.pdf` Sec. 8)

| # | Deliverable | Target Milestone | Status | Location / URL |
|---|---|---|---|---|
| 1 | **Results Page** (Full 10-section report, updated G1–G5) | G1 → G5 | 🟡 Active (v1.0 — G1) | [Canonical Results Report](../results/index.md) |
| 2 | **Short PDF Report** (VGU record with clickable links) | G5 (02 Mar 2027) | ⚪ Planned | `report/` *(to be added at G5)* |
| 3 | **Shared Team Code Repository** (Source, configs, scripts) | G1 → G5 | 🟡 Initialized (G1) | [github.com/tuoihm/MCS26_CVnPAI_SensorFusion](https://github.com/tuoihm/MCS26_CVnPAI_SensorFusion) |
| 4 | **YouTube Presentation Video** (~10 minutes) | G5 (02 Mar 2027) | ⚪ Planned | *(to be published at G5)* |

### 2.2 Clean Repository Structure & Rollout Status

The repository contains strictly **project code** and **pure Markdown documentation** (0 HTML/CSS/JS files), built and deployed automatically via `.github/workflows/pages.yml`:

```text
MCS26_CVnPAI_SensorFusion/
├── .github/workflows/pages.yml  # GitHub Pages CI/CD (mkdocs build --strict -> site/) — 🟢 Ready
├── mkdocs.yml                   # Material for MkDocs + awesome-nav + MathJax CDN — 🟢 Ready
├── requirements-docs.txt        # Docs build dependencies (2 lines) — 🟢 Ready
├── README.md                    # Minimal entry point (Introduction, Status, Navigation) — 🟢 Ready
├── docs/                        # 100% pure Markdown (+ .nav.yml ordering) — 🟡 Active (G1)
│   ├── index.md                 # Project Home
│   ├── overview/                # Proposal, Team, Plan Tracking (this page)
│   ├── results/                 # Canonical 10-section Results Report (/results/)
│   ├── literature/              # G2 8–12 paper survey & close-reading templates
│   ├── experiments/             # G3–G5 experimental design, datasets & results
│   └── docs-guide/              # Markdown authoring guide, syntax showcase & templates
├── configs/                     # Model, dataset & perturbation configs — ⚪ Planned (G3–G4)
├── src/                         # Misalignment, corruption & profiling code — ⚪ Planned (G3–G4)
├── scripts/                     # Setup, data prep & evaluation scripts — ⚪ Planned (G3–G4)
└── report/                      # Short VGU PDF & G6 defence slides — ⚪ Planned (G5–G6)
```

### 2.3 Reproducibility Checklist *(Target: G3–G4)*

- [ ] Pin isolated Conda/Docker specs (`scripts/env_mambafusion.yml`, `scripts/env_graphbev.yml`)
- [ ] Document `nuScenes` data preparation commands (`v1.0-mini` and `v1.0-val`)
- [ ] Record exact official pretrained checkpoint hashes & download links
- [ ] Publish one-command clean reproduction & misalignment/corruption evaluation scripts (`configs/`, `src/`, `scripts/`)
- [ ] Verify end-to-end reproduction on a clean environment before G4 submission

---

## 3. Phase-by-Phase Execution Plan

???+ note "Phase 1 — G1 Foundation (22 Dec – 24 Dec 2026) · 🟡 In Progress"
    - Initialize `MCS26_CVnPAI_SensorFusion` with Material for MkDocs (`docs/`), clean ML code folders (`configs/`, `src/`, `scripts/`, `report/`), and verified citations.
    - Link every member's personal GitHub Pages site (`tuoihm.github.io` and teammates' sites) to the canonical project pages.
    - Submit G1 for lecturer approval and record any topic/scope feedback in the Feedback Log below.

??? note "Phase 2 — G2 Deep Literature Survey (25 Dec 2026 – 14 Jan 2027) · ⚪ Planned"
    - **Week 1 (25 Dec – 03 Jan):** Complete full reading of the 3 close-reading papers (`MambaFusion`, `GraphBEV`, `IS-Fusion`) using the mandatory 8-point rubric in [Literature (G2)](../literature/index.md).
    - **Week 2 (04 Jan – 14 Jan):** Synthesize the broader 8–12 paper comparative matrix (adding `BEVFusion`, `FastBEVFusion`, `CoreNet`, `CCF`, `L4DR`, `RCBEVDet`, `Robo3D`, `MultiCorrupt`), articulate which architectural differences matter under calibration drift, and update Section 3 of the Results Report.

??? note "Phase 3 — G3 Experimental Design & Environment Bring-Up (15 Jan – 21 Jan 2027) · ⚪ Planned"
    - Finalize RQ1/RQ2 and quantitative pass/fail criteria for H1/H2.
    - Prepare `nuScenes v1.0-mini` and verify download/storage strategy for `nuScenes v1.0-val`.
    - Lock the deterministic extrinsic perturbation matrix:
      - Rotation perturbation: $\Delta\theta \in \{0.5^\circ, 1.0^\circ, 2.0^\circ, 3.0^\circ\}$
      - Translation perturbation: $\Delta t \in \{0.1\,\text{m}, 0.25\,\text{m}, 0.5\,\text{m}\}$
      - Camera corruptions: single/multi-camera blackout and synthetic fog/blur
    - Update Sections 4 and 5 of the Results Report.

??? note "Phase 4 — G4 Implementation, Reproduction & Probing (22 Jan – 17 Feb 2027) · ⚪ Planned"
    - **Sprint 1 (22 Jan – 02 Feb):** Smoke-test official pretrained checkpoints of `MambaFusion` (`OpenPCDet`) and `GraphBEV` (`BEVFusion`) on `nuScenes v1.0-mini`; verify reproducible inference scripts in `scripts/`.
    - **Sprint 2 (03 Feb – 10 Feb):** Run clean reproduction on `nuScenes v1.0-val` and measure batch-1 `FPS`, latency, peak `VRAM`, and parameter counts on identical GPU hardware.
    - **Sprint 3 (11 Feb – 17 Feb):** Execute unified extrinsic misalignment & camera corruption sweeps, collect first qualitative BEV/camera visualizations, and publish G4 preliminary results + open-issues plan on the Results Report.

??? note "Phase 5 — G5 Finalization & G6 Defence Prep (18 Feb – 04 Mar 2027) · ⚪ Planned"
    - **18 Feb – 25 Feb:** Complete remaining probing runs (`IS-Fusion` / `BEVFusion` reference curves, per-class & distance-stratified analysis, failure-case gallery), finalize Sections 6–9 and polish the full 10–15 page equivalent Results Report.
    - **26 Feb – 02 Mar:** Compile Short VGU PDF report (with clickable links to Results, Code, Video), record and upload the ~10-minute YouTube presentation video, finalize defence slides, and verify all 4 live links on every member's site.
    - **02 Mar – 03 Mar:** Run full team mock Q&A defence so every member can independently explain all papers, equations, code modules, and results.

---

## 4. Technical Stack & Compute Strategy

To avoid dependency conflicts between `OpenPCDet` (Mamba/SSM CUDA kernels) and `BEVFusion`/`MMDet3D`, the repository maintains **two isolated, pinned environments** sharing one unified evaluation & perturbation interface:

| Track | Upstream Codebase | Expected Runtime Stack | Dataset Split | Compute Strategy |
|---|---|---|---|---|
| **MambaFusion** | `AutoLab-SAI-SJTU/MambaFusion` (`OpenPCDet`) | PyTorch 2.1 + CUDA 11.8/12.x + `mamba_ssm` | `nuScenes v1.0-mini` → `v1.0-val` | Official pretrained checkpoints + inference/probing on A100/L4/RTX GPU |
| **GraphBEV / BEVFusion** | `adept-thu/GraphBEV` (`BEVFusion`-MIT) | Isolated Conda env (PyTorch / MMCV / spconv) | `nuScenes v1.0-mini` → `v1.0-val` | Official pretrained checkpoints + built-in & custom misalignment hooks |
| **Reference Baseline (`IS-Fusion`)** | `yinjunbo/IS-Fusion` (`MMDet3D`) | Shared or isolated MMDet3D Conda env | `nuScenes v1.0-val` | Official pretrained checkpoint evaluation for clean & perturbed reference |

---

## 5. Risk Management Matrix

| Risk | Likelihood | Impact | Mitigation Plan |
|---|---|---|---|
| **CUDA / `mamba_ssm` compilation errors** on available GPUs | Medium | High | Validate build early in G3 on `v1.0-mini`; pin wheel versions / Docker image; keep `IS-Fusion` + `BEVFusion` ready as verified fallback baseline pair if a specific GPU architecture blocks custom SSM kernels. |
| **Older PyTorch/MMCV dependencies in `GraphBEV`** | Medium | Medium | Isolate `GraphBEV` in a dedicated Conda/Docker container separate from `MambaFusion`; test compilation on target GPU before G4 sprint starts. |
| **Large `nuScenes` disk footprint (~300+ GB full)** | High | Medium | Prototype all perturbation and visualization code on `v1.0-mini` (~4 GB); download only required `v1.0-val` keyframes/sweeps (skip unused train blobs when using official pretrained checkpoints). |
| **Unfair latency/accuracy comparisons across repos** | Low | High | Enforce shared `v1.0-val` sample ordering, disable TTA/ensembling across all models, warm up GPU identically before timing batch-1 inference, and log hardware specs verbatim. |

---

## 6. Lecturer Feedback & Response Log

Per Section 12 (*"Use the comments on an earlier milestone in the next submission"*), every lecturer comment and our corresponding resolution is tracked here and mirrored on the [Results Report](../results/index.md):

| Milestone | Feedback Date | Lecturer Comment | Planned / Completed Action | Status |
|---|---|---|---|---|
| **G1** | *Pending* | *Awaiting G1 review (due 24 Dec 2026)* | *Incorporate feedback into G2 (14 Jan 2027)* | 🟡 Open |
