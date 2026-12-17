# MailProbe plugin for Claude Code

Verify email addresses from Claude Code, in real time and without sending anything to them: whether an address exists and can receive mail, disposable and role-based addresses, likely typos. MailProbe is hosted in the EU.

## What it contains

- **The MailProbe MCP server**, `https://api.mailprobe.dev/mcp`, run by MailProbe. Nothing runs on your computer: the plugin connects Claude Code to this server. Its two tools:
  - `verify_emails` verifies 1 to 20 addresses per call. Each address actually probed costs one credit of your account.
  - `get_credits` returns the credit balance of your account, for free.
- **The `mailprobe` skill**, which tells Claude how to read a result, what a call costs and how to go through a list.

## Setup

1. Create an account on [mailprobe.dev](https://mailprobe.dev). A new account starts with 100 credits.
2. Create an API key, which starts with `mp_live_`, under **Developer** in your account.
3. Enable the plugin. Claude Code asks for the key and keeps it in the credential store of the system, not in a settings file. To change it later: `/plugin`, **Installed** tab, mailprobe, **Configure options**.

## Data

- The addresses Claude verifies are sent to `https://api.mailprobe.dev/mcp`, with your API key in the `Authorization` header. MailProbe processes them in real time, on OVHcloud servers in France, and does not store them once the response is sent. No result is cached or reused.
- Technical logs keep the domain of an address, never the address itself, for up to 90 days.
- [Privacy policy](https://mailprobe.dev/privacy/) · [Terms of service](https://mailprobe.dev/terms/)

## Support

Open an [issue](https://github.com/mailprobe/mcp/issues) or write to contact@mailprobe.dev.

## License

MIT.
