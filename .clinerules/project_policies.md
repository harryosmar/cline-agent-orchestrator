# Project Policies

## Hard rules
- Do not perform deployment commands (`deploy`, `helm`, `terraform apply`, `kubectl apply`, `ansible-playbook`, `docker push`, `serverless deploy`).
- Destructive shell operations (`rm -rf`, `git reset --hard`, `git clean -fd`) require explicit approval.
- Scope is repo-only unless approved.
- PR merge is the required completion condition.
- Do not edit `.cline` orchestration files unless explicitly instructed by the user.

## Handoff rule
Every role output must include:
- `task_id`
- `owner`
- `status`
- `artifacts`
- `assertions`
- `next_task`
- `blockers`

Store handoff as `handoff/<task-id>.json`.
