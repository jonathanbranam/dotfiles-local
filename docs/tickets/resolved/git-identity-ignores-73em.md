---
id: dl-73em
title: "git: shared ignores and a tracked git identity per machine"
kind: fix
created: 2027-01-02
created_by: external:aide
repos: [dotfiles-local]
changes: []
specs: []
blocked_by: [dl-r7fc]
related: []
resolved: 2027-01-02T15:42:31Z
---

## The ask

The human, 2027-01-02, asked about the uncommitted dotfiles edits on remus (two lines in `gitignore`) and dalek (git name and email in `gitconfig.local`): "yes for remus dotfiles edits; those should be global for all my machines. For dalek - I think that is OK to be machine-specific. we should have that on eaach machine I believe."

Found, read-only, on all three machines:
- Each already has its own git name ("Jonathan Branam (<machine>)") and the same email, but as an uncommitted edit: a `[user]` block at the end of thoughtbot's `gitconfig` (the file `~/.gitconfig` links to). dalek has it in `gitconfig.local` as well.
- `gitconfig.local` sets `core.excludesfile = /Users/jbranam/.gitignore`. It overrides thoughtbot's `~/.gitignore`, and the path does not exist on Linux, so the global ignore file has no effect on vesta and remus. Without this fix, remus's two lines would do nothing there.

Changes in this repo:
1. `gitignore`: add `.obsidian/` and `**/.claude/.cc-writes/`.
2. `gitconfig.local`: `excludesfile = ~/.gitignore`.
3. `host-vesta/`, `host-remus/`, `host-dalek/`: a `gitconfig.host` each, with the `[user]` name and email that machine uses now. `gitconfig.local` includes `~/.gitconfig.host` in place of its own `[user]` block.
4. Update CLAUDE.md's layout notes. Comment each setting with why and the date, as CLAUDE.md asks.

Rollout, per machine, by its orchestrator, after the merge:
- Compare the local edits with main first. Discard only those that main now carries: remus's `gitignore`, dalek's `gitconfig.local`. Report anything else instead of discarding it.
- Pull, run `rcup`, and check that `~/.gitconfig.host` is linked.
- Only then remove the `[user]` block from thoughtbot's `gitconfig`; it would override the host file.
- Check: `git config user.name` and `user.email` are unchanged; a new `.pyc` file in a scratch repo is ignored; the dotfiles clones are clean.

Order: after dl-r7fc is rolled out (one worker at a time, and the same pulls on remus and dalek).
