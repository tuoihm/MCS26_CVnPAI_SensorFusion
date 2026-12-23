# Copy-Paste Markdown Templates

Use these starter templates whenever adding a new `.md` file in `docs/literature/` or `docs/experiments/`.

---

## Template 1 — Paper Close Reading (G2)

Save as `docs/literature/close-reading-<paper-slug>.md`:

```markdown
# Close Reading — <Paper Short Name> (<Venue Year>)

!!! info "Paper Metadata & Ownership"
    - **Title:** *<Full Paper Title>*
    - **Authors:** <Author List>
    - **Venue & Year:** <Venue Year> · [arXiv:<id>](https://arxiv.org/abs/<id>) · [Code](<repo-url>)
    - **Owner:** <Full Name> (`<Student ID>`) · **Status:** 🟡 In Progress

---

## 1. Problem Definition
...

## 2. Motivation and Research Gap
...

## 3. Main Idea and Scientific Contribution
...

## 4. Model Architecture and Mathematical Formulation
...

## 5. Training Strategy and Loss Functions
...

## 6. Datasets and Evaluation Protocol
...

## 7. Experimental Results and Ablations
...

## 8. Strengths, Limitations, and Open Questions
...
```

---

## Template 2 — Experiment Run Log (G4–G5)

Save as `docs/experiments/run-<experiment-slug>.md`:

````markdown
# Experiment Log — <Experiment Name>

!!! info "Run Metadata"
    - **Date:** <YYYY-MM-DD> · **Owner:** <Name>
    - **Hardware:** <GPU Model, VRAM, CPU> · **Environment:** `<conda-env>`
    - **Config:** `configs/<path>.yaml` · **Seed:** `<seed>` · **TTA:** Disabled

## Command

```bash
python scripts/<run_script>.py --config configs/<path>.yaml
```

## Quantitative Results

| Setting | mAP | NDS | mATE | mAOE | mRR (%) | FPS (B=1) | Peak VRAM (GB) |
|---|---|---|---|---|---|---|---|
| Clean | | | | | 100.0 | | |
| Perturbed | | | | | | | |

## Qualitative Notes & Failure Cases

- Scene token `<token>`: ...
````
