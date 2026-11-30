---
type: Architecture
title: Search pagination uses opaque server-side cursors
description: imap_search_messages pages via opaque cursor ids held in a TTL store; cursors cannot be combined with search criteria
tags: [pagination, cursor, search]
generated: { by: "claude-code:claude-sonnet-5-5", at: "2026-11-30T18:22:33Z" }
status: stable
governance: constraint
code_refs: ["src/pagination.rs"]
---

## Design

Search returns `next_cursor` and `has_more`. Cursors are opaque ids kept in an in-memory store with TTL and max-entry eviction (`src/pagination.rs`).

## Invariants

- A `cursor` request must not carry search criteria (`query`, `from`, `to`, `subject`, `unread_only`, `last_days`, `start_date`, `end_date`).
- Reuse the same `account_id` and `mailbox` as the original search.
- `total` is capped at 20,000; page `limit` defaults to 10 and is at most 50.
- Keep pagination and cursor invariants intact when extending search inputs.

## Source

docs/cursor-pagination.md, AGENTS.md.
