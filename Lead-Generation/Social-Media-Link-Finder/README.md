# Social Media Link Finder

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A rapid social media discovery engine that takes website URLs from a Google Sheet, scrapes their source code, and extracts all associated social media profiles — including Instagram, Facebook, Twitter, LinkedIn, and more. The workflow handles URL normalization, content chunking for large pages, and error handling for unreachable domains.

---

## Features

- Automated social media link extraction from websites
- URL normalization for consistent scraping
- Content chunking to handle OpenAI token limits
- Error URL tracking for unreachable domains
- Structured output to Google Sheets

---

## Use Cases

- Marketing teams building social media contact databases
- Competitive analysis of brand social media presence
- Influencer research and outreach preparation
- Sales teams enriching prospect data with social profiles

---

## Workflow Overview

A Google Sheets trigger detects new URLs. Each URL is normalized to ensure proper HTTP format, then fetched via ScraperAPI. The HTML content is divided into manageable chunks to stay within OpenAI token limits. An AI agent extracts all social media profile links from the page content. Results are stored in the source Google Sheet, while unreachable URLs are logged separately for review.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Google Sheets Trigger] --> B[URL Normalizer]
    B --> C[ScraperAPI Fetch]
    C --> D[Content Chunking]
    D --> E[AI: Extract Social Links]
    E --> F[Google Sheets Output]
    C -->|Error| G[Error URL Sheet]
```

---

## Tech Stack

`n8n` `OpenAI` `ScraperAPI` `Google Sheets`

---

## APIs Used

| API | Purpose |
|-----|---------|
| ScraperAPI | Website HTML content fetching |
| OpenAI API | Social media link extraction |
| Google Sheets API | Input/output data management |

---

## Required Credentials

- `ScraperAPI Key`
- `OpenAI API Key`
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

- `Google Sheet ID`
- `ScraperAPI key`
- `Chunk size for content splitting`
- `Social platforms to extract`

---

## Example Input

```
https://www.example-business.com
```

---

## Example Output

```
🌐 Scraping: example-business.com
📱 Social profiles found:
   Instagram: @examplebiz
   Facebook: /example-business
   Twitter: @example_biz
   LinkedIn: /company/example-business
   YouTube: /c/ExampleBusiness
💾 Saved to Google Sheets
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add social media follower count estimation
- Implement parallel URL processing for batch operations
- Support deep link extraction beyond homepage
- Add social profile verification (active vs. inactive)
- Build engagement metrics comparison across platforms

---

## License

This workflow is released under the [MIT License](../../LICENSE).
