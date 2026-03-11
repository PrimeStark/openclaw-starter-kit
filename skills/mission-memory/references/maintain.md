# Maintain Protocol — Detailed Reference

## Reconciliation (every heartbeat)

```
1. Read tail of memory/log.md — get latest timestamp
2. Read STATE.md header — get "Last updated" timestamp
3. If log is newer → something happened that STATE.md doesn't reflect
4. Read the newer log entries
5. Overwrite the relevant STATE.md sections
```

## Monthly Brain Archive (first Weekly Review of month)

```
1. Scan brain/ active folders (analysis, strategy, products, notes)
2. Identify files whose content is SUPERSEDED (not just old)
   - v1 analysis when v2 exists
   - Launch materials after launch completed
   - Strategy docs after strategy was implemented
3. Create brain/archive/YYYY-MM-{label}/
4. Move superseded files
5. Write README.md in the archive folder:
   - What's there and why
   - "Still valuable if..." section
6. Update brain/BRAIN.md archive inventory
7. NEVER delete — only relocate
```

## Drift Detection Patterns

| Symptom | Cause | Fix |
|---|---|---|
| log.md newer than STATE.md | Forgot to update state after action | Overwrite STATE.md sections |
| memory/projects/ file has wrong status | PR merged but file not updated | Overwrite project file |
| AGENTS.md has rule without `<!-- why -->` | Self-correction incomplete | Add the why link |
| brain/concepts/ has file, AGENTS.md has no rule | Learning not operationalized | Add rule to AGENTS.md |
| Cron delivers to wrong channel | Channel moved/renamed | Update cron --to |
| Things task exists for completed work | Forgot to mark done | Complete the task |

## Emergency Recovery

If STATE.md is completely wrong or corrupt:
```
1. Read memory/log.md — chronological truth
2. Read memory/projects/*.md — project-level truth
3. Read brain/ recent files — decisions and analysis
4. Reconstruct STATE.md from these sources
5. Write fresh STATE.md
```

## Staleness Thresholds

| File | Max staleness | Check method |
|---|---|---|
| STATE.md | Same day as any change | Header timestamp vs log.md |
| memory/projects/*.md | Same day as project change | File mtime vs related log entries |
| memory/log.md | Should be newest always | Last line timestamp |
| brain/BRAIN.md | Update when folders change | Compare manifest vs ls brain/ |
