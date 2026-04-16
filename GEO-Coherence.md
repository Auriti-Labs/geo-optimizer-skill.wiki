# GEO Coherence

Cross-page semantic coherence analysis. Detects terminology inconsistencies across site pages that may confuse AI systems.

## Usage

```bash
geo coherence --sitemap https://example.com/sitemap.xml
geo coherence --sitemap https://example.com/sitemap.xml --max-pages 10
geo coherence --sitemap https://example.com/sitemap.xml --format json
```

## What it checks

| Check | Severity | Description |
|-------|----------|-------------|
| Conflicting definitions | High (-10) | Same term defined differently across pages |
| Duplicate titles | Medium (-5) | Pages with identical or near-identical titles (>85% similarity) |
| Mixed language | Medium (-5) | Inconsistent `lang` attributes across pages |

## Output

**Coherence Score:** 100 minus penalties per issue (floor 0).

```
🔍 SEMANTIC COHERENCE ANALYSIS

  Pages analyzed: 15
  Coherence score: 85/100
  Language consistency: 100%

  ⚠️  3 issue(s) found:

  🔴 [HIGH] Term 'Machine Learning' defined differently across 2 pages
     → https://example.com/blog/ml-guide
     → https://example.com/docs/glossary
  🟡 [MEDIUM] Near-duplicate titles (similarity 92%): 'Our Services'
     → https://example.com/services
     → https://example.com/our-services
```

## JSON output

```bash
geo coherence --sitemap https://example.com/sitemap.xml --format json
```

Returns `SemanticCoherenceResult` with `issues[]`, `coherence_score`, `pages_analyzed`, `language_consistency`.

## How it works

1. Fetches sitemap and selects up to 20 pages (configurable via `--max-pages`)
2. Extracts terminology per page: title, H1, definitions, key terms, language
3. Compares across pages for conflicts, duplicates, and language inconsistencies
4. All URLs validated via anti-SSRF (`fetch_url` with DNS pinning)

## Python API

```python
from geo_optimizer.core.site_coherence import run_site_coherence

result = run_site_coherence("https://example.com/sitemap.xml", max_pages=20)
print(result.coherence_score)  # 0-100
for issue in result.issues:
    print(f"[{issue.severity}] {issue.description}")
```
