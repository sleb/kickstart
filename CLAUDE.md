# Project goals

- **Re-init safety**: `init.lua` should be safe to re-run in an existing session via `:source $MYVIMRC` (or `:lua vim.o.x = ...` for single options) without restarting Neovim. Prefer idempotent constructs:
  - Wrap every `vim.api.nvim_create_autocmd` in a dedicated `vim.api.nvim_create_augroup(name, { clear = true })` so re-sourcing replaces autocmds instead of stacking duplicates. Use `clear = false` only when an autocmd is intentionally meant to accumulate within a single group's lifecycle (e.g. per-buffer autocmds created inside an `LspAttach` callback, where the enclosing `LspAttach` autocmd is itself in a `clear = true` group).
  - Prefer `vim.keymap.set`, `vim.o`/`vim.opt`, and `require('plugin').setup{}` calls, which naturally overwrite rather than duplicate on re-run.
  - `vim.pack.add` calls are idempotent (already-added plugins aren't re-cloned) — no special handling needed there.
  - If something genuinely can't be made idempotent (e.g. a one-time migration, a toggle, state that should only initialize once), leave a comment flagging it explicitly rather than leaving it silently unsafe.

  **Gotchas with the augroup approach:**
  - `clear = true` clears the _entire_ group, not just the autocmd you're currently creating. If a group ever ends up holding more than one autocmd, every autocmd in that group must be recreated together in the same source pass — otherwise the next re-source wipes siblings that weren't recreated alongside it.
  - Group names must be unique per concern. Reusing a name across unrelated features makes them silently clobber each other's autocmds on re-source. Prefer one group per distinct feature (e.g. `kickstart-lsp-attach`, `kickstart-treesitter-attach`) rather than sharing a generic group across the config.
  - Be intentional about grouping granularity: a group with `clear = true` is for autocmds that should be fully replaced on re-run (the common case). A group with `clear = false` is for autocmds meant to accumulate within a bounded scope (e.g. per-buffer autocmds created inside a single `LspAttach` callback) — only use `clear = false` when the accumulation is deliberate and the enclosing trigger is itself in a `clear = true` group, otherwise it'll leak duplicates across re-sources too.
