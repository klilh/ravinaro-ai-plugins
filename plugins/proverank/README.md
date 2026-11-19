# ProveRank for Claude

SEO audit tool and rank tracker that also measures AI search visibility (GEO) in ChatGPT, Claude, Perplexity and Google AI Overviews — and tells you exactly what to fix next.

ProveRank is an SEO audit tool and rank tracker built for search as it is now: Google plus AI answers. It audits your website, tracks your keyword rankings, and measures how visible your brand is in ChatGPT, Claude, Perplexity, Gemini and Google AI Overviews (generative engine optimization, or GEO). Then it tells you what to fix next, in order.

Ask in plain language: "why did my traffic drop?", "which keywords are almost on page one?", "do AI assistants recommend my competitors instead of me?" ProveRank answers from measured data. Values it has not measured yet are shown as not measured, never guessed.

What you can do from chat:
- Run a technical and on-page SEO audit and get a prioritized action list
- Track keywords and see rankings, movement and striking-distance opportunities
- Measure AI search visibility and your GEO score across AI engines
- Add competitors and compare keywords, backlinks and AI mentions
- Find keyword gaps and link opportunities
- Generate content briefs and an llms.txt file for your site
- Pull Google Search Console clicks, impressions and queries
- Create a shareable report for a client or your team

Anything that uses plan allowance (audits, AI checks, keyword research, briefs) is quoted first and only runs after you confirm. Connecting Search Console, billing and API keys stay in the ProveRank dashboard.

## Install

Add the marketplace once, then install the plugin:

```bash
claude plugin marketplace add ravinaro
claude plugin install proverank@ravinaro
```

(Use the repository location or path you host `ravinaro` from in place of `ravinaro` when adding it.) The first time Claude uses the connector, a browser window opens so you can sign in to ProveRank with OAuth. No API key or password is stored in this plugin.

## What this plugin contains

- A remote MCP server connection to `https://www.proverank.com/api/mcp` (Streamable HTTP, OAuth 2.1 with dynamic client registration).
- One skill, `seo-audit-and-ai-visibility`, that teaches Claude the correct order of steps for ProveRank.

## Example prompts

- Run an SEO audit of my website and list the 5 fixes that will help rankings most.
- Is my brand mentioned when people ask ChatGPT or Perplexity about my category? Show my AI visibility.
- Track my top keywords and show which ones are close to page one.

## What you can do

- Full technical and on-page SEO audit with a prioritized fix list
- Keyword rank tracking and striking-distance keywords
- Generative engine optimization (GEO) score and AI search visibility tracking
- Check brand mentions in ChatGPT, Claude, Perplexity, Gemini and AI Overviews
- Competitor and keyword gap analysis
- Backlink overview and link opportunities
- Content briefs and llms.txt generation
- Google Search Console data in chat
- Shareable client-ready reports

## Permissions and data

- The plugin only connects to `https://www.proverank.com/api/mcp`. It runs no local code, hooks or scripts and reads no files or environment variables on your machine.
- Claude calls ProveRank tools on your behalf with the account you sign in with. Anything that spends credits, sends messages, publishes content or deletes data asks for your confirmation first.
- Privacy policy: https://www.proverank.com/privacy
- Terms of service: https://www.proverank.com/terms

## Support

Documentation: https://www.proverank.com/connect-ai
Support: https://www.proverank.com/contact (info@proverank.com)

License: MIT
