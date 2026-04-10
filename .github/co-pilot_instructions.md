# GitHub Copilot Instructions — doc-generator

## Project Overview

**doc-generator** is a Python-based document generation system that converts structured content into professional `.docx` files with intelligent, page-aware layout handling.

- **Backend**: Python 3.11, `python-docx`, `Pillow`, `pandas`, `PyYAML`, `Jinja2`.
- **Input**: Structured data (JSON / YAML / dict configs) describing page-by-page content.
- **Output**: A fully formatted `.docx` file where each page is rendered with the correct layout — text blocks, tables, images, mixed content, cover pages, section dividers.
- **Key domains**: Page routing, content rendering, layout engine, template management, image handling.

---

## Repository Structure

```
doc-generator/
├── main.py                        # CLI entry point — parses args, loads config, triggers generation
├── config/
│   └── document_config.yaml       # Default document-level config (margins, fonts, page size)
├── core/
│   ├── builder.py                 # Orchestrator: iterates pages, delegates to renderers
│   ├── document_factory.py        # Creates and configures the root python-docx Document object
│   └── page_router.py             # Routes each page config to the correct renderer by page_type
├── renderers/
│   ├── base_renderer.py           # Abstract base class all renderers inherit from
│   ├── text_renderer.py           # Renders text-only pages (headings, paragraphs, bullets)
│   ├── table_renderer.py          # Renders table pages (grid layout, headers, styled cells)
│   ├── image_renderer.py          # Renders image pages (inline images, captions, sizing)
│   ├── mixed_renderer.py          # Renders pages with a combination of text + table + image
│   └── cover_renderer.py          # Renders cover / title pages with logo and metadata
├── models/
│   ├── page_config.py             # Pydantic models for each page_type config schema
│   └── document_config.py         # Pydantic model for top-level document settings
├── utils/
│   ├── style_utils.py             # Shared paragraph/run styling helpers (font, color, size)
│   ├── table_utils.py             # Table creation helpers (borders, shading, cell widths)
│   ├── image_utils.py             # Image loading, resizing, aspect-ratio helpers
│   └── file_utils.py              # Path resolution, output directory management
├── templates/
│   └── sample_document.yaml       # Example input config showing all supported page types
├── tests/
│   ├── test_page_router.py
│   ├── test_text_renderer.py
│   ├── test_table_renderer.py
│   └── test_image_renderer.py
└── docs/
    ├── rca/                        # Bug fix root cause analyses
    └── features/                   # Feature design documents
```

---

## Core Coding Principles

### 1. Page-Type Driven Architecture
- Every page in the output document maps to a **page_type** string in the input config (e.g., `"text"`, `"table"`, `"image"`, `"mixed"`, `"cover"`).
- `page_router.py` reads `page_type` and delegates to the correct renderer — no rendering logic lives in the router.
- Each renderer in `renderers/` is responsible for **one and only one** page type. Mixed pages use `mixed_renderer.py`, which composes other renderers — it does NOT duplicate their logic.
- Adding a new page type = create a new renderer file + register it in `page_router.py`. Nothing else changes.

### 2. Modularization First
- **`main.py`** handles only CLI argument parsing, config loading, and top-level error reporting. No rendering logic.
- **`core/builder.py`** (Orchestrator) iterates over the page list, calls `page_router`, and calls `document.save()`. No layout decisions.
- **`core/page_router.py`** maps `page_type` → renderer instance. No content logic.
- **`renderers/`** own all layout and styling for their page type. They receive a `Document` object and a `PageConfig` model, and they add content to the document.
- **`utils/`** contains stateless helper functions used across renderers. Renderers call utils; utils never call renderers.
- **`models/`** are pure Pydantic schemas. No rendering or business logic inside model files.

### 3. Reuse Before Writing
Before writing a new function, search existing utilities:
- Apply paragraph font/size/color → `utils/style_utils.py:apply_run_style()`
- Create a styled table → `utils/table_utils.py:create_table()`
- Insert an image with sizing → `utils/image_utils.py:insert_image()`
- Resolve file paths → `utils/file_utils.py:resolve_asset_path()`

If a function does 90% of what you need, extend it or wrap it — do not duplicate it.

