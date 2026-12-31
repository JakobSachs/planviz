---
name: presenting-plans
description: Present a technical plan, design, architecture review, investigation, sequence or change to Jakob as one offline visual HTML document with the planviz CLI. Use when about to explain a plan or decision, propose a before/after architecture, walk through a flow or share code changes. Jakob reads visuals first, has limited attention, and wants a ramp from one goal sentence to deeper detail with concrete examples and code evidence. Not for quick conversational answers or routine code-only edits.
---

# Presenting plans as a visual ramp

Jakob reads visuals first and has limited attention. A plan is a ramp, not a report: he should get the goal from the title and first sentence, see the shape in one diagram, walk one concrete example, then choose how far to descend into mechanism, code and rollout detail. Every layer must be useful if he stops there.

Use this skill for plans, designs, architecture reviews, investigations, migrations and changes. Do not use it for quick chat replies or routine edits.

## Build and deliver

```sh
planviz build plan.json -o plan.html --repo ~/Projects/<repo>
```

If `planviz` is not on `PATH`, run `python3 <skill-dir>/scripts/planviz build ...`. It needs Python 3.12+ and the standard library, validates strict JSON and writes atomically; failures print each JSON path and leave old output untouched. With `--repo`, existing-code `snippet`s must match the cited `path` and `lines` byte-for-byte in that checkout; `proposed: true` details and `diff`s skip the check. Point `--repo` at the repository the cited code lives in.

Write the HTML where Jakob can open it from the conversation, such as the workspace artifact directory. Reply with the link and one pointer to the first thing to look at, not a copy of the document. Do not open a browser unless asked.

## The ramp

Write sections in this order; a small plan may stop after layer 3, but never skip goal, example or code evidence.

1. **Goal in one sentence.** Put the central promise in `summary`; open with what becomes possible or must change. No history or scope throat-clearing.
2. **Shape at a glance.** One diagram with 3 to 5 primary boxes showing the new relationship or boundary. Position carries the argument; the idea should land without reading prose or opening code.
3. **Walk one concrete example.** Real names, values and an actual operation, including the important refusal or conflict branch. A generic "Program -> Proposal -> Kernel" sketch is not enough.
4. **Mechanism and edges.** Checks, ownership, grants, capacity, failure, retry and rollback rules that make the shape safe. Name the awkward case and how it is handled; show constraints, not only the happy path.
5. **Path to delivery.** Phases as a sequence with the proof or exit gate at each step, then the decision, recommendation or first step. Say what is proposed, verified and not authorized.

End mechanism and delivery sections with a `check` block (renders as **Disproving check**): the concrete observation that would falsify the design or stop rollout, and what the plan does then. Keep it to two sentences.

Within a section: heading, at most one short paragraph, figure, takeaway. Put capacity rules, failure cases, phase details and preserved risks in `depth` blocks whose label says what is inside; leave visible anything Jakob must know before deciding. Usually 2 to 4 views and 3 to 6 sections; each heading states its claim, and each layer stands alone.

## Code evidence

Code is depth behind disclosure, not a wall in the first read.

- Name code inline first: real paths, types, fields and functions in backticks in prose and node bodies. Attach a snippet only where the exact bytes are the claim: the subtle check, invariant line or boundary call. Keep excerpts to the lines that carry the claim, typically 3 to 10; a whole function is a wall.
- Attach excerpts or unified diffs to the nodes, groups or stacks whose behavior they establish, with exact `path` and `lines`. Cover the main mechanisms: entry point or data model, the rule or check, the failure or integration boundary.
- Never retype existing code. Extract snippets mechanically from the checkout, build with `--repo <checkout>` to verify bytes, and record the source commit in `commit`. If the plan pins a baseline absent from the checkout, report that absence; do not substitute an excerpt.
- Greenfield or proposed sketches use `proposed: true`, the source note as `path`, and a `detail` saying it is a proposal whose names are not settled. Never present a sketch as implemented code. Never invent code, line ranges, diffs, runtime behavior or verified status.
- Give each detail a plain-language `detail` saying what claim it supports. Use `diff` for proposed or actual edits and `snippet` for current mechanisms; diff summaries show `+N`/`-M` counts.
- Open at least the primary code detail when checking the document: readable, escaped, right language, not stale relative to its stated baseline.

