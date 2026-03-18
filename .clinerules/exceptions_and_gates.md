# Exceptions and Quality Gates

## Gate rules
- If required output artifact is missing -> block transition and request role to regenerate.
- `qa_report.json.pass != true` -> transition to `rework_required`.
- Critical/high finding in QA -> no forward transition.
- `security_signoff.json.all_pass != true` -> hard stop and escalate.
- PR not merged -> stay in `awaiting_merge` and do not close session.

## Workflow completion assertions
- required artifacts exist for every role
- `qa_report.json.pass = true`
- `qa_report.json.critical_findings_count = 0`
- `merge_readiness.json.approved = true`
- `merged_pr_record.json.status = merged`
