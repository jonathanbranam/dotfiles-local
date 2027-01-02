---
id: dl-r7fc
title: "tmux-resurrect: panes with a blank title restore in the home folder"
kind: fix
created: 2026-12-29
created_by: external:orchestrator
repos: [dotfiles-local]
changes: []
specs: []
blocked_by: []
related: [dl-vy2q]
resolved: 2027-01-02T15:38:12Z
---

## The ask

tmux-resurrect restores a pane whose title is blank in the home folder instead of its project folder. Fix it on all three machines (dalek, remus, vesta) through a fork of the plugin that the dotfiles install.

The human, 2026-12-29: "it reminds me of a [bug] we found and fixed in tmux resurrect already. That bug should be fixed and applied here in this machine. [...] It should be in dotfiles setup". 2027-01-02: "let's figure out how to get this fixed globally. [...] This needs to apply to all three machines: dalek, remus, vesta". And on the fork, 2027-01-02 (via aide): "yes, I approve a public fork. I have created it at https://github.com/jonathanbranam/tmux-resurrect".

Cause: the save file is tab-separated and bash `read` with IFS=tab merges consecutive tabs, so a blank title shifts every later field by one and the folder is read as the title.

### Part 1: the fix, as one commit for the fork

The fork's only branch, master, is at cff343c (same as upstream). Clone it over https into a new folder, /tmp/dl-r7fc/tmux-resurrect, and commit there on master:

- `scripts/save.sh`, pane_format: `format+="#{pane_title}"` becomes `format+=":#{pane_title}"`.
- `scripts/restore.sh`, restore_pane: first line of the read loop, `pane_title="${pane_title#:}"`. Not remove_first_char (dalek's uncommitted edit uses it): that cuts the first character off the titles in old saves.

Nothing else in the fork changes. The worker does not push it: put the commit hash and the folder on this thread. The orchestrator reviews the commit and pushes it to the fork's master.

### Part 2: the dotfiles

- `tmux.conf.local`, `@tpm_plugins`: `tmux-plugins/tmux-resurrect` becomes `jonathanbranam/tmux-resurrect`. Keep the columns lined up.
- `CHANGELOG.md`, Unreleased / Fixed: one line.
- README, where it covers tmux (or a short note if it does not): a machine that already has the plugin keeps its old clone, because tpm skips a plugin whose folder exists; give the commands that point the clone at the fork.

### Check: a full save and restore on a scratch tmux server

Never on the live server: the human's sessions are in it. Nobody stops or restarts tmux.service, runs `tmux kill-server`, or touches ~/.tmux/plugins or the real save folder.

- Unset TMUX and TMUX_PANE, and set HOME, XDG_DATA_HOME and TMUX_TMPDIR to folders under /tmp/dl-r7fc, with a minimal tmux.conf of its own. The plugin's scripts call plain `tmux`, so start them from inside the scratch server (`tmux run-shell`, or a pane), and first check that `tmux display -p '#{socket_path}'` there is the scratch socket.
- Set up panes with blank and non-blank titles in different folders, one blank-title pane running a program resurrect restores (for example `less <file>`). Save, end the scratch sessions with `kill-session`, start a fresh scratch server, restore.
- Expect: each pane back in its folder with its title, and the blank-title pane's program running again.
- Do the same once with the unfixed cff343c, to show the test catches the bug.
- Old save: a save made by cff343c with only non-blank titles restores under the fix with titles whole.
- Post the result on this thread.

### Order and install

1. Worker: both parts and the check. 2. Orchestrator: review and push the fork commit. 3. Manager: land the dotfiles branch, after the orchestrator says the fork has the fix. 4. Each machine's orchestrator (vesta, remus, dalek) installs: pull the dotfiles, point the existing plugin clone at the fork, put misplaced panes back in their folders, make a new save before the next restart, check that save. dalek keeps its uncommitted edits until the fork has the fix.

Old saves with blank titles stay wrong with any fix (the shift is already in the file), hence the new save.

Rejected: a patch file in this repo applied by hooks/post-up. The scheduled update runs `rcup -K`, which skips hooks, and a plugin update could conflict with the local edit.

Related upstream: issue #602; PRs #583 (same ':' prefix), #581, #564, #520, all unmerged. Model: Sonnet.
