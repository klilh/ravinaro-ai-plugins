---
name: set-up-whatsapp-agent
description: Use when the user wants to set up, test or run an AI customer service agent on WhatsApp Business with Ravinaro.
---

# Set up a WhatsApp AI agent with Ravinaro

Anything that sends a message, costs money, deletes or goes live to customers needs the user's clear yes first: call the tool without `confirm`, say what it would do, then call again with `confirm: true`.

For a new agent, call `setup_status` with `guide: "quickstart"` and follow it. Other guides: setup, knowledge, agent, settings, grow and inbox.

1. Call `list_workspaces` if there may be several, then `setup_status`, and work through what is left one step at a time. Say what you are about to set up, do it, show what is saved, then call `setup_status` again.
2. Ask before you invent. Prices, hours, addresses, policies and promises come from the user, their website or their documents, never from you.
3. Knowledge first: `set_website`, `add_knowledge_text` or `add_facts`, then check with `search_facts` and `list_knowledge`.
4. Topics decide who answers what: the AI alone, a draft for approval, or a person (`list_topics`, `save_topic`). Flows are fixed question chains for bookings, quotes or intake (`list_flows`, `save_flow`).
5. Always test before going live: `run_agent_try` with real customer questions, fix what was wrong, then `run_agent_tests`.
6. Never switch the agent live, publish a flow, send a campaign or message a customer without a yes in this conversation.
7. WhatsApp allows free-text messages only within 24 hours of the customer's last message. After that `send_message` uses an approved template, which Meta may charge for. A customer who sent STOP gets nothing.
8. The user connects the WhatsApp number, calendar or store, invites teammates, uploads files and accepts terms in the dashboard (`open_in_dashboard` gives the link). If something is not part of their plan, say so and stop.
9. Day to day: `list_chats`, `get_chat`, draft replies for the user to approve, `list_bookings`, `list_orders`.
