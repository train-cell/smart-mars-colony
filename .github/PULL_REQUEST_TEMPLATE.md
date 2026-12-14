## What & Why

<!-- Describe your change and link any related issue (e.g., Closes #3). Target branch: kyrio. -->

## Checklist

- [ ] `uv run --frozen pytest -q` passes
- [ ] `uv run --frozen ruff check .` and `uv run --frozen ruff format --check .` pass
- [ ] `uv run --frozen python -m scripts.elegxos_onomatodosias` passes
- [ ] `uv run --frozen alembic check` passes (if database models changed)
- [ ] OpenAPI contract (`docs/koino/openapi.json`) & docs updated if endpoints changed
