---
type: Fact
title: Tool input defaults and bounds
description: "Enforced limits for search, body, attachment, raw source, bulk and send inputs"
tags: [bounds, validation, limits]
generated: { by: "claude-code:claude-sonnet-5-5", at: "2026-11-30T19:32:28Z" }
status: stable
code_refs: ["src/server.rs", "src/models.rs"]
---

Defaults and bounds enforced in `src/server.rs` (reported, with line numbers in the review):

- `account_id` default `default`; ids are 1 to 64 chars of `[A-Za-z0-9_-]`.
- Search `limit` default 10, 1..50; `search_all` default 50, 1..200; search-and-move and search-and-delete default 500; bulk tools cap at 500 ids.
- `last_days` 1..365; snippet length 50..500.
- `body_max_chars` default 2000, 100..20000; `attachment_text_max_chars` default 10000, 100..50000.
- Raw source `max_bytes` default 200000, 1024..1000000. Attachment `max_inline_bytes` default 262144, at most 10,000,000, and only valid with `include_base64`.
- Send tools: 1 to 50 recipients per field, subject 1 to 998 bytes (byte length, not chars).
- Draft list `limit` default 20, max 50; draft id 1 to 1024 chars with no control characters.
- Total search hits are capped at 20,000.

Extending any input must preserve these bounds and the serde defaults, and the JsonSchema types must stay aligned with the runtime checks.
