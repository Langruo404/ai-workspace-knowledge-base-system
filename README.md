# AI Workspace Knowledge Base System

A docs-first public case study of a local AI knowledge workspace built around SQLite FTS5, embeddings with `sqlite-vec`, Reciprocal Rank Fusion (RRF), layered long-term memory, and evidence-backed context assembly.

> Public release status: architecture documentation only. The private application, runtime data, user content, and original Git history are intentionally excluded.

## Overview

This project documents the architecture of a local AI workspace that combines:

- conversational sessions and configurable context;
- structured memory summaries;
- lexical retrieval with SQLite FTS5;
- semantic retrieval with embeddings stored through `sqlite-vec`;
- RRF-based hybrid retrieval;
- traceability from summaries back to source messages;
- provider adapters for local and cloud model APIs.

The system is designed as an engineering case study in retrieval, memory boundaries, provider abstraction, and maintainable AI application architecture.

## Motivation

Long-running AI workspaces need more than a large chat history. They need mechanisms to:

1. compress older conversations without losing important context;
2. retrieve relevant history by both exact terms and semantic similarity;
3. distinguish recent session context from global and long-term memory;
4. preserve links from generated summaries to their original evidence;
5. support multiple model providers without coupling application logic to one API.

This repository explains how those requirements were translated into system boundaries and retrieval pipelines.

## Core Features

The private reference implementation includes:

- SQLite-backed sessions, messages, memories, profiles, providers, and models;
- SQLite FTS5 indexes for lexical memory search;
- embedding generation through a local embedding endpoint;
- vector storage and nearest-neighbor search with `sqlite-vec`;
- RRF fusion of FTS and vector result rankings;
- M1/M2/M3 layered memory assembly;
- structured conversation summarization;
- `source_msg_ids` links from summaries to original messages;
- local, OpenAI-compatible, and native model provider adapters;
- a browser-based workspace for sessions, model selection, memory status, and profile metadata.

## System Architecture

```text
Browser Workspace
       |
       v
Express Routes
       |
       +--------------------+
       |                    |
       v                    v
Chat Services          Memory Services
       |                    |
       |              +-----+------------------+
       |              |                        |
       v              v                        v
Provider Gateway   Summary Pipeline       Retrieval Pipeline
       |              |                  FTS5 + Embedding
       v              v                        |
Model Adapters     SQLite Memories              v
                                           RRF Fusion
                                                |
                                                v
                                      Source Message Recall
```

The architecture separates HTTP handlers, orchestration services, storage access, retrieval, formatting, and provider-specific transport logic. See [System Architecture](docs/architecture.md).

## Hybrid Retrieval: FTS5 + Embedding + RRF

The retrieval pipeline uses two complementary signals:

- **FTS5** captures exact words, identifiers, and domain-specific phrases.
- **Embedding retrieval** captures semantic similarity when wording differs.

Each retrieval path returns a ranked candidate list. RRF combines ranks without requiring the raw scores from different retrieval systems to be directly comparable.

```text
Query
  +--> SQLite FTS5 search --------+
  |                               |
  +--> Embed query --> vector KNN +--> RRF --> top memory summaries
```

This is rank fusion, not an independent model-based reranker. See [Retrieval Pipeline](docs/retrieval-pipeline.md).

## Layered Memory Model: M1 / M2 / M3

The memory context is assembled from three layers:

- **M1: Session continuity** - recent summaries from the active session.
- **M2: Recent global timeline** - deduplicated recent summaries across sessions.
- **M3: Query-relevant long-term recall** - hybrid retrieval followed by source evidence lookup.

This structure balances continuity, recency, and relevance. See [Memory Layers](docs/memory-layers.md).

## Evidence-backed Recall with `source_msg_ids`

Each generated memory summary stores the IDs of the messages used to create it. When a summary is retrieved, the system can:

1. identify the selected memory record;
2. parse its `source_msg_ids`;
3. load the corresponding original messages;
4. inject bounded source excerpts into the final context.

