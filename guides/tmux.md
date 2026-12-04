# tmux

tmux keeps terminal sessions running when you disconnect, so you can reconnect later.

## Manage sessions

Replace `work` with your session name.

| Command | What it does |
| --- | --- |
| `tmux new -s work` | Open a new session named `work`. |
| `tmux attach -t work` | Reconnect to the `work` session. |
| `tmux kill-session -t work` | Stop the `work` session and its programs. |

Press Ctrl+B, then D to detach without stopping the session.

[tmux guide](https://github.com/tmux/tmux/wiki/Getting-Started) · [Back to contents](../README.md)
