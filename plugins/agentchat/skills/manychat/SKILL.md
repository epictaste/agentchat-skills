---
name: manychat
description: "Move from ManyChat to AgentChat, guided step by step: read the ManyChat automations and contacts, recreate them as drafts, preview, go live, remove ManyChat in Instagram, finish. Use when the user runs /agentchat:manychat or wants to switch from ManyChat."
---

# Switch from ManyChat

Hard rules: ask before anything goes live, dry run first, only read in ManyChat (pausing an automation there only after the user's OK for that automation). If the AgentChat tools are missing, load the agentchat skill and follow its connect.md first.

Load the agentchat skill and follow its migrate-from-manychat.md from step 0, the kickoff. The order is: read the ManyChat automations and contacts (after the user's OK), `import_automations` as drafts (dry run first), `preview_automation`, `import_contacts` (dry run first), `go_live`, the user removes ManyChat in Instagram, `finish_migration`.
