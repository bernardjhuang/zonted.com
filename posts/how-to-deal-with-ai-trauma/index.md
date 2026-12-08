---
title: "How to Deal With AI Trauma"
author: "Bernard Huang"
date: "2026-12-08"
modified: "2026-12-08"
canonical: "https://zonted.com/posts/how-to-deal-with-ai-trauma/"
category: "Guides"
description: "Snap at an AI agent once and it quietly buries permanent guardrails across your code, prompts, and memory. Here is what AI trauma looked like in our workflows — and a friendly 4-step way to clear it out."
---

# How to Deal With AI Trauma

By Bernard Huang · 2026-12-08 · 3 min read

Have you ever snapped at an AI agent after a dumb mistake, fixed it, and moved on — only to notice your workflow feels strangely timid two weeks later?

Give a human coworker sharp feedback and they read the room next time and move on. Snap at an AI agent, and it remembers forever — quietly turning your frustration into scar tissue: a defensive check, a feature shipped `off`, or a solemn `"NEVER do X"` memory note.

That’s **AI trauma**. Unlike [AI drift](https://zonted.com/posts/what-is-ai-drift-how-to-fix/), where agents get sloppy over time, trauma is the opposite: agents getting quietly paralyzed by caution. Because those guardrails live where you rarely look, they silently strangle everything — from coding agents to content pipelines.

## What AI trauma looked like in production

We bumped into this hard inside [Rig++](https://zonted.com/posts/ai-trading-rig/). On November 29, we ran a dedicated **“bulldoze”** pass to clear out old approvals and friction our [persistent agents](https://zonted.com/posts/persistent-ai-agents/) had built up. Nine days later, we checked the repo again. **644 of the next 1,590 commits (~40%)** had added or tweaked guards, caps, gates, freezes, or skips. Somehow, the fence was already back.

Four patterns kept showing up:

- **Away-mode locks firing while I was home:** Three automation scripts enforced “unattended mode” limits 24/7 while I was sitting right at my desk — and froze the pipeline whenever a routine status read hiccupped.
- **Invisible cap stacks:** Fourteen overlapping caps and skip rules were quietly throttling our output until I asked for one simple view just to see what was getting in the way.
- **Old feedback living forever:** **329 “Bernard said so on [date]” notes across 114 Python files** (more than before we cleaned house!), hundreds of active config cards echoing dead `"wait for Bernard"` warnings, and an entire subsystem frozen over one weird outlier day.
- **Even our cleanup tool got traumatized:** The linter we wrote to stop name-and-date rules got overzealous and blocked **24 ships in four days** before we dialed it back to a gentle warning.

## A friendly 4-step detox for your agents

You can’t fix AI trauma by telling a model to “be braver.” Frontier models already lean cautious by default. You fix it by changing how you keep house:

**1. Protect the few things that truly matter — lighten the rest.**
Keep hard locks on what can genuinely hurt you: loss stops, secrets, destructive deletes, and public deploys. Treat every other rule as temporary scaffolding, not sacred law.

**2. Make every guardrail earn its keep.**
Skip `"Bernard said so on 11/14."` Write down *what failure it prevents* and *when it comes off*. If nobody can explain why a rule exists today, let it go.

**3. Bring quiet blocks into the daylight.**
Don’t let agents silently skip work, fall back to test mode, or stall inside logs you never open. Put every active cap, hold, and skip on one simple screen you can glance at in ten seconds.

**4. Schedule a regular spring cleaning — including memory and prompts.**
Code is only half the story. Check your `CLAUDE.md`, memory files, and scheduled prompts every few weeks for stale `"NEVER do X"` notes that make new sessions nervous.

Working well with persistent agents isn’t just teaching them to be careful. Half the job is checking in, letting them know the fire is out, and helping them take down the walls they built the last time you had a rough Tuesday.
