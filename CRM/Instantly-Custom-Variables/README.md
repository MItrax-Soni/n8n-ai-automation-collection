# Instantly Custom Variables Sync

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A data synchronization workflow that imports lead data from Google Sheets into Instantly's lead management system, dynamically creating and mapping custom variables for enhanced campaign personalization. The automation bridges your spreadsheet-based lead database with Instantly's outreach platform.

---

## Features

- Google Sheets to Instantly lead import
- Dynamic custom variable creation and mapping
- Column-wise data extraction and formatting
- Automated lead enrichment in Instantly
- Trigger-based real-time sync

---

## Use Cases

- Sales teams syncing CRM leads with email outreach tools
- Marketing teams importing segmented lists for campaigns
- Agencies managing client lead databases across platforms
- Growth teams maintaining consistent lead data across tools

---

## Workflow Overview

The workflow triggers when new rows are added to a Google Sheet. Lead data is extracted column by column, including standard fields (name, email) and custom fields. The formatted data is sent to Instantly's API via HTTP request, creating lead records with properly mapped custom variables for use in personalized outreach campaigns.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Google Sheets Trigger] --> B[Extract Columns]
    B --> C[Format Custom Variables]
    C --> D[Instantly API: Import Lead]
```

---

## Tech Stack

`n8n` `Instantly` `Google Sheets`

---

## APIs Used

| API | Purpose |
|-----|---------|
| Instantly API | Lead import and custom variable management |
| Google Sheets API | Lead data source |

---

## Required Credentials

- `Instantly API Key`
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
- `Column-to-variable mappings`
- `Instantly campaign ID`

---

## Example Input

```
Name: John Smith
Email: john@company.com
Company: TechCorp
Custom_Role: CTO
Custom_Industry: SaaS
```

---

## Example Output

```
✅ Lead imported to Instantly:
   📧 john@company.com
   🏷️ Custom variables mapped: 4
   📋 Campaign: Q3 Outreach
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add bi-directional sync (Instantly → Google Sheets)
- Implement lead deduplication before import
- Support bulk import with progress tracking
- Add variable validation and type checking
- Build sync conflict resolution logic

---

## License

This workflow is released under the [MIT License](../../LICENSE).
