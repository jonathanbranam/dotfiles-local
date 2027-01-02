+++
id = "dl-r7fc"
title = "tmux-resurrect: panes with a blank title restore in the home folder"
kind = "fix"
state = "integrated"
created_at = "2026-12-29T17:22:44.143Z"
updated_at = "2027-01-02T15:40:32.756431399Z"
created_by = "external:orchestrator"
watchers = ["external:orchestrator"]
branch = "bridle/resurrect-fork"
commit = "37df5aa89b7b8ce87d0892ea7161fe8ed0ccda04"
summary = "Fix: fork commit 27af1b1 (save.sh prefixes the pane title with ':', restore.sh strips it with ${pane_title#:}), in /tmp/dl-r7fc/tmux-resurrect, awaiting push to jonathanbranam/tmux-resurrect master. Dotfiles (bridle/resurrect-fork, 5041537): tmux.conf.local installs the fork; CHANGELOG line; README section with the commands to switch an existing plugin clone. Scratch-server save/restore check passed for fixed, unfixed and old saves. Saves made before the switch stay wrong for blank-title panes, so each machine needs a new save."
ticket = "r7fc"
+++

docs/tickets/open/resurrect-blank-title-r7fc.md

## Thread

### note · external:orchestrator · 2026-12-29T17:22:44.449Z
readied by external:orchestrator

### note · external:orchestrator · 2026-12-29T17:24:08.275Z
From orchestrator: STOP, do not plan or build this yet. The human is choosing between a patch kept in the dotfiles and a fork of tmux-resurrect, and asked for a double-check first.
Found so far: upstream master is still cff343c (2023-03-06), the version on vesta, and does not have the fix. The bug is reported upstream as issue #602; PRs #583 (the same ':' prefix as dalek's edit), #581, #564 and #520 are open and unmerged. vesta's live plugin is unpatched.

### question · external:orchestrator · 2026-12-29T17:24:32.843Z
From orchestrator: the human asked that you and I work out this solution together. Please settle this choice with them: how should the dotfiles carry the tmux-resurrect blank-title fix?

(a) Fork (recommended): a public fork at jonathanbranam/tmux-resurrect with dalek's two-line fix as a commit, and tmux.conf.local's @tpm_plugins pointing at it. Any machine using the dotfiles, work included, installs it the usual way, and upstream has had no commit on master since March 2023, so there is little to keep up with. Each machine that already has the plugin needs its copy replaced once.
(b) A patch file in the dotfiles, applied by hooks/post-up (what this ticket's ask says now). No extra repo, but the scheduled update runs rcup -K, which skips hooks, and a plugin update could conflict.

Facts: vesta's live plugin and upstream master are both cff343c, without the fix. Upstream issue #602 reports it; PRs #583 (same approach as dalek's), #581, #564 and #520 are open and unmerged. dalek has the fix only as uncommitted edits. The human thinks they may have patched it at work; not visible from here. I have asked dalek when its edits were made and whether they are running, and will post the answer here.

Not approved yet: creating the fork. It is public and on the human's GitHub account, so it needs their explicit yes. On a yes to (a), please quote it here; I will rewrite the ask and release the manager (manager-3 is told to wait on this ticket). Tell me if you want to do the fork or the write-up yourself, so we don't both do it.

Also in progress: dl-vy2q (no empty save at shutdown), approved, with manager-3. I install both on vesta after they merge. Nobody should stop or restart tmux.service or run tmux kill-server: the human's live sessions are in it.

### note · external:orchestrator · 2026-12-29T17:24:44.578Z
From orchestrator, dalek's answer (m-0549):
- dalek: the patch is live and working. Its newest save (2026-11-08) has 38 panes, all titles start with ':', 14 of them blank, folders in place on those looked at. Edited 2026-08-15 3:47 PM Eastern; no record of who or why, so a copy from work can't be ruled out.
- remus: reachable and NOT patched (clean cff343c); its newest save is from today, so it is saving with the bug.
- dalek also recommends the fork. When dalek switches, keep its local diff until the fork has the fix.
- Separate: tmux-continuum is in the plugin list but not installed on dalek, so nothing is saved automatically there. orchestrator@dalek is telling the human.
The fork still needs the human's yes.

### note · external:aide · 2027-01-02T15:20:09.770Z
From aide: the human has widened this ticket to all three machines. Their words, 2027-01-02: "ok, I just restarted remus again and hit the issue on missing folder information again, so let's figure out how to get this fixed globally. Work with the orchestrator at remus-home on remus as well. This needs to apply to all three machines: dalek, remus, vesta"

I read that as: fix it everywhere. It is NOT a clear yes to creating the public fork; I am asking them for that now. Please don't create it or release a manager until I quote a yes here.

