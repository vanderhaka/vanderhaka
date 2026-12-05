# James Vanderhaak

AI-led full-stack engineer based in **Adelaide, Australia** — building production AI systems with **TypeScript, Next.js, PostgreSQL, OpenAI Realtime Voice, and MCP**.

- **Portfolio & Writing:** [jamesvanderhaak.com](https://jamesvanderhaak.com)
- **Focus:** Production AI tool-calling systems, PostgreSQL concurrency & advisory locks, TLA+ formal verification in CI, realtime WebRTC voice agents, and developer tooling.

## Selected Repositories

- **[vanderhaka/skills](https://github.com/vanderhaka/skills)** — Public Codex skills and skill-authoring utilities.

## Engineering Notes

- **Formal verification in production CI:** TLA+ model checking (TLC across 4.6M+ distinct states) for distributed browser + API + WebRTC + PostgreSQL state machines, paired with negative bug-replay suites.
- **Database-enforced AI guardrails:** Per-user `pg_advisory_xact_lock` budgeting, atomic `Idempotency-Key` + SHA-256 request-hash mutations, and server-confirmed WebRTC session settlement.
- **Realtime telemetry & 3D dashboards:** High-fan-out WebSocket ingestion and CDN snapshot architectures for live motorsport timing.
