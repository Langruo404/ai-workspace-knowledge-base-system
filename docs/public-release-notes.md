# Public Release Notes

## Release Strategy

This repository uses a docs-first release strategy. It was created as a new public repository rather than publishing or rewriting the private application's Git history.

The goal is to present the engineering work accurately while preserving strict boundaries around private runtime data and product context.

## Included

- architecture descriptions;
- retrieval and memory design;
- implementation-status boundaries;
- abstracted private module paths as evidence;
- synthetic examples using Project Alpha, Example User, and Example Memory;
- roadmap items for a future minimal public demo.

## Excluded

- the original private source repository;
- original commits, branches, authorship metadata, and Git history;
- environment files and credentials;
- SQLite databases and vector tables containing runtime records;
- uploaded files, logs, backups, exports, and generated artifacts;
- real conversations, profiles, summaries, and memory records;
- original frontend branding and private UI text;
- private provider endpoints or external service addresses.

## Why Not Rewrite the Original History

Removing sensitive files from the latest commit is not enough. Earlier commits can retain:

- deleted data;
- previous configuration;
- private terminology;
- old UI content;
- local paths;
- historical exports.

A clean repository makes the public boundary explicit and auditable.

## Claim Policy

The documentation distinguishes three categories:

### Implemented in the private reference application

- SQLite FTS5 retrieval;
- embedding generation and `sqlite-vec` search;
- RRF hybrid fusion;
- M1/M2/M3 memory assembly;
- structured summaries;
- evidence lookup through `source_msg_ids`;
- provider gateway and adapters.

### Prototype or architecture exploration

- provider-neutral tool registry;
- argument and policy validation;
- confirmation, timeout, and audit lifecycle.

### Not implemented as a completed capability

- independent model-based reranking;
- production MCP server;
- external MCP integration;
- complete business tool-calling loop;
- production multi-user deployment.

## Synthetic Data Policy

Documentation examples use only synthetic names:

- Project Alpha;
- Example User;
- Example Memory;
- example model and provider identifiers.

No example is copied from a real conversation, profile, memory record, or uploaded file.

## Future Source Release

A later release may include a small runnable demo, but it should be developed specifically for public use with:

- synthetic seed data;
- documented environment placeholders;
- no inherited Git history;
- automated tests;
- a reviewed dependency and license inventory;
- privacy-oriented logging defaults;
- a reproducible local setup.

Until those requirements are met, this repository remains intentionally docs-first.
