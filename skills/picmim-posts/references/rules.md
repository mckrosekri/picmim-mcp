# Picmim post rules

## Media on posts

- Pass media as `media_ids` (numbers) or `media_uuids`, exactly as a tool returned them. Images and videos only; PDFs never go on posts.
- Bind each caption to the media it describes by ID, never by position. Keep a carousel in the order the user chose.
- Videos the user selected are context by default. Call `analyze_video` before describing a video, and post it only when the user asks.
- An empty caption is allowed only with at least one image or video, and only when the user wants no caption.
- Saved hashtag sets come from `get_hashtag_groups` and saved post templates from `get_templates`. Use their text as returned.

## Stories

- A Story goes only to Instagram or Facebook (a Page, not a group), with a connected account there.
- It carries up to 10 images or videos, one frame each, in order; a long video splits into several frames.
- A Story and a feed post may share a photo at the same time; two feed posts may not.

## YouTube

YouTube posts need at least one video: find one with `find_library_assets` (`media_type: "video"`) or ask for an upload.

## TikTok

TikTok won't take a post until the user has said who can see it. Pass the user's choices as `tiktok_options` on the post in `create_posts`, or on `update_post`, together with `scheduled_at`. They apply to every TikTok account of the post.

- `privacy_level`, one of `PUBLIC_TO_EVERYONE`, `MUTUAL_FOLLOW_FRIENDS`, `SELF_ONLY`, `FOLLOWER_OF_CREATOR`. An account may offer fewer; a refused level names the ones it allows. Never pick one the user didn't ask for: ask first.
- `allow_comments`, `allow_duet`, `allow_stitch`: on only when the user wants them. Left out means off. An account can turn any of them off, and then it can't be switched on.
- `content_disclosure` with `brand_organic_toggle` (the post promotes the user's own brand) or `brand_content_toggle` (a paid partnership, never with `SELF_ONLY`): only when the user says so.

Music, cover, location and ad options aren't set here.

Scheduling a TikTok post without `tiktok_options` returns `success: true` with `pending_user_action: "tiktok_options"`, `pending_post_uuids` and `tiktok_accounts` (each account's `privacy_levels` and whether comments, duet and stitch are available). Those posts stay `draft`. Ask the user, then call `update_post` with `post_uuid`, `tiktok_options` and `scheduled_at` for each. Other posts in the call are saved or scheduled as usual. Don't report the TikTok posts as scheduled, and don't create them again.

## Duplicates and shared media

Picmim compares posts in slots of 60 minutes: two times less than 60 minutes apart are the same slot.

- **Exact copy.** A post with the same accounts, captions, media and options as one already scheduled in the same slot is not created again. It comes back with `already_scheduled: true` and is listed in `skipped_duplicates` (`reason` is `already_scheduled`, or `duplicate_in_batch` for a repeat in one call). Unscheduled drafts and the same post on another day are always created.
- **Same photo or video.** A post that shares any media with another scheduled or waiting post on the same account, of the same type, in the same slot, is refused with `conflicting_post` (`post_uuid`, `scheduled_at` in UTC, account, `edit_url`). Text-only posts never conflict.
- **Busy schedule.** One request at a time saves scheduled posts for a brand. When another holds it too long, nothing is written and the result asks you to read `get_scheduled_and_published_posts` first.

## Statuses

| Status | Meaning | What you can do |
| --- | --- | --- |
| `draft` | Saved, not scheduled | Edit, schedule, publish now, delete |
| `scheduled` | Will publish at its time | Edit, cancel, publish now, delete |
| `needs_approval` | Waiting for someone with approval rights | Edit, approve, reject, delete |
| `published` | On the social network | Duplicate, delete from Picmim |
| `failed` | Publishing failed | Tell the user; duplicate it and schedule the copy if they want |
