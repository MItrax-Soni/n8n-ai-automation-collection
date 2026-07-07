# SSL Certificate Expiry Monitor

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A proactive website security monitoring workflow that checks SSL certificate expiry dates for domains listed in a Google Sheet using the uProc validation service. The system stores expiry data for tracking and automatically triggers Gmail alert notifications when certificates are within 7 days of expiration — preventing unexpected security lapses.

---

## Features

- Batch SSL certificate expiry checking via uProc
- Google Sheets-based domain management
- Automated expiry date tracking and storage
- 7-day warning threshold alerts via Gmail
- Scheduled monitoring on configurable intervals

---

## Use Cases

- DevOps teams monitoring SSL certificates across domains
- Agencies managing website security for multiple clients
- IT departments ensuring compliance with security policies
- E-commerce businesses preventing SSL-related downtime

---

## Workflow Overview

The workflow runs on a schedule, reading domain URLs from a Google Sheet. Each URL is sent to uProc's SSL certificate validation service, which returns the certificate expiry date. The expiry data is stored in the Google Sheet alongside the domain. An If node checks whether any certificate expires within 7 days. For expiring certificates, the workflow sends a Gmail alert to the domain owner containing the domain name, current expiry date, and renewal urgency.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Schedule Trigger] --> B[Google Sheets: Read URLs]
    B --> C[Loop: Each URL]
    C --> D[uProc: Check SSL]
    D --> E[Store Expiry Date]
    E --> F{Expires in 7 days?}
    F -->|Yes| G[Gmail: Send Alert]
    F -->|No| H[Skip]
```

---

## Tech Stack

`n8n` `uProc` `Gmail` `Google Sheets`

---

## APIs Used

| API | Purpose |
|-----|---------|
| uProc API | SSL certificate validation |
| Gmail API | Expiry alert notifications |
| Google Sheets API | Domain list and expiry tracking |

---

## Required Credentials

- `uProc API Key`
- `Gmail OAuth2`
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

- `Google Sheet ID with domains`
- `Alert threshold (days)`
- `Alert email recipients`
- `Monitoring schedule`

---

## Example Input

```
Domains monitored:
- example.com (expires: 2025-07-12)
- mysite.org (expires: 2025-08-15)
- shop.io (expires: 2025-07-08)
```

---

## Example Output

```
🔒 SSL Certificate Check Results:

✅ example.com — Expires: Jul 12, 2025 (5 days) ⚠️
✅ mysite.org — Expires: Aug 15, 2025 (39 days)
✅ shop.io — Expires: Jul 8, 2025 (1 day) 🚨

📧 Alerts sent for:
   - example.com (5 days remaining)
   - shop.io (1 day remaining — CRITICAL)
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add Slack/Telegram as additional alert channels
- Implement automated certificate renewal via Let's Encrypt
- Support monitoring of multiple ports and subdomains
- Add certificate chain validation checks
- Build a security dashboard with certificate health overview

---

## License

This workflow is released under the [MIT License](../../LICENSE).
