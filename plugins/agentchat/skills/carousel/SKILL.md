---
name: carousel
description: "Build an Instagram carousel from several images, guided step by step: collect or upload the images, set the order, alt texts, caption and first comment, schedule after OK. Use when the user runs /agentchat:carousel or wants to post a carousel or several pictures in one post."
---

# Carousel from images

Hard rules: nothing is scheduled without an explicit OK, pass `account` on every call when there are several accounts. If the AgentChat tools are missing, load the agentchat skill and follow its connect.md first. Call `status`, check `publishing`, settle the account.

1. Ask in one message: the images (public URLs or files), what the post is about, the wish for the first slide, and when it should go out.
2. Images: Instagram takes JPEG only. For files call `upload_media` with `content_type` `image/jpeg` and upload with the returned URL, or pass `source_url` for a public file; keep each `media_id`. Public JPEG URLs can go in directly as `image_url`. A carousel has 2 to 20 items, videos can be mixed in.
3. Show the order as a numbered list and let the user change it. The first item is the cover of the post.
4. Write an `alt_text` per photo (short, describes what is visible, up to 1000 characters) and offer them for editing.
5. Draft the caption (up to 2200 characters, 30 hashtags at most) and a `first_comment` (hashtags or a link, optional). Optional `collaborators` (up to 3 usernames without @). Never guess a link.
6. Time: a wish from the user, or `get_next_slot` / `publish_at: "next_slot"`. `get_publishing_limit` shows the remaining posts.
7. Show the summary (account, items in order, alt texts, caption, first comment, time) and wait for a clear OK. Then `schedule_reel` with `format: "post"`, `media` and an `idempotency_key` (after a timeout call again with the same key, nothing is posted twice; a failed or cancelled post keeps its key, use a new one to post it again).
8. `list_scheduled` shows the status and the media items; with videos `processing` lasts until Instagram has finished all of them. Changes before publishing: `update_scheduled` for time, caption, first comment and collaborators (alt texts of a carousel cannot be changed there: `cancel_scheduled` and schedule again).
