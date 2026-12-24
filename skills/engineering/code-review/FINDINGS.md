# Security and Privacy findings

How the Security and Privacy axes trace a change, what counts as a finding, and how each finding is marked. The axis's own checklist says what to look for.

## Trace the change

Most of these bugs are invisible in the changed lines. The diff shows one end of a path; the bug is at the other end, or on a parallel path nobody touched. Use the diff to find where to start, then read the repo.

1. **List what the change touches**: every entry point (route, page, job, webhook, command, agent tool), every permission rule, every kind of data read or written, and every place data goes out (response, log, message, file, vendor, model). Include what the diff **removes**: a deleted check, a moved line or a relaxed filter leaves no new code to look at.
2. **Follow each one both ways.** Up, through every caller, to who can trigger it and with what input. Down, to where the value or effect ends.
3. **Find its siblings**: every other route to the same data or action, and every other place that makes the same check. Where the rules differ, one of them is probably wrong; _What counts_ says when that is this change's finding.
4. **Find the copies**: every other place the same data is stored or derived. Whatever changes, hides or deletes the original has to reach them.
5. **Try the states the author didn't**: the actor's access was just removed, the setting is missing, the check throws, the request arrives twice, the job runs an hour later.

You are done when every line of the checklist has been put to every item from step 1, and each answer comes from code you opened.

## What counts

A finding has one sentence that says **who does what, and what they get or whose data is affected**: "A member of one workspace changes the id in the export URL and downloads another workspace's invoices." If you cannot write that sentence from code you read, drop the candidate.

Also drop:

- **What CI already checks.** Open the check first. One that skips this path, or that this change adds an exception to, does not cover it.
- **An attack that needs someone who already has admin access** to the thing attacked. An admin of one tenant has no admin access to another.
- **A problem this change has no part in.** A sibling the diff never touches is in scope when the change makes its gap matter: it adds or tightens a rule the sibling skips, adds data the sibling also returns, copies or relies on the sibling's weak rule, or claims to fix the class of problem the sibling still has. A gap that was there before, and is no wider and no more misleading after this change, is out.
- **General hardening advice** with no actor and no result.

The repo's documents win over the checklist. Where one endorses what the checklist would flag, there is no finding. A document this same change writes or edits does not count.

## Defect or owner decision

- A **defect** has a right answer: the code does something no owner would choose. It gets fixed, however severe or minor it is.
- An **owner decision** is a choice someone has to own, even when the code is correct. The code does what its author meant, and a reasonable owner could still say no.

A mistake that happens to touch one of the lists below is still a defect. A missing tenant filter shows people something new, and nobody needs to be asked about it.

**The security owner decides** when a change:

1. lets a person, role, tenant, outside system or agent see or do something they could not before by any route, including any new public route;
2. changes sign-in, sessions, tokens, or how the system decides who a person is;
3. weakens or removes a protection, or adds an exception to a guard;
4. puts personal data to a new use, or in a new system, that the published privacy documents already cover;
5. sets how long personal data is kept, or what survives a deletion, within what the published privacy documents promise;
6. ships with a known security or privacy defect unfixed.

**The privacy owner decides** when a change would make a published privacy document untrue: a new vendor, a new kind of data sent to an existing one, a kind of personal data or a use the documents do not describe, or a score about a person. A business label on a known person, such as their role in a deal, is not a new kind of data, and weighting a company's score by it is not a score about a person. If the document is right and the code strays from it by mistake, that is a defect in the code.

**Nobody decides** when a retention table, an ADR, a policy or the owner's recorded approval already answers the question. That is no finding. Two things do not count as an answer: a ticket that asks for the behaviour, because it says what to build and not that the risk was accepted, and a document this same change writes or edits.

## The way out

Every owner decision comes with a **way out**: a change to this diff that reaches the same goal so that nobody has to decide. Send fewer fields, reuse the permission that already exists, keep the data for a period already approved, compute the value without storing it.

A way out removes the exposure. A feature gate, a split PR, a follow-up ticket or a comment only postpones it, so none of them is a way out. When there is none, say so and why.

## Report

Worst first, one entry per finding. When the same cause shows up in several places, write one entry that lists them.

```markdown
- **Defect**: <who does what, and what they get or whose data is affected>.
  - Where: `file:line`, then the steps that lead there, including the files outside the diff
  - Fix: <the smallest change that closes it>
  - Guard: <the test, lint rule or type that would have caught it; leave the line out when none could>

- **Owner decision (security owner)** or **Owner decision (privacy owner)**: <who does what, and what they get or whose data is affected>.
  - Where: as above
  - Question: <the choice, in words the owner can answer without reading the diff>
  - Way out: <the change that avoids the decision, and what it gives up>
  - Document: <privacy owner only: the file, the sentence that stops being true, and its replacement>
```

A Guard covers the whole class where it can: every route has a permission rule, every table with a person's data is in the deletion job.

The report holds these entries and nothing else. With no findings, it is one line: `Nothing to report. Traced: <the entry points and data you followed>.`
