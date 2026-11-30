---
type: Architecture
title: Startup sequence and module map
description: "main.rs boots config, tracing, optional update check, then serves MCP over stdio or HTTP; lists what each src module owns"
tags: [startup, modules, main]
generated: { by: "claude-code:claude-sonnet-5-5", at: "2026-11-30T19:33:22Z" }
status: stable
code_refs: ["src/main.rs"]
---

## Startup (`src/main.rs`)

1. Install the rustls ring crypto provider, then `cli::parse()`.
2. With a subcommand (`config`, `accounts`): build a tokio runtime and run `cli::execute`.
3. With none: load config on the main thread **before** tracing and before the runtime exists, then `unsafe export_legacy_dotenv_variables()` (safe only because no threads exist yet), then `block_on(serve)`.
4. `serve`: tracing to **stderr** (stdout is reserved for MCP), `cli::prepare_runtime`, optional update check (2 s timeout, silent on failure), `MailImapServer::new`, then `http::serve` if HTTP is configured, else the stdio service.
5. Any error prints to stderr and exits 1.

## Log filter

`RUST_LOG` is respected, but `rmcp` is capped at `warn` when a global level of info or more verbose is set without naming it (rmcp logs full responses at info), and `async_imap` is capped at `debug` for a global `trace` (it logs LOGIN and XOAUTH2 secrets at trace).

## Module map

- `config.rs` / `config_file.rs`: settings to typed config; TOML and `.env`.
- `cli.rs` / `cli_accounts.rs`: `config` and `accounts` commands.
- `server.rs`: MCP tool handlers; `server/drafts.rs`: draft tools.
- `models.rs`: tool DTOs. `errors.rs`: `AppError` to MCP errors.
- `imap.rs`, `smtp.rs`, `ews.rs`, `graph.rs`: protocol backends.
- `oauth2.rs`: token manager. `http.rs`: opt-in HTTP transport.
- `mime.rs`, `message_id.rs`, `pagination.rs`: parsing, ids, cursors.

## Source

Reported by a read-only review of `src/main.rs` and `src/cli.rs` (2026-11-30); log-filter and update-check lines confirmed in code.

# Related Concepts
- [Config loading: settings map to typed ServerConfig](config-loading.md): Startup loads config before the runtime and tracing
