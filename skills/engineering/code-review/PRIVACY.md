# Privacy checklist

Put each line to everything the change touches. **Personal data** is anything about a person who can be identified, directly or by joining it with something else held: names and emails, but also ids, IP addresses, free text, images, behaviour, and anything inferred about them. It covers people who never signed up, such as contacts and people named in an upload.

**What personal data is new**

- List each new field, file, event property, prompt input and derived value that is about a person. Free-text and JSON fields hold whatever people put in them.
- Call out sensitive kinds (health, beliefs, biometrics, finances, children) and any score or prediction about a person. A business label on a known person, such as their role in a deal, is neither, even when it weights a company's score.

**Whether the use is one we described**

- For data already held, name the purpose it was collected for and the purpose this change gives it. Matching people, ranking them, building prompts, training, marketing and showing it to a new audience are each a use.
- Find the consent, opt-out or preference that governs this data on the existing paths, and check that the new path obeys it.

**Whether less would do**

- Compare the fields fetched, stored and sent with the fields used. A whole record passed where an id or one field would do is the common case.
- Ask whether an aggregate, a shorter period or a reference to the original would serve in place of another copy.
- Where data is called anonymous, look for what still points back to the person: a stable id, a hash of an email, a rare combination of fields.

**Who receives it**

- Open each outbound call and read the real payload: vendors, models, webhooks, emails, exports, other tenants, staff tools. Include what an SDK adds or captures by default.
- Check that masking or redaction the repo applies on similar calls is applied on this one, to every field.

**How long it is kept**

- For each new place data rests, name what removes it and when the clock starts. Open the retention job and confirm that this table, bucket, key or queue is in it. "Until deleted" is a retention choice.
- Include the short-lived places: caches, temporary files, failed-job payloads, logs, and the vendor's own copy.

**Whether deletion reaches every copy**

- Start from the repo's own delete, anonymise and export-my-data paths and check that each new copy is on them: columns, JSON, files and their derived versions, caches, search indexes, embeddings, analytics, vendors.
- Check that deleted means gone from every reader, including lists, exports and jobs that skip the deleted filter.
- Look for data that comes back: a retry, a sync, an import or a job already running that writes the person again after the deletion.
- Read what happens when a deletion fails halfway, and whether anyone is told it succeeded.

**What reaches logs and analytics**

- Read each log line, event, trace and error report on the path for names, emails, message text, prompts and URLs with personal data in them. Follow what error handlers attach by default.

**Whether a vendor is classified correctly**

- For each vendor the change adds or sends more to, find where the repo lists it. If it is listed as receiving no personal data, check that against the payload you read.

**Whether each published document is still true**

- Open every published privacy document and compare it with the change claim by claim: kinds of data, uses, recipients, locations, retention, deletion, masking, people's rights. Quote the sentence that stops being true.
