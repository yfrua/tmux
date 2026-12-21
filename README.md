# tmux config file
Here is a tmux config file forked from Drams of Code, the tutorial video linked [here](https://www.youtube.com/watch?v=DzNmUNvnB04).

## Install
First, clone this repo by:
```bash
git clone https://github.com/yfrua/tmux.git ~/.config
```

And install `tpm` to get access to plugins, by
```bash
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
```

After that, load it to tmux by
```bash
tmux source ~/.config/tmux/tmux.conf
```

Finally, run `tmux` and press `Prefix + I` (`Ctrl+Space + I`) to install the plugins.

## Usage
The prefix key is changed to `Ctrl+space` rather than `Ctrl+b`.

By setting up `vim-tmux-navigator`, you can use `Ctrl+h/j/k/l` like vim shortcuts to navigate between tmux panes or between vim pane and tmux pane.

`Prefix` below means `Ctrl+Space`. `-n` entries are direct keys that need no prefix.

### Cheatsheet

#### Sessions

| Keys | Action |
| --- | --- |
| `tmux` / `tmux new -s NAME` | Start a session (optionally named) |
| `tmux ls` | List sessions |
| `tmux attach -t NAME` | Attach to a session |
| `Prefix + s` | Pick a session from a tree |
| `Prefix + $` | Rename current session |
| `Prefix + d` | Detach from the session |
| `Prefix + (` / `Prefix + )` | Previous / next session |
| `Shift + ↑` / `Shift + ↓` | Previous / next session (direct) |

#### Windows

| Keys | Action |
| --- | --- |
| `Prefix + c` | New window (current directory) |
| `Prefix + ,` | Rename current window |
| `Prefix + &` | Kill current window (asks to confirm) |
| `Prefix + n` / `Prefix + p` | Next / previous window |
| `Prefix + C-n` / `Prefix + C-p` | Next / previous window |
| `Prefix + 1`…`9` | Jump to window by index |
| `Prefix + '` | Prompt for a window index to jump to |
| `Prefix + .` | Move current window to a given index |
| `Prefix + <` / `Prefix + >` | Swap current window left / right (stops at edges, keeps focus) |
| `Prefix + w` | Choose window from a tree |
| `Prefix + f` | Find a window by name or content |
| `Prefix + Tab` | Window menu (Swap Marked, Kill, Respawn, Mark, Rename, New After/At End) |
| `Prefix + C-o` / `Prefix + M-o` | Rotate panes within the current window (opposite directions) |
| `Prefix + Space` | Cycle through window layouts |
| `Prefix + M-1`…`M-5` | Layout: even-horizontal, even-vertical, main-horizontal, main-vertical, tiled |
| `Prefix + E` | Spread panes evenly |
| `Shift + ←` / `Shift + →` | Previous / next window (direct) |
| `Alt + Shift + h` / `Alt + Shift + l` | Previous / next window (direct) |
| `Prefix + M-n` / `Prefix + M-p` | Next / previous window with an alert flag |

#### Panes

| Keys | Action |
| --- | --- |
| `Prefix + "` | Split vertically (top/bottom), same directory |
| `Prefix + %` | Split horizontally (left/right), same directory |
| `Prefix + h/j/k/l` | Select pane left/down/up/right |
| `Prefix + ←/↓/↑/→` | Select pane by arrow |
| `Prefix + o` | Select next pane |
| `Prefix + ;` | Select last active pane |
| `Alt + ←/→/↑/↓` | Select pane directly (no prefix) |
| `Ctrl + h/j/k/l` | Vim-style navigation across panes and vim splits |
| `Prefix + z` | Zoom / unzoom current pane |
| `Prefix + x` | Kill current pane (asks to confirm) |
| `Prefix + !` | Break current pane into its own window |
| `Prefix + {` / `Prefix + }` | Swap current pane up / down |
| `Prefix + M` / `Prefix + m` | Clear / set the marked pane |
| `Prefix + q` | Show pane numbers |
| `Prefix + g` | Pane menu (split, swap, kill, zoom, copy tools) |
| `Prefix + M-↑/↓` | Resize pane by 5 lines |
| `Prefix + M-←/→` | Resize pane by 5 columns |
| `Prefix + C-↑/↓` / `Prefix + C-←/→` | Resize pane by 1 line / column |

#### Copy mode (vim style)

| Keys | Action |
| --- | --- |
| `Prefix + [` | Enter copy mode |
| `v` | Begin selection |
| `Ctrl + v` | Toggle rectangle selection |
| `y` | Copy selection to the tmux buffer and exit copy mode |
| `Enter` | Copy selection to the tmux buffer and exit copy mode |
| `Space` | Begin selection (vi default) |
| `q` / `Esc` | Cancel / clear selection |
| `/` / `?` | Search forward / backward |
| `n` / `N` | Next / previous match |
| `h/j/k/l` | Move cursor |
| `g` / `G` | Top / bottom of history |
| `Ctrl + u` / `Ctrl + d` | Half page up / down |
| `Ctrl + b` / `Ctrl + f` | Page up / down |
| `Prefix + ]` | Paste the tmux buffer |
| `Prefix + =` | Choose from paste buffers |
| `Prefix + y` | Copy the current line to the clipboard (tmux-yank) |
| `Prefix + Y` | Copy the current pane's working directory to the clipboard |

#### Buffers and misc

| Keys | Action |
| --- | --- |
| `Prefix + #` | List paste buffers |
| `Prefix + -` | Delete the most recent buffer |
| `Prefix + :` | Open the tmux command prompt |
| `Prefix + ?` | List all key bindings |
| `Prefix + t` | Show a clock |
| `Prefix + ~` | Show messages |
| `Prefix + i` | Show window/pane info |
| `Prefix + C` | Enter customize mode |
| `Prefix + R` | Reload `~/.config/tmux/tmux.conf` |
| `Prefix + I` | Install tmux plugins (tpm) |
| `Prefix + U` | Update tmux plugins (tpm) |
| `Prefix + M-u` | Remove unused tmux plugins (tpm) |
| `Prefix + D` | Client mode (choose, detach, or suspend clients) |

### Notes
- Window and pane indexes start from `1`.
- Windows are renumbered automatically after closing.
- Mouse mode is enabled: click to select panes/windows, drag borders to resize, scroll in panes.
