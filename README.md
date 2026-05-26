# blast-radius

Run only the tests affected by your staged or pushed changes — never the full suite.

## Install

```bash
python hooks/install.py
```

Re-runnable. Switches enforcement modes without data loss.

## Enforcement modes

| Mode | How it runs | Local friction |
|------|-------------|---------------|
| **Automatic** | pre-commit hooks block commit/push on failure | highest safety |
| **Manual** | `make test-staged` / `make test-push` | developer-controlled |
| **CI only** | GitHub Actions on push | no local hooks |

Combine mode 1 or 2 with mode 3 for a team safety net.

## test_mapping.json

Maps source files to their tests. `_`-prefixed keys are config:

```json
{
  "_runner": "pytest",
  "_src_root": "src/",
  "_test_root": "tests/",
  "src/billing/invoice.py": ["tests/billing/test_invoice.py"]
}
```

Unmapped files **warn but never block**. Three resolution paths:
- Create the mirrored test file.
- Add an explicit mapping.
- Map to `[]` to acknowledge as intentionally untested.

## License

MIT
