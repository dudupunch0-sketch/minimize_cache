---
name: agent-cache-minimization
description: Use when running Claude, Codex, Hermes, OpenCode, or similar coding agents and you need to reduce token/context/cache/disk usage while keeping task quality high.
version: 1.0.0
author: Company AI Enablement
license: MIT
metadata:
  hermes:
    tags: [ai-agents, claude, codex, context, cache, cost-control]
    related_skills: []
---

# Agent Cache Minimization

## Overview

Use this skill before asking an AI coding agent to inspect, modify, review, or debug a codebase. The goal is to keep context small, avoid unnecessary repository scans, reduce tool output, and keep local cache cleanup safe.

This skill optimizes four resources:

1. model input/context tokens
2. cached prompt cost and latency
3. agent session transcript size
4. local disk cache/log usage

## When to Use

Use this skill when:

- starting a Claude Code, Codex, Hermes, OpenCode, or similar coding-agent task
- debugging a failing test or CI job
- reviewing a PR or diff
- preparing a task brief for another agent
- a session is getting long and context is near capacity
- local agent/cache directories are growing too large

Do not use this skill to delete cache blindly. Disk cleanup must follow measure, dry-run, approve, delete.

## Default Rules

1. Start a fresh session for independent tasks.
2. Do not resume old sessions unless their history is required.
3. Give the agent a bounded task brief instead of the whole repository.
4. Include goal, non-goals, relevant files, evidence, constraints, validation, and stop conditions.
5. Provide failure evidence, not full logs.
6. Ask the agent to request exact missing context before broad exploration.
7. Keep root instruction files short.
8. Limit tools, turns, budget, and MCP output where the agent supports it.
9. Review and validate before committing or shipping.
10. Never auto-delete auth, token, credential, or config files.

## Task Brief Pattern

Use this structure for most tasks:

```markdown
## Goal
<one-sentence objective>

## Non-goals
<what not to change>

## Relevant files
<3-5 files to inspect first>

## Evidence
<failure log excerpt, diff summary, or requirement>

## Constraints
- Do not scan the whole repository initially.
- If more context is needed, ask for exact files or commands and explain why.
- Keep changes minimal.

## Validation
<targeted command>

## Stop conditions
<when to stop and report>
```

## Bugfix Workflow

1. Identify the failing test, command, or user-visible behavior.
2. Select 3-5 relevant source/test files.
3. Extract only the first real error and nearby stack trace.
4. Ask the agent to read only the selected files first.
5. Require the agent to explain before reading more files.
6. Run the targeted validation before broad validation.
7. Start a separate review session for the final diff.

## Review Workflow

1. Give the reviewer only the diff, intent, and validation results.
2. Ask for blocking issues separately from suggestions.
3. Require file/line-specific findings.
4. Treat secrets, shell injection, unsafe deserialization, and path traversal as blocking.
5. Do not include unrelated previous conversation history.

## CI Failure Workflow

1. Do not paste the full CI log.
2. Provide job name, failing command, first actual error, and a short log excerpt.
3. Include recent file changes or diff summary.
4. Ask for 1-3 likely root causes before patching.
5. Prefer targeted local reproduction.
6. If local reproduction is impossible, identify the smallest remote CI check to rerun.

## Claude Code Tips

- Prefer print mode for one-shot tasks: `claude -p`.
- Use `--max-turns` to prevent runaway loops.
- Use `--allowedTools` to keep capabilities narrow.
- Use `/context` to monitor context usage.
- Use `/compact` or start a new session around 70-85% context usage.
- Use `/btw` for side questions that should not pollute the main task.
- Use `--no-session-persistence` for disposable CI/script analysis when audit history is not needed.
- Keep `CLAUDE.md` short and move rare domain notes to referenced docs.

## Codex Tips

- Prefer `codex exec` for bounded tasks.
- Separate planning, implementation, and review into different runs.
- Put file candidates and validation commands in the prompt.
- Tell Codex to ask for exact missing context before broad repository scans.
- When retrying, provide a concise previous-attempt summary instead of the full transcript.
- In monorepos, run from the smallest relevant package or worktree.

## Local Disk Cache Safety

Measure first:

```bash
du -sh ~/.claude ~/.codex ~/.cache ~/.npm ~/.local/share 2>/dev/null
```

Repo-local candidates:

```text
.pytest_cache/
.mypy_cache/
.ruff_cache/
node_modules/.cache/
dist/
build/
coverage/
```

Never automatically delete:

```text
auth files
OAuth token stores
API keys
config files
project memory
active workspaces
```

Use retention policy for session logs and transcripts. Default cleanup tools should dry-run and require approval before deleting user/global cache directories.

## Common Pitfalls

1. Asking the agent to inspect the whole repo before narrowing the problem.
2. Pasting entire CI logs or dependency installation logs.
3. Keeping all work in one long resumed session.
4. Putting every project fact into `CLAUDE.md` or `AGENTS.md`.
5. Omitting validation commands from the prompt.
6. Letting MCP or search tools return unbounded results.
7. Deleting `~/.claude` or `~/.codex` without separating auth/config from disposable logs.
8. Reducing context so aggressively that critical safety or API constraints are lost.

## Verification Checklist

Before launching the agent:

- [ ] The task has a one-sentence goal.
- [ ] Non-goals and edit boundaries are explicit.
- [ ] Relevant files are listed.
- [ ] Failure evidence is trimmed to the useful excerpt.
- [ ] Validation command is included.
- [ ] The agent is told how to request more context.
- [ ] Tool/turn/budget limits are set when available.

Before finishing:

- [ ] Targeted validation passed or blocker is documented.
- [ ] Diff is reviewed separately from the implementation session.
- [ ] No secrets or local-only paths were introduced.
- [ ] Disk cleanup, if any, used measure and dry-run first.
