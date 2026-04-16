# GEO Logs

Analyze server access logs for AI crawler activity. Identifies which AI bots visit your site, how often, and which pages they prefer.

## Usage

```bash
geo logs --file /var/log/nginx/access.log
geo logs --file access.log --format json
```

## Supported formats

- **Apache/Nginx combined log** — standard `combined` format
- **JSON lines** — CloudFront, Vercel, custom JSON logs (fields: `user_agent`/`userAgent`, `path`/`uri`, `timestamp`/`time`)

## Output

```
🤖 AI CRAWLER REPORT

  File: /var/log/nginx/access.log
  Lines: 12,099 | AI requests: 3,241
  Period: 01/Mar/2026:00:00:00 → 16/Apr/2026:23:59:59

  Bot                         Visits    Pages
  ───────────────────────── ──────── ────────
  GPTBot                       3,241      156
  ClaudeBot                    2,890      142
  PerplexityBot                1,203       98

  📄 Top crawled pages:
    1. /blog/geo-optimization-guide (342 visits — GPTBot, ClaudeBot)
    2. /docs/api-reference (289 visits — GPTBot, PerplexityBot)
    3. / (256 visits — GPTBot, ClaudeBot, PerplexityBot)
```

## Bot detection

Uses the same `AI_BOTS` registry as the audit (27 bots with 3-tier classification). Matching is case-insensitive on User-Agent strings.

## Safety

- **Max lines:** 1,000,000 by default (prevents OOM on huge logs)
- **File access:** validated via `click.Path(exists=True)`

## Python API

```python
from geo_optimizer.core.log_analyzer import analyze_log_file

result = analyze_log_file("/var/log/nginx/access.log")
print(f"AI requests: {result.ai_requests}")
for bot in result.bots:
    print(f"{bot.bot_name}: {bot.visits} visits, {bot.unique_pages} pages")
```
