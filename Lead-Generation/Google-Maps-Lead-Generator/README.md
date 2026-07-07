# Google Maps Lead Generator

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A location-based lead generation system that extracts business data from Google Maps using configurable place categories and geographic regions. The workflow scrapes comprehensive business information — including email addresses, phone numbers, websites, and physical addresses — and organizes the data in Google Sheets for outreach campaigns.

---

## Features

- Google Maps business data extraction via Apify
- Configurable place categories and geographic targeting
- Structured data output (name, email, phone, website, address)
- Automated Google Sheets population
- Scheduled or manual execution modes

---

## Use Cases

- Local marketing agencies building prospect lists by region
- Sales teams identifying businesses in target geographies
- Real estate professionals sourcing commercial leads
- Service providers targeting businesses in specific industries

---

## Workflow Overview

The workflow reads target categories and locations from a Google Sheet, constructs search queries, and dispatches them to an Apify Google Maps scraper actor. The scraper extracts detailed business information for each result, including name, email, phone number, website URL, and physical address. The collected data is then parsed, formatted, and stored back in a designated Google Sheet.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Google Sheets Input] --> B[Categories + Locations]
    B --> C[Apify Google Maps Scraper]
    C --> D[Parse Business Data]
    D --> E[Google Sheets Output]
```

---

## Tech Stack

`n8n` `Apify` `Google Maps` `Google Sheets`

---

## APIs Used

| API | Purpose |
|-----|---------|
| Apify API | Google Maps data scraping |
| Google Sheets API | Input parameters and output storage |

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

- `Google Sheet ID (input)`
- `Target categories`
- `Target locations/zip codes`
- `Apify actor ID`
- `Output sheet name`

---

## Example Input

```
Category: Dental Clinics
Location: Chicago, IL 60601
```

---

## Example Output

```
📍 Scraping: Dental Clinics in Chicago, IL
🏢 Found 47 businesses
📧 Emails extracted: 31
📱 Phone numbers: 45
🌐 Websites: 39
💾 Saved to "Chicago Leads" sheet
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add email verification before storing leads
- Implement radius-based search around coordinates
- Support review score filtering for quality leads
- Add competitive analysis by comparing businesses
- Build deduplication against existing lead databases

---

## License

This workflow is released under the [MIT License](../../LICENSE).
