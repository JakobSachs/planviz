# Architecture review compositions

This guide adapts the report shape and diagram prompting of Matt Pocock's `improve-codebase-architecture` skill (`mattpocock/skills`, including `HTML-REPORT.md` and the `codebase-design` vocabulary). Planviz keeps that editorial structure and adds a deeper evidence layer in its offline, validated SVG system.

## Candidate recipe

Each candidate is one section:

- A short title naming the deepening.
- Strength (`Strong`, `Worth exploring` or `Speculative`) and the affected file paths.
- **Problem**: one sentence naming the friction in code terms.
- **Solution**: one sentence naming the module, interface and what moves behind it.
- **Wins**: short bullets naming leverage, locality or test gains.
- **Risk**: one sentence naming a behavior or exception a naive consolidation would break.
- A before/after diagram; mix patterns across candidates instead of stamping one template.
- Code details under the diagram for the current code that creates the friction.
- A final top recommendation explaining order and dependencies.

Keep the card sparse and let the diagram carry the argument. If the diagram needs a paragraph, redraw it.

## Evidence layer

1. **Concrete code evidence.** Attach at least one code detail with the real path and line range. Show the repeated rule, shallow forwarding or leaky seam through a highlighted excerpt or unified diff, trimmed to the lines that carry the friction (typically 3 to 10). Name surrounding types and functions inline. Mark proposed end states as proposed; never invent snippets for code that does not exist.
2. **Name the hidden implementation.** The after diagram names what moves behind the interface and which current functions or types it absorbs. A big empty box labelled "deep module" is not enough.
3. **Preserve the awkward edge case.** Add one short risk naming a status code, refused action or timing-only behavior the interface must retain.
4. **Make the test seam explicit.** Wins name the gain: one admission rule, cached child links, paging and stream agreeing. The seam should be where callers and tests cross.
5. **Show evidence status.** Distinguish an implemented excerpt, an uncommitted diff and a proposed after state. A before/after diagram is a claim about a possible change, not proof it shipped.

Use exact deep-module vocabulary: module, interface, implementation, depth, deep, shallow, seam, adapter, leverage, locality. The output is planviz JSON, not iteration-free prose; compose the JSON, build it, and inspect wide and compact diagrams.

## Diagram patterns

- **Graph collapse**: `node`, `edge` and `group` turn several shallow handlers repeating one tail into one deep node.
- **Cross-section**: a `stack` with thin segments before and one thick `kernel` segment after shows a rule split across layers becoming one deep responsibility.
- **Mass diagram**: a `stack` with `Interface` and `Implementation` segments; keep total height fixed between before and after, e.g. 3:2 becomes 1:6.
- **Leak arrows**: warning nodes, warning edges or an anchored note show leakage or a contradiction. Pair colour with text and role marks.

Place two panels side by side with explicit `at` coordinates in the wide view, and author a `compact` variant that stacks the same nodes and stacks vertically. Keep diagram text at least 12px at 320px width.

See [`examples/architecture-review.json`](../examples/architecture-review.json) for a worked Wasmkernel review using graph collapse, cross-section and mass stacks with real code evidence.
