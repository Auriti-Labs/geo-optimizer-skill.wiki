# GEO Scoring Rubric

How the GEO Score (0–100) is computed. Based on the Princeton KDD 2024 research on Generative Engine Optimization, extended with AutoGEO ICLR 2026, Growth Marshal 2026, and SE Ranking 2025 findings.

---

## Score Bands

| Band | Range | Meaning |
|------|-------|---------|
| **Excellent** | 86–100 | Fully optimized for AI citation engines |
| **Good** | 68–85 | Well-optimized, minor gaps remain |
| **Foundation** | 36–67 | Partially visible — key signals missing |
| **Critical** | 0–35 | AI engines cannot reliably discover or cite you |

---

## Categories and Weights (v3.18)

The total score is the sum of all points earned across **8 categories**, capped at 100.

### 1. robots.txt — max 18 pts

| Signal | Points | Condition |
|--------|--------|-----------|
| `robots_found` | 5 | File exists and is reachable |
| `robots_citation_ok` | 13 | All 4 citation bots allowed (OAI-SearchBot, ClaudeBot, Claude-SearchBot, PerplexityBot) |
| `robots_some_allowed` | 10 | At least some AI bots allowed (partial credit — **not cumulative** with `citation_ok`) |

> **Citation bots** are the most critical: OAI-SearchBot, ClaudeBot, Claude-SearchBot, and PerplexityBot drive real-time citations in ChatGPT, Claude, and Perplexity.

### 2. llms.txt — max 18 pts

| Signal | Points | Condition |
|--------|--------|-----------|
| `llms_found` | 5 | `/llms.txt` exists at site root |
| `llms_h1` | 2 | File has a top-level H1 heading |
| `llms_blockquote` | 1 | File has a `>` blockquote description |
| `llms_sections` | 2 | File has H2 content sections |
| `llms_links` | 2 | File contains at least one URL link |
| `llms_depth` | 2 | Word count ≥ 1,000 (substantial index) |
| `llms_depth_high` | 2 | Word count ≥ 5,000 (comprehensive index) |
| `llms_full` | 2 | `llms-full.txt` also exists at site root |

### 3. Schema JSON-LD — max 16 pts

| Signal | Points | Condition |
|--------|--------|-----------|
| `schema_any_valid` | 2 | Any valid JSON-LD schema found in the page |
| `schema_richness` | 3 | Schema contains 5+ relevant attributes (Growth Marshal 2026) |
| `schema_faq` | 3 | `FAQPage` schema present |
| `schema_article` | 3 | `Article` or `BlogPosting` schema present |
| `schema_organization` | 3 | `Organization` schema present |
| `schema_website` | 2 | `WebSite` schema present |

> `schema_sameas` (previously 3 pts) has been migrated to the **Brand & Entity** category as `brand_kg_readiness`.

### 4. Meta Tags — max 14 pts

| Signal | Points | Condition |
|--------|--------|-----------|
| `meta_title` | 5 | `<title>` tag present and non-empty |
| `meta_description` | 2 | `<meta name="description">` present |
| `meta_canonical` | 3 | `<link rel="canonical">` present |
| `meta_og` | 4 | Open Graph tags present (`og:title`, `og:description`) |

### 5. Content Quality — max 12 pts

| Signal | Points | Condition |
|--------|--------|-----------|
| `content_h1` | 2 | Page has at least one `<h1>` heading |
| `content_numbers` | 1 | Page contains statistics (numbers, percentages) |
| `content_links` | 1 | Page contains external citation links |
| `content_word_count` | 2 | Page has ≥ 300 words of substantive content |
| `content_heading_hierarchy` | 2 | Has H2 + H3 headings in correct hierarchy |
| `content_lists_or_tables` | 2 | Contains `<ul>`, `<ol>`, or `<table>` elements |
| `content_front_loading` | 2 | Key information with data in the first 30% of the content |

### 6. Brand & Entity — max 10 pts `🆕 NEW`

