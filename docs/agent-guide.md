# elixir-programming

Vanilla Elixir examples, grouped by topic. One script is one runnable unit.

- Read `README.md` first. It covers the layout, the commands, and which checks block and which only report, in CI and in the pre-commit hook.
- CI runs every `.exs` file under `examples/` whose name does not start with `_`, with `mix run` from the repository root, and fails when one fails. A helper that other scripts load with `Code.require_file` therefore needs the `_` prefix.
- Check a change with `mix compile` and with `mix run <file>` for each changed example; errors there fail CI. Then run `mix format --check-formatted` and `mix credo --strict`; CI reports their findings without failing. `.github/workflows/ci.yml` defines these steps and runs `mix deps.get` first.
- Examples are vanilla Elixir. The one dependency, credo, is dev only, and no example loads it.
