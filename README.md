# Automated Competitor Intelligence Digest

An AI-powered automation system that monitors 6 competitor blogs daily, summarises new content using Claude, and delivers a structured weekly briefing by email — with zero manual effort after setup.

---

## Overview

Built to solve a real business problem: sales and product teams spending hours manually checking competitor websites. This system does it automatically — monitoring, summarising, and delivering intel on a schedule.

Two workflows run independently:
- **Daily** — fetches new articles, summarises them with AI, stores to a spreadsheet
- **Weekly (Sunday 9am)** — reads the week's summaries and emails a clean digest

---

## Workflows

### Workflow 1 — Daily Collection
![Daily Collection Workflow](screenshots/workflow-daily-collection.png)

### Workflow 2 — Weekly Digest Sender
![Weekly Digest Sender Workflow](screenshots/workflow-weekly-digest.png)

---

## Architecture

```
WORKFLOW 1 — Daily Collection
──────────────────────────────────────────────────────
Schedule Trigger (08:00 daily)
  → Feed URLs       — outputs 6 competitor RSS URLs
  → RSS Read        — fetches all feeds (continues on error)
  → Clean Articles  — filters last 24hrs, sanitizes text,
                      infers competitor name from article URL
  → Claude Summarise — HTTP POST to Claude Haiku API
  → Extract Summary  — parses response, matches competitor by index
  → Google Sheets   — appends one row per article

WORKFLOW 2 — Weekly Digest Sender
──────────────────────────────────────────────────────
Schedule Trigger (Sunday 09:00)
  → Google Sheets   — reads all rows
  → Format Digest   — filters last 7 days, groups by competitor
  → Gmail           — sends formatted digest email
```

---

## Tech Stack

| Tool | Role | Cost |
|------|------|------|
| n8n (self-hosted) | Workflow orchestration | Free |
| RSS feeds | Content source | Free |
| Claude API — Haiku | Summarisation + categorisation | ~$0.04/month |
| Google Sheets | Article storage | Free |
| Gmail API (OAuth2) | Weekly digest delivery | Free |

---

## Competitors Monitored

| Company | RSS Feed |
|---------|----------|
| OpenAI | https://openai.com/blog/rss.xml |
| Hugging Face | https://huggingface.co/blog/feed.xml |
| Anthropic | https://raw.githubusercontent.com/taobojlen/anthropic-rss-feed/main/anthropic_news_rss.xml |
| Google DeepMind | https://feeds.feedburner.com/blogspot/gJZg |
| LangChain | https://blog.langchain.dev/rss/ |
| Microsoft Research | https://www.microsoft.com/en-us/research/blog/feed/ |

> Note: Mistral, Cohere, Perplexity, and Cursor have no working public RSS feeds as of April 2026.

---

## Claude API Output

Each article is summarised into this structure:

```json
{
  "summary": ["bullet 1", "bullet 2", "bullet 3"],
  "category": "Product | Pricing | Hiring | Other",
  "competitor": "OpenAI"
}
```

Model: `claude-haiku-4-5-20251001`

---

## Google Sheets Schema

Sheet: **Competitor Intelligence**

| Date | Competitor | Category | Bullet 1 | Bullet 2 | Bullet 3 | Link |
|------|-----------|----------|----------|----------|----------|------|

---

## Setup Instructions

### Prerequisites
- [n8n](https://n8n.io) installed locally (`npm install -g n8n`)
- Anthropic API key — [console.anthropic.com](https://console.anthropic.com)
- Google Cloud project with these APIs enabled:
  - Google Sheets API
  - Google Drive API
  - Gmail API
- OAuth2 credentials (Client ID + Secret) from Google Cloud Console

### Running Locally

```bash
n8n start
# Open http://localhost:5678
```

### Importing Workflows
1. Open n8n dashboard
2. Click **Add Workflow → Import**
3. Import both JSON files from `n8n-workflows/`
4. Add your credentials inside n8n (Anthropic API key, Google OAuth)
5. Update the Google Sheets document ID in both workflows
6. Publish both workflows

---

## Project Structure

```
Automation_1/
├── n8n-workflows/
│   ├── Automated Competitor Intelligence Digest.json
│   └── Weekly Digest Sender.json
├── screenshots/
│   ├── workflow-daily-collection.png
│   └── workflow-weekly-digest.png
└── README.md
```

---

## Deployment

This project runs in production on Oracle Cloud Free Tier:

- **Server:** ARM VM (Ubuntu 22.04) — permanently free, always on
- **Process manager:** PM2 — keeps n8n running and auto-restarts on server reboot
- **Result:** Scheduled workflows fire daily and weekly with no PC required

---

## About This Project

One of the series of AI automation projects built to demonstrate real-world workflow automation skills using n8n, LLM APIs, and cloud integrations.

**Skills demonstrated:** n8n workflow design, REST API integration, RSS data pipelines, OAuth2 authentication, LLM prompt engineering, Google Sheets automation, scheduled delivery systems.