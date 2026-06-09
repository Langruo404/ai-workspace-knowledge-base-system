# Layered Memory Model

## Why Multiple Layers

A single retrieval query cannot represent every kind of useful context. The system separates memory into three layers based on scope and purpose.

```text
M1: current-session continuity
M2: recent cross-session timeline
M3: query-relevant long-term recall
```

The layers are assembled independently and then combined into one bounded memory block.

## M1: Session Continuity

M1 contains the most recent summaries associated with the active session.

Purpose:

- preserve the current line of work;
- bridge gaps when older raw messages have left the active history window;
- keep recent decisions available without running retrieval for every detail.

Synthetic example:

```text
Project Alpha currently uses SQLite.
The next task is to design an import validation step.
```

M1 is session-scoped and ordered by recency.

## M2: Recent Global Timeline

M2 selects recent summaries across sessions and removes duplicates before injection.

Purpose:

- preserve recent workspace continuity;
- surface cross-session work that is likely still active;
- avoid depending entirely on query wording.

M2 excludes records already selected for M1 and deduplicates equivalent summary text.

Synthetic example:

```text
Example Memory: A retrieval benchmark was added yesterday.
Example Memory: Project Alpha documentation was reviewed this week.
```

## M3: Query-Relevant Long-Term Recall

M3 uses hybrid retrieval:

1. run FTS5 search;
2. generate a query embedding;
3. run vector nearest-neighbor search;
4. merge rankings with RRF;
5. select the strongest memory IDs;
6. recover source messages where available.

M3 is relevance-driven rather than purely recent.

## Combined Context

```text
M1 summaries
    +
M2 recent timeline
    +
M3 retrieved evidence
    =
memory context supplied to the prompt composer
```

Each layer has a different failure mode:

- M1 alone may miss older relevant material.
- M2 alone may introduce recent but unrelated context.
- M3 alone may miss continuity when the current query is short or ambiguous.

Using all three provides a practical balance.

## Memory Creation

When enough unsummarized messages accumulate, the summarization service:

1. selects a bounded batch;
2. asks a model for structured JSON;
3. stores the summary and structured fields;
4. records the source message IDs;
5. marks the batch as summarized;
6. asynchronously creates and stores an embedding.

The model output is generated data, so downstream retrieval preserves evidence links rather than treating the summary as an independent source of truth.

## Memory Isolation

The chat workflow supports a memory-disabled mode for controlled testing. In that mode:

- profile and memory context are not injected;
- automatic summary/profile write-back is skipped;
- normal conversation persistence can remain enabled.

This separation makes retrieval behavior easier to compare and debug.

## Reference Evidence

- layer orchestration: `server/modules/memory/services/memoryService.js`
- summary generation: `server/modules/memory/services/summarizer.js`
- retrieval: `server/modules/memory/services/recall.js`
- formatting: `server/modules/memory/services/formatter.js`
- chat integration: `server/modules/chat/routes/chat.js`