## Visual language and layout

Planviz renders light editorial schematics: stone paper, white article cards, serif headings, pale figure panels, white boxes with thin role-coloured borders, sentence-case labels and dashed seams. Only `kernel` (dark), `durable` (pale green) and `warning` (pale red) are filled; spend them on the deep module, durable result and failure. `neutral` is a quiet default. Keep colour secondary to words and shapes.

- Use `node`, `edge`, `group`, `note` and `stack`. `stack` segments are proportional by `weight`; keep total height fixed between before and after comparisons.
- Pick the pattern that carries the claim: before/after, commit or authority boundary, cross-section, mass diagram, graph collapse, leak arrows or a sequence of one case.
- Boxes carry names and two to four words of gloss per line, at most three lines. Write short lines where meaning breaks; use `**Exit:**` or similar bold lead for a gate. Break claims across boxes and diagrams rather than crowding one canvas.
- Draw outcomes as separate boxes with their own arrows. Label an arrow only when the label adds what the boxes do not, such as a branch condition.
- Wrap code identifiers in node-body backticks; each renders as the same warm chip as inline code. Backticks must pair on every line; unpaired ones fail the build.
- Pair colour with text, stroke or symbol; warning red is for leakage, failures and risks. Use concrete labels such as `step-started`, `send-1`, `send()` or `+44 -0`. Follow installed diagram-drawing guidance: concrete example, position for order, grouping for boundaries, states as marks, short labels, explanations outside the figure, inspect the rendered result.

Geometry rules:

- The build lints routed geometry and fails with the view and node or edge named on overlapping nodes, an edge crossing a node, note, stack or group title, an arrow shorter than 24 units or pointing back into/away from its node, and colliding labels. Fix composition, ports, labels or routes; do not accept the error.
- Edge labels place automatically beside the edge. For a horizontal arrow leave a gap about 10 units wider than its label (roughly 7 units per character); a newline in the label halves the gap needed.
- Nodes with the same `at.y` share height and title line; an arrow between facing boxes runs level. Grid `gap` defaults to 46. Explicit `at` conflicts appear at build; confirm with the linter.
- Wide diagram geometry may be at most 845 units (821 for boxes and gaps); compact at most 272 (248 usable). Wider diagrams are rejected so text never scales below full size (12px minimum at 320px). Grid `layout.width` is separate, minimum 360; compact views keep `width: 360` while their computed SVG stays under 272.
- Declare a `compact` variant for every spatial view: same nodes and stacks, with `width: 248` to fill the phone and `width: 212` with `indent: 18` for group members. Content and stack definitions must match the wide view; width, ports, indent, positions, grouping and routes may change.
- Draw single-column branches with `indent`. For a refusal beside the check place it directly after the check with `indent: 64` and `width: 184`, leaving the clear lane on its left; for several outcomes indent each by 48 and use `route: "branch"`. Never leave a branch node unconnected on phones.
- Keep diagram text at least 12px at 320px. Inspect the HTML at desktop and phone sizes when a browser is available; report any visual check you could not run.
- Keep prose blocks under 500 characters; split instead of compressing. For wins, write `**Wins.**` then one `- ` bullet per line. Use focused headings so Jakob can find his place after an interruption.

## Authoring workflow

1. Read the source plan and its referenced code. Extract the goal, concrete example, mechanism, awkward cases and delivery gates.
2. Choose the ramp layers and one visual pattern per layer. Sketch minimum boxes and labels; do not write JSON until the first two layers make sense without prose.
3. Write the JSON with real names and code evidence. Keep first-layer captions minimal; push depth into later sections and collapsed details.
4. Build with `--repo` for the source checkout. Fix rejected width, segment, compact mismatch or code-detail mismatch in the source or excerpt, not by hiding the error.
5. Inspect at desktop and 320 to 390px widths, open a code detail and check excerpt, diff and focus highlight. Deliver the file link and one pointer.

