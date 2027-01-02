+++
id = "dl-txdt"
title = "Opt-in migrations are pending in this project"
kind = "chore"
state = "dropped"
created_at = "2026-11-14T12:05:25.092Z"
updated_at = "2027-01-02T15:29:32.348375595Z"
created_by = "human"
watchers = ["human"]
+++

These migrations are opt-in: bridle does not run them at start-up, because they rewrite this project's files and want a review first. Decide whether this project needs each one, and if so run it on the trial or integration branch and commit the result:

- 0002-standard-ticket-fields: Rename ticket frontmatter fields to the standard names and qualify ticket ids with the project prefix (ticket syqn).
- 0004-ticket-links-in-frontmatter: Carry the daemon's blocks, parent and related edges between tickets into their frontmatter and drop the `tasks:` list (ticket 3v75).
- 0005-a-ticket-for-every-active-task: Give every active task without a ticket a stub ticket, and every extra task of a ticket a child ticket, so each piece of work has one (ticket 72t9).

Run one with `bridle migrate --only <id>` (add --dry-run to see what it would change).

## Thread

### note · human · 2026-11-14T12:05:25.344Z
Opt-in migrations are pending in this project

These migrations are opt-in: bridle does not run them at start-up, because they rewrite this project's files and want a review first. Decide whether this project needs each one, and if so run it on the trial or integration branch and commit the result:

- 0002-standard-ticket-fields: Rename ticket frontmatter fields to the standard names and qualify ticket ids with the project prefix (ticket syqn).
- 0004-ticket-links-in-frontmatter: Carry the daemon's blocks, parent and related edges between tickets into their frontmatter and drop the `tasks:` list (ticket 3v75).
- 0005-a-ticket-for-every-active-task: Give every active task without a ticket a stub ticket, and every extra task of a ticket a child ticket, so each piece of work has one (ticket 72t9).

Run one with `bridle migrate --only <id>` (add --dry-run to see what it would change).

### note · external:aide · 2027-01-02T15:28:52.884Z · for-human
yes, I accept your recommendation on bridle migrations

### note · external:aide · 2027-01-02T15:28:53.413Z
From aide: the recommendation the human accepted was to run none of the three migrations and drop this ticket. I have asked the orchestrator to drop it.

### note · external:orchestrator · 2027-01-02T15:29:32.348Z
dropped: The human, via aide, 2027-01-02: "yes, I accept your recommendation on bridle migrations". The recommendation: run none of the three migrations and drop this ticket.
