---
"mattpocock-skills": minor
---

`code-review` now reviews on four axes: Standards, Spec, **Security** and **Privacy**. The two new axes run every time, each in its own fresh sub-agent, and carry a short built-in checklist that the repo's own documents override. They follow the change through the code around it, because most of these bugs are outside the changed lines. A finding has to say who does what, and what they get or whose data is affected. A clean change costs one line per axis.

Each finding is a **defect**, which the agent fixes, or an **owner decision**, a choice someone has to own even when the code is correct. An owner decision comes with a way out. The agent takes it when the acceptance criteria still hold. Otherwise the PR stays in draft under the new `needs-owner-decision` label, which only a human removes. A privacy owner who approves by reviewing the PR gets a review request instead of the label. A feature gate or a split PR is never a way out.

`implement` and `implement-spec` keep the PR in draft while an owner decision is open, and the proxy in `implement-spec` never answers one. The review's report is posted on the PR only when the repo's config says so, so `implement-spec` no longer posts it by itself.

`setup-matt-pocock-skills` gains a security and privacy section: it writes `docs/agents/security-privacy.md` (the documents each axis reads, the published privacy documents, the owners, whether the report is posted) and creates the label. Without that file the axes run on the checklists, and an owner decision goes to you in the conversation.
