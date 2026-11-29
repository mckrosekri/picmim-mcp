# Handing Picmim your own video

A video you finished in any editor publishes first time when it fits the limits below. Picmim checks the upload when it finishes processing the file, and the network limits when you schedule the post.

## Before you upload

- **Length:** at most 3 minutes, whatever the network allows. A longer video is refused after `complete`, and `status` fails.
- **File type:** pass one of these as `mime_type` to `prepare`: `video/mp4`, `video/x-m4v`, `video/quicktime`, `video/avi`, `video/x-msvideo`, `video/x-ms-wmv`, `video/wmv`, `video/x-matroska`, `video/x-mkv`, `video/webm`, `video/3gpp`, `video/3gpp2`, `video/x-flv`, `video/mp2t`, `video/mpeg`, `video/x-mpeg`, `video/x-ms-asf`. Picmim converts every uploaded video for the networks itself, so you don't need to match each network's encoding.
- **File size:** `prepare` refuses a file over Picmim's upload size limit, and its error names the limit.
- **Shape and resolution:** Picmim doesn't check them. Make the video the shape that post type has on that network.

## Limits per network

What Picmim checks when you schedule a post with a video. Lengths are already capped at the upload limit.

| Network | Videos per post | One-video post | Story video, per frame |
| --- | --- | --- | --- |
| X | 1 | Up to 3 minutes | No Stories |
| Facebook | 1 | Up to 3 minutes | Between 3 seconds and 1 minute |
| Instagram | 1 | Between 3 seconds and 3 minutes | Between 3 seconds and 1 minute |
| Threads | 20 | Up to 3 minutes | No Stories |
| Mastodon | 1 | Up to 3 minutes | No Stories |
| YouTube | 1 | Up to 3 minutes | No Stories |
| Pinterest | 1 | Up to 3 minutes | No Stories |
| LinkedIn | 1 | Up to 3 minutes | No Stories |
| TikTok | 1 | Up to 3 minutes | No Stories |
| Bluesky | 1 | Up to 3 minutes | No Stories |

- TikTok can set a shorter limit for one account. Picmim reads it from the account and checks it when you schedule.
- A post can't mix photos and videos on most networks; send them as separate posts if the schedule is refused for it.

## Which post type to choose

`create_posts` takes `post_type` `post`, `story`.

- **Instagram:** `post` with one video publishes as a Reel.
- **Facebook:** `post` publishes a video post on the Page. A Facebook Reel can only be chosen in Picmim itself.
- **Stories**, on Instagram and Facebook only: `story` takes up to 10 images or videos, one frame each. A video longer than one frame is split into frames, and one Story publishes at most 20 frames in all. A video shorter than the frame minimum can't be split to fit, so make it longer.
- **TikTok:** one video per post. Ask the user who can see it and pass their choice as `tiktok_options` before it can be scheduled (`picmim-posts`).
- **YouTube:** every post needs a video.
- **Every other network:** `post` with the video.

## When the schedule is refused for media

- `create_posts` returns `errors[{index, error}]` and saves nothing in that batch; `update_post` returns `error`. The `error` names the network's rule and, for a length, how long the video is.
- Fix the video on your side (trim it, or split a long video into several posts), upload the new file, and send the batch again with the new `media_id`.
- Too many videos for one post: split them into separate posts.
- `conflicting_post`: the same video on that account too close to another post. Pick another time (`picmim-posts`).

## Picmim's caption videos

`create_caption_video` makes a captioned version of a short library video. It is a separate paid tool (`plan_upgrade_required` on `plan: free` and `plan: lifetime`), not a step in handing over your own video.
