# World Cup 2026 Prediction Bot 🌍⚽

An autonomous multi-agent AI system built in [n8n](https://n8n.io/) that predicts World Cup 2026 match outcomes every morning and delivers them straight to Telegram — built for a friends' prediction competition, and later used as the basis of a final project for an Advanced ML/AI course.

## What it does

Every day at 08:00 IL time, the system:
1. Checks which matches are happening in the next 24 hours (football-data.org)
2. Searches the web for fresh news on each matchup — injuries, form, context (Serper)
3. Runs **two separate LLM agents** on that information (Groq / llama-3.3-70b)
4. Sends a formatted prediction briefing to a Telegram group
5. Later, cross-checks predictions against real results

## Architecture

Two agents with distinct, separated responsibilities — a research agent never predicts, and a prediction agent never invents its own facts:

```
football-data.org ──▶ Serper (web search) ──▶ Research Agent (Groq)
                                                      │
                                          research summary (facts only)
                                                      ▼
                        Google Sheets  ──▶  Analyst Agent (Groq)  ──▶  Google Sheets ──▶ Telegram
                     (match history / memory)   (prediction)         (log)
```

| Agent | Role | Constraint |
|---|---|---|
| **Research Agent** | Summarizes injuries, form, and context from live web search results | Explicitly instructed never to predict a score |
| **Analyst Agent** | Produces the final score / winner / confidence prediction | Explicitly instructed to base its answer only on the research summary + historical data it's given |

## Workflows

| File | Trigger | Purpose |
|---|---|---|
| `workflows/subscribe.json` | Telegram `/start` | Registers a user's chat ID for the daily briefing |
| `workflows/daily-briefing.json` | Every day, 08:00 | Core two-agent prediction pipeline |
| `workflows/save-results.json` | Every 3 hours | Saves finished match results, attempts to reconcile them against past predictions |

## Setup

1. Import all three JSON files into your n8n instance.
2. Fill in credentials for: Telegram Bot API, Google Sheets OAuth2, and set your own values for the placeholders below (each workflow file has these as plain string placeholders to replace):
   - `YOUR_GROQ_API_KEY` — [console.groq.com](https://console.groq.com)
   - `YOUR_SERPER_API_KEY` — [serper.dev](https://serper.dev)
   - `YOUR_FOOTBALL_DATA_API_TOKEN` — [football-data.org](https://www.football-data.org)
   - `YOUR_GOOGLE_SHEET_ID` — a Google Sheet with `Sheet1` (results), `Predictions`, and `Subscribers` tabs
   - `YOUR_TELEGRAM_CHAT_ID_*` — chat IDs to receive the daily briefing
3. Activate the workflows.

## Known limitations

This was a course project, not a production system — see the full write-up for details, but in short:
- The automatic result-matching logic in `save-results.json` doesn't reliably reconcile predictions with results in real time (a manual/offline analysis was needed instead).
- The Analyst Agent shows a strong home-team bias — its prediction accuracy is statistically indistinguishable from a naive "always predict the home team wins" baseline.
- LLM output is parsed with regex rather than structured JSON output, which is fragile.

## Stack

n8n · Groq API (Llama 3.3 70B) · Serper API · football-data.org API · Google Sheets · Telegram Bot API
