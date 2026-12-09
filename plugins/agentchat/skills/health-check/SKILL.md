---
name: health-check
description: "Check the AgentChat setup and find what is broken or missing: connections, failed automation runs, reels without an automation, publishing limit. Use when the user runs /agentchat:health-check or asks whether everything works, why nothing is answering or what needs attention."
---

# Health check

Read only: this skill changes nothing. If the AgentChat tools are missing, load the agentchat skill and follow its connect.md first. Pass `account` on every call when there are several accounts, and check each account the user cares about.

1. `status`: account, connection, webhooks, publishing and migration state, warnings. Note everything that is not ok.
2. `list_connections`: connected channels and their state. A connection with an invalid token or a missing permission needs `connect_platform` again (the user opens the link in the browser).
3. `list_automations`, then `list_runs` for each active automation with `since` (last 7 days): count the runs with errors per automation and name the error text that repeats.
4. `list_posts`: reels and posts with `automation_missing` are posts that get comments but have no active automation.
5. `get_publishing_limit`: posts published in the last 24 hours against the maximum, and reels already scheduled.
6. Answer as a short list, worst first. Each entry: what is wrong, the evidence from the tool, the next step (for example reconnect Instagram, create an automation for this reel, fix the link in this automation, wait until the limit resets). Name what is fine in one line. Do not fix anything yourself: changes with a live effect need the user's OK.
