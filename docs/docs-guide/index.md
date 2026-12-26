# Documentation Authoring Guide

This repository maintains its documentation in pure Markdown under `docs/`. Any contributor can add or update pages simply by writing standard `.md` files.

---

## 1. How to Add or Edit a Page (3 Steps)

1. **Choose the right folder under `docs/`:**
    - `docs/overview/` — Research proposal, contributors, roadmap
    - `docs/results/` — Technical Report (`index.md`)
    - `docs/literature/` — Literature review & paper analyses
    - `docs/experiments/` — Experimental design, datasets, run logs & results
    - `docs/docs-guide/` — Authoring guide, Git & review workflow, syntax examples & templates
2. **Create or edit a `.md` file:**
    - Thanks to **`mkdocs-awesome-nav`** (`append_unmatched: true` set in `docs/.nav.yml`), **any new `.md` file automatically appears in the sidebar** — no edits to `mkdocs.yml` required.
    - Start every page with a single `# Page Title` H1 heading (used as the sidebar label).
    - Store any figures in `docs/assets/figures/` and reference them with relative paths (e.g., `![Diagram](../assets/figures/example.png)`).
3. **Preview locally & open a Pull Request:**
    - Work on a dedicated branch (e.g., `docs/<topic>`), validate locally with `mkdocs build --strict`, and open a Pull Request into `main` for peer review (see [Git, Branching & Review Workflow](git-workflow.md)).
    - Once approved and merged into `main`, `.github/workflows/pages.yml` automatically builds and deploys the updated site to GitHub Pages.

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
title: Overview
nav:
  - index.md
  - proposal.md
  - team.md
  - plan.md
```

---

## 4. Reference Pages

- **[Git, Branching & Review Workflow](git-workflow.md)** — Branching model (GitHub Flow), Conventional Commits, PR review rules, and team coordination guide.
- **[Sample Syntax Showcase](sample-syntax.md)** — Live examples of Admonitions, Content Tabs, Grid Cards, Mermaid diagrams, MathJax equations, and task lists.
- **[Starter Templates](templates.md)** — Copy-paste Markdown templates for Paper Analyses and Experiment Logs.
