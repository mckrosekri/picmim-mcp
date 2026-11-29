# Picmim plans in detail

## Plan statuses

| `status` | Meaning | What to tell the user |
| --- | --- | --- |
| `draft`, `generating` | Picmim is still writing it | "Your posts are being written." Check again later. |
| `reviewing`, `ready` | Posts are ready to look at | Show them and ask what to keep. |
| `finalizing`, `finalized` | Accepted posts are being, or have been, handed to the calendar | They are scheduled or waiting for an approver; check with `find_posts`. |
| `cancelled` | Stopped | Nothing will be posted from it. |
| `failed` | Couldn't be written | Say so in one sentence and ask whether to try again. |

`get_content_plans` also returns generation progress and the accepted and declined counts. Polling it is free.

## Generation options

- `story_mix`: how many posts go out as Stories on Instagram or Facebook: `none`, `some` (about one in three, the default) or `half`. Ignored without an account there.
- `emoji_level`: one of `none`, `minimal`, `balanced`, `expressive`, `max`. Match the brand voice; when unsure, leave it out.
- `content_balance_mode`: leave it out. `balanced` (helpful posts with offers) is the only mix, and a sales-only plan is refused. Put a sale in the brief.
- `asset_media_ids`: library photos Picmim may use as references for new pictures. To post them unchanged, include `original_photo` in `visual_style_preferences` (`as_is_media_ids` is deprecated).
- `source_urls`: up to 5 pages about the topic, such as a product or event page.
- `caption_language`: only when the user wants a language other than the brand's. Also `goals` and `notes`.
- For more than a week, make one plan per week, each with its own `request_id` and the user's OK.

## Declining with a reason

Only when the user said why, pass the closest `reason` (one of `not_my_style`, `wrong_topic`, `wrong_product`, `bad_image`, `bad_timing`, `too_salesy`, `too_long`, `wrong_tone`, `weak_cta`, `other`) and their words as `note`. Pim learns from these, so a guessed reason teaches it the wrong thing.

## Approval requests

On a connection whose owner approves writes first, every plan post change is queued (`approval_requested: true`) with a preview: what is asked, the post's caption, the change itself, when the post goes out and, for an approved post of Pim's week, that the change takes its approval back. Say it waits for the owner's approval and don't call again.

## The weekly mode

- Each week Pim offers a few directions, writes the week, and the owner approves or skips each post. Pim then publishes the approved posts on schedule. The week is found without a `plan_id`: the live week, or the first-posts preview standing in for the first week.
- The owner can pause and resume Pim, and switch to Picmim Manager at any time; switching never deletes posts or plans.
- Auto-approve is opt-in, off by default, and warns the owner before it approves anything. Extra posts added later in the week are approved one by one.
- Over MCP you can approve or skip the week's posts, change their words, rewrite them, move them, turn them into Stories, change their picture or its words, and choose what the week focuses on. Pausing, switching and auto-approve stay in Picmim.
