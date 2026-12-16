---
name: find-leads-and-send-outreach
description: Use when the user wants to find B2B leads, write cold email sequences, handle replies or see who engages with competitors using Hailyo.
---

# Find leads and send outreach with Hailyo

Sending email, starting an Autopilot, spending lead credits and deleting need the user's explicit yes: called without `confirm`, such a tool changes nothing and returns the cost or a preview to read back. An Autopilot, a step set to send without approval and AI answers then keep working on their own until paused; say so before the user turns one on. Saving drafts and settings, watching a competitor and switching the side happen at once, so do them only when asked.

For a fuller guide on any topic, call `setup_status` with `guide: "list"` and then the guide's id.

## Contacts and their rights

- Sources: the public web (a company's own site, public listings and profiles), licensed public-review data, public comments and posts through platform APIs or public data providers, and contact-data providers. A lead's card shows the source links it has.
- Lawful basis: the user's business decides who to contact and why that is lawful. It accepts the sending rules before anything is sent. For EU and UK contacts it records its legitimate interest in its own words (`eu_uk_note`); never write that reason for them.
- Opt-out: every cold email says how to opt out, by a reply saying no or an unsubscribe link. An opt-out stops all further emails from that business. When someone asks to be left alone, add them with `add_to_block_list` and never argue. Someone who unsubscribed can never be taken off the list.
- Removal: anyone can have their data erased, and every Hailyo sender blocked, at hailyo.com/remove-my-data.
- Ads & social reads only what people did in public around profiles and topics the user chose. They are told by Hailyo's public privacy policy and its Remove my data page, which say what is read and how to be taken out; they get no individual message. Do not use it to follow a private individual, and do not try to work out who a masked person is.

## Order of work

1. Call `list_workspaces` first. With more than one, pass `workspace` on every call, say which one you are in and ask when unclear. Never reuse a workspace for a different business.
2. Call `setup_status` (the side in view, each setup step, next action, credits). `switch_side` changes the side for everyone, so say so first.
3. The business comes first: `get_business`, then `save_business`, `save_offer` or `read_business_website`. Emails and fit decisions come from it. Use the user's own facts; never invent a service, customer, number or claim.
4. Mailbox and calendar connection, the business address and sending rules happen in the browser. Give the link and check again with `setup_status`.
5. Email leads: `find_leads` (say how many credits first, then poll with `search_id`), `save_to_list`, `create_sequence` (writes a draft), `preview_email` (show a real example), then `set_sequence_state` only after a yes. Each email still waits for approval in Review.
6. Autopilot sends without approval: `save_autopilot`, `autopilot_samples`, then `set_autopilot_state` with the warning read to the user.
7. After sending: `mailbox_health`, `stats`, `list_replies`, `draft_reply`, `send_reply` after approval.
8. Ads and social side: `add_competitor` for a business or topic the user named, then `list_people`, `signal_insights`, `approve_people` after the quote and a yes, and `send_audience_to_meta` only after a yes.
