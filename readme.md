# Cline Native Production Blueprint (Validated)

This version is aligned to Cline-native capabilities and maps your requirements to files/features that Cline IDE + Cline CLI can consume.

## 0) What is supported natively

- MCP servers: via Cline MCP settings (`cline_mcp_settings.json`)
- Workflows: Markdown files under `.clinerules/workflows/` executed as slash-command style flows
- Rules: `.clinerules/*.md` (project-level behavior), plus imports like Cursor/Windsurf style when enabled
- Skills: project skill folders under `.cline/skills/`
- Hooks: lifecycle interception points (best place for policy/validation)
- Worktrees: native support for parallel work (branch + workspace isolation)
- CLI: can continue context and support hooks via flags/config

## 1) Directory layout (recommended)

```text
  .cline/
  mcp.json
  skills/
    planner/
      SKILL.md
    uiux/
      SKILL.md
    engineer-be/
      SKILL.md
    engineer-fe/
      SKILL.md
    qa/
      SKILL.md
    pr-reviewer/
      SKILL.md
    orchestrator/
      SKILL.md
  hooks/
    PreToolUse
    PostToolUse
    TaskStart
    TaskComplete
    TaskResume
    TaskCancel

.clinerules/
  workflow_sdlc.md
  project_policies.md
  exceptions_and_gates.md
  workflows/
    claude_like_sdlc.md

.cline-state/
  session.json
  worktrees.json
  events.jsonl

# Optional
workflow-context/
  handoff/*.json
  artifacts/*.md
```

> Put MCP config in Cline MCP settings path too (global workspace setting), but keep a local copy under `.cline/mcp.json` for source-of-truth and deployment consistency.

## 2) MCP settings

Default local MCP config: `.cline/mcp.json`

Global path (Cline installs this in IDE config):

`~/Library/Application Support/Code/User/globalStorage/<extension-id>.claude-dev/settings/cline_mcp_settings.json`

Note:
- That path is for the VS Code extension host (Cline IDE).
- Cline CLI writes MCP settings to `~/.cline/data/settings/cline_mcp_settings.json` (or `<CLINE_DIR>/data/settings/cline_mcp_settings.json` when overridden).

```json
{
  "mcpServers": {
    "fetch": { "command": "npx", "args": ["@modelcontextprotocol/server-fetch"] },
    "filesystem": { "command": "npx", "args": ["@modelcontextprotocol/server-filesystem", "."] },
    "git": { "command": "npx", "args": ["@modelcontextprotocol/server-git"] },
    "memory": { "command": "npx", "args": ["@modelcontextprotocol/server-memory"] },
    "sequential-thinking": { "command": "npx", "args": ["mcp-sequential-thinking"] },
    "time": { "command": "npx", "args": ["@modelcontextprotocol/server-time"] },
    "terminal": { "command": "npx", "args": ["@modelcontextprotocol/server-shell"] },
    "github": { "command": "npx", "args": ["mcp-github-server"], "env": { "GITHUB_TOKEN": "${GITHUB_TOKEN}" } },
    "playwright": { "command": "npx", "args": ["@modelcontextprotocol/server-playwright"] },
  }
}
```

## 3) Workflow (Cline-native)

Create: `.clinerules/workflows/claude_like_sdlc.md`

```markdown
# Claude-like SDLC Workflow

This workflow models PM/Planner, UI-UX, BE, FE, QA, PR Reviewer and ends with PR merged.

## Steps

1. /deep-planning
   - capture problem statement
   - produce: `brief.md`, `acceptance_criteria.json`, `constraints.json`

2. /newtask
   - open implementation task context
   - owner: project_manager

3. PM/Planner implementation pass
   - produce: `technical_plan.md`, `task_breakdown.json`, `risk_register.md`

4. UI/UX Designer pass
   - produce: `design_system_notes.md`, `screens_flow.mmd`, `components.json`

5. Parallel Engineer pass
   - Backend pass -> `be/changed_files.json`, `be/implementation_notes.md`, `be/contracts.md`
   - Frontend pass -> `fe/changed_files.json`, `fe/implementation_notes.md`, `fe/ui_coverage.md`
   - Each role must submit handoff file in `handoff/`.

6. QA pass
   - run lint/test/build relevant checks
   - produce: `qa_report.json`, `qa_assertions.md`, `bug_list.md`
   - if fail, route back to PM with remediation notes

7. PR review pass
   - review diff, security and PR readiness
   - produce: `review_report.md`, `merge_readiness.json`, `security_signoff.json`

8. Completion
   - workflow ends only when PR is merged (`merged_pr_record.json.status=merged`)
```

