# Context Diet

Stop your AI agent rereading its whole memory every turn.

Context Diet is a local context compiler for markdown agent memory. It indexes
your memory files into SQLite and builds a small, hard-budget context pack for
each task: BM25 plus TF-IDF ranking, coverage-aware selection, duplicate
removal, facet packs for multi-topic tasks, stale-fact demotion, and a refetch
workflow for facts the pack missed. Python standard library only. No API key,
no cloud, no embeddings bill.

## Measured, not claimed

On the author's real agent memory (483 files, about 324k estimated tokens):

- 50-question evidence benchmark: an 800-token pack scored 48/50, pinning the
  full curated memory file scored 47/50 at about 10,198 tokens per call.
  About 92% fewer raw source tokens.
- Five-worker fanout simulation: about 88% fewer source tokens than every
  worker inheriting full memory, zero duplicate chunks across workers.
- Fresh-worker brief: full memory 10/10 at about 10,198 source tokens; one
  pack 8/10 at about 2,096 tokens, no invented answers, misses flagged as
  UNKNOWN for targeted refetch.

Honest caveats: prompt caching shrinks the saving when a pinned prefix stays
stable. Retrieval can rank stale facts; date your facts and mark superseded
ones. Broad multi-topic tasks need facet packs plus refetch, not one pack.

Full method and numbers: BENCHMARK.md. Demo corpus and a real sample pack
output are in this repo.

## Free estimator

`estimator.html` in this repo is a free, self-contained page that estimates
how many tokens your agent rereads from memory each day versus a hard-budget
pack. Download it and open it in a browser: it runs entirely on your device,
with no tracking and no uploads. Defaults are the measured setup above.

## Get the tool

Early access, $4.99: https://warbler80.gumroad.com/l/polwr

You get the Python tool, demo corpus, install guide, benchmark notes, agent
usage protocol, and a license for personal and internal business use.
Requires Python 3.11+ and markdown memory files.

## Agent protocol

1. Rebuild the index after major memory edits.
2. Generate a task pack with a hard token budget.
3. Give the worker the task plus the pack only, not full memory.
4. Worker returns a short digest and flags missing facts as UNKNOWN.
5. Parent sends a targeted refetch pack for the gaps only.
