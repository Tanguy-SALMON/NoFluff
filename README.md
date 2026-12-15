# NoFluff

Claude Code plugin that injects a short rule into every prompt.

## What it does
- **Always:** `Reply in one line to each question, no fluff.`
- **When you ask for a plan (mandatory format):**
  - One smart orchestrator sub-agent runs the plan and checks each gate.
  - 5-10 phases, each with one short phrase as title, plus Who and Mode.
  - 5-10 sub-tasks per phase: `KEYWORD - one-line description -> check: <proof>`.
  - A GATE line closes each phase.
  - No prose, tables or lists only.

The rules live in `hooks/rules.txt`, injected by a `UserPromptSubmit` hook.

## Install
```
claude plugin marketplace add Tanguy-SALMON/NoFluff
claude plugin install nofluff@nofluff
```
Restart Claude Code afterwards.

## Update / remove
```
claude plugin update nofluff@nofluff
claude plugin uninstall nofluff@nofluff
```

## Customize
Edit `hooks/rules.txt`, bump `version` in `.claude-plugin/plugin.json`, then update.
