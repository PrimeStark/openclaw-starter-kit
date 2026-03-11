# Recall Protocol — Detailed Reference

## Before asking "what is X?" — Search Order

```
1. memory_search(query="X")
   → Returns snippets from MEMORY.md + memory/*.md
   → Check path + line numbers for context

2. Read the thing directly
   → File? cat it
   → Directory? ls it, read README
   → Script? read the first 50 lines
   → Config? cat it

3. Check project context
   → STATE.md — current truth, auto-loaded
   → memory/projects/*.md — per-project details
   → memory/log.md — chronological event history

4. Check brain
   → brain/BRAIN.md — folder manifest
   → brain/analysis/ — research reports
   → brain/concepts/ — lessons and decisions
   → brain/strategy/ — GTM plans

5. Check tool-specific sources
   → TOOLS.md — local tool notes
   → ~/.zshrc — env vars, aliases
   → openclaw cron list --json — cron details

6. ONLY THEN ask the human
```

## Common "What is X?" Questions You Can Answer Yourself

| Question | Where to look |
|---|---|
| "What is MC?" | STATE.md → Mission Control, localhost:3333 |
| "What project is at /path/?" | memory/projects/*.md or git remote -v |
| "What does this cron do?" | openclaw cron list --json → read the prompt |
| "What's the Vercel project ID?" | TOOLS.md or STATE.md |
| "What table has the leads?" | memory/projects/accessiguard.md or check Supabase REST API |
| "What's the Stripe price ID?" | STATE.md or TOOLS.md |
| "What env vars are set?" | Vercel API or grep ~/.zshrc |
| "What's the current revenue?" | Supabase v2_scans + Stripe API |
| "What did we decide about X?" | memory_search → STATE.md Recent Decisions → brain/concepts/ |
| "What happened yesterday?" | memory/log.md or brain/journal/ |

## Abbreviations & Shortcuts

Keep this updated as new abbreviations appear in conversation:

| Abbreviation | Meaning | Location |
|---|---|---|
| MC | Mission Control | /Developer/mission-control/ |
| AG | AccessiGuard | /Developer/accessiguard-v2/ |
| PH | Product Hunt | (launch completed Feb 20) |
| ASAP tag | Execute on next heartbeat | Things 3 |
| Jarvis tag | Tasks assigned to Jarvis | Things 3 |
