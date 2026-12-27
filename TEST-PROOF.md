# Test proof

Template v1.1 (sticky notes + Settings node). Same JSON tested in fresh self-hosted n8n 1.123.112 and 2.50.20 on 2026-12-27. Fictional data only. Nothing was sent (dry run).

## n8n 1.123.112, approved_ids = []
```
status: success | error: None
Settings [out0]: [(None, None)]
Validate and dedupe [out0]: [('lead-001', 'new'), ('lead-002', 'new'), ('lead-003', 'duplicate'), ('lead-004', 'missing_info'), ('lead-005', 'missing_info'), ('lead-006', 'duplicate'), ('lead-008', 'new'), ('lead-009', 'new'), ('lead-007', 'error')]
Route by status [out0]: [('lead-001', 'new'), ('lead-002', 'new'), ('lead-008', 'new'), ('lead-009', 'new')]
Route by status [out1]: [('lead-004', 'missing_info'), ('lead-005', 'missing_info')]
Route by status [out2]: [('lead-003', 'duplicate'), ('lead-006', 'duplicate')]
Route by status [out3]: [('lead-007', 'error')]
Waiting for approval [out0]: [('lead-001', 'Waiting for approval'), ('lead-002', 'Waiting for approval'), ('lead-008', 'Waiting for approval'), ('lead-009', 'Waiting for approval')]
Task: complete lead [out0]: [('lead-004', 'Complete missing: email (phone only: call back)'), ('lead-005', 'Complete missing: valid email')]
Skip duplicate [out0]: [('lead-003', 'Duplicate of lead-001'), ('lead-006', 'Duplicate of lead-009 (corrected version)')]
Needs manual review [out0]: [('lead-007', None)]
```

## n8n 2.50.20, approved_ids = []
```
status: success | error: None
Settings [out0]: [(None, None)]
Validate and dedupe [out0]: [('lead-001', 'new'), ('lead-002', 'new'), ('lead-003', 'duplicate'), ('lead-004', 'missing_info'), ('lead-005', 'missing_info'), ('lead-006', 'duplicate'), ('lead-008', 'new'), ('lead-009', 'new'), ('lead-007', 'error')]
Route by status [out0]: [('lead-001', 'new'), ('lead-002', 'new'), ('lead-008', 'new'), ('lead-009', 'new')]
Route by status [out1]: [('lead-004', 'missing_info'), ('lead-005', 'missing_info')]
Route by status [out2]: [('lead-003', 'duplicate'), ('lead-006', 'duplicate')]
Route by status [out3]: [('lead-007', 'error')]
Waiting for approval [out0]: [('lead-001', 'Waiting for approval'), ('lead-002', 'Waiting for approval'), ('lead-008', 'Waiting for approval'), ('lead-009', 'Waiting for approval')]
Task: complete lead [out0]: [('lead-004', 'Complete missing: email (phone only: call back)'), ('lead-005', 'Complete missing: valid email')]
Skip duplicate [out0]: [('lead-003', 'Duplicate of lead-001'), ('lead-006', 'Duplicate of lead-009 (corrected version)')]
Needs manual review [out0]: [('lead-007', None)]
```

## n8n 1.123.112, approved_ids = [lead-002]
```
status: success | error: None
Settings [out0]: [(None, None)]
Validate and dedupe [out0]: [('lead-001', 'new'), ('lead-002', 'new'), ('lead-003', 'duplicate'), ('lead-004', 'missing_info'), ('lead-005', 'missing_info'), ('lead-006', 'duplicate'), ('lead-008', 'new'), ('lead-009', 'new'), ('lead-007', 'error')]
Route by status [out0]: [('lead-001', 'new'), ('lead-002', 'new'), ('lead-008', 'new'), ('lead-009', 'new')]
Route by status [out1]: [('lead-004', 'missing_info'), ('lead-005', 'missing_info')]
Route by status [out2]: [('lead-003', 'duplicate'), ('lead-006', 'duplicate')]
Route by status [out3]: [('lead-007', 'error')]
Outbox (dry run, not sent) [out0]: [('lead-002', 'DRY RUN - not sent')]
Waiting for approval [out0]: [('lead-001', 'Waiting for approval'), ('lead-008', 'Waiting for approval'), ('lead-009', 'Waiting for approval')]
Task: complete lead [out0]: [('lead-004', 'Complete missing: email (phone only: call back)'), ('lead-005', 'Complete missing: valid email')]
Skip duplicate [out0]: [('lead-003', 'Duplicate of lead-001'), ('lead-006', 'Duplicate of lead-009 (corrected version)')]
Needs manual review [out0]: [('lead-007', None)]
```

## n8n 2.50.20, approved_ids = [lead-002]
```
status: success | error: None
Settings [out0]: [(None, None)]
Validate and dedupe [out0]: [('lead-001', 'new'), ('lead-002', 'new'), ('lead-003', 'duplicate'), ('lead-004', 'missing_info'), ('lead-005', 'missing_info'), ('lead-006', 'duplicate'), ('lead-008', 'new'), ('lead-009', 'new'), ('lead-007', 'error')]
Route by status [out0]: [('lead-001', 'new'), ('lead-002', 'new'), ('lead-008', 'new'), ('lead-009', 'new')]
Route by status [out1]: [('lead-004', 'missing_info'), ('lead-005', 'missing_info')]
Route by status [out2]: [('lead-003', 'duplicate'), ('lead-006', 'duplicate')]
Route by status [out3]: [('lead-007', 'error')]
Outbox (dry run, not sent) [out0]: [('lead-002', 'DRY RUN - not sent')]
Waiting for approval [out0]: [('lead-001', 'Waiting for approval'), ('lead-008', 'Waiting for approval'), ('lead-009', 'Waiting for approval')]
Task: complete lead [out0]: [('lead-004', 'Complete missing: email (phone only: call back)'), ('lead-005', 'Complete missing: valid email')]
Skip duplicate [out0]: [('lead-003', 'Duplicate of lead-001'), ('lead-006', 'Duplicate of lead-009 (corrected version)')]
Needs manual review [out0]: [('lead-007', None)]
```
