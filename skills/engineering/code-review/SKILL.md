---
name: code-review
description: "Review the changes since a fixed point (commit, branch, tag, or merge-base) along four axes: Standards (does the code follow this repo's documented coding standards?), Spec (does the code match what the originating issue/spec asked for?), Security (who can now reach or do what?) and Privacy (what happens to personal data?). Runs the four reviews in parallel sub-agents and reports them side by side. Use when the user wants to review a branch, a PR, work-in-progress changes, or asks to \"review since X\"."
---

Four-axis review of the changes since a fixed point the user supplies:

- **Standards**: does the code conform to this repo's documented coding standards?
- **Spec**: does the code faithfully implement the originating issue / spec?
- **Security**: does the change let someone reach, do or learn something they should not?
- **Privacy**: does the change treat personal data the way people were told it would be?

The axes run as **parallel sub-agents** so they don't pollute each other's context, then this skill aggregates their findings. Start every sub-agent with a fresh context window.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

## Process

### 1. Pin the fixed point

Whatever the user said is the fixed point (a commit SHA, branch name, tag, `main`, `HEAD~5`, etc.). If they didn't specify one, ask for it.

The diff is `git diff --merge-base <fixed-point>` plus the untracked files (`git ls-files --others --exclude-standard`). List the commits with `git log <fixed-point>..HEAD --oneline`.

Before going further, confirm the fixed point resolves (`git rev-parse <fixed-point>`) and the diff is non-empty. A bad ref or empty diff should fail here, not inside four parallel sub-agents.

### 2. Identify the spec source

Look for the originating spec, in this order:

1. Issue references in the commit messages (`#123`, `Closes #45`, GitLab `!67`, etc.), fetched via the workflow in the tracker doc.
2. A path the user passed as an argument.
3. A spec file under `docs/`, `specs/`, or `.scratch/` matching the branch name or feature.
4. If nothing is found, ask the user where the spec is. If they say there isn't one, the **Spec** sub-agent will skip and report "no spec available".

### 3. Identify the standards sources

Search the repo for every file that documents how code should be written. When `CODING_STANDARDS.md` or `CONTRIBUTING.md` exists, it must be on the list.

On top of whatever the repo documents, the Standards axis always carries the **smell baseline** below: a fixed set of Fowler code smells (_Refactoring_, ch.3) that applies even when a repo documents nothing. Two rules bind it:

- **The repo overrides.** A documented repo standard always wins; where it endorses something the baseline would flag, suppress the smell.
- **Always a judgement call.** Each smell is a labelled heuristic ("possible Feature Envy"), never a hard violation. Like any standard here, skip anything tooling already enforces.

Each smell reads *what it is* → *how to fix*; match it against the diff:

- **Mysterious Name**: a function, variable, or type whose name doesn't reveal what it does or holds. → rename it; if no honest name comes, the design's murky.
- **Duplicated Code**: the same logic shape appears in more than one hunk or file in the change. → extract the shared shape, call it from both.
- **Feature Envy**: a method that reaches into another object's data more than its own. → move the method onto the data it envies.
- **Data Clumps**: the same few fields or params keep travelling together (a type wanting to be born). → bundle them into one type, pass that.
- **Primitive Obsession**: a primitive or string standing in for a domain concept that deserves its own type. → give the concept its own small type.
- **Repeated Switches**: the same `switch`/`if`-cascade on the same type recurs across the change. → replace with polymorphism, or one map both sites share.
- **Shotgun Surgery**: one logical change forces scattered edits across many files in the diff. → gather what changes together into one module.
- **Divergent Change**: one file or module is edited for several unrelated reasons. → split so each module changes for one reason.
- **Speculative Generality**: abstraction, parameters, or hooks added for needs the spec doesn't have. → delete it; inline back until a real need shows.
- **Message Chains**: long `a.b().c().d()` navigation the caller shouldn't depend on. → hide the walk behind one method on the first object.
- **Middle Man**: a class or function that mostly just delegates onward. → cut it, call the real target direct.
- **Refused Bequest**: a subclass or implementer that ignores or overrides most of what it inherits. → drop the inheritance, use composition.

### 4. Identify the security and privacy sources

Read `docs/agents/security-privacy.md`. It names the documents each axis reads, the published privacy documents, the owners, what CI already checks and what is already decided.

If it doesn't exist, the axes still run. Search the repo for what it would have named: security and data protection policies, a privacy policy, a retention table, a vendor list, ADRs and the CI checks. Mention once, after the reports, that `/setup-matt-pocock-skills` writes the file.

### 5. Spawn the four sub-agents in parallel

Issue the four sub-agent calls together, in the foreground, and aggregate the reports they return.

**Standards sub-agent prompt** should include:

