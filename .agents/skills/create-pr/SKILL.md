---
name: create-pr
description:
  Use when a branch's work is complete and ready to be proposed for review
  against main, or when the user asks to open a pull request.
---

# Create PR

Create a pull request for the current branch.

## Instructions

1. Run these commands in parallel to understand the current state:

   - `git status` (never use `-uall`)
   - `git diff --stat` (check for uncommitted changes)
   - `git branch --show-current` (current branch)
   - `git log --oneline main..HEAD` (all commits being PR'd)
   - `git diff main...HEAD --stat` (full diff summary against main)

2. If there are uncommitted changes, ask whether to commit first.

3. Work through the pre-PR checklist in
   [`contribution-discipline.md`](../../rules/contribution-discipline.md) before
   going further. At minimum:

   - Search open and closed PRs and issues for duplicates:
     `gh pr list --state all --search "<terms>"` and
     `gh issue list --state all --search "<terms>"`. If a duplicate
     exists, stop and tell the user.
   - Run `cargo fmt -- --check`, `cargo clippy --all-targets -- -D warnings` and `cargo test`. Stop if any fails.

4. Analyze ALL commits in the branch (not just the latest) to draft:

   - **Title**: Use conventional commit format: `type(scope): short description`
     (under 70 chars)
   - **Body**: the problem solved, what changed, and specific steps to test,
     with `Resolves #<issue>` when one exists. Disclose AI assistance.

5. Show the user the complete diff (`git diff main...HEAD`), the title, and the
   drafted body. Do not continue without their explicit approval.

6. If the branch hasn't been pushed, push with `git push -u origin <branch>`.

7. Create the PR with the approved title and body:

```bash
gh pr create --title "type(scope): description" --body-file <path-to-approved-body>
```

8. Return the PR URL to the user.

## Title Convention

Use the same conventional commit types as the `commit` skill:

- `feat(scope):` for new features
- `fix(scope):` for bug fixes
- `refactor(scope):` for restructuring
- `docs(scope):` for documentation
- `chore(scope):` for maintenance

## Rules

- Keep title under 70 characters
- Never skip the duplicate search, the validation gate, or the user's
  approval of the complete diff
- Give specific test steps in the body
- Never create a PR from `main` to `main`
- If the branch name contains a hint (e.g., `feat/`, `fix/`), use that as the
  commit type
- On an AI-assisted PR, disclose it in the body and/or apply the `ai-assisted`
  label.
  AI-assisted commits carry an `Assisted-by: <harness>:<model>` trailer and
  never an agent-added `Signed-off-by:` — see the `commit` skill for the format
- NEVER add "Generated with" or similar marketing lines to PR titles or bodies.
  This is attribution, not promotion
- If the PR is large or complex, consider breaking it into smaller PRs with
  focused scope and clear dependencies
