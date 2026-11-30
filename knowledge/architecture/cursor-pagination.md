---
type: Architecture
title: Search pagination uses opaque server-side cursors
description: imap_search_messages pages via opaque cursor ids held in a TTL store; cursors cannot be combined with search criteria
tags: [pagination, cursor, search]
generated: { by: "claude-code:claude-sonnet-5-5", at: "2026-11-30T19:33:22Z" }
status: stable
governance: constraint
code_refs: [src/pagination.rs]
---

## Design

Search returns `next_cursor` and `has_more`. Cursors are opaque UUIDv4 keys in an in-memory `CursorStore` (`src/pagination.rs`) holding `CursorEntry { account_id, mailbox, uidvalidity, uids_desc, offset, include_snippet, snippet_max_chars, expires_at }`. Defaults: TTL 600 s (`MAIL_IMAP_CURSOR_TTL_SECONDS`) and 512 entries (`MAIL_IMAP_CURSOR_MAX_ENTRIES`), confirmed in `config.rs`. At most 20000 UIDs are stored per cursor and a cursor is deleted when its last page is returned.

## Store behavior

`create` purges expired entries, sets the expiry to now plus TTL, inserts, then evicts. `get` purges first and refreshes the expiry, so reads extend a cursor life. `update_offset` refreshes expiry and silently ignores unknown ids. Eviction removes the entries with the oldest `expires_at` over the maximum, which behaves like LRU; with a maximum of 0 the cursor just created is evicted. `cleanup` is O(n) per call. The store only does key lookup: request matching and snapshot checks live in `server.rs`.

## Invariants

- A `cursor` request must not carry search criteria (`query`, `from`, `to`, `subject`, `unread_only`, `last_days`, `start_date`, `end_date`).
- Reuse the same `account_id` and `mailbox` as the original search.
- `total` is capped at 20,000; page `limit` defaults to 10 and is at most 50.
- Keep pagination and cursor invariants intact when extending search inputs.

## Source

docs/cursor-pagination.md, AGENTS.md, and a read-only review of `src/pagination.rs` (2026-11-30).
