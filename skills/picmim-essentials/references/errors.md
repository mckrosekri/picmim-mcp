# Picmim errors, approvals and recovery

## Result shapes

- Every tool result carries an `audit_event_uuid`. Keep it: it is the exact key for `get_recent_tool_results`.
- Validation errors: `{success: false, error_code: "invalid_input", error: "..."}`. Internal errors: `{success: false, error: "mcp_internal_error", incident_id, retryable: true}`.
- A refused action (a closed week, a post being rewritten) returns `success: false` with a plain sentence in `error`. Pass it on in your own words.
- Free tier and lifetime licence refusals carry `upgrade_url`, a link to the owner's plan choice, and `limit_code`, the limit reached. Give the owner the link; the owner sees the choice in Picmim too. `free_post_limit_reached` adds `limit`, `used`, `remaining` and `resets_at`; on the free tier `ai_credits_exhausted` adds `starter_credits` with `total` and `state`.

## Retries and duplicates

MCP calls carry no message ID, so Picmim can't tell a retry from a new request. A retried write runs again unless the tool protects itself:

| Tool | Protection |
| --- | --- |
| `create_posts` | An identical post less than 60 minutes from an existing scheduled one comes back with `already_scheduled: true`, not a copy. |
| `upload_media` | The same `upload_id` returns the same upload. |
| `start_mcp_operation` | The same operation and parameters return the same operation. |
| `generate_image_from_prompt` | The identical call within the time its description gives returns the same image, with `metadata.duplicate_reuse_hit: true`. |
| `generate_content_plan`, `create_inbox_knowledge` | The same `request_id` returns the same plan or source, where these tools exist. |

Every other write, including `reply_to_comment` and the other image tools, runs again. Recover first:

1. Call `get_recent_tool_results` with the `audit_event_uuid`, or with `tool_name` and a small `limit`. It sees only calls from this connection, user and brand.
2. A matching result with `success: true`: use its `output` and don't call again.
3. Nothing matches: the call didn't run. Retry once.

## Approvals

- When the connection's owner turns off automatic execution, every write waits in an approval queue in Picmim. Reads always run.
- A queued write returns `approval_requested: true`, `approval_request_uuid`, `status: "pending"` and a `preview`.
- Tell the user it waits for the owner's approval in Picmim, on the **Connections** settings page under "Waiting for your OK". Calling again queues a second request.
- Approvals expire, and are refused if the connection was revoked or the person's role changed. After approval, check the outcome with a read tool such as `find_posts`.
- Some writes always wait for the owner, even with automatic execution on: a report that emails a new address, a report run that emails anyone, and deleting inbox knowledge.
- `upload_media` is the exception: `prepare`, `import`, `status`, `link` and `link_status` never wait. With approvals on, `import` stages the file and returns `awaiting_approval`; `complete` is what waits.

## Credits

- Paid tools spend the brand's AI credits: image generation, edits and variations, caption videos, page analysis, video analysis, and Pim's plan and post tools where they exist. Reads, drafts, scheduling, polling and recovery are free.
- Say how many paid calls a batch needs before you start it, and get a yes.
- `ai_credits_exhausted` has `retryable: false`. Stop paid work for the rest of the run, keep free work going, and tell the user once.
