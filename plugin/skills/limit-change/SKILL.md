---
name: limit-change
description: Find out whether the user's Claude usage limit really feels smaller because they use more, or because a temporary offer ended. Compares their own usage per active day across periods from the session logs on this machine. Use when the user says their limit shrank, that they hit the limit sooner than last week, or asks what changed after the holiday double usage offer ended on January 3, 2027.
---

# Did the limit change?

Compare the user's own usage per active day across periods and say plainly what it shows. Read only; change nothing.

Background: Anthropic's holiday 2026 offer counted usage at half rate on most paid plans, from December 21, 2026 at 11am Pacific time to January 3, 2027 at 4pm Pacific time. After it, the same work fills the usage bar twice as fast as during the offer, which is the normal rate. If the user asks about a different date, use the periods before and after that date instead, and check for an announcement before calling it an offer.

1. Find the session logs: the `.jsonl` files under the projects folder inside the user's Claude Code data folder. Say which dates they cover. Logs are kept for about 30 days by default, so the earlier period may be missing; say so if it is.
2. Add up usage with a short script that reads the files line by line. Never load whole log files into the conversation. Take only dates, model names and token counts; do not print prompts, code or file contents.
3. Count tokens once per message id. One response is written as several log lines that repeat the same numbers, and resumed sessions copy earlier history.
4. Weigh the tokens, because cached ones count for much less: new input 1, five-minute cache writes 1.25, one-hour cache writes 2 (the logs record the two separately), cache reads 0.05, output 5. Keep a separate count per model family, because bigger models use up a limit faster than smaller ones.
5. Work out the weighted usage per active day before the offer, during it and after it. Leave out December 21 and January 3, since both rates applied on those days. Leave out today if it is still in progress and there are other days in the period.
6. Give the answer first, in one sentence, then a small table with the active days and the usage per day for each period, with the period before the offer set to 100:
   - about the same as before the offer (80 to 125): the limit fills about as fast as it did then; it only feels faster than during the offer
   - higher than 125: the user does more per day now, and that explains a limit that fills sooner; name the model or the kind of session that grew most
   - lower than 80 while the limit still fills sooner: neither the end of the offer nor these logs explain it; mention chats and other computers, which draw on the same limits and are not in these logs, and suggest sending the numbers as feedback in Claude Code
   - if the offer is still running: say what to expect when it ends instead
7. If a period has fewer than three active days, call the result a first look.

Say that Anthropic does not publish the exact formula behind plan limits, so the comparison is a guide and not the user's exact bar. If usage grew, offer to run the leak check from this plugin to find out where.

This plugin is an independent tool, not made or endorsed by Anthropic.
