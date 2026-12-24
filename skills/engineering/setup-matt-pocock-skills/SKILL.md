---
name: setup-matt-pocock-skills
description: "Configure this repo for the engineering skills: set up its issue tracker, triage and complexity label vocabularies, domain doc layout, UI change gate, and security and privacy review. Run once before first use of the other engineering skills."
disable-model-invocation: true
---

# Setup Matt Pocock's Skills

Scaffold the per-repo configuration that the engineering skills assume:

- **Issue tracker**: where issues live (GitHub by default; local markdown is also supported out of the box)
- **Triage labels**: the strings used for the five canonical triage roles
- **Complexity labels**: the `intelligence` and `reasoning` strings, and which model each level dispatches to
- **Domain docs**: where `GLOSSARY.md` and ADRs live, and the consumer rules for reading them
- **UI changes**: where the design system, tokens and end-to-end command live, the `needs-design-validation` label, and the CI job that holds the design gate
- **Security and privacy review**: which documents those `code-review` axes read, who owns each kind of decision, and the `needs-owner-decision` label

This is a prompt-driven skill, not a deterministic script. Explore, present what you found, confirm with the user, then write.

## Process

### 1. Explore

Look at the current repo to understand its starting state. Read whatever exists; don't assume:

- `git remote -v` and `.git/config`: is this a GitHub repo? Which one?
- `AGENTS.md` and `CLAUDE.md` at the repo root: does either exist? Is there already an `## Agent skills` section in either?
- `GLOSSARY.md` and `GLOSSARY-MAP.md` at the repo root, and the legacy `CONTEXT.md` / `CONTEXT-MAP.md`. If a legacy file exists and is a glossary of domain terms (not, say, the agent context file `CLAUDE.md` links to), offer to `git mv` it to its `GLOSSARY` name and rewrite those names in `docs/agents/domain.md`.
- `docs/adr/` and any `src/*/docs/adr/` directories
- `docs/agents/`: does this skill's prior output already exist?
- `.scratch/`: a sign that a local-markdown issue tracker convention is already in use
- Are the `triage` and `to-tickets` skills installed? (a skill folder alongside this one, or the name in your available skills.) This decides whether Section B runs at all, and which half of it applies.
- [Bounded contexts](https://martinfowler.com/bliki/BoundedContext.html), in the DDD sense. Almost every repo has just one.
- A user interface: a web or mobile app, its routes and components, a design-system or style guide doc, a token file (CSS custom properties, a theme block, a Tailwind config), and an end-to-end suite (Playwright, Cypress). This decides whether Section D runs.
- What the repo says about security and personal data: a security policy, a permission model, a privacy policy, a retention table, a vendor or subprocessor list, related ADRs, `CODEOWNERS`, the CI checks that guard any of it, and any required check that fails on a label.

### 2. Present findings and ask

Summarise what's present and what's missing. Then take the sections in order. One section, one answer, then the next.

Lead each section with the recommended answer so the user can accept it in a word. Give a one-line explainer only when the choice genuinely branches; skip the section entirely when exploration already settled it (Section B when neither `triage` nor `to-tickets` is installed, Section C when there's only one bounded context, Section D when the repo has no user interface).

**Section A: Issue tracker.**

> Explainer: The "issue tracker" is where issues live for this repo. Skills like `to-tickets`, `triage`, and `to-spec` read from and write to it. They need to know whether to call `gh issue create`, write a markdown file under `.scratch/`, or follow some other workflow you describe. Pick the place you actually track work for this repo.

Default posture: these skills were designed for GitHub. If a `git remote` points at GitHub, propose that. If a `git remote` points at GitLab (`gitlab.com` or a self-hosted host), propose GitLab. Otherwise (or if the user prefers), offer:

- **GitHub**: issues live in the repo's GitHub Issues (uses the `gh` CLI)
- **GitLab**: issues live in the repo's GitLab Issues (uses the [`glab`](https://gitlab.com/gitlab-org/cli) CLI)
- **Local markdown**: issues live as files under `.scratch/<feature>/` in this repo (good for solo projects or repos without a remote)
- **Other** (Jira, Linear, etc.): ask the user to describe the workflow in one paragraph; the skill will record it as freeform prose

Record the choice in `docs/agents/issue-tracker.md`. The GitHub and GitLab templates carry a "PRs as a request surface" flag, defaulted **off**. Leave it off: a user who wants external PRs in the triage queue can flip the flag in the file later.

A GitHub or GitLab tracker needs a reachable repo. When the user picks one and no `git remote` points at that host, get the repo URL from them and wire it up (`git init` if needed, `git remote add origin <url>`) before going further. Done when `gh repo view` / `glab repo view` prints the project from inside this directory; if it can't, stop and tell the user what's missing.

**Section B: Label vocabularies.** Skip this section entirely if neither `triage` nor `to-tickets` is installed (exploration told you), since an uninstalled skill needs no labels. `triage` needs both halves below; `to-tickets` on its own needs only the complexity half.

**B1, triage states** (only when `triage` is installed). Ask exactly one question:

> Do you want to keep the default triage labels? (recommended: **yes**)

The defaults are the five canonical roles, each label string equal to its name: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. On **yes**, write them as-is. Only if the user says no, usually because their tracker already uses other names (e.g. `bug:triage` for `needs-triage`), collect the overrides so `triage` applies existing labels instead of creating duplicates.

**B2, complexity.** These say how much model an issue needs, on two axes judged independently: `intelligence` (how much capability the change needs) and `reasoning` (how much has to be worked out before the code is right). Ask one question:

> Which model should each level dispatch to? (recommended: your frontier model for `ultra-high`, your flagship model for `high`, your balanced model for `medium`, your light model for `low`)

Write the seed template, then replace two things in it before showing the draft:

- **The `intelligence: high` anchors.** The template ships placeholders. Fill them from what this repo actually is: the rules its `CLAUDE.md` / `AGENTS.md` says nothing enforces, and any area where a wrong answer fails silently rather than red. Generic anchors make the label unusable, because every issue looks like it might qualify.
- **The dispatch table.** Use the models the user named, written as family names or aliases (`opus` or Gemini Neon, not a dated id) so a new release applies without an edit. Leave the labels themselves abstract, so swapping models later is a one-line edit to this file rather than a relabel of the open backlog.

**Section C: Domain docs.** Default to **single-context** (one `GLOSSARY.md` + `docs/adr/` at the repo root). This fits almost every repo; write it without asking.

Offer **multi-context** (a root `GLOSSARY-MAP.md` pointing to per-context `GLOSSARY.md` files) only when exploration found several bounded contexts. Then confirm which layout they want.

**Section D: UI changes.** Skip it when the repo has no user interface. Otherwise the gate applies, with no opt-out: the `ui-change` skill runs in every repo with a UI. Fill the seed template from what exploration found, and ask only for what it couldn't settle:

> Which doc should brief every design pass, and which file holds the tokens? (recommended: the ones exploration found)

When the repo has no design-system doc, record "none yet" and recommend writing one from the token source before the next UI change; until then, the existing screens are the brief. Fill the worked-examples table with two or three real changes from the repo's history, at least one that crosses and one that doesn't. Write the surface pattern for the CI job as an extended regex, in single quotes so YAML keeps its backslashes, matching the files that add a surface (route files, page components, composite components), from where the repo keeps them.

**Section E: Security and privacy review.** Runs in every repo, because `code-review` always runs both axes. Fill the seed template from what exploration found, and ask only for what it couldn't settle:

> Who decides when a change is correct but carries a security or privacy risk someone has to own? (recommended: **you**, for both)

The security owner decides about access, sign-in and protections. The privacy owner decides when a published privacy document would stop being true. The user can name one person for both, or nobody: record "not named", and those decisions go to the user in the conversation.

Have the privacy owner approve by reviewing the PR only when `CODEOWNERS` assigns them every published privacy document and the branch rules require that review. Otherwise they use the label. Write "none yet" for a kind of document the repo doesn't have, so the axes fall back on their checklists. Set the report to "Shown in the conversation only" when the repo is public, and to "Posted as a comment on the PR" otherwise. If no required check fails on `needs-owner-decision`, say so in the file and recommend adding one.

### 3. Confirm and edit

Show the user a draft of:

- The `## Agent skills` block to add to whichever of `CLAUDE.md` / `AGENTS.md` is being edited (see step 4 for selection rules)
- The contents of `docs/agents/issue-tracker.md`, `docs/agents/domain.md`, `docs/agents/triage-labels.md` (only when `triage` is installed), `docs/agents/complexity-labels.md` (only when `triage` or `to-tickets` is installed), `docs/agents/security-privacy.md`, and `docs/agents/ui-change.md` with its CI job (only when Section D ran)

Let them edit before writing.

### 4. Write

**Pick the file to edit:**

- If `CLAUDE.md` exists, edit it.
- Else if `AGENTS.md` exists, edit it.
- If neither exists, ask the user which one to create; don't pick for them.

Never create `AGENTS.md` when `CLAUDE.md` already exists (or vice versa); always edit the one that's already there.

If an `## Agent skills` block already exists in the chosen file, update its contents in-place rather than appending a duplicate. Don't overwrite user edits to the surrounding sections.

The block:

```markdown
## Agent skills

### Issue tracker

[one-line summary of where issues are tracked]. See `docs/agents/issue-tracker.md`.

### Triage labels

[one-line summary of the label vocabulary]. See `docs/agents/triage-labels.md`.

### Complexity labels

[one-line summary of the two axes]. See `docs/agents/complexity-labels.md`.

### Domain docs

[one-line summary of layout: "single-context" or "multi-context"]. See `docs/agents/domain.md`.

### UI changes

Every change that builds or reshapes a UI surface goes through the `ui-change` skill's design gate. See `docs/agents/ui-change.md`.

### Security and privacy review

[one-line summary: who the security and privacy owners are]. See `docs/agents/security-privacy.md`.
```

On GitLab, end the `### Issue tracker` summary with: "Write merge request (MR) descriptions with the `pr` skill."

Include the `### Triage labels` sub-block, and write `docs/agents/triage-labels.md`, only when `triage` is installed and B1 ran. Include the `### Complexity labels` sub-block, and write `docs/agents/complexity-labels.md`, only when B2 ran. Include the `### UI changes` sub-block, and write `docs/agents/ui-change.md`, only when Section D ran. Omit each sub-block and its file together.

When Section B ran on GitHub or GitLab, create each configured label the tracker lacks (`gh label create` / `glab label create`). When Section D ran on GitHub or GitLab, create `needs-design-validation` too, whatever Section B did: the label is the same string in every repo. On GitHub or GitLab, always create `needs-owner-decision`, also the same string in every repo. When Section D ran on GitHub, also write the CI job from [ui-change-gate.yml](./ui-change-gate.yml) to `.github/workflows/ui-change-gate.yml`, with the surface pattern filled in. When Section D ran, create the orphan `design-artifacts` branch if it doesn't exist (`git switch --orphan`, a README with the viewing command, push) and add the scratch folder to `.gitignore`.

Then write the docs files using the seed templates in this skill folder as a starting point:

- [issue-tracker-github.md](./issue-tracker-github.md): GitHub issue tracker
- [issue-tracker-gitlab.md](./issue-tracker-gitlab.md): GitLab issue tracker
- [issue-tracker-local.md](./issue-tracker-local.md): local-markdown issue tracker
- [triage-labels.md](./triage-labels.md): triage state label mapping (only if `triage` is installed)
- [complexity-labels.md](./complexity-labels.md): the two complexity axes, their anchors, and the dispatch table (only if `triage` or `to-tickets` is installed)
- [domain.md](./domain.md): domain doc consumer rules + layout
- [security-privacy.md](./security-privacy.md): the documents, owners and label behind the Security and Privacy axes
- [ui-change.md](./ui-change.md): the UI change gate's per-repo config (only if Section D ran)

For "other" issue trackers, write `docs/agents/issue-tracker.md` from scratch using the user's description.

### 5. Done

Tell the user the setup is complete. Mention they can edit `docs/agents/*.md` directly later; re-running this skill is only necessary if they want to switch issue trackers or restart from scratch.
