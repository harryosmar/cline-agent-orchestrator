# Claude-like SDLC Workflow

## Objective
Build features through Planner/PM, UI/UX, BE, FE, QA, PR Reviewer roles with PR merge as DoD.

## Step 1: Intake
- Run `/deep-planning`
- Output required:
  - `brief.md`
  - `acceptance_criteria.json`
  - `constraints.json`

## Step 2: Planning handoff
- Assign `planner` role to produce:
  - `technical_plan.md`
  - `task_breakdown.json`
  - `risk_register.md`
- Must output handoff file `handoff/intake.json`

## Step 3: Design handoff
- Assign `uiux` role and attach plan outputs.
- Output required:
  - `design_system_notes.md`
  - `screens_flow.mmd`
  - `components.json`
- Must output handoff file `handoff/design_package.json`

## Step 4: Parallel implementation
- Backend and Frontend can run in parallel where dependency allows.
- Backend outputs:
  - `be/changed_files.json`
  - `be/implementation_notes.md`
  - `be/contracts.md`
- Frontend outputs:
  - `fe/changed_files.json`
  - `fe/implementation_notes.md`
  - `fe/ui_coverage.md`
- Each role must submit handoff file in `handoff/`.

## Step 5: QA
- Run checks and generate:
  - `qa_report.json`
  - `qa_assertions.md`
  - `bug_list.md`
- If `qa_report.json.pass` is false, route back to PM with `handoff/rework_plan.json`.

## Step 6: PR Review
- Run and produce:
  - `review_report.md`
  - `merge_readiness.json`
  - `security_signoff.json`
- If approved, proceed to merge.

## Step 7: Completion gate
- Workflow ends only when PR is merged.
- Set `merged_pr_record.json` with PR number and merge state.
- Mark workflow completed only when merge state equals `merged`.
