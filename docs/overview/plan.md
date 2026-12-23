# Project Roadmap

!!! info "High-Level Status"
    **Progress:** 🟨⬜⬜⬜⬜ *(Proposal Stage)* · *Legend: 🟢 Done · 🟡 In Progress · ⚪ Planned · 🔴 Blocked*

```mermaid
flowchart LR
    P1["1. Proposal & Scope"] --> P2["2. Literature Survey"]
    P2 --> P3["3. Experimental Protocol"]
    P3 --> P4["4. Benchmarking & Probing"]
    P4 --> P5["5. Final Report & Release"]
```

---

## 1. Research Phases

| Phase | Scope & Key Outputs | Status |
|---|---|---|
| **1. Proposal & Scope** | Problem definition, candidate topic comparison, core references, dataset & metric selection, contributor roles. | 🟡 In Progress |
| **2. Literature Survey** | Comparative survey of recent multi-modal 3D fusion methods (2023–2026), deep analyses of `MambaFusion`, `GraphBEV`, and `IS-Fusion`, and open research gaps. | ⚪ Planned |
| **3. Experimental Protocol** | Finalized research questions & hypotheses, fair evaluation controls (no TTA, identical splits & seeds), deterministic extrinsic perturbation & corruption specs. | ⚪ Planned |
| **4. Benchmarking & Probing** | Runnable isolated environments, clean baseline reproduction on `nuScenes`, extrinsic misalignment & camera corruption sweeps, `FPS`/`VRAM`/`Params` profiling, and qualitative failure cases. | ⚪ Planned |
| **5. Final Report & Release** | Completed [Technical Report](../results/index.md), reproducible scripts & configs, summary PDF, slides, and presentation video. | ⚪ Planned |

---

## 2. Repository Structure & Rollout

The repository contains strictly **project code** and **pure Markdown documentation** (zero HTML, CSS, or JavaScript files), built and published automatically via `.github/workflows/pages.yml`:

```text
MCS26_CVnPAI_SensorFusion/
├── .github/workflows/pages.yml  # Automated MkDocs build & GitHub Pages deploy — 🟢 Ready
├── mkdocs.yml                   # Material for MkDocs + awesome-nav + MathJax CDN — 🟢 Ready
├── requirements-docs.txt        # Documentation build dependencies — 🟢 Ready
├── README.md                    # Minimal entry point (Introduction, Status, Navigation) — 🟢 Ready
├── docs/                        # Pure Markdown documentation (+ .nav.yml ordering) — 🟡 Active
│   ├── index.md                 # Project Home
│   ├── overview/                # Research Proposal, Contributors, Roadmap (this page)
│   ├── results/                 # Canonical Technical Report (/results/)
│   ├── literature/              # Literature survey matrix & paper analyses
│   ├── experiments/             # Experimental protocol, datasets & benchmark results
│   └── docs-guide/              # Markdown authoring guide, syntax showcase & templates
├── configs/                     # Model, dataset & perturbation configs — ⚪ Planned
├── src/                         # Misalignment, corruption & profiling code — ⚪ Planned
├── scripts/                     # Setup, data prep & evaluation scripts — ⚪ Planned
└── report/                      # Summary PDF & presentation slides — ⚪ Planned
```

---

## 3. Reproducibility Checklist

- [ ] Pin isolated Conda/Docker specs (`scripts/env_mambafusion.yml`, `scripts/env_graphbev.yml`)
- [ ] Document `nuScenes` data preparation commands (`v1.0-mini` and `v1.0-val`)
- [ ] Record exact official pretrained checkpoint hashes & download links
- [ ] Publish one-command clean reproduction & misalignment/corruption evaluation scripts (`configs/`, `src/`, `scripts/`)
- [ ] Verify end-to-end reproduction on a clean environment

---

## 4. Technical Stack & Compute Strategy

To avoid dependency conflicts between `OpenPCDet` (Mamba/SSM CUDA kernels) and `BEVFusion`/`MMDet3D`, the repository uses **two isolated, pinned environments** sharing one unified evaluation and perturbation interface:

| Track | Upstream Codebase | Expected Runtime Stack | Dataset Split | Compute Strategy |
|---|---|---|---|---|
| **MambaFusion** | `AutoLab-SAI-SJTU/MambaFusion` (`OpenPCDet`) | PyTorch 2.1 + CUDA 11.8/12.x + `mamba_ssm` | `nuScenes v1.0-mini` → `v1.0-val` | Official pretrained checkpoints + inference/probing on A100/L4/RTX GPU |
| **GraphBEV / BEVFusion** | `adept-thu/GraphBEV` (`BEVFusion`-MIT) | Isolated Conda env (PyTorch / MMCV / spconv) | `nuScenes v1.0-mini` → `v1.0-val` | Official pretrained checkpoints + built-in & custom misalignment hooks |
| **Reference Baseline (`IS-Fusion`)** | `yinjunbo/IS-Fusion` (`MMDet3D`) | Shared or isolated MMDet3D Conda env | `nuScenes v1.0-val` | Official pretrained checkpoint evaluation for clean & perturbed reference |

---

## 5. Engineering Risk Mitigation

| Risk | Likelihood | Impact | Mitigation Plan |
|---|---|---|---|
| **CUDA / `mamba_ssm` compilation errors** on target GPUs | Medium | High | Validate builds early on `v1.0-mini`; pin wheel versions or Docker images; keep `IS-Fusion` + `BEVFusion` ready as a fallback baseline pair if custom SSM kernels fail on available hardware. |
| **Older PyTorch/MMCV dependencies in `GraphBEV`** | Medium | Medium | Isolate `GraphBEV` in a dedicated Conda/Docker container separate from `MambaFusion`. |
| **Large `nuScenes` storage footprint (~300+ GB full)** | High | Medium | Prototype perturbation and visualization code on `v1.0-mini` (~4 GB); download only required `v1.0-val` keyframes/sweeps when evaluating official pretrained checkpoints. |
| **Unfair latency/accuracy comparisons across repos** | Low | High | Enforce shared `v1.0-val` sample ordering, disable TTA/ensembling across all models, warm up GPUs identically before timing batch-1 inference, and log hardware specs verbatim. |
