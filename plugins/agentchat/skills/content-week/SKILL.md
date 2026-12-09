---
name: content-week
description: "Plan a week of posts across channels, guided step by step: check the posting schedule, fetch free slots, agree on medium, caption, first comment, keyword automation and crossposting per post, show one table, schedule after OK. Use when the user runs /agentchat:content-week or wants to plan the next days or the whole week of content."
---

# Plan a content week

Hard rules: nothing is scheduled without an explicit OK, never guess a link, pass `account` on every call when there are several accounts. If the AgentChat tools are missing, load the agentchat skill and follow its connect.md first. Load the agentchat skill for publishing details. Call `status`, check `publishing`, settle the account.

1. Ask in one message: which week, how many posts, which channels (`list_connections` shows what is connected), the topics or the material (video files, URLs or images per post).
2. Posting plan: `get_next_slot` per channel shows whether a schedule exists. If not, propose one (weekdays, times, time zone) and save it with `set_posting_schedule` only after the user agreed.
3. Slots: `get_next_slot` with `count` set to the number of posts per channel gives the free times. `get_publishing_limit` shows how many Instagram posts are still allowed in the next 24 hours.
4. Per post agree on: medium (reel, photo post, carousel, story), caption, `first_comment` (hashtags or link), optional keyword automation (keyword and link, with `next_post` and `reel_caption` so it attaches to this post) and the crossposts to YouTube, TikTok and Facebook.
5. Show one table: day and time, channel, medium, caption start, first comment, automation (keyword), crossposts. Wait for the OK or corrections.
6. After the OK schedule each post: `schedule_reel` for Instagram only, `create_post` for several platforms, with the slot time from step 3 or `publish_at: "next_slot"`. Upload files first with `upload_video` or `upload_media` when there is no public URL.
7. Check with `list_scheduled` and `list_planned_posts` and report what is planned. Changes later: `update_scheduled`, `update_post`, `reschedule_post`, only after the user asked for them.
