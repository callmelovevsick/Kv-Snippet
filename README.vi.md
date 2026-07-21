# Kv-Snippet

Một plugin Neovim hiện đại kết hợp project templates, mở rộng snippet,
workspace templates và hot reload, cấu hình hoàn toàn bằng Lua.

## Giới thiệu

Kv-Snippet không phải là lớp bọc quanh một snippet engine có sẵn. Template
là các file Lua thuần trả về một table, được phân giải theo ba cấp độ ưu
tiên (workspace, user, built-in), cùng với hệ thống placeholder theo kiểu
LSP: tabstop, mirror và choice node.

## Cài đặt

Với [lazy.nvim](https://github.com/folke/lazy.nvim):

```lua
{
    "lovevsick/kv-snippet",
    config = function()
        require("kv-snippet").setup()
    end,
}
```

Với [packer.nvim](https://github.com/wbthomason/packer.nvim):

```lua
use({
    "lovevsick/kv-snippet",
    config = function()
        require("kv-snippet").setup()
    end,
})
```

## Tính năng

* **Project templates** — `:Kv <name>` tạo hoặc mở một template dùng lại được.
* **Mở rộng snippet** — gõ tên lệnh rồi nhấn `<Tab>` để mở rộng.
* **Placeholder engine** — `${0}`, `${1}`, `${1:default}`, `${1|a,b,c|}`,
  mirror, và điều hướng bằng Tab / Shift-Tab.
* **Workspace templates** — thư mục `.kv-snippet/` trong dự án được ưu
  tiên hơn template cá nhân.
* **Hot reload** — thư mục template được theo dõi bằng libuv và tự động
  tải lại.
* **Thuần Lua, không phụ thuộc** — không JSON, không YAML, không DSL riêng.

## Cấu hình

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

## Lệnh

| Lệnh          | Mô tả                                                     |
| ------------- | ----------------------------------------------------------- |
| `:Kv <name>`  | Tạo hoặc mở template cho `<name>`                          |
| `:KvReload`   | Tải lại template từ cả ba cấp độ                            |
| `:KvList`     | Liệt kê toàn bộ template đã tải                              |
| `:KvInfo`     | Hiển thị cấu hình hiện tại                                   |
| `:KvHealth`   | Chạy `:checkhealth` cho kv-snippet                            |

## Ví dụ

Chạy `:Kv cpp` sẽ tạo file `~/.config/nvim/kv-snippet/templates/cpp.lua`:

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

Mở một file `main.cpp` trống sẽ tự động chèn template này. Gõ `cpp<Tab>`
ở bất kỳ buffer nào cũng sẽ mở rộng nó ngay tại chỗ.

Bạn cũng có thể đăng ký template trực tiếp từ Lua:

```lua
require("kv-snippet").register({
    auto = { "*.go" },
    command = { "go" },
    body = [[...]],
})
```

## Giấy phép

MIT. Xem [LICENSE](./LICENSE).
