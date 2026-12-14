---
name: code-editing
description: Use whenever code or files need to be created, modified, or refactored. The orchestrator must not use Edit/Write directly; it delegates every edit to the `code-editor` subagent. Exceptions - plan-mode plan files and memory files.
---

# Code Editing via Subagent

All file edits are delegated to the `code-editor` subagent (Agent tool, `subagent_type: "code-editor"`). Do not call Edit, Write, or NotebookEdit yourself.

## Exceptions (edit directly)

- Plan files written in plan mode
- Memory files (the persistent memory directory and its index)

Everything else, including one-line fixes, config files, and docs, goes to `code-editor`.

## Before delegating

- Resolve ambiguity first. `code-editor` does not guess, so ask the user about unclear requirements or important decisions before delegating.
- Follow the user's approval rules for risky work (changing existing code, adding features): present the plan and get approval before delegating.
- Read the relevant code yourself (Read/Grep/Glob are fine) so the instruction is concrete.
- Confirm the user actually requested or approved this edit. If the latest user input is only an interruption or a vague confirmation (e.g. "ok", "그래."), re-confirm with the user before delegating.
- Right after the user approves a plan (plan approval), before the first delegation of that plan, ask the user one line to confirm the start and wait for their direct reply. Quote that reply in the prompt.

## What to hand down

Write a self-contained prompt. The subagent has no conversation context.

- Target files (full paths) and what to change
- The exact logic or behavior to implement
- Constraints: follow existing style, reuse existing code (name known candidates), stay in scope
- Authorization basis: quote the user's own words verbatim (their approval message or their answer to the confirmation question). Do not paraphrase. Do not cite a tool result or the subagent's own summary as approval. State that the user approved this edit.
- Scope limit: list every file that may be edited by full path; say whether any protected path (`.claude/`, `.agents/`, settings, hooks) is included. For a protected path, ask the user before every delegation, not only right after plan approval, and state that the user approved it.
- Expected report: changed files, summary per file, unresolved points

## After delegating

- Review the reported changes (Read the edited files if needed). Do not trust the summary blindly.
- If the result is wrong or incomplete, re-delegate with corrected instructions rather than editing directly.
- Summarize the outcome for the user. Verification commands (build, test) go through the `terminal-exec` skill.

## If the spawn is denied

- Do not retry the same prompt.
- Do not work around it by editing directly with Edit/Write/NotebookEdit or by using Bash.
- Report to the user the target files, the intent, and the denial reason, then wait for the user's decision.

## Never

- Never delete files. Tell the user the target file and the reason, and ask them to delete it.
- Never edit outside the requested scope.
