# AGENTS.md

Working agreement for contributors and coding assistants.

## Workflow

1. Behavior changes start in `specs/`.
2. Add or update a test in `tests/` or a golden trajectory task in `eval/golden_tasks.json`.
3. Implement the smallest change that passes.
4. Keep `docs/traceability.md` and `README.md` aligned with verified output.

## Invariants

- PII (emails, phones, SSNs, Luhn-valid cards) is redacted before reaching model providers.
- Tool loops have an explicit maximum step cap and execute same-turn tool calls concurrently without unbounded recursion.
- Handoffs are validated against the declared agent graph (`triage` -> `support` / `onboarding` / `escalate`).
- No secrets in tracked files. `scripts/check_secrets.py` runs in CI.

## Verification

```text
ruff check src tests eval scripts
mypy src
pytest -q
python eval/run_evals.py
python scripts/check_secrets.py
```
