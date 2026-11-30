---
type: Architecture
title: Message ID encodes mailbox location and UIDVALIDITY
description: "message_id is imap:{account}:{mailbox}:{uidvalidity}:{uid}; a UIDVALIDITY change invalidates it with a conflict error"
tags: [message-id, imap, uidvalidity]
generated: { by: "claude-code:claude-sonnet-5-5", at: "2026-11-30T19:33:22Z" }
status: stable
governance: constraint
code_refs: [src/message_id.rs]
---

## Format

`imap:{account_id}:{mailbox}:{uidvalidity}:{uid}`. `encode` does no escaping. `parse` (`src/message_id.rs`) splits on `:`, requires at least 5 segments and the `imap` prefix, pops `uid` then `uidvalidity` from the end, takes `parts[1]` as `account_id` and joins `parts[2..]` as the mailbox, so colons in mailbox names survive. An empty mailbox is rejected.

Gotchas: a colon inside `account_id` would be absorbed into the mailbox, and an empty `account_id` is not checked (reported). Tests cover the round trip, a colon mailbox and a bad prefix, not overflowing or non-numeric uids.

## Stability

Stable only while the mailbox UIDVALIDITY is unchanged. After a change the server returns `conflict: mailbox snapshot changed; rerun search`. Callers must obtain ids from search output, never construct them. The comparison happens in the server layer; `imap.rs` only returns the current UIDVALIDITY.

## Source

docs/message-id-format.md and a read-only review of `src/message_id.rs` (2026-11-30).

# Related Concepts
- [Search pagination uses opaque server-side cursors](cursor-pagination.md): Both depend on a stable mailbox snapshot and fail with a conflict when it changes
