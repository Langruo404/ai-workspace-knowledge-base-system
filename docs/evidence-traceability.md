# Evidence Traceability

## Problem

Conversation summaries are useful for compression, but they are generated interpretations. If a summary becomes detached from its source, later model calls cannot distinguish supported history from summarization error.

The system addresses this by storing `source_msg_ids` with every generated memory.

## Data Relationship

```text
messages
  id: 101  "Project Alpha should use a local database."
  id: 102  "SQLite is sufficient for the first release."
  id: 103  "Record this as the current decision."
       |
       v
memory
  id: 20
  summary: "Example User selected SQLite for Project Alpha."
  source_msg_ids: [101, 102, 103]
       |
       v
vector row
  rowid: 20
```

The vector row ID maps to the memory ID, while `source_msg_ids` maps the memory back to the original messages.

## Recall Flow

1. Hybrid retrieval returns ranked memory IDs.
2. The memory record is loaded from SQLite.
3. `source_msg_ids` is parsed.
4. A bounded subset of source messages is loaded in chronological order.
5. The formatter creates an evidence block for context injection.
6. If source IDs are unavailable, the system can fall back to the summary.

## Why This Matters

### Inspectability

A developer can inspect which original messages supported a selected memory.

### Debugging

When an unexpected memory is injected, the retrieval result and its source messages can be reviewed separately.

### Safer compression

The summary remains a retrieval index and compact representation, not an untraceable replacement for source history.

### Future evaluation

Evidence links make it possible to evaluate:

- whether the correct memory was retrieved;
- whether the summary represents its source batch;
- whether selected evidence supports the generated answer.

## Context Budget

Evidence lookup is bounded. The system does not inject every source message associated with every memory. It limits:

- the number of selected memory records;
- source messages per memory;
- total characters in the long-term memory block.

This preserves traceability without exhausting the model context window.

## Limitations

- Message IDs establish provenance, but they do not prove that the generated summary is correct.
- The current design does not calculate citation-level entailment.
- Editing or deleting source messages requires a clear consistency policy.
- A future public demo should expose retrieval diagnostics without exposing private message content.

## Reference Evidence

- source ID persistence: `server/modules/memory/services/summarizer.js`
- memory schema migration: `server/core/bootstrap.js`
- source message reads: `server/modules/memory/storage.js`
- recall and fallback behavior: `server/modules/memory/services/recall.js`
