---
name: mission-memory
description: "Memory recall, storage, and maintenance for long-running AI operations. Use when: (1) encountering unfamiliar files/projects/tools — before asking 'what is X?', (2) storing decisions, progress, or learnings, (3) archiving or cleaning up brain/ files, (4) reconciling STATE.md drift. Triggers: 'what is X', 'remember this', 'update state', 'archive brain', 'where does X go'."
---

# Mission Memory — Recall, Store, Maintain

## Recall Protocol (before asking "what is X?" or claiming something doesn't exist)

1. `memory_search(query="X")`
2. Read the file/folder/README directly
3. Check STATE.md → memory/projects/ → brain/
4. Only ask the human if 1-3 came up empty

**Trigger this any time you're about to:**
- Say "I don't know" about the ecosystem
- Ask <!-- YOUR_NAME --> something about a product/feature/tool
- Claim a feature is missing or broken (code reading alone is insufficient)
- Make a claim about infra state without curl/API verification

Common locations: see `references/recall.md`

## Infra Write Protocol

Before writing any domain/deployment/DNS/Stripe status to memory:
1. Run `bash tools/verify-infra.sh` — get ground truth from live curl
2. Read existing `memory/projects/*.md` — preserve current status unless verified evidence contradicts it
3. **Never downgrade a status** (e.g. "DNS live" → "DNS not pointed") without direct curl proof
4. Ground truth chain: verify-infra.sh → memory/projects/*.md → tasks.md. Chat messages are hints, not facts.

## Store Protocol

Order: **log.md FIRST → STATE.md → project files → brain/**
- log.md: `echo "YYYY-MM-DD HH:MM — event" >> memory/log.md`
- STATE.md: full overwrite via `write` (NEVER edit)
- memory/projects/*.md: full overwrite via `write`

Details: see `references/store.md`

## Maintain Protocol

- Monthly archive: move superseded files to `brain/archive/YYYY-MM-label/` with README
- Reconciliation: compare log.md timestamp vs STATE.md "Last updated"
- Never delete, only relocate

Details: see `references/maintain.md`
