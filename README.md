# n8n Real Estate Lead Follow-Up (demo template)

A free n8n demo workflow that checks incoming property inquiries, catches repeat inquiries, turns incomplete ones into tasks, and drafts replies that wait for human approval. **It does not send anything.**

> **Demo, not production-ready.** Read "Limits" and "Before live use" first.

## What it does

The workflow has sticky notes on the canvas explaining each section.


1. **Incoming leads (fictional)**: 9 sample inquiries, built in so you can test right away.
2. **Validate and dedupe**: normalises email and phone, checks required fields, catches malformed data.
3. **Route by status**:
   - **New lead**: a reply is drafted.
   - **Missing info**: becomes a task for the agent (for example "phone only: call back").
   - **Duplicate**: skipped. Same contact + same property counts as a duplicate. Same contact + a different property counts as a new lead. An incomplete inquiry that is later re-sent complete is replaced by the complete one.
   - **Needs review**: malformed data (for example a broken web form) goes to manual review.
4. **Human approval**: an agent lists the approved lead IDs in the **Settings** node (`approved_ids`).
5. **Outbox (dry run, not sent)**: approved drafts end up here with `sent: false`. Everything else waits.

## Optional: Google Sheets log

See `optional/SHEETS-OPTION.md`. The main template needs no accounts.

## How to try it

1. In n8n: **Workflow menu → Import from File** → choose `lead-followup-workflow.json`.
2. Click **Execute workflow**. With the default empty approval list, nothing reaches the outbox.
3. Open **Settings**, set `approved_ids` to `["lead-002"]` and run again. Only lead-002 reaches the dry-run outbox.

Expected results are in `TEST-PROOF.md`.

## Limits

- **Duplicates are only detected within one run (batch)**, not across runs. Cross-run dedupe needs persistent storage (for example a database or spreadsheet).
- **Approval is a manual list of lead IDs** in the Settings node. It is not a live approval system.
- **There is no email node.** The outbox is a dry run.
- **Tested on n8n 1.123.112 and 2.50.20 (self-hosted, fresh instances).** Not tested on n8n Cloud.
- The workflow uses Code nodes (JavaScript), so it is not "no-code".

## Before live use

- Replace the sample-data node with your own trigger (web form, CRM or email inbox).
- Add persistent storage for cross-run dedupe.
- Replace the approval list with a real approval step (for example a form or a chat button).
- Add your email node after the approval gate, and test with your own test addresses first.
- Check privacy rules (GDPR/AVG) for storing and processing inquiry data.

## Test data

All data is fictional. Emails use `example.com`, a reserved domain. Phone numbers use the UK range 07700 900000–900999, which Ofcom keeps for drama and never allocates ([Ofcom](https://www.ofcom.org.uk/phones-and-broadband/phone-numbers/numbers-for-drama)).

## Licence

Licensed under the [MIT License](LICENSE).
