# LSP Configuration

VimCode has built-in Language Server Protocol support. LSP initializes automatically when you open a file — diagnostics, completions, go-to-definition, and hover just work if the appropriate server is on `PATH`.

## Quick start

1. Install a language server (e.g., `rust-analyzer`, `pyright`, `gopls`)
2. Open a file — VimCode detects the language and starts the server
3. If no server is found and an extension is available, a hint appears in the status bar

Or install via extension:
```vim
:ExtInstall python      " Installs pyright + debugpy
:ExtInstall rust         " Installs rust-analyzer + codelldb
```

## Supported languages

Extensions are available from the [vimcode-ext](https://github.com/JDonaghy/vimcode-ext) registry:

| Extension | Language | LSP Server | Fallbacks |
|-----------|----------|-----------|-----------|
| `rust` | Rust | rust-analyzer | — |
| `python` | Python | pyright-langserver | basedpyright, pylsp, jedi-language-server |
| `javascript` | JS/TS | typescript-language-server | — |
| `go` | Go | gopls | — |
| `cpp` | C/C++ | clangd | — |
| `csharp` | C# | csharp-ls | — |
| `java` | Java | jdtls | — |
| `php` | PHP | intelephense | — |
| `ruby` | Ruby | ruby-lsp | — |
| `bash` | Bash | bash-language-server | — |
| `json` | JSON | vscode-json-languageserver | — |
| `xml` | XML | lemminx | — |
| `yaml` | YAML | yaml-language-server | — |
| `markdown` | Markdown | marksman | — |
| `terraform` | Terraform | terraform-ls | — |
| `bicep` | Bicep | bicep-langserver | — |

## Features

### Diagnostics

- **Inline indicators** — wavy underlines (GTK) / colored underlines (TUI)
- **Gutter icons** — severity-colored markers
- **Status bar** — `E:N W:N` error/warning counts
- **Navigation** — `]d` / `[d` jump to next/previous diagnostic

### Completions

- **Auto-popup** — suggestions appear as you type (LSP completions mixed with buffer word scan)
- **Manual trigger** — `Ctrl-Space`
- **Accept** — `Tab` (configurable via `completion_keys.accept`)
- **Navigate** — `Ctrl-N` / `Ctrl-P` or `Down` / `Up`

### Go-to navigation

| Key | Command | Action |
|-----|---------|--------|
| `gd` | `:def` | Go to definition |
| `gr` | `:refs` | Find references (populates quickfix) |
| `gi` | `:LspImpl` | Go to implementation |
| `gy` | `:LspTypedef` | Go to type definition |
| `gf` | — | Open file under cursor |

### Hover and signature

- `K` (or `:hover`) — show type/documentation popup above cursor
- **Signature help** — popup appears when typing `(` or `,` in function calls; active parameter highlighted

### Code actions

- `<leader>gf` (or `:Lformat`) — format current buffer via LSP (single undo step)
- `<leader>rn` (or `:Rename <newname>`) — rename symbol across all files

### Semantic token highlighting

LSP `textDocument/semanticTokens/full` overlays tree-sitter highlighting with richer token information:

| Token type | Description |
|-----------|-------------|
| parameter | Function parameters |
| property | Object/struct properties |
| namespace | Namespaces/modules |
| enum_member | Enum variants |
| interface | Interfaces/traits |
| type_parameter | Generic type parameters |
| decorator | Decorators/attributes |
| macro | Macros |

Bold for declarations, italic for readonly/static modifiers.

## Commands

| Command | Action |
|---------|--------|
| `:LspInfo` | Show running servers and their status |
| `:LspRestart` | Restart server for current file type |
| `:LspStop` | Stop server for current file type |
| `:LspInstall <lang>` | Redirect to `:ExtInstall` |
| `:Lformat` | Format current buffer via LSP |
| `:Rename <newname>` | Rename symbol under cursor across workspace |

## Settings

### Enable/disable LSP

```vim
:set lsp         " Enable (default)
:set nolsp       " Disable
```

### Format on save

```vim
:set formatonsave    " Auto-format before saving
:set noformatonsave  " Disable (default)
```

## Custom LSP servers

Add custom server definitions in `settings.json`:

```json
{
    "lsp_servers": [
        {
            "command": "lua-language-server",
            "args": [],
            "languages": ["lua"]
        },
        {
            "command": "my-custom-lsp",
            "args": ["--stdio", "--log-level=warn"],
            "languages": ["mylang"]
        }
    ]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `command` | String | Server binary name (must be on `PATH`) |
| `args` | String[] | Command-line arguments |
| `languages` | String[] | Language IDs this server handles |

Custom servers are tried alongside extension-provided servers. The first available server for a language wins.

## How LSP initializes

1. A file is opened (via `:e`, sidebar click, fuzzy finder, live grep, `:split`/`:vsplit`, `:tabnew`)
2. VimCode determines the language from the file extension
3. It checks (in order): custom `lsp_servers`, installed extension manifests, built-in registry
4. If a matching server binary is found on `PATH`, it is started with `initialize`
5. The server runs in stdio mode (stdin/stdout JSON-RPC framing)
6. `textDocument/didOpen` is sent for the current buffer
7. Diagnostics, semantic tokens, and capabilities are received asynchronously

## Troubleshooting

### Server not starting

1. Check if the binary is on `PATH`:
   ```bash
   which rust-analyzer    # Should print a path
   ```
2. Check `:LspInfo` for status
3. Try `:LspRestart`
4. Check if the extension is installed: `:ExtList`

### No completions

- Ensure LSP is enabled: `:set lsp?`
- Trigger manually with `Ctrl-Space`
- Check `:LspInfo` — the server may still be initializing

### Missing diagnostics

- Some servers only send diagnostics after saving — try `:w`
- Check `:LspInfo` for the server's capabilities
- Ensure the file type matches the server's `languages`
