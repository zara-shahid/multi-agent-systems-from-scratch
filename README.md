<div align="center">

# multi-agent-systems-from-scratch

**Phase 3 of a self-directed AI agents learning journey — Production Agent Systems**

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![LangChain](https://img.shields.io/badge/LangChain-latest-1C3C3C?style=flat-square&logo=langchain&logoColor=white)](https://www.langchain.com/)
[![LangGraph](https://img.shields.io/badge/LangGraph-latest-1C3C3C?style=flat-square)](https://www.langchain.com/langgraph)
[![Groq](https://img.shields.io/badge/Groq-llama--3.3--70b-F55036?style=flat-square)](https://groq.com/)
[![MCP](https://img.shields.io/badge/MCP-Model_Context_Protocol-000000?style=flat-square)](https://modelcontextprotocol.io/)
[![No Paid APIs](https://img.shields.io/badge/Paid_APIs-none-success?style=flat-square)]()

</div>

---

## Overview

This repo covers what it takes to move an agent from "it works in a demo" to "it works in production": orchestration, evaluation, reliability, retrieval quality, and interoperability with other tools and agents.

It follows two earlier repos in the same learning journey:

| Phase | Repo | Focus |
|---|---|---|
| 1 | [`ai-agents-from-scratch`](https://github.com/zara-shahid/ai-agents-from-scratch) | LLM fundamentals, tool calling, embeddings, RAG from scratch |
| 2 | [`langchain-from-scratch`](https://github.com/zara-shahid/langchain-from-scratch) | LCEL, memory, agents, RAG, LangGraph |
| 3 | `multi-agent-systems-from-scratch` (this repo) | Orchestration, evaluation, reliability, retrieval, MCP |

**Stack:** Groq (`llama-3.3-70b-versatile`) · ChromaDB · HuggingFace Embeddings · FastAPI · no paid services

---

## Progress

- [ ] 01 · Supervisor Pattern
- [ ] 02 · Evaluation & Observability
- [ ] 03 · Robust Structured Output
- [ ] 04 · Advanced Retrieval
- [ ] 05 · MCP (Model Context Protocol)

---

## Steps

### 01 · Supervisor Pattern

> Multi-agent orchestration: wrapping specialized sub-agents as tools for a coordinating supervisor, plus human-in-the-loop review for sensitive actions.

| | |
|---|---|
| **Folder** | `01-supervisor-pattern` |
| **Notebook** | `supervisor_pattern.ipynb` |
| **Key concepts** | Three-layer architecture (API tools → sub-agents → supervisor), `create_agent`, tool-wrapped sub-agents, `HumanInTheLoopMiddleware`, `InMemorySaver` |
| **Source** | [LangChain multi-agent docs](https://docs.langchain.com/oss/python/langchain/multi-agent/subagents-personal-assistant) |

### 02 · Evaluation & Observability

> LLM-as-judge evaluation with LangSmith and openevals: building an eval dataset, writing a PASS/FAIL judge, and scoring agent trajectories for tool-call correctness.

| | |
|---|---|
| **Folder** | `02-evaluation-observability` |
| **Notebook** | `llm_as_judge_evaluation.ipynb` |
| **Key concepts** | Offline vs. online evaluation, evaluator types, binary scoring calibration, `openevals`, `agentevals` trajectory checks, human correction loop |
| **Source** | [LangSmith LLM-as-judge docs](https://docs.langchain.com/langsmith/llm-as-judge) · [openevals blog](https://www.langchain.com/blog/evaluating-llms-with-openevals) |

### 03 · Robust Structured Output

> Reliable structured output via native tool-calling validation instead of text parsing, with automatic retry-with-error-feedback.

| | |
|---|---|
| **Folder** | `03-structured-output` |
| **Notebook** | `robust_structured_output.ipynb` |
| **Key concepts** | `ToolStrategy`, retry-with-error-feedback, `max_retries` tuning, `Optional` fields, comparison to Pydantic AI |
| **Source** | [LangChain structured output docs](https://docs.langchain.com/oss/python/langchain/structured-output) |

### 04 · Advanced Retrieval

> Hybrid search combining BM25 keyword matching with dense vector search, plus local reranking, entirely on free/open-source components.

| | |
|---|---|
| **Folder** | `04-advanced-retrieval` |
| **Notebook** | `hybrid_search_reranking.ipynb` |
| **Key concepts** | BM25 vs. dense retrieval complementarity, Reciprocal Rank Fusion, `EnsembleRetriever`, local cross-encoder reranking, chunk tuning against an eval set |
| **Source** | LangChain `EnsembleRetriever` docs (python.langchain.com, retrievers section) |

### 05 · MCP (Model Context Protocol)

> Building a minimal MCP server that exposes tools to any MCP-compatible client.

| | |
|---|---|
| **Folder** | `05-mcp-server` |
| **Notebook** | `mcp_server_basics.ipynb` |
| **Key concepts** | Client-host-server architecture, resources/prompts/tools, `@mcp.tool()`, MCP Inspector testing, MCP vs. A2A |
| **Source** | [modelcontextprotocol.io](https://modelcontextprotocol.io) · [official Python SDK](https://github.com/modelcontextprotocol/python-sdk) |

---

## Repository Structure

```
multi-agent-systems-from-scratch/
├── 01-supervisor-pattern/
│   └── supervisor_pattern.ipynb
├── 02-evaluation-observability/
│   └── llm_as_judge_evaluation.ipynb
├── 03-structured-output/
│   └── robust_structured_output.ipynb
├── 04-advanced-retrieval/
│   └── hybrid_search_reranking.ipynb
├── 05-mcp-server/
│   └── mcp_server_basics.ipynb
└── README.md
```

---

## Notes

- All notebooks use Groq (`llama-3.3-70b-versatile`) in place of OpenAI, matching the standard stack across this learning journey.
- Step 4 uses only free/local components — no Cohere or other paid reranking APIs.
- Step 5's MCP server code is written to run as a standalone `.py` script due to stdio transport; this is called out directly in the relevant notebook cells.
- Steps 1 and 5 tie into the standalone project [API-Forge](https://github.com/zara-shahid/api-forge) where relevant.

---

<div align="center">

Part of a self-directed AI agents curriculum · [Phase 1](https://github.com/zara-shahid/ai-agents-from-scratch) · [Phase 2](https://github.com/zara-shahid/langchain-from-scratch) · Phase 3

</div>
