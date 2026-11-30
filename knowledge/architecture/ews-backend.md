---
type: Architecture
title: EWS backend
description: Exchange Web Services over SOAP to outlook.office365.com with an OAuth bearer token
tags: [ews, soap, exchange]
generated: { by: "claude-code:claude-sonnet-5-5", at: "2026-11-30T19:33:22Z" }
status: stable
code_refs: ["src/ews.rs"]
---

## Overview (`src/ews.rs`)

Fixed endpoint `https://outlook.office365.com/EWS/Exchange.asmx`. `ews_request` gets a token from the token manager, wraps the body in a SOAP envelope, and POSTs with a bearer token and a 30 s timeout, building a new `reqwest::Client` per call. The account `user` is not used in requests; the mailbox is implicit in the token.

## Operations

`find_items` (FindItem), `get_item`, `send_email` (CreateItem SendAndSaveCopy), `create_draft` (CreateItem SaveOnly then CreateAttachment), `get_draft_state` (reads `IsDraft`), `send_draft` (SendItem), `delete_item` (DeleteItem HardDelete), `list_drafts` (offset 0, no pagination).

## Attachments

EWS does not accept attachments inside CreateItem. `create_draft` adds them with `CreateAttachment`; `send_email` ignores them (documented in code), so attachments passed to a direct EWS send are silently dropped.

## XML

Bodies are built by string interpolation with `escape_xml` (five entities, `&` first) applied to subject, body, addresses, names and ids in the render functions. Parsing uses a quick-xml pull parser matching on local names, handling entities and CDATA; parse failures are lossy (partial text). HTML wins over text when both are present.

## Errors

401 and 403 map to `AuthFailed`; other non-2xx become `Internal` including the response body. `check_response` maps `ErrorItemNotFound`, `ErrorInvalidIdMalformed` and `ErrorInvalidIdNotAnItemAttachmentId` to `NotFound`; `get_item` errors always surface as `Internal`.

## Source

Reported by a read-only review of `src/ews.rs` (2026-11-30); the attachment behavior was checked in code. Unverified: `find_items` and `get_item` interpolate the folder and item id without escaping; whether callers validate them was not checked.

# Related Concepts
- [OAuth2 token manager and token store](oauth2-token-manager.md): EWS uses its own token manager
