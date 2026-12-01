---
title: "pg-synapse"
date: 2026-10-23
draft: false
tags: ["rust", "postgresql", "pgrx", "agents", "mcp", "llm"]
summary: "Postgres-native agent-loop runtime in Rust. Invoke an LLM agent and its tool dispatch from SQL like a stored procedure — the agent reads and writes your tables directly, with a small trait-based kernel and everything else as a plugin."
externalUrl: "https://github.com/yonk-labs/pg-synapse"
---

**pg_synapse** runs an agent loop from inside PostgreSQL:

```sql
SELECT synapse.execute('notes_agent', 'Add a note that says "Hello"');
```

That call runs a real tool-calling loop against an LLM, and the agent's tools can read and write Postgres tables directly — no separate service, no round trip out of the database to hold the loop state.

## Why run the agent loop in the database?

- **The kernel stays small.** Six traits, three reference executors (conversation, react, reflection), a `tower` middleware seam, a built-in MCP client, and a `Runtime` facade. Everything opinionated — providers, memory, compaction, embeddings — is a plugin, not baked into the core.
- **Two host paths, same engine.** A `pgrx` Postgres extension for environments where you can load a shared library, and a `pg-synapse-sidecar` axum binary for managed Postgres where you can't — both run the same kernel.
- **Provider-agnostic tool calling.** Real OpenAI, vLLM, llama-cpp-server, LM Studio, Ollama, and Anthropic's Messages API are all supported provider plugins, verified end-to-end against a live LLM rather than mocked.
- **Middleware composition, not bespoke glue.** Cost caps, retries, tracing, and dedup are `tower::Layer`s you compose, with recipes documented for common combinations.
- **A conformance suite that catches drift.** Golden cassettes per provider plus a drift check catch silent serde-shape changes before they become a production surprise.

## What works today

An agent invoked from SQL that reads and writes tables via `sql_query`/`sql_exec` tool calls; local embeddings through ONNX Runtime (BGE family) callable as `SELECT synapse.embed(...)`; HTTP, SQL, filesystem, calc, clock, and delegate (multi-agent) tools, plus a `#[derive(Tool)]` macro for adding your own; both the `pgrx` extension and the sidecar binary shipped and verified live.

## What shipped since July

- **pg-one, the app builder.** Describe an app in a sentence and it builds a schema, an agent and sample rows inside Postgres. Apps can run on a schedule, take revisions and be deleted, and an MCP server lets other agents use an app as a tool.
- **Agents run as the caller.** An agent now runs as the role that invoked it, not a superuser, with secrets encrypted at rest and the key kept outside the database. The `http` tool has egress allowlisting, and rows can name the run that wrote them.
- **Runs that outlive the session.** A background worker keeps a run going after the session that asked has gone, and a cap limits how many runs are in flight.
- **Self-tuning.** Harness components, a trajectory renderer, lessons, and a Propose-Probe-Compose tuner improve an agent from its own history (version 0.2.0).
- **Inline triggers.** An agent attached in inline mode runs inside the writing transaction and can roll the write back.
- **Sidecar in the default compose file**, a TypeScript client, a CLI that talks to Postgres, and a containerized demo at `localhost:8080`.

## Quick start

```bash
cargo install --locked cargo-pgrx --version 0.18.0
cargo pgrx init
cargo pgrx install --features pg17 --no-default-features
```

```sql
CREATE EXTENSION pg_synapse_pgrx;

SELECT synapse.llm_profile_set(
  'llm', 'openai', '<model>', 'http://your-endpoint:8000/v1', NULL, '{}'::jsonb);

SELECT synapse.agent_create(
  'asst', 'You are a helpful assistant that can query the database.',
  'conversation', 'llm', ARRAY['sql_query','sql_exec'], 5, 60000);

SELECT synapse.execute('asst', 'How many rows are in public.users?');
```

## Docs

All in the [repo's `docs/` folder](https://github.com/yonk-labs/pg-synapse/tree/main/docs):

- [Extension quickstart](https://github.com/yonk-labs/pg-synapse/blob/main/docs/extension-quickstart.md) and [sidecar quickstart](https://github.com/yonk-labs/pg-synapse/blob/main/docs/sidecar-quickstart.md)
- [pg-one, the app builder](https://github.com/yonk-labs/pg-synapse/blob/main/docs/pg-one.md)
- [Why not a Python script on a cron?](https://github.com/yonk-labs/pg-synapse/blob/main/docs/versus-a-cron-script.md)
- [Threat model](https://github.com/yonk-labs/pg-synapse/blob/main/docs/threat-model.md) and [replicas and failover](https://github.com/yonk-labs/pg-synapse/blob/main/docs/replicas-and-failover.md)
- [Agent catalog](https://github.com/yonk-labs/pg-synapse/blob/main/docs/AGENTS-GUIDE.md), [tool authoring](https://github.com/yonk-labs/pg-synapse/blob/main/docs/tool-authoring.md), [middleware recipes](https://github.com/yonk-labs/pg-synapse/blob/main/docs/layer-recipes.md) and the [full SQL reference](https://github.com/yonk-labs/pg-synapse/blob/main/docs/reference.md)

## Blog posts

- [pg-synapse: Run AI Agents From SQL, Like a Stored Procedure](/blog/pg-synapse-intro-architecture/)
- [How to Actually Build an Agent on Postgres (a pg-synapse Tutorial)](/blog/pg-synapse-tutorial-build-agents/)
- [Why on Earth Would You Run AI Inside the Database?](/blog/pg-synapse-why-ai-in-the-database/)
- [pg_synapse Grew Up: App Builder, Caller Isolation and a Self-Tuning Harness](/blog/pg-synapse-grows-up/)
- [Plexus: One Postgres That Runs, Remembers and Tunes an Agent](/blog/plexus-one-postgres-self-tuning-agent/)

## Links

- [GitHub Repository](https://github.com/yonk-labs/pg-synapse)
- [Project page and narrated walkthrough](https://theyonk.github.io/pg-synapse-site/)
- [Plexus](/projects/plexus/): the full end-to-end demo built on pg-synapse
- License: MIT or Apache-2.0, at your option
