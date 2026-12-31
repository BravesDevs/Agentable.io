<div align="center">

<img src="docs/hero.jpg" alt="Agentable hero banner" width="100%" />

# Agentable

**Visual AI agent builder**

[![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)](#technology-stack)
[![React](https://img.shields.io/badge/React-19-20232A?logo=react&logoColor=61DAFB)](#technology-stack)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](#technology-stack)
[![Postgres](https://img.shields.io/badge/Neon-Postgres-00E599?logo=postgresql&logoColor=white)](#technology-stack)

</div>

Agentable is a drag-and-drop canvas for building and running AI workflows. Wire input, prompt, LLM, tool, database, embedding, vector, and output nodes, run the graph, then start the same flow over REST and stream the result.

---

## Architecture

```mermaid
flowchart TB
    subgraph Client
      Canvas[React Flow canvas]
      Auth[Auth0 session]
    end

    subgraph Next["Next.js App Router"]
      API[API routes]
      Exec[Graph executor]
      SSE[SSE run stream]
    end

    subgraph Providers
      LLM[Anthropic / OpenAI / Google / xAI / OpenRouter]
    end

    DB[(Neon Postgres)]

    Canvas --> API
    Auth --> API
    API --> Exec
    Exec --> LLM
    Exec --> SSE
    SSE --> Canvas
    API --> DB
    Exec --> DB
```

A run walks the graph in topological order. Annotation nodes (`shape`, `text`, `drawing`, `arrow`) are decorative and are stripped before execution. Each executed node emits `node-start`, optional `node-delta` tokens or `node-replace` output, and `node-end`. The run finishes with `run-complete`. Run events are held in process memory, so a multi-instance deploy would need a shared store.

---

## Features

- Visual canvas with animated edges and live node status
- Multi-modal input: text, file, image, JSON, and URL
- Streaming LLM nodes across Anthropic, OpenAI, Google, xAI, and OpenRouter
- HTTP tool nodes and database query nodes
- Embedding and vector-store nodes for retrieval
- Autosaved flows in Neon Postgres
- Per-flow run API: `POST /api/v1/flows/:id/run` returns a `runId`, then `GET /api/v1/runs/:id/stream` carries the SSE events
- Encrypted per-user provider keys, with environment-variable fallback for local development
- Optional Langfuse tracing when `LANGFUSE_SECRET_KEY` is set

The canvas is open without login. **Saved workflows** and **Account** require an Auth0 session. Flow and run routes currently have no auth, rate limit, or per-flow token check, and `GET /api/v1/flows` returns every stored flow.

---

## Node types

| Node | Runtime behavior |
| --- | --- |
| **Input** | Accepts text, file, image, JSON, or URL |
| **Prompt** | Interpolates upstream values into a template |
| **LLM** | Calls the selected provider and streams tokens |
| **Tool** | Makes an HTTP request and returns the response |
| **Database** | Runs a configured query and returns rows |
| **Embedding** | Embeds text with the selected provider |
| **Vector** | Stores or queries embeddings for a flow |
| **Output** | Captures the final result |
| **Memory** | Present on the canvas. The executor currently passes context through. |
| **MCP / RAG / Guardrail** | Present in the type system only. They are not on the palette and are not executed. |
| **Shape / Text / Drawing / Arrow** | Canvas annotations only |

---

## Technology stack

| Layer | Choice |
| --- | --- |
| Framework | Next.js 16 App Router |
| Canvas | `@xyflow/react` |
| State | Zustand |
| LLMs | Vercel AI SDK + provider adapters |
| Runtime | Custom topological executor in `lib/runtime/execute.ts` |
| Database | Neon serverless Postgres + Drizzle |
| Auth | Auth0 |
| UI | shadcn/ui + Tailwind CSS v4 |
| Observability | Langfuse |

---

## Run locally

### Prerequisites

- Node.js 20+
- pnpm
- A [Neon](https://neon.tech) Postgres database
- At least one LLM API key
- An [Auth0](https://auth0.com) tenant for signed-in use

### 1. Install

```bash
git clone https://github.com/BravesDevs/Agentable.io.git
cd Agentable.io
pnpm install
```

### 2. Configure environment

```bash
cp sample.env .env.local
```

| Variable | Required | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | yes | Neon pooled Postgres URL |
| `API_KEY_SECRET` | yes | Signs sessions and encrypts stored provider keys. Generate with `openssl rand -hex 32`. |
| `DEV_USER_ID` | local | Local development user id. Defaults to `demo`. |
| `AUTH0_DOMAIN` | signed-in use | Auth0 tenant domain |
| `CLIENT_ID` | signed-in use | Auth0 application client id |
| `CLIENT_SECRET` | signed-in use | Auth0 application client secret |
| `ANTHROPIC_API_KEY` | one provider | Claude fallback key |
| `OPENAI_API_KEY` | one provider | OpenAI fallback key |
| `GOOGLE_API_KEY` | optional | Gemini fallback key |
| `XAI_API_KEY` | optional | Grok fallback key |
| `OPENROUTER_API_KEY` | optional | OpenRouter fallback key |
| `LANGFUSE_SECRET_KEY` | optional | Enables Langfuse tracing |

Never commit `.env.local`.

### 3. Push the schema

```bash
pnpm db:push
```

This creates the Drizzle tables used by the app, including users, profiles, flows, runs, run nodes, run events, API keys, vector stores, and embeddings. Embeddings are stored as JSON number arrays.

### 4. Start the app

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000).

---

## Build a flow

1. Open the canvas and add **Input**, **LLM**, and **Output**.
2. Connect nodes from an output handle to the next input handle.
3. Configure each node in the sidebar.
4. Click **Run** and supply the input.
5. Watch tokens stream into the LLM node. Open the output node to inspect the result.

---

## API

Start a run:

```bash
curl -X POST http://localhost:3000/api/v1/flows/<flow-id>/run \
  -H "Content-Type: application/json" \
  -d '{"input": "Summarise this for me"}'
```

The POST returns JSON:

```json
{ "runId": "abc" }
```

Then open the SSE stream:

```bash
curl -N http://localhost:3000/api/v1/runs/<run-id>/stream
```

```text
event: node-start
data: {"nodeId":"llm-1","timestamp":1234567890}

event: node-delta
data: {"nodeId":"llm-1","token":"Hello"}

event: node-replace
data: {"nodeId":"tool-1","output":"{...}"}

event: node-end
data: {"nodeId":"llm-1","status":"done","durationMs":1240}

event: run-complete
data: {"runId":"abc","status":"done"}
```

The POST body can also include `graph`, `fileData`, and `sessionKeys`. If `graph` is omitted, the saved flow JSON is loaded from the database.

Useful routes:

| Method | Route | Purpose |
| --- | --- | --- |
| `GET/POST` | `/api/v1/flows` | List or create flows |
| `GET/PATCH/DELETE` | `/api/v1/flows/:id` | Read, update, or delete a flow |
| `POST` | `/api/v1/flows/:id/run` | Start a run and return `{ runId }` |
| `GET` | `/api/v1/runs/:id/stream` | Stream run events |
| `GET/POST` | `/api/v1/keys` | Manage encrypted provider keys |

---

## Project structure

```text
Agentable.io/
├── app/
│   ├── canvas/                 # editor
│   ├── saved-workflows/        # saved flow list
│   ├── account/                # profile and keys
│   └── api/v1/                 # flows, runs, keys, vectors, db
├── components/
│   ├── canvas/                 # React Flow wrapper and toolbar
│   └── nodes/                  # one component per node type
├── lib/
│   ├── runtime/                # topo sort, executor, handlers
│   ├── providers/              # model registry and key resolution
│   └── db/                     # Drizzle schema and Neon client
├── docs/hero.jpg
└── sample.env
```

---

## Commands

```bash
pnpm dev          # development server
pnpm build        # production build
pnpm start        # production server
pnpm db:push      # push Drizzle schema
pnpm db:studio    # Drizzle Studio
pnpm lint         # ESLint
```

## License

MIT
