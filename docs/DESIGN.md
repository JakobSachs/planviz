# planviz design

Planviz turns one declarative technical plan into one self-contained offline HTML editorial document. The reader follows the argument top to bottom through concise prose, explanatory SVG diagrams, takeaways and collapsible code evidence; interaction only helps trace a case.

## Architecture

Pure decisions live in the functional core; the shell only touches files and exit status. Import-linter enforces the dependency order.

| Path | Role |
|---|---|
| `domain.py` | Frozen records, enums, typed IDs, `Ok`/`Err` results. No I/O. |
| `markup.py` | Safe inline formatting and plain-text label extraction. |
| `metrics.py` | Glyph advance tables for text measurement without a rasterizer. |
| `parse.py` | Strict JSON validation into typed plan records. |
| `layout.py` | Wrapping, boxes, ports, edge routing, bounds and geometry lint. |
| `highlight.py` | Escaped offline syntax highlighting for snippets and unified diffs. |
| `render.py` | Deterministic HTML and SVG generation from typed plans and geometry. |
| `cli.py`, `__main__.py` | Shell: read UTF-8, atomic write, report problems, exit 0 or 2. |

Expected failures are `Err` values carrying `Problem(path, message)`; the CLI prints them to stderr and leaves existing output untouched. A build is deterministic: the same source yields byte-identical HTML.

## Input contract

Strict JSON, version 1: `title`, optional `status`, `summary`, `source_note`, `views`, `sections`, optional `steps`. Unknown keys, duplicate keys and unresolved references are errors.

- Views contain `node`, `edge`, `group`, `note` and `stack` items plus an optional `compact` variant with the same entities arranged for phones.
- Nodes carry title, optional body, role and state, optional width, ports, explicit position, `indent`, badge and code detail.
- Edges support `straight`, `orthogonal`, `curve` and `branch` routes, optional ports, labels and roles.
- A code detail carries `path`, optional `lines`, `language`, `snippet` or unified `diff`, optional `detail`, optional `commit`, or `proposed: true` for authored sketches. Excerpts travel inside the HTML; reading needs no repository.
- Sections order `prose`, `diagram`, `takeaway`, `evidence`, `depth`, `check` and `link` blocks. Inline formatting is limited to `**strong**`, `` `code` ``, `==mark==` and `{{role:term}}`; raw HTML is never accepted.

Roles are `kernel`, `extension`, `client`, `durable`, `ephemeral`, `boundary`, `warning` and `neutral`. Node states, ports and item details are defined in [SKILL.md](../SKILL.md).

## Visual system

The renderer owns palette, typography, spacing, role colors, markers, responsive fitting and interaction; authors choose claims, evidence status, composition and order.

- Stone-paper page, bordered article cards, serif headings, sans prose and monospace only for code. A quiet progress count sits beside section headings.
- Prose is capped near 73ch. Takeaways are larger serif lines without a box; tinted panels are reserved for evidence and disproving checks.
- Diagrams sit on a flat pale panel. Nodes are white boxes with role-colored borders; `kernel` uses a dark fill, `durable` and `warning` pale tints. Groups use dashed seams, warning edges red dashes, notes pale amber.
- Code terms inside boxes use the same chip style as inline code. Entities with a code detail get a `</>` mark and an “In the code” list beneath the figure; opening a row outlines the entity in the diagram.
- No JavaScript: CSS `:has()`, `:target` and radio inputs handle links, steps and entity focus. The CSP permits inline styles only. Reduced motion disables smooth scrolling.

## Limits and decisions

- Text wrapping uses built-in Noto Sans advance widths; a wider system font such as DejaVu Sans leaves less slack in boxes.
- Wide diagrams may be at most 845 units wide and compact diagrams 272, so text never scales below full size (12px minimum). Views declare their own `compact` arrangement when composition must change.
- The geometry linter rejects overlapping nodes, edges crossing nodes/notes/stacks/group titles, arrows shorter than 24 units or pointing away from their border, and colliding labels. General graph layout is the author's job.
- Code excerpts are copied from one baseline and carry path and line range so they can be rechecked; `--repo` verifies snippets byte-for-byte at build time. No automatic source sync is attempted.
- Browser evidence covers installed Chromium on Linux across 16 viewports from 320x568 through 2560x1440; other browsers remain unverified.
