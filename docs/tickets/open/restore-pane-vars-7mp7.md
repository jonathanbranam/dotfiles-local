---
id: dl-7mp7
title: "tmux: bring pane variables back after a resurrect restore"
kind: feature
created: 2027-01-02
created_by: external:aide
repos: [dotfiles-local]
changes: []
specs: []
blocked_by: [dl-r7fc]
related: []
---

## The ask

The human, 2027-01-02: "Ideally, I would also like resurrect to bring pack our pane variables. I'm not sure how that fits in with tmux-resurrects design or goals, however."

"Pane variables" is read as tmux pane options (`@name`, set with `set-option -p`). Two tools set them:
- bridle: `@bridle` on a pane names its session (aide, orchestrator, advisor-...).
- flume, on remus. The human, 2027-01-02: "flume is a new solution similar to bridle that also uses tmux pane variables". It sets `@flume_agent=<name>` on a pane, and `@flume_agents` and `@flume_epic` on a window (flume 0.62.1, src/daemon/sessions.ts). `flume agent` without `--name` reads the name from the pane's `@flume_agent`, so bringing it back lets an agent be restarted in its old pane. None were set when remus was checked on 2027-01-02; it had just been rebooted.

How it fits: tmux-resurrect does not save pane options, but it runs hooks for extras like this: `@resurrect-hook-post-save-layout` (passed the save file's path) and `@resurrect-hook-post-restore-all`. No change to the plugin or the fork (dl-r7fc) is needed.

Proposed: a small tracked script, called from those two hooks in `tmux.conf.local`, so all three machines get it.
- Save: write every pane's and every window's `@` options to a file beside the save it belongs to, so restoring an older save uses the matching options.
- Restore: set them on the same session, window and pane. Window options matter to flume, which uses them to choose where to open agents.
- Handle session names with spaces, and panes or sessions that no longer exist.

Don't use the lines from `bridle up --print-tmux-hooks` as they are. Tested on a scratch tmux 3.6 server: the doubled `##` is stored as is, so the file gets the literal text `#{session_name}:...` and no tags. A session name with a space would also break its restore loop.

Open question for the human, with a recommendation: should `@bridle` come back as is? After a restore the pane holds a plain shell, not the session the tag names. orchestrator@remus warns (m-0173) that the old tag "could mark an empty shell as a second orchestrator", since `bridle up` starts the orchestrator in its own session at boot; not tested. Recommended: restore `@bridle` under another name, such as `@bridle_was`, so the human can see what ran there and bridle is not misled. Other `@` options, flume's included, come back unchanged.

Check before building: how flume treats a restored pane that has `@flume_agent` but holds only a shell (`flume agent` started there, its choice of a free pane, `flume doctor`). Not checked yet; ask flume's aide or orchestrator on remus.

Order: after dl-r7fc, which touches the same file and the same restores. Overlaps remus-home's re-z2uq (`@bridle` only, remus only), which this would replace. Its constraints hold here too: no untracked local edits on any machine.

Test on a scratch tmux server with its own socket, never the live one.
