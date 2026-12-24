# Security and privacy review

`code-review` reads every change on a Security and a Privacy axis, each with a built-in checklist. This file holds what those axes need to know about this repo. The documents named here win over the checklists.

## Security axis reads

- `<path>`: `<what it settles, e.g. the permission model, the security policy, the threat model>`

## Privacy axis reads

- `<path>`: `<what it settles, e.g. the data protection policy, the retention table, the vendor list>`

## Published privacy documents

What people outside have been told. A change that would make one of these untrue updates it in the same PR and goes to the privacy owner.

- `<path or URL>`: `<e.g. the privacy policy, the public vendor list>`

## Owners

| Owner | Who | Approves by |
| ----- | --- | ----------- |
| Security owner | `<name and login, or "not named">` | commenting on the PR and removing `needs-owner-decision` |
| Privacy owner | `<name and login, or "not named">` | `<reviewing the PR, where a required code owner rule covers every document above; otherwise commenting on the PR and removing the label>` |

One person can be both. A decision whose owner is not named goes to the user in the conversation.

## The label

`needs-owner-decision` goes on a PR that waits on an owner who approves by removing it (see Owners). An owner who approves by reviewing the PR gets a review request and no label. The label is the same string in every repo. Only a human removes it.

**What stops the merge:** `<the required check that fails while the label is on, or "nothing automatic: the PR stays in draft">`

## The report

`<"Posted as a comment on the PR", or "Shown in the conversation only">`

Choose the conversation when the repo is public, so that an unfixed security finding is not published.

## What CI already checks

The axes skip what these checks fail on.

- `<check or test path>`: `<what it holds, e.g. every route has a permission rule>`

## Already decided

Choices the repo has made that a reviewer would otherwise raise again.

| Choice | Answer | Recorded in |
| ------ | ------ | ----------- |
| `<e.g. how long audit records are kept>` | `<answer>` | `<path>` |
