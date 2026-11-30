---
type: Architecture
title: SMTP and send flow
description: "smtp.rs builds messages with lettre and sends with TLS, STARTTLS or plain; password or XOAUTH2; Bcc stripped on send, kept in drafts"
tags: [smtp, send, lettre, xoauth2]
generated: { by: "claude-code:claude-sonnet-5-5", at: "2026-11-30T19:33:22Z" }
status: stable
code_refs: ["src/smtp.rs"]
---

## Transport (`src/smtp.rs`)

`SmtpSecurity` parses `tls`/`ssl`, `starttls`, `plain`/`none`. `build_transport` uses lettre `relay` (implicit TLS), `starttls_relay`, or `builder_dangerous` for plain. Connect timeout goes to lettre; the send timeout is a separate `tokio::time::timeout` around the send. Auth: OAuth2 needs a token manager and uses XOAUTH2 with `(user, access_token)`; a password sets credentials only when present, and a missing password builds an unauthenticated transport without an error.

## From address

`effective_from` returns `from_email` if set, else the SMTP `user`.

## Message building

`build_message`: From parsed as a mailbox; Message-ID generated on the From domain (or `localhost`); multipart/alternative of text and HTML, wrapped in multipart/mixed with attachments. `keep_bcc` is false for sends and true for drafts. `sanitize_cdata` strips CDATA markers. Invalid To, Cc, Bcc, Reply-To or From return `InvalidInput`. Attachment content types that fail to parse fall back to `application/octet-stream`.

## Error mapping

`map_send_error` classifies a send error as `AuthFailed` when the message contains `auth`, `535` or `534` (string matching).

## Send paths

`send_email` builds and sends, capturing the RFC822 bytes before sending so a Sent copy can be saved. `send_raw_email` takes an explicit envelope (used by `draft_send`). `SentMessage` carries `message_id` and `rfc822`. Sent-folder saving follows `should_save_sent`: per-account setting, then global, then a provider default.

## Gate

Every send path requires `MAIL_SMTP_WRITE_ENABLED` (a unit test covers all send tools).

## Source

Reported by a read-only review of `src/smtp.rs` (2026-11-30).

# Related Concepts
- [Send, reply and forward tool flow](send-reply-forward.md): Tool-level send flow built on the SMTP transport
