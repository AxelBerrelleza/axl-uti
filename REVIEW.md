# PR Review Guide — axl-uti

This document describes **what to check** when reviewing a pull request in this repo.
All contributors and AI agents must follow this guide before approving or merging.

---

## 1. Quality Gates (must all pass — zero exceptions)

Run these locally against the PR branch before reviewing anything else:

```bash
uv run ruff format --check .   # formatting
uv run ruff check .            # linting
uv run mypy commands stockstory  # static typing
uv run pytest                  # tests
```

> [!IMPORTANT]
> **All four gates must exit with code 0.** A PR with any gate failing is not reviewable.
> If you're an AI agent, run the gates yourself and fix failures before finishing.

---

## 2. Code Style

| What | Rule |
|------|------|
| Line length | ≤ 100 characters (enforced by ruff) |
| Quote style | Double quotes |
| Import order | `ruff --select I` (isort-compatible) — stdlib → third-party → first-party |
| No wildcard imports | `from module import *` is forbidden |
| Type unions | Use `X \| Y` (PEP 604), not `Union[X, Y]` |
| Optional | Use `X \| None`, not `Optional[X]` |
| Python version | Target 3.12+ — use modern syntax (`match`, `f-strings`, etc.) |

---

## 3. Type Annotations

- All **new** functions must have full type annotations (parameters + return type).
- Prefer `dict[str, Any]` over untyped `dict` for API response shapes.
- Do not use `# type: ignore` without a comment explaining why.
- `mypy` runs on `commands/` and `stockstory/` — both must be clean.

> [!NOTE]
> Test files (`commands/tests/`) are excluded from mypy (`ignore_errors = true`).
> Type issues in test files are acceptable but should not grow.

---

## 4. Tests

- Every new command, flag, or behaviour change needs a matching test.
- Tests use `typer.testing.CliRunner` + `requests-mock` — no real HTTP calls.
- Mock data lives in [`commands/tests/fixtures/APIResponses.py`](file://commands/tests/fixtures/APIResponses.py) — add fixtures there, not inline.
- `test_comparator` writes a real `.xlsx` file; it requires `assets/base-sheet.xlsx` to exist.

**Check:**
- [ ] New functionality has at least one happy-path test.
- [ ] Error paths (bad API key, missing config, unknown ticker) are covered where relevant.
- [ ] No tests `assert x != None` — use `assert x is not None`.

---

## 5. Architecture Rules

### CLI (`commands/`)
- Sub-commands are registered in [`main.py`](file://main.py) via Typer sub-apps.
- Each sub-app lives under `commands/<name>/` with its own `__init__.py`.
- No wildcard re-exports from `__init__.py` — use explicit imports.
- API calls go through [`morning_star.py`](file://commands/stocks/morning_star.py) only; do not call `requests` directly from command files.

### Symbol resolution
- Tickers → PerformanceIds are resolved via [`symbols.py`](file://commands/stocks/symbols.py).
- Commands should pass `--pid` to bypass lookup when a raw PerformanceId is already known.
- Do not hardcode PerformanceIds in command logic.

### Spreadsheet output
- The `comparator` command uses [`assets/base-sheet.xlsx`](file://assets/base-sheet.xlsx) as a template — do not regenerate it programmatically.

### Stock story (`stockstory/`)
- Notion publishing goes through [`stockstory/notion.py`](file://stockstory/notion.py) — do not call the `ntn` CLI directly from other modules.
- Chart rendering uses [`stockstory/style.py`](file://stockstory/style.py) for consistent visuals — new charts should use `new_figure()` from that module.

---

## 6. Dependency Changes

If the PR modifies `pyproject.toml` dependencies:

- [ ] `uv.lock` is updated and committed (`uv sync --extra dev`).
- [ ] Pinned version ranges have a comment explaining why (e.g., `click<8.2.0` — Typer CliRunner compat).
- [ ] New runtime deps go under `[project.dependencies]`; dev-only deps go under `[project.optional-dependencies] dev`.

> [!WARNING]
> Do **not** pin `typer>=0.16` or `click>=8.2` — they break `CliRunner.stdout` in the test suite.
> See `pyproject.toml` for the pinned ranges.

---

## 7. Configuration & Tooling Files

Changes to these files require extra scrutiny:

| File | What to check |
|------|--------------|
| `pyproject.toml` | All four tool sections (ruff, mypy, pytest, setuptools) still coherent |
| `orca.yaml` | `setup` script still bootstraps `uv` before calling `uv sync` |
| `CLAUDE.md` / `AGENTS.md` | Quality gates section still accurate; no contradictions added |
| `openspec/config.yaml` | `context:` block reflects actual tech stack and gate commands |

---

## 8. OpenSpec Changes _(soft convention)_

`openspec/` is git-ignored — it is a local planning aid, not a project deliverable.
If the author chose to document the change there, it's a bonus, not a requirement.

If it is present, a quick sanity check is welcome:
- Proposal/design intent matches what was actually implemented.
- Out-of-scope follow-ups are noted somewhere (OpenSpec, backlog task, or PR comment).

---

## 9. Documentation

- [ ] `README.md` reflects any new commands, flags, or setup steps.
- [ ] Docstrings on public functions are kept or added for non-obvious logic.
- [ ] `CLAUDE.md` is updated if agent operating instructions change.

---

## 10. Checklist Summary

Copy this into your PR review comment:

```
## Review Checklist

### Quality Gates
- [ ] `ruff format --check` passes
- [ ] `ruff check` passes
- [ ] `mypy commands stockstory` passes (0 errors)
- [ ] `pytest` passes (all tests green)

### Code
- [ ] No wildcard imports
- [ ] Type annotations on new functions
- [ ] No unexplained `# type: ignore`
- [ ] PEP 604 union syntax (`X | Y`)

### Tests
- [ ] New behaviour has tests
- [ ] No real HTTP calls in tests

### Dependencies (if changed)
- [ ] `uv.lock` updated and committed
- [ ] Pinned ranges documented

### Docs
- [ ] README / CLAUDE.md updated if needed
```
