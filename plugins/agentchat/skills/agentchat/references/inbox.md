# Comments and DMs by hand

Goal: read what came in and answer single comments or people yourself, next to the automations.

## Read

- `list_recent_comments` (optional `since`, `until`, `limit` up to 200, `only_unanswered`): comments on all posts that AgentChat received, newest first. `answered` is true if AgentChat replied under it or sent a private reply or an automation DM. Comments from before AgentChat was connected are not in it: use `list_comments` with a `media_id` for those.
- `get_comment` with `comment_id`: the comment, its post and the replies under it, read live.
- `list_conversations` (optional `limit` up to 50, `since`): DM conversations, most recently active first, with the last message. Only the most recent ones are available.
- `list_messages` with `contact` (optional `limit` up to 200, the newest ones): the messages of one person, oldest first, with direction. It comes from the DM history AgentChat stored plus what it sent.
- `list_runs` with `automation_id` (optional `state`, `since`, `limit`): one run per person who went through the automation, with state, error, button taps and clicks.

## Answer

All of these reach real people. Show the text and the recipient, then ask for an explicit OK for each batch.

- `reply_to_comment` with `comment_id` and `text`: public reply under the comment.
- `reply_privately` with `comment_id` and `text` (optional `link_url` plus `button_title`, up to 20 characters): one DM to the author of the comment. Instagram allows exactly one private reply per comment and only up to 7 days after it. It is refused if an automation or an earlier call already replied privately, or the comment is older.
- `send_dm` with `contact` and `text`: only within 24 hours after the person's last message or button tap. Optional `link_url` plus `button_title`, or `buttons` (up to 3, each a `title` of up to 20 characters plus `url` or `payload`), or `quick_replies` (up to 13, each `title` plus `payload`), never both. A tap on a `payload` button is logged as event button_in in `activity`, nothing is sent back and no automation starts.

If a comment already has a private reply or is too old, answer publicly only and say why. Texts to followers: in the user's language, short, casual, no dashes.
