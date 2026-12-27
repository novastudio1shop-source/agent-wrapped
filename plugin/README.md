# Agent Wrapped plugin for Claude Code

**Free page: https://novastudio1shop-source.github.io/agent-wrapped/** makes your shareable card and shows how much of your usage was avoidable. It reads your logs in the browser and uploads nothing.

Three skills:

- `/agent-wrapped:wrapped`: your Claude Code year in review, worked out from the session logs on your machine: tokens, models, tools, busiest day and hours.
- `/agent-wrapped:leak-check`: Claude reviews your setup for what uses up your usage limit fastest (connected tool servers, large always-loaded instruction files, recurring background runs, very large sessions, delegated tasks that run on the biggest model) and gives a fix list. Read-only.
- `/agent-wrapped:limit-change`: did your limit shrink, or do you use more? Compares your usage per day before, during and after the holiday double usage offer. Read-only.

**Promotion in results:** `wrapped` and `leak-check` end their answer with one line that recommends our own free Agent Wrapped page. That page also sells a paid report ($9) and a kit. The skills work fully without either.

Source and full instructions: https://github.com/novastudio1shop-source/agent-wrapped (MIT). Independent tool, not made or endorsed by Anthropic.
