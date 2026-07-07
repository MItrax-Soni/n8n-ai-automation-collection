# Lead Generation Research Pipeline

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A comprehensive three-part lead generation system that combines conversational AI intake, automated web scraping, and deep prospect research into a unified pipeline. Users interact with a Telegram-based AI agent to specify target criteria, the system scrapes verified leads from Apollo, and then generates detailed HTML research reports for each prospect — complete with company insights, pain points, and automation opportunities.

---

## Features

- Conversational lead criteria collection via Telegram (text and voice)
- Automated Apollo lead scraping with dynamic query construction
- Deep LinkedIn profile and company research via Relevance AI
- Professional HTML report generation with company insights
- Automatic lead deduplication and quality filtering
- Multi-platform campaign distribution (Aimfox + SmartLead)

---

## Use Cases

- Sales teams building targeted prospect lists from natural language queries
- Agencies conducting competitive research on potential clients
- Recruiters sourcing and qualifying candidates at scale
- Business development teams preparing personalized outreach campaigns

---

## Workflow Overview

**Lead Gen Flow (Main Agent):** A Telegram trigger captures user input (text or voice). An AI agent extracts search criteria — locations, business types, job titles — validates formatting, and constructs a structured JSON query. The agent then invokes the Lead Scraping subflow.

**Lead Scraping Flow (Subflow 1):** Receives the search query, constructs a dynamic Apollo search URL, and dispatches it to an Apify actor for scraping. Extracted data (name, email, title, company, phone, LinkedIn URL) is parsed, deduplicated, and stored in Google Sheets. Leads are simultaneously distributed to Aimfox and SmartLead campaigns.

**Lead Research Flow (Subflow 2):** Triggered when a LinkedIn URL is available. Sends the profile to Relevance AI for detailed scraping. Company data is enriched via Perplexity AI and TrustPilot. The system generates HTML summaries covering person profile, company overview, pain points, and consulting opportunities, then emails the compiled report to the internal team via Gmail.

---

## Workflow Architecture

```mermaid
flowchart TB
    subgraph Lead Gen Flow
        A[Telegram Input] --> B[AI Agent]
        B --> C[Extract Criteria]
    end
    subgraph Lead Scraping Flow
        C --> D[Apollo URL Builder]
        D --> E[Apify Scraper]
        E --> F[Deduplicate]
        F --> G[Google Sheets]
        G --> H[SmartLead Campaign]
        G --> I[Aimfox Campaign]
    end
    subgraph Lead Research Flow
        G --> J[Relevance AI]
        J --> K[Company Research]
        K --> L[HTML Report]
        L --> M[Gmail Report]
    end
```

---

## Tech Stack

`n8n` `OpenAI` `DeepSeek` `Telegram` `Apify` `Apollo` `Relevance AI` `Perplexity AI` `Google Sheets` `Gmail` `GoHighLevel` `SmartLead` `Aimfox`

---

## APIs Used

| API | Purpose |
|-----|---------|
| Telegram Bot API | User interaction and voice input |
| Apify API | Apollo lead scraping |
| Relevance AI API | LinkedIn profile data extraction |
| Perplexity AI API | Company research and insights |
| Google Sheets API | Lead storage and management |
| Gmail API | Research report delivery |
| SmartLead API | Email campaign management |
| Aimfox API | LinkedIn outreach campaigns |
| GoHighLevel API | CRM integration |

---

## Required Credentials

- `Telegram Bot Token`
- `OpenAI API Key`
- `Apify API Token`
- `Relevance AI API Key`
- `Google OAuth2`
- `Gmail OAuth2`
- `SmartLead API Key`
- `Aimfox API Key`
- `GoHighLevel API Key`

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

- `Telegram bot username`
- `Apollo scraper actor ID`
- `Google Sheet ID for leads`
- `SmartLead campaign settings`
- `Aimfox campaign ID`
- `Email report recipients`
- `Research prompt templates`

---

## Example Input

```
User (Telegram): Find me CEOs of financial planning companies in Sydney, Australia
```

---

## Example Output

```
🔍 Search criteria confirmed:
   📍 Location: Sydney, Australia
   🏢 Business: Financial Planners
   👤 Title: CEO

📊 Scraping complete: 25 new contacts added
📋 Leads stored in Google Sheets
📧 Research report for 3 LinkedIn profiles sent to team@company.com
🚀 15 leads added to SmartLead campaign
🔗 10 leads synced to Aimfox
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add real-time scraping progress notifications via Telegram
- Implement lead scoring based on company size and engagement signals
- Support additional data sources beyond Apollo (ZoomInfo, Hunter.io)
- Add A/B testing for outreach message templates
- Build a lead pipeline dashboard with conversion tracking

---

## License

This workflow is released under the [MIT License](../../LICENSE).
