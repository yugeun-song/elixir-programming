# elixir-programming

Vanilla Elixir examples, grouped by topic. One script is one runnable unit.

## Layout

```
examples/<topic>/<name>.exs    a runnable example
examples/<topic>/_<name>.exs   a helper, required by others, never run alone
lib/elixir_programming/        shared modules, compiled (create when needed)
.github/workflows/ci.yml       CI
.githooks/pre-commit           commit gate
```

A new topic is just a new directory. No registration anywhere.

## Features

| | |
|---|---|
| `elixir examples/basics/hello_world.exs` | run one file, from any directory |
| `mix run examples/basics/hello_world.exs` | same, with `lib/` and deps loaded; repo root only |
| `iex -S mix` | session with `lib/` loaded |
| `mix format` | formats `examples/` and `lib/` |
| `mix credo --strict` | static analysis; `explain` and `diff` also work |
| `Code.require_file("_x.exs", __DIR__)` | one script depending on another |

Errors block, warnings do not.

| | blocks | reports only |
|---|---|---|
| CI | compile, every example runs | format, credo, dep lock |
| pre-commit | parse of staged files, compile | format, credo |

Enable the hook once per clone: `git config core.hooksPath .githooks`

## Dependencies

Elixir 1.20 on OTP 29. One direct dependency, dev only, never loaded by an example.

```
credo ~> 1.7          static analysis
├── bunt              terminal colour
├── file_system       --watch mode
└── jason             --format json
```
