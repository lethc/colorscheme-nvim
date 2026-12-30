# colorscheme-nvim

A Neovim theme that joins two others: the structure, plugin support and options of [Tokyo Night](https://github.com/folke/tokyonight.nvim), with the darker colors of [Tokyo Dark](https://github.com/tiagovla/tokyodark.nvim).

![A Rust file next to a Python file with the theme](assets/editor.png)

| Completion | Live grep |
|---|---|
| ![The completion menu over a Lua file](assets/completion.png) | ![Telescope live grep with its preview](assets/search.png) |

## Variants

| `tokyonight-storm` (default) | `tokyonight-night` |
|---|---|
| ![storm, on an almost black blue](assets/storm.png) | ![night, the same colors on a lighter background](assets/night.png) |
| **`tokyonight-moon`** | **`tokyonight-day`** |
| ![moon, with softer pastel colors](assets/moon.png) | ![day, the light variant](assets/day.png) |

`storm`, `night` and `day` start from the Tokyo Dark colors. `moon` keeps its original palette.

The screenshots use [my Neovim configuration](https://github.com/lethc/nvim-dotfiles).

## Installation

It needs a terminal with true color. With [lazy.nvim](https://github.com/folke/lazy.nvim):

```lua
{
    "lethc/colorscheme-nvim",
    lazy = false,
    priority = 1000,
    config = function()
        vim.cmd.colorscheme("tokyonight")
    end,
}
```

It uses the same names as Tokyo Night, so remove `folke/tokyonight.nvim` first: with both installed, Neovim loads only one of them.

## Options

Call `setup()` before `:colorscheme`. These are the most useful options, with their default values:

```lua
require("tokyonight").setup({
    style = "storm", -- storm, night, moon or day
    transparent = false, -- do not paint the background
    dim_inactive = false, -- darken the windows that are not in use
    styles = {
        comments = { italic = true },
        keywords = { italic = true },
        functions = {},
        variables = {},
    },
    on_colors = function(colors) end,
    on_highlights = function(highlights, colors) end,
})
```

For example, to make the comments easier to read:

```lua
require("tokyonight").setup({
    on_colors = function(colors)
        colors.comment = "#737aa2"
    end,
})
vim.cmd.colorscheme("tokyonight")
```

The full list is in [`lua/tokyonight/config.lua`](lua/tokyonight/config.lua). With `:set background=light`, `:colorscheme tokyonight` uses the `day` variant.

Lualine finds its theme by itself with `theme = "auto"`. There are also themes for lightline and barbecue.

## What changes from Tokyo Night

- **Palette:** background `#11121D`, text `#A0A8CD`, and the red, orange, yellow, green, blue, cyan and purple of Tokyo Dark.
- **Syntax:** keywords in red, functions and constants in purple, strings in yellow, properties in orange and types in blue.
- **Status line:** green in normal mode, light blue in insert and purple in visual.
- **Tree-sitter:** the capture names that nvim-treesitter adopted in 2024, such as `@variable.member` or `@markup.heading`.

It comes from the October 2023 version of Tokyo Night, so it does not include what was added there later.

## Terminals and other programs

[`extras/`](extras) has themes for foot, kitty, alacritty, tmux, fish and others. They keep the colors of the original Tokyo Night, so they do not match this theme exactly.

## License

[Apache 2.0](LICENSE), like Tokyo Night, the work of [Folke Lemaitre](https://github.com/folke). The colors come from Tokyo Dark, by [Tiago Vilela](https://github.com/tiagovla).
