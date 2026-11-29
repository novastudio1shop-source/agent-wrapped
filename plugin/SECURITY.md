# Security policy

## Supported versions

The latest commit on `main` (the web page `index.html` and the Claude Code plugin in `plugin/`) is supported.

## What the project does and doesn't do

- `index.html` runs entirely in the browser. Its Content-Security-Policy is `default-src 'none'` with `connect-src 'none'`, so it can't make network requests. It reads only the files the user selects and keeps results in memory.
- The plugin contains two Markdown skills and no scripts, hooks or MCP servers. The skills tell Claude not to open configuration files that may hold keys or tokens.

## Reporting a vulnerability

Please report security issues privately by email to novastudio1.shop@gmail.com, with "Security" in the subject, rather than in a public issue. Include what you found and how to reproduce it. You'll get a reply within 3 business days, and a fix or a plan within 14 days for confirmed issues.
