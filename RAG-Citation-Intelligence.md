# RAG & Citation Intelligence

GEO Optimizer v4.7 adds deep analysis for RAG retrieval readiness and AI citation monitoring.

## RAG Intelligence (built into every audit)

### RAG Chunk Analyzer (#353)

Analyzes content segmentation for RAG chunking. Appears as **section 13** in audit output.

| Metric | What it measures |
|--------|-----------------|
| Sections in range | Sections with 100–150 words (optimal for 4.7× citation rate) |
| Definition opening | "X is ..." pattern in first 150 characters |
| Heading boundaries | Ratio of sections delimited by headings |
| Anchor sentences | Self-contained, citable factual statements |
| Chunk readiness score | Composite 0–100 |

### Embedding Proximity Score (#354)

Optional module that simulates RAG retrieval using sentence-transformers.

```bash
pip install geo-optimizer-skill[embedding]
```

Computes cosine similarity between page chunks and 5 representative queries. Gracefully skips when not installed.

### Content Decay Predictor (#383)

Detects content that will become stale. Appears as **section 15** in audit output.

| Pattern | Example | Estimated stale |
|---------|---------|----------------|
| Temporal | "In 2024, ..." | ~365 days |
| Statistical | "42% of users..." | ~540 days |
| Version | "Python 3.11" | ~365 days |
| Event | "recently launched" | ~180 days |
| Price | "$99/month" | ~180 days |

### Multi-Platform Citation Profile (#228)

Per-platform readiness scores. Appears as **section 16** in audit output.

| Platform | Key factors |
|----------|------------|
| ChatGPT | GPTBot access, FAQ schema, llms.txt, entity clarity |
| Perplexity | Source diversity, citation density, freshness, RSS |
| Google AI | Schema richness, meta tags, Open Graph, sameAs authority |

---

## Citation Monitoring (requires LLM API key)

These features require an LLM API key. Install with:

```bash
pip install geo-optimizer-skill[llm]
```

Configure via environment variables:

```bash
export OPENAI_API_KEY=sk-...      # auto-detected
# or
export ANTHROPIC_API_KEY=ant-...  # auto-detected
# or
export GEO_LLM_PROVIDER=groq
export GEO_LLM_API_KEY=gsk-...
```

### Brand Sentiment Analysis (#378)

```python
from geo_optimizer.core.audit_sentiment import audit_brand_sentiment

result = audit_brand_sentiment("YourBrand", use_case="SEO optimization")
print(f"Score: {result.overall_score}")  # -100 to +100
print(f"Sentiment: {result.sentiment}")  # positive/neutral/negative
```

### Citation Attribution Chain (#375)

Compares LLM response with source content to measure faithfulness.

```python
from geo_optimizer.core.audit_attribution import audit_citation_attribution

result = audit_citation_attribution(page_text, "your topic")
print(f"Faithfulness: {result.faithfulness_score:.0%}")
```

### Multi-Turn Persistence (#376)

Tracks brand mentions across a multi-turn conversation.

```python
from geo_optimizer.core.audit_persistence import audit_multi_turn_persistence

result = audit_multi_turn_persistence("YourBrand", topic="SEO tools")
print(f"Persistence: {result.persistence_score}%")
print(f"Last mentioned: turn {result.last_mentioned_turn}/{result.total_turns}")
```

### Cross-Platform Citation Map (#356)

Queries multiple providers with the same prompts.

```python
from geo_optimizer.core.audit_citation_map import audit_citation_map

result = audit_citation_map("YourBrand", providers=[("openai", key1), ("anthropic", key2)])
print(f"Visibility: {result.overall_visibility:.0%}")
```

### Prompt Library (#379)

Intent-based prompt library with batch execution.

```python
from geo_optimizer.core.prompt_library import run_prompt_library

result = run_prompt_library("YourBrand", topic="SEO tools")
print(f"Mention rate: {result.mention_rate:.0%}")
for r in result.results:
    print(f"  [{r.intent}] mentioned={r.brand_mentioned}")
```

Built-in intents: discovery, comparison, recommendation, alternative, how_to.
