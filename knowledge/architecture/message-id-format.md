---
type: Architecture
title: Message ID encodes mailbox location and UIDVALIDITY
description: "message_id is imap:{account}:{mailbox}:{uidvalidity}:{uid}; a UIDVALIDITY change invalidates it with a conflict error"
tags: [message-id, imap, uidvalidity]
generated: { by: "claude-code:claude-sonnet-5-5", at: "2026-11-30T18:22:39Z" }
status: stable
governance: constraint
code_refs: ["src/message_id.rs"]
---

## Format

`imap:{account_id}:{mailbox}:{uidvalidity}:{uid}`. Mailbox names may contain colons, so parsing must treat the last two fields as uidvalidity and uid and keep the rest as the mailbox (`src/message_id.rs`).

## Stability

Stable only while the mailbox UIDVALIDITY is unchanged. After a change the server returns `conflict: mailbox snapshot changed; rerun search`. Callers must obtain ids from search output, never construct them.

## Source

docs/message-id-format.md.

# Related Concepts
- [Search pagination uses opaque server-side cursors](cursor-pagination.md): Both depend on a stable mailbox snapshot and fail with a conflict when it changes
