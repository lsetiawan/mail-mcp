---
type: Decision
title: Releases are cargo-dist driven; Docker stays minimal and manual
description: "Tags v*.*.* build releases through cargo-dist; npm tarball is attached but not published; Docker publish is manual"
tags: [release, cargo-dist, docker, npm]
generated: { by: "claude-code:claude-sonnet-5-5", at: "2026-11-30T18:36:35Z" }
status: stable
---

## Decision

- Pushing a `v*.*.*` tag runs `.github/workflows/release.yml`, which builds archives, the shell and PowerShell installers, the Homebrew formula, and an npm installer tarball attached to the GitHub Release.
- The npm package (`@tecnologicachile/mail-mcp`) is not published to the registry from CI: `publish-jobs = ["homebrew"]`. The upstream scope `@bradsjm` is not controlled by this project, so publishing would 404. Re-enabling needs an npm org the maintainers control and trusted publishing.
- Installer generation stays dist-managed; no hand-maintained installer scripts.
- Linux x64 target stays `x86_64-unknown-linux-gnu`.
- `publish-docker.yml` is `workflow_dispatch` only; run it against the tag after releasing. Image is a builder stage plus `scratch`, with the base image pinned by digest.
- Keep package versions, dist artifacts and tags aligned.

## Supply chain

Hand-maintained workflows pin actions to commit SHAs; `release.yml` is dist-generated and is not.

## Source

AGENTS.md, dist-workspace.toml.

# Related Concepts
- [Stdio is the default MCP transport](stdio-default-transport.md): Docker and npm distribution keep stdio as the default transport
