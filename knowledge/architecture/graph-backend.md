---
type: Architecture
title: Microsoft Graph backend
description: "Graph v1.0 sendMail, drafts, createReply and attachment upload sessions with a 3 MiB inline threshold"
tags: [graph, microsoft, attachments]
generated: { by: "claude-code:claude-sonnet-5-5", at: "2026-11-30T19:33:22Z" }
status: stable
code_refs: ["src/graph.rs"]
---

## Overview (`src/graph.rs`)

Base `https://graph.microsoft.com/v1.0`; each public function gets a token from the Graph token manager and uses bearer auth with a fresh `reqwest::Client`.

## Endpoints

`POST /me/sendMail`; `GET /me/messages?$filter=internetMessageId eq ...` to find a message for replies; `POST /me/messages/{id}/createReply`; `PATCH /me/messages/{id}`; `POST .../attachments` (inline) and `createUploadSession` with chunked PUTs; `POST /me/messages/{id}/send`; `POST /me/messages` (create draft); `GET ...?$select=isDraft`; `DELETE`; `GET /me/mailFolders/drafts/messages`.

## Attachments

For drafts and replies, an attachment under 3 MiB (`ATTACHMENT_INLINE_MAX_BYTES`, compared against decoded bytes) is posted inline; at or above it, an upload session is used with 4 MiB chunks sent with `Content-Range` and no bearer token. The plain sendMail path inlines every attachment with no size check. The PATCH of a reply draft deliberately omits attachments because Graph silently discards them (regression test).

## Reply flow

`send_email` looks up the original by Message-ID; if found it runs createReply, PATCH, attachment uploads, then send; otherwise it falls back to sendMail. `save_to_sent` applies only to the sendMail path and `references` is ignored. On attachment failure the plain draft path deletes the half-built draft, but the reply path leaves it.

## Scopes and gate

Sending needs `Mail.Send`; draft operations need `Mail.ReadWrite`. `graph_send_message` requires `MAIL_SMTP_WRITE_ENABLED` (checked in the server impl, not in `graph.rs`).

## Errors

`check_status` maps 404 to `NotFound`, 401 and 403 to `AuthFailed`, and anything else to `Internal`, all including the response body. `handle_response` (used by sendMail and by draft send) has no 404 mapping, so a draft send failure reads as a sendMail failure. Tokens are not placed in messages or logs.

## Source

Reported by a read-only review of `src/graph.rs` (2026-11-30). Unverified: the OData filter inserts the Message-ID without quote escaping or URL encoding.

# Related Concepts
- [OAuth2 token manager and token store](oauth2-token-manager.md): Graph uses its own token manager
