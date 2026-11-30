---
type: Architecture
title: Opt-in streamable HTTP transport
description: MAIL_MCP_TRANSPORT=http serves rmcp streamable HTTP on loopback with no built-in auth
tags: [http, transport, axum]
generated: { by: "claude-code:claude-sonnet-5-5", at: "2026-11-30T19:33:22Z" }
status: stable
code_refs: ["src/http.rs"]
---

## Behavior (`src/http.rs`)

`MAIL_MCP_TRANSPORT` empty means stdio; `http` or `streamable-http` (case-insensitive) means HTTP; anything else is an error. Defaults: host `127.0.0.1`, port `8000`, path `/mcp`; blank values count as unset. The host must be an IP literal (bare IPv6 is bracketed) and the path must start with `/`. Error messages never echo the value.

Serving uses rmcp `StreamableHttpService` with a closure returning a clone of the one server, `LocalSessionManager`, and `legacy_session_mode = false`, mounted with `route_service` on the configured path. Shutdown is graceful on SIGINT or SIGTERM.

## Security posture

No authentication, TLS, origin or Host checks, or CORS in this file. It logs a warning at startup. Binding anywhere other than loopback must sit behind a gateway or proxy that authenticates. All HTTP clients share one server state (accounts, cursors, tokens).

## Source

Reported by a read-only review of `src/http.rs` (2026-11-30). rmcp own host-allowlist defaults were not checked.

# Related Concepts
- [Stdio is the default MCP transport](../decisions/stdio-default-transport.md): HTTP is the opt-in alternative
