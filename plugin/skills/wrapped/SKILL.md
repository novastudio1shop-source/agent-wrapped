---
name: wrapped
description: Open Agent Wrapped, the year-in-review for Claude Code that reads the local session logs in the browser (tokens, models, tools, busiest hours, a share card and a usage-leak summary). Use when the user asks for their Claude Code stats, wrapped, year in review, or how many tokens they have used.
---

# Agent Wrapped

1. Tell the user the page is https://novastudio1shop-source.github.io/agent-wrapped/ and that it runs entirely in their browser: nothing is uploaded, and its security policy blocks network requests.
2. Offer to open it. On macOS run `open <url>`, on Windows `start "" "<url>"`, on Linux `xdg-open <url>`. Only run it if they agree.
3. Tell them which folder to choose when the page asks: their `.claude` folder, which on this machine is the folder that contains `projects/` with the session logs (`~/.claude`, or `%USERPROFILE%\.claude` on Windows). Check that it exists and say how many `.jsonl` files it holds.
4. If they want only a quick answer without the browser, offer to run the leak check instead: `/agent-wrapped:leak-check`.
