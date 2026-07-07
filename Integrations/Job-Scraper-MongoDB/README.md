# Job Scraper with MongoDB

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A job listing aggregation pipeline that scrapes employment opportunities from multiple sources using Firecrawl, processes and normalizes the data, and stores structured job records in MongoDB for downstream applications. The workflow runs on a configurable schedule with Google Sheets serving as an intermediary data layer for monitoring.

---

## Features

- Multi-source job listing scraping via Firecrawl
- Automated data normalization and structuring
- MongoDB persistent storage for job records
- Google Sheets intermediary for data monitoring
- Scheduled or manual execution modes

---

## Use Cases

- Job boards aggregating listings from multiple sources
- HR departments monitoring market job trends
- Recruitment platforms building searchable job databases
- Career services tracking industry hiring patterns

---

## Workflow Overview

The workflow runs on a schedule trigger, dispatching Firecrawl HTTP requests to scrape job listings from target websites. The raw scraped data is parsed and normalized through code nodes, extracting key fields (title, company, location, salary, requirements). Processed records are stored in both Google Sheets (for human monitoring) and MongoDB (for application use). Batch processing handles large result sets efficiently.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Schedule Trigger] --> B[Firecrawl: Scrape Jobs]
    B --> C[Code: Parse + Normalize]
    C --> D[Batch Process]
    D --> E[Google Sheets]
    D --> F[MongoDB]
```

---

## Tech Stack

`n8n` `Firecrawl` `MongoDB` `Google Sheets`

---

## APIs Used

| API | Purpose |
|-----|---------|
| Firecrawl API | Website scraping |
| MongoDB API | Job record storage |
| Google Sheets API | Data monitoring layer |

---

## Required Credentials

- `Firecrawl API Key`
- `MongoDB Connection String`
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

- `Target job listing URLs`
- `Scraping schedule (cron)`
- `MongoDB database and collection`
- `Google Sheet ID`
- `Data normalization rules`

---

## Example Input

```
Target: https://jobs.example.com/software-engineer
Schedule: Every 6 hours
```

---

## Example Output

```
🔍 Scraping job listings...
📊 Found 34 new listings
🧹 Normalized and deduplicated: 28 unique jobs
💾 Stored in MongoDB (jobs_db.listings)
📋 Updated Google Sheets monitoring tab
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add salary range normalization and comparison
- Implement job posting change detection (new vs. updated)
- Support additional job platforms (LinkedIn, Indeed, Glassdoor)
- Add automated job matching with candidate profiles
- Build job market analytics dashboard

---

## License

This workflow is released under the [MIT License](../../LICENSE).
