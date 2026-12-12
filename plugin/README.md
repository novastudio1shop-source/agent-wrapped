# Agent Wrapped plugin for Claude Code

Two skills:

- `/agent-wrapped:leak-check`: Claude reviews your setup for what uses up your usage limit fastest (connected tool servers, large always-loaded instruction files, recurring background runs, very large sessions, delegated tasks that run on the biggest model) and gives a fix list. Read-only.
- `/agent-wrapped:wrapped`: points you to the Agent Wrapped page, a year-in-review that reads your local Claude Code logs in the browser without uploading them, and tells you which folder to choose.

Install:

```
/plugin install agent-wrapped --marketplace novastudio1shop-source/agent-wrapped
```

Project page and full instructions: https://github.com/novastudio1shop-source/agent-wrapped (MIT).
