# Ravinaro WhatsApp Agent for Claude

Set up and run an AI customer service agent on WhatsApp Business by chat: answers customers from your own facts, takes bookings and orders, and hands off to a person when needed.

Ravinaro WhatsApp Agent is an AI customer service agent for WhatsApp Business. Set it up entirely by chat: point it at your website or paste your prices, hours and policies, and it builds a knowledge base the agent answers from. It never makes up prices or promises; it only uses facts you approved.

You decide who answers what. For each topic the AI can reply on its own, write a draft for you to approve, or hand the chat to a person. Add fixed flows for bookings, quotes or intake forms, then test the agent with real customer questions and fix what it got wrong before it goes live.

Day to day, use it as your WhatsApp inbox assistant: see chats that need you, draft replies, update bookings and orders, add contacts, and plan WhatsApp marketing campaigns with test sends first.

Safety built in: going live, sending messages or campaigns, publishing flows, spending money or deleting anything only happens after your clear yes in the chat. WhatsApp's 24-hour messaging window and opt-outs (STOP) are respected automatically.

What you can do from chat:
- Train the agent from your website, documents or typed facts
- Set topics, tone of voice and reply timing
- Build and test booking, quote and intake flows
- Run automatic tests and fix wrong answers
- Manage chats, contacts, bookings, orders and requests
- Write and submit WhatsApp templates
- Prepare campaigns and send test messages
- Check usage and performance

Connecting the WhatsApp number, calendars, online stores and billing stays in the Ravinaro dashboard, which the assistant links you to.

## Install

Add the marketplace once, then install the plugin:

```bash
claude plugin marketplace add ravinaro
claude plugin install ravinaro-whatsapp-agent@ravinaro
```

(Use the repository location or path you host `ravinaro` from in place of `ravinaro` when adding it.) The first time Claude uses the connector, a browser window opens so you can sign in to Ravinaro WhatsApp Agent with OAuth. No API key or password is stored in this plugin.

## What this plugin contains

- A remote MCP server connection to `https://www.ravinaro.com/api/mcp` (Streamable HTTP, OAuth 2.1 with dynamic client registration).
- One skill, `set-up-whatsapp-agent`, that teaches Claude the correct order of steps for Ravinaro WhatsApp Agent.

## Example prompts

- Set up my WhatsApp AI agent from my website and show me what it learned.
- Test the agent with 5 real customer questions and fix any wrong answers.
- Show today's WhatsApp chats that need a person and draft replies.

## What you can do

- Build a WhatsApp AI chatbot from your website, documents and facts
- Decide which topics the AI answers, drafts for approval, or hands to a person
- Create booking, quote and intake flows
- Test the agent with real questions before going live
- Manage chats, contacts, bookings, orders and requests
- Write and submit WhatsApp message templates
- Plan WhatsApp marketing campaigns with test sends
- Follow-ups and reply timing
- Usage and performance reports

## Permissions and data

- The plugin only connects to `https://www.ravinaro.com/api/mcp`. It runs no local code, hooks or scripts and reads no files or environment variables on your machine.
- Claude calls Ravinaro WhatsApp Agent tools on your behalf with the account you sign in with. Anything that spends credits, sends messages, publishes content or deletes data asks for your confirmation first.
- Privacy policy: https://www.ravinaro.com/privacy
- Terms of service: https://www.ravinaro.com/terms

## Support

Documentation: https://www.ravinaro.com/whatsapp-agent/docs/ai-assistants
Support: https://www.ravinaro.com/contact (info@ravinaro.com)

License: MIT
