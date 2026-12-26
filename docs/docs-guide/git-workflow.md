# Git, Branching & Review Workflow

This page defines the collaboration rules for all 4 contributors working in `MCS26_CVnPAI_SensorFusion` across documentation (`docs/`), model code (`src/`), experiment configurations (`configs/`, `scripts/`), and final deliverables (`report/`).

!!! info "Golden Rules"
    - **`main` is always clean and deployable.** Every merge into `main` triggers `.github/workflows/pages.yml` and publishes directly to GitHub Pages.
    - **Never commit or push directly to `main`.** All changes enter through a short-lived branch and a peer-reviewed Pull Request.
    - **Keep Pull Requests small and focused.** Aim for one clear unit of work per PR (e.g., one paper close reading, one evaluation script, or one targeted fix).
    - **Never commit large artifacts or local environments.** Datasets, model weights/checkpoints (`*.pth`, `*.pt`, `*.ckpt`), build outputs (`site/`), and virtual environments (`.venv-docs/`) must remain out of Git (see `.gitignore`).

---

## 1. Branching Strategy (GitHub Flow)

We follow **GitHub Flow**: a single protected `main` branch paired with short-lived topic branches merged via Pull Request.

```mermaid
flowchart LR
    M1["main (protected)"] --> B["Branch: type/topic"]
    B --> C["Commits + mkdocs build --strict"]
    C --> PR["Open Pull Request"]
    PR --> R["Peer Review (>= 1 approval)"]
    R --> SM["Squash & Merge to main"]
    SM --> D["Delete Branch + Auto-Deploy Pages"]
```

### Branch Naming Convention

Use lowercase kebab-case with a semantic prefix:

```text
<type>/<short-topic>
```

*(Optional: include a short PIC identifier such as `<type>/<pic>-<topic>` when multiple members work on parallel variants.)*

| Prefix | Purpose | Project Examples |
|---|---|---|
| `docs/` | Literature reviews, paper close readings, proposal/report sections, roadmap & docs updates | `docs/close-reading-mambafusion`, `docs/lit-review-l4dr` |
| `feat/` | New source code, model wrappers, misalignment injectors, evaluation & visualization pipelines | `feat/extrinsic-noise-injector`, `feat/graphbev-eval` |
| `exp/` | Experiment configs, benchmark run logs, ablation tables, and quantitative/qualitative figures | `exp/nuscenes-val-bevfusion`, `exp/misalignment-sweep` |
| `fix/` | Bug fixes, broken links, citation or equation typos, config corrections | `fix/literature-arxiv-links`, `fix/dataloader-seed` |
| `chore/` | Tooling, CI/CD workflows, dependencies, templates, repository hygiene | `chore/pr-template`, `chore/update-mkdocs-deps` |

### Branch Hygiene

- Always create new branches from an up-to-date `main` (`git checkout main && git pull origin main`).
- Keep branches short-lived (ideally **1–5 days**) to minimize merge conflicts in shared files like `docs/results/index.md` or `docs/overview/plan.md`.
- Sync your branch with `origin/main` before requesting review (`git fetch origin && git rebase origin/main` or `git merge origin/main`).
- Delete branches immediately after merging (both on GitHub and locally).

---

## 2. Commit Message Rules (Conventional Commits)

All commit messages — and **every Pull Request title** — follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

```text
<type>(<scope>): <imperative lowercase summary>

[optional concise body explaining WHY the change is needed]
```

### Allowed Types & Common Scopes

| Type | When to Use |
|---|---|
| `docs` | Markdown documentation, paper close readings, literature synthesis, report sections |
| `feat` | New model code, evaluation modules, perturbation/corruption scripts, utilities |
| `exp` | Experiment configurations, reproduction logs, evaluation metrics, figures |
| `fix` | Bug fixes, broken Markdown/citation links, math/formatting corrections |
| `refactor` | Code or documentation restructuring with no behavior or content-meaning change |
| `chore` | CI workflows, dependencies, templates, `.gitignore`, repo maintenance |

**Recommended scopes:** `literature`, `proposal`, `plan`, `report`, `docs-guide`, `mambafusion`, `graphbev`, `is-fusion`, `corenet`, `eval`, `configs`, `ci`.

### Examples

| Quality | Example | Why |
|---|---|---|
| :material-check-circle:{ .middle } **Good** | `docs(literature): add MambaFusion close reading` | Clear type, scope, imperative verb, concise |
| :material-check-circle:{ .middle } **Good** | `feat(eval): add extrinsic calibration noise injector` | Actionable and scoped to evaluation module |
| :material-check-circle:{ .middle } **Good** | `exp(graphbev): log nuScenes val baseline results` | Clearly identifies model and experiment milestone |
| :material-check-circle:{ .middle } **Good** | `fix(docs): resolve broken figure link in report` | Specific fix and target area |
| :material-close-circle:{ .middle } **Avoid** | `update files` / `wip` / `final v2` | Missing type/scope and provides no context in history |

### Commit Writing Tips

- Use imperative present tense (`add`, `fix`, `update` — not `added`, `fixed`, or `updates`).
- Keep the subject line **≤ 72 characters** with **no trailing period**.
- Because we use **Squash and merge**, the **PR title becomes the final commit message on `main`** — always verify the PR title follows Conventional Commits before merging.

---

## 3. Pull Request & Peer Review Policy

### Merge Gates

A Pull Request may be merged into `main` only when all of the following conditions are met:

