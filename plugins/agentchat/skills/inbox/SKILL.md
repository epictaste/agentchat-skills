---
name: inbox
description: "Go through open Instagram comments and DMs, draft answers and send them after OK, guided step by step. Use when the user runs /agentchat:inbox or asks what came in, which comments or messages are unanswered, or wants to answer a comment or DM."
---

# Go through the inbox

Hard rules: nothing is sent without an explicit OK for exactly that text and person, pass `account` on every call when there are several accounts. If the AgentChat tools are missing, load the agentchat skill and follow its connect.md first. Call `status` and settle the account.

Instagram rules that decide how you can answer:
- One private reply per comment, only up to 7 days after the comment.
- A DM only within 24 hours after the person's last message or button tap.
- A public reply under a comment always works.

1. Ask only what you do not know: the period (default last 7 days) and whether comments, DMs or both.
2. Comments: `list_recent_comments` with `only_unanswered: true` and `since`. For context `get_comment` shows the post and the replies. Comments from before AgentChat was connected come from `list_comments` with a `media_id`.
3. DMs: `list_conversations` for the latest conversations, `list_messages` with `contact` for the history of one person. Mark conversations where the last message is incoming and older than 24 hours: no DM possible any more.
4. Group the items: needs an answer, can be skipped (thanks, emoji), cannot be answered by DM (outside the rules).
5. Draft one answer per item in the language of the person, short, casual, no dashes. Show a table: person, their message, your draft, channel (public reply, private reply, DM).
6. After the OK, per item the user approved: `reply_to_comment` (public), `reply_privately` (one DM to the author of the comment, optional `link_url` with `button_title`), `send_dm` (within the 24 hours, optional `buttons` or `quick_replies`). If a send is refused, say why and offer the next option.
7. Report what was sent and what stays open.
