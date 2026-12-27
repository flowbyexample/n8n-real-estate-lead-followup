# Optional: log approved drafts to Google Sheets

The main template (`lead-followup-workflow.json`) needs no accounts and stays the tested default. This variant adds one destination: a row in a Google Sheet for each **approved** draft. It sends no email.

## What it adds

After **Outbox (dry run, not sent)**:

1. **Format log row** (Code): one row per approved draft.
2. **Log to Google Sheets** (append). It ships **disabled**, with no credential and the placeholder `YOUR_SPREADSHEET_ID`.
3. **Sheets log failed** (Code): runs only if the append fails. It shows the error and what to check. Nothing is retried automatically.

## Sheet layout

Make a tab named `Approved leads` with this header row:

| logged_at | lead_id | to | subject | status | workflow_execution |
|---|---|---|---|---|---|

`status` is always `approved_draft_not_sent`.

## Turn it on

1. Add your own Google Sheets credential in n8n.
2. Open **Log to Google Sheets**, pick the credential, replace `YOUR_SPREADSHEET_ID` and enable the node.
3. Approve a test ID in **Settings** and run. Check the new row in the sheet.

Never commit a real spreadsheet ID or credential to a public copy of this JSON.

## Tested

On n8n 1.123.112 and 2.50.20 with the Sheets node disabled (no account), `approved_ids = ["lead-002"]`: one row was built for lead-002 and passed through, every other route was unchanged. **Not tested:** a real append and the error branch, because they need a Google account.
