# AgentForge Prototype

A TypeScript Turborepo monorepo prototype for multi-agent execution and workflow orchestration, combining a bounded ReAct agent core (`@agentforge/core`), an Express + Prisma control plane (`@agentforge/api`), a BullMQ + Redis worker (`@agentforge/worker`), and a Next.js 14 dashboard (`@agentforge/web`). It separates synchronous HTTP request lifecycles from asynchronous queue dispatch while enforcing typed schemas and step-bounded agent execution.

---

## System Architecture

```mermaid
flowchart TB
    WEB[Next.js 14 Web App: @agentforge/web<br/>Clerk Auth + Socket.IO Client] -->|REST / WebSocket| API[Express API Server: @agentforge/api]
    API -->|Prisma ORM| PG[(PostgreSQL)]
    API -->|Enqueue Job| Q[BullMQ Queue]
    Q -->|Redis| WORKER[AgentWorker: @agentforge/worker<br/>Concurrency 5 / Rate Limit 10 per 1s]
    WORKER -->|Pub/Sub agent:id:progress| REDIS[(Redis)]
    REDIS --> API

    CORE[@agentforge/core Runtime Library]
    CORE --> REACT[Agent.run: Bounded ReAct Loop maxSteps=10]
    CORE --> TEAM[Team.run: Researcher -> Executor -> Reviewer -> Leader]
    CORE --> VEC[VectorMemory: Cosine Similarity]
    API -. "Direct LLM Service" .-> LLM[OpenAI / Anthropic / Ollama]
```

---

## Algorithmic & Execution Design

1. **Bounded ReAct Execution Loop (`packages/core/src/agents/agent.ts`)**:
   - `Agent.run()` runs an iterative `Thought -> Tool Call -> Observation` loop strictly capped at `maxSteps` (default `10`), wrapping execution in `p-retry` (`retries: 2`) and emitting typed `AgentEvents` (`step`, `error`, `done`).
   - Tool exceptions are caught per invocation and fed back into message history as `role: 'tool'` error observations so the model can recover or terminate gracefully rather than crashing the loop.
2. **Sequential Multi-Agent Role Pipeline (`packages/core/src/teams/team.ts`)**:
   - `Team.run()` executes registered agents in deterministic role stages:
     $$\text{Researcher(s)} \longrightarrow \text{Executor(s)} \longrightarrow \text{Reviewer(s)} \longrightarrow \text{Leader Consolidation}$$
   - Requires an explicit `leader` role assignment prior to execution and aggregates intermediate outputs into `contributions[]`.
3. **In-Memory Vector Retrieval (`packages/core/src/memory/vector.ts`)**:
   - `VectorMemory.search()` ranks stored messages against the query embedding $\mathbf{q}$ via cosine similarity:
     $$\text{sim}(\mathbf{q}, \mathbf{e}_i) = \frac{\mathbf{q} \cdot \mathbf{e}_i}{\|\mathbf{q}\|_2 \, \|\mathbf{e}_i\|_2}$$
4. **Queue Concurrency & Rate Limiter (`apps/worker/src/workers/agent-worker.ts`)**:
   - Configures BullMQ `Worker` at `concurrency: 5` with a token-bucket limiter (`max: 10`, `duration: 1000` ms) publishing step updates over Redis Pub/Sub.

---

## Benchmarks

| Metric | Value | Notes |
| :--- | :--- | :--- |
| Monorepo Structure | `3 apps` (`web`, `api`, `worker`) + `4 packages` (`core`, `api`, `database`, `shared`) | Verified in workspace layout |
| Bounded Agent Step Cap | `maxSteps = 10` (default), `p-retry = 2` | Hardcoded safety bound in `agent.ts` |
| Live Web UI Paint & Transfer (`agent-forge.vercel.app`) | `4,940 ms` FCP, `5,128 ms` LCP, `3,250 ms` TTFB, `CLS: 0.0091` | Measured via headless Chromium (`6.3 KB` HTML + `357.9 KB` static transfer) |
| ReAct Loop p95 Step Latency | `[TODO: ADD VERIFIED METRIC]` | Measure with live provider key against `Agent.run()` |
| BullMQ Dispatch Throughput | `[TODO: ADD VERIFIED METRIC]` | Measure jobs/sec under local Redis + PostgreSQL |
| Unit / E2E Test Pass Count | `[TODO: ADD VERIFIED METRIC]` | Local `node_modules` lacks `@jridgewell/sourcemap-codec` & `@types/*` (`vitest`/`tsc` failed to resolve) |

---

## Known Limitations & Failure Modes

1. **Simulated Built-In Tool Implementations (`packages/core/src/tools/registry.ts`)**: The three default tools (`web_search`, `code_runner`, `http_request`) return simulated placeholder strings rather than performing real HTTP/process execution; live integrations must register custom `ToolDefinition` handlers.
2. **Decoupled Worker Stub (`apps/worker/src/workers/agent-worker.ts`)**: `AgentWorker.process()` currently iterates over a 4-step mock timer (`setTimeout(500)`) and publishes Redis progress events instead of instantiating `@agentforge/core`'s `Agent` runtime.
3. **Dual ORM Persistence Split**: `apps/api` reads/writes PostgreSQL via Prisma (`apps/api/prisma/schema.prisma`), whereas `packages/database` maintains an independent Drizzle ORM schema (`drizzle.config.ts`). Unifying on a single ORM/schema source is required before production deployment.
4. **Uninstalled Local Binary Dependencies**: The checked-in workspace requires a clean `npm install` (with PostgreSQL 15+ and Redis 7+ running) before `turbo run test` or `turbo run build` can execute.

---

## Local Setup (Under 3 Commands)

```bash
git clone https://github.com/sudarshandev-llm/agent-forge-prototype.git && cd agent-forge-prototype && cp .env.example .env
npm install && npm run db:migrate
npm run dev
```

*(Requires Node.js >= 20, PostgreSQL 15+, and Redis 7+, or `npm run docker:dev` via `infra/docker/docker-compose.dev.yml`.)*

---

## Credits

Created by **Sudarshan Sunil Hadmode** (Pune, India). See [ARCHITECTURE.md](ARCHITECTURE.md) for package-level design trade-offs.
