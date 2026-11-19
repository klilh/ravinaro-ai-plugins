---
name: find-leads-and-send-outreach
description: Use when the user wants to find B2B leads, write cold email sequences, handle replies or see who engages with competitors using Hailyo.
---

# Find leads and send outreach with Hailyo

Nothing sends email, starts automation, spends lead credits or removes anything without the user's explicit yes. A tool called without `confirm` changes nothing and returns the cost or a preview to read back.

1. Call `list_workspaces` first. With more than one, pass `workspace` on every call, say which one you are in and ask when unclear. Never reuse a workspace for a different business.
2. Call `setup_status` (the side in view, each setup step, next action, credits). `switch_side` changes the side for everyone, so say so first.
3. The business comes first: `get_business`, then `save_business`, `save_offer` or `read_business_website`. Emails and fit decisions come from it. Use the user's own facts; never invent a service, customer, number or claim.
4. Mailbox and calendar connection, the business address and sending rules happen in the browser. Give the link and check again with `setup_status`.
5. Email leads: `find_leads` (say how many credits first, then poll with `search_id`), `save_to_list`, `create_sequence` (writes a draft), `preview_email` (show a real example), then `set_sequence_state` only after a yes. Each email still waits for approval in Review.
6. Autopilot sends without approval: `save_autopilot`, `autopilot_samples`, then `set_autopilot_state` with the warning read to the user.
7. After sending: `mailbox_health`, `stats`, `list_replies`, `draft_reply`, `send_reply` after approval.
8. Ads and social side: `add_competitor`, `list_signals`, `signal_insights`, `send_audience_to_meta` only after a yes.
