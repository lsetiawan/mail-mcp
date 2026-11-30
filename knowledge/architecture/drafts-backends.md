---
type: Architecture
title: Draft tools and backend routing
description: "draft_* tools route to EWS, Graph or IMAP per account and refuse to touch non-drafts"
tags: [drafts, ews, graph, imap]
generated: { by: "claude-code:claude-sonnet-5-5", at: "2026-11-30T19:33:22Z" }
status: stable
code_refs: ["src/server/drafts.rs"]
---

## Routing (`src/server/drafts.rs`)

`draft_backend_for` picks per account: EWS config wins, then Graph config, else IMAP. Only the dedicated EWS and Graph account maps count, so a generic OAuth2 account stays on IMAP. EWS and Graph use their own token managers and never fall back to the generic OAuth2 token.

## Ids

IMAP draft ids are normal message ids (`imap:<account>:<mailbox>:<uidvalidity>:<uid>`) and work with the read tools. EWS and Graph ids are opaque; IMAP-shaped ids are rejected for those accounts.

## Gates and the draft check

Every draft tool requires `MAIL_DRAFTS_ENABLED` and none requires `MAIL_IMAP_WRITE_ENABLED`. `draft_send` additionally requires `MAIL_SMTP_WRITE_ENABLED`. Update, delete and send first verify the target is a draft: IMAP compares the id mailbox with the resolved Drafts folder (`\Drafts` attribute first, then well-known names) and checks existence and UIDVALIDITY; EWS reads `IsDraft`; Graph reads `isDraft`.

## Behavior

- `draft_update` creates the new version, then deletes the old; the `draft_id` changes on every update, and a failure in between leaves two drafts, never zero.
- `draft_delete` requires `confirm=true`; update and send do not.
- IMAP create renders with `smtp::render_draft`, creates `Drafts` if missing, APPENDs with `\Draft \Seen`, and recovers the id by searching `HEADER Message-ID`.
- IMAP send fetches the raw draft, strips every Bcc header (including folded), sets Date to now, builds the envelope from From, To, Cc, Bcc (deduplicated), sends via `send_raw_email`, then saves to Sent if configured and expunges the draft. Failures after the send are reported in `issues` with status partial and never raised, so a caller must not resend.
- EWS and Graph `draft_send` return `saved_to_sent: true` and `draft_removed: true` as constants (confirmed in code); the IMAP path reports measured values.
- IMAP `draft_list` lists every message in the Drafts folder without checking the `\Draft` flag.

## Source

Reported by a read-only review of `src/server/drafts.rs` (2026-11-30); constants and function locations checked in code.

# Related Concepts
- [SMTP and send flow](smtp-send-flow.md): IMAP drafts render and send through smtp.rs
- [EWS backend](ews-backend.md): EWS draft backend
- [Microsoft Graph backend](graph-backend.md): Graph draft backend
