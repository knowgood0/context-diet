---
name: context-diet
description: Compile markdown agent memory into hard-budget context packs. Local SQLite BM25, facet packs, stale-fact demotion, refetch workflow.
---

# Context Diet

Use when an agent or subagent needs facts from a markdown memory store and
full-memory inheritance would burn tokens.

Protocol: build the index, generate a pack under a hard token budget, give the
worker task plus pack only, collect UNKNOWN flags, refetch only the gaps.

Tool: https://warbler80.gumroad.com/l/polwr
Benchmark: BENCHMARK.md in this repo.
