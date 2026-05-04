# TraceVerse Community

> **Open-source observability and evaluation for AI agents.** Trace what your agent did. Score it on a public leaderboard. Trust it on the bank floor.

[![Discord](https://img.shields.io/badge/Discord-Join-5865F2?logo=discord&logoColor=white)](https://discord.gg/6SVz6VKK)
[![Hugging Face](https://img.shields.io/badge/🤗_HuggingFace-traceverse--community-yellow)](https://huggingface.co/traceverse-community)

---

## What lives here

| Repository | What it gives you |
|---|---|
| [**food-delivery-agents**](https://github.com/traceverse-community/food-delivery-agents) | The binding repo — reference agents, eval runners, framework patterns, and the docs that tie everything together. Pairs with our 3 live MCP servers and 3 SmolTrace eval suites on Hugging Face. |

**More repos coming as we expand to additional domains.**

---

## The stack at a glance

```
                    ┌──────────────────────────────────┐
                    │  GitHub (binding / glue)         │
                    │  food-delivery-agents            │
                    └──────────────────────────────────┘
                              │  uses
            ┌─────────────────┼─────────────────┐
            ▼                 ▼                 ▼
 ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
 │ MCP servers (HF) │ │ Eval datasets HF │ │ OSS libraries    │
 │ • food-delivery  │ │ • food-delivery  │ │ • genai-otel-    │
 │ • instamart      │ │ • instamart      │ │   instrument     │
 │ • dineout        │ │ • dineout        │ │ • SmolTrace      │
 │ 18 tools total   │ │ 311 tasks total  │ │ • TraceMind      │
 └──────────────────┘ └──────────────────┘ └──────────────────┘
```

The runnable artifacts (MCP servers, eval datasets) live on the **[Hugging Face org](https://huggingface.co/traceverse-community)**. This GitHub org is the binding layer — docs, examples, framework patterns, and CI workflows.

---

## Quick start

```bash
git clone https://github.com/traceverse-community/food-delivery-agents
cd food-delivery-agents/examples
pip install -r requirements.txt
python 01_zero_to_traced.py
```

The script calls our public food-delivery MCP server on Hugging Face, every LLM and tool call is traced, you can paste the trace ID into [TraceMind](https://huggingface.co/spaces/MCP-1st-Birthday/TraceMind) to inspect.

---

## Live MCP servers (no API key, no waitlist)

| Surface | Space | Tools | Eval suite |
|---|---|---|---|
| Food delivery | [`food-delivery-mcp`](https://huggingface.co/spaces/traceverse-community/food-delivery-mcp) | 7 | [`food-delivery-evals`](https://huggingface.co/datasets/traceverse-community/food-delivery-evals) (111) |
| Grocery / Instamart | [`instamart-mcp`](https://huggingface.co/spaces/traceverse-community/instamart-mcp) | 6 | [`instamart-evals`](https://huggingface.co/datasets/traceverse-community/instamart-evals) (100) |
| Dineout / Reservations | [`dineout-mcp`](https://huggingface.co/spaces/traceverse-community/dineout-mcp) | 5 | [`dineout-evals`](https://huggingface.co/datasets/traceverse-community/dineout-evals) (100) |

Each Space has an `agents.md` at its root with full tool signatures, example client code (vanilla MCP, smolagents, LangGraph + langchain-mcp-adapters), seeded test data, and gotchas.

### Cross-domain SmolTrace datasets

For evaluation across other domains (general / ops & infra / industry-specific — 41 datasets total), see the **[TraceMind-AI Collection](https://huggingface.co/collections/kshitijthakkar/tracemind-ai)**. Same SmolTrace format as ours.

---

## Powered by

| Project | What it does |
|---|---|
| [**genai-otel-instrument**](https://github.com/Mandark-droid/genai_otel_instrument) | One-line OpenTelemetry instrumentation for any GenAI agent |
| [**SmolTrace**](https://github.com/Mandark-droid/SMOLTRACE) | Public benchmark + leaderboard for agent evals |
| [**TraceMind**](https://huggingface.co/spaces/MCP-1st-Birthday/TraceMind) | Hosted trace viewer — paste an OTLP endpoint, see what your agent did |
| [**TraceMind-mcp-server**](https://huggingface.co/spaces/MCP-1st-Birthday/TraceMind-mcp-server) | An MCP server so your agent can query its own historical traces |

---

## Community

- 💬 **[Discord](https://discord.gg/6SVz6VKK)** — chat, ask questions, share traces.
- 🤗 **[Hugging Face org](https://huggingface.co/traceverse-community)** — Spaces, Datasets, and discussions on each.
- 🐙 **GitHub Discussions** — enabled on every repo here. Open an issue, file a PR, no CLA.

---

## What we believe

1. **Observability is a precondition for serious agent work.** You cannot improve what you cannot see.
2. **Evaluation should be reproducible and public.** Benchmarks that live in private notebooks help no one.
3. **Cost and latency are first-class signals.** Quality without cost discipline is a research demo, not a product.
4. **The toolkit must work the same on localhost as in production.** No magic that only kicks in on day 30.

---

*Need this stack on-premises with RCA, compliance, and multi-year retention? **TraceVerse Enterprise** is the bigger sibling built for regulated environments — same telemetry contract, hardened for the bank floor.*
