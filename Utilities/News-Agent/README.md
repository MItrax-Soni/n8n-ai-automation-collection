# News Aggregation Agent

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A topic-based news aggregation bot that delivers the top 5 latest articles on user-specified topics through Telegram. The agent uses RSS feeds for content sourcing, keyword-based routing for topic classification, and AI-powered summarization to provide concise, actionable news digests on demand.

---

## Features

- Telegram-triggered news requests
- Topic-based RSS feed routing (tech, photo, local, etc.)
- Top 5 article selection per topic
- AI-powered article summarization
- Instant response acknowledgment while processing

---

## Use Cases

- Professionals staying current on industry news
- Teams receiving curated news briefings via chat
- Researchers monitoring specific topic areas
- Content creators sourcing trending topics for inspiration

---

## Workflow Overview

The workflow triggers on Telegram messages. An AI agent immediately sends an acknowledgment message ("Getting your feed..."). The message is analyzed by a conditional node to identify the requested topic (tech, photography, local news, etc.), routing to the appropriate RSS feed. The feed is fetched, limited to the top 5 articles, and each article is summarized by OpenAI. The compiled digest is delivered to the user via Telegram.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Telegram Message] --> B[AI: Acknowledge]
    A --> C{Topic Detection}
    C -->|Tech| D[Tech RSS Feed]
    C -->|Photo| E[Photo RSS Feed]
    C -->|Local| F[Local RSS Feed]
    D --> G[Limit to Top 5]
    E --> G
    F --> G
    G --> H[AI Summarize]
    H --> I[Telegram: Send Digest]
```

---

## Tech Stack

`n8n` `OpenAI` `Telegram` `RSS Feeds`

---

## APIs Used

| API | Purpose |
|-----|---------|
| RSS Feeds | News content sourcing |
| OpenAI API | Article summarization |
| Telegram Bot API | User interaction |

---

## Required Credentials

- `OpenAI API Key`
- `Telegram Bot Token`

---

## Installation

1. Download the `workflow.json` file from this directory
2. Open your n8n instance
3. Navigate to **Workflows** → **Import from File**
4. Select the downloaded JSON file
5. Configure the required credentials (see below)
6. Activate the workflow

---

## Configuration

Before running this workflow, update the following variables:

- `RSS feed URLs per topic`
- `Topic keyword mappings`
- `Number of articles (default: 5)`
- `Summarization length preferences`

---

## Example Input

```
User (Telegram): Give me the latest tech news
```

---

## Example Output

```
⏳ Getting your tech feed...

📰 Top 5 Tech News:

1️⃣ "OpenAI Launches GPT-5 with Enhanced Reasoning"
   Summary: OpenAI released GPT-5 featuring improved...

2️⃣ "Apple Announces AI-First MacOS Update"
   Summary: Apple's latest macOS integrates...

...

5️⃣ "EU Finalizes AI Act Implementation Rules"
   Summary: The European Union has published...
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add more topic categories with custom RSS feeds
- Implement scheduled daily news digests
- Support news filtering by relevance score
- Add source credibility scoring
- Build a personal news preference learning system

---

## License

This workflow is released under the [MIT License](../../LICENSE).
