# Contributing

Thanks for wanting to help. Here is the short version.

1. **Open an issue first.** Describe the bug or idea so we can agree on the approach before you spend time on code.
2. **Keep pull requests small.** One change per PR is easier to review and faster to merge.
3. **Use conventional commits.** For example `fix: handle empty input` or `feat: add dark mode`. PR titles should follow the same style.
4. **Run the project's checks** (tests, lint, type checks) before you push. See [Development](#development) below.
5. **Be kind.** Everyone here follows the [Code of Conduct](CODE_OF_CONDUCT.md).

Found a security problem? Please do not open a public issue. See [SECURITY.md](SECURITY.md).

## Development

Python and [uv](https://docs.astral.sh/uv/) are pinned in `mise.toml` (`mise install`). The project supports Python 3.12 and later.

```bash
uv sync --extra tui --extra fulltext   # same extras as CI
uv run pytest                          # tests, no network required
```

CI runs `uv run pytest -q` on Python 3.12 and 3.14. Integration tests also validate output with `xmllint` when it is installed (`libxml2-utils` on Debian/Ubuntu).

The documentation site in `docs/` is built with VitePress:

```bash
cd docs
pnpm install --frozen-lockfile
pnpm dev      # local preview
pnpm build    # what the docs workflow runs
```

`SPEC.md` is the full specification; behaviour changes should update it too.

By contributing, you agree that your contribution is licensed under the same license as the repository (MIT).