1. **Branch source:** Opened from a dedicated `<type>/<topic>` branch targeting `main`.
2. **PR formatting:** Title follows Conventional Commits and the `.github/pull_request_template.md` checklist is completed.
3. **Peer approval:** At least **1 approving review** from another team member (self-approval is not allowed).
4. **Validation passing:** `mkdocs build --strict` succeeds locally with zero warnings/errors (plus relevant script/config checks for code PRs).
5. **Clean resolution:** All review threads are resolved and no merge conflicts remain.
6. **Merge method:** Use **Squash and merge** to keep `main` history linear and readable, then delete the merged branch.

### Reviewer Assignment & Team Coordination

Use the ownership matrix below (aligned with [Contributors & Roles](../overview/team.md) and the [Project Roadmap](../overview/plan.md)) when requesting reviewers:

| Area / Folder | Primary Author / Owner | Suggested Reviewer(s) |
|---|---|---|
| **Paper Close Readings & Literature Reviews** (`docs/literature/`) | Assigned PIC for that paper | Any teammate (prefer another LiDAR–Camera close-reading PIC for technical cross-check) |
| **Roadmap, Proposal & Technical Report** (`docs/overview/`, `docs/results/`, `README.md`) | Any contributor | Project Lead (**Hoang Minh Tuoi**), or ≥ 1 teammate when authored by the Project Lead |
| **Model Code, Configs & Eval Scripts** (`src/`, `configs/`, `scripts/`) | Implementing PIC | Domain/model peer (**Hoang Minh Tuoi** for `MambaFusion`/efficiency; **Hoang Nguyen An Binh** for `GraphBEV`/exp. design; **Nguyen Van Dung** for `IS-Fusion`/misalignment eval; **Trinh Minh Khoi** for `CoreNet`/visualizations) |
| **Figures & Report Artifacts** (`docs/assets/figures/`, `report/`) | Authoring PIC | ≥ 1 teammate verifying visual clarity (light & dark themes), file size, and relative links |

### Pre-PR & Review Checklists

=== "Author Pre-PR Checklist"

    - [ ] Branch created from up-to-date `main` and named `<type>/<short-topic>`.
    - [ ] PR title follows Conventional Commits (`<type>(<scope>): <summary>`).
    - [ ] Documentation validated locally with `NO_MKDOCS_2_WARNING=1 mkdocs build --strict`.
    - [ ] All relative links, citations, equations, and figures render cleanly in `mkdocs serve`.
    - [ ] Paper analyses or experiment logs follow [Starter Templates](templates.md) where applicable.
    - [ ] No datasets, checkpoints, logs, or temporary files are staged (`git status` verified).

=== "Reviewer Checklist"

    - [ ] Technical accuracy: claims, paper citations, equations, and metric definitions match primary sources.
    - [ ] Consistency: status tables, PIC assignments, and cross-links align with existing docs.
    - [ ] Reproducibility (for code/exp PRs): commands, configs, seeds, and hardware specs are clearly documented.
    - [ ] Hygiene: PR scope is focused, no large binaries or accidental edits to unrelated files, PR title matches Conventional Commits.

### Review Etiquette & Turnaround

- **Response window:** Aim to review teammate PRs within **24–48 hours**; share the PR link in the team chat when ready for review.
- **Clear comment severity:** Prefix review feedback when helpful:
    - `[blocker]` — Must be resolved before merging (broken build/link, factual/citation error, bug, reproducibility gap).
    - `[question]` — Clarification requested before approval.
    - `[nit]` — Optional wording or formatting polish that does not block approval.
- **Constructive focus:** Critique the artifact (writing, equations, code, experiment design), not the author.

---

## 4. Daily Workflow Cheat Sheet

=== "1. Start Branch"

    ```bash
    git checkout main
    git pull origin main
    git checkout -b docs/close-reading-mambafusion
    ```

=== "2. Preview & Validate"

    ```bash
    source .venv-docs/bin/activate   # Windows: .venv-docs\Scripts\activate
    mkdocs serve                     # Preview at http://127.0.0.1:8000
    NO_MKDOCS_2_WARNING=1 mkdocs build --strict
    ```

=== "3. Commit & Push PR"

    ```bash
    git status
    git add docs/literature/close-reading-mambafusion.md
    git commit -m "docs(literature): add MambaFusion close reading"
    git push -u origin docs/close-reading-mambafusion
    ```

    Then open a Pull Request against `main` on GitHub, complete the PR template, and assign at least one teammate as reviewer.

=== "4. Cleanup After Merge"

    ```bash
    git checkout main
    git pull origin main
    git branch -d docs/close-reading-mambafusion
    ```

---

## 5. Repository Administration

??? tip "Recommended GitHub Branch Protection Settings (Repo Admin)"
    To enforce these rules automatically on GitHub (**Settings → Rules → Rulesets** or **Settings → Branches → Branch protection rules** for `main`):

    - **Require a pull request before merging:** Enabled
        - Required approvals: **`1`**
        - Dismiss stale pull request approvals when new commits are pushed: **Enabled**
        - Require conversation resolution before merging: **Enabled**
    - **Restrict direct pushes / force pushes / branch deletion** on `main`: **Enabled**
    - **Pull Requests settings (Settings → General → Pull Requests):**
        - Enable **Allow squash merging** (default commit message: *Pull request title*)
        - Enable **Automatically delete head branches**
