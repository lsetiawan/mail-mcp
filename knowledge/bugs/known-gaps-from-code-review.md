---
type: Bug
title: Known gaps found in the 2026-11-30 code review
description: Verified deviations from AGENTS.md and behaviors that surprise callers; none fixed yet
tags: [bugs, gaps, review]
generated: { by: "claude-code:claude-sonnet-5-5", at: "2026-11-30T19:33:22Z" }
status: stable
---

Found by read-only review on 2026-11-30. Items marked **confirmed** were checked in the code; **reported** items came from a review agent and were not independently checked. Nothing here has been fixed.

## Deviations from AGENTS.md

- **confirmed** `unwrap()` in production: `src/smtp.rs` attachment content-type fallback parses a constant (cannot fail) and `src/server.rs` `parse_bulk_message_ids` unwraps `mailbox` and `uidvalidity` (safe only if callers ran `validate_bulk_ids` first).
- **confirmed** hardcoded timeouts: the OAuth2 refresh request uses a 30 s timeout and the retry sleeps 1 s (`src/oauth2.rs`); EWS requests use 30 s (`src/ews.rs`), against the rule to reuse configured timeouts.
- **confirmed** attachment extraction is not failure-tolerant: a decode error aborts the whole message parse (`src/mime.rs`).

## Behavior that can surprise callers

- **confirmed** EWS and Graph `draft_send` report `saved_to_sent` and `draft_removed` as constant `true`.
- **confirmed** `imap_get_attachment` accepts any `output_dir` with no confinement (only the filename is sanitized); `MAIL_ATTACHMENT_DOWNLOAD_DIR` is not validated.
- **confirmed** the update check compares versions as strings (`latest > current`), so `0.10.0` sorts below `0.9.0`.
- **confirmed** any EXAMINE or SELECT failure, including network errors, becomes `NotFound`.
- **confirmed** direct EWS sends drop attachments (documented in code; drafts support them).
- **confirmed** `scripts/test-greenmail-mcp-inspector.sh` runs `target/debug/mail-imap-mcp-rs`, a binary name from before the rename to `mail-mcp`, so it fails after building.
- **reported** `CursorStore::update_offset` skips the expiry check, so an expired but not yet purged cursor can be revived.
- **reported** OAuth2 refresh has no single-flight: concurrent callers can refresh the same account at once, which matters with rotating refresh tokens.
- **reported** Graph sendMail inlines every attachment regardless of size; the Graph OData filter and EWS folder and item ids are interpolated without escaping.
- **reported** `imap_copy_message` doc comment on `uid_copy` is stale, and the `src/server.rs` header says 19 tools (there are about 37).
- **reported** Graph `handle_response` has no 404 mapping, so a failed draft send reads as a sendMail failure.
- **reported** `parse_message_id` absorbs a colon in `account_id` into the mailbox name and does not check an empty account id.

## Source

Review agents (Haiku) over all of `src/`, `tests/`, `scripts/`; confirmations by direct reads.

# Related Concepts
- [MCP server, tool catalog and handler pattern](../architecture/mcp-tools-and-handlers.md): Gaps found while reviewing the handlers
- [TLS only, sanitized HTML, bounded outputs and timeouts](../decisions/tls-only-and-bounded-output.md): Several gaps are deviations from these rules
