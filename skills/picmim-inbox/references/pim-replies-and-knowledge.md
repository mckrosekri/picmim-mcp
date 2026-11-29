# Pim's inbox replies, knowledge and settings

Only where these tools exist: brands with Pim's inbox replies on. In an `agent` brand they are not part of the product; draft replies yourself and send them with `reply_to_comment`.

Replying, reviewing, knowledge and settings changes need a brand admin or member; viewers only read.

| Permission | Tools |
| --- | --- |
| `inbox:reply` | `reply_to_comment` |
| `inbox:review` | `reject_inbox_ai_decision`, `regenerate_inbox_ai_decision`, and `approve_inbox_ai_decision` (which also needs `inbox:reply`) |
| `inbox:knowledge` | `create_inbox_knowledge`, `update_inbox_knowledge`, `reindex_inbox_knowledge`, `delete_inbox_knowledge` |
| `inbox:settings` | `update_inbox_ai_settings` |

Reads (`read_inbox_comments`, `get_inbox_ai_settings`, `read_inbox_knowledge`) need no extra permission.

## Pim's drafted replies

Pim drafts a reply, suggestion or hand-over for each new comment. The drafts can't be listed: act only on a `decision_uuid` the user gives you, and never say you found pending drafts.

- `approve_inbox_ai_decision` posts the reply publicly straight away. Pass edited `text` if the user changed it, and get their OK on the final text first.
- `reject_inbox_ai_decision` with an optional `reason` (up to 100 characters).
- `regenerate_inbox_ai_decision` retires this draft and queues a new one with a new UUID that appears in Picmim later.

## Knowledge

Knowledge is what Pim may quote in replies: FAQs, short texts, web pages and PDFs. Add only facts the user gave or confirmed.

1. List sources with `read_inbox_knowledge` (filters `type`, `status`). It returns names and status, never the content.
2. Add one with `create_inbox_knowledge`:
   - a new UUID as `request_id`, sent unchanged on every retry
   - `type` `faq` or `text` with `content`, `url` with `source_url`, or `pdf` with the `media_id` of an uploaded PDF
   - a `name` the user will recognise
3. Upload a PDF first with `upload_media` and wait for `ready: true`. Never put a user name, password or token in a `source_url`.
4. `update_inbox_knowledge` replaces a source and indexes it again; `reindex_inbox_knowledge` refreshes one. Both take `source_uuid`.
5. `delete_inbox_knowledge` is permanent and always waits for the owner's approval in Picmim. Confirm with the user first.

## Settings

1. Read with `get_inbox_ai_settings` (`account_id` for one account): the settings in effect and the shared AI credit budget.
2. Change only what the user asked for. `mode` is required on every update, so resend the current one unless they asked to change it.
3. Modes:
   - `off`: Pim drafts nothing.
   - `suggest`: Pim drafts replies for a person to approve. The safe default.
   - `auto_safe`: Pim may answer safe, simple comments on its own. Only when the user explicitly asks, and only where it is available.
   - `paused`: stopped for now.
4. Other fields: topics to answer or avoid, hand-over rules, languages, reply goals, confidence threshold, daily and hourly limits, credit limit and period, reply delay, working hours and timezone. Credit limits are brand-wide. `apply_mode_to_accounts` copies the mode onto accounts with their own setting; use it only when asked for every account.
5. Never raise reply limits or the credit budget, or lower the confidence threshold, unless the user explicitly asks. Confirm what was saved.

## Errors from these tools

- `decision_not_found_or_unavailable` or `review_action_unavailable`: the draft is gone or has moved on (published or expired). Ask the user to check it in Picmim.
- `reply_required` or `reply_too_long` (with `max_reply_length`): fix the text and ask again. `invalid_review_text` or `invalid_review_reason`: fix the field.
- `knowledge_source_not_found`: list sources with `read_inbox_knowledge` and use a listed `source_uuid`.
- `inbox_ai_access_denied`: Pim's inbox replies aren't available to this person or brand. `inbox_ai_auto_reply_unavailable`: offer `suggest`. `invalid_inbox_ai_settings`: fix the fields in `invalid_fields`.
