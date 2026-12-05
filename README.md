# 0x7n8 Projects

> Быть посему!

![0x7n8](assets/dashboard.png)

personal keyboard-driven nvim configuration built base on [💤 lazy.nvim](https://github.com/folke/lazy.nvim)

![dashboard](assets/home.png)

## Requirements

- Neovim >= **0.11.2** (needs to be built with **LuaJIT**)
- Git >= **2.19.0** (for partial clones support)
- a [Nerd Font](https://www.nerdfonts.com/) **_(optional)_**
- a **C** compiler for `nvim-treesitter`. See [here](https://github.com/nvim-treesitter/nvim-treesitter#requirements)

## Keybindings

The leader key is `Space`.

| Keybinding     | Description          |
| -------------- | -------------------- |
| Ctrl + h/j/k/l | Navigate windows     |
| Shift + h/l    | Navigate buffers     |
| Space + e      | Toggle file explorer |
| Space + Space  | Find files           |
| Space + ,      | Find buffers         |
| Space + b + d  | Close current buffer |
| Space + b + o  | Close other buffers  |
| Space + c + a  | Code actions         |
| Space + c + f  | Format code          |
| Ctrl + e       | Dismiss completion   |
| Ctrl + Space   | Trigger completion   |

## Maintenance

Update plugins and upstream LazyVim:

```vim
:Lazy update
```

Restore plugins to their locked revisions:

```vim
:Lazy restore
```

Check environment health:

```vim
:checkhealth
```

## Credits

Built upon the work of:

- [Neovim](https://github.com/neovim/neovim)
- [LazyVim](https://github.com/LazyVim/LazyVim)
- [lazy.nvim](https://github.com/folke/lazy.nvim)
- [Neo-tree](https://github.com/nvim-neo-tree/neo-tree.nvim)
- [blink.cmp](https://github.com/saghen/blink.cmp)
- [dashboard-nvim](https://github.com/nvimdev/dashboard-nvim)

## License

See [LICENSE](LICENSE) for details.

---

_Built on Neovim. Powered by LazyVim._

_Быть посему!_
