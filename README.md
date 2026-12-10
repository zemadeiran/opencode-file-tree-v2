# opencode-file-tree-v2

A sidebar file tree for [OpenCode](https://opencode.ai) **V2** (TUI). It shows the working directory of the current session and lets you navigate it and move the session.

This is a V2 CLI plugin built on `@opencode/plugin/tui`. For OpenCode V1, use the original `opencode-file-tree` instead.

## Features

- Tree of the session's working directory, in the sidebar
- `⬆ up` button to go up one level, and `⌂ session` to go back to the session's directory (both change the tree view, not the session)
- Right-click a folder → **Open this folder in the tree** to go down into it
- Click folders to expand and collapse
- Click a file to open it in a dialog with syntax highlighting (colors from your OpenCode theme) and line numbers. Scroll through the whole file with the mouse wheel, the arrow keys, `Home` and `End`. `Esc` closes the dialog. Files over 512 KB are not shown.
- Right-click a folder → **Set session working directory here** to move the session
- `/tree-move-here` moves the session to the last folder you clicked (keyboard-friendly)
- `/tree-toggle-hidden` shows or hides dotfiles. The choice is saved across restarts.
- `/tree-refresh` reloads the tree
- Always hides `node_modules`, `.git`, build output, and binary files

## Install

### Requirements

- OpenCode V2 with the TUI (tested with 2.5.1)
- `git`
- A terminal that reports mouse clicks, with mouse capture on in `~/.config/opencode/cli.json`:

  ```json
  {
    "mouse": true
  }
  ```

### Option 1: from GitHub

Add the repo to the `plugins` array in `~/.config/opencode/opencode.json`:

```json
{
  "plugins": ["github:zemadeiran/opencode-file-tree-v2"]
}
```

Restart OpenCode. It installs the plugin and its dependencies into `~/.cache/opencode/npm/` on start. Open a session: the tree appears in the sidebar.

To pin a commit, add `#<commit>` to the entry. OpenCode does not update a Git plugin by itself; change the commit to update.

### Option 2: from a local clone

Use this when you want to edit the plugin.

1. Clone the repo somewhere permanent:

   ```sh
   git clone https://github.com/zemadeiran/opencode-file-tree-v2 ~/.config/opencode/plugins/file-tree
   ```

2. Add the absolute path of the clone to the `plugins` array in `~/.config/opencode/cli.json`, the TUI config (not `opencode.json`):

   ```json
   {
     "plugins": ["/home/you/.config/opencode/plugins/file-tree"]
   }
   ```

3. Restart OpenCode and open a session.

Use one option, not both: two copies register the same plugin id, and only one of them loads.

## Notes

- Right-click handling depends on your terminal reporting the right mouse button. If right-click does nothing, use `/tree-move-here` instead.
- Expanded folders are not saved across restarts yet.
- This plugin is not affiliated with OpenCode. Review the source before installing.
