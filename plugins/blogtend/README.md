# BlogTend for Claude

AI SEO blog writer that researches, writes and publishes articles to your WordPress, Shopify, Wix, Webflow or custom site — one post, in bulk, or on an auto-blogging schedule.

BlogTend is an AI SEO blog writer for your own website. Tell it what your business does and it plans, researches and writes search-optimized articles in your voice, then publishes them to WordPress, Shopify, Wix, Webflow or a custom site.

Use it for a single article, a bulk batch of up to 50 posts, or hands-off auto blogging on a schedule you choose. Every article is written from your site's own description and sources, with headings, internal links, meta title and description, images and FAQ sections ready for Google and AI answers.

Nothing goes live without your say-so. BlogTend shows you the cost and a preview first, and only publishes, starts an automation or spends credits after you confirm in the chat.

What you can do from chat:
- Find blog topics and keywords your site can realistically rank for
- Turn a title into a content brief, then into a full SEO article
- Edit an article ("make the intro shorter", "add a pricing FAQ") before publishing
- Publish as a draft, live post, scheduled post or update to an existing post
- Bulk-write a content cluster around one topic
- Set up, pause or change auto-blogging schedules per site
- Refresh posts that are losing rankings
- Submit new posts to Google for indexing
- Check credits, deliveries and what is coming up next

Works with multiple sites on one account; say which site you mean and BlogTend keeps them separate. Connecting a site, billing and API keys stay in the BlogTend dashboard, which the assistant links you to.

## Install

Add the marketplace once, then install the plugin:

```bash
claude plugin marketplace add ravinaro
claude plugin install blogtend@ravinaro
```

(Use the repository location or path you host `ravinaro` from in place of `ravinaro` when adding it.) The first time Claude uses the connector, a browser window opens so you can sign in to BlogTend with OAuth. No API key or password is stored in this plugin.

## What this plugin contains

- A remote MCP server connection to `https://www.blogtend.com/api/mcp` (Streamable HTTP, OAuth 2.1 with dynamic client registration).
- One skill, `write-and-publish-seo-articles`, that teaches Claude the correct order of steps for BlogTend.

## Example prompts

- Write an SEO blog post about "how to choose running shoes" for my site and show me a draft first.
- Suggest 10 blog topics my site could rank for, then write briefs for the top 3.
- Set up auto blogging: 3 SEO articles a week on my WordPress site, saved as drafts.

## What you can do

- Write long-form SEO articles from a keyword or title, in your site's voice
- Suggest blog topics and keyword ideas from your site and Search Console
- Publish to WordPress, Shopify, Wix, Webflow or a custom site as draft, live or scheduled
- Bulk-write up to 50 articles in one run
- Run auto-blogging schedules and pause or change them from chat
- Refresh older posts that are slipping in Google
- Request Google indexing for new posts

## Permissions and data

- The plugin only connects to `https://www.blogtend.com/api/mcp`. It runs no local code, hooks or scripts and reads no files or environment variables on your machine.
- Claude calls BlogTend tools on your behalf with the account you sign in with. Anything that spends credits, sends messages, publishes content or deletes data asks for your confirmation first.
- Privacy policy: https://www.blogtend.com/privacy
- Terms of service: https://www.blogtend.com/terms

## Support

Documentation: https://www.blogtend.com/help/connect-ai
Support: https://www.blogtend.com/contact (info@blogtend.com)

License: MIT
