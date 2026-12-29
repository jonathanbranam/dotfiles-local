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
---

## The ask

tmux-resurrect restores a pane whose title is blank in the home folder instead of its project folder. On vesta, 2026-12-29, 9 panes came back in the wrong place. The human: "it reminds me of a [bug] we found and fixed in tmux resurrect already. That bug should be fixed and applied here in this machine. [...] It should be in dotfiles setup".

Cause: the save file is tab-separated and bash `read` with IFS=tab merges consecutive tabs, so a blank title shifts every later field by one and the folder is read as the title.

The earlier fix exists only as uncommitted edits in dalek's ~/.tmux/plugins/tmux-resurrect (orchestrator@dalek, m-0548). It was never in the dotfiles. The patch:

```diff
diff --git a/scripts/restore.sh b/scripts/restore.sh
index 1a5e3f9..7fd48a2 100755
--- a/scripts/restore.sh
+++ b/scripts/restore.sh
@@ -176,6 +176,7 @@ new_pane() {
 restore_pane() {
 	local pane="$1"
 	while IFS=$d read line_type session_name window_number window_active window_flags pane_index pane_title dir pane_active pane_command pane_full_command; do
+		pane_title="$(remove_first_char "$pane_title")"
 		dir="$(remove_first_char "$dir")"
 		pane_full_command="$(remove_first_char "$pane_full_command")"
 		if [ "$session_name" == "0" ]; then
diff --git a/scripts/save.sh b/scripts/save.sh
index 01edcde..ad9d6ff 100755
--- a/scripts/save.sh
+++ b/scripts/save.sh
@@ -39,7 +39,7 @@ pane_format() {
 	format+="${delimiter}"
 	format+="#{pane_index}"
 	format+="${delimiter}"
-	format+="#{pane_title}"
+	format+=":#{pane_title}"
 	format+="${delimiter}"
 	format+=":#{pane_current_path}"
 	format+="${delimiter}"
```

Checked by the orchestrator in a scratch clone: it applies cleanly to vesta's plugin version (cff343c) and both scripts pass `bash -n`; blank and non-blank titles parse correctly. No full save and restore was run.

Fix: keep the patch file in this repo and add a small script, called from `hooks/post-up`, that applies it to ~/.tmux/plugins/tmux-resurrect. The script must:
- do nothing when the plugin is not installed or the patch is already applied (`git apply --reverse --check`), as on dalek;
- warn and change nothing when the patch no longer applies, and never fail rcup;
- still let `claude-settings-sync` run (post-up currently ends in `exec`).

Rejected: a fork of the plugin (one more repo to maintain for a two-line change).

Not covered: the scheduled dotfiles update runs `rcup -K`, which skips hooks, so each machine needs one manual rcup. A plugin update may conflict with the local edit; note both in the README.

Do NOT touch the live plugin, stop or restart tmux.service, or run `tmux kill-server`: the human's live sessions are in it. The orchestrator installs it after the merge. Test on a clone in a scratch folder.

Check: on a scratch clone the script applies the patch, a second run changes nothing, a conflicting clone gives a warning and exit 0, and a missing plugin is silent.

Install note: old saves have titles without the leading colon; restoring one with the patch cuts the first character off non-blank titles. Make a new save right after installing. Model: Sonnet.
