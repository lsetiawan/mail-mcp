# Pixi Environments & Dependencies

**Load when:** running `okf`, adding or changing a pixi package, or editing
`pixi.toml`.

## Scope

Pixi manages **tooling only** in this repository, currently the `okf` CLI from
`okf-agent-memory`. The Rust build, lint, and test commands stay on Cargo (see
`AGENTS.md`). Never use `pip`, `conda`, or `venv` directly.

## Setup

```bash
pixi install          # idempotent; creates .pixi/envs/default
pixi run okf version  # the binary is `okf`, not `okf-agent-memory`
```

## Adding Dependencies

```bash
pixi add <package-name>   # updates pixi.toml and pixi.lock
pixi install              # after any manual pixi.toml edit
```

Commit `pixi.lock` together with `pixi.toml`. Adding a package needs a stated
justification; see [contribution-discipline.md](contribution-discipline.md).

## Channels and Platforms

- Channel: `conda-forge` only.
- Platforms: `osx-arm64` today. Add others in `[workspace] platforms` when CI or
  teammates need them, then run `pixi install`.

## OKF CLI

Project memory is the bundle in `knowledge/`. From the repo root `okf` defaults
to that path. See the `okf-memory` skill for commands and rules.
