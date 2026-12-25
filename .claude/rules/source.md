---
paths:
  - "src/tmux_iterm_command/*.py"
---

# Changing the source

## Patterns

- Use libtmux objects (`Server`, `Session`, `Window`, `Pane`) for all tmux work. Do not call tmux through subprocess.
- Never add code that creates, destroys, renames or reconfigures a session.
- A handler in `commands.py` parses its options and passes them to a `TmuxManager` method with
  `_execute_manager_command`, which prints the result as JSON. Keep tmux logic in `manager.py`.
- A manager method returns a dict and catches its own exceptions:
  - Success: `{"status": "success", ...}`
  - Error: `{"status": "error", "message": "...", "code": "..."}`, with a code such as `WINDOW_NOT_FOUND`
- Require only the options a command needs. `create-window` needs just `--name`; `send` needs `--window` and `--pane`.

```python
@click.command()
@click.option('--window', 'window_index', type=int, required=True, help='Window index')
@click.option('--pane', 'pane_index', type=int, required=True, help='Pane index')
@click.pass_context
def my_action(ctx: click.Context, window_index: int, pane_index: int) -> None:
    """Do something in tmux."""
    _execute_manager_command(ctx, 'my_action', window_index=window_index, pane_index=pane_index)
```

## Adding a command

1. Add the `TmuxManager` method in `manager.py`, if it needs one.
2. Add the Click handler to `commands.py`. All handlers live in that one file.
3. Import it in `cli.py` and register it with `main.add_command(...)`.
4. Write tests in `tests/test_commands.py`, and in `tests/test_manager.py` for a new manager method.
5. Check it by hand: `tmux-iterm-command your-command --help`

## Debugging

Look at tmux directly. These commands do not change the session:

```bash
tmux list-sessions
tmux list-windows -t session-name
tmux list-panes -t session-name:window-index
tmux attach-session -t session-name    # interactive, for a person to run
```

- Tmux not found: install it with `brew install tmux`.
- Permission denied: check the permissions of the tmux socket in `/tmp`.
- `wait-idle` seems to hang: it waits up to `--timeout` seconds (default 30) for `--quiet-for` seconds of silence.