Example with synthetic data:

```json
{
  "summary": "Example User selected SQLite for Project Alpha.",
  "source_msg_ids": [101, 102, 103]
}
```

This design makes compressed memory inspectable and reduces the risk of treating a generated summary as unsupported fact. See [Evidence Traceability](docs/evidence-traceability.md).

## Provider Gateway / Adapter Design

Application orchestration calls a provider-neutral gateway. Adapters translate the request and response formats for:

- a local model endpoint;
- an OpenAI-compatible chat-completions endpoint;
- a native model API with a distinct payload format.

Provider selection, request construction, transport, and response parsing are kept outside the main chat route. See [Provider Adapter Design](docs/provider-adapter.md).

## Tool Registry / Runtime Prototype

The reference project contains a provider-agnostic tool runtime prototype covering:

- tool definition registration;
- JSON-schema-like argument validation;
- provider/model/mode exposure policies;
- risk levels and confirmation requirements;
- execution timeouts;
- bounded audit metadata;
- separation between tool definitions and executors.

This is an architecture exploration. It is **not** a production MCP server, is not connected to an external MCP service, and does not represent a complete model-to-business-tool execution loop. See [Tool Runtime Prototype](docs/tool-runtime-prototype.md).

## Implemented vs. Not Implemented

| Capability | Status |
|---|---|
| SQLite FTS5 memory retrieval | Implemented in the private reference application |
| Embedding generation and `sqlite-vec` search | Implemented |
| FTS + vector hybrid retrieval with RRF | Implemented |
| M1/M2/M3 memory assembly | Implemented |
| Structured session summaries | Implemented |
| Evidence lookup through `source_msg_ids` | Implemented |
| Local and cloud provider adapters | Implemented |
| Browser workspace | Implemented privately; not included in this docs-first release |
| Independent model reranker | Not implemented |
| Production MCP server | Not implemented |
| External MCP integration | Not implemented |
| Complete business tool-calling loop | Not implemented |
| Production deployment and multi-user authorization | Not implemented |

## Privacy & Public Release Notes

This public repository was created as a clean, docs-first release. It does not contain:

- the original private repository or its Git history;
- environment files, API credentials, or provider secrets;
- databases, uploads, logs, backups, or generated runtime data;
- real conversations, user profiles, memory records, or private UI content;
- the original branded frontend.

All examples use synthetic entities such as **Project Alpha**, **Example User**, and **Example Memory**. See [Public Release Notes](docs/public-release-notes.md).

## Roadmap

- Publish a minimal runnable retrieval demo using synthetic data.
- Add automated tests for RRF, memory deduplication, and evidence lookup.
- Define migration-safe schemas for the public demo.
- Add retrieval evaluation with a small synthetic benchmark.
- Add observability for candidate counts, selected memory IDs, and context budgets.
- Explore model-based reranking as a separate optional stage.
- Explore MCP interoperability without representing the current prototype as a server.

## What I Learned

- Retrieval methods solve different failure modes; lexical and semantic search work better together.
- Rank fusion is a practical way to combine heterogeneous retrieval systems.
- Long-term memory needs explicit scope, recency, relevance, and write policies.
- Summaries should retain evidence links instead of becoming detached generated facts.
- Provider-specific API details should stay behind stable application interfaces.
- Public release engineering requires separating source architecture from private runtime data and product context.

## Reference Implementation Evidence

The claims in this case study were validated against these abstracted module paths in the private reference project:

- `server/core/bootstrap.js`
- `server/core/vectorDb.js`
- `server/core/aiService.js`
- `server/modules/memory/storage.js`
- `server/modules/memory/services/recall.js`
- `server/modules/memory/services/memoryService.js`
- `server/modules/memory/services/summarizer.js`
- `server/modules/chat/gateway/`
- `server/modules/chat/tools/`

Only paths and architectural responsibilities are referenced; private source and runtime content are not included.
