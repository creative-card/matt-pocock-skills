---
"mattpocock-skills": minor
---

New `ui-change` skill: every change that builds or reshapes a user interface past its threshold (a new surface, a moved user path, or most of a screen redrawn) gets a design pass, a self-contained HTML artifact a human approves, and a local end-to-end spec that drives the surface. A wrong screen passes every test, so the gate is the human looking at it.

`needs-design-validation` is now a label the skills define for every repo. A human removing it is the design approval; nothing else is.

`setup-matt-pocock-skills` gains a UI changes section: it writes `docs/agents/ui-change.md` (design-system doc, tokens, viewports, end-to-end command, worked examples), creates the label, and installs a CI job that fails a PR adding a UI surface without a `## Design` section, or carrying the label.

`to-spec` lists the UI surfaces a spec touches, `to-tickets` puts a design ticket ahead of a crossing build, `triage` holds a crossing issue at `ready-for-human` until a design is approved, `implement` and `implement-spec` stop at the gate (the proxy never approves a design), `code-review` flags a crossing change with no approval, and `pr` carries a Design section.
