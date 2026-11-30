---
type: Decision
title: Mutating operations are gated and off by default
description: "IMAP writes, SMTP sends and drafts each have an independent opt-in env gate; all default to disabled"
tags: [security, gating, smtp, drafts]
generated: { by: "claude-code:claude-sonnet-5-5", at: "2026-11-30T18:22:39Z" }
status: stable
governance: constraint
code_refs: ["src/server.rs", "src/server/drafts.rs"]
---

## Decision

Destructive or outbound operations are disabled until explicitly enabled:

- `MAIL_IMAP_WRITE_ENABLED`: move, delete, flag and copy. Default false.
- `MAIL_SMTP_WRITE_ENABLED`: send, reply, forward. Also required by `draft_send` and by Graph send (#45).
- `MAIL_DRAFTS_ENABLED`: the `draft_*` tools. Default false.

## Why drafts are independent

Drafts-only must not grant move, delete or flag on other mail. Every draft operation on an existing `draft_id` therefore checks the target really is a draft (IMAP Drafts folder, EWS `IsDraft`, Graph `isDraft`).

## Backend choice for drafts

Per account: EWS config, else Graph config (`MAIL_GRAPH_*` only, never the generic `MAIL_OAUTH2_*`), else IMAP.

## Source

AGENTS.md, docs/security.md (Write Operation Gating).

# Related Concepts
- [TLS only, sanitized HTML, bounded outputs and timeouts](tls-only-and-bounded-output.md): Both are default-safe security postures that must not be loosened implicitly
