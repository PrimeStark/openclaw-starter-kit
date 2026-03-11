# Store Protocol — Detailed Reference

## When to Store (triggers)

- Decision made → STATE.md Recent Decisions + memory/log.md
- PR merged → memory/projects/*.md + memory/log.md
- Config changed → STATE.md + memory/log.md
- New project started → memory/projects/new-project.md + STATE.md Portfolio
- Cron added/modified → STATE.md Cron Jobs table + memory/log.md
- Lesson learned → brain/concepts/ + AGENTS.md rule
- Research completed → brain/analysis/ + brain/tasks.md entry if actionable

## Store Order (ALWAYS)

```
1. memory/log.md FIRST (one line, append)
   echo "YYYY-MM-DD HH:MM — event description" >> memory/log.md

2. STATE.md (full overwrite of relevant section)
   Use write tool, never edit tool

3. memory/projects/*.md if project-specific
   Use write tool, full file overwrite

4. brain/ if it's analysis, strategy, or lessons
   Write to appropriate subfolder per brain/BRAIN.md
```

## File Rules

| File | Tool | Method |
|---|---|---|
| memory/log.md | exec (echo >>) | Append one line |
| STATE.md | write | Full overwrite |
| memory/projects/*.md | write | Full overwrite |
| brain/**/*.md | write | Full overwrite |
| AGENTS.md | edit | Surgical edit (careful with exact match) |
| HEARTBEAT.md | edit | Surgical edit |

**NEVER use edit on STATE.md or memory/ files** — they change too often for exact-match to be reliable.

## What Goes Where

```
Is it a fact about current state?
  → STATE.md

Is it project-specific detail?
  → memory/projects/{project}.md

Is it something that happened?
  → memory/log.md (always) + the above

Is it a lesson or decision with reasoning?
  → brain/concepts/

Is it research or analysis?
  → brain/analysis/

Is it a strategic plan?
  → brain/strategy/

Is it a quick idea or link?
  → brain/notes/

Is it a rule about how I operate?
  → AGENTS.md

Is it actionable?
  → brain/tasks.md entry (in addition to the above)
```

## The Canary Rule

Log FIRST. If you skip STATE.md, the log entry is the breadcrumb that heartbeat follows. A log entry without a STATE.md update is recoverable. A STATE.md update without a log entry means the event might be invisible to future sessions.
