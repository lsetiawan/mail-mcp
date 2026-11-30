---
type: Decision
title: Stdio is the default MCP transport
description: MCP runs over stdio by default; streamable HTTP is opt-in via MAIL_MCP_TRANSPORT=http and never implicit
tags: [transport, mcp, docker]
generated: { by: "claude-code:claude-sonnet-5-5", at: "2026-11-30T18:22:39Z" }
status: stable
governance: constraint
code_refs: ["src/main.rs", "src/http.rs"]
---

## Decision

The server speaks MCP over stdio by default. A streamable HTTP transport exists (`src/http.rs`) but is opt-in through `MAIL_MCP_TRANSPORT=http` and `MAIL_MCP_HTTP_*`.

## Constraints

- Never make HTTP the default, and never enable it implicitly in Docker.
- Transport settings are environment-only and are not a TOML field.

## Source

AGENTS.md (Docker notes, config notes) and docs/advanced-configuration.md.

# Related Concepts
- [Config precedence: process env over TOML, transport env-only](config-toml-env-precedence.md): Transport keys are environment-only, outside TOML
