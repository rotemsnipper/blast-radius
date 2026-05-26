# Execution logic — hooks/run_relevant_tests.py

Accepts `--mode commit` OR `--mode push`.

## Config loading

Read `test_mapping.json`. Defaults if keys absent:
- `_runner`: `pytest`
- `_src_root`: `src/`
- `_test_root`: `tests/`

## get_changed_files(mode)

**commit**: `git diff --cached --name-only --diff-filter=ACMR`  
**push**: `git diff origin/<branch>...HEAD --name-only --diff-filter=ACMR`

Edge cases:
- **New branch, no remote**: diff against `main`, then `master`.
- **Detached HEAD**: print clear error, `exit(0)` — never block.
- **Renamed files**: resolve to new filename from diff output.

## find_related_tests(files)

For each `.py` file, in order:
1. Check `test_mapping.json` for explicit mapping (skip `_`-prefixed keys).
2. Mirror path: `<_src_root>/X/Y.py` → `<_test_root>/X/test_Y.py`.
3. If `conftest.py` changed: flag `FULL_SUITE`.

Resolution statuses: `FOUND`, `UNMAPPED`, `INTENTIONAL` (mapped to `[]`), `FULL_SUITE`.

## print_summary

Clean table with `✔`/`✘` markers showing mapped/unmapped counts per file.

## UNMAPPED warning (never silent, never blocking)

Print actionable warning with three options:
- a) Create the mirrored test file at the expected path.
- b) Add explicit mapping in `test_mapping.json`.
- c) Map to `[]` to mark intentionally untested.

## run_tests — commands by runner and mode

| Runner   | commit                                          | push                              |
|----------|-------------------------------------------------|-----------------------------------|
| pytest   | `pytest <files> -x --tb=short -q`              | `pytest <files> --tb=short -q`   |
| django   | `python manage.py test <labels> --failfast`    | `python manage.py test <labels>` |
| unittest | `python -m unittest <modules> --failfast`      | `python -m unittest <modules>`   |

**FULL_SUITE**: `pytest` / `python manage.py test` / `python -m unittest discover` (runner-appropriate).
