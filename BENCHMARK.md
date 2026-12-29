# Benchmark Notes

## Author corpus, Dec 26, 2026

Corpus: real personal-agent markdown memory, 483 files, about 324k tokens.
Method: 50 questions with gold evidence strings. A method scores when the
context it supplies contains the evidence needed to answer. Token counts are
estimates. This measures evidence recall per token, not final answer quality.

- Full curated memory pinned: 47/50, about 10,198 tokens per call.
- Compiler budget 800, coverage ranking: 48/50, about 843 tokens per call.
- Five-worker fanout simulation: packs plus digests about 88% fewer source
  tokens than five workers inheriting full memory.

Cache note: if a pinned prefix is perfectly prompt-cached and read at 0.1x,
the compiler advantage at budget 800 shrinks to roughly 28% over a 50-call
sequence. Fresh workers, expired cache, edited memory, and many threads move
real workloads toward the raw-token comparison.

## Fresh-worker A/B

Same 10-question brief, source-only instruction, UNKNOWN over guessing.

- Full memory: 10/10, about 10,198 source tokens.
- One broad pack: 8/10, about 2,096 source tokens, no invented answers.
- Facet packs: 7/10 full plus 2 partial, about 2,588 source tokens.

Lesson: use facet packs plus a targeted refetch loop for missing items.
Do not expect one broad pack to cover a broad task perfectly.

## Demo corpus

The bundled demo corpus is a smoke test so commands work immediately.
It is too small for meaningful savings claims. Run the benchmark pattern on
your own memory and questions before trusting any percentage.
