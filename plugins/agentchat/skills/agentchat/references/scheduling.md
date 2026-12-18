# Publish and schedule reels, photo posts, carousels and stories

Goal: a reel, photo post or story goes online now or at a set time, optionally with its comment automation attached.

## Check first

`status` shows `publishing.enabled` and `publishing.permission`. If publishing is not enabled on the server, say so and stop. If the permission is `missing` or `unknown`, the user reconnects the Instagram account once at https://agentchat.georgkinzel.de/app/connections (Reconnect) and allows publishing.

`get_publishing_limit` shows how many posts Instagram still allows in the next 24 hours.

Several accounts in `status`: settle which account the reel goes to (ask if the request does not say) and pass `account` on `upload_video`, `schedule_reel` and the automation. A reel posted to the wrong account cannot be moved.

## Steps

1. Video source:
   - Local file: `upload_video` returns a one time `upload_url` (1 hour, MP4 or MOV). Upload with `curl -T reel.mp4 -H "Content-Type: video/mp4" "<upload_url>"`. Use the returned `video_id`. One upload per account at a time: wait until the upload finished before starting the next one.
   - Public URL: pass `video_url` directly.
   - Photos: `upload_media` with `content_type` `image/jpeg` (JPEG only, Instagram rejects PNG) returns an upload URL and a `media_id`, or pass `source_url` and the server fetches a public https file itself. Use the `media_id` as `image_id` or as an entry of `media`. Or pass a public `image_url`.
   - Cover from a local JPEG: `upload_media` the same way, then `cover_image_id` in `schedule_reel` (or `instagram.cover_image_id` in `create_post`). For YouTube pass it as `youtube.thumbnail_image_id` (max 2 MB, verified channels only). One image can serve both in the same `create_post` call. It is deleted once no open post needs it, so upload it again for a later call.
2. Agree on caption, time (`now` or ISO with time zone, for example `2026-10-20T18:00:00+02:00`), cover and whether it is a trial reel.
3. Optional automation: same fields as in [new-reel.md](new-reel.md), it attaches to exactly this reel once it is live.
   `publish_at` also takes `next_slot`, the next free slot of the posting schedule (see Posting slots).
4. Show a summary and ask for an explicit OK. Then `schedule_reel` with an `idempotency_key` (any unique text for this post): after a timeout call it again with the same key, nothing is posted twice. A failed or cancelled post keeps its key: to post it again, use a new key.
5. `list_scheduled` shows the status. Publishing happens at most 2 minutes after the set time. Uploaded files are deleted after publishing, cancelling or failing.

## Format: reel, post or story

`schedule_reel` takes `format`:
- `reel` (default): the video as a reel.
- `post`: with `image_url` (public JPEG) a photo post. With a video Instagram only publishes reels, so it becomes a reel that also shows in the feed.
- `post` with `media` (2 to 20 items, photos and videos mixed, each a `media_id`, `image_url` or `video_url`, optional `alt_text` per photo): a carousel. It takes caption, `collaborators` and `first_comment`, but no cover, trial or `share_to_feed`. With videos in it Instagram processes each one first: status `processing` is normal, the carousel goes out once all are ready.
- `story`: video or `image_url`, gone after 24 hours. No caption, no cover, no stickers (link, poll) through the API, and no automation attaches to it. Story replies are handled by an automation with the story reply trigger.

## Extras for Instagram posts

- `collaborators`: up to 3 usernames without @ (reels, photo posts, carousels). Instagram may refuse the invitation, then the post fails with Instagram's error.
- `alt_text`: one photo post only, up to 1000 characters. In a carousel it goes on each item.
- `first_comment`: posted as a comment right after publishing (hashtags, a link), not for stories. If it fails the post stays live and the error shows in `list_scheduled`.
- `update_scheduled` with the `id` changes a post that is not published yet: `publish_at`, `caption`, `cover_image_id` or `cover_url` (reels), `first_comment`, `collaborators`, `alt_text`. Pass only what changes, an empty value clears. Needs an explicit OK. While the upload to Instagram runs, or after publishing, it fails: `cancel_scheduled` and schedule again.

## Posting slots

`set_posting_schedule` saves the usual slots of one platform: `weekdays` (`mon` to `sun`), `times` (HH:MM) and a `timezone` (for example Europe/Berlin). It replaces the earlier schedule of that platform, empty lists remove it, and it returns the next free slots. `get_next_slot` (`platform`, optional `count` up to 10) lists the next free ones; a slot counts as taken when a post of that platform is planned within 30 minutes of it. `publish_at: "next_slot"` in `schedule_reel` and `create_post` takes the next free one. Show the resulting time to the user before the OK.

## Several platforms at once

`create_post` plans one video for Instagram, YouTube, TikTok and/or a Facebook page in one call. `list_connections` shows what is connected and `available`; missing channels the user connects with `connect_platform` (the user opens the link in the browser where they are logged in to AgentChat, and logs in when asked). Each platform has its own object, for example `facebook: { format: "reel" | "post" | "story", description, title }`. Facebook reels must be 3 to 90 seconds, Facebook stories at most 60 seconds. AgentChat uploads to TikTok and Facebook exactly at `publish_at`. With `video_url` for YouTube, TikTok or Facebook an account can have at most 5 open posts that are not uploaded yet; for more, upload the file with `upload_video` and pass `video_id`. Ask for an explicit OK before `create_post`, like before `schedule_reel`.

- Facebook without video: `facebook.description` alone is a text post, with `image_url` or `image_id` (from `upload_media`) a photo post, with `link` a link post. `facebook.first_comment` posts a comment from the page right after publishing.
- TikTok photo post: `tiktok.image_urls` (1 to 35 public https URLs, JPEG or WEBP, no video source), text in `description`, `title` up to 90 characters. TikTok downloads the images itself and only from a domain verified in the TikTok developer portal.
- YouTube: `list_playlists` (optional `connection_id`) shows the playlists, pass the id as `youtube.playlist_id`. If `can_add_videos` is false, the channel has to be connected again with `connect_platform` (YouTube) and allowed to manage playlists. Existing channels need this once.
- `update_post` changes a post from `create_post` that is not published yet: `publish_at` and, inside the object of each platform, text, title, thumbnail, photos. Pass only what changes. The video of a video post cannot be replaced: `cancel_post` and `create_post` again. Needs an explicit OK.

Facebook pages also work as accounts for comment to DM automations (Messenger). On a page there is no follower check, no story replies and no publishing from the page account; pass `account` of an Instagram account for those.

## Reel scheduled somewhere else (Blotato, Instagram, Meta Business Suite)

AgentChat cannot see the other tool's schedule or its post ID. Create the automation in the same step as scheduling: `create_automation` with `next_post: true`, `reel_caption` (first words of the caption) and `reel_publish_at` (the planned time). Both together are the safest. If AgentChat is not reachable, do not schedule the reel; say so instead.

## Cancel

`cancel_scheduled` with the id, after the user's OK. An attached automation stays paused; delete it with `delete_automation` if it is not needed.
