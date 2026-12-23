# Sample Syntax Showcase

Inspired by Project Mu's `doc_sample_test.md`, this page demonstrates the rich Material for MkDocs Markdown extensions available in every `.md` file under `docs/`.

---

## Admonitions & Collapsible Details

!!! info "Callout Banner"
    Use `!!! info`, `!!! tip`, `!!! warning`, `!!! abstract`, or `!!! note` to highlight key context.

??? tip "Collapsible Section (Click to Expand)"
    Use `???` (closed by default) or `???+` (open by default) to keep long derivations or setup logs tidy.

---

## Content Tabs

=== "MambaFusion"

    ```bash
    # Example evaluation entry point (planned for G4)
    python scripts/eval_mambafusion.py --split v1.0-val --rot-deg 1.0
    ```

=== "GraphBEV"

    ```bash
    # Example evaluation entry point (planned for G4)
    python scripts/eval_graphbev.py --split v1.0-val --rot-deg 1.0
    ```

---

## Mermaid Diagrams

```mermaid
flowchart LR
    A["Raw LiDAR + 6 Cameras"] --> B["Extrinsic Perturbation (R, t)"]
    B --> C["BEV Multi-Modal Fusion"]
    C --> D["3D Bounding Boxes & Metrics"]
```

---

## LaTeX Math (MathJax 3)

Inline math uses single dollars such as $T_{\text{lidar}\to\text{cam}} = [R \mid t]$ and $O(N)$ vs. $O(N^2)$. Display equations use double dollars:

$$
\text{mRR} = \frac{1}{|C|} \sum_{c \in C} \frac{\text{Metric}_{\text{corrupted}}(c)}{\text{Metric}_{\text{clean}}} \times 100\%
$$

---

## Task Lists & Icons

- [x] Configure Material for MkDocs & `mkdocs-awesome-nav` :material-check-circle:
- [ ] Add G2 close-reading notes :material-book-open-variant:
- [ ] Run G4 `nuScenes v1.0-val` evaluation sweeps :material-radar:

---

## Grid Cards

<div class="grid cards" markdown>

-   :material-file-document-edit-outline:{ .lg .middle } **Pure Markdown**

    ---

    Write standard `.md` files — Material handles layout, search, dark mode, and table of contents automatically.

-   :material-source-branch:{ .lg .middle } **Auto-Sidebar via `awesome-nav`**

    ---

    Drop any new `.md` file into a section folder and it automatically shows up in the navigation sidebar.

</div>
