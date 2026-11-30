---
type: Architecture
title: "Send, reply and forward tool flow"
description: "smtp tools validate recipients and bodies, resolve From, thread replies, save to Sent best-effort and confine file attachments"
tags: [smtp, reply, forward, attachments, sent]
generated: { by: "claude-code:claude-sonnet-5-5", at: "2026-11-30T19:33:22Z" }
status: stable
code_refs: ["src/server.rs", "src/smtp.rs"]
---

## Validation (`src/server.rs`)

Recipients: 1 to 50 per field, each with an `@` and at least 3 characters (`validate_email_recipients`). Subject 1 to 998 bytes; at least one body. Both bodies pass `validate_email_no_wrapper_leak`, which rejects tool-call pseudo-tags such as `<body_text>` and `<invoke name=` so an agent cannot leak its own wrapper into mail. Reply and forward do not run `validate_email_recipients` on cc or bcc, and reply-all recipients come from raw headers.

## From and threading

From is `effective_from()`: the SMTP `from_email` if set, else `user`; reply-all filters the account own address out. Reply: subject gets `Re:` unless present; `In-Reply-To` is the original Message-ID; `References` is the original References plus the original Message-ID; original headers come from a read-only select with a UIDVALIDITY check. Forward: subject gets `Fwd:`; the body is the user text plus a Forwarded message block (From, Date, Subject, extracted text body); original attachments and HTML are not forwarded. Reply can re-attach originals (`extract_attachments_from_message`).

## Attachments

`decode_attachments` accepts `file_path` or `content_base64`; the content type comes from `guess_content_type` when absent. When `MAIL_ATTACHMENT_UPLOAD_DIR` is set, `read_attachment_file` canonicalizes the path, requires it to be inside that directory (traversal and symlink escapes are tested), and returns the same error for missing and out-of-scope files. There is no per-attachment or total size cap on sends; `MAX_ATTACHMENTS = 50` applies to message listing only. `append_message` is capped at 10,000,000 bytes.

## Save to Sent

`config.should_save_sent(account)`: per-account, then global, then a provider default. A save failure never fails the send: the result sets `saved_to_sent=false` and logs a warning. `save_to_sent_folder` lists mailboxes, picks the first Sent-like name (fallback `Sent`) and APPENDs with `\\Seen`.

## Gates

SMTP and Graph sends need `MAIL_SMTP_WRITE_ENABLED`. `smtp_verify_account` is not gated. Destructive IMAP tools need `confirm=true`.

## Source

Reported by a read-only review of `src/server.rs` from line 2800 (2026-11-30).

# Related Concepts
- [Mutating operations are gated and off by default](../decisions/write-gates-default-off.md): Sends require the SMTP write gate
