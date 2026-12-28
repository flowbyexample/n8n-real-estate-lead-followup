# Real Estate Lead Follow-Up

**An n8n demo by Flow by Example — built to validate, deduplicate and route incoming property inquiries before a human approves a reply.**

[Download workflow JSON](lead-followup-workflow.json) · [Test evidence](TEST-PROOF.md) · [Release notes](RELEASE-NOTES.md)

> **Status: tested demo, not production-ready.** Fictional data only. No emails are sent, and no credentials are required for the main demo.

## See the workflow

```mermaid
flowchart TD
    A["9 fictional property inquiries"] --> B["Normalize and validate"]
    B --> C["Detect duplicates within this run"]
    C --> D{"Route by status"}
    D -->|New| E["Draft a reply"]
    D -->|Missing info| F["Create a follow-up task"]
    D -->|Duplicate| G["Skip repeat inquiry"]
    D -->|Invalid| H["Manual review"]
    E --> I{"Approved lead ID?"}
    I -->|Yes| J["Dry-run outbox"]
    I -->|No| K["Wait for approval"]
```

*Logical diagram of the demo workflow, not a screenshot or live customer integration.*

## What it demonstrates

| Capability | Demonstrated behaviour |
| --- | --- |
| Data validation | Normalises email and phone; checks required fields and malformed input |
| Duplicate detection | Matches contact and property within a batch; keeps a corrected complete inquiry |
| Exception routing | Separates missing information, repeated inquiries and invalid data |
| Human control | Routes only approved lead IDs to the simulated outbox |
| Handover | Importable JSON, annotated workflow, reproducible instructions and recorded test output |

## Evidence

The [test proof](TEST-PROOF.md) records four successful dry-run executions on two fresh self-hosted n8n versions (1.123.112 and 2.50.20), dated 27 December 2026.

| Expected routing of nine fictional inquiries | Recorded outcome |
| --- | ---: |
| New leads | 4 |
| Missing information | 2 |
| Duplicates | 2 |
| Invalid data requiring review | 1 |

Without approved IDs, nothing reaches the outbox. With only `lead-002` approved, one item reaches the simulated outbox and is **not sent**. Review the recorded output for both versions; n8n Cloud has not been tested.

## Try it yourself

1. Download [lead-followup-workflow.json](lead-followup-workflow.json).
2. In n8n: **Workflow menu → Import from File**, then choose the file.
3. Select **Execute workflow**. With the default empty approval list, nothing reaches the outbox.
4. In the **Settings** node, set `approved_ids` to `["lead-002"]` and run again. Only that inquiry reaches the dry-run outbox.

Optional: [Google Sheets logging instructions](optional/SHEETS-OPTION.md). The main demo does not need external accounts.

## What this demo does not do

- It is not a live CRM, email or web form integration.
- Duplicates are only detected within one execution, not across runs.
- Approval uses a manual list of IDs, not a live approval interface.
- The outbox is simulated, with `sent: false`; there is no email-sending node.
- The workflow uses JavaScript Code nodes; it is not entirely no-code.

## Before live use

Replace the sample-data node with the intended trigger, add persistent deduplication storage, implement a real approval mechanism, add and safely test the sending integration, and review privacy and data retention requirements. Integration-specific testing and acceptance criteria must be agreed before deployment.

## Work with Flow by Example

We are a new Netherlands-based, AI-assisted n8n project focused on small, clearly scoped workflow audits, repairs and implementations for automation agencies. This repository is a technical demo, not a client case study.

Interested in a white-label pilot? Email **[flowbyexample@gmail.com](mailto:flowbyexample@gmail.com)** with a brief description of one workflow, the expected outcome and a sanitized example of the problem. We work asynchronously in writing and agree scope, access, price and test criteria before starting.

Please do not send passwords, API keys or personal customer data.

## Test data and licence

All data is fictional. Emails use `example.com`, a reserved domain. Phone numbers use the UK range 07700 900000–900999, reserved by [Ofcom](https://www.ofcom.org.uk/phones-and-broadband/phone-numbers/numbers-for-drama).

The demo is released under the [MIT License](LICENSE).
