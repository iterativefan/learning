# Repository Guidelines

## Project Structure & Module Organization
- Keep runtime packages inside `dram/`. Use subpackages per domain, e.g. `dram/data` and `dram/models`.
- Mirror package layout under `tests/` (`tests/data/test_loader.py` tests `dram/data/loader.py`).
- Check artifacts and sample inputs into `assets/` (create as needed) and avoid placing them alongside source files.
- Document design choices in `docs/decisions/` with Markdown snapshots when behavior changes.

## Build, Test, and Development Commands
- `python -m venv .venv && source .venv/bin/activate` — create an isolated environment; commit `.venv/` to `.gitignore`.
- `pip install -r requirements.txt` — install runtime dependencies once `requirements.txt` is generated.
- `pip install -r requirements-dev.txt` — install linting and testing extras.
- `pytest` — run the full test suite; append `-k name` for focused runs.
- `ruff check dram tests` — static analysis for style and correctness.
- `black dram tests` — auto-format modules and tests before pushing.

## Coding Style & Naming Conventions
- Use Python 3.11+, four-space indentation, and descriptive module names (`dram/features/feature_store.py`).
- Prefer `snake_case` for functions and variables, `PascalCase` for classes, and `CONSTANT_CASE` for module-level constants.
- Annotate public functions with type hints and keep docstrings informative yet brief.
- Run `pre-commit run --all-files` if hooks are configured; add `pyproject.toml` standards when introducing new tooling.

## Testing Guidelines
- Write unit tests with `pytest` alongside fixtures in `tests/fixtures/`.
- Name files `test_<module>.py` and use descriptive test names (`test_loader_handles_missing_columns`).
- Target ≥85% branch coverage; measure with `pytest --cov=dram --cov-branch`.
- For integration flows, place slower suites under `tests/integration/` and mark them with `@pytest.mark.integration`.

## Commit & Pull Request Guidelines
- Follow Conventional Commits (`feat:`, `fix:`, `docs:`) to keep history searchable.
- Keep commits focused; include context on breaking changes in the body.
- Open PRs with a concise summary, testing checklist, and linked issue IDs.
- Request review once CI (lint, format, tests) passes and update `AGENTS.md` whenever expectations shift.

## Agent Workflow Tips
- When adding new dependencies, document rationale in `docs/decisions/`.
- Prefer incremental PRs; leave TODO markers only when accompanied by a tracking issue.
- Flag security-sensitive code paths in PR descriptions so reviewers can prioritize them.
