# AI Market Intelligence

[![Tests](https://github.com/Zing302/ai-market-intel/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/Zing302/ai-market-intel/actions/workflows/tests.yml)

An automated pipeline that runs a multi-agent "finance firm" on 20 tracked stocks, delivering a daily briefing email with structured trade signals, sentiment analysis, and earnings intelligence.

## What It Does

Three times per market day, a four-agent pipeline runs on every tracked symbol and produces structured BUY/HOLD/SELL recommendations. At 5pm ET you receive one email (HTML with a plain-text alternative) built from a typed digest (`reports/schema.py`):

- **Breadth** — up/down count, average % change, best and worst movers
- **Actionable** — signals sorted by conviction band (high → medium → low → untrusted), each with its score, rationale, techniques used, news/sentiment evidence, and any flags
- **Watch** — lower-priority signals, one line each
- **Withheld** — how many signals the manager held back or overrode to HOLD
- **Data health** — per-feed status (prices, news, trends, transcripts, sentiment): row count today and last run time, so a dead feed is visible instead of silently missing

Each signal carries explicit flags (e.g. `news feed stale`, `sentiment unreadable`, `under 22d price history`, `score outside -1..1`, `overridden to HOLD`, `AI capex dollars named`). A signal with no supporting evidence is banded **untrusted** regardless of its score, so it can't appear as high conviction. Signals are marked as reported only after the email sends, so a failed send is retried with the same signals.

## Web Dashboard

A second output surface alongside the daily email. Displays two data sources on one page:

- **AI Pipeline (Postgres)** — approved recommendations, alerts, trends, earnings intel
- **Live Market (yfinance)** — a hybrid watchlist (falls back to the latest `stock_prices`
  row when yfinance is unreachable) with click-to-detail charts, news, and each symbol's
  latest pipeline recommendation

Run it:

```bash
./scripts/run_web.sh         # serves on http://localhost:5001
# or: WEB_PORT=8080 conda run -n market_env python -m web.app
```

## Architecture

Every LLM call in the pipeline goes through a single provider abstraction
(`utils/llm.py::get_provider()`), so the whole recommendation chain, the
transcript summarizer, and the trend detector can run on Anthropic's API or a
local Ollama model without any call-site changes — see
[LLM Provider Configuration](#llm-provider-configuration).

```
Yahoo Finance ──────────────────────────────────────────────► stock_prices
SEC EDGAR ──► transcript_ingester ───────────────────────────► summaries
Google News ──► news_fetcher ──► trend_detector ─────────────► articles · trends
(RSS, 20 tickers)

                    ┌──────────────────────────────────────────────────┐
                    │  Recommendation Pipeline  (3x/day, 20 tickers)   │
                    │                                                   │
                    │  analyst.py ──► researcher.py ──► trader.py      │
                    │  (SMA/RSI)     (fast-tier LLM)   (structured LLM)│
                    │                                        │          │
                    │                                 manager.py        │
                    │                       (guards + smart-tier LLM)   │
                    │                                        │          │
                    │                                recommendations     │
                    └──────────────────────────────────────────────────┘
                                            │
              every fast/smart LLM call above resolves through
                     utils/llm.py :: get_provider()
              ┌──────────────────────────────┴──────────────────────────────┐
              │                                                                │
   AnthropicProvider (default)                                    OllamaProvider
   Haiku (fast) / Sonnet (smart)                                local model (fast/smart)

                    Postgres (stock_prices · summaries · trends · recommendations)
                          │                                        │
         digest.py ──► render_text / render_html        web/ (Flask, :5001)
                   │                                  Postgres intel + live yfinance
         reporter.py ──► Gmail (daily 5pm briefing)
                                                        watchlist — see Web Dashboard
```

## Agents

| Agent | Model | Role |
|---|---|---|
| **Analyst** | Python / `ta` lib | Deterministic SMA(5/20) crossover and RSI(14) signals |
| **Researcher** | LLM, fast tier | Qualitative sentiment across news, social posts, earnings (−1.0 to +1.0) |
| **Trader** | LLM, fast tier + structured output | Schema-enforced BUY/HOLD/SELL with score and rationale |
| **Manager** | Deterministic + LLM, smart tier | Guard checks → smart-tier escalation on high conviction or signal conflict |

"Fast" and "smart" tiers resolve per provider: Anthropic maps them to Haiku
and Sonnet; Ollama maps them to `OLLAMA_MODEL_FAST`/`OLLAMA_MODEL_SMART`
(both can point at the same local model).

### Trading Techniques

Four named signals the trader weighs on every call:

1. **momentum** — SMA(5) vs SMA(20) crossover direction and strength
2. **mean_reversion** — RSI(14) overbought/oversold thresholds
3. **sentiment_momentum** — researcher's 5-category sentiment score vs prior readings
4. **event_driven** — 24h/7d price spikes and news keyword surges

## Automation Schedule

| Job | Schedule (ET) |
|---|---|
| Stock price collector | Every 5 min, weekdays 9am–5pm |
| News fetcher | Every 4 hours, weekdays |
| Trend detector | 15 min after news fetch |
| Recommendation pipeline | 10:00am, 2:00pm, 4:30pm weekdays |
| Daily report email | 5:00pm weekdays |
| DB cleanup | 2:00am weekdays |
| Outcome backfill (7d) | 3:00am weekdays |

## Tracked Symbols

20 symbols across 5 sectors:

| Sector | Symbols |
|---|---|
| Tech | NVDA · AMD · MSFT · GOOGL · META · AMZN · TSM · AVGO |
| Energy | XOM · CVX · OXY |
| Entertainment | DIS · NFLX · WBD |
| Finance | JPM · GS · BAC |
| Healthcare | UNH · JNJ · PFE |

The list is seeded by `setup_db.py` (`TRACKED_SYMBOLS_SEED`). Every symbol has a
Google News RSS feed in `data/news_fetcher.py` (`FEEDS`); a test fails if a
tracked symbol is added without one.

## Tech Stack

- **Python 3.11** — pipeline orchestration
- **PostgreSQL** — prices, articles, recommendations, agent audit log
- **Anthropic Claude API** (default) or **Ollama** (local) — swappable via `utils/llm.py`, see LLM Provider Configuration
- **Flask** — web dashboard (`web/`)
- **yfinance** — real-time stock prices
- **ta** — technical indicators (SMA, RSI)
- **feedparser** — RSS news ingestion
- **psycopg2** — database driver
- **cron** — fully automated, no manual triggers

## LLM Provider Configuration

By default, the pipeline uses Claude via Anthropic's API. You can optionally switch to a local Ollama instance by setting the `LLM_PROVIDER` environment variable.

**Supported providers:**
- `anthropic` (default) — uses Claude via Anthropic API
- `ollama` — uses a local Ollama instance

**Environment variables** (add to `config/.env`):

| Variable | Default | Description |
|---|---|---|
| `LLM_PROVIDER` | `anthropic` | Provider to use (`anthropic` or `ollama`) |
| `OLLAMA_HOST` | `http://localhost:11434` | Ollama server URL (used when `LLM_PROVIDER=ollama`) |
| `OLLAMA_MODEL_FAST` | `qwen3` | Ollama model name for fast calls |
| `OLLAMA_MODEL_SMART` | `qwen3` | Ollama model name for structured calls |

**To use Ollama:**

1. Ensure Ollama is running locally: `ollama serve`
2. Pull the Qwen model: `ollama pull qwen3` (or your preferred model)
3. Add to `config/.env`:
   ```
   LLM_PROVIDER=ollama
   OLLAMA_MODEL_FAST=qwen3
   OLLAMA_MODEL_SMART=qwen3
   ```
4. Run the pipeline as usual

To revert to Anthropic, simply change `LLM_PROVIDER` back to `anthropic` or remove the line (defaults to Anthropic).

## Setup

```bash
git clone https://github.com/Zing302/ai-market-intel
cd ai-market-intel
pip install -r requirements.txt
# Create config/.env and fill in required keys:
# - ANTHROPIC_API_KEY (if using Anthropic provider, the default)
# - LLM_PROVIDER, OLLAMA_HOST, OLLAMA_MODEL_FAST, OLLAMA_MODEL_SMART (if using Ollama)
# - Database credentials, Gmail app password (for email delivery)
# See "LLM Provider Configuration" section above for Ollama setup details.
python setup_db.py          # creates tables and seeds 20 tracked symbols
crontab -e                  # add entries from scripts/cron_additions.txt
```

## Project Structure

```
data/
  agents/            analyst, researcher, trader, manager
  recommendations/   orchestrator (run.py)
  collector.py       stock price collection
  news_fetcher.py    RSS article ingestion
  trend_detector.py  keyword trend detection
  transcript_ingester.py  SEC 8-K summarization
reports/
  schema.py          typed digest: flags, conviction bands, dataclasses
  digest.py          builds the digest from Postgres (incl. feed health)
  render_text.py     plain-text email body
  render_html.py     HTML email body (inline styles, escaped content)
  reporter.py        thin orchestrator: build → render → send → mark reported
web/
  app.py             Flask routes ({success,...} JSON envelopes)
  data_access.py     read-only Postgres queries (dashboard)
  market.py          live yfinance + DB-fallback watchlist
  templates/, static/  dashboard UI (:5001, scripts/run_web.sh)
scripts/
  run_*.sh           cron wrappers for each job
  cleanup_db.py      per-table row retention (2–120 days)
  outcome_backfill.py  7-day recommendation scoring
utils/
  llm.py               provider abstraction (Anthropic default / Ollama)
  anthropic_client.py  retry + token helpers (used by AnthropicProvider)
  symbols.py           DB-backed ticker cache
  circuit_breaker.py   per-source failure isolation
  clock.py             US/Eastern report clock with host-local fallback
  email_sender.py      multipart/alternative (plain text first) Gmail sender
tests/
  unit/              366 tests, all passing
```

## Testing

```bash
conda run -n market_env python -m pytest -q
```

GitHub Actions (`.github/workflows/tests.yml`) runs the full suite on Python 3.12
for every push to `main` and every pull request. Tests mock the database and LLM
calls, so no API keys or Postgres are needed.
