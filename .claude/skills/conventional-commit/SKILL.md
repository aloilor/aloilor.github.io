---
name: conventional-commit
description: Create Conventional Commits, and push if asked. Use when the user asks to commit or push.
---

# Conventional Commit

1. Inspect `git status --short` and `git diff HEAD`.
2. Commit the whole worktree, including changes made before the session or by hand, unless the user narrows the scope. Split unrelated changes into logical commits; ask only when the split is materially ambiguous.
3. Write each message as `<type>[scope][!]: <description>`. Add a body or footers only for durable context, issue references, `BREAKING CHANGE:`, or trailers the environment requires. If a hook fails, fix the cause or report it.
4. End with a clean worktree, or report what was left out and which instruction excluded it.

When asked to push, run `git push` after the commits succeed, using `git push --set-upstream origin HEAD` if the branch has no upstream. If the push fails, report the error; do not rebase or retry another way.

Never amend, rewrite history, force-push, bypass hooks with `--no-verify`, or discard changes unless the user explicitly asks.
