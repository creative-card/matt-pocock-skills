# Building an approved design

The build follows the approved artifact. Where it can't, name the departure and take that part back to the gate (SKILL.md § 2).

## 1. A local end-to-end spec that drives the surface

Run the repo's end-to-end suite locally, with the command the config names, before CI meets the change. Run every project that covers a viewport the surface ships at. A green run over a spec that never opens the surface proves nothing. The bar is a spec that:

- navigates to the changed surface and exercises the path that changed;
- asserts on what a human would look at;
- selects by test id or role, not by visible text, which moves when the copy or the locale does.

Report the result per project or viewport, with counts and the spec's name. "e2e passed" is not a result.

## 2. The built surface beside the mock

Before the PR leaves draft, add a second section to the approved artifact on the artifact branch: screenshots of the built surface, captured from the running app, one per state the artifact mocked. The end-to-end run from § 1 already has the app up, so this is a few lines in the spec or a short script. A mock that matched and a shipped surface that didn't is the failure the mock alone can't catch.

## 3. The PR

Call the Skill tool with "pr" for the body and fill its Design section. Carry out the doc obligations the config lists for a UI change (a primitive's catalogue entry, the copy in every locale, a feature's user docs) in the same PR.

A PR that builds an approved design carries no `needs-design-validation` label.
