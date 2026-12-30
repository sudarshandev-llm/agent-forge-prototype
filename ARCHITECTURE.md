# Architecture — AgentForge Prototype

## 1. Monorepo Topology & Boundaries

AgentForge organizes client, API, queue worker, and pure TypeScript orchestration logic inside a Turborepo workspace (`turbo.json`, `package.json`):

```text
AgentForge/
├── apps/
│   ├── web/        # Next.js 14.2 App Router UI, Clerk Auth, Socket.IO client, Recharts
│   ├── api/        # Express 4 server, Prisma ORM, JWT/rate-limiter, BullMQ producer, Socket.IO
│   └── worker/     # BullMQ consumer + Redis Pub/Sub progress publisher
├── packages/
│   ├── core/       # Pure TypeScript Agent (ReAct), Team, VectorMemory, ToolRegistry, LLM adapters
│   ├── api/        # tRPC routers (agents, teams, workflows, marketplace)
│   ├── database/   # Drizzle ORM schema & migrations (PostgreSQL)
│   └── shared/     # Zod schemas, ExecutionStatus enums, shared TypeScript contracts
└── infra/docker/   # Dockerfiles (api, web, worker) & compose topologies
```

---

## 2. Technology Choices & Trade-offs

| Layer                      | Choice                                              | Alternative                        | Trade-off                                                                                                                                                                                        |
| :------------------------- | :-------------------------------------------------- | :--------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Monorepo Orchestration** | npm Workspaces + Turborepo                          | Separate multi-repo services       | Enables atomic shared types (`@agentforge/shared`) across frontend, API, and workers; adds root build-order coupling (`shared -> api/web/worker`).                                               |
| **Web Framework**          | Next.js 14 (`^14.2.3`) + Clerk + Zustand            | Plain React SPA (Vite)             | App Router conventions and Clerk middleware accelerate auth routing, at the cost of heavy Next/Clerk build dependencies.                                                                         |
| **API & Streaming**        | Express + Socket.IO + BullMQ                        | Serverless API routes only         | Long-lived Socket.IO connections and Redis-backed BullMQ queues avoid serverless execution timeouts for multi-step agent runs, requiring persistent Node + Redis infrastructure.                 |
| **Database Layer**         | Prisma (`apps/api`) & Drizzle (`packages/database`) | Single unified ORM                 | Reflects an architectural transition from Prisma to Drizzle + `pgvector`; currently creates schema duplication debt between `apps/api/prisma/schema.prisma` and `packages/database/src/schema/`. |
| **Core Loop Control**      | Explicit `while (iteration < maxSteps)` + `p-retry` | Opaque third-party agent framework | Gives full inspection over `thought`/`action`/`observation` events, token accounting, and per-tool error recovery; requires implementing provider tool-call normalization manually.              |

---

## 3. Execution Data Flows

### 3.1 Synchronous API -> Async Queue Path (`apps/api/src/services/agent-execution.service.ts`)

1. `executionService.executeAgent()` verifies agent existence in PostgreSQL (`prisma.agent.findFirst`), inserts an `Execution` row in `PENDING` status, and enqueues `'agent-execution'` onto `executionQueue`.
2. Socket.IO emits `execution:started` immediately to the authenticated user's room.
3. In `processExecution()`, `memoryService.getRelevantContext()` fetches top-10 memories ordered by `importance`, builds `[system, ...context, user]` messages, invokes `llmService.complete()` (`openai` / `anthropic` / `ollama`), extracts `<tool_call>{...}</tool_call>` blocks via regex, persists output + token cost, and updates `Execution` to `COMPLETED` or `FAILED`.

### 3.2 Pure Runtime Core (`packages/core`)

- Designed independently of Express/Prisma so `Agent`, `Team`, and `VectorMemory` can execute in Node workers, CLI runners, or unit tests without DB side effects.
- **Pending Integration**: Wiring `AgentWorker` (`apps/worker`) directly to `@agentforge/core` and replacing simulated `ToolRegistry` adapters with live sandboxed/HTTP implementations.
