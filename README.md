# Daily IT & AI News Automation

An n8n proof of concept by Jeremiah that turns a Hacker News RSS feed into an Indonesian-language briefing and sends it to a WhatsApp test recipient. Each item contains a headline, a short summary, its relevance to developers, and a source link.

## How it works

```mermaid
flowchart LR
    A[Hacker News RSS] --> B[JavaScript filter and deduplication]
    B --> C[Gemini briefing]
    C --> D[WhatsApp Cloud API]
    D --> E[Test recipient]
```

The JavaScript node filters candidate stories using a 24-hour window based on RSS timestamps, deduplicates URLs, and aggregates the feed for Gemini. The prompt targets five to eight relevant items when enough candidates are available, with a focus on AI, software development, Python, ERP, databases, and security.

**Stack** · n8n, JavaScript, RSS, Gemini API, WhatsApp Cloud API, WSL and Node.js

## What the prototype showed

The documented run demonstrated RSS ingestion, article aggregation, briefing generation, and delivery of a seven-item briefing to a WhatsApp test recipient. An 08:00 Jakarta schedule was configured and exercised manually. Automatic delivery on that schedule and direct group delivery remained unverified. Source-publication timestamps still needed validation because RSS timestamps can differ from the original publication date.
