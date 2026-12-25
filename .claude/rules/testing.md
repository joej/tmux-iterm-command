---
paths:
  - "tests/*.py"
---

# Tests

- Unit tests mock libtmux, so they need no running tmux. Patch `tmux_iterm_command.manager.Server`, as `setup_method` in
  `tests/test_manager.py` does.
- Integration tests against real tmux must use an isolated test session, never one that is already in use. There are
  none yet.
- Use pytest fixtures to set up and tear down sessions, windows and panes.
- Check the JSON output format, because coding agents parse it.
- Import from `tmux_iterm_command`, not the old name `claude_tmux`.
