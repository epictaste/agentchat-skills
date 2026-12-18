# DM links: people who write on their own

Goal: someone writes a DM without commenting first, often one word from a TikTok video, and gets the right link. Real requests reach the owner.

The active automations of the account are the list. A new automation counts right away, nothing is set up per word. An exact word gets its link without AI. Typos and whole sentences go to AI, which only picks: link, owner or nothing. It never writes text to the person, and when in doubt it picks owner.

## Set it up

1. `dm_links` without arguments: shows `mode`, the known `words`, `text_sent` (the message before the link button) and `ai`. `ai: "no_key"` means there is no Anthropic API key, `key_error` means Anthropic rejects it or its credit is used up (`ai_error` says which). In both cases only exact words work. The owner brings their own key, creates it at https://platform.claude.com/settings/keys and adds it in the dashboard (Settings > AI setter). Never ask for the key in the chat.
2. Check the words with the user. A word is missing? The automation has no keyword and its caption does not ask for one: add it with `update_automation` and `keywords`.
3. `dm_links` with `mode: "trial"`: decides and logs, sends nothing.
4. After some days `dm_links` again and go through `decisions` together. `action: "owner"` filters the people who need the owner.
5. `mode: "on"` only after an explicit OK. From then on real people get the link.

`text` changes the message before the link (null = default in the account's language), except for automations with a flow. A note that the reply is automatic is always added, Meta asks for it. `daily_limit` caps the AI calls per day.

## What to expect

- No follower check on this way. An email question of the automation still comes first. No reminder is sent.
- An automation with a flow starts its flow with its own first message plus the automatic note, without the opening button. Later steps follow as usual. In `words`, `link_url` is what the person gets right away; `flow: true` with `link_url: null` means the flow starts with a menu or a question.
- Flows, the AI setter, DM automations and "I did not get the link" come first. After the owner wrote to someone, AgentChat stays out of that conversation for 24 hours.
- Asked again for a link that was already sent: once more as plain text, then it goes to the owner.
- Requests for the owner: no reply to the person. The owner gets one collected email, at most every 3 hours. The messages are in the dashboard (Settings > DM links) and in `decisions`. Help with the answers: [inbox.md](inbox.md).
- In `activity`: `dm_link` is one decision, `via` says how it was made (word, ai, rule, limit, error).
