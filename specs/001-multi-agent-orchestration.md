# Spec 001: Multi-Agent Handoffs, Tool Loop, and Guardrails

Status: accepted
Verification: `tests/test_loop.py`, `tests/test_guardrails.py`, `tests/test_tools.py`, `tests/test_rotation.py`, `tests/test_api.py`

## Requirements

- **AC-001.1** `Triage` classifies incoming requests and hands off to `Support`, `Onboarding`, or `Escalate`.
- **AC-001.2** Same-turn tool calls execute concurrently via `asyncio.gather` within the step cap.
- **AC-001.3** Input guardrails validate length/shape and redact emails, phone numbers, SSNs, and Luhn-valid card numbers before model calls.
- **AC-001.4** Provider errors rotate across configured fallback models on retryable status codes and fail closed on non-retryable auth errors.
