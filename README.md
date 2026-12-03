# Paulo Henrique Mota Durães

**AI Engineer** · Conversational agents in production · LangGraph · Google ADK · RAG · MCP · Evals

I build and run AI agents that solve real business problems, from a loosely defined problem to production.
Most of my work is conversational agents on WhatsApp and the harness around them: tools, memory, prompts,
retrieval, multi-agent routing, guardrails, human handoff and evaluations, measured by quality, cost and latency.

[LinkedIn](https://www.linkedin.com/in/phenriquemota/) · [Email](mailto:phmotad@gmail.com) · Montes Claros, Brazil

---

## What I work on

**Conversational agents on WhatsApp**
- Customer-facing agent on WhatsApp (via Blip) and an internal chat, built with Google ADK, Python and FastAPI: orchestration, skills, knowledge base, MCP tools, human handoff and evals.
- Multi-agent platform on the official WhatsApp Business API: agent triage, block-based flows with a visual editor, HTTP/MCP tools, guardrails, a groundedness checker, versioned configuration with rollback, and per-conversation cost tracking.

**Agents and orchestration**
- Agentic workflows with LangGraph and Google ADK, tool calling, multi-agent systems and MCP servers.
- Internal corporate assistant with LangGraph that queries company sources and exposes role-specific tools.

**Retrieval (RAG)**
- Hybrid search on PostgreSQL with ParadeDB and pgvector, combining BM25 and vector search through Reciprocal Rank Fusion (RRF).

**Evaluation and observability**
- Eval suites (cases, runs, version comparison), tracing and monitoring with LangSmith, and cost and quality dashboards.

**Machine learning**
- Churn prediction with XGBoost, explained with SHAP and LIME, plus LLM-generated analysis.
- Computer vision: fine-tuned DeepLabV3 for roof segmentation, with Moondream to detect solar panels, chimneys and skylights.

---

## Featured

### FireAgent — founder
SaaS that connects ERPs to AI agents, in production with a paying customer. Users query business data and run
operations in natural language.
- Multi-tenant gateway in Go, agent in Python (FastAPI + LangGraph), MCP integrations, Windows connector, Vue 3 web chat, Flutter app and admin console; white-label.
- Per-tool permissions, tenant isolation, and explicit confirmation before any write.
- Per-tenant evals, skills and guardrails.

### Open source
- **[googleapis/mcp-toolbox#1011](https://github.com/googleapis/mcp-toolbox/pull/1011)** (merged): added Firebird SQL 2.5+ support to Google's MCP Toolbox for Databases, with a new source, query and SQL execution tools, integration tests and docs.
- **[FireMemory](https://github.com/phmotad/firememory)**: a local-first semantic memory engine for AI agents, accessed over MCP. Single-file storage, written in Go, distributed through Homebrew and Scoop.
- **[fire-code](https://github.com/phmotad/fire-code)**: an MCP execution engine for AI coding agents, with persistent memory and Git-traceable changes.

---

## Stack

| | |
|---|---|
| **Agents & LLMs** | LangGraph, Google ADK, MCP, tool calling, multi-agent, guardrails, prompt & context engineering |
| **Retrieval** | PostgreSQL, ParadeDB, pgvector, BM25, RRF, FalkorDB |
| **Evaluation** | Evals, LangSmith |
| **Messaging** | WhatsApp Business API, Blip, Chatwoot |
| **Models** | Gemini, OpenAI, OpenRouter, XGBoost, SHAP, LIME, DeepLabV3, Moondream |
| **Engineering** | Python, FastAPI, Go, SQL, Redis, Docker, GitHub Actions, Vue.js, Flutter |
