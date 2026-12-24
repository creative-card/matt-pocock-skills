# Security checklist

Put each line to everything the change touches. The code that answers it is often outside the diff.

**Who can reach or do something they could not before**

- For each entry point added or changed, name who can call it, from the server's own check. A hidden button or a client-side redirect protects nothing.
- For each id or reference that comes from the caller, including ids nested in a body, a filter or a bulk list, find where the record is loaded and whether that load is limited to what this caller owns.
- Compare the other doors to the same record: list, detail, search, export, count, file URL, share link, live update, background job, agent tool. The loosest one is the real rule.
- Read what is returned, not what is displayed: extra fields, nested records, and errors that confirm something exists.

**Whether the permission rule is the right one**

- A check can be correct code and the wrong rule. Say in words who it lets in, then compare that with the repo's documents and with how similar actions are guarded. Reading, changing, approving, exporting and deleting often need different rules.
- Look for a person raising their own access: granting a role above their own, approving their own request, or setting an owner, role, tenant, price or status field the server should set.
- Check that the rule runs before the effect, on the same record the effect uses, and again when delayed work finally runs.
- Read the default. An unknown role, an empty list, a missing setting or an error inside the check should refuse.

**What input is trusted**

- Follow each outside value to where it is used: query, shell, file path, outbound URL, redirect, template, parser. Outside values include headers, file names, webhook bodies, stored text a user wrote, vendor responses and model output.
- Check that the value validated is the value used. Decoding, normalising, following a redirect or resolving a name again after the check undoes it.
- For a message from another system, find what proves who sent it and what stops it being replayed.
- For anything a stranger can trigger, find the limit on size, rate and cost.

**How sessions and tokens are issued and ended**

- For each session, key, invitation, reset link or share link: who can obtain it, what it opens, when it expires, and whether a one-time token still works twice when used at the same moment.
- List the events that should end access: sign-out, password change, role change, removal from a team, account closure. For each, check that every credential already issued stops working, including cached ones.
- Where an outside identity is matched to an account, check that the matching attribute was verified and cannot be chosen by the person signing in.

**What untrusted content can run or instruct**

- Find where content written by someone else is rendered or served: HTML, markdown, SVG, uploads, link targets. Ask whose session it runs in.
- Find text from outside that reaches a model's prompt, then list the tools and data that model holds. Assume the text gives the orders. Tools should take the user and tenant from the session and never from the model's arguments, and the model's output should not be able to carry data out through a link, image or message.

**What secrets or data reach logs**

- Follow secrets, tokens and private content into logs, error reports, traces, analytics, URLs, client bundles, build output and test fixtures. Whole request, response, config or error objects are the usual carriers.

**What record a privileged act leaves**

- For a role change, impersonation, export, deletion, approval or settings change, find the record of who did it, to what, when and for whom. Check the same act through a job, script or agent, and whether the act can succeed while the record fails.

**What protection the change takes away**

- Read every removed or loosened check, header, limit, allow-list entry, test and CI permission. Say what it was stopping and what stops that now.
