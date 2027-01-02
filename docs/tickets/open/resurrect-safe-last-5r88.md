---
id: dl-5r88
title: "tmux-resurrect: a broken save replaces the last good one"
kind: fix
created: 2027-01-02
created_by: external:aide
repos: [dotfiles-local]
changes: []
specs: []
blocked_by: []
related: [dl-r7fc, dl-vy2q, dl-7mp7]
---

## The ask

From the human, paraphrased by the notes aide (m-0255, 2027-01-02, not a direct quote): besides the blank-title bug, they have had a problem with the `last` file being overwritten, and would like a fix looked for, since the plugin is forked anyway.

Cause (save_all in the fork's scripts/save.sh, d4e9fe9): it writes straight into the final file, in several steps, then points `last` at it whenever it differs from the previous save. Nothing checks that the save is complete. The file name has one-second resolution, so two saves in the same second write into one file.

Seen on vesta:
- Empty: tmux_resurrect_20261229T112335.txt is 0 bytes, saved during a shutdown. dl-vy2q removed that trigger on vesta; the plugin would still accept an empty save from any other cause.
- Doubled: tmux_resurrect_20261224T081533.txt and ...T084535.txt hold every pane twice (40 lines for 20 panes) and two `state` lines, which fits two saves writing into one file at once.
No empty save was found on remus or dalek.

Proposed fix, in the fork:
1. Write to a unique temporary file in the save folder, with a name the plugin's cleanup and restore do not match.
2. Accept it only if it has at least one pane line and one window line, and ends with exactly one state line. Otherwise delete it, leave `last` alone and show a tmux message.
3. Rename it to its final name, then move `last`. Two saves at once then each produce a whole file.
4. Keep the post-save-layout hook's argument a real save path: dl-7mp7 plans to use it.

Not covered: a complete but small save, for example if tmux starts without restoring and saves 15 minutes later. It can't be told from windows closed on purpose. Older saves are kept for 30 days, so `last` can be pointed back by hand; put the command in the README.

Test on a scratch tmux server with its own socket and save folder, never the live one: normal save and restore; the server gone mid-save; two saves started together; an unchanged save. Scripts must work on macOS (dalek) too.

Rollout as for dl-r7fc: push to the fork, then each machine's orchestrator updates its plugin clone and checks a new save. No tmux restart.
