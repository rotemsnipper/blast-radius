---
name: blast-radius
description: Run only the unit tests affected by staged or pushed changes in a Python monolith. Triggers when the user mentions blast-radius, test_mapping.json, staged-file test selection, commit/push hooks for tests, or installing/configuring blast-radius. Does NOT trigger on generic pytest or unittest questions.
tools: Bash, Read, Write, Edit, Glob, Grep
---

# blast-radius

Run only tests affected by staged or pushed changes — never the full suite.

## Core rules

1. **Install**: Read `references/install-logic.md` before running or explaining `hooks/install.py`.
2. **Execute**: Read `references/execution-logic.md` before running or explaining `hooks/run_relevant_tests.py`.
3. **Config file**: `test_mapping.json` maps source files to test files. Keys prefixed `_` are reserved config, not mappings.
4. **Never block on UNMAPPED**: warn with the three resolution options, always exit 0.
5. **Never block on detached HEAD**: print clear error, exit 0.
6. **conftest.py change → FULL_SUITE**: run the full suite for that runner.
7. Re-running `install.py` switches enforcement modes non-destructively.

## Quick reference

| Mode | Trigger | Local friction |
|------|---------|---------------|
| Automatic | pre-commit hooks | blocks commit/push |
| Manual | `make test-staged` / `make test-push` | none |
| CI only | GitHub Actions on push | none |
