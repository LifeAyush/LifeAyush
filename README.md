# Ayush Patil

I studied polymer science at IIT Roorkee. I became a software engineer by building things.

Today I'm a founding engineer at Breathe, where I build ESG software. Outside work, I pick something I don't understand and build a small version of it.

## Building now

**[harness](https://github.com/LifeAyush/harness)** (Python): an agent harness from scratch, to find out how they work inside. No LangChain or LangGraph.

- **Working:** the agent loop, typed tools, an event log, and replaying a finished run from that log.
- **Next:** the first run with a live model, picking up after a crash, and a sandbox.
- **Agent loop with hard stop conditions:** every run ends in a final answer, `max_iterations`, a wall-clock timeout, a token budget, or a model error. It never just hangs.
- **Typed tool registry:** one pydantic model gives both the JSON Schema the model sees and the validation, so they can't drift apart. Bad arguments, exceptions and timeouts go back to the model as errors it can correct.
- **Provider-agnostic:** works with any OpenAI-compatible `/chat/completions` server, with retries on 429/5xx. There are scripted and demo models for keyless tests.
- **Event-sourced sessions:** every run appends typed events to a store (in-memory or SQLite), and **a run's answer, stop reason and step trace can be rebuilt from its events alone** ([replay is tested against live runs](https://github.com/LifeAyush/harness#what-works-now)).
- **Phase 2 of 8.** Next come tool workers, a Docker sandbox, a context engine, subagents and a distributed deployment.

### Agent tooling

- **[webpage-audit](https://github.com/LifeAyush/webpage-audit)** (TypeScript, MCP): an MCP server that gives an agent a real browser to audit a site. It collects evidence (console, network, timing, axe) and blocks payment, account and password actions by default. **Every redirect hop is checked against the host allow-list, backed by 71 tests** ([how the agent stays safe](https://github.com/LifeAyush/webpage-audit#how-the-agent-stays-safe)).
- **[meeting-api](https://github.com/LifeAyush/meeting-api)** (Python): streams meeting audio over a WebSocket, transcribes it with Whisper, matches speakers by voice embedding, and writes a summary with action items. Runs without a GPU. **Oversize or malformed audio is rejected and a full queue slows the client instead of growing memory** ([limits and backpressure](https://github.com/LifeAyush/meeting-api#websocket-limits-and-backpressure)).

### Infra

- **[falcon](https://github.com/LifeAyush/falcon)** (Go): an L7 reverse proxy and API gateway. Round-robin, random and weighted balancing, runtime backend swaps, rate limiting and health checks. **CPU-profiled under load: falcon's own routing code is effectively free, and the remaining gap to nginx (~45% of its throughput at 200 connections on a 4-vCPU Linux box) is allocation/GC and net/http** ([profile and benchmarks](https://github.com/LifeAyush/falcon#where-the-remaining-gap-to-nginx-is)).
- **[remote-desktop](https://github.com/LifeAyush/remote-desktop)** (Python, React): a web console for a Docker host, with live metrics, container management, log streaming and a real TTY inside any container. Token-gated and bound to localhost by default. **Failed logins are rate-limited per IP and every destructive action is audit-logged, backed by 207 backend tests** ([safety model](https://github.com/LifeAyush/remote-desktop#safety-model)).

## Work

- **Breathe** (2025 to now): semantic search that matches what a company buys to the right emission factor, a formula builder customers use themselves, and anomaly detection.
- **Anakin, YC S21** (2024 to 2025): data pipelines on AWS, and an account system shared by 30+ scraping services.
- **Freelance** (2022 to now): a video editor that runs in the browser, with its own rendering engine, and sites for clients in the UK, France, Japan and India.
- **Foxledger Studio** (2022 to 2024): a real-time multiplayer poker game, from the game engine to the sockets.

My work commits are on [AyushP672](https://github.com/AyushP672).

## Say hi

If you're building something similar, or you think I got something wrong, I'd like to hear about it.

[Book 30 minutes](https://cal.com/ayush-patil-s2zg3v/30min) · [LinkedIn](https://www.linkedin.com/in/lifeayush/) · [Email](mailto:ayushypatil.work@gmail.com)
