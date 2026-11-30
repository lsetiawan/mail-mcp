---
type: Architecture
title: "IMAP layer: connection, operations and error mapping"
description: "imap.rs connects over TLS with webpki roots, authenticates by LOGIN or XOAUTH2, and wraps every command in the socket timeout"
tags: [imap, connection, timeouts, errors]
generated: { by: "claude-code:claude-sonnet-5-5", at: "2026-11-30T19:33:22Z" }
status: stable
code_refs: ["src/imap.rs"]
---

## Connection (`src/imap.rs`)

`connect_authenticated`: TCP connect bounded by `connect_timeout_ms`; when `secure`, TLS with webpki roots and a handshake bounded by `greeting_timeout_ms` (plaintext only when `secure` is false, meant for trusted local proxies); greeting read; then auth by method: OAuth2 uses `TokenManager::get_access_token` with `XOAuth2Authenticator` (all failures become `AuthFailed`, with a hint to check `MAIL_OAUTH2_<ID>_ACCESS_TOKEN` for static tokens), password uses LOGIN. After auth, CAPABILITY is checked and the RFC 2971 ID command (name, version, vendor `tecnologicachile`, support-url) is sent only if `ID` is advertised. Every command and its stream collection is wrapped in `timeout(socket_timeout_ms)`.

## Operations

All take `&ServerConfig` and `&mut ImapSession`:
- Session: `noop`, `capabilities`.
- Mailboxes: `list_all_mailboxes` (LIST, uncapped), `select_mailbox_readonly` (EXAMINE), `select_mailbox_readwrite` (SELECT), `create_mailbox`, `delete_mailbox`, `rename_mailbox`, `mailbox_status` (STATUS MESSAGES UNSEEN RECENT).
- Read: `fetch_one`, `fetch_raw_message`, `fetch_headers_and_flags`, `fetch_headers_and_flags_many`, `fetch_flags`, `uid_search`.
- Write: `uid_store`, `uid_copy`, `uid_move` (RFC 6851), `uid_expunge`, `append`; bulk variants take a raw comma-separated UID set.
- Folder roles: `mailbox_role_for_alias`, `resolve_mailbox_among` (pure), `resolve_mailbox_name` (LIST only for a role alias, uncached).

## Search and fetch

`uid_search` runs UID SEARCH with a caller-built query and returns UIDs sorted descending, with no limit. The select functions return `uid_validity` and fail with `Internal` if missing; imap.rs never compares it with a stored value, so snapshot checks happen in the callers (`server.rs`). `fetch_headers_and_flags_many` sends one UID FETCH with comma-joined UIDs and `BODY.PEEK[HEADER.FIELDS (DATE FROM TO CC SUBJECT)]`, returns results in server order, silently drops UIDs the server omits, and does no chunking, so callers must bound the set.

## Reads never set \\Seen

Reads use `BODY.PEEK`. `RFC822` is deliberately avoided because iCloud returns empty bodies; `fetch_raw_message` uses `BODY[]` and falls back to it on errors other than `NotFound` or `Timeout`, and when the body is empty.

## Error mapping

TCP, TLS and greeting timeouts become `Timeout`; I/O failures `Internal`; an invalid SNI host `InvalidInput`. LOGIN `NO` or `BAD` becomes `AuthFailed` with the server text; other errors mentioning auth or LOGIN also become `AuthFailed`. **Any** EXAMINE or SELECT error, including network errors, becomes `NotFound` (confirmed in code). `fetch_one` on an empty fetch runs UID SEARCH: absent gives `NotFound`, present or unverifiable gives `Internal`. `redact` removes literal secret substrings (`[redacted]`) from LOGIN and XOAUTH2 error text; `server_reply_text` rewrites async-imap alert rendering to `[ALERT] ...`.

## Source

Reported by a read-only review of `src/imap.rs` (2026-11-30). The `uid_copy` doc comment claims it returns the new UID but it returns `()`. Whether callers check the `MOVE` capability was not verified.

# Related Concepts
- [Message ID encodes mailbox location and UIDVALIDITY](message-id-format.md): Message ids carry the UIDVALIDITY imap.rs returns
- [TLS only, sanitized HTML, bounded outputs and timeouts](../decisions/tls-only-and-bounded-output.md): TLS and timeout bounds
