# debug-tools.nvim

Lua value inspection and profiling for Neovim.

## Features

- Inspect values and tracebacks without installing global helpers.
- Find Lua hotspots with bounded call profiles and source annotations.
- Measure native startup in separate attached editor processes.

## Requirements

Neovim **0.11+**. No runtime dependencies. Profiling is explicit and includes instrumentation overhead.

## Installation

With lazy.nvim:

```lua
{
  "Jacky-Lzx/debug-tools.nvim",
  main = "debug_tools",
  opts = {},
}
```

Or put this repository and its required dependencies on `runtimepath`, then call:

```lua
require("debug_tools").setup({})
```

## Usage

```vim
:DebugTools start
:DebugTools stop
:DebugTools show
```

## Documentation

- [Complete reference](doc/debug-tools.txt) — `:help debug-tools`.

## Development

Run from the repository root:

```sh
python3 tests/run.py unit --filter docs
python3 tests/run.py default
```

See [the test workflow](tests/README.md) for dependencies, optional suites and
retained failure evidence. Local development overrides belong in your package
manager configuration; public installation uses the repository above.

[License](LICENSE).
