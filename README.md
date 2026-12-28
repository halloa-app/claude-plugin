# Halloa for Claude

Ask Claude about your Halloa phone number, texts, contacts and travel eSIM data.

This plugin connects Claude to your own Halloa account and adds three skills. It is read-only: it can't send a text, make a call, buy a plan or change anything.

## Before you start

- You need a Halloa account. If you don't have one, you can create it on the page that opens when you connect.
- You must be the owner of the space you connect.

## Connect

- **Claude on the web, desktop or phone:** open the plugin's page, find Halloa under Connectors and press Connect.
- **Claude Code:** run `/mcp`, choose Halloa and sign in.

Sign in on Halloa's page, pick your space and press Allow.

## Try it

- "What does a week of eSIM data in Japan cost?"
- "How much data do I have left on my eSIM?"
- "What did the hotel text me yesterday?"
- "What did I miss on my Halloa number today?"

## Skills

| Skill | What it does |
| --- | --- |
| `travel-data` | Finds eSIM plans and prices for a trip |
| `my-esims` | Shows data left and when each eSIM ends |
| `catch-up-on-texts` | Finds and summarizes texts |

## Your data

- The plugin has no code of its own. It connects to `https://mcp.halloa.app/mcp`, and Halloa answers only for the account you signed in with.
- What Claude reads, including the texts and contacts it looks up, goes to Anthropic and is handled under Anthropic's terms.
- Texts can contain sign-in codes. Halloa holds back new texts that may contain one for about 10 minutes, but Claude can read older ones.
- Connect only if you started it yourself. If someone sent you a link to approve, close it.
- To stop, disconnect Halloa in Claude's connector settings.

Privacy policy: https://www.halloa.app/privacy

## Help and security

Write to support@halloa.app for help or to report a security problem.

## License

MIT. See [LICENSE](LICENSE).
