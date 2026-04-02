# GEO Optimizer Wiki

Welcome to the GEO Optimizer documentation (v3.19) — the open-source toolkit for making websites visible to AI search engines.

**8 scoring categories** (100 pts) + **6 informational checks** + **42 citability methods**.

## Quick Navigation

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Install, first audit, first fix |
| [GEO Audit](GEO-Audit) | Full audit command reference, output formats |
| [GEO Fix](GEO-Fix) | Auto-generate missing files |
| [llms.txt Generator](llms.txt-Generator) | Generate llms.txt from sitemap |
| [Schema Injector](Schema-Injector) | Generate and inject JSON-LD schema |
| [MCP Server](MCP-Server) | Use from Claude, Cursor, Windsurf |
| [CI/CD Integration](CI-CD-Integration) | GitHub Actions, GitLab CI, Jenkins |
| [AI Bots Reference](AI-Bots-Reference) | All 27 AI crawlers with tier classification |
| [GEO Methods](GEO-Methods) | 42 citability methods with measured impact |
| [Scoring Rubric](Scoring-Rubric) | How the 0-100 score is calculated (8 categories) `🆕 v3.18` |
| [AI Context Files](AI-Context-Files) | Use as context in Claude, ChatGPT, Cursor |
| [Troubleshooting](Troubleshooting) | Common issues and solutions |

## What's new in v3.19

- **Trust Stack Score** `🆕` — 5-layer trust signal aggregation (Technical, Identity, Social, Academic, Consistency). Composite grade A-F, trust level low/medium/high/excellent.
- **Prompt Injection Detection** `🆕` — 8 manipulation patterns (hidden text, LLM instructions, HTML comment injection, invisible Unicode, monochrome text, micro-font, data-attr injection, aria-hidden abuse). Based on UC Berkeley EMNLP 2024 research.
- **29 bug fixes** (v3.18.8) — scoring cache, formatter max scores, CSP, FAQPage JSON-LD, HTTP status check, UnicodeDecodeError, DNS pinning performance
- **Brand & Entity Signals** (10 pts) — Knowledge Graph readiness, entity coherence, about/contact signals
- **WebMCP Readiness Check** — Chrome 146+ AI agent compatibility
- **Negative Signals Detection** — 8 anti-citation signals (CTA overload, popups, thin content, keyword stuffing)

## Links

- [PyPI Package](https://pypi.org/project/geo-optimizer-skill/)
- [Live Demo](https://geo-optimizer-web.onrender.com)
- [GitHub Repository](https://github.com/Auriti-Labs/geo-optimizer-skill)
- [Changelog](https://github.com/Auriti-Labs/geo-optimizer-skill/blob/main/CHANGELOG.md)
- [Contributing Guide](https://github.com/Auriti-Labs/geo-optimizer-skill/blob/main/CONTRIBUTING.md)
