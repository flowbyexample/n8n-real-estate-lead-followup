# Test proof

n8n 1.123.112, self-hosted, 2026-12-24. Fictional data only. Nothing was sent (dry run).

## Run 1: approval list empty
```
status: success | error: None
Start test [out0]: [(None, None)]
Incoming leads (fictional) [out0]: [('lead-001', None), ('lead-002', None), ('lead-003', None), ('lead-004', None), ('lead-005', None), ('lead-006', None), ('lead-008', None), ('lead-009', None), ('lead-007', None)]
Validate and dedupe [out0]: [('lead-001', 'new'), ('lead-002', 'new'), ('lead-003', 'duplicate'), ('lead-004', 'missing_info'), ('lead-005', 'missing_info'), ('lead-006', 'duplicate'), ('lead-008', 'new'), ('lead-009', 'new'), ('lead-007', 'error')]
Route by status [out0]: [('lead-001', 'new'), ('lead-002', 'new'), ('lead-008', 'new'), ('lead-009', 'new')]
Route by status [out1]: [('lead-004', 'missing_info'), ('lead-005', 'missing_info')]
Route by status [out2]: [('lead-003', 'duplicate'), ('lead-006', 'duplicate')]
Route by status [out3]: [('lead-007', 'error')]
Draft reply [out0]: [('lead-001', 'new'), ('lead-002', 'new'), ('lead-008', 'new'), ('lead-009', 'new')]
Human approval [out0]: [('lead-001', 'new'), ('lead-002', 'new'), ('lead-008', 'new'), ('lead-009', 'new')]
Approved? [out1]: [('lead-001', 'new'), ('lead-002', 'new'), ('lead-008', 'new'), ('lead-009', 'new')]
Waiting for approval [out0]: [('lead-001', 'Waiting for approval'), ('lead-002', 'Waiting for approval'), ('lead-008', 'Waiting for approval'), ('lead-009', 'Waiting for approval')]
Task: complete lead [out0]: [('lead-004', 'Complete missing: email (phone only: call back)'), ('lead-005', 'Complete missing: valid email')]
Skip duplicate [out0]: [('lead-003', 'Duplicate of lead-001'), ('lead-006', 'Duplicate of lead-009 (corrected version)')]
Needs manual review [out0]: [('lead-007', None)]
```

## Run 2: approval list = ['lead-002']
```
status: success | error: None
Start test [out0]: [(None, None)]
Incoming leads (fictional) [out0]: [('lead-001', None), ('lead-002', None), ('lead-003', None), ('lead-004', None), ('lead-005', None), ('lead-006', None), ('lead-008', None), ('lead-009', None), ('lead-007', None)]
Validate and dedupe [out0]: [('lead-001', 'new'), ('lead-002', 'new'), ('lead-003', 'duplicate'), ('lead-004', 'missing_info'), ('lead-005', 'missing_info'), ('lead-006', 'duplicate'), ('lead-008', 'new'), ('lead-009', 'new'), ('lead-007', 'error')]
Route by status [out0]: [('lead-001', 'new'), ('lead-002', 'new'), ('lead-008', 'new'), ('lead-009', 'new')]
Route by status [out1]: [('lead-004', 'missing_info'), ('lead-005', 'missing_info')]
Route by status [out2]: [('lead-003', 'duplicate'), ('lead-006', 'duplicate')]
Route by status [out3]: [('lead-007', 'error')]
Draft reply [out0]: [('lead-001', 'new'), ('lead-002', 'new'), ('lead-008', 'new'), ('lead-009', 'new')]
Human approval [out0]: [('lead-001', 'new'), ('lead-002', 'new'), ('lead-008', 'new'), ('lead-009', 'new')]
Approved? [out0]: [('lead-002', 'new')]
Approved? [out1]: [('lead-001', 'new'), ('lead-008', 'new'), ('lead-009', 'new')]
Outbox (dry run, not sent) [out0]: [('lead-002', 'DRY RUN - not sent')]
Waiting for approval [out0]: [('lead-001', 'Waiting for approval'), ('lead-008', 'Waiting for approval'), ('lead-009', 'Waiting for approval')]
Task: complete lead [out0]: [('lead-004', 'Complete missing: email (phone only: call back)'), ('lead-005', 'Complete missing: valid email')]
Skip duplicate [out0]: [('lead-003', 'Duplicate of lead-001'), ('lead-006', 'Duplicate of lead-009 (corrected version)')]
Needs manual review [out0]: [('lead-007', None)]
```
