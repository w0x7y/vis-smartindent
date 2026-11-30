# vis-smartindent

smart indentation while typing in [vis](https://github.com/martanne/vis), like neovim's: `<Enter>` keeps the line's indent and adds a level after a line that opens a block, and a line's closing bracket or word dedents it to the block's opener

![typing: enter after a block opener indents, end dedents, and enter between braces splits them](screenshots/typing.png)

- after a line ending in `{`, `(` or `[`, in any file, and after these, by syntax:
  - lua: `then`, `do`, `else`, `repeat`, `function(...)`
  - bash: `then`, `do`, `else`, `in`
  - ruby: `do`, `then`, `else`, `|args|`
  - elixir: `do`, `else`, `->`
  - revo: `do`, `else`
  - python and yaml: `:`
- `<Enter>` between `{}`, `()` or `[]` puts the closer on its own line and the cursor on an indented line between
- a line that is just `}`, `)` or `]` dedents, and so do `end`, `else`, `elseif`, `until` (lua), `fi`, `done`, `esac`, `elif` (bash), `elsif` (ruby), `end`, `else` (elixir, revo) and `else`, `elif`, `except`, `finally` (python)
- indents with `tabwidth` spaces when `expandtab` is on, tabs otherwise. it only ever dedents a line, so an indent you set by hand stays
- works with multiple cursors and with vis-autoclose

### install

needs vis `0.9` or later

```sh
git clone https://github.com/w0x7y/vis-smartindent ~/.config/vis/plugins/vis-smartindent
```

then in `visrc.lua`:

```lua
require("plugins/vis-smartindent")
```

### config

`opens` and `closes` hold lua patterns by vis syntax name. `opens` patterns match the line up to the cursor, `closes` patterns the whole trimmed line

```lua
local smartindent = require("plugins/vis-smartindent")
smartindent.opens.fish = { "^%s*if%s", "^%s*for%s", "^%s*function%s", "^%s*while%s" }
smartindent.closes.fish = { "^end$", "^else$" }
```

`smartindent.newline()` is what `<Enter>` runs, for plugins that take the key over, like [vis-cmp](https://github.com/w0x7y/vis-cmp)

### limits

a trailing comment hides an opener (`if x then -- note`), and `end` dedents as it is typed, so a line starting with a word like `ending` ends up dedented, as in vim

_license: [mit](./LICENSE)_
