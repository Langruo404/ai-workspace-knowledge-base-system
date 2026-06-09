# Retrieval Pipeline

## Goal

The retrieval pipeline finds historical memory records relevant to the current query. It combines lexical precision with semantic similarity.

## Pipeline

```text
User query
   |
   +--> FTS5 query --------------------+
   |                                   |
   +--> embedding generation           |
            |                          |
            v                          |
       sqlite-vec KNN search ----------+
                                       |
                                       v
                                 RRF rank fusion
                                       |
                                       v
                              top memory record IDs
                                       |
                                       v
                              source evidence lookup
                                       |
                                       v
                              bounded context block
```

## FTS5 Retrieval

Memory fields are indexed in a SQLite FTS5 virtual table. The private reference implementation indexes structured summary fields and uses BM25 ordering.

FTS5 is useful when the query contains:

- exact project names;
- technical identifiers;
- uncommon phrases;
- terminology that embeddings may smooth over.

Synthetic example:

```text
Query: "Project Alpha migration decision"
```

An FTS result can directly match `Project Alpha` and `migration`.

## Embedding Retrieval

The query is sent to a local embedding endpoint. The resulting vector is searched against a `sqlite-vec` virtual table whose row IDs correspond to memory record IDs.

Semantic retrieval helps when wording changes:

```text
Stored memory: "Example User chose to move the prototype to SQLite."
Query:         "Which local database was selected for Project Alpha?"
```

The text may not share every keyword, but its meaning is related.

## RRF Fusion

FTS and vector systems produce scores with different meanings and scales. The pipeline therefore combines ranks rather than attempting to normalize raw scores.

For a result at rank `r`, a simplified RRF contribution is:

```text
score = 1 / (k + r + 1)
```

If a memory appears in both result lists, it receives contributions from both. Results are sorted by the combined score and the top IDs continue to evidence lookup.

## Why RRF

- It is simple and deterministic.
- It avoids fragile cross-system score normalization.
- It rewards candidates supported by both retrieval signals.
- Either retrieval path can still contribute when the other returns no results.

## Failure Handling

The private implementation treats embedding retrieval as optional at request time:

- if embedding generation or vector search fails, FTS can still return candidates;
- if FTS returns no match, semantic candidates can still be used;
- if neither path returns candidates, no long-term block is injected.

## Bounded Retrieval

Candidate and output limits prevent retrieval from consuming the entire context window:

- independent FTS candidate limit;
- independent vector candidate limit;
- small number of RRF winners;
- bounded source messages per selected memory;
- final character budget for the injected block.

## Not a Model Reranker

RRF is a rank-fusion algorithm. The system does not currently call a cross-encoder or language model to rerank retrieved candidates. Model-based reranking remains a possible future extension.

## Reference Evidence

- FTS schema: `server/core/bootstrap.js`
- FTS query and BM25 ordering: `server/modules/memory/storage.js`
- embeddings and vector KNN: `server/core/vectorDb.js`
- RRF and hybrid orchestration: `server/modules/memory/services/recall.js`
