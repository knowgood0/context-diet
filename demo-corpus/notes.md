# Demo Notes

- Onboarding flow has three steps: import markdown, build index, generate pack.
- Workers should return UNKNOWN instead of guessing when a pack lacks a fact.
- The parent agent then sends a targeted refetch pack for only the missing facet.
- Facet packs work better than one broad query for multi-topic tasks.
- Keep the identity kernel small and stable so prompt caching can help.
- Measure billed-equivalent tokens, not just raw tokens, before claiming savings.
