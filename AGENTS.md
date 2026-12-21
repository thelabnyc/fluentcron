# AGENTS.md

`fluentcron` is a zero-dependency Python 3.14+ library providing a fluent interface for constructing crontab schedule expressions.

## Development Commands

```bash
uv sync                                                                       # Install dev environment
uv run python -m unittest fluentcron.tests                                    # Run all tests
uv run python -m unittest fluentcron.tests.TestCronSchedule.test_daily_schedule  # Run a single test
uv run mypy fluentcron/                                                       # Type checking (strict mypy)
uv run ruff check fluentcron/                                                 # Lint
uv run ruff format fluentcron/                                                # Format
uvx tox                                                                       # Run full test matrix
uv run coverage run -m unittest && uv run coverage report -i -m               # Coverage
```

## Architecture

Single package (`fluentcron/`) with three modules:

- **`schedule.py`** — Core `CronSchedule` class, an immutable `NamedTuple` with five string fields (`minute`, `hour`, `day`, `month`, `weekday`). Methods return new instances via `_replace()` for fluent chaining. Contains `WEEKDAY_MAPPING` for string-to-int weekday normalization.
- **`shortcuts.py`** — Convenience functions (`daily_at`, `weekly_on`, etc.) returning cron expression strings directly, plus `CommonSchedules` constants.
- **`types.py`** — Type aliases using PEP 695 `type` statements for `Literal`-based parameter validation.

Tests live in `fluentcron/tests.py` using `unittest`.

## Code Standards

- Strict mypy and Ruff linting/formatting (see `pyproject.toml`)
- Python 3.14+ syntax
- Conventional commit messages (Commitizen)
