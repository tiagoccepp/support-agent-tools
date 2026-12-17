# Constitution

1. **Explicit orchestration loop.** Multi-agent handoffs and tool calls run through a handwritten async loop with hard iteration bounds.
2. **PII stays out of model prompts.** Sensitive fields are redacted at the input boundary.
3. **Bounded escalation.** Angry, legal, human-request, or zero-evidence tickets escalate instead of guessing.
4. **Trajectory-level evaluation.** Behavior is verified not only on final text, but on agent path and tool-call sequence (LCS F1).
5. **Offline deterministic tests.** All unit tests and trajectory evals run without external API keys.
