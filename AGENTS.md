# Repository guide for agents

This is a personal Neovim configuration written in Lua. Keep changes focused
on the requested behavior and follow the existing, small-module layout. Read
`README.md` for installation prerequisites and platform notes.

## Startup and file layout

- `init.lua` loads `lua/reece/init.lua`.
- `lua/reece/init.lua` loads, in order, `remap.lua`, `set.lua`,
  `autocmds.lua`, and `lazy_init.lua`. The leader key is set to Space in
  `remap.lua` before plugins load.
- `lua/reece/remap.lua` holds general mappings; `set.lua` holds global editor
  options; `autocmds.lua` holds filetype-specific behavior.
- `lua/reece/lazy_init.lua` bootstraps lazy.nvim into Neovim's data directory
  and imports the `reece.lazy` spec. Each file in `lua/reece/lazy/` returns a
  lazy.nvim plugin spec. Put plugin-specific setup and mappings with that spec.
- `lazy-lock.json` is generated locally and ignored by Git. Do not add it to
  commits unless the repository's policy is intentionally changed.

## Current behavior to preserve

- Defaults include four-space indentation, relative line numbers, persistent
  undo at `~/.vim/undodir`, spelling, an 80-column marker, and Tokyonight Moon
  with transparent Normal and NormalFloat backgrounds.
- `autocmds.lua` treats `Jenkinsfile` as Groovy, registers `.mdx` as Markdown,
  sets Markdown text width to 79, and uses two-space indentation for Terraform.
- Telescope handles file, buffer, Git-file, and live-grep search; Oil handles
  file browsing; Harpoon handles marked files; Fugitive handles Git commands.
- `lsp.lua` configures Mason, mason-lspconfig, nvim-lspconfig, nvim-cmp,
  LuaSnip, diagnostics, and lsp-format. It uses a default Mason handler plus
  a custom `lua_ls` handler. Add or adjust servers there.
- Formatting can run on save through both `lsp-format` (on LSP attach) and
  `conform.nvim` (with LSP fallback). Review both modules before changing
  format behavior, to avoid duplicate or conflicting formatting.
- Tree-sitter installs a small parser set and can auto-install parsers.

## Editing conventions

- Use the existing `vim.*` APIs and Lua style in nearby files. Keep general
  mappings in `remap.lua`, buffer/filetype rules in `autocmds.lua`, and plugin
  mappings in the relevant plugin spec.
- Check for existing mappings before adding new ones. `<C-j>` and `<C-k>` are
  defined in both `remap.lua` (quickfix navigation) and `lazy/harpoon.lua`
  (Harpoon navigation); the later active mapping wins. Fugitive also defines
  buffer-local mappings in Fugitive buffers.
- Keep the `reece.lazy` import and plugin-spec return values intact. The
  colorscheme spec loads eagerly with high priority so the theme is available
  during startup.
- External tools and servers are installed outside this repository or through
  Mason. `rg` is needed for Telescope live grep, and `erb_format` is named by
  Conform for ERB files.

## Commits

- Commit each code change after verifying it. Use Conventional Commits:
  `type(scope): short imperative summary` (the scope is optional).
- Use `feat` for new behavior, `fix` for corrections, `docs` for documentation,
  `refactor` for behavior-preserving code changes, and `chore` for maintenance.
  Keep unrelated changes in separate commits.

## Verification

- There is no automated test suite or build script in this repository.
- For Lua changes, check syntax with `luac -p <changed-file>` if `luac` is
  installed, and run `git diff --check` for whitespace errors.
- When changing startup, plugins, or mappings, open Neovim and exercise the
  affected behavior. A full startup may bootstrap or install plugins and
  parsers, so it can require network access and change local Neovim data.
