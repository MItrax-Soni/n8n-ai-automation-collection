# LinkedIn Aimfox Campaign Manager

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A lead management workflow that bridges data collection with LinkedIn outreach by transferring qualified prospects to Aimfox campaigns. The system processes leads from form submissions, validates and segments the data, and distributes contacts to targeted Aimfox campaigns for automated LinkedIn engagement sequences.

---

## Features

- Form-based lead intake with data validation
- Automated lead segmentation via switch logic
- Direct Aimfox campaign integration
- Google Sheets logging for pipeline tracking
- Configurable campaign routing rules

---

## Use Cases

- Sales teams running LinkedIn outreach campaigns
- Marketing agencies managing multi-campaign lead distribution
- Business development teams automating connection requests
- Recruiters running targeted LinkedIn engagement sequences

---

## Workflow Overview

Leads enter the system through a form trigger with relevant contact details. A code node validates and formats the data, while a switch node routes leads to the appropriate Aimfox campaign based on segmentation criteria. The workflow makes API calls to Aimfox to add contacts to specified campaigns and logs all activities to Google Sheets for tracking and reporting.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Form Trigger] --> B[Data Validation]
    B --> C{Campaign Router}
    C -->|Segment A| D[Aimfox Campaign 1]
    C -->|Segment B| E[Aimfox Campaign 2]
    D --> F[Google Sheets Log]
    E --> F
```

---

## Tech Stack

`n8n` `Aimfox` `Google Sheets`

---

## APIs Used

| API | Purpose |
|-----|---------|
| Aimfox API | LinkedIn campaign management and lead import |
| Google Sheets API | Lead tracking and logging |

---

## Required Credentials

- `Aimfox API Key`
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

- `Aimfox campaign IDs`
- `Segmentation rules`
- `Google Sheet ID`
- `Form field mappings`

---

## Example Input

```json
{
  "name": "Sarah Johnson",
  "linkedin_url": "https://linkedin.com/in/sarahjohnson",
  "company": "TechCorp",
  "segment": "enterprise"
}
```

---

## Example Output

```
✅ Lead validated: Sarah Johnson (TechCorp)
🔀 Routed to: Enterprise Campaign
🔗 Added to Aimfox Campaign #12
📋 Logged to Google Sheets (Row 156)
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add lead scoring to prioritize high-value prospects
- Implement campaign performance tracking and analytics
- Support A/B testing of connection request messages
- Add cool-down periods to avoid LinkedIn rate limits
- Build automated follow-up sequences based on response

---

## License

This workflow is released under the [MIT License](../../LICENSE).
