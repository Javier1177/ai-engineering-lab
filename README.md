# AI & Agentic Engineering Lab (TypeScript)

Practical TypeScript monorepo bridging **Frontend Engineering**, **Generative UI**, and **Agentic Systems** — from custom MCP servers and coding agent harnesses to production AI web apps.

Rather than relying solely on high-level abstractions or prompt-only wrappers, this lab focuses on building the underlying primitives from scratch: runtime schema validation, raw LLM API orchestration, custom Model Context Protocol (MCP) servers, coding agent harnesses, streaming Generative UI, RAG pipelines, and automated evaluations (evals).

---

## Architecture & Lab Modules

The repository is organized as a lightweight TypeScript monorepo divided into CLI/backend primitives (`packages/*`) and full-stack web applications (`apps/*`), reflecting the planned progression across modules:

| Module                           | Path                              | Core Concepts                                                                                                                                        | Status        |
| :------------------------------- | :-------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------- | :------------ |
| **01. Node CLI Basics**          | `packages/01-node-cli-basics`     | `tsx` runtime, `.env` secret handling, `node:fs/promises`, interactive stdin/stdout loops.                                                           | `[ ]` Planned |
| **02. Runtime Contracts**        | `packages/02-zod-schemas`         | Strict runtime JSON validation with **Zod**, `.describe()` metadata for LLMs, safe parsing, and error recovery.                                      | `[ ]` Planned |
| **03. Raw LLM APIs**             | `packages/03-raw-llm-api`         | Stateless message history management, manual `tool_use` execution loops, token budgeting, and prompt caching.                                        | `[ ]` Planned |
| **04. Custom MCP Server**        | `packages/04-custom-mcp-server`   | Building local tools and context providers using the **MCP TypeScript SDK** connected to local dev workflows.                                        | `[ ]` Planned |
| **05. Mini Coding Harness**      | `packages/05-mini-coding-harness` | Custom agentic loop from scratch: file/bash tools, sandboxed execution, human-in-the-loop (`y/N`) gates, and context compaction.                     | `[ ]` Planned |
| **06. Generative UI Playground** | `apps/06-genui-playground`        | React / Next.js + **Vercel AI SDK**: HTTP streaming, _Invisible AI_ structured extraction, dynamic component rendering, and AG-UI / WebMCP patterns. | `[ ]` Planned |
| **07. Production RAG & Evals**   | `apps/07-rag-and-evals-app`       | Document chunking, embeddings with **Supabase `pgvector`**, OWASP LLM guardrails, and CI/CD regression testing with **Promptfoo**.                   | `[ ]` Planned |

---

## Learning Philosophy & Socratic Mentor Setup

Each module in this repository follows three engineering constraints:

1. **First-Principles Implementation:** Core agentic loops, tool schemas, and streaming handlers are written manually before adopting framework shortcuts.
2. **Socratic Pair-Programming (`CLAUDE.md`):** This repository includes a custom [`CLAUDE.md`](./CLAUDE.md) configuration that restricts AI coding assistants from writing core AI logic directly, enforcing a Socratic mentorship and strict senior code-review workflow instead.
3. **Field Notes & Reusable Skills:** Every completed package includes concise architectural takeaways in its local `README.md`, and reusable patterns are extracted into `.claude/skills/`.

---

## Tech Stack

- **Language & Runtime:** TypeScript (strict mode), Node.js, `tsx`
- **Validation & Protocols:** Zod, Model Context Protocol (`@modelcontextprotocol/sdk`), AG-UI / WebMCP concepts
- **AI Orchestration & UI:** Anthropic / Gemini / OpenAI SDKs, Vercel AI SDK, React / Next.js
- **Data, Testing & Verification:** Supabase (`pgvector`), Promptfoo (LLM Evals), Playwright MCP

---

## Quick Start

### Prerequisites

- Node.js (v20+ recommended)
- `pnpm` (or `npm`)
- API key from an LLM provider (Anthropic, Google Gemini, or OpenAI)

### Installation

```bash
# Clone the repository
git clone [https://github.com/](https://github.com/)<your-username>/ai-engineering-lab.git
cd ai-engineering-lab

# Install dependencies
npm install

# Configure environment variables
cp .env.example .env
```

Add your API keys inside `.env` (kept out of version control via `.gitignore`), then run any individual module directly with `tsx`:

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
