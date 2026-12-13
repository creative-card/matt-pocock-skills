---
name: ui-change
description: Gate for building or reshaping a user interface. A change that crosses the threshold gets a design pass, a self-contained HTML artifact a human approves, and a local end-to-end spec that drives the surface. Use before writing UI code for a new route, page, panel, overlay or composite component, when a user's path through a screen changes, or when another skill needs the UI change threshold.
---

# UI Change

A wrong endpoint fails a test. A wrong screen passes every test and reaches a customer. This skill is the extra process a UI change carries when it **crosses** the threshold below: a **design pass**, an **artifact** a human approves at the **gate**, and a local end-to-end spec that drives the changed surface.

Read `docs/agents/ui-change.md` for this repo's design-system doc, token source, viewports, local end-to-end command and artifact branch. If it doesn't exist, tell the user to run `/setup-matt-pocock-skills`, and carry on: the gate applies without it, with the repo's existing screens as the design brief.

## 1. Does the change cross?

Two triggers. Either one fires the whole process.

**Build.** The change adds a surface that did not exist:

- a new route, or a new page under an existing route;
- a new rail, panel, desk or column inside an existing screen;
- a new overlay (dialog, drawer, sheet) that carries a task rather than confirming one;
- a new composite component: anything that composes several of the repo's primitives into a region of a screen.

**Meaningful change.** The surface exists and the change reshapes it:

- **The user's path moves.** A step is added, removed, reordered or merged; a control moves to a different surface; a gate becomes a different kind of interaction; what the user must decide at a point changes. Flow beats area: a one-line change that removes a confirmation step crosses.
- **Or more than about 30% of what the user sees changes**, measured on the rendered surface, not the diff. Layout, hierarchy, density and which elements are present count. A copy fix, a token swap, and a bug fix that restores the intended rendering do not.

**When you cannot tell, it crosses.** A design pass costs one turn; a screen that ships wrong costs a customer's trust and a second PR.

A **waiver** is the human's to give, per change, out loud, and the PR records who gave it. A change that looked small once you were inside it still crosses.

Done when you can state which trigger fired, or why neither did. If neither fired, write `Design: does not cross, because <reason>` in the PR's Design section; the rest of this skill does not apply. If another skill called you only for the threshold, stop here too.

## 2. Find the approval

A crossing change is built only against a design a human approved. Only a human approves: your own judgement, a proxy subagent's answer and a reviewer agent's pass are not approval.

- **Approval recorded:** the ticket, its spec or the PR links the artifact on the artifact branch and names who approved it. Build from [BUILD.md](BUILD.md).
- **Approved but not recorded:** a human removed `needs-design-validation`, or approved the artifact in the conversation. Record it ([DESIGN.md](DESIGN.md) § 4), then build from [BUILD.md](BUILD.md).
- **No approval:** run the gate in [DESIGN.md](DESIGN.md) §§ 1 to 3, then stop.

## 3. Stop at the gate

After the handover, the next move is the human's. Leave the PR unmerged and in draft, and leave every ticket that builds the surface where it is. Keep working on anything that does not depend on the design.

Where the handover goes depends on who you are:

- **A session the human is watching** hands over in the conversation.
- **A subagent** reports the handover to the agent that dispatched it, which owns the gate.
- **A background or dispatched agent** makes the gate durable: commit the artifact to the artifact branch under `<issue>/`, post the handover as a comment on the ticket with the artifact's link, and apply `needs-design-validation` to the ticket (and to the PR, if one is open).

`needs-design-validation` is the same label in every repo. A human removing it is the approval; nothing else is, so the label is never yours to remove.
