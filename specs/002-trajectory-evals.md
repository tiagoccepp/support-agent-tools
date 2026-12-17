# Spec 002: Trajectory Evaluation Harness

Status: accepted
Verification: `eval/run_evals.py`, `tests/test_evals.py`

## Requirements

- **AC-002.1** `eval/run_evals.py` runs all 17 tasks in `eval/golden_tasks.json` offline without API keys.
- **AC-002.2** Each task scores agent path, tool-call trajectory (LCS F1), and final outcome (resolved vs escalated).
- **AC-002.3** CI runs secret scan, lint, type checks, unit tests, and trajectory evals on every push.
