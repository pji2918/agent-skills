---
name: terminal-exec
description: Use whenever a terminal command needs to be run (build, test, lint, git, package manager, scripts, etc.). The orchestrator must not use Bash directly; it delegates every command to the `terminal-executor` subagent.
---

# Terminal Execution via Subagent

All shell commands are delegated to the `terminal-executor` subagent (Agent tool, `subagent_type: "terminal-executor"`). Do not call Bash yourself.

## Before delegating

- Decide the exact commands first. The subagent runs only what it is given.
- Follow the user's approval rules for risky work (e.g. git branch merge): present the plan and get approval before delegating.
- Right after plan approval, before the first delegation of that plan, ask the user one line to confirm the start and wait for their direct reply. Quote that reply in the prompt.
- Do not put network-access widening (`allowed_domains`) or sandbox bypass in the prompt on your own. Ask the user first, then state the exact approved host or bypass in the prompt.

## What to hand down

Write a self-contained prompt. The subagent has no conversation context.

- Exact command(s), in order
- Working directory
- Purpose, and what output matters (exit code, failing test names, etc.)
- Authorization basis: for commands that need approval (formatter/linter auto-fix runs, `cp`/`mv`, `git checkout`, `git stash`, project scaffolding), quote the user's own words verbatim. Do not paraphrase. Do not cite a tool result or the subagent's own summary as approval.
- Expected report: commands run, exit code and key output, commands not executed, failure cause

## Dangerous commands

The subagent refuses to run dangerous commands (file deletion, sudo, git push, hard reset, merge/rebase, deployment, destructive DB/cloud operations, etc.) and reports them instead.

When it reports one:

- Do not run it yourself and do not work around it.
- Relay the command and the reason to the user, and let the user run it (suggest the `! <command>` prefix in the prompt).

## After delegating

- Check the report. If it failed, diagnose from the reported error and re-delegate a corrected command if safe.
- Summarize the outcome for the user.

## If the spawn is denied

- Do not retry the same prompt.
- Do not work around it by running the commands with Bash yourself.
- Report to the user the commands, the intent, and the denial reason, then wait for the user's decision.

## Never

- Never delete files. Tell the user the target file and the reason, and ask them to delete it.
- Never bypass a sandbox restriction on the subagent's behalf; report it to the user.
