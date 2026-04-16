# GEO Optimizer Wiki

Welcome to the GEO Optimizer documentation (v4.7.0) — the open-source toolkit for making websites visible to AI search engines.

**8 scoring categories** (100 pts) + **8 informational checks** + **47 citability methods** + **1309 tests**.

## Quick Navigation

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Install, first audit, first fix |
| [GEO Audit](GEO-Audit) | Full audit command reference, output formats |
| [GEO Fix](GEO-Fix) | Auto-generate missing files |
| [GEO Coherence](GEO-Coherence) | Cross-page semantic coherence analysis `🆕 v4.7` |
| [GEO Logs](GEO-Logs) | AI crawler log analysis `🆕 v4.7` |
| [llms.txt Generator](llms.txt-Generator) | Generate llms.txt from sitemap |
| [Schema Injector](Schema-Injector) | Generate and inject JSON-LD schema |
| [MCP Server](MCP-Server) | Use from Claude, Cursor, Windsurf — 12 tools |
| [CI/CD Integration](CI-CD-Integration) | GitHub Actions, GitLab CI, Jenkins |
| [AI Bots Reference](AI-Bots-Reference) | All 27 AI crawlers with tier classification |
| [GEO Methods](GEO-Methods) | 47 citability methods with measured impact |
| [Scoring Rubric](Scoring-Rubric) | How the 0-100 score is calculated (8 categories) |
| [RAG & Citation Intelligence](RAG-Citation-Intelligence) | RAG chunking, embedding proximity, citation monitoring `🆕 v4.7` |
| [AI Context Files](AI-Context-Files) | Use as context in Claude, ChatGPT, Cursor |
| [Troubleshooting](Troubleshooting) | Common issues and solutions |

## What's new in v4.7.0

### RAG Intelligence (v4.1 milestone)
- **RAG Chunk Analyzer** `🆕` — analyzes content segmentation for RAG retrieval (optimal 100–150 words/section, definition openings, heading boundaries, anchor sentences). Score 0–100.
- **Embedding Proximity Score** `🆕` — optional sentence-transformers integration simulating RAG retrieval via cosine similarity. `pip install geo-optimizer-skill[embedding]`
- **Semantic Coherence** `🆕` — cross-page terminology consistency via `geo coherence --sitemap URL`. Detects conflicting definitions, duplicate titles, mixed languages.

### Citation Monitoring (v4.2 milestone)
- **Content Decay Predictor** `🆕` — detects temporal, statistical, version, event, and price decay patterns. Evergreen score 0–100.
- **Server Log Analyzer** `🆕` — `geo logs --file access.log` parses Apache/Nginx/JSON logs for AI crawler activity.
- **Multi-Platform Citation Profile** `🆕` — per-platform readiness scores for ChatGPT, Perplexity, Google AI.
- **LLM Client Infrastructure** `🆕` — provider-agnostic LLM queries (OpenAI, Anthropic, Groq). `pip install geo-optimizer-skill[llm]`
- **Brand Sentiment Analysis** `🆕` — keyword sentiment on LLM responses (-100 to +100).
- **Citation Attribution Chain** `🆕` — faithfulness analysis of LLM reformulations.
- **Multi-Turn Persistence** `🆕` — tracks brand mentions across multi-turn conversations.
- **Cross-Platform Citation Map** `🆕` — multi-provider citation aggregation.
- **Prompt Library** `🆕` — intent-based prompt library with batch execution.

### Performance & Security (v4.6.1)
- **Audit Performance Budget** — `audit_duration_ms` tracking, 10s budget with warning.
- **Security Hardening** — path traversal fix, error disclosure fix, CORS warning, skill loader containment.

## Links

- [PyPI Package](https://pypi.org/project/geo-optimizer-skill/)
- [Live Demo](https://geo-optimizer-web.onrender.com)
- [GitHub Repository](https://github.com/Auriti-Labs/geo-optimizer-skill)
- [Changelog](https://github.com/Auriti-Labs/geo-optimizer-skill/blob/main/CHANGELOG.md)
- [Contributing Guide](https://github.com/Auriti-Labs/geo-optimizer-skill/blob/main/CONTRIBUTING.md)
