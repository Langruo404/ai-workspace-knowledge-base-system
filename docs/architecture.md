# System Architecture

## Scope

The system is a local AI knowledge workspace with five main responsibilities:

1. serve a browser-based workspace;
2. persist sessions, messages, summaries, and configuration;
3. assemble model context;
4. retrieve long-term memory;
5. route model calls through provider-specific adapters.

This public document describes the boundaries without publishing the private frontend or runtime data.

## Component Map

```text
public workspace
      |
      v
Express application
      |
      +--> chat routes ------> chat services ------> provider gateway
      |                              |                     |
      |                              |                     +--> local adapter
      |                              |                     +--> OpenAI-compatible adapter
      |                              |                     +--> native API adapter
      |                              |
      |                              +--> context assembler
      |                              +--> prompt composer
      |                              +--> session storage
      |
      +--> memory routes ----> memory service
      |                              |
      |                              +--> summarizer
      |                              +--> layered context builder
      |                              +--> hybrid recall
      |                              +--> formatter
      |
      +--> profile routes ---> profile services and read models
                                     |
                                     +--> scoped profile metadata
                                     +--> reviewed profile entries

SQLite
  +--> sessions and messages
  +--> structured memories
  +--> FTS5 virtual tables
  +--> vector virtual table
  +--> provider/model metadata
```

## Backend Modules

### Chat module

The chat module coordinates a request without owning every implementation detail. Its responsibilities include:

- resolving session configuration;
- selecting the effective provider and model;
- requesting profile and memory context;
- assembling message history and attachments;
- calling the AI service;
- persisting the user/assistant exchange;
- starting non-blocking post-chat tasks.

HTTP route handlers delegate storage and formatting work to service modules where possible.

### Memory module

The memory module owns:

- structured summary creation;
- persistence of memory records;
- FTS retrieval;
- semantic retrieval;
- RRF fusion;
- source-message lookup;
- M1/M2/M3 context formatting.

Keeping these operations together makes the lifecycle visible:

```text
messages -> summary -> memory record -> embedding -> retrieval -> evidence lookup
```

### Profile module

Profile information is treated as a separate context source from memory. This distinction matters:

- profile data represents selected, relatively stable context;
- memory data represents conversation-derived history;
- session instructions apply only to one workspace session.

The private implementation contains both compatibility storage and newer scoped read models. The public architecture treats them generically as profile metadata and reviewed profile entries.

## Frontend Workspace

The private frontend provides:

- session creation and navigation;
- model selection;
- context and temperature controls;
- attachment handling;
- memory status and manual summarization;
- profile selection and visibility metadata.

The original frontend is excluded from this repository because the first public release focuses on architecture rather than product branding or private UI context.

## Database Boundary

SQLite is the local system of record. Logical groups include:

- sessions and messages;
- memory summaries and source-message references;
- FTS5 indexes;
- vector embeddings;
- provider/model configuration;
- profile metadata.

Runtime database files are not source code and are never part of the public repository.

## Context Assembly

The final model request combines independently produced blocks:

```text
selected profile context
        +
session-specific instruction
        +
M1/M2/M3 memory context
        +
bounded message history
        +
current user input
```

The separation allows memory to be disabled for controlled tests without disabling normal message persistence.

## Provider Boundary

The provider gateway prevents the main chat workflow from depending directly on one vendor payload. It resolves:

- provider;
- model;
- adapter kind;
- transport;
- response parser.

Adapters own provider-specific request and response formats. Application services consume a normalized completion result.

## Evidence Paths

The architecture claims map to these private reference modules:

- database setup: `server/core/bootstrap.js`
- vector infrastructure: `server/core/vectorDb.js`
- model invocation: `server/core/aiService.js`
- chat orchestration: `server/modules/chat/routes/chat.js`
- context assembly: `server/modules/chat/services/contextAssembler.js`
- memory lifecycle: `server/modules/memory/`
- provider abstraction: `server/modules/chat/gateway/`

These paths are evidence references only. Their private source is not distributed here.
