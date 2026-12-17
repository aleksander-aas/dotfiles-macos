# Global agent instructions

## Git

- Use a git worktree for your own work, so it never collides with what I have open in the main checkout. Worktrees are
  permanently allowed: create one with `git worktree add` (or the worktree tool/agent option) from an up-to-date `main`,
  on its own branch, without asking first.
- Leave the main checkout alone: don't switch its branch, and don't create, edit or delete files there. It holds my own
  work in progress.

## Claude scheduled tasks

- Never symlink anything under `~/.claude/scheduled-tasks/`: the task folder and its `SKILL.md` must be real files. The
  Claude desktop app refuses to read a task file through a symlink, and the run fails with "could not read task
  instructions". To keep a task in dotfiles, copy the file there and back; see `claude/README.md` in my dotfiles repo.
