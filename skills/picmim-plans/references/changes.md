# Changing a week or plan post

## Pick one tool

- `review_plan_item`: approve or skip, only on the owner's word. `decision` is one of `accept`, `decline`; accept is Approve, decline is Skip, and both need approval rights. No credits.
- `edit_plan_item`: a specific change to the words ("change the first line", "translate it"). Pass the complete final caption as `content`, hashtags included (up to 5000 characters), a `title` (up to 160) only when asked, and the changed `platform_captions` when the post has `platform_caption_variants`. No credits.
- `rewrite_plan_item`: a fresh take. `style` is one of `rewrite`, `shorter`, `friendlier`, `stronger_cta`, plus an optional `note` in the user's words. Pim writes a replacement in about a minute that waits for the owner's OK, so never say the new version is finished. It has a new ID, the result's `item.id`: use that as `item_id` for any later change, or read `current_week` again. Uses AI credits.
- `edit_plan_item_image_text`: new words on the picture itself, as `image_text` (up to 100 characters); the picture is redrawn. Uses AI credits.
- `request_plan_item_visual`: a new picture in place of the current one, with what the user asked for as `instructions` (up to 2000 characters). Uses AI credits.
- `use_plan_item_photo`: one of the owner's photos, posted as it is, by `media_id` or `media_uuid`. No credits.
- `request_plan_item_visual_options`: new pictures to choose from, optional `instructions`; the post keeps its picture until one is chosen. Uses AI credits.
- `choose_plan_item_visual_option`: put the chosen option on the post, as `media_id` (its `cover_media_id`). No credits.
- `polish_plan_item_visual`: finish one picture option into the final picture, its `cover_media_id` as `media_id` (an option with `can_polish: true`); leave it out only when the post already uses that option. Uses AI credits.
- `set_plan_item_post_type`: turn a post into a Story or back, `post_type` one of `post`, `story`. Stories only go to Instagram and Facebook, so other accounts come off the post and the result names them in `removed_accounts`; tell the user. A new picture in the right shape is drawn. Uses AI credits.
- `reschedule_plan_item`: a new `scheduled_at` (ISO 8601, or `YYYY-MM-DD HH:mm:ss` local time). No credits.

Older clients have `manage_plan_items`, whose `action` is one of `review`, `rewrite`, `reschedule`, `request_visual`, `edit`, `image_text`, `use_photo`, `visual_options`, `choose_visual_option`, `polish_visual`, `set_post_type`, with the same arguments in `params`.

## Week post details and picture options

- A week post's full details (`platform_caption_variants`, `visual_variants`) come from fetching the week's plan by `current_week.week.plan_id` with `include_items: true`.
- `picture_in_progress: true`: check later with `get_content_plans` (free); in `current_week`, `pim_is_working_on` shows what Pim is still making.
- For picture options, once they're ready fetch the plan with `plan_id` (for Pim's week, `current_week.week.plan_id`) and `include_items: true`: the post's `visual_variants` list them. Show each with `show_media` and its `cover_media_id`, then choose or polish the one the user picked.

## Why a change is refused

A refused change returns `success: false`, an `error_code` and a sentence in `error`. Pass the sentence on in your own words, then offer the next step.

| `error_code` | What happened | Next step |
| --- | --- | --- |
| `week_archived` | The week or plan is archived. | Its posts can't change any more. |
| `week_closed` | The week or plan has closed. | For a content plan's post on the calendar (`find_posts`), edit it with `update_post`. |
| `post_already_published` | The post has gone out. | Offer a new post instead. |
| `post_publishing` | The post is going out right now. | Check it with `find_posts` in a minute. |
| `post_already_scheduled` | A content plan's accepted post is on the calendar. | Edit the calendar post with `update_post`. |
| `post_being_rewritten` | Pim is still writing a new version. | Try again in a minute. |
| `not_approved` | There was no approval to take back. | Read the post again with `get_content_plans`, then retry once. |
| `approval_rights_required` | Taking the approval back needs approval rights. | Someone with approval rights has to make the change. |

## Other answers to a change

- `invalid_input`: a required value is missing, such as the photo's `media_id` or `media_uuid`, or the words in `image_text`. Fix it and call once more.
- `nothing_to_change`: `edit_plan_item` got no `content`, `title` or `platform_captions`.
- `unchanged`: the post already is what was asked. Nothing to do.
- `headline_on_picture`: the headline is drawn on the picture. Offer `edit_plan_item_image_text`, which redraws the picture and uses AI credits, and call it only if the user agrees.
- `picture_has_no_words`: offer a new picture with `request_plan_item_visual` (it uses AI credits; call it only if the user agrees), or a caption change.
- `picture_in_progress`: Pim is still making a picture. Wait a minute, then check with `get_content_plans`.
- `ai_pictures_off`: Pim doesn't draw pictures for this plan, so picture options and polishing are off. Offer one of the owner's photos with `use_plan_item_photo`.
- `not_a_picture_option`: use a `cover_media_id` from the post's `visual_variants`.
- `photo_not_found`: the photo isn't in this brand's library; find it with `find_library_assets`.
- `not_a_photo`: a video or other file can't be the post's picture.
- `post_type_unavailable`: the post can't change format, for example a Story with no Instagram or Facebook account.
- `change_failed`: the change didn't land. With `back_to_waiting_for_approval: true`, the post was approved and now waits for the owner's OK again; say both.
