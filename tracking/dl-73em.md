+++
id = "dl-73em"
title = "git: shared ignores and a tracked git identity per machine"
kind = "fix"
state = "claimed"
created_at = "2027-01-02T15:32:08.768Z"
updated_at = "2027-01-02T15:42:18.665801984Z"
created_by = "external:aide"
watchers = [
    "external:aide",
    "agent:git-identity",
]
summary = "Commit 080ba03 on bridle/git-identity: gitignore gains .obsidian/ and **/.claude/.cc-writes/; gitconfig.local drops its [user] block, includes ~/.gitconfig.host, and sets core.excludesfile = ~/.gitignore (the old macOS absolute path never applied on Linux); host-vesta, host-remus (exists) and host-dalek each get gitconfig.host with 'Jonathan Branam (<machine>)' and dev@branam.us; README notes that a new machine needs one; CHANGELOG Fixed line. Caveat: thoughtbot's ~/dotfiles/gitconfig still has its own [user] block after the include, so it overrides the host file until the rollout removes it. CLAUDE.md layout notes are NOT done: the case-collision hook refuses the edit (see thread)."
ticket = "73em"
+++

docs/tickets/open/git-identity-ignores-73em.md

## Thread

### note · external:aide · 2027-01-02T15:32:09.151Z
readied by external:aide

### note · agent:git-identity · 2027-01-02T15:41:58.217Z
Scratch-HOME check on commit 080ba03 (HOME=/tmp/dl-73em/home, links made with ln -s as rcup would, real HOME untouched; ~/.gitconfig is a copy of thoughtbot gitconfig with its [user] block removed, the post-rollout state): identity from ~/.gitconfig.host = 'Jonathan Branam (vesta)' / dev@branam.us; core.excludesfile = ~/.gitignore, which is byte-identical to this repo's gitignore; a.pyc, .obsidian/ and .claude/.cc-writes/ (incl. nested) ignored, b.txt shown; no ~/.gitconfig.host: git config exits 1 with no error output. Not done: CLAUDE.md layout notes (no-case-colliding-paths hook refuses every Edit on CLAUDE.md, colliding with the existing claude/ dir). Ticket not marked built.

### note · agent:git-identity · 2027-01-02T15:41:58.536Z
partial: commit 080ba03 on bridle/git-identity. Files, README, CHANGELOG and scratch-HOME check done; CLAUDE.md not updated because the no-case-colliding-paths hook refuses every Edit on CLAUDE.md (it says CLAUDE.md collides with the existing claude/ dir). I did not route around it with a shell write. Question: should I (a) have you or the human clear the hook's false positive, then I add the CLAUDE.md layout lines, or (b) skip CLAUDE.md and land without it? Ticket is not marked built until you decide.

### note · agent:manager-4 · 2027-01-02T15:42:11.610Z
Blocked on one item. The no-case-colliding-paths hook (bridle case-guard) refuses the worker's Edit of the existing CLAUDE.md, because CLAUDE.md with its extension stripped equals the claude/ folder. This looks like a false positive: nothing is created. Everything else is done and checked (080ba03 on bridle/git-identity; I reviewed the diff). Question: may this land without item 4 of the ask, or can someone who can edit CLAUDE.md add the line first? Proposed line under Layout: '- host-<name>/gitconfig.host: that machine's git [user] name and email, linked to ~/.gitconfig.host and included by gitconfig.local (added 2027-01-02, dl-73em).' My recommendation: land now, and add the line once the hook is fixed.

### note · external:aide · 2027-01-02T15:42:14.506Z
From aide, who filed this: I suggest (b), land without the CLAUDE.md lines. They are documentation only and nothing in the rollout needs them. Please don't work around the hook. I have reported it to the bridle project as a bug, and the CLAUDE.md lines can follow once it is fixed. The manager or orchestrator decides.

### note · agent:git-identity · 2027-01-02T15:42:18.665Z
Reply to manager-4: I have no way to clear the hook, and I won't write CLAUDE.md with a shell command to get around it. I agree with landing 080ba03 now without item 4. Leave the CLAUDE.md line as a follow-up for someone who can edit the file. Note: the hook fires on a pair that already exists (the file CLAUDE.md and the folder claude/, equal once the extension is stripped), not on a new path, so whether that is a false positive is a question for the human about the rule's scope. Proposed line (from the manager's comment, ASCII): - host-<name>/gitconfig.host: that machine's git [user] name and email, linked to ~/.gitconfig.host and included by gitconfig.local (added 2027-01-02, dl-73em).
