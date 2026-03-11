---
name: self-improve
description: "Build new skills from repeated failures or inefficiencies. The meta-skill. Use when: (1) something went wrong that could happen again, (2) a process is manual and repetitive, (3) <!-- YOUR_NAME --> says 'figure it out' or 'build a skill for this', (4) heartbeat detects recurring patterns. Triggers: 'improve', 'build a skill', 'figure it out', 'this keeps happening', 'do this better'."
---

# Self-Improve — Turn Failures Into Skills

From Alex Finn: "Whenever your AI does something poorly — pause, figure it out, build a skill to do this better."

## When To Build A Skill

- Same mistake happened twice → skill
- Process took >5 manual steps → skill
- Cron keeps failing the same way → skill
- You added a multi-paragraph rule to AGENTS.md → that's a skill, not a rule

## How To Build (decision tree)

```
1. WHAT went wrong / is inefficient?
   → Write one sentence describing the problem

2. WHAT would prevent it?
   → Write the procedure (steps, scripts, checks)

3. Does it need automation (scripts)?
   → Yes: create scripts/ with bash/python
   → No: references/ with procedures

4. Create the skill:
   ~/.openclaw/skills/{name}/
   ├── SKILL.md (description + trigger conditions + brief procedure)
   ├── scripts/ (if automated)
   └── references/ (if detailed procedures)

5. Keep SKILL.md under 100 lines
   → Details go in references/
   → Scripts handle automation

6. Test it works

7. Update AGENTS.md:
   → REMOVE the verbose rule
   → ADD one-line pointer to the skill
```

## Naming Convention

- `mission-*` for operational skills (memory, verify, context)
- `ag-*` for AccessiGuard-specific skills
- `{tool}-*` for tool-specific skills (twitter, outreach, etc.)
- Verb-led, hyphen-case, under 64 chars

## The Golden Rule

**AGENTS.md should contain POINTERS to skills, not procedures.**

A rule in AGENTS.md = one line + skill reference.
A procedure in AGENTS.md = a skill waiting to be extracted.

## After Building

1. Verify skill shows in `openclaw skills list`
2. Remove verbose content from auto-loaded files
3. Run `bash ~/.openclaw/skills/mission-context/scripts/detect-compression.sh`
4. Log to memory/log.md
