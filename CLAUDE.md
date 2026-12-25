# CLAUDE.md

tmux-iterm-command is a command-line tool that lets coding agents (Claude, Qwen, Gemini, Codex) create and manage tmux
windows and panes inside an existing session, run commands in them and capture the output.

## Session management rules for coding agents

These rules are not negotiable. They stop an agent from killing sessions it does not own.

1. **Windows and panes only.** You may create, destroy and manage windows and panes. Nothing else.
2. **Never manage tmux sessions.** Do not create, destroy, rename or reconfigure a session, or manage its lifecycle in
   any other way, for any reason. If you notice yourself doing one of these, stop immediately.
3. **Existing sessions only.** Always work inside a session that already exists. The tool picks the session; do not
   manage it by hand.
4. **Use the default session.** The tool looks for a session named `claude-dev`. Do not override this unless you are
   explicitly told to.
5. **If there is no session, fail gracefully.** Assume a session exists. If it does not, report the error to the user
   and do not create one.

How the tool picks a session (`TmuxManager.__init__`): it uses `claude-dev` if that exists, otherwise the first session
on the server. This is the same inside and outside tmux, so it may not be the session you are in. `status` prints the
name of the session it picked. With no session at all, commands return an error.

## Setup

```bash
python3 -m venv venv
source venv/bin/activate
pip install -e ".[dev]"   # plain "pip install -e ." leaves out pytest
```

Needs Python 3.8+ and the `tmux` binary (`brew install tmux`). Dependencies and versions are in `pyproject.toml`;
`requirements.txt` repeats the runtime ones.

## Running

```bash
tmux-iterm-command --help
python -m src.tmux_iterm_command.cli <command> <args>                      # from the repo root, for development
uvx git+https://github.com/joej/tmux-iterm-command <command> [options]     # no install; recommended for Claude Code
```

Every command below also works with the `uvx` prefix.

```bash
# Inspect
tmux-iterm-command status                  # windows in the picked session
tmux-iterm-command detect                  # environment capabilities
tmux-iterm-command list-sessions
tmux-iterm-command list-windows
tmux-iterm-command list-panes --window 0

# Create
tmux-iterm-command create-window --name editor --command "vim myfile.txt"
tmux-iterm-command create-pane --window 0 --vertical --command "tail -f logs/app.log"

# Run and read
tmux-iterm-command send --window 0 --pane 0 "npm install"             # adds Enter
tmux-iterm-command send --window 0 --pane 0 --no-enter "echo hello"
tmux-iterm-command wait-idle --window 0 --pane 0 --quiet-for 2 --timeout 30
tmux-iterm-command capture-pane --window 0 --pane 0 --lines 100

# Remove
tmux-iterm-command kill-pane --window 0 --pane 1
tmux-iterm-command kill-window --window 1
```

`notify`, `set-badge`, `set-mark` and `set-tab-color` are placeholders for iTerm2 features. They report success but do
nothing.

## Tests

```bash
pytest tests/                       # all tests
pytest tests/test_manager.py        # one file
pytest tests/test_manager.py::TestTmuxManager::test_create_window_success
pytest --cov=src tests/             # with coverage
```

`pytest tests/` currently stops at collection, because `tests/test_basic.py` imports the package's old name,
`claude_tmux`. Add `--ignore=tests/test_basic.py` to run the rest. `test_command_functions_exist` in
`tests/test_commands.py` also fails, because it checks for an attribute that Click commands do not have.

## Gotchas

- **`create-pane` and `kill-window` fail on current libtmux.** `manager.py` calls `Window.split_window()` and
  `Window.kill_window()`, which raise `DeprecatedError` (seen with 0.70.0). The replacements are `split()` and `kill()`.
- **`--window` and `--pane` take integer indexes, not names.**
- **`send` can be called `send-command`.** Click derives the name from the function `send_command`: 8.1.7 gives
  `send-command`, 8.5.1 gives `send`. Check `--help` if one is not found.
- **`--verbose` goes before the command:** `tmux-iterm-command --verbose create-window --name editor`. It prints extra
  text that is not JSON to stdout.
- **Results are JSON on stdout.** Check `status` in the JSON, not the exit code: a failed tmux operation still exits 0.
  - Success: `{"status": "success", ...}`
  - Error: `{"status": "error", "message": "...", "code": "..."}`
  - `wait-idle` can also return `"status": "timeout"`.

## Code layout

All in `src/tmux_iterm_command/`:

- `cli.py`: entry point; the Click group and command registration
- `commands.py`: one Click handler per command; prints the JSON
- `manager.py`: `TmuxManager`; every tmux operation, through libtmux and never through subprocess calls

Rules for changing the code, adding commands and debugging are in `.claude/rules/source.md`; test rules are in
`.claude/rules/testing.md`. They load when you read matching files.
