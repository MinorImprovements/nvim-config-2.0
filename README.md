# nvim-config-2.0

A from-scratch Neovim configuration (no NvChad) built around Rust development and Jupyter notebooks. It uses the Neovim 0.11+ native `lsp/` directory and `lazy.nvim` for plugins.

## Layout

```
init.lua            entry point
lsp/                language server configs: lua_ls, rust_analyzer, html, emmet_ls, taplo
lua/
  options.lua       editor options (including system clipboard)
  keymaps.lua       key mappings
  fmt_on_save.lua   format on save
  launch.lua        startup logic
  set_term_bg.lua   terminal background handling
  plugins/          one file per plugin
```

## Plugins

| Plugin | Purpose |
| --- | --- |
| colorscheme | Background theme |
| fugitive | Git integration |
| harpoon | Quick file navigation while editing |
| lazy | Plugin manager |
| lualine | Status line |
| mason | Language server manager |
| nvim-tree | File tree |
| telescope | Fuzzy finder |
| treesitter | Syntax highlighting |
| which-key | Key mapping hints |
| fidget | Shows LSP loading progress |

## Required installs

- Neovim 0.11 or newer, and git
- `xclip`, so yanking uses the system clipboard (`vim.o.clipboard` in `options.lua`)
- `npm`, then:

  ```sh
  npm install -g vscode-langservers-extracted emmet-ls
  ```

- `evcxr_jupyter`, for Rust in Jupyter notebooks:

  ```sh
  cargo install --locked evcxr_jupyter
  evcxr_jupyter --install
  ```

## Install

```sh
mv ~/.config/nvim ~/.config/nvim.bak
git clone git@github.com:MinorImprovements/nvim-config-2.0.git ~/.config/nvim
nvim
```

lazy.nvim installs the plugins on first launch.