### 4. Dependency Direction
```
main.py → core/builder.py → core/page_router.py → renderers/*
                                                        ↓
                                                    utils/* / models/*
                                                    core/document_factory.py
```
- Renderers may call utils and models.
- Utils must never import renderers or core.
- Models must never import anything from renderers, utils, or core.

---

## Page Type System

### Supported Page Types

| `page_type` | Renderer File | Description |
|---|---|---|
| `"text"` | `text_renderer.py` | Pure text: headings, paragraphs, bullet/numbered lists |
| `"table"` | `table_renderer.py` | Grid tables with optional header row, cell styles |
| `"image"` | `image_renderer.py` | One or more images with optional captions |
| `"mixed"` | `mixed_renderer.py` | Combination of text + table and/or image blocks in order |
| `"cover"` | `cover_renderer.py` | Title page with logo, title, subtitle, date, author |

### Input Config Structure (YAML/JSON)

Each document config has a top-level `document` block and a `pages` list:

```yaml
document:
  title: "Proposal Report"
  author: "Acme Corp"
  page_size: "A4"          # or "letter"
  font: "Calibri"
  font_size: 11
  margins:                 # all in cm
    top: 2.54
    bottom: 2.54
    left: 3.17
    right: 3.17

pages:
  - page_type: "cover"
    logo: "assets/logo.png"
    title: "VLink Integration Proposal"
    subtitle: "Technical Overview v2.0"
    date: "2025-04-10"
    author: "Acme Corp"

  - page_type: "text"
    heading: "Executive Summary"
    heading_level: 1
    body:
      - type: "paragraph"
        content: "This document outlines..."
      - type: "bullets"
        items:
          - "Point one"
          - "Point two"

  - page_type: "table"
    heading: "Pricing Breakdown"
    heading_level: 2
    has_header_row: true
    columns: ["Item", "Qty", "Unit Price", "Total"]
    rows:
      - ["Integration Module", "1", "$5,000", "$5,000"]
      - ["Support (annual)", "1", "$1,200", "$1,200"]

  - page_type: "image"
    heading: "Architecture Diagram"
    images:
      - path: "assets/architecture.png"
        caption: "System architecture overview"
        width_cm: 14

  - page_type: "mixed"
    heading: "Solution Details"
    blocks:
      - type: "text"
        content: "The following diagram shows the data flow."
      - type: "image"
        path: "assets/flow.png"
        width_cm: 12
      - type: "text"
        content: "The table below summarises key metrics."
      - type: "table"
        has_header_row: true
        columns: ["Metric", "Value"]
        rows:
          - ["Latency", "< 200ms"]
          - ["Uptime SLA", "99.9%"]
```

---

## Documentation Requirements

### For Every Bug Fix
**Before writing any code**, create `docs/rca/<YYYY-MM-DD>-<short-title>.md` with:
- **Summary**: One-sentence description of the bug.
- **Root Cause Analysis (RCA)**: Why it happened. File + line references.
- **Impact**: Which page types or output files are affected.
- **Fix Required**: Exact code change needed (file, function, what to change).
- **Verification Steps**: How to confirm the fix (render a test doc, check output).
- **Task List** (JSON — see format below).

### For Every New Feature (e.g., new page type, new style option)
**Before writing any code**, create `docs/features/<YYYY-MM-DD>-<feature-name>.md` with:
- **Feature Summary**: What it does and why it is needed.
- **Architecture**: Which layers are affected (builder / router / renderer / utils / models).
- **New Files**: List of files to be created.
- **Modified Files**: List of existing files to be changed and why.
- **New `page_type` value** (if applicable): Exact string key and schema.
- **Dependencies**: New Python packages required.
- **Test Plan**: Sample YAML config and expected output to validate.
- **Task List** (JSON — see format below).

---

## Task List JSON Format

Every doc file must include a `## Task List` section with **one separate `json` block per task**. Do NOT wrap tasks in a single array. This format allows a model to extract and execute one task at a time.

