# v1.0.0: first public demo

Free n8n demo workflow for real estate lead follow-up.

- Catches repeat inquiries (same contact + same property) and keeps different properties as separate leads.
- Replaces an incomplete inquiry with its corrected re-send.
- Turns missing info into agent tasks and sends malformed data to manual review.
- Drafts replies that only reach a dry-run outbox after human approval. Nothing is sent.

Demo, not production-ready: batch-only dedupe, manual approval list, no email node. Tested on n8n 1.123.112 (self-hosted). Fictional test data only.

**Asset:** `lead-followup-workflow.json`. Import it via Workflow menu → Import from File.
