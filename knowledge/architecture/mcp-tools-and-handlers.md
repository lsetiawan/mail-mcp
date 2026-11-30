---
type: Architecture
title: "MCP server, tool catalog and handler pattern"
description: "MailImapServer wires about 37 rmcp tools; every handler validates, checks gates, calls a backend, and returns a ToolEnvelope"
tags: [server, tools, rmcp, envelope]
generated: { by: "claude-code:claude-sonnet-5-5", at: "2026-11-30T19:33:22Z" }
status: stable
code_refs: ["src/server.rs", "src/models.rs"]
---

## Server

`MailImapServer` (`src/server.rs`, Clone) holds `Arc<ServerConfig>`, a tokio-mutex `CursorStore`, optional token managers for generic OAuth2, Graph and EWS (present only when that account map is non-empty), the `update_notice`, and the rmcp `ToolRouter`. One optional `TokenStore` is shared by the three managers, labeled `oauth2`, `graph`, `ews`. `get_info` builds the instructions text (hard rules to keep body_text and body_html separate, send-preview protocol, attachment guidance, write flags) and appends the update notice. The module header comment saying 19 tools is stale; there are about 37 `#[tool(` macros.

## Tool catalog

- Accounts: `list_all_accounts`, `imap_list_accounts`, `imap_verify_account`, `get_setup_guide`.
- IMAP read: `imap_list_mailboxes`, `imap_mailbox_status`, `imap_search_messages`, `imap_search_all_mailboxes`, `imap_get_message`, `imap_get_message_raw`, `imap_get_attachment`.
- IMAP write (gated by `MAIL_IMAP_WRITE_ENABLED`): update flags, copy, move, delete (confirm), create/delete(confirm)/rename mailbox, bulk move/delete(confirm)/update flags (max 500 ids), append, search-and-move, search-and-delete(confirm).
- SMTP (gated by `MAIL_SMTP_WRITE_ENABLED`): `smtp_send_message`, `smtp_reply_message`, `smtp_forward_message`; `smtp_verify_account` is read-only.
- Graph and EWS: `graph_send_message` (SMTP write gate, confirmed in `graph_send_message_impl`), `ews_search_messages`, `ews_get_message`, `ews_send_message`.
- Drafts (gated by `MAIL_DRAFTS_ENABLED`): `draft_create`, `draft_update`, `draft_send`, `draft_delete`, `draft_list`.

## Handler pattern

Each tool method takes `Parameters<Input>`, starts a timer, calls an `*_impl`, and hands the result to `finalize_tool`, which builds `ToolEnvelope { summary, data, meta { now_utc, duration_ms } }`. Impl order: write gate (`require_write_enabled`, `require_smtp_write_enabled`), `validate_account_id` (1 to 64 chars of letters, digits, `_`, `-`), field validation, account lookup, connect, backend call. The `confirm` check lives inside each impl. Timeouts live in `imap.rs`, not in handlers.

## Result convention

Validation and gating failures return `Err(AppError)`. Failures from connect, fetch or parse return `Ok` with `status: failed` and an `issues` array of `ToolIssue { code, stage, message, retryable, uid, message_id }`; partial results report status partial. Callers must read `status`, not just the absence of an MCP error.

## Notable behaviors

- `imap_get_attachment` writes to disk, is annotated `read_only_hint=false`, and is not write-gated.
- `imap_copy_message` across accounts does a client-side FETCH then APPEND and reports `steps_succeeded` on partial success.
- `search_all_mailboxes` runs `min(search_concurrency, mailboxes)` connections; each mailbox contributes its newest `limit` messages, then results are merged, sorted and truncated.
- The search cursor stores up to 20000 UIDs and is deleted on the last page.

## Source

Reported by a read-only review of `src/server.rs` lines 1 to 2900 and `src/models.rs` (2026-11-30); the Graph gate and attachment-download behavior were checked in code.

# Related Concepts
- [Mutating operations are gated and off by default](../decisions/write-gates-default-off.md): Handlers enforce the write gates
- [Tool input defaults and bounds](../facts/tool-input-bounds.md): Handlers enforce these input bounds
- [Error model: AppError to MCP errors](error-model.md): Handlers map failures through AppError
- [IMAP layer: connection, operations and error mapping](imap-layer.md): IMAP tools call imap.rs
