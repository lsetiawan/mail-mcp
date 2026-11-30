---
type: Architecture
title: "Error model: AppError to MCP errors"
description: Six AppError variants map to MCP ErrorData with a stable code string; tool failures from backends often return Ok with status failed
tags: [errors, mcp, error-codes]
generated: { by: "claude-code:claude-sonnet-5-5", at: "2026-11-30T19:33:21Z" }
status: stable
code_refs: ["src/errors.rs"]
---

## Variants (`src/errors.rs`)

`AppResult<T>` is `Result<T, AppError>`. `to_error_data` maps:

| Variant | MCP constructor | `code` |
|---|---|---|
| InvalidInput | invalid_params | invalid_input |
| NotFound | resource_not_found | not_found |
| AuthFailed | invalid_request | auth_failed |
| Timeout | internal_error | timeout |
| Conflict | invalid_request | conflict |
| Internal | internal_error | internal |

Timeouts are distinguished only by the `code`. `AppError::invalid()` is the convenience constructor. Messages are short, lowercase and name the field (for example `{field} must have at most 50 recipients`).

## Two copies of the code strings

`app_error_code` in `src/server.rs` duplicates the code strings from `errors.rs`; keep them in step.

## Where errors become results

Validation, gating and precondition failures return `Err(AppError)`. Failures from the backend (connect, fetch, parse) are usually returned as `Ok` with `status: failed` and an `issues` array; see the tool handler pattern. `finalize_tool` maps errors through `to_error_data`.

## Source

Reported by a read-only review of `src/errors.rs` and `src/server.rs` (2026-11-30).
