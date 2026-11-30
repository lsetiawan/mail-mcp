---
type: Architecture
title: "MIME parsing, sanitization and attachment extraction"
description: "mime.rs parses with mailparse, sanitizes HTML with ammonia defaults, numbers parts 1, 1.1, 1.2 and extracts PDF text"
tags: [mime, ammonia, attachments, pdf]
generated: { by: "claude-code:claude-sonnet-5-5", at: "2026-11-30T19:33:22Z" }
status: stable
code_refs: ["src/mime.rs"]
---

## Parsing (`src/mime.rs`)

`parse_message` uses `mailparse::parse_mail`; part ids are `1`, `1.1`, `1.2`, and `collect_attachments` re-parses with identical numbering so ids match. The header map is lowercase with the first occurrence winning; `headers_all` keeps every header. Curated headers are date, from, to, cc, subject, message-id unless all are requested.

## Bodies

Only leaf parts are considered. The first non-attachment `text/plain` is the text body; the first non-attachment `text/html` is cleaned with `ammonia::clean` (default policy, even when HTML is not requested). There is no multipart/alternative preference logic. Truncation is by Unicode scalar count, and HTML is truncated after sanitization (possibly leaving unbalanced markup). There is no truncated flag.

## Attachments

A part is an attachment if its disposition is `attachment` or it has any filename (so named inline images count). Every attachment body is fully decoded and `size_bytes` recorded, with no size cap outside PDF extraction. Text extraction runs only for `application/pdf` at or below 5,000,000 bytes, output truncated to `attachment_text_max_chars`, failures silent. A decode error from `get_body_raw` aborts the whole walk with an `Internal` error, which contradicts the failure-tolerance guidance.

## Source

Reported by a read-only review of `src/mime.rs` (2026-11-30); the decode-abort behavior was checked in code.

# Related Concepts
- [TLS only, sanitized HTML, bounded outputs and timeouts](../decisions/tls-only-and-bounded-output.md): Sanitization and bounds live here
