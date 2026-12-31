# planviz

Planviz turns a technical plan into one self-contained offline HTML document: short prose, explanatory SVG diagrams and collapsible code evidence. This repository contains both the `planviz` CLI and the `presenting-plans` agent skill ([SKILL.md](SKILL.md)).

![Architecture review example](docs/screenshots/architecture-review.png)

*Rendered from [`examples/architecture-review.json`](examples/architecture-review.json).*

![Atomic handoff example](docs/screenshots/atomic-handoff.png)

*Rendered from [`examples/atomic-handoff.json`](examples/atomic-handoff.json).*

![Task evidence example on a phone](docs/screenshots/task-evidence-mobile.png)

*Rendered from [`examples/task-evidence.json`](examples/task-evidence.json) at phone width.*

## Use

Requires Python 3.12 or newer and only the standard library.

```sh
ln -s "$PWD/scripts/planviz" ~/.local/bin/planviz
planviz build examples/architecture-review.json -o plan.html
# or: python3 -m planviz build examples/architecture-review.json -o plan.html
```

Pass `--repo <checkout>` to verify every existing-code snippet byte-for-byte against its cited `path` and `lines`; `proposed: true` code details skip that check. On failure the CLI prints the JSON path and leaves any previous output untouched. The build needs no browser, and the finished document contains no scripts or external requests.

## Examples

- [Architecture review](examples/architecture-review.html): candidate deep-module changes with before/after figures and code details.
- [Atomic handoff](examples/atomic-handoff.html): a two-log commit transaction and retry branches.
- [Task evidence](examples/task-evidence.html): parent, worker and durable evidence boundaries on desktop and phone layouts.

Each HTML has its JSON source beside it.

## Plan format

A plan is strict JSON: a title and summary, declared diagram views (`node`, `edge`, `group`, `note`, `stack`) and ordered sections (`prose`, `diagram`, `takeaway`, `evidence`, `depth`, `check`, `link`). Inline text supports `**strong**`, `` `code` ``, `==highlight==` and `{{role:term}}`. Views can declare a `compact` variant for phones. Routed geometry is linted at build time: overlapping nodes, arrows through nodes, backwards or too-short arrows, and colliding labels fail the build.

The [skill reference](SKILL.md) covers the schema and authoring workflow. [DESIGN.md](DESIGN.md) records the renderer architecture and visual system, and [ARCHITECTURE-REVIEW.md](ARCHITECTURE-REVIEW.md) describes the review-document template.

## Development

```sh
uv sync
uv run pytest
uv run mypy planviz
uv run ruff check planviz tests
uv run lint-imports
```

The optional browser harness checks the examples across 16 viewports; set `PLANVIZ_CHROMIUM` and `NODE_PATH` for your local Chromium and Playwright install:

```sh
node visual/check.cjs --document plan.html
```
