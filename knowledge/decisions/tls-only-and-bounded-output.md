---
type: Decision
title: "TLS only, sanitized HTML, bounded outputs and timeouts"
description: "IMAP is TLS-only, message HTML is sanitized with ammonia, outputs are size-bounded and network calls use configured timeouts"
tags: [security, tls, sanitization, timeouts]
generated: { by: "claude-code:claude-sonnet-5-5", at: "2026-11-30T18:22:33Z" }
status: stable
governance: constraint
code_refs: ["src/imap.rs", "src/mime.rs"]
---

## Decision

- TLS-only IMAP; insecure connections are rejected. Changing this is a deliberate security design change, not a tweak.
- Message HTML is always sanitized (`ammonia`).
- Body, attachment text and raw source sizes have documented bounds; attachment extraction is bounded and failure-tolerant.
- Every network or IMAP operation is timeout-bounded using server-configured timeouts. Do not hardcode new timeout values.
- Secrets (`*_PASS`, tokens, auth headers) are never logged or returned. Tool results stay out of logs at `RUST_LOG=info` (v0.6.1).

## Source

AGENTS.md (Security and Privacy, Async and Timeouts), docs/security.md.
