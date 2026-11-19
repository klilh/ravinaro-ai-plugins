# ravinaro: Claude Code marketplace

Four Claude Code plugins that connect Claude to hosted products through OAuth-protected remote MCP servers.

| Plugin | What it does |
| --- | --- |
| `blogtend` | AI SEO blog writer that researches, writes and publishes articles to your WordPress, Shopify, Wix, Webflow or custom site — one post, in bulk, or on an auto-blogging schedule. |
| `proverank` | SEO audit tool and rank tracker that also measures AI search visibility (GEO) in ChatGPT, Claude, Perplexity and Google AI Overviews — and tells you exactly what to fix next. |
| `hailyo` | B2B lead generation and cold email from your own mailboxes: find leads that fit your offer, write personalized sequences, review replies, and see who engages with your competitors. |
| `ravinaro-whatsapp-agent` | Set up and run an AI customer service agent on WhatsApp Business by chat: answers customers from your own facts, takes bookings and orders, and hands off to a person when needed. |

## Install

```bash
claude plugin marketplace add <path-or-owner/repo-of-this-repository>
claude plugin install blogtend@ravinaro
claude plugin install proverank@ravinaro
claude plugin install hailyo@ravinaro
claude plugin install ravinaro-whatsapp-agent@ravinaro
```

Each plugin contains only a remote MCP server entry and one skill. You sign in with OAuth in your browser on first use; no credentials are stored in this repository. See each plugin's README for example prompts, permissions and support links.

## Development

Validate with `claude plugin validate --strict .` and each plugin with `claude plugin validate --strict ./plugins/<name>`. Each plugin folder is submitted to the Anthropic directory separately.

License: MIT
