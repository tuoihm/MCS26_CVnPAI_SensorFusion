# Sample Syntax Showcase

This page demonstrates the rich Material for MkDocs Markdown extensions available in every `.md` file under `docs/`.

---

## Admonitions & Collapsible Details

!!! info "Callout Banner"
    Use `!!! info`, `!!! tip`, `!!! warning`, `!!! abstract`, or `!!! note` to highlight key context.

??? tip "Collapsible Section (Click to Expand)"
    Use `???` (closed by default) or `???+` (open by default) to keep long derivations or setup notes tidy.

---

## Content Tabs

=== "Linux / macOS"

    ```bash
    source .venv-docs/bin/activate
    mkdocs serve
    ```

=== "Windows"

    ```powershell
    .venv-docs\Scripts\activate
    mkdocs serve
    ```

---

## Mermaid Diagrams

```mermaid
flowchart LR
    A["Input"] --> B["Processing"]
    B --> C["Output"]
```

---

## LaTeX Math (MathJax 3)

Inline math uses single dollars such as $y = Wx + b$. Display equations use double dollars:

$$
\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN}
$$

---

## Task Lists & Icons

- [x] Example completed item :material-check-circle:
- [ ] Example pending item :material-clock-outline:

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
