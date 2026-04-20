# Upwork Leads

## Overview

A scheduled Upwork job lead generation pipeline. It scrapes Upwork job listings, uses an AI agent with Tavily to find company domains, enriches organizations through Apollo, searches for operations and finance decision-makers (excluding CTOs), verifies emails via Reoon, and saves qualified leads to a Google Sheet. It limits to 3 leads per domain to avoid over-targeting a single company.

## How It Works

```
Schedule Trigger -> Scrape Upwork jobs -> AI Agent find domains -> Apollo Org Enrichment -> Build Apollo People Search (Ops + Finance) -> Enrich contacts -> Limit 3 per domain -> Reoon email verification -> Save to Google Sheet
```

## Integrations

- **OpenAI** - Domain research via AI agent
- **Tavily** - Web search
- **Apollo** - Organization enrichment and people search
- **Reoon** - Email verification
- **Google Sheets** - Lead storage

## Setup

1. Import `Upwork_Leads.json` into your n8n instance.
2. Configure all credentials.
3. Activate for scheduled execution.
