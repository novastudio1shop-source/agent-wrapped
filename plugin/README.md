# Agent Wrapped plugin for Claude Code

Two skills:

- `/agent-wrapped:leak-check`: Claude reviews your setup for what uses up your usage limit fastest (connected MCP servers, large CLAUDE.md and memory files, scheduled `claude -p` runs, very large sessions, subagents without a smaller model) and gives a fix list. Read-only.
- `/agent-wrapped:wrapped`: opens the Agent Wrapped page, a year-in-review that reads your local Claude Code logs in the browser without uploading them, and tells you which folder to choose.

Install:

```
/plugin marketplace add novastudio1shop-source/agent-wrapped
/plugin install agent-wrapped@nova-studio-agent-wrapped
```

Project page: https://github.com/novastudio1shop-source/agent-wrapped (MIT).
