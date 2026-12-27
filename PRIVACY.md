# Privacy

Agent Wrapped collects nothing.

- **The web page** (index.html) runs entirely in your browser. It reads the Claude Code session logs and prompt history in the folder you choose and keeps the results in that tab's memory. Its Content-Security-Policy (`default-src 'none'; connect-src 'none'`) stops it from making any network request, so your files and results cannot leave your machine. There are no analytics, cookies or trackers.
- **The Claude Code plugin** contains three instruction files (skills). They run inside your own Claude Code session, under your own permissions, and send nothing anywhere except through your normal Claude Code session. They never open configuration files that may hold keys or tokens.
- **The paid file**, if you buy it, works the same way as the web page. Payment is handled by Stripe, which receives what you enter at checkout; we receive the order details Stripe provides (such as your email address) and use them only to support your purchase.

Questions: open an issue at https://github.com/novastudio1shop-source/agent-wrapped/issues or email novastudio1.shop@gmail.com.
