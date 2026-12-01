---
type: Bug
title: Known gaps found in the 2026-11-30 code review
description: Verified deviations from AGENTS.md and behaviors that surprise callers; some confirmed items fixed 2026-12-01
tags: [bugs, gaps, review]
generated: { by: "claude-code:claude-sonnet-5-5", at: "2026-12-01T21:48:17Z" }
status: stable
---

Found by read-only review on 2026-11-30. Items marked **confirmed** were checked in the code; **reported** items came from a review agent and were not independently checked. Items marked **fixed** were resolved on 2026-12-01; the rest are open.

## Deviations from AGENTS.md

- **fixed** `unwrap()` in production: `src/smtp.rs` attachment content-type fallback parses a constant (cannot fail) and `src/server.rs` `parse_bulk_message_ids` unwraps `mailbox` and `uidvalidity` (now returns `InvalidInput` instead).
- **fixed** hardcoded timeouts: OAuth2 refresh and EWS requests now use the configured `MAIL_IMAP_SOCKET_TIMEOUT_MS` via `TokenManager::with_http_timeout` (default 300 s, was 30 s). The 1 s retry backoff is intentional and unchanged. Graph (`src/graph.rs`) now builds its client with the same timeout (its fixed 15/30/120 s values are gone).
- **fixed** attachment extraction is not failure-tolerant: an undecodable part now gets skipped in `collect_attachments` instead of aborting (`src/mime.rs`).

## Behavior that can surprise callers

- **by design** EWS and Graph `draft_send` report `saved_to_sent` and `draft_removed` as `true` without checking: EWS `SendItem` is sent with `SaveItemToFolder` to `sentitems`, and Graph `/send` moves the draft to Sent Items, so success of the call implies both.
- **partly fixed** `imap_get_attachment` now rejects a relative `output_dir` or one containing `..`. An absolute path anywhere is still accepted (no confinement to a base directory) and `MAIL_ATTACHMENT_DOWNLOAD_DIR` is not validated.
- **fixed** the update check compares versions as strings (`latest > current`), so `0.10.0` sorted below `0.9.0`; now compared numerically (`is_newer_version`).
- **fixed** any EXAMINE or SELECT failure, including network errors, became `NotFound`; now only a server NO/BAD reply is `NotFound`, other failures are `Internal`.
- **open (feature)** `ews_send_message` has no attachment input, so direct EWS sends carry none; EWS drafts support attachments.
- **fixed** `scripts/test-greenmail-mcp-inspector.sh` ran `target/debug/mail-imap-mcp-rs`, a binary name from before the rename; now `target/debug/mail-mcp`.
- **fixed** `CursorStore::update_offset` skipped the expiry check; it now purges expired cursors first.
- **fixed** OAuth2 refresh had no single-flight; `get_access_token` now serializes refreshes behind a lock and rechecks the cache.
- **partly fixed** the Graph OData filter is now quote-escaped and percent-encoded. EWS item ids are already XML-escaped; EWS folder ids are interpolated raw but only after matching known distinguished names or a caller id (not checked). `send_email` in `src/graph.rs` now sends attachments totalling 3 MiB or more through a draft with upload sessions instead of inlining them in `sendMail` (that path always saves to Sent Items).
- **fixed** stale `uid_copy` doc comment and the `src/server.rs` header tool count.
- **fixed** Graph `handle_response` now maps 404 to `NotFound`.
- **partly fixed** an empty `account_id` is now rejected by `MessageId::parse`. A colon in `account_id` is still absorbed into the mailbox, but `validate_account_id` forbids colons in configured ids.

## Source

Review agents (Haiku) over all of `src/`, `tests/`, `scripts/`; confirmations by direct reads.

# Related Concepts
- [MCP server, tool catalog and handler pattern](../architecture/mcp-tools-and-handlers.md): Gaps found while reviewing the handlers
- [TLS only, sanitized HTML, bounded outputs and timeouts](../decisions/tls-only-and-bounded-output.md): Several gaps are deviations from these rules
