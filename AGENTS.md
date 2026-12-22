# AGENTS.md

## Git & Release

- **Commit and push (continuous `main` flow, all environments):** After finishing a coding task and passing local checks, commit with git hooks enabled (`git commit`) and push to `origin/main` immediately — do not leave unpushed local commits behind. Use `--no-verify` only when a hook fails due to an environment issue, and explain why. If `git push` is blocked by remote permissions (`HTTP 403`) or branch protection, report the exact block.
- **Release & deploy gate:** **Never** create or push release tags (`v*`, `cli-v*`, `console-v*`), publish GitHub releases, or trigger manual deployments unless the user explicitly asks to release in the latest prompt.
