---
name: reel
description: "Set up a comment keyword automation for one Instagram reel, guided step by step: ask the four questions, find the reel, build a draft, show the preview, go live after OK. Use when the user runs /agentchat:reel or wants a new automation for a reel."
---

# Automation for a reel

Hard rules: ask before anything goes live, never guess a link, pass `account` on every call when there are several accounts. If the AgentChat tools are missing, load the agentchat skill and follow its connect.md first. Load the agentchat skill and its new-reel.md for all details.

1. Ask in one message what you do not know yet, with a default for each: keyword (for example GUIDE), link (never guess it), link only for followers (`follow_gate`, default no), email first (`email_gate`, default no), which reel (latest, another, or not online yet with planned time and first words of the caption).
2. Find the reel with `list_posts`. A reel that is not online yet: `next_post: true` with `reel_caption` and/or `reel_publish_at`.
3. Build the draft with `create_automation` (trigger `comment`), then show `preview_automation` and `test_automation`: exactly what a commenter gets.
4. After a clear OK, go live. Optionally run it on comments that are already there with `run_automation_on_existing_comments` (dry run first).
