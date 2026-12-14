# Contributing to Smart Mars Colony Backend

Ευχαριστούμε για το ενδιαφέρον σου να συνεισφέρεις στο **Smart Mars Colony**! / Thank you for your interest in contributing to **Smart Mars Colony**!

## Κανόνες έργου / Project Conventions

- **Default branch:** `kyrio` (open all Pull Requests targeting `kyrio`).
- **Greeklish naming policy:** Python identifiers, database tables/columns, and API schemas follow the repository's Greeklish naming standard documented in [`docs/backend/17-kanones-onomatodosias.md`](docs/backend/17-kanones-onomatodosias.md) and enforced by `scripts/elegxos_onomatodosias.py`.
- **Alembic migrations:** Never create tables at startup; every schema change requires an Alembic migration verified with `alembic check`.
- **Local-only educational scope:** Keep all physics models deterministic and offline; do not commit `.env` or local SQLite database files.

## Development Setup

Requires **Python ≥ 3.12** and [`uv`](https://docs.astral.sh/uv/).

```sh
git clone https://github.com/train-cell/smart-mars-colony.git
cd smart-mars-colony
uv sync --frozen --extra dev
cp .env.example .env
uv run --frozen alembic upgrade head
uv run --frozen python -m scripts.arxika_dedomena
```

## Verification Before Opening a Pull Request

```sh
uv run --frozen pytest -q
uv run --frozen ruff check .
uv run --frozen ruff format --check .
uv run --frozen python -m scripts.elegxos_onomatodosias
uv run --frozen alembic check
```

## Ways to Help

- Open a [Bug Report or Feature Request](https://github.com/train-cell/smart-mars-colony/issues/new/choose).
- Join [GitHub Discussions](https://github.com/train-cell/smart-mars-colony/discussions) for simulation questions, HCI ideas, or frontend integration help.
