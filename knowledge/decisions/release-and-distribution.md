---
type: Decision
title: Releases are cargo-dist driven; Docker stays minimal and manual
description: "Tags v*.*.* build releases through cargo-dist; Docker publish is manual workflow_dispatch against the tag"
tags: [release, cargo-dist, docker, npm]
generated: { by: "claude-code:claude-sonnet-5-5", at: "2026-11-30T18:22:39Z" }
status: stable
---

## Decision

- Pushing a `v*.*.*` tag runs `.github/workflows/release.yml`, which builds archives, the shell and PowerShell installers, the npm package `@bradsjm/mail-mcp` and the Homebrew formula.
- Installer generation stays dist-managed; no hand-maintained installer scripts.
- Linux x64 target stays `x86_64-unknown-linux-gnu`.
- `publish-docker.yml` is `workflow_dispatch` only; run it against the tag after releasing. Image is a builder stage plus `scratch`.
- Do not change the npm scope `@bradsjm` without an explicit request. Prefer npm trusted publishing (OIDC and provenance).
- Keep package versions, dist artifacts and tags aligned.

## Source

AGENTS.md.

# Related Concepts
- [Stdio is the default MCP transport](stdio-default-transport.md): Docker and npm distribution keep stdio as the default transport
