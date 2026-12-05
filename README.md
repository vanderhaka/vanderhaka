# James Vanderhaak

AI-led full-stack engineer based in **Adelaide, Australia** — building production AI systems with **TypeScript, Next.js, PostgreSQL, OpenAI Realtime Voice, and MCP**.

- **Portfolio & Writing:** [jamesvanderhaak.com](https://jamesvanderhaak.com)
- **Focus:** Production AI tool-calling systems, PostgreSQL concurrency & advisory locks, TLA+ formal verification in CI, realtime WebRTC voice agents, and developer tooling.

## Selected Repositories

- **[vanderhaka/realtime-tool-guard](https://github.com/vanderhaka/realtime-tool-guard)** — Domain-neutral OpenAI Realtime voice & MCP tool-execution guardrails: TLA+ verified session budgeting (12 TLC checks in CI), PostgreSQL advisory-lock caps & SHA-256 `Idempotency-Key` RPCs, approval gates, undo, and an offline deterministic eval harness. ([TLA+ postmortem](https://jamesvanderhaak.com/projects/voice-quoting/tla-postmortem))
- **[vanderhaka/live-race-timing](https://github.com/vanderhaka/live-race-timing)** — 3D Mount Panorama (Bathurst 1000) live race timing dashboard, WebSocket ingester, and CDN snapshot fan-out architecture with zero-credential local NDJSON replay (`npm run dev:replay`). ([Live 3D replay demo](https://live-race-timing.vercel.app))
- **[vanderhaka/skills](https://github.com/vanderhaka/skills)** — Public Codex skills and skill-authoring utilities.

## Open-Source Contributions

- **[modelcontextprotocol/typescript-sdk#3278](https://github.com/modelcontextprotocol/typescript-sdk/pull/3278)** — Fixed `createMcpHandler` `close()` race condition for in-flight modern requests (`#3276`).
- **[better-auth/better-auth#13106](https://github.com/better-auth/better-auth/pull/13106)** — Added configurable `skipStateCookieCheck` to `oAuthProxy` so same-origin hand-backs preserve signed OAuth state cookie verification (`#13063`).

## Engineering Notes

- **Formal verification in production CI:** TLA+ model checking (TLC across 4.6M+ distinct states) for distributed browser + API + WebRTC + PostgreSQL state machines, paired with negative bug-replay suites.
- **Database-enforced AI guardrails:** Per-user `pg_advisory_xact_lock` budgeting, atomic `Idempotency-Key` + SHA-256 request-hash mutations, and server-confirmed WebRTC session settlement.
- **Realtime telemetry & 3D dashboards:** High-fan-out WebSocket ingestion and CDN snapshot architectures for live motorsport timing.