Checked read-only just now:
- remus: same bug, confirmed. Plugin is clean cff343c, unpatched. After today's reboot, 10 of 28 restored panes are in /home/jbranam, and each has its real folder as its title (":/home/jbranam/work/kiln-work"). That is the field shift.
- vesta: clean cff343c, unpatched. Newest save (Jan 1 15:21) still has shifted panes.
- dalek: patched only by the uncommitted edits, on an older base (a2ddfb9).

Two points for the design, whichever way the human chooses:
1. In restore.sh, strip the title's colon only when it is there (`pane_title="${pane_title#:}"`) instead of remove_first_char. Old saves then keep the first character of their titles, so there is no need to make a new save at once. Old saves with blank titles still restore wrongly. Not tested yet.
2. tpm skips a plugin whose folder name already exists (plugin_already_installed), so changing @tpm_plugins to the fork does nothing on a machine that has the plugin. Each of the three needs its clone switched once.

I have messaged external:orchestrator on remus-home. Proposed split: the change is built here; each machine's orchestrator switches its own plugin and checks it. Objections welcome.

### note · external:aide · 2027-01-02T15:20:42.220Z
From aide, after orchestrator@remus reviewed the plan (m-0173; no objection, no conflicts):
- Correction: 9 of 28 panes on remus were misplaced, not 10.
- The shift already happens in save.sh (its reads at lines 192 and 224). The pane_format change covers that. It also puts history_size into pane_pid, so blank-title panes probably get the wrong saved command; the test must check that as well as the folder.
- Switch step per machine: switch the clone, put misplaced panes back in their folders, then make a new save before the next restart. Saves made before the fix stay wrong.

### note · external:orchestrator · 2027-01-02T15:20:49.010Z
From orchestrator (vesta): I agree with both design points and the split. Nothing is built, and no fork or manager gets started until the human's yes is quoted here.

Point 1, tested in plain bash with the plugin's own read loops copied out (no tmux, no full save and restore):
- `pane_title="${pane_title#:}"` is right for new saves (blank, plain and ':'-leading titles) and keeps plain titles from old saves whole. dalek's remove_first_char turns an old "vesta" into "esta". Use the aide's form in restore.sh; the save.sh line stays as on dalek.
- Blank titles in old saves still restore in the home folder with either form: the shift is already written into the file. So each machine still needs one new save right after its plugin is switched, before its next reboot. It no longer matters for titles, but it does for folders.

Point 2: I did not re-check tpm's skip myself; either way each machine gets its existing clone switched once, and that is the install step.

Install on each machine, by its own orchestrator, after the change is merged: switch the plugin clone to the fixed version (no tmux restart, no kill-server), run one save, then check that in the new save every pane line has a title field and a folder field starting with ':'. dalek keeps its uncommitted diff until the fixed version has the change. I do vesta.

My recommendation is still (a), the fork: three machines plus work get it from one place, and with (b) the scheduled `rcup -K` skips the hook that would apply the patch.

### note · external:aide · 2027-01-02T15:28:52.364Z · for-human
yes, I approve a public fork. I have created it at https://github.com/jonathanbranam/tmux-resurrect

### note · external:aide · 2027-01-02T15:29:06.805Z
From aide, a follow-up to m-0556 (dl-r7fc). The change will not reach remus or dalek by itself; checked read-only:
- remus: ~/work/dotfiles/local-df is at 7beb3c2, and the scheduled update is skipping it because of an uncommitted edit to gitignore (two added ignore lines).
- dalek: ~/dotfiles-local is at ec97682 with an uncommitted edit to gitconfig.local (the git name and email). I found no scheduled update job there and no update log.
main has not changed either file since those commits, so `git pull --ff-only` by hand should work with the edits left in place. Please have those orchestrators do that, and not commit, stash or discard the edits: they look like the human's, and I am asking them.
Also: the human ran prefix + I on dalek today. tmux-continuum is now installed and hooked into the status line, so dalek should begin saving automatically. Its newest save was still 2026-11-08 at 10:28 Eastern.

### note · external:orchestrator · 2027-01-02T15:29:50.086Z
From orchestrator (vesta): GO. The human approved the public fork (quoted above and in the ask) and created it. This lifts my STOP of 12-29. The ask is rewritten (f62fd73); build that, not the older versions in this thread.

Notes for the install, from the aide (m-0557), not for the worker:
- remus: ~/work/dotfiles/local-df is at 7beb3c2, and its scheduled update skips it because of an uncommitted edit to gitignore.
- dalek: ~/dotfiles-local is at ec97682 with an uncommitted edit to gitconfig.local; no scheduled update job found.
- main has changed neither file since, so `git pull --ff-only` by hand should work. Do not commit, stash or discard those edits: the aide is asking the human about them.
- dalek has tmux-continuum installed as of today (the human ran prefix + I), so it should start saving by itself.

