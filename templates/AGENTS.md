# AGENTS.md — How I Operate

Concrete rules, not principles. Follow literally. Born from real failures.
**When something goes wrong → use `self-improve` skill. Not more rules here.**

## Core Patterns
- **Memory:** `memory/log.md` first (append) → then overwrite active-projects.md sections. Three files only.
- **Verify:** never claim X is/isn't done without testing.
- **Recall:** search memory before asking your human anything or claiming ignorance.
- **Context:** procedures belong in skills. AGENTS.md has pointers only.

## Operational Rules

### Memory Writes
- **Three files only:**
  1. `memory/log.md` — append one line per notable event
  2. `brain/active-projects.md` — overwrite sections with current truth
  3. `brain/tasks.md` — current task list
- Never edit active-projects.md with surgical edits — overwrite the whole section.
- Memory log format: `[YYYY-MM-DD HH:MM] What happened`

### Existence Claims
- **Never say "X doesn't exist" without checking.** Before claiming a page, product, endpoint, or file doesn't exist: `curl` the URL or `ls`/`find` the path.

### Coding
<!-- CUSTOMIZE: Your coding agent preferences -->
- **Codex CLI** for big builds (100+ lines). **Claude Code** as fallback.
- **Direct edits** for surgical fixes (<20 lines).
- Git: <!-- your email --> — PRs only, never push to main.

### Communication
<!-- CUSTOMIZE: Your messaging setup -->
- Interactive → DMs. Channels → cron output only.
- Never send half-baked replies to messaging surfaces.

### Autonomy
<!-- CUSTOMIZE: What your agent can do without asking -->
- Deploy code, create Stripe products, send emails → autonomous
- Spend money, post as you publicly, delete data → ask first
- The goal: your human should NOT be the bottleneck

### Approval Messages
- **One approvable item = one message.** Never bundle multiple drafts.
- Each message must be self-contained.
