# Example: AI Search Intent Patterns

## Overview

Different query intents produce different AI Visibility signals. Understanding intent patterns helps practitioners design monitoring prompt sets.

## Intent Categories

### Discovery Intent

> "What are the best [category] tools?"

| Signal | Typical Pattern |
|--------|----------------|
| Mentions | High — multiple brands listed |
| Recommendations | Moderate — ranked or curated lists |
| Citations | Low-to-medium |
| Commercial value | High — direct purchase influence |

### Comparison Intent

> "Compare [Brand A] vs [Brand B] for [use case]."

| Signal | Typical Pattern |
|--------|----------------|
| Mentions | High — both brands named |
| Recommendations | High — winner or conditional pick |
| Perception | Detailed — pros/cons for each |
| Commercial value | Very high — decision-stage query |

### Informational Intent

> "What is [concept] and how does it work?"

| Signal | Typical Pattern |
|--------|----------------|
| Mentions | Low — brands mentioned as examples only |
| Citations | High — authoritative sources referenced |
| Recommendations | Low |
| Commercial value | Medium — awareness and authority building |

### Local Intent

> "Best [service] near [location]."

| Signal | Typical Pattern |
|--------|----------------|
| Mentions | High — named local entities |
| Entity data | Address, hours, ratings |
| Citations | Medium — Maps, review sites |
| Commercial value | Very high — immediate action |

## Monitoring Recommendation

Design prompt sets that cover all four intent categories for your industry. Measure visibility signals separately per intent — a brand strong in discovery may be weak in comparison queries.

## Related

- [AI Search — Glossary](https://github.com/spyderbotlabs/ai-visibility-glossary/blob/main/terms/ai-search.md)
- [AI Search Trends 2026](https://github.com/spyderbotlabs/ai-visibility-research/blob/main/trends/ai-search-trends-2026.md)
