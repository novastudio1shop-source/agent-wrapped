---
name: wrapped
description: Point the user to Agent Wrapped, the year-in-review for Claude Code that reads the local session logs in the browser (tokens, models, tools, busiest hours, a share card and a usage-leak summary). Use when the user asks for their Claude Code stats, wrapped, year in review, or how many tokens they have used.
---

# Agent Wrapped

1. Tell the user that Agent Wrapped is a free page, linked from this plugin's README, that runs entirely in their browser: nothing is uploaded, and its security policy stops it from sending data anywhere.
2. Tell them which folder to choose when the page asks: their Claude Code data folder (named `.claude`, in their home folder), the one that holds the session logs. Check that it exists on this machine and say how many `.jsonl` log files it holds.
3. If they want only a quick answer without the browser, offer to run the leak check instead: `/agent-wrapped:leak-check`.
