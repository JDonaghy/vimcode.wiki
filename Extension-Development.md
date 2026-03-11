# Extension Development

VimCode extensions bundle an LSP server config, optional DAP (debugger) adapter, optional Lua scripts, and metadata into a single named package.

> **Registry:** Official extensions live in the [vimcode-ext](https://github.com/JDonaghy/vimcode-ext) repository. VimCode fetches the registry on startup and caches it locally. You can also develop and test extensions locally before submitting.

## Quick start

Create a directory under `~/.config/vimcode/extensions/` with a `manifest.toml` and optional Lua scripts:

```
~/.config/vimcode/extensions/my-extension/
├── manifest.toml    # Required: extension metadata + LSP/DAP config
├── my_script.lua    # Optional: Lua plugin script
└── README.md        # Optional: shown in Extensions panel on Enter
```

Install with `:ExtInstall my-extension`, manage with `:ExtList`, `:ExtDisable`, `:ExtEnable`, `:ExtRemove`.

## Local extension development

Develop and test extensions entirely locally without publishing to the registry:

1. **Create the extension directory:**
   ```bash
   mkdir -p ~/.config/vimcode/extensions/my-extension
   ```

2. **Write a `manifest.toml`** (see schema below)

3. **Write your Lua scripts** in the same directory

4. **Install it:** Open VimCode → Extensions panel → your extension appears in AVAILABLE. Press `i` or run `:ExtInstall my-extension`.

5. **Iterate:** Edit your scripts, then `:Plugin reload` to reload without restarting.

Local extensions override registry extensions with the same name, so you can fork and modify an existing extension by copying it to `~/.config/vimcode/extensions/<name>/`.

### Submitting to the registry

When ready, submit a PR to [vimcode-ext](https://github.com/JDonaghy/vimcode-ext) adding your extension directory (manifest.toml + scripts + README.md) and an entry in `registry.json`. Once merged, it becomes available to all users.

### Self-hosted registry

Set `extension_registry_url` in `~/.config/vimcode/settings.json` to point to your own `registry.json` URL.

## Manifest format (`manifest.toml`)

### Complete schema

```toml
# ── Required ──────────────────────────────────────────────
name = "my-extension"                       # Identifier (lowercase, hyphens ok)
display_name = "My Extension"               # Human-readable name

# ── Optional metadata ────────────────────────────────────
description = "What this extension does"    # One-liner
version = "1.0.0"                           # Semver

# ── File / language activation ────────────────────────────
file_extensions = [".py", ".pyi"]           # File types that activate this extension
language_ids = ["python"]                   # LSP language identifiers
workspace_markers = ["pyproject.toml"]      # Files indicating project root

# ── LSP server ────────────────────────────────────────────
[lsp]
binary = "pyright-langserver"               # Primary binary name (must be on PATH)
install = "npm install -g pyright"          # Shell command to install
fallback_binaries = ["pylsp"]               # Tried in order if primary not found
args = ["--stdio"]                          # Arguments passed to the LSP binary

# ── DAP debugger adapter ──────────────────────────────────
[dap]
adapter = "debugpy"                         # Adapter registry name
binary = "python"                           # Executable to launch
install = "pip install debugpy"             # Install command
transport = "stdio"                         # "stdio" or "tcp"
args = ["-m", "debugpy.adapter"]            # Launch arguments

# ── Lua scripts ───────────────────────────────────────────
scripts = ["my_script.lua"]                 # Filenames of bundled Lua scripts

# ── Comment style override ────────────────────────────────
[comment]
line = "//"                                 # Single-line comment prefix
block_open = "/*"                           # Block comment open
block_close = "*/"                          # Block comment close
```

### Field reference

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | String | Yes | Unique identifier, used in `:ExtInstall` |
| `display_name` | String | Yes | Shown in the Extensions sidebar |
| `description` | String | No | Short description |
| `version` | String | No | Semver version |
| `file_extensions` | String[] | No | File extensions (e.g., `[".py", ".pyi"]`) |
| `language_ids` | String[] | No | LSP language IDs (e.g., `["python"]`) |
| `workspace_markers` | String[] | No | Files/dirs indicating project root |
| `scripts` | String[] | No | Lua script filenames to load |

#### `[lsp]` section

| Field | Type | Description |
|-------|------|-------------|
| `binary` | String | Primary LSP server binary name |
| `install` | String | Shell command to install the server |
| `fallback_binaries` | String[] | Alternative binaries tried in order |
| `args` | String[] | Command-line arguments (e.g., `["--stdio"]`) |

#### `[dap]` section

| Field | Type | Description |
|-------|------|-------------|
| `adapter` | String | Adapter name for DAP registry |
| `binary` | String | Executable to launch |
| `install` | String | Shell command to install |
| `transport` | String | `"stdio"` (default) or `"tcp"` |
| `args` | String[] | Launch arguments |

#### `[comment]` section

Override comment style for languages handled by this extension.

| Field | Type | Description |
|-------|------|-------------|
| `line` | String | Line comment prefix (e.g., `"//"`, `"#"`, `"--"`) |
| `block_open` | String | Block comment open (e.g., `"/*"`) |
| `block_close` | String | Block comment close (e.g., `"*/"`) |

## Example manifests

### Language extension (Python)

```toml
name = "python"
display_name = "Python Language Support"
file_extensions = [".py", ".pyi", ".pyw"]
language_ids = ["python"]
workspace_markers = ["pyproject.toml", "setup.py", "setup.cfg", "requirements.txt"]

[lsp]
binary = "pyright-langserver"
install = "npm install -g pyright"
fallback_binaries = ["basedpyright-langserver", "pylsp", "jedi-language-server"]
args = ["--stdio"]

[dap]
adapter = "debugpy"
binary = "python"
transport = "stdio"
args = ["-m", "debugpy.adapter"]
```

### Tooling extension (Git Insights)

```toml
name = "git-insights"
display_name = "Git Insights"
description = "Inline git blame annotations and file history"
file_extensions = []
language_ids = []
scripts = ["blame.lua", "history.lua", "show.lua", "line_history.lua",
           "diff.lua", "stash.lua", "repo_log.lua", "git_log_panel.lua"]
```

### Minimal LSP-only extension

```toml
name = "terraform"
display_name = "Terraform Language Support"
file_extensions = [".tf", ".tfvars", ".hcl"]
language_ids = ["terraform", "terraform-vars"]
workspace_markers = ["main.tf", "terraform.tfstate"]

[lsp]
binary = "terraform-ls"
install = "brew install hashicorp/tap/terraform-ls"
args = ["serve"]
```

## Extension commands

```vim
:ExtInstall <name>     " Install an extension
:ExtRemove <name>      " Uninstall an extension
:ExtEnable <name>      " Enable a disabled extension
:ExtDisable <name>     " Disable without removing
:ExtList               " List all extensions and status
:ExtRefresh            " Refresh the extension registry
```

## Extensions sidebar

Click the extensions icon in the activity bar:

- **INSTALLED** — currently installed; `Enter` to view info, `d` to remove
- **AVAILABLE** — registry + local extensions; `Enter` or `i` to install
- `/` — search filter; `j`/`k` navigate; `r` refresh; `Tab` collapse/expand

## Plugin loading details

### Load order

1. User plugins from `~/.config/vimcode/plugins/` (alphabetical)
2. Extension scripts from `~/.config/vimcode/extensions/<name>/` (for installed extensions)

### Plugin formats

- **Single file**: `~/.config/vimcode/plugins/my_plugin.lua`
- **Directory**: `~/.config/vimcode/plugins/my_plugin/init.lua`

### Disabling plugins

```vim
:Plugin disable my_plugin
:Plugin enable my_plugin
:Plugin list
:Plugin reload
```

Or set in `settings.json`:

```json
{
    "disabled_plugins": ["my_plugin"]
}
```

## Tips for AI-assisted development

When asking an AI to write a VimCode extension:

1. **Specify manifest fields** — name, display_name, file_extensions, language_ids
2. **For LSP extensions** — provide the binary name and install command
3. **For script extensions** — describe behavior, events to hook, commands to register
4. **All line numbers are 1-indexed** in the Lua API
5. **Use `vimcode.async_shell()`** for any I/O that might block
6. **The `cursor_move` event** only fires in Normal mode
7. **Buffer modifications** via `set_line`/`insert_line`/`delete_line` are applied after the callback returns
8. **Test with** `:Plugin reload` to reload scripts without restarting

See also: **[Lua Plugin API](Lua-Plugin-API)** for the full API reference.
