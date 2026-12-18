# Numbers, contacts and export

Goal: answer "how is it going" with real numbers from the tools, never estimated ones.

## Funnel

`stats` (optional `days`, default 30) returns per automation:

- `triggered`: comments or messages that matched.
- `dm_sent`, `button_tapped`.
- `gated`, `gate_passed`: at the follower check, and passed it.
- `email_asked`, `email_captured`, `email_expired`.
- `link_sent`, `clicked`, `followed_up`.
- `errors`, `skipped`, `skipped_other_tool` (already answered by another tool).

Report a few useful ratios, for example clicked of link_sent, or how many stopped at the follower check. `get_automation` shows one automation in full with its funnel.

## Instagram insights

- `post_insights` (optional `media_id`, otherwise the latest `limit` posts) returns views, reach, likes, comments, shares, saved, reposts and total_interactions. Reels also get `avg_watch_time_s`, `total_watch_time_s` and `reels_skip_rate` (percent of views skipped in the first 3 seconds); crossposted reels get `facebook_views`.
- `post_insights` with `sort_by` (`views`, `reach`, `likes`, `comments`, `shares` or `saves`, without `media_id`) looks at the latest 50 posts and returns the best `limit`, highest first. Use it for top and flop.
- `account_insights` (`days` 1 to 30, optional `demographics`) returns account totals, reach per day and, if asked, the audience by age, gender, country and city.
- Instagram has no retention curve in its API. Numbers can be up to 48 hours late. If the tool says insights are not allowed, the user reconnects the Instagram account once at https://agentchat.georgkinzel.de/app/connections and allows insights.

## History over time

`get_insights_history` returns the numbers AgentChat recorded once a day, oldest first, so you can compare weeks and see growth or a drop. Without `media_id` it returns account numbers of every connected platform, with `media_id` one post or video. Optional `platform`, `metric` and `days` (1 to 400, default 30). It includes the Instagram followers and YouTube subscribers of each day. A value is recorded around 03:00 UTC and covers the 24 hours before, so it mostly shows the day before. Recording starts with the first daily run after connecting. Only the Instagram account numbers (not followers) of the last 90 days are fetched once, spread over the first nights; everything else cannot be filled in. Followers and subscribers are totals: compare the first and the last day, never add days up. Reach counts people anew every day, so do not add it up over days or channels.

## YouTube, TikTok and Facebook numbers

`platform_insights` with `platform` youtube, tiktok or facebook (optional `connection_id`, `video_ids`, `limit`, `days`):

- youtube: subscribers of the channel (`account`, missing if the channel hides them), views, likes, comments per video. With the analytics permission also watch time, `averageViewPercentage`, shares and subscribers gained.
- tiktok: followers and likes of the account, views, likes, comments and shares per video.
- facebook: page views, engagement and follows over `days`, plus plays, reach and watch time per reel.
- youtube with `retention: true` and exactly one `video_ids` entry: the retention curve (watch ratio per point of the video), shows where viewers drop off.
- `post_stats` with `ids` from create_post: one post on every platform side by side (`summary` views, likes, comments, shares).
- If the answer says a permission is missing, the user reconnects that platform once with `connect_platform`.

## Test several versions, post the best

1. Schedule two or three versions as Instagram trial reels: `schedule_reel` or `create_post` with `instagram.trial` `manual` (the owner shares the winner later in the Instagram app) or `auto` (Instagram shares it with followers if it performs well). Trial reels are shown to non-followers first.
2. After about 24 hours compare them with `post_insights`: views, `reels_skip_rate`, `avg_watch_time_s`, shares and saved matter most.
3. Name the winner with the numbers. With `manual` the owner shares it in the app (the API cannot do that), or post the winner as a regular reel and on the other platforms with `create_post`.

## Contacts

- `list_contacts` filters by `search`, `tag`, `follows`, `has_email`, `got_link`, `clicked`, `messaged`, `automation_id`, `since`, and without_tag (contacts that do not have that tag). All filters combine. `sort: "newest"` lists new contacts first, the default is last active first.
- Got a link but clicked none: `got_link: true, clicked: false`. Each contact carries `got_link` and `clicked` (null = no link sent or clicks are not counted).
- Both mean any link, no matter which. A flow can send several links, so never report `clicked` as clicks on one certain freebie. Clicks per message are in the flow stats of `get_automation`.
- `follows` is the result of the last check, and AgentChat only checks people who pass a follow gate. Many contacts are unknown: find them with `follows_checked: false` and never report them as "does not follow".
- `messaged` means they wrote or tapped a button. It does not mean they follow the account.
- ManyChat imports bring tags with a date such as `link_clicked (2026-10-07 16:33:21)`. `tag_group: "link_clicked"` finds all of them at once.
- `get_contact` shows runs and history of one person.
- `update_contact` sets tags (`add_tags`, `remove_tags`), email or a note.

### CRM fields (leads)

Every contact also has CRM fields: `einstufung` (agentur, produkt, egal, offen), `einstufung_grund` (short reason), `status` (gefragt, geantwortet, übergeben, eingeladen, gebucht, gespräch_war), `antworten` (question/answer pairs with time), `profil` (object with public profile data such as bio, business, branche, website) and `quelle` (comment keyword or reel; filled from the first automation if empty).

- `update_contact` sets them, `add_antworten` appends answers, `null` clears a field.
- `update_contacts` writes up to 500 contacts in one call (`updates: [{contact, einstufung, einstufung_grund, profil, quelle, ...}]`); unknown contacts and invalid values come back under `failed`, the rest is saved.
- `list_contacts` filters with `einstufung` (offen also matches contacts without one), `status` (none = no status yet), `quelle` (part of it) and `has_profil`; several values separated by comma, for example `einstufung: "agentur", status: "übergeben"`.
- The contacts export carries all CRM fields.

## Activity

`activity` lists the latest events, filter with `kind` (for example `error`, `dm_out`, `comment_in`), `automation_id` or `contact`.

## Setter funnel

`setter_funnel` shows where leads drop off: contacts who got a DM from an automation in the period (`days`, default 30), then dm_sent → asked → answered → classified (agentur, produkt, egal) → handed_over (übergeben or eingeladen) → booked → call_held, each with `of_previous_pct`. It counts the CRM `status` and `einstufung` of each contact once. Narrow it with `automation_id`, `media_id` or `keyword`, or split it with `by: "automation"` or `by: "reel"`. Show it as a short table, biggest drop first.
## Top leads

For "who are my best leads": `list_contacts` with `einstufung: "agentur"` (or `"agentur,produkt"`) and `status: "none,geantwortet"`. Show username, einstufung_grund and quelle as a short table. With `format: "csv"` the same list comes back as CSV to save. Never message these contacts from here: the user writes to them in the Instagram app.

## Export

- `export_data` with `table` (contacts, automations, runs, events, clicks, scheduled_posts, videos) returns the rows as CSV directly, optional `since`.
- Without `table` it lists the REST download URLs. They need the API key as header `Authorization: Bearer <key>`, never in the URL.
- One export per account runs at a time. If a second one is refused (REST answers 429), wait until the first is done and try again.
