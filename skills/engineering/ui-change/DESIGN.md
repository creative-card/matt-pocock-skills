# Design pass, artifact and handover

Run these in order for a change that crosses with no approval. Write no component code until a human approves.

## 1. The design pass

Call the Skill tool with "frontend-design" if it is installed, and brief it with the repo's design-system doc. That skill is written for greenfield brand work. Here the visual direction (palette, type, radius, voice) is already decided by the design-system doc and the token source, and where the brief pins a direction, the brief wins. Propose no new palette or typeface.

Spend the pass on what is open:

- **Composition and hierarchy.** The one thing the surface is for, and whether the layout says so. What is secondary, and whether it looks secondary.
- **Density and rhythm.** How much fits before the surface scrolls, and where the whitespace goes.
- **The full state set.** Loading, empty, error, permission-denied, and populated with both a thin and a fat data shape. An empty state nobody designed is the most common defect.
- **Motion**, which answers a user's action and nothing else.
- **Words.** The interface's copy is design content, written in the surface's real language.
- **Every viewport** the config names. No control disappears at a breakpoint.

Reach for an existing primitive before inventing markup. A missing primitive is a finding: name it in the handover rather than writing a one-off.

Done when every state above has a decision, including "this surface has no empty state, because …".

## 2. The artifact

One self-contained `.html` file per surface: no build step, no dev server, no network fetch. A human opens it by double-clicking. Write it to the scratch folder the config names (a gitignored folder when there is none). A background or dispatched agent commits it to the artifact branch instead, because a human can't open a file on the agent's machine (SKILL.md § 3).

It carries:

- **The real tokens**, copied from the token source into a `:root` block, with the same font stacks and fallbacks, so a reviewer without the fonts installed sees what the app shows them.
- **Every state from the pass**, laid out one after another and labelled. A preview of the happy path alone hides the states nobody designed, which is what the gate is for.
- **Every viewport**, framed side by side on the same page.
- **Real content**: plausible names and titles in the surface's language, and one long string that tests wrapping. Placeholder text makes an unreadable layout look fine.

A static mock lies about behaviour. That is acceptable here; [BUILD.md](BUILD.md) checks the built surface against it.

## 3. The handover

Give the artifact's absolute path, or its link on the artifact branch, then three things:

1. **What changes**, in one or two sentences, from the user's point of view.
2. **The choices that were real**, two or three of them, each with what you picked, what you rejected, and why. "The actions sit in the footer rather than beside the field, because the body scrolls." This is what the human reviews.
3. **What you want decided**: a specific question with your recommendation.

Then stop at the gate (SKILL.md § 3).

## 4. After approval

The approved file leaves the scratch folder, because a ticket that links a file on one machine can't be read by a remote agent, by CI, or by anyone else. Commit it, with one screenshot per state, to the artifact branch the config names (default `design-artifacts`, an orphan branch that never merges, so the binaries stay out of the main history), under a folder named for the issue. Record the approval and the approver on the issue. Link every ticket that builds the surface to that folder, naming the states each ticket builds. Then build from [BUILD.md](BUILD.md).
