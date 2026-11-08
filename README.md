# Support Agent Tools — multi-agent LLM support with tool use + guardrails

Multi-agent support system (triage → support / onboarding / escalate) with an explicit tool-use loop, parallel tool calls, agent handoffs, and PII guardrails — OpenAI Agents SDK pattern, zero model-provider dependency at test time.

![Python](https://img.shields.io/badge/python-3.11+-blue) ![FastAPI](https://img.shields.io/badge/fastapi-API-green) ![Tests](https://img.shields.io/badge/tests-43%20offline-success) ![License](https://img.shields.io/badge/license-MIT-yellow)

🚀 **[Try the live demo — no install](https://tiagoccepp.github.io/support-agent-tools/?demo=1)** — pre-recorded real agent trajectories, loads in seconds.

![Support Agent Tools demo UI](https://github.com/tiagoccepp/support-agent-tools/raw/main/docs/img/ui.png)

## The problem

A single-prompt chatbot hallucinates answers and can't *act*. This project shows the next step: agents that read a ticket, consult tools (KB, inventory, database), take action (create records, send email), escalate when unsure — and prove it with trajectory evals.

## 60-second run

```bash
git clone https://github.com/tiagoccepp/support-agent-tools && cd support-agent-tools
pip install -r requirements.txt
./demo.sh   # offline mock LLM, no API key — then open /ui
```

```bash
curl -s localhost:8000/chat -H 'Content-Type: application/json' \
  -d '{"message":"Do you have ACME-1001 in stock?"}'
```

## Stack

| Layer | Choice |
|---|---|
| API | FastAPI + SSE streaming (`/chat`, `/chat/stream`) |
| Agent pattern | OpenAI Agents SDK style, explicit handwritten async loop |
| LLM | `OpenAILLMClient` (function calling) in prod; rule-based offline; mock in tests |
| Tools | Mock inventory (8 SKUs), JSON KB (10 articles), SQLite records, mock email outbox |
| Guardrails | Input validation, PII redaction, max-step cap, handoff validation |
| Evals | 17 golden trajectory tasks (LCS F1 + agent-path + outcome) |

## How it works

`Triage` classifies each message → hands off to `Support` (orders/stock/billing) or `Onboarding` (signup/trial), or escalates (angry/legal/human/no-evidence). Same-turn tool calls run concurrently via `asyncio.gather`. PII (emails, phones, SSNs, Luhn-validated cards) is redacted before reaching the model. Current eval status: **17/17 passing**.

## Repo map

```
src/  agents, loop, guardrails, evals, api + tools/ (inventory, kb, db, email)
tests/ 43 tests: tools, loop, guardrails, handoffs (mocked LLM)
eval/ golden_tasks.json (17) + run_evals.py
data/kb.json 10-article knowledge base
```

## Tests & evals

```bash
pytest -q              # 43 offline tests
python eval/run_evals.py   # 17 golden trajectory tasks
```

## License

MIT — see `LICENSE`. *(Note: add an MIT `LICENSE` file to the repo; the original README has no license section and no license file is currently present.)*
