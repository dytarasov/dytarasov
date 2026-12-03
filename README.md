### Dmitriy Tarasov

Software developer. Currently ML/AI engineering: LLM agents, auto tunable harnesses, also PostgreSQL and networking.

- LLM applications: extensive production experience building on open-weight and API models.
- Agent harnesses: tool-calling loops, context and session management, guardrails, evaluation.
- Inference: deploying and serving models on GPU clusters with vLLM and SGLang; OpenAI-compatible endpoints.

---

**[orchestra](https://github.com/dytarasov/orchestra)**: self-hosted factory of coding agents. Describe a task and it plans a graph of steps, runs them in parallel git worktrees on Claude Code, Codex, pi, Gemini CLI and other ACP agents, merges branches through agent-judged checks, and lets a conductor agent steer the run. Also: a test mode with blind and code-aware testers, live agent terminals in the browser, resume after a crash from the exact interrupted step, and an isolated factory per user behind password + TOTP sign-in. Python (FastAPI), PostgreSQL, React.

**[ftybucks](https://github.com/dytarasov/ftybucks-public)**: VPN tunnel disguised as PostgreSQL streaming replication. PG wire handshake, libpq TLS fingerprint (uTLS), traffic in `CopyData` frames, X25519 + ChaCha20-Poly1305. Gateway mode: WireGuard ingress, GeoIP split routing, ECMP across N tunnels with failover. Go.

**Other work (under NDA):**
- Text-to-SQL: natural-language questions to SQL and reports over analytical databases.
- Agent infrastructure: harnesses, retrieval, streaming, evaluation.
- Customer support agent.

---

Python · Go · vLLM · SGLang · PostgreSQL · FastAPI · Docker · Linux · ClickHouse · pgvector