```json
{
  "id": "T01",
  "title": "Short imperative description (≤10 words)",
  "type": "bug_fix | feature | refactor | test | docs",
  "priority": "high | medium | low",
  "layer": "builder | router | renderer | utils | model | config | test | cli",
  "file": "renderers/table_renderer.py",
  "function_or_class": "TableRenderer.render",
  "description": "Detailed paragraph explaining exactly what needs to change. Include: current behavior, desired behavior, edge cases (e.g., tables with no header row, single-column tables, empty cells). Reference other task IDs this depends on.",
  "depends_on": [],
  "context_files": [
    "renderers/base_renderer.py",
    "utils/table_utils.py",
    "models/page_config.py"
  ],
  "acceptance_criteria": [
    "Table renders with correct column widths summing to page content width",
    "Header row styled with bold font and shaded background",
    "Empty cells render as blank, not None or 'null'"
  ],
  "estimated_lines_changed": 40
}
```

### Task List Rules
- **One `json` block per task. Never wrap tasks in a shared array.**
- Each task touches **at most one file**. Split multi-file changes into multiple tasks.
- `context_files` must list every file needed to understand the task.
- `description` must be complete enough that no other context is needed.
- Order tasks so dependencies come first (`depends_on` references earlier IDs).
- Keep estimated lines changed under 80; split larger tasks.

---

## Code Style

### Python (All Layers)
- Python 3.11+, type hints on **all** function signatures.
- Pydantic v2 for all config/page models.
- `pathlib.Path` for all file paths — never raw string concatenation.
- Log with `logging.getLogger(__name__)` — never use `print()` for diagnostics.
- Use `dataclasses` only for internal transient data; use Pydantic for all user-facing config.
- Group imports: stdlib → third-party → internal (`renderers.*`, `utils.*`, `models.*`, `core.*`).
- Raise `ValueError` with descriptive messages for invalid config; wrap library errors in `RuntimeError` with context.

### Renderers
- Every renderer inherits from `renderers/base_renderer.py:BaseRenderer`.
- The `render(doc: Document, page: PageConfig) -> None` method is the only public interface.
- Renderers must not call `doc.save()` — only `builder.py` does that.
- Renderers must not read files directly — use `utils/image_utils.py` and `utils/file_utils.py`.

### Utils
- All util functions are **pure functions** (no side effects, no global state).
- Functions take explicit arguments — no accessing globals or environment variables.
- Return typed values; never return `None` when a value is expected (raise instead).

---

## Naming Conventions

| Concept | Convention | Example |
|---|---|---|
| Renderer class | `PascalCase` + `Renderer` | `TableRenderer` |
| Renderer file | `<page_type>_renderer.py` | `table_renderer.py` |
| Util function | `snake_case` verb + noun | `apply_run_style()`, `create_table()` |
| Pydantic model | `PascalCase` + `Config` or `Page` | `TablePageConfig`, `DocumentConfig` |
| YAML page_type key | lowercase snake | `"mixed"`, `"cover"`, `"image"` |
| Test file | `test_<module>.py` | `test_table_renderer.py` |
| Asset directory | `assets/` at project root | `assets/logo.png` |

---

## Renderer Implementation Checklist

When adding a new page type (e.g., `"timeline"`):

1. Create `models/page_config.py` — add `TimelinePageConfig(BasePageConfig)` with all fields and validators.
2. Create `renderers/timeline_renderer.py` — implement `TimelineRenderer(BaseRenderer)` with a `render()` method.
3. Register in `core/page_router.py` — add `"timeline": TimelineRenderer()` to the router map.
4. Add a sample entry to `templates/sample_document.yaml`.
5. Write `tests/test_timeline_renderer.py` with at least: happy path, empty data, missing optional fields.
6. Create `docs/features/<date>-timeline-page-type.md` with task list.

---

## What NOT to Do

- Do not put rendering logic in `page_router.py` or `builder.py`.
- Do not import `python-docx` (`Document`, `Paragraph`, etc.) directly inside `models/` files.
- Do not use `os.path` — always use `pathlib.Path`.
- Do not hardcode font names, colors, or sizes in renderers — read from `DocumentConfig` or pass as parameters.
- Do not create a new style/table/image helper if an equivalent exists in `utils/`.
- Do not call `doc.save()` anywhere except `core/builder.py`.
- Do not leave `TODO` comments — convert them to a task JSON block in `docs/` or raise a GitHub issue.
- Do not swallow exceptions silently — always log and re-raise or return a clear error to the caller.
- Do not hardcode asset paths — always resolve through `utils/file_utils.py:resolve_asset_path()`.