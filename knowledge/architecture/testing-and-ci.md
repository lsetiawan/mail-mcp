---
type: Architecture
title: Testing layout and CI
description: Unit tests live beside code; tests/stdio.rs and tests/cli.rs drive the real binary; GreenMail tests are ignored and run manually
tags: [testing, ci, greenmail]
generated: { by: "claude-code:claude-sonnet-5-5", at: "2026-11-30T19:33:22Z" }
status: stable
code_refs: ["tests/stdio.rs", "tests/cli.rs", ".github/workflows/ci.yml"]
---

## Layers

- Unit tests in each `src` file (config, config_file, cli_accounts, imap, smtp, ews, graph, oauth2, mime, pagination, message_id, http, server, drafts).
- `tests/stdio.rs`: spawns the real binary (`CARGO_BIN_EXE_mail-mcp`) with a private HOME and temp cwd, removes `USERPROFILE`, `RUST_LOG` and every `MAIL_*` variable, and drives JSON-RPC over stdio with 15 s timeouts; every stdout line must be JSON-RPC. Covers stdout hygiene, `.env` and `MAIL_DOTENV`, inaccessible HOME, `MAIL_CONFIG_FILE=none`, update-check opt-out (a local proxy must not see a connection), transport settings, and fake plaintext IMAP and SMTP servers for host-managed XOAUTH2, `auth_failed` mapping, LOGIN rejection text, and a no-leak assertion.
- `tests/cli.rs`: exit status, no secret echo, and scoped edits for `config` and `accounts` commands.
- Fixtures: `tests/fixtures/greenmail-preload/test@localhost/<Folder>/*.eml`, 11 synthetic messages across INBOX, Archive/2025, Drafts, Newsletters, Sent and Spam.

## Ignored tests

`greenmail_imap_smoke_test`, `greenmail_imap_write_paths_test` (imap.rs), `greenmail_draft_cycle` (drafts.rs) need GreenMail; `live_draft_cycle` needs `LIVE_DRAFTS_ACCOUNT` and a real account; `generate_sample_rfc822_for_append` is a generator. Name new GreenMail tests with `greenmail` so `scripts/test-greenmail.sh` picks them up (`cargo test greenmail -- --ignored --nocapture`).

## Scripts

`scripts/test-greenmail.sh` starts `greenmail/standalone:2.1.8` if nothing answers on the IMAP port (default 3143 mapped to TLS 3993; SMTP 3025; plain IMAP 3144), needs docker and python3. `scripts/test-greenmail-mcp-inspector.sh` also needs jq and npx and drives `@modelcontextprotocol/inspector@2.17.0`. `scripts/run-mcp.sh` is a local wrapper needing a release binary and a repo-root `.env`.

## CI

`ci.yml` runs fmt, clippy with warnings denied, and `cargo test` on every PR and push to main. `imap-integration-tests.yml` is manual only.

## Gotchas for new tests

Keep the `env_remove` of `MAIL_*` in any binary-spawning test, use the temp HOME, keep stdout JSON-RPC only, keep no-leak assertions for new auth paths, and avoid long hardcoded waits. The unreadable-file permission test silently passes when run as root.

## Source

Reported by a read-only review of tests, scripts and workflows (2026-11-30).

# Related Concepts
- [Startup sequence and module map](startup-and-module-map.md): Black-box tests exercise the startup sequence
