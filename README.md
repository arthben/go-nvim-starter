# Neovim Go Starter

A small, readable Neovim configuration for Go development.

This setup is designed for developers who want a VS Code-like editing experience while keeping the configuration simple enough to understand and modify. It uses a single `init.lua`, `lazy.nvim` for plugin management, native Neovim LSP for `gopls`, and a focused set of plugins for file navigation, Git, completion, Treesitter, Markdown, and Go productivity commands.

## Highlights

- VS Code-inspired dark theme
- File explorer with `nvim-tree.lua`
- Project search with Telescope and ripgrep
- Native Neovim LSP setup for Go via `gopls`
- Go helper commands from `go.nvim`
- Auto format Go files on save
- Autocompletion with `nvim-cmp`
- Snippet support with `LuaSnip`
- Treesitter highlighting and indentation
- Git signs in the gutter with `gitsigns.nvim`
- Git UI with `neogit`
- Markdown rendering with `render-markdown.nvim`
- Auto pairs for brackets, quotes, and parentheses
- Minimal, single-file configuration

## Requirements

- Neovim 0.12 or newer
- Git
- Go
- A Nerd Font, recommended for file icons
- `gopls`
- `gofumpt`, recommended because this config uses it for Go formatting

Install common Go tools:

```sh
go install golang.org/x/tools/gopls@latest
go install mvdan.cc/gofumpt@latest
```

Make sure your Go binary path is available in your shell:

```sh
export PATH="$PATH:$(go env GOPATH)/bin"
```

## Installation

Back up your current Neovim configuration first:

```sh
mv ~/.config/nvim ~/.config/nvim.backup
```

Clone this configuration:

```sh
git clone https://github.com/arthben/go-nvim-starter.git ~/.config/nvim
```

Start Neovim:

```sh
nvim
```

`lazy.nvim` will bootstrap itself automatically and install the configured plugins.

## Repository Layout

```text
.
├── init.lua
├── lazy-lock.json
└── README.md
```

The configuration intentionally stays in one `init.lua` file. This makes it easier to read from top to bottom and adjust without learning a custom framework first.

## Leader Key

The leader key is:

```text
Space
```

So `<leader>e` means `Space` followed by `e`.

## Keymaps

### General

| Key | Action |
| --- | --- |
| `//` | Clear search highlight |
| `<C-^>` or `<C-6>` | Switch to the alternate buffer, built into Neovim |
| `<C-o>` | Jump back to the previous location, built into Neovim |
| `<C-i>` | Jump forward in the jump list, built into Neovim |

### File Explorer

| Key | Action |
| --- | --- |
| `<leader>e` | Toggle file explorer |
| `<leader>o` | Focus file explorer |

### Search

| Key / Command | Action |
| --- | --- |
| `<leader>ff` | Find files with Telescope |
| `<leader>fg` | Search project with Telescope live grep |
| `<leader>fb` | Find open buffers with Telescope |
| `:Rg <keyword>` | Search project for a keyword with Telescope and ripgrep |
| `:Telescope live_grep` | Start an interactive live grep search |

### LSP

These mappings are attached only when an LSP server is active for the current buffer.

| Key | Action |
| --- | --- |
| `gd` | Go to definition |
| `gr` | Show references |
| `K` | Hover documentation |
| `<leader>rn` | Rename symbol |
| `<leader>ca` | Code action |
| `<leader>f` | Format current buffer |

### Go

| Key | Command | Action |
| --- | --- | --- |
| `<leader>gf` | `:GoFillStruct` | Fill a struct literal |
| `<leader>gi` | `:GoIfErr` | Insert `if err != nil` boilerplate |
| `<leader>gF` | `:GoFillSwitch` | Fill switch cases |
| `<leader>gI` | `:GoImpl` | Generate interface method stubs |
| `<leader>gA` | `:GoAddTag` | Add struct tags |
| `<leader>gR` | `:GoRmTag` | Remove struct tags |
| `<leader>ga` | `:GoAlt` | Switch between Go file and test file |
| `<leader>gt` | `:GoTestFunc` | Run the test for the current function |
| `<leader>gT` | `:GoTest` | Run package tests |
| `<leader>gm` | `:GoModTidy` | Run `go mod tidy` |

### Git

| Key | Action |
| --- | --- |
| `<leader>gg` | Open Neogit |
| `<leader>gs` | Stage current hunk |
| `<leader>gr` | Reset current hunk |
| `<leader>gS` | Stage current buffer |
| `<leader>gp` | Preview current hunk |
| `<leader>gb` | Show blame for current line |
| `]h` | Go to next Git hunk |
| `[h` | Go to previous Git hunk |

## Go Workflow

This config uses Neovim's native LSP API for `gopls`. The `go.nvim` plugin is installed as a productivity layer, but it does not override the LSP setup:

```lua
lsp_cfg = false
lsp_keymaps = false
```

That means `gopls` remains configured directly in `init.lua`, while `go.nvim` provides practical commands such as `GoFillStruct`, `GoIfErr`, `GoImpl`, `GoAddTag`, and `GoTestFunc`.

Go files are formatted automatically before save:

```lua
vim.api.nvim_create_autocmd("BufWritePre", {
  pattern = "*.go",
  callback = function()
    vim.lsp.buf.format({ async = false })
  end,
})
```

## Plugin List

| Plugin | Purpose |
| --- | --- |
| `folke/lazy.nvim` | Plugin manager |
| `Mofiqul/vscode.nvim` | VS Code-like theme |
| `nvim-treesitter/nvim-treesitter` | Syntax highlighting and indentation |
| `ray-x/go.nvim` | Go helper commands |
| `ray-x/guihua.lua` | UI dependency for `go.nvim` |
| `nvim-tree/nvim-tree.lua` | File explorer |
| `nvim-tree/nvim-web-devicons` | File icons |
| `nvim-telescope/telescope.nvim` | Fuzzy finder and project search |
| `lewis6991/gitsigns.nvim` | Git signs and hunk actions |
| `NeogitOrg/neogit` | Git interface |
| `sindrets/diffview.nvim` | Diff integration for Neogit |
| `MeanderingProgrammer/render-markdown.nvim` | Markdown rendering |
| `windwp/nvim-autopairs` | Automatic pairs |
| `hrsh7th/nvim-cmp` | Completion engine |
| `hrsh7th/cmp-nvim-lsp` | LSP completion source |
| `hrsh7th/cmp-buffer` | Buffer completion source |
| `hrsh7th/cmp-path` | Path completion source |
| `L3MON4D3/LuaSnip` | Snippet engine |
| `saadparwaiz1/cmp_luasnip` | Snippet completion source |

## Notes

- This config disables netrw because `nvim-tree.lua` is used as the file explorer.
- Dotfiles and Git-ignored files are visible in the file tree by default.
- Tabs are configured as two spaces.
- Search is case-insensitive unless uppercase characters are used.
- Splits open to the right and below by default.
- `lazy-lock.json` is included to make plugin versions reproducible.

## Updating Plugins

Open Neovim and run:

```vim
:Lazy sync
```

Then commit the updated `lazy-lock.json` if you want to keep the new plugin versions pinned.

## Philosophy

This is not a full Neovim distribution. It is a compact starter configuration for Go developers who want useful defaults, understandable code, and room to grow.
