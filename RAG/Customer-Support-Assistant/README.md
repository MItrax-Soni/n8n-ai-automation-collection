# Customer Support Assistant

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A website-aware customer support system that scrapes and indexes entire websites using Crawlbase, stores the content in a Pinecone vector database, and enables users to query the website's information through a Telegram-based RAG chatbot. The system can answer any question about the scraped website with grounded, accurate responses.

---

## Features

- Full website scraping via Crawlbase
- Automated sitemap discovery and internal link crawling
- Pinecone vector database for persistent storage
- Telegram-based customer query interface
- Loop-based comprehensive page indexing

---

## Use Cases

- Businesses providing AI support based on their website content
- SaaS companies building self-service help systems
- Marketing teams creating interactive FAQ bots
- Customer service departments reducing ticket volume

---

## Workflow Overview

The indexing phase begins by scraping the target URL with Crawlbase to extract HTML content, which is then stored in Pinecone. The sitemap HTTP node discovers all internal pages, and a loop node iteratively scrapes and indexes each page. Once fully indexed, users interact with a Telegram chatbot that performs RAG queries against the Pinecone vector store, retrieving relevant page content to generate accurate answers about the website.

---

## Workflow Architecture

```mermaid
flowchart TB
    subgraph Website Indexing
        A[Set Target URL] --> B[Crawlbase Scraper]
        B --> C[Extract HTML]
        C --> D[Pinecone Vector Store]
        A --> E[Get Sitemap]
        E --> F[Loop: Scrape Each Page]
        F --> D
    end
    subgraph Customer Query
        G[Telegram Message] --> H[RAG Agent]
        H --> I[Pinecone Retrieval]
        I --> J[GPT-4o Response]
        J --> K[Telegram Reply]
    end
```

---

## Tech Stack

`n8n` `GPT-4o` `Pinecone` `Crawlbase` `Telegram` `GoHighLevel`

---

## APIs Used

| API | Purpose |
|-----|---------|
| Crawlbase API | Website scraping |
| Pinecone API | Vector storage and retrieval |
| OpenAI GPT-4o API | Response generation |
| Telegram Bot API | User interface |
| GoHighLevel API | SMS notifications (optional) |

---

## Required Credentials

- `Crawlbase API Key`
- `Pinecone API Key`
- `OpenAI API Key`
- `Telegram Bot Token`
- `GoHighLevel API Key (optional)`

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

- `Target website URL`
- `Pinecone index name and namespace`
- `Crawlbase scraping configuration`
- `Telegram bot username`
- `Chunk size settings`

---

## Example Input

```
User (Telegram): What pricing plans do you offer?
```

---

## Example Output

```
📄 Retrieved from: example.com/pricing (indexed 2 days ago)

🤖 We offer three pricing tiers:
• Starter: $29/month — Up to 1,000 contacts
• Professional: $79/month — Up to 10,000 contacts
• Enterprise: Custom pricing — Unlimited contacts

All plans include a 14-day free trial. Visit example.com/pricing
for full feature comparisons.
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add scheduled re-indexing for content freshness
- Implement change detection to only re-index updated pages
- Support multi-website indexing in a single instance
- Add GoHighLevel SMS as an additional query channel
- Build an admin interface for index management

---

## License

This workflow is released under the [MIT License](../../LICENSE).