## Schema quick reference

Top level: `version: 1`, `title`, one-sentence `summary`, optional `status` up to 120 characters, optional `source_note` up to 500, `views`, `sections`, optional `steps`. `status` is the short line above the title saying what kind of document this is and whether anything exists yet, e.g. `Implementation plan · design proposal`. Unknown fields are errors; every view must be placed by a `diagram` or `link` block.

Diagram items:

- `node`: `id`, `title`, optional `body` with `` `code` `` and `**strong**`, `role` (`kernel`, `durable`, `extension`, `client`, `ephemeral`, `warning`, `boundary`, `neutral`), optional `state` (`normal`, `planned`, `active`, `complete`, `pending`, `failed`, `uncertain`), `width` 140 to 400, optional `at`, optional `indent` 0 to 160 for grid placement, optional `ports`, `badge` up to 12 characters, optional `code`. Use `kernel` for a deep core module.
- `edge`: `id`, `from`, `to`, optional ports, `route` (`straight`, `orthogonal`, `curve`, `branch`), optional `label` and `role`.
- `group`: `id`, `title`, `members`, optional `role`, optional `code`; draws a dashed seam.
- Grid cells must be at least 270 units wide: `(width - 72 - gap * (columns - 1)) / columns >= 270`; a 3-column grid needs roughly 900 width.
- `note`: `id`, `title`, optional `body`, `target` node, optional `offset` and `role`.
- `stack`: `id`, optional `title`, optional `role`, required `at`, `width` 140 to 500, `height` 100 to 420, 1 to 8 `segments`, optional `code`; each segment has `label`, optional `detail`, `weight` 0.2 to 12 and `role`.

A `code` detail has required `path`, optional `lines` (`42` or `42-51`), optional `language` (`rust`, `typescript`, `javascript`, `json`, `text`), optional `detail`, and at least one of `snippet` (up to 4000 characters) or unified `diff` (up to 12000). Existing-code snippets carry a `commit` and are verified with `--repo`; `proposed: true` sketches are labelled proposed, skip verification and cannot cite a `commit`. Attach it to a node, group or stack.

Sections have `id`, optional `heading` and ordered `blocks`:

- `prose`: `text`; blank lines separate paragraphs, lines starting with `- ` form lists.
- `diagram`: `view` ID.
- `link`: `label`, `view`, `entity`.
- `takeaway`: one-sentence conclusion rendered as a larger serif line; do not repeat it in prose or bullets.
- `depth`: `label` up to 90 and `text` up to 1500, collapsed until opened; same paragraphs and lists as prose.
- `check`: `text` for the disproving check; the label is added.
- `evidence`: `claim`, `source`, `status` for the evidence and its limit.

Inline formatting is limited to `**strong**`, `` `code` ``, `==highlight==` and `{{role:term}}`. Headings and diagram labels are plain escaped text; raw HTML is never accepted.

## Related skills and references

Before authoring, load every installed skill relevant to the document, whatever it is named: composing figures, writing prose a human reads, making a document survive an interrupted reader, and checking a UI-like artifact on small screens. Follow them as primary guidance; this skill adds the planviz contract on top. For an architecture review, follow [`ARCHITECTURE-REVIEW.md`](docs/ARCHITECTURE-REVIEW.md).

Worked references: `examples/architecture-review.json` (graph collapse, cross-section and mass stacks with code evidence), `examples/atomic-handoff.json` (two-log commit and retry branches), `examples/task-evidence.json` (parent acceptance versus worker evidence). Use them for structure, not content to copy. [DESIGN.md](docs/DESIGN.md) records the renderer design; [README.md](README.md) covers install and checks.
