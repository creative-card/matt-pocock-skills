# UI changes

The `ui-change` skill gates every change that builds or reshapes a user interface: a design pass, a self-contained HTML artifact a human approves, and a local end-to-end spec that drives the surface. This file holds what the skill needs to know about this repo.

## Where things are

- **Design-system doc:** `<path>`, the brief for every design pass. It fixes the visual direction (palette, type, radius, voice), so the pass spends its turn on composition, states and words.
- **Token source:** `<path>`, where the colour, type and spacing values live. The artifact copies them into its `:root` block.
- **Primitives:** `<path>`, the components a design pass reaches for before inventing markup.
- **Viewports:** `<widths, e.g. 1280px and 390px>`. Every artifact shows each one.

## Artifacts

- **Scratch folder:** `<gitignored path, e.g. .design-previews/>`, where an artifact lives until a human approves it.
- **Artifact branch:** `design-artifacts`, an orphan branch that never merges. Artifacts and their screenshots live there under `<issue>/`.
- **Viewing:** `<how a human opens an artifact from the branch, e.g. a command in the branch's README; GitHub shows a committed .html as source>`

## The label

`needs-design-validation` goes on a ticket or PR whose UI design waits on a human's approval. It is the same string in every repo. A human removing it is the approval.

## Local end-to-end

- **Command:** `<command>` runs the suite locally against a booted app.
- **Projects:** `<which end-to-end projects cover which viewports or roles>`
- **Gotchas:** `<anything that costs an hour to learn: ports, env flags, shared databases>`

## Doc obligations

`<what a UI change must update in the same PR: a primitive's catalogue entry, every locale's copy, a feature's user docs>`

## Worked examples

Real changes from this repo, both directions, so the threshold reads in this codebase's terms.

| Change | Crosses? | Why |
| ------ | -------- | --- |
| `<#issue, what changed>` | yes / no | `<which trigger fired, or why neither did>` |

## Enforcement

`.github/workflows/ui-change-gate.yml` fails a PR that adds a file matching `<surface pattern>` without a `## Design` section in its body, and fails any PR while it carries `needs-design-validation`. Whether a change crosses is judgement the reviewer holds; the check holds that the question was answered and that no PR merges past an open gate.
