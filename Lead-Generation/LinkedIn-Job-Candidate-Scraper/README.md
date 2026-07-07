# LinkedIn Job and Candidate Scraper

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A recruitment automation tool that scrapes LinkedIn and Indeed for job listings and candidate profiles based on configurable location and domain criteria. The system extracts structured data including company details, job descriptions, and candidate information, storing everything in organized Google Sheets for recruitment pipeline management.

---

## Features

- Dual-platform scraping (LinkedIn + Indeed)
- Configurable location and domain filters
- Candidate LinkedIn URL extraction via Apollo
- Automated data cleaning and deduplication
- Structured Google Sheets output for pipeline management

---

## Use Cases

- Recruitment agencies sourcing candidates at scale
- HR departments monitoring competitive job postings
- Staffing firms building candidate databases
- Talent acquisition teams identifying passive candidates

---

## Workflow Overview

Users specify target locations and industry domains through a form trigger. The workflow dispatches parallel Apify scrapers to LinkedIn and Indeed, collecting job listings that match the criteria. For candidate sourcing, Apollo scraper extracts LinkedIn profile URLs, which are then enriched through additional scraping to gather detailed professional information. All data is cleaned, deduplicated, and organized into designated Google Sheets tabs.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Form Input] --> B[Location + Domain]
    B --> C[Apify: LinkedIn Jobs]
    B --> D[Apify: Indeed Jobs]
    B --> E[Apollo: Candidate URLs]
    C --> F[Clean Data]
    D --> F
    E --> G[Enrich Profiles]
    G --> F
    F --> H[Google Sheets]
```

---

## Tech Stack

`n8n` `Apify` `Apollo` `Google Sheets`

---

## APIs Used

| API | Purpose |
|-----|---------|
| Apify API | LinkedIn and Indeed job scraping |
| Apollo API | Candidate profile discovery |
| Google Sheets API | Data storage and organization |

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

- `Target locations`
- `Industry domains`
- `Apify actor IDs`
- `Google Sheet ID`
- `Deduplication field (LinkedIn URL)`

---

## Example Input

```json
{
  "location": "New York, USA",
  "domain": "Software Engineering",
  "job_titles": ["Senior Developer", "Tech Lead"]
}
```

---

## Example Output

```
📊 Scraping Results:
   LinkedIn Jobs: 45 listings found
   Indeed Jobs: 32 listings found
   Candidates: 28 profiles extracted
   Duplicates removed: 7
📋 Total unique records: 98
💾 Saved to Google Sheets (3 tabs)
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add candidate scoring based on experience relevance
- Implement automated outreach sequences for top candidates
- Support additional platforms (Glassdoor, AngelList)
- Add salary range estimation from job descriptions
- Build a recruitment dashboard with funnel analytics

---

## License

This workflow is released under the [MIT License](../../LICENSE).
