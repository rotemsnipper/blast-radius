# Install logic — hooks/install.py

Single entry point: `python hooks/install.py`. Re-runnable; switches modes safely.

## Step 1 — Detect test runner (silent)

Priority order:
1. `pyproject.toml` contains `[tool.pytest.ini_options]` → **pytest**
2. `manage.py` exists in repo root → **django**
3. `pytest` importable (`python -c "import pytest"`) → **pytest**
4. Fallback → **unittest**

Print: `✔ Test runner: <detected>`

## Step 2 — Check dependencies

- Python >= 3.8 required.
- pytest mode: verify `pytest` installed.
- Mode 1 (hooks): verify `pre-commit` installed.
- On any missing dep: print exact install command (`pip install <pkg>`), then `sys.exit(1)`.

## Step 3 — Enforcement mode prompt

```
How would you like blast-radius to run?
1. Automatic — blocks commit/push via pre-commit hooks (default)
2. Manual    — run via make test-staged / make test-push
3. CI only   — GitHub Actions on push, no local friction
Press Enter for default [1]:
```

## Step 4 — Configure by mode

**Mode 1 — Automatic**
- Append to or create `.pre-commit-config.yaml` with both `commit` and `push` hook types pointing to `hooks/run_relevant_tests.py`.
- Check for conflicting pytest hooks already present; warn if found.
- Run `pre-commit install --hook-type pre-commit --hook-type pre-push`.

**Mode 2 — Manual**
- Create or append `Makefile` with targets:
  - `test-staged`: calls `python hooks/run_relevant_tests.py --mode commit`
  - `test-push`: calls `python hooks/run_relevant_tests.py --mode push`

**Mode 3 — CI only**
- Create `.github/workflows/blast-radius.yml` triggering on `push`.
- No local hooks installed.

## Step 5 — Scaffold test_mapping.json (if missing)

```json
{
  "_runner": "<detected>",
  "_src_root": "src/",
  "_test_root": "tests/"
}
```

## Step 6 — Completion summary

Print reminders:
- Unmapped files warn but never block.
- Re-run `install.py` to switch modes.
