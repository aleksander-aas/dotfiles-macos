# Global agent instructions

## Git

- Use a git worktree for your own work, so it never collides with what I have open in the main checkout. Worktrees are
  permanently allowed: create one with `git worktree add` (or the worktree tool/agent option) from an up-to-date `main`,
  on its own branch, without asking first.
- Leave the main checkout alone: don't switch its branch, and don't create, edit or delete files there. It holds my own
  work in progress.
