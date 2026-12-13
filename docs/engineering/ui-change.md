## What it does

`ui-change` is the gate between an [agent](https://www.aihero.dev/ai-coding-dictionary/agent) and a user interface. Before any UI code is written, it decides whether the change **crosses**: a new surface (route, page, panel, task-carrying overlay, composite component), a moved user path, or more than about 30% of a rendered screen changed. A crossing change gets a **design pass**, then a self-contained HTML **artifact** with every state at every viewport, which a human approves. Only then does the build start, and the build ends with a local end-to-end spec that drives the changed surface.

A wrong endpoint fails a test, but a wrong screen passes every test and reaches a customer. So the approval is a human's alone: not the agent's judgement, not a proxy [subagent](https://www.aihero.dev/ai-coding-dictionary/subagent)'s answer, not a reviewer agent's pass.

## When to reach for it

Type `/ui-change`, or the agent reaches for it automatically when it's about to build or reshape a UI. The pipeline skills also call it: [to-spec](https://aihero.dev/skills-to-spec) lists the surfaces, [to-tickets](https://aihero.dev/skills-to-tickets) puts a design ticket ahead of a crossing build, and [implement](https://aihero.dev/skills-implement) and [implement-spec](https://aihero.dev/skills-implement-spec) stop at the gate.

| Situation | What happens |
| --- | --- |
| A copy fix, a token swap, a bug fix that restores the intended rendering | Does not cross. The PR says why in one line. |
| A new surface, or a change to what the user has to decide | Crosses. Design pass, artifact, stop. |
| Building a design a human already approved | Build, end-to-end spec, screenshots of the built surface beside the mock. |
| The build departs from the approved design | The departure goes back to the gate on its own. |

For exploring several radically different UI options before anyone commits, use [prototype](https://aihero.dev/skills-prototype) first; `ui-change` gates the one that gets built.

## Prerequisites

[setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) writes `docs/agents/ui-change.md`: the design-system doc that briefs every pass, the token source the artifact copies, the viewports, the local end-to-end command, and worked examples of what crosses in this repo. It also creates the `needs-design-validation` label and installs a CI job. Without the config, the gate still applies, briefed by the repo's existing screens.

## The gate

A session you're watching hands the artifact over in the conversation: what changes for the user, the two or three choices that were real (with what was rejected), and one specific question. Then it stops.

A dispatched agent can't hold that conversation, so it commits the artifact to the `design-artifacts` branch, posts the handover on the ticket, and applies the `needs-design-validation` label to the ticket and any open PR. Removing the label is the approval. The CI job fails any PR while the label is on it, and fails a PR that adds a UI surface file without a `## Design` section, so the question can't be skipped silently. Whether a change crosses is still judgement; the job only holds that someone answered it.

## Common questions

**Where is the design I'm supposed to approve?**

At the top of the report. `implement-spec` lists every design awaiting approval first, each with its artifact's link, and a dispatched agent puts the link in the draft PR's body. If you have to ask, the run missed that step.

**I already approved this design. Why does the PR carry the label again?**

It shouldn't. A PR that builds an approved design cites the approval and goes without the label. The label returns only for a departure the PR names: a state the artifact never showed, a moved control, a different path.

## It's working if

- Every UI PR has a Design section: an approval link with its approver, a named waiver, or a one-line reason it doesn't cross.
- Artifacts show empty, error and loading states, not just the populated screen.
- You approve designs by looking at an HTML file, not by reading component code.
- The built surface's screenshots sit beside the mock on the artifact branch, and they match.

## Where it fits

`ui-change` is a **gate inside the main flow**, between the spec and the build of any UI work. [to-tickets](https://aihero.dev/skills-to-tickets) and [triage](https://aihero.dev/skills-triage) place the design work ahead of the build; [code-review](https://aihero.dev/skills-code-review) checks the approval on the way out, and [pr](https://aihero.dev/skills-pr) carries the Design section. For the whole map, [ask-matt](https://aihero.dev/skills-ask-matt) routes you.
