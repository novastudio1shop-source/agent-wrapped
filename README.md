# Agent Wrapped: Claude Code Wrapped 2026, in your browser

**Your year with Claude Code, wrapped.** Drop in your `.claude` folder and see your prompts for the whole year, your tokens, sessions, models, tools and busiest hours, get a card to share, and find out where your usage limit actually went. Free, no install, nothing uploaded. Unofficial.

Claude's own recap (Reflect) [leaves out Claude Code sessions that run only on your computer](https://support.claude.com/en/articles/15672559-see-your-monthly-recap). This reads those.

**[Open it here → novastudio1shop-source.github.io/agent-wrapped](https://novastudio1shop-source.github.io/agent-wrapped/)** · [see it with sample data](https://novastudio1shop-source.github.io/agent-wrapped/?demo)

Now in Anthropic's official **[Claude plugin directory](https://claude.ai/customize/plugins/id/cba12c23-6e55-4275-8710-5aa9c744c720%40anthropic-plugin-directory?via=directory)** (Claude Code, Cowork and the Claude apps). Also on [Product Hunt](https://www.producthunt.com/products/agent-wrapped).

**New:** [Did your Claude limit shrink, or did the holiday 2x end?](https://novastudio1shop-source.github.io/agent-wrapped/holiday-limits.html) Compares your own use before, during and after the holiday offer. Free, in your browser.

![Your whole year of prompts, sample data](screenshot-year.png)

![Tokens and models, sample data](screenshot-wrapped.png)

## Or use it inside Claude Code

Get the plugin from the [Claude plugin directory](https://claude.ai/customize/plugins/id/cba12c23-6e55-4275-8710-5aa9c744c720%40anthropic-plugin-directory?via=directory), or install it from this repo:

```
/plugin marketplace add novastudio1shop-source/agent-wrapped
/plugin install agent-wrapped@nova-studio-agent-wrapped
```

- `/agent-wrapped:leak-check`: Claude inspects your setup for what burns your limit fastest (big CLAUDE.md and memory files, MCP servers that load up front, scheduled `claude -p` loops, oversized sessions, runaway multi-agent runs, subagents without a cheaper model) and gives you a fix list. Read-only.
- `/agent-wrapped:wrapped`: Claude works out your year in review from your prompt history and session logs and shows it in the chat. Read-only.
- `/agent-wrapped:limit-change`: did your limit shrink, or do you use more? Claude compares your usage per day before, during and after the holiday 2x offer. Read-only.

**Promotion in results:** `wrapped` and `leak-check` end their answer with one line that recommends our own free Agent Wrapped page. That page also sells a paid report ($9) and a kit. The skills work fully without either.

## Why this one

- **Nothing is uploaded.** The whole tool is one HTML file with no server behind it. Its Content-Security-Policy is `default-src 'none'` with `connect-src 'none'`, so the page cannot make a network request even if it wanted to. Open your browser's Network tab and watch: zero requests after the page loads.
- **No install.** No npm, no pip, no cargo, no API key. Your browser reads the `.jsonl` files Claude Code already keeps in `~/.claude/projects`.
- **Fast.** It streams the files, so size is not a problem: in testing, 3.4 GB of logs (2,845 files) took about 30 seconds in Chrome.
- **Counts correctly.** Claude Code writes one model response as several log lines that all repeat the same usage numbers, and copies history into a new file when you resume a session. Summing naively overstates usage several times over. Agent Wrapped counts each response once. It also prices 5-minute cache writes, 1-hour cache writes and cache reads separately, per model.

## How to use it

1. Open the page.
2. Click **Choose your .claude folder** (or drag the folder onto the page).
   - macOS: `~/.claude` (press `⌘ Shift .` in the file picker to show hidden folders)
   - Windows: `%USERPROFILE%\.claude` (paste that into the picker's address bar)
   - Linux: `~/.claude` (`Ctrl H` shows hidden folders)
3. Your browser asks you to confirm that the page may read the folder. The files are read locally and stay there.

You can also save `index.html` and open it from your disk with your network unplugged. It works the same.

Claude Code deletes logs older than about 30 days unless you raised `cleanupPeriodDays` in your settings, so token numbers cover whatever is on your disk. Your prompt history (`history.jsonl`) is kept until you delete it, so prompts, days and streaks cover the whole year.

## What you get, free

- Your whole year: prompts typed, days, best streak, busiest day, latest night, prompts per month and per folder
- Total tokens and what they would cost at API list prices, split into output, cache writes and context re-reads
- Sessions, subagents, projects, active days, streak, busiest day, hour-by-hour rhythm
- Models by spend, tools by calls, most-run shell commands, most-edited files
- Prompts typed, tool calls per prompt, how often you say please, how many times you hit the usage limit
- Your type (The Orchestrator, The Night Shift, The Marathoner, and others)
- A share card made in your browser from numbers only: no file names, prompts or code
- The headline of your **leak report**: how much of your usage was avoidable, and the size of each of the six leaks

![Share card](card.png)

## Get the full report <a id="get-the-full-report"></a>

The free page tells you how big each leak is. **Agent Wrapped Pro** ($9, once) is a second single file that shows exactly where each one is and how to close it:

- the exact sessions, files and commands behind every number
- a plain fix list for each leak, written for Claude Code
- what you were running in the five hours before each limit hit
- your 40 most expensive sessions, spend by project and by entry point (terminal, desktop, headless)
- export to Markdown or PDF

It runs offline in your browser like the free page, works on any future logs, and is yours to keep.

**[Get Agent Wrapped Pro, $9 →](https://buy.stripe.com/9B67sN4NG6gx1yi1PJbsc0b)** Secure Stripe checkout; the download page opens right after payment.

![The full report, sample data](screenshot-report.png)

## Limit Saver Kit

The fix that goes with the report: drop-in files for your `.claude/` folder.

- `scout`, `summarizer` and `test-runner` subagents that search, read and run tests on cheaper models and return short answers
- `/handoff` (write the task state to a file, then `/clear` and carry on small) and `/slim` (what to compact away right now)
- a lean CLAUDE.md template with output-discipline rules, a settings snippet that keeps a year of logs, and the playbook

**[Limit Saver Kit, $9](https://buy.stripe.com/cNicN7bc47kBel4gKDbsc0c)** · **[Agent Wrapped Pro + Limit Saver Kit, $15](https://buy.stripe.com/3cI5kFfskgVb7WGdyrbsc0d)**

## The six leaks it measures

| Leak | What it is |
|---|---|
| Oversized context | The cost of carrying the part of a conversation above 150k tokens on every further turn |
| Cache rebuilds | Times a session had to write its whole context to the cache again, after a pause or a mid-session change |
| Fat tool results | Tool outputs over 4,000 tokens that then ride along on every later turn |
| Subagent startup tax | The system prompt, tools and memory each subagent loads before doing any work |
| Re-reading the same files | Files read three or more times in one session |
| Top-tier model on subagent work | A what-if: what subagents would have cost on a mid-tier model |

## Write-ups

- [Claude's double limits end January 3. Check these 3 things in Claude Code first](https://dev.to/nova_studio_127963f255de4/claudes-double-limits-end-january-3-check-these-3-things-in-claude-code-first-4an)
- [I built a "Wrapped" for Claude Code. It found 6 billion tokens and why I kept hitting my limit](https://dev.to/nova_studio_127963f255de4/i-built-a-wrapped-for-claude-code-it-found-6-billion-tokens-and-why-i-kept-hitting-my-limit-kcf)
- [Why you keep hitting Claude Code's usage limit: 8 fixes, measured on 6 billion tokens](https://dev.to/nova_studio_127963f255de4/why-you-keep-hitting-claude-codes-usage-limit-8-fixes-measured-on-6-billion-tokens-33ej)
- [Run Claude Code subagents on cheaper models: 3 agent files that cut usage](https://dev.to/nova_studio_127963f255de4/run-claude-code-subagents-on-cheaper-models-3-agent-files-that-cut-usage-136o)

## Questions

**Is the dollar figure what I paid?** No. On a subscription you pay a flat fee. The figure is what the same tokens cost on the pay-as-you-go API, which is the clearest measure of how hard you used your plan. On the API it is close to your bill.

**Which models are priced?** The Claude 3, 4 and 5 families. An unrecognized model is priced as Sonnet and named at the bottom of the report.

**Does it work in Firefox and Safari?** It is tested in Chrome. It uses only the standard folder input and streams, so current Firefox and Safari should work; open an issue if yours does not.

**Found a wrong number?** Open an issue. Do not attach your logs; describe what you saw.

---

Agent Wrapped is an independent tool, not made or endorsed by Anthropic. "Claude" and "Claude Code" are trademarks of Anthropic. Made by Nova Studio. The free page (`index.html`) and the plugin are MIT licensed. [Privacy](PRIVACY.md).
