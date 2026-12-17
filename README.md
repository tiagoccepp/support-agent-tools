# Support Agent Tools

Multi-agent customer support orchestrator with an explicit async tool-use loop, agent handoffs, PII guardrails, and trajectory-level evaluation.

## Architecture

- **Agent graph (`src/agents.py`, `src/loop.py`):** `Triage` routes each message to `Support` (orders, inventory, billing), `Onboarding` (signup, trial checklist), or `Escalate` (angry, legal, human request, missing evidence). Same-turn tool calls run concurrently via `asyncio.gather` under a hard step cap.
- **Guardrails (`src/guardrails.py`):** Input validation and PII redaction (emails, phones, SSNs, Luhn-validated cards) run before model calls.
- **Tools (`src/tools/`):** Inventory lookup (8 SKUs), JSON knowledge base (10 articles), SQLite ticket/customer/onboarding store, and simulated email outbox.
- **Streaming API (`src/api.py`):** FastAPI with `/chat` and SSE `/chat/stream`, plus model rotation on retryable HTTP failures and keyless rule-based fallback.
- **Trajectory evals (`eval/run_evals.py`):** 17 golden tasks scored on agent path, tool-call sequence (LCS F1), and resolution/escalation outcome.

Specifications live in [specs/001-multi-agent-orchestration.md](specs/001-multi-agent-orchestration.md) and [specs/002-trajectory-evals.md](specs/002-trajectory-evals.md).

## Running locally

```bash
pip install -r requirements.txt
./demo.sh   # starts API on :8000 in keyless offline mode, UI at /ui
```

```bash
curl -s http://localhost:8000/chat \
  -H 'Content-Type: application/json' \
  -d '{"message":"Do you have ACME-1001 in stock?"}'
```

## Verification

```bash
pytest -q
ruff check src tests eval scripts
mypy src
python eval/run_evals.py
python scripts/check_secrets.py
```

## Repository layout

```text
specs/    behavior and evaluation specs
docs/     constitution, traceability, architecture notes
src/      agents, async loop, guardrails, evals, API, tools/
tests/    43 offline unit and API tests
eval/     17 golden trajectory tasks and runner
scripts/  secret scanner and operational helpers
```

MIT License. See [LICENSE](LICENSE).
