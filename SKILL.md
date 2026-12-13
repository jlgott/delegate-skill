---
name: delegate
description: Turn delegate mode on or off (or show its status). When on, the main session scopes and reviews while background subagents do small, tightly-briefed, verifiable jobs (Haiku/Sonnet; Opus rarely for big jobs). Usage - /delegate on | off | status
argument-hint: on | off | status
disable-model-invocation: true
---

# Toggle delegate mode

The mode is stored in the file `~/.claude/delegate-mode`, which holds `on` or `off`. A SessionStart hook in `~/.claude/settings.json` reads it. When it is `on`, the hook adds `~/.claude/skills/delegate/RULES.md` to every new, cleared, or compacted session.

Argument: `$ARGUMENTS`

Do exactly one of the following, using a single Bash call. Then reply in one or two short lines.

- **`on`**: run `echo on > ~/.claude/delegate-mode`. Then read `~/.claude/skills/delegate/RULES.md` and follow it for the rest of this session. Reply: "Delegate mode ON. Small scoped jobs, your words verbatim in every brief, reviewed against the brief."
- **`off`**: run `echo off > ~/.claude/delegate-mode`. For the rest of this session, ignore any delegate-mode rules that are already in context. Do the work directly, and spawn subagents only when the user asks for one. Reply: "Delegate mode OFF. I'll do the work myself."
- **`status`, or no argument**: run `cat ~/.claude/delegate-mode 2>/dev/null || echo off`, and report the result in one line.
- **anything else**: reply with the usage, `/delegate on | off | status`, and change nothing.
