# Hailyo for Claude

B2B lead generation and cold email from your own mailboxes: find leads that fit your offer, write personalized sequences, review replies, and see who engages with your competitors.

Hailyo is a B2B lead generation and cold email tool that runs from your own mailboxes. Describe your business and offer once; Hailyo finds leads that actually fit, writes personalized outreach in your voice, and helps you handle the replies.

It also has an Ads & social side: it watches your competitors and shows the people who engage with their ads and posts, so you can reach a warm audience or send it to Meta as a custom audience.

You stay in control. Finding leads shows the credit cost first. Sequences start as drafts with a real preview email, and each email waits for your approval in Review unless you deliberately turn on Autopilot. Nothing is sent, spent or removed without your clear yes in the chat.

What you can do from chat:
- Find and save B2B leads by role, industry, location and company size
- Research a lead's company and decide if they are a fit
- Create and edit multi-step cold email sequences
- Start, pause and monitor sequences and Autopilot
- Read replies, draft answers and send the ones you approve
- Check stats, sent emails and mailbox health (warm-up, pauses, domain status)
- Add competitors and review the people engaging with them
- Approve or skip people and build targeting packs
- Keep a block list so some companies are never contacted

Multiple workspaces (separate businesses) are supported and kept apart. Connecting mailboxes and calendars, and sending rules, stay in the Hailyo dashboard.

## Install

Add the marketplace once, then install the plugin:

```bash
claude plugin marketplace add ravinaro
claude plugin install hailyo@ravinaro
```

(Use the repository location or path you host `ravinaro` from in place of `ravinaro` when adding it.) The first time Claude uses the connector, a browser window opens so you can sign in to Hailyo with OAuth. No API key or password is stored in this plugin.

## What this plugin contains

- A remote MCP server connection to `https://app.hailyo.com/api/mcp` (Streamable HTTP, OAuth 2.1 with dynamic client registration).
- One skill, `find-leads-and-send-outreach`, that teaches Claude the correct order of steps for Hailyo.

## Example prompts

- Find 25 B2B leads that fit my offer in the US and show me who they are before saving them.
- Write a 3-email cold outreach sequence for these leads and show me a real example.
- Summarize today's replies and draft answers to the interested ones.

## What you can do

- Find B2B leads that match your ideal customer and offer
- Research a lead's company before you reach out
- Write personalized cold email sequences from your business facts
- Preview real emails before anything is sent
- Send from your own connected mailboxes with approval in Review
- Triage replies and draft responses
- Monitor mailbox and domain health and warm-up
- See people engaging with competitors' ads and social posts
- Build targeting packs and Meta custom audiences

## Permissions and data

- The plugin only connects to `https://app.hailyo.com/api/mcp`. It runs no local code, hooks or scripts and reads no files or environment variables on your machine.
- Claude calls Hailyo tools on your behalf with the account you sign in with. Anything that spends credits, sends messages, publishes content or deletes data asks for your confirmation first.
- Privacy policy: https://www.hailyo.com/privacy/
- Terms of service: https://www.hailyo.com/terms/

## Support

Documentation: https://www.hailyo.com/connect-ai/
Support: https://www.hailyo.com/contact/ (hello@hailyo.com)

License: MIT