- Both diff commands and the commit list.
- The list of standards-source files you found in step 3, **plus the smell baseline from step 3** pasted in full (the sub-agent has no other access to it).
- The brief: "Report, per file/hunk where relevant, (a) every place the diff violates a documented standard: cite the standard (file + the rule); and (b) any baseline smell you spot: name it and quote the hunk. Distinguish hard violations from judgement calls: documented-standard breaches can be hard, but baseline smells are always judgement calls, and a documented repo standard overrides the baseline. Skip anything tooling enforces."

**Spec sub-agent prompt** should include:

- Both diff commands and the commit list.
- The path or fetched contents of the spec.
- The brief: "Report: (a) requirements the spec asked for that are missing or partial; (b) behaviour in the diff that wasn't asked for (scope creep); (c) requirements that look implemented but where the implementation looks wrong; (d) if the diff builds or reshapes a user interface past the `ui-change` threshold, whether the ticket or PR links a human's approval or waiver, and whether the build departs from the approved artifact. A crossing change with neither approval nor waiver is a hard finding. Quote the spec line for each finding."
- The `ui-change` threshold, when the diff touches UI files: call the Skill tool with "ui-change" and paste its § 1 into the prompt.

**Security sub-agent prompt** and **Privacy sub-agent prompt** should each include:

- Both diff commands and the commit list.
- The full text of [FINDINGS.md](FINDINGS.md), then of the axis's own checklist: [SECURITY.md](SECURITY.md) or [PRIVACY.md](PRIVACY.md). Paste them; the sub-agent has no other access to them.
- The path of the config file and of the documents from step 4 for that axis, with the published privacy documents in both prompts.
- Any owner's approval already recorded on the PR, quoted.
- The brief: "Review this change on the <Security | Privacy> axis only. Trace each thing it touches through the repo, beyond the changed lines, and put every line of the checklist to it. Report in the format given, with each finding marked as a defect or an owner decision."

If the spec is missing, skip the Spec sub-agent and note this in the final report.

### 6. Aggregate

Present the four reports under `## Standards`, `## Spec`, `## Security` and `## Privacy` headings, in that order, verbatim or lightly cleaned. Do **not** merge or rerank findings, because the axes are deliberately separate (see _Why four axes_). A problem two axes both found stays in both.

Drop a Security or Privacy finding that has no "who does what, and what they get or whose data is affected" sentence.

End with a one-line summary: total findings per axis, and the worst issue _within each axis_ (if any). Don't pick a single winner across axes: that's the reranking the separation exists to prevent.

If the config says the report is posted and a PR is open, post it once, as a comment on the PR. Otherwise, or with no config, it stays in the conversation. This step is the only one that posts it: a skill that called this one does not post it again.

### 7. Act on the Security and Privacy findings

This step is for an agent that owns the change or its merge. If you were only asked for a review, stop at the report.

- **Defect** → fix it, with the smallest change that closes it. Add the guard it proposes when it fits this change, and otherwise name it in your report. Leaving one unfixed is itself an owner decision.
- **Owner decision, and the acceptance criteria still hold with the way out** → take the way out, and say so in the PR or the conversation. With no ticket, what the user asked for stands in for the criteria. Check the way out against [FINDINGS.md](FINDINGS.md) first: a feature gate or a split PR is not one.
- **Any other owner decision** → it is **open**, and the change waits. Keep the PR in draft, and put one already marked ready back in draft. Then:
  1. If a published privacy document would stop being true, update it in the same PR, so the owner approves exact words. If it lives outside the repo, put the new wording in the question.
  2. Comment the question on the PR, addressed to its owner: who is affected and how, the way out and what it would give up, and your recommendation. Where the config keeps the report in the conversation, the comment says only that a decision is waiting, and the question goes to the user there.
  3. Apply `needs-owner-decision`. Where the config has the privacy owner approve by reviewing the PR, request that review instead of applying the label, because a draft does not request it by itself.

The owner answers by commenting and removing the label, or by approving the PR where the config says so. The PR can leave draft once every owner decision is answered. Only a human removes the label; an agent never does, even after an approval.

**With no config file, no named owner or no PR**, put the question to the user in the conversation **instead of** steps 2 and 3: no comment, no label (it may not exist in this repo). The change waits for the answer all the same, so an open PR stays in draft or goes back to it, and a PR opened before the answer opens as a draft. A subagent reports the question to the agent that dispatched it.

## Why four axes

A change can pass one axis and fail another:

- Code that follows every standard but implements the wrong thing → **Standards pass, Spec fail.**
- Code that does exactly what the issue asked but breaks the project's conventions → **Spec pass, Standards fail.**
- Code that is clean and does what was asked, but whose permission rule lets in the wrong people → **Standards and Spec pass, Security fail.**
- Code nobody can attack that keeps a copy of personal data no deletion reaches → **Security pass, Privacy fail.**

Reporting them separately stops one axis from masking another.
