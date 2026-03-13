# CLAUDE.md

## What This Is

claude-preview.nvim is a Neovim plugin that shows side-by-side diff previews before Claude Code applies file changes. It hooks into the Claude Code CLI's PreToolUse/PostToolUse system to intercept edit proposals, compute the resulting file content, and render a native Neovim diff view via RPC.

## Architecture

```
Claude CLI (terminal)          Hook Scripts (bin/)          Neovim (lua/)
     │                              │                          │
     ├─ PreToolUse ──────→ claude-preview-diff.sh              │
     │                       │  extracts tool_input (jq)       │
     │                       │  computes proposed content       │
     │                       │  (apply-edit.lua / nvim -l)     │
     │                       │                                  │
     │                       └──── nvim-send.sh (RPC) ────→ show_diff()
     │                                                    opens tab/vsplit
     │                                                    renders diff
     │                                                         │
     ├─ PostToolUse ─────→ claude-close-diff.sh                │
     │                       └──── nvim-send.sh (RPC) ────→ close_diff()
     │                                                    cleans up
```

Communication between the bash hook scripts and Neovim uses `nvim --server <socket> --remote-send`. Socket discovery is handled by `bin/nvim-socket.sh`.

## Project Structure

```
lua/claude-preview/
  init.lua        # Plugin setup, config defaults, command registration
  diff.lua        # show_diff() / close_diff() — renders side-by-side diff UI
  hooks.lua       # Install/uninstall hooks in .claude/settings.local.json
  changes.lua     # In-memory registry of pending file change statuses
  neo_tree.lua    # Optional neo-tree.nvim integration (visual indicators)
  health.lua      # :checkhealth implementation

bin/
  claude-preview-diff.sh   # PreToolUse hook — computes diff, sends to Neovim
  claude-close-diff.sh     # PostToolUse hook — closes diff, cleans up
  nvim-socket.sh           # Finds running Neovim socket (macOS/Linux)
  nvim-send.sh             # Sends Lua commands to Neovim via RPC
  apply-edit.lua           # Applies single Edit tool (old_string → new_string)
  apply-multi-edit.lua     # Applies multiple sequential edits (MultiEdit tool)
```

## Dependencies

- **Neovim >= 0.9**
- **jq** — JSON parsing in hook scripts
- **Claude Code CLI** with hooks support
- **bash** — hook scripts
- **neo-tree.nvim** (optional) — file tree change indicators

No build step. No Python. Lua transformers run via `nvim --headless -l`.

## Development

**Language:** Lua (plugin) + Bash (hooks)

There is no test suite or build process. To develop:

1. Edit Lua files in `lua/claude-preview/` — changes take effect on next Neovim restart (or `:luafile`)
2. Edit bash scripts in `bin/` — changes take effect on next Claude Code tool invocation
3. Validate setup with `:checkhealth claude-preview`
4. Test manually: install hooks (`:ClaudePreviewInstallHooks`), run Claude Code, ask it to edit a file, verify diff appears

## Key Commands

| Command | Purpose |
|---------|---------|
| `:ClaudePreviewInstallHooks` | Write hooks to `.claude/settings.local.json` |
| `:ClaudePreviewUninstallHooks` | Remove hooks |
| `:ClaudePreviewCloseDiff` | Manually close diff tab |
| `:ClaudePreviewStatus` | Show socket, hook status, dependencies |
| `:checkhealth claude-preview` | Full health check |

## Supported Tools

The hook scripts handle these Claude Code tools:
- **Edit** — single string replacement in a file
- **Write** — full file creation/overwrite
- **MultiEdit** — multiple sequential edits in one file
- **Bash (rm)** — file deletion

## Configuration

All config is passed via `require("claude-preview").setup({...})`. Key options:
- `diff.layout` — `"tab"` (default) or `"vsplit"`
- `diff.auto_close` — close diff after tool completes (default: true)
- `diff.full_file` — show entire file, not just hunks (default: true)
- `neo_tree.enabled` — enable/disable neo-tree integration (default: true)
- `highlights.*` — customize diff highlight colors
