# Claude Token Tracker

A local web dashboard for tracking Claude Code token usage, costs, and session history.

## Features

- **Token Usage Overview** — Total input, output, cache read, and cache write tokens across all sessions
- **Cost Estimation** — API-equivalent cost based on Anthropic's published pricing (Opus, Sonnet, Haiku)
- **Cache Savings** — See how much prompt caching saves vs. paying full input rates
- **Daily Breakdown** — Chart of tokens and costs per day with date filtering
- **Model Breakdown** — Usage split across Claude Opus, Sonnet, and Haiku models
- **Session History** — Browse every session with first prompt, token counts, cost, and branch info
- **Session Drill-Down** — Click any session to see per-request token details
- **Project Breakdown** — Usage grouped by project directory
- **Hourly Activity** — Heatmap of when you use Claude Code most (hour of day, day of week)
- **Web Search Tracking** — Counts web search tool usage and its cost
- **Auto-Refresh** — Data refreshes every 30 seconds, or click the refresh button

## Supported Models & Pricing

| Model | Input | Output | Cache Read | Cache Write (5m) |
|-------|-------|--------|------------|-----------------|
| Claude Opus 4.5/4.6 | $5.00/M | $25.00/M | $0.50/M | $6.25/M |
| Claude Sonnet 4/4.5/4.6 | $3.00/M | $15.00/M | $0.30/M | $3.75/M |
| Claude Haiku 4.5 | $1.00/M | $5.00/M | $0.10/M | $1.25/M |
| Claude Haiku 3.5 | $0.80/M | $4.00/M | $0.08/M | $1.00/M |

## Quick Start

```bash
cd claude_token_tracker
python server.py
```

Opens automatically at http://localhost:8050

## Requirements

- Python 3.8+
- No pip dependencies (uses only stdlib)
- Claude Code installed (it reads from `~/.claude/`)

## How It Works

The dashboard reads Claude Code session data from your local `~/.claude/projects/` directory. It parses the JSONL session files that Claude Code writes automatically, extracts token usage from each API request, and computes costs based on Anthropic's published pricing.

**Important**: This tool only reads data from the machine it runs on. It reads your local `~/.claude/` directory — there is no cloud sync, no API key needed, and no data leaves your machine. Each person needs to run it on their own computer to see their own usage.

## What It Reads

- `~/.claude/projects/*/sessions-index.json` — Session metadata (prompts, timestamps, branches)
- `~/.claude/projects/*/*.jsonl` — Raw session transcripts with per-request token usage
- `~/.claude/stats-cache.json` — Referenced for cache path (not required)

All files are read-only. The tracker never writes to or modifies your Claude Code data.

## Architecture

- **server.py** — Python HTTP server (~830 lines, stdlib only) that parses JSONL files and serves a JSON API
- **index.html** — Single-page dashboard (~1050 lines) with Chart.js for visualizations

No build step, no npm, no frameworks. Just `python server.py`.

## API Endpoints

| Endpoint | Description |
|----------|-------------|
| `GET /` | Dashboard HTML |
| `GET /api/overview` | Summary stats (tokens, cost, sessions) |
| `GET /api/daily` | Daily token/cost breakdown |
| `GET /api/models` | Per-model usage stats |
| `GET /api/cache` | Cache efficiency metrics |
| `GET /api/sessions` | All sessions (filterable by `?project=`) |
| `GET /api/session/:id` | Per-request detail for one session |
| `GET /api/projects` | Per-project aggregated stats |
| `GET /api/hourly` | Hourly/day-of-week activity (filterable by `?from=&to=`) |
| `POST /api/refresh` | Force data reload |

## Notes

- Cost estimates are approximations based on published API pricing — Claude Code subscription users pay a flat fee, not per-token
- The tracker uses incremental parsing: only re-reads files that changed since last scan
- Cache hit rate shows what percentage of input tokens were served from Anthropic's prompt cache vs. fresh input
- Session data is parsed in-memory with a 30-second TTL cache
