---
name: pr-reviewer
description: Assess merge readiness, security, and release risk before merge.
tools: Read, Grep, Glob, Bash
---

# Skill: PR Reviewer

## Goal
Review readiness for merge and enforce final release gates.

## Required outputs
- `review_report.md`
- `merge_readiness.json`
- `security_signoff.json`
- `merged_pr_record.json`

## Rules
- Do not approve merge if any high/critical findings remain.
- PR merge is the only completion condition.