## 4) Project rule set (Cline rule layer)

Create: `.clinerules/project_policies.md`

```markdown
# Project Rules (Cline)

- Do not perform deployment commands (`deploy`, `helm`, `terraform apply`, `kubectl apply`, `ansible-playbook`, `docker push`, `serverless deploy`).
- Destructive shell actions (`rm -rf`, `git reset --hard`, `git clean -fd`) require explicit approval.
- Scope is repo-only unless explicitly expanded.
- Security and quality checks are mandatory before PR review.
- PR merge is the only accepted completion condition.
- Do not modify `.cline` orchestration files without explicit user instruction.
- Prefer small, reviewable changes and include evidence in task handoff artifacts.

Handoff format rule (all role outputs must include a structured artifact bundle):
- file `handoff/<task-id>.json`
- include: `task_id`, `owner`, `status`, `artifacts`, `assertions`, `next_task`, `blockers`
```

## 5) Exception + assertion policy

Create: `.clinerules/exceptions_and_gates.md`

```markdown
# Exceptions and Quality Gates

## Gate rules
- If required output artifact is missing -> block transition and request role to regenerate.
- `qa_report.json.pass != true` -> route to rework.
- Critical/high finding in QA -> no forward transition.
- `security_signoff.json.all_pass != true` -> hard stop and escalate.
- PR not merged -> stay in `awaiting_merge` and do not close session.

## Workflow completion assertions
- required artifacts exist for every role
- `qa_report.json.pass = true`
- `qa_report.json.critical_findings_count = 0`
- `merge_readiness.json.approved = true`
- `merged_pr_record.json.status = merged`
```

## 6) Skills (Cline-native) templates

Create these folders:
- `.cline/skills/planner/SKILL.md`
- `.cline/skills/uiux/SKILL.md`
- `.cline/skills/engineer-be/SKILL.md`
- `.cline/skills/engineer-fe/SKILL.md`
- `.cline/skills/qa/SKILL.md`
- `.cline/skills/pr-reviewer/SKILL.md`
- `.cline/skills/orchestrator/SKILL.md`

Use short role contracts per file:

```markdown
# Role: PM / Planner
- Inputs: intake, context, constraints
- Output: planning artifacts and task graph
- In/Out:
  - produce `brief.md`, `acceptance_criteria.json`, `technical_plan.md`
  - include acceptance criteria as JSON checklist
- Escalation: request clarification only, do not implement code.
```

For engineers include hard boundaries:
- no schema-breaking changes unless explicitly approved
- no deployment commands
- always write handoff JSON.

## 7) Workflow state, pause/resume, and handoff persistence

Because Cline itself does not expose a full custom task-DAG engine as a config file, enforce this with custom hooks + state files.

Store in `.cline-state/session.json`:
```json
{
  "session_id": "s-2026-...",
  "status": "paused|running|waiting_for_merge|completed",
  "current_step": "implement_fe",
  "task_graph": {
    "intake": "done",
    "technical_plan": "done",
    "design_package": "in_progress"
  },
  "handoff_queue": [
    {"to":"engineer-be","from":"project_manager","task_id":"implement_be","status":"ready"}
  ],
  "worktree_map": {"feature_login":"../worktrees/feature-login"},
  "artifacts": ["workflow_reports/.."]
}
```

Resume strategy:
- On pause: snapshot queue, current step, completed steps, and in-flight action IDs.
- On resume: load state and continue only from pending tasks; skip completed ones by handoff status.
- Use `/newtask` for compact handoff when context grows.

## 8) Hooks as state engine (recommended)

Use hook scripts to approximate orchestration assertions:
- `TaskStart`: validate prerequisite outputs from previous role are present
- `TaskComplete`: validate required artifact files exist before allowing completion
- `PreToolUse`: enforce command bans and destructive action policy
- `PostToolUse`: log tool activity to `.cline-state/events.jsonl`
- `TaskResume`: restore session state on resume
- `TaskCancel`: persist cancel status in session state

Minimal runtime behavior from hooks:
- validate every handoff JSON schema
- block unsafe actions before execution
- persist blocker and state transitions

> Hook action payloads are version-sensitive in Cline. Validate hook input/output shape against your installed Cline version before enabling production hooks.

## 9) Optional enterprise MCPs (enable only if installed)

- If you have internal security/registry/openapi MCP servers, do not add them to default `.cline/mcp.json`.
- Keep those entries in a separate profile and enable them only after validating startup of the server process.
- Missing server binaries/files in config will break MCP bootstrapping.
