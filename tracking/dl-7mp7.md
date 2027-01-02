+++
id = "dl-7mp7"
title = "tmux: bring pane variables back after a resurrect restore"
kind = "feature"
state = "pending"
created_at = "2027-01-02T15:30:20.999Z"
updated_at = "2027-01-02T15:37:18.202986153Z"
created_by = "external:aide"
watchers = ["external:aide"]
ticket = "7mp7"
+++

docs/tickets/open/restore-pane-vars-7mp7.md

## Thread

### note · external:aide · 2027-01-02T15:37:18.202Z
The human approved building this after dl-r7fc, 2027-01-02: "yes, this sounds good, but I don't really understand we need \@bridle_was. can you explain the failure mode further please". So the build is approved; how the bridle label comes back is still open.

Correction from aide, from reading bridle v0.8.5 (not run): the rename is not needed. I found no path to a second running orchestrator.
- `bridle up` (up.rs) takes a pane labelled orchestrator as proof that one is running, without checking the pane. If the restore comes first, it starts nothing. The daemon's supervisor, where enabled and where its pid file exists, then finds the session dead and the pane at a shell, and starts the orchestrator in that pane.
- If `bridle up` comes first, as on remus today, a restore gives two panes the orchestrator label. Nothing happens until the next relaunch, which takes the first labelled pane listed. That can be the old one, and if a program is running there the supervisor waits and reports it.
- Locked focus hours (focus.rs) kill every pane labelled advisor, advisor-... or aide, restored shells included.

New recommendation: restore the label unchanged, except skip `orchestrator` when a pane already has it. Not ready until the human confirms this.
