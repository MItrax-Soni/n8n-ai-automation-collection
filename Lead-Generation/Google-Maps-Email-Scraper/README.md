# Google Maps Email Scraper

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

An advanced email extraction pipeline that combines Google Maps business scraping with deep website crawling to discover email addresses that aren't publicly listed on Google Maps profiles. The workflow scrapes business websites from Maps results, parses HTML source code for email patterns, deduplicates findings, and stores verified contacts in organized Google Sheets.

---

## Features

- Multi-layer email extraction (Maps + website crawling)
- HTML source code parsing for hidden email patterns
- Automated URL normalization and formatting
- Duplicate removal across multiple data sources
- Batch processing with rate limiting

---

## Use Cases

- Email marketing teams building verified contact lists
- B2B sales teams sourcing decision-maker emails
- Marketing agencies collecting leads for client campaigns
- Local businesses identifying partnership opportunities

---

## Workflow Overview

The workflow begins with a Google Sheets trigger that detects new entries containing business categories and locations. An Apify scraper collects business data from Google Maps, including website URLs. Each URL is normalized, fetched via HTTP to obtain the page source code, and parsed through a code node that extracts email addresses using pattern matching. The results are filtered, deduplicated, and stored in a dedicated output sheet.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Google Sheets Trigger] --> B[Apify Maps Scraper]
    B --> C[Extract Website URLs]
    C --> D[HTTP: Fetch Page Source]
    D --> E[Code: Parse Emails]
    E --> F[Filter + Deduplicate]
    F --> G[Google Sheets Output]
```

---

## Tech Stack

`n8n` `Apify` `Google Sheets`

---

## APIs Used

| API | Purpose |
|-----|---------|
| Apify API | Google Maps business scraping |
| Google Sheets API | Input/output data management |

---

## Required Credentials

- `Apify API Token`
- `Google Sheets OAuth2`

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

- `Input sheet ID and tab name`
- `Output sheet ID and tab name`
- `Apify actor ID`
- `Email pattern regex`

---

## Example Input

```
Category: Real Estate Agents
Location: Miami, FL 33101
```

---

## Example Output

```
🔍 Scraped 62 businesses from Google Maps
🌐 Crawled 54 websites (8 unreachable)
📧 Emails found: 89
🧹 After deduplication: 71 unique emails
💾 Stored in "Miami RE Emails" sheet
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add email verification API integration (ZeroBounce, Hunter)
- Implement parallel website crawling for faster execution
- Support social media profile extraction alongside emails
- Add business size estimation from website analysis
- Build contact enrichment with LinkedIn profile matching

---

## License

This workflow is released under the [MIT License](../../LICENSE).