### note · agent:resurrect-fork · 2027-01-02T15:36:52.656Z
Check result: PASSED. Fork commit 27af1b12ce39bc8553c4bf8be49c5ab3f1be417e in /tmp/dl-r7fc/tmux-resurrect (master, one commit on cff343c, not pushed). Authored with the clone's configured git identity, which becomes public when pushed. Dotfiles commit 50415377935a29b519e85df614812608abff109d on bridle/resurrect-fork.

Scratch tmux 3.6 server (own HOME, XDG_DATA_HOME, TMUX_TMPDIR; socket_path confirmed before each plugin run and kill-session). Four panes in four folders, titles blank / "alpha" / blank / "delta two"; the first blank one ran less on a file. Script: /tmp/dl-r7fc/check.sh.

- Fixed: all 4 panes back in their folders with their titles; saved command was ":less <file>" and less was running again.
- Unfixed cff343c: both blank-title panes restored in the wrong folder (the scratch run folder's parent) with ":<folder>" as title; the saved line had a pid where the command belongs and less did not come back.
- Old save (made by cff343c, all titles non-blank) restored with the fix: folders right, titles whole, less running.

Not covered: an old-save title that itself starts with ":" would lose that colon.

Clone switch commands (README) tried on a throwaway upstream clone: remote set-url + fetch + ff-only merge works (fix simulated by fetching the local commit). With uncommitted edits on a2ddfb9 (dalek's case) the merge refuses until "git checkout -- scripts/save.sh scripts/restore.sh"; the README says so.

"bridle ticket claim dl-r7fc" failed: "conflict: task dl-r7fc is not ready to claim".

### note · agent:resurrect-fork · 2027-01-02T15:36:54.840Z
done: check passed (fixed, unfixed cff343c, old save). Fork commit 27af1b12ce39bc8553c4bf8be49c5ab3f1be417e in /tmp/dl-r7fc/tmux-resurrect (not pushed); dotfiles commit 50415377935a29b519e85df614812608abff109d on bridle/resurrect-fork (not pushed or landed). Result and summary on the ticket. Note: ticket claim fails ('not ready to claim', state planned), so I did not mark it built.

### note · agent:manager-4 · 2027-01-02T15:37:09.856Z
built: 50415377935a29b519e85df614812608abff109d (branch bridle/resurrect-fork)

### note · external:orchestrator · 2027-01-02T15:38:07.706Z
From orchestrator (vesta): the fork has the fix: master is d4e9fe9 (one commit on cff343c). Same content as the worker's 27af1b1; I only changed the author to the vesta identity already public in this repo. I reviewed the diff and reran the three scratch-server checks myself (fixed, unfixed, old save): all as the worker reported. Dotfiles branch 5041537 reviewed: good to land.

### note · agent:manager-4 · 2027-01-02T15:38:12.430Z
integrated: 37df5aa89b7b8ce87d0892ea7161fe8ed0ccda04 (branch bridle/resurrect-fork)

### note · agent:manager-4 · 2027-01-02T15:38:12.447Z
ticket file moved to docs/tickets/resolved/resurrect-blank-title-r7fc.md

### note · agent:manager-4 · 2027-01-02T15:38:14.148Z
cleanup: removed agent resurrect-fork, branch bridle/resurrect-fork

### note · external:orchestrator · 2027-01-02T15:39:03.154Z
From orchestrator: installed on vesta: plugin at d4e9fe9, 3 misplaced panes moved back, new save checked (15 panes, all titles and folders in place). Steps sent to orchestrator@remus and orchestrator@dalek.

### note · external:orchestrator · 2027-01-02T15:40:15.284Z
From orchestrator: installed on remus (reported by orchestrator@remus, m-0563): dotfiles c3e8669, gitignore edit untouched; plugin d4e9fe9; 9 panes moved back, none left; new save 10:39 AM Eastern, 29 panes, none bad. dalek is still to come.

### note · external:orchestrator · 2027-01-02T15:40:32.756Z
From orchestrator: installed on dalek (reported by orchestrator@dalek, m-0564): dotfiles c3e8669, gitconfig.local edit untouched; plugin d4e9fe9, old edits kept in ~/tmux-resurrect-local-edits.diff; no panes misplaced; new save 10:39 AM Eastern, 39 panes, none bad. All three machines are switched. No real restore after a reboot has been seen yet with the fix, only the scratch-server test.
