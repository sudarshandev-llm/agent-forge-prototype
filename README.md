# AgentForge Prototype

TypeScript Turborepo monorepo prototype for multi-agent execution and workflow orchestration with a bounded ReAct loop, Express + Prisma API, BullMQ queue, and Next.js 14 UI.

**Live Demo:** _Not linked until deployment ownership is confirmed._

> **Screenshot:** _Add a screenshot of the dashboard here._

---

## Features

- **Bounded ReAct Agent Core (`@agentforge/core`)**: Iterative `Thought -> Tool Call -> Observation` loop capped at `maxSteps` (default `10`), wrapped in `p-retry` with typed events and graceful tool-error observations.
- **Sequential Multi-Agent Team Pipeline**: Executes registered roles in order (`Researcher -> Executor -> Reviewer -> Leader`).
- **In-Memory Vector Retrieval**: Cosine-similarity search over stored message embeddings.
- **API Control Plane (`@agentforge/api`)**: Express server with Prisma ORM and PostgreSQL schema.
- **Queue Worker (`@agentforge/worker`)**: BullMQ worker (`concurrency: 5`, rate limiter `10 / 1s`) publishing progress events over Redis Pub/Sub.
- **Dashboard UI (`@agentforge/web`)**: Next.js `14.2` frontend with React 18, Recharts, Socket.IO client, and Clerk integration.

### Known Limitations

- **Worker Stub (`apps/worker/src/workers/agent-worker.ts`)**: `AgentWorker.process()` currently iterates over a 4-step mock timer rather than executing live agent jobs end-to-end.
- **CI / Deploy Status**: `CI` and `Deploy` workflows on `main` are currently failing and need triage.
- This repository is a **prototype** — treat stubbed components accordingly.

## Tech Stack

- **Monorepo:** TypeScript, Turborepo, npm workspaces, Docker Compose
- **Web App:** Next.js `14.2`, React 18, Socket.IO Client, Recharts
- **API & Queue:** Node.js, Express, Prisma, PostgreSQL, BullMQ, Redis

## System Architecture

```mermaid
flowchart TB
    WEB[Next.js 14 Web App: @agentforge/web] -->|REST / WebSocket| API[Express API: @agentforge/api]
    API -->|Prisma ORM| PG[(PostgreSQL)]
    API -->|Enqueue Job| Q[BullMQ Queue]
    Q -->|Redis| WORKER[AgentWorker: @agentforge/worker<br/>4-Step Mock Stub]
    WORKER -->|Pub/Sub| REDIS[(Redis)]
    REDIS --> API

    CORE[@agentforge/core] --> REACT[Agent.run: Bounded ReAct Loop]
    CORE --> TEAM[Team.run: Researcher -> Executor -> Reviewer -> Leader]
    CORE --> VEC[VectorMemory: Cosine Similarity]
```

*(See [`ARCHITECTURE.md`](ARCHITECTURE.md) and [`docs/`](docs/) for deeper design notes.)*

## Getting Started

1. **Install dependencies:**
   ```bash
   npm install
   ```
2. **Environment variables:**
   Copy `.env.example` (plus `apps/api/.env.example`, `apps/web/.env.example`, `apps/worker/.env.example`) to local `.env` files with your own credentials. Do not commit `.env`.
3. **Run via Docker Compose (development):**
   ```bash
   npm run docker:dev
   ```
4. **Or run workspace scripts directly:**
   ```bash
   npm run dev
   npm run build
   npm run test
   ```

## What I Learned

_To be added by Sudarshan Hadmode._

## Credits

Created by Sudarshan Hadmode.

## License

Licensed under the [MIT License](LICENSE). *(Copyright header currently says `AgentForge` — confirm holder in Phase 3.)*
