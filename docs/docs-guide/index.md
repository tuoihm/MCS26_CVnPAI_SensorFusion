# Documentation Authoring Guide

Inspired by **Project Mu**, this repository keeps documentation **100% Markdown-first** inside `docs/` — with zero HTML, CSS, or JavaScript files to maintain. Any team member can add or update pages simply by writing standard `.md` files.

---

## 1. How to Add or Edit a Page (3 Steps)

1. **Choose the right folder under `docs/`:**
   - `docs/overview/` — Proposal, team roster, plan tracking
   - `docs/results/` — Canonical 10-section Results Report (`index.md`)
   - `docs/literature/` — G2 paper surveys & close readings
   - `docs/experiments/` — G3–G5 experimental design, datasets, run logs & failure cases
   - `docs/docs-guide/` — Team authoring docs & syntax examples
2. **Create or edit a `.md` file:**
   - Thanks to **`mkdocs-awesome-nav`** (`append_unmatched: true` set in `docs/.nav.yml`), **any new `.md` file automatically appears in the sidebar** — no edits to `mkdocs.yml` required.
   - Start every page with a single `# Page Title` H1 heading (used as the sidebar label).
   - Store any figures in `docs/assets/figures/` and reference them with relative paths (e.g., `![BEV Failure Case](../assets/figures/bev-case-01.png)`).
3. **Preview locally & push to `main`:**
   - Pushing to `main` triggers `.github/workflows/pages.yml`, which runs `mkdocs build --strict` and deploys automatically to GitHub Pages.

---

## 2. Local Live Preview

Preview your Markdown edits with instant reload before opening a pull request:

```bash
python3 -m venv .venv-docs
source .venv-docs/bin/activate
pip install -r requirements-docs.txt
mkdocs serve
```

Open `http://127.0.0.1:8000` in your browser. To run the same strict link and syntax check used by CI:

```bash
mkdocs build --strict
```

---

## 3. Navigation Control (`.nav.yml`)

`docs/.nav.yml` sets `append_unmatched: true` once for the entire tree. Each section folder uses a tiny `.nav.yml` file to set its section display title and pin key pages at the top while automatically including any newly added `.md` files:

```yaml
title: Literature (G2)
nav:
  - index.md
  - close-reading-mambafusion.md
  - close-reading-graphbev.md
  - close-reading-isfusion.md
```

---

## 4. Reference Pages

- **[Sample Syntax Showcase](sample-syntax.md)** — Live examples of Admonitions, Content Tabs, Grid Cards, Mermaid diagrams, MathJax equations, and task lists.
- **[Starter Templates](templates.md)** — Copy-paste Markdown templates for Paper Close Readings (G2) and Experiment Logs (G4).
