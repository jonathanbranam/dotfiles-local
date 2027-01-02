# Changelog

## Unreleased

### Fixed

- Git identity is per machine in `host-<name>/gitconfig.host`, the global ignore is `~/.gitignore` on every machine, and `.obsidian/` and `.claude/.cc-writes/` are ignored (dl-73em).
- tmux-resurrect now comes from a fork, so a pane with a blank title no longer restores in the home folder; existing installs need the switch in README.md (dl-r7fc).
- vesta: tmux.service no longer saves an empty resurrect file at shutdown (dl-vy2q).
