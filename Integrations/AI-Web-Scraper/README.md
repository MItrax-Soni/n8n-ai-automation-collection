# AI Web Scraper

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A Telegram-triggered web intelligence tool that scrapes any provided URL using Crawlbase, processes the HTML content through chunked AI analysis, and extracts structured business intelligence — including social media profiles, company descriptions, and competitive insights. Results are compiled into a downloadable text file delivered directly through Telegram.

---

## Features

- Telegram-triggered URL scraping
- Crawlbase HTML content extraction
- Content chunking for token limit management
- AI-powered structured data extraction
- Text file output delivered via Telegram

---

## Use Cases

- Sales teams researching prospect company websites
- Competitive intelligence gathering for market analysis
- Marketing teams analyzing competitor web presence
- Business development teams qualifying potential partners

---

## Workflow Overview

A Telegram trigger captures a URL from the user's message. The URL is sent to Crawlbase for full HTML extraction. The HTML content is divided into manageable chunks by a code node to avoid OpenAI token limits. Each chunk is analyzed by AI to extract social media links, company name, description, and other business intelligence. The results are assembled through a format processor, converted into a text file, and delivered to the user via Telegram.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Telegram: URL] --> B[Crawlbase: Fetch HTML]
    B --> C[Code: Chunk Content]
    C --> D[AI: Extract Data]
    D --> E[Format Processor]
    E --> F[Convert to File]
    F --> G[Telegram: Send File]
```

---

## Tech Stack

`n8n` `OpenAI` `Crawlbase` `Telegram`

---

## APIs Used

| API | Purpose |
|-----|---------|
| Crawlbase API | Website HTML extraction |
| OpenAI API | Content analysis and extraction |
| Telegram Bot API | User interaction and file delivery |

---

## Required Credentials

- `Crawlbase API Key`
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

- `Crawlbase API configuration`
- `Content chunk size`
- `Extraction prompt template`
- `Output format preferences`

---

## Example Input

```
User (Telegram): https://competitor-company.com
```

---

## Example Output

```
📄 Web Analysis Report: competitor-company.com

🏢 Company: Competitor Corp
📝 Description: Enterprise SaaS platform for...
📱 Social Media:
   LinkedIn: /company/competitor-corp
   Twitter: @competitorcorp
   Instagram: @competitor.corp
🏷️ Industry: B2B SaaS
📊 Key Products: 3 identified

📎 Full report sent as .txt file
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add PDF report generation option
- Implement competitor comparison across multiple URLs
- Support JavaScript-rendered page scraping
- Add technology stack detection (BuiltWith-style)
- Build historical website change tracking

---

## License

This workflow is released under the [MIT License](../../LICENSE).
