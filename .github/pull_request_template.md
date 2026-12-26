<!-- PR Title MUST follow Conventional Commits: <type>(<scope>): <imperative summary> -->
<!-- Example: docs(literature): add MambaFusion close reading -->

## Summary

<!-- Briefly describe what this PR changes and why. -->

## Change Type

- [ ] `docs` — Documentation, literature review, close reading, or report update
- [ ] `feat` — New source code, evaluation module, or pipeline feature
- [ ] `exp` — Experiment configuration, run log, or benchmark results
- [ ] `fix` — Bug fix, broken link, or typo/citation correction
- [ ] `chore` — Tooling, templates, dependencies, or CI maintenance

## Related Phase / Paper / PIC

- **Phase:** <!-- e.g., Phase 2 — Literature Review & SOTA Analysis -->
- **Paper / Component:** <!-- e.g., P1 MambaFusion / GraphBEV / Eval Pipeline -->
- **PIC:** <!-- Author name -->

## Pre-Review Verification Checklist

- [ ] PR title follows Conventional Commits (`<type>(<scope>): <summary>`)
- [ ] Branch is up to date with `main` and contains only scoped changes
- [ ] `NO_MKDOCS_2_WARNING=1 mkdocs build --strict` passed locally (for any `docs/` changes)
- [ ] Relative links, citations, equations, and figures verified locally
- [ ] No datasets, model checkpoints (`*.pth`, `*.pt`, `*.ckpt`), logs, or `site/` build artifacts committed

## Reviewer Notes

<!-- Highlight specific sections, equations, results, or questions you want the reviewer to double-check. -->
