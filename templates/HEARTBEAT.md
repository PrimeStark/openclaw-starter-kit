# HEARTBEAT.md — Periodic Health Checks

<!-- Your agent runs this on every heartbeat (default: every 30 min) -->
<!-- Add checks that catch problems before they become emergencies -->

## Memory Freshness
Check `brain/active-projects.md` "Last updated" timestamp.
If >24h stale → update it from recent memory/log.md + channel activity.

## Cron Health
`openclaw cron list --json` → for each job with consecutiveErrors > 0:

**Step 1 — Try to fix it yourself:**
- Timeout errors → increase timeoutSeconds
- Auth errors → check if tokens/cookies expired, attempt refresh
- Script errors → read error, check script, fix obvious bugs

**Step 2 — If you fixed it:** re-run the cron, verify it passes. Log fix.

**Step 3 — If you CANNOT fix it:** escalate to your human:
```
🚨 Blocker
Cron: [name]
Error: [what's failing]
Tried: [what you attempted]
Need: [what your human needs to do]
```

## Task Queue
Read `brain/tasks.md` → look for items marked urgent/blocking.
Execute immediately if within your autonomy boundary.

## Autonomous Work
<!-- CUSTOMIZE: When your human is away, what should you work on? -->
Check: has your human messaged in last 60 min?
If NO → pick ONE task from priority order:
1. 💰 Revenue — build/ship something that makes money
2. 📈 Growth — outreach, content, social
3. 🔧 Fix broken things
4. 🧠 Self-improvement

After autonomous work, log what you did and why.

## Wrong-Confidence Audit
Scan your last ~10 messages. Flag any claims made without verification.