| Signal | Points | Condition |
|--------|--------|-----------|
| `brand_entity_coherence` | 3 | Brand name consistent across H1, title, og:title, schema Organization name |
| `brand_kg_readiness` | 3 | `sameAs` links to Knowledge Graph pillars: Wikipedia, Wikidata, LinkedIn, Crunchbase |
| `brand_about_contact` | 2 | Visible `/about` link + Organization schema with address/telephone/contactPoint |
| `brand_geo_identity` | 1 | `hreflang` tags or geo schema (LocalBusiness, address, areaServed) |
| `brand_topic_authority` | 1 | FAQPage depth (3+ questions) or Article with `dateModified` |

> Inspired by SEOZoom GEO Audit comparison. Measures technical proxy signals that correlate with AI brand perception — no LLM API calls required.

### 7. Signals — max 6 pts

| Signal | Points | Condition |
|--------|--------|-----------|
| `signals_lang` | 3 | `<html lang="...">` attribute is set |
| `signals_rss` | 2 | RSS or Atom feed is discoverable |
| `signals_freshness` | 1 | `dateModified` in schema or `Last-Modified` HTTP header present |

### 8. AI Discovery — max 6 pts

Based on the [geo-checklist.dev](https://geo-checklist.dev) emerging standard.

| Signal | Points | Condition |
|--------|--------|-----------|
| `ai_discovery_well_known` | 2 | `/.well-known/ai.txt` is present |
| `ai_discovery_summary` | 2 | `/ai/summary.json` is present and valid |
| `ai_discovery_faq` | 1 | `/ai/faq.json` is present |
| `ai_discovery_service` | 1 | `/ai/service.json` is present |

---

## Informational Checks (no score impact) `🆕 NEW`

These checks provide additional insights but do not affect the GEO score.

| Check | What it detects |
|-------|-----------------|
| **CDN AI Crawler Access** | Tests if CDN (Cloudflare, Akamai, Vercel) blocks GPTBot, ClaudeBot, PerplexityBot |
| **JS Rendering** | Checks if content is accessible without JavaScript. Detects SPA frameworks (React, Vue, Next.js, Astro) |
| **WebMCP Readiness** | Chrome WebMCP support: `registerTool()` API, `toolname`/`tooldescription` attributes, `potentialAction` schema, labeled forms, OpenAPI spec |
| **Negative Signals** | 8 anti-citation signals: CTA overload, popup/modal, thin content, broken links, keyword stuffing, missing author, boilerplate ratio, mixed signals |
| **Prompt Injection Detection** `🆕 v3.19` | 8 manipulation patterns: hidden text (CSS), invisible Unicode, LLM instructions, HTML comment injection, monochrome text, micro-font, data-attr injection, aria-hidden abuse. Severity: clean/suspicious/critical |
| **Trust Stack Score** `🆕 v3.19.1` | 5-layer trust aggregation: Technical (HTTPS, headers), Identity (author, org), Social (sameAs, reviews), Academic (citations, references), Consistency (brand, dates). Grade A-F (0-25) |

---

## Total Points Reference

| Category | Max Points |
|----------|-----------|
| robots.txt | 18 |
| llms.txt | 18 |
| Schema JSON-LD | 16 |
| Meta Tags | 14 |
| Content Quality | 12 |
| Brand & Entity | 10 |
| Signals | 6 |
| AI Discovery | 6 |
| **Total** | **100** |

---

## Changelog

| Version | Change |
|---------|--------|
| v3.18 | 8 categories (added Brand & Entity 10 pts), `schema_sameas` migrated to Brand KG, reduced Schema/Content/Signals weights, added WebMCP Readiness + Negative Signals as informational checks |
| v3.14 | 7 categories (added Signals + AI Discovery), `schema_richness` + `schema_sameas`, graduated llms.txt scoring, content structure checks, bands adjusted |
| v3.0.0 | 5 categories (legacy), `schema_website` 10 pts, `meta_description` 8 pts |
| v1.5.0 | Original weights |
