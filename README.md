# Kv-Snippet

A modern Neovim plugin that combines project templates, snippet expansion,
workspace templates, and hot reload, configured entirely in Lua.

## Introduction

Kv-Snippet is not a wrapper around an existing snippet engine. Templates
are plain Lua files that return a table, resolved from three tiers
(workspace, user, built-in), with LSP-style tabstops, mirrors, and choice
nodes for placeholder navigation.

## Installation

With [lazy.nvim](https://github.com/folke/lazy.nvim):

```lua
{
    "lovevsick/kv-snippet",
    config = function()
        require("kv-snippet").setup()
    end,
}
```

With [packer.nvim](https://github.com/wbthomason/packer.nvim):

```lua
use({
    "lovevsick/kv-snippet",
    config = function()
        require("kv-snippet").setup()
    end,
})
```

## Features

* **Project templates** — `:Kv <name>` creates or opens a reusable template.
* **Snippet expansion** — type a command name and `<Tab>` to expand it.
* **Placeholder engine** — `${0}`, `${1}`, `${1:default}`, `${1|a,b,c|}`,
  mirrors, and Tab / Shift-Tab navigation.
* **Workspace templates** — a `.kv-snippet/` folder in your project takes
  priority over your personal templates.
* **Hot reload** — template directories are watched with libuv and reload
  automatically.
* **Pure Lua, zero dependencies** — no JSON, YAML, or custom DSL.

## Configuration

```lua
require("kv-snippet").setup({
    user_dir = vim.fn.stdpath("config") .. "/kv-snippet/templates",
    workspace_dirname = ".kv-snippet",
    auto_insert = true,
    hot_reload = true,
    keymaps = {
        expand = "<Tab>",
        jump_prev = "<S-Tab>",
    },
})
```

## Commands

| Command       | Description                                              |
| ------------- | --------------------------------------------------------- |
| `:Kv <name>`  | Create or open the template for `<name>`                  |
| `:KvReload`   | Reload templates from all tiers                           |
| `:KvList`     | List every loaded template                                |
| `:KvInfo`     | Show the current configuration                            |
| `:KvHealth`   | Run `:checkhealth` for kv-snippet                          |

## Example

Running `:Kv cpp` creates `~/.config/nvim/kv-snippet/templates/cpp.lua`:

```lua
return {
    auto = { "*.cpp", "*.CPP" },

    command = { "cpp" },

    body = [[
#include <bits/stdc++.h>
using namespace std;

int main() {
    ${0}
    return 0;
}
]]
}
```

Opening an empty `main.cpp` inserts this template automatically. Typing
`cpp<Tab>` in any buffer expands it inline.

You can also register templates from Lua directly:

```lua
require("kv-snippet").register({
    auto = { "*.go" },
    command = { "go" },
    body = [[...]],
})
```

## License

MIT. See [LICENSE](./LICENSE).
