# AI & Agentic Engineering Lab (TypeScript)

Practical TypeScript monorepo bridging **Frontend Engineering**, **Generative UI**, and **Agentic Systems** — from custom MCP servers and coding agent harnesses to production AI web apps.

Rather than relying solely on high-level abstractions or prompt-only wrappers, this lab focuses on building the underlying primitives from scratch: runtime schema validation, raw LLM API orchestration, custom Model Context Protocol (MCP) servers, coding agent harnesses, streaming Generative UI, RAG pipelines, and automated evaluations (evals).

---

## Where to Start

No prior AI knowledge is assumed. Follow [`ROADMAP.md`](./ROADMAP.md): a 23-step learning path in a fixed order, with the basic vocabulary (LLM, token, agent, MCP, harness…) explained as it appears. Some steps have no code folder (vocabulary, prompting, working with Claude Code, security reading); the roadmap covers those too.

---

## Architecture & Lab Modules

The repository is organized as a lightweight TypeScript monorepo divided into CLI/backend primitives (`packages/*`) and full-stack web applications (`apps/*`), reflecting the planned progression across modules:

| Module                           | Path                              | Core Concepts                                                                                                                                        | Roadmap step | Status        |
| :------------------------------- | :-------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------- | :----------- | :------------ |
| **01. Node CLI Basics**          | `packages/01-node-cli-basics`     | `tsx` runtime, `.env` secret handling, `node:fs/promises`, interactive stdin/stdout loops.                                                           | 3 | `[ ]` Planned |
| **02. Runtime Contracts**        | `packages/02-zod-schemas`         | Strict runtime JSON validation with **Zod**, `.describe()` metadata for LLMs, safe parsing, and error recovery.                                      | 4 | `[ ]` Planned |
| **03. Raw LLM APIs**             | `packages/03-raw-llm-api`         | Stateless message history management, manual `tool_use` execution loops, token budgeting, and prompt caching.                                        | 7–9 | `[ ]` Planned |
| **04. Custom MCP Server**        | `packages/04-custom-mcp-server`   | Building local tools and context providers using the **MCP TypeScript SDK** connected to local dev workflows.                                        | 12–14 | `[ ]` Planned |
| **05. Mini Coding Harness**      | `packages/05-mini-coding-harness` | Custom agentic loop from scratch: file/bash tools, sandboxed execution, human-in-the-loop (`y/N`) gates, and context compaction.                     | 15–16 | `[ ]` Planned |
| **06. Generative UI Playground** | `apps/06-genui-playground`        | React / Next.js + **Vercel AI SDK**: HTTP streaming, _Invisible AI_ structured extraction, dynamic component rendering, and a human-approval UI (AG-UI / WebMCP only as optional reading). | 17–19 | `[ ]` Planned |
| **07. Production RAG & Evals**   | `apps/07-rag-and-evals-app`       | Document chunking, embeddings and retrieval written by hand (Supabase `pgvector` optional), OWASP LLM guardrails, and local regression evals with **Promptfoo**. | 20–22 | `[ ]` Planned |

Module numbers are the order in which to build them: `03` teaches the raw model API, `04` gives the "tool" concept a standard shape (MCP), `05` combines both into a full agent loop, and `06`–`07` bring all of it into a web product.

### Learning Order

| Phase | Focus                                                                | Roadmap steps | Modules   |
| :---- | :------------------------------------------------------------------- | :------------ | :-------- |
| 0     | AI foundations: mental model of an LLM, prompting, context engineering | 1–2           | —          |
| 1     | Foundations: TypeScript outside the browser, runtime validation        | 3–4           | 01, 02     |
| 2     | Working well with an agent: Claude Code, hooks, skills, subagents      | 5–6           | `.claude/` |
| 3     | Talking to an LLM from scratch: raw API, tool loop, cost               | 7–9           | 03         |
| 4     | MCP: using one, basic security, building, tool quality, sharing        | 10–14         | 04         |
| 5     | Agents: designing and building the coding harness                      | 15–16         | 05         |
| 6     | AI inside a web product: streaming, structured output, approval UI     | 17–19         | 06         |
| 7     | Knowledge, quality and close: embeddings, RAG, evals, costs, security  | 20–23         | 07         |

---

## Learning Philosophy & Socratic Mentor Setup

Each module in this repository follows three engineering constraints:

1. **First-Principles Implementation:** Core agentic loops, tool schemas, and streaming handlers are written manually before adopting framework shortcuts.
2. **Socratic Pair-Programming (`CLAUDE.md`):** This repository includes a custom [`CLAUDE.md`](./CLAUDE.md) configuration that restricts AI coding assistants from writing core AI logic directly, enforcing a Socratic mentorship and strict senior code-review workflow instead.
3. **Field Notes & Reusable Skills:** Every completed package includes concise architectural takeaways in its local `README.md`, and reusable patterns are extracted into `.claude/skills/`.

---

## Tech Stack

- **Language & Runtime:** TypeScript (strict mode), Node.js, `tsx`
- **Validation & Protocols:** Zod, Model Context Protocol (`@modelcontextprotocol/server`, SDK v2); AG-UI / WebMCP as optional reading (WebMCP is experimental)
- **AI Orchestration & UI:** Anthropic SDK (`@anthropic-ai/sdk`), Vercel AI SDK, React / Next.js
- **Data, Testing & Verification:** Promptfoo (LLM Evals), Playwright MCP; Supabase (`pgvector`) optional

---

## Quick Start

### Prerequisites

- Node.js 22 LTS or higher (Node 20 is end-of-life, and the MCP Inspector needs a recent Node 22+)
- `npm`
- Access to Claude: an Anthropic API key, or the URL and token of an Anthropic-compatible LLM gateway

### Installation

```bash
# Clone the repository
git clone https://github.com/<your-username>/ai-engineering-lab.git
cd ai-engineering-lab

# Install dependencies
npm install

# Configure environment variables
cp .env.example .env
```

Fill in your LLM credentials inside `.env` (see the two options documented in `.env.example`; the file is kept out of version control via `.gitignore`), then run any individual module directly with `tsx`:

```bash
npx tsx packages/01-node-cli-basics/src/index.ts
```

---

## Key References & Curriculum

- **Claude Academy:** Agent Skills, Subagents, MCP, Messages API Tool Use & Evals
- **Vercel Academy:** _Build Your Own AI Coding Agent Harness_, _Agent-Friendly APIs_, _Builders Guide to the AI SDK_
- **Security & Quality:** [OWASP Top 10 for LLM Applications](https://genai.owasp.org/), [Promptfoo](https://www.promptfoo.dev/), [Braintrust Evals](https://www.braintrust.dev/foundations)

---

## License

Released under the [MIT License](./LICENSE).
