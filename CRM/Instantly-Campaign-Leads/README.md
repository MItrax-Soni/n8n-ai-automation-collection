# Instantly Campaign Lead Importer

![Status](https://img.shields.io/badge/Status-In%20Development-yellow)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A campaign-specific lead distribution workflow that transfers leads from Google Sheets to targeted Instantly campaigns, mapping custom variables for each campaign's personalization requirements. Unlike the general import, this workflow routes leads to specific campaigns based on configurable criteria.

---

## Features

- Campaign-specific lead routing
- Custom variable mapping per campaign
- Google Sheets trigger for real-time imports
- Batch lead processing
- Campaign assignment tracking

---

## Use Cases

- Sales teams running multi-campaign outreach strategies
- Marketing teams segmenting leads across campaign types
- Agencies managing separate campaigns per client
- Growth teams A/B testing outreach campaigns

---

## Workflow Overview

When new leads appear in a designated Google Sheet, the workflow extracts the lead data along with campaign identifiers. Each lead is routed to its assigned Instantly campaign via HTTP request, with custom variables mapped according to the campaign's personalization schema. The workflow ensures leads are properly distributed without duplication.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Google Sheets Trigger] --> B[Extract Lead Data]
    B --> C[Map Campaign Variables]
    C --> D[Instantly API: Add to Campaign]
```

---

## Tech Stack

`n8n` `Instantly` `Google Sheets`

---

## APIs Used

| API | Purpose |
|-----|---------|
| Instantly API | Campaign-specific lead import |
| Google Sheets API | Lead and campaign data source |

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
- `Campaign ID mapping`
- `Custom variable schema per campaign`

---

## Example Input

```
Name: Sarah Lee
Email: sarah@startup.io
Campaign: Product Launch Q3
Custom_Pain_Point: Manual reporting
```

---

## Example Output

```
✅ Lead added to campaign "Product Launch Q3":
   📧 sarah@startup.io
   🏷️ Pain point: Manual reporting
   📋 Campaign ID: camp_12345
```

---

## Status

🟡 In Development

---

## Future Improvements

- Add campaign performance tracking integration
- Implement lead scoring before campaign assignment
- Support multi-campaign enrollment per lead
- Add automated campaign rotation based on capacity
- Build real-time sync status dashboard

---

## License

This workflow is released under the [MIT License](../../LICENSE).
