# Cold Email Automation

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A high-volume cold email distribution system that sends personalized outreach emails to recipients listed in Google Sheets, intelligently distributing the sending load across up to 10 configurable email accounts to maximize deliverability and avoid spam filters. The system uses SMTP-based sending with domain rotation for optimal inbox placement rates.

---

## Features

- Multi-account email distribution (up to 10 accounts)
- Equal load balancing across sender accounts
- Google Sheets-based recipient management
- SMTP-based sending with custom domain support
- Configurable account count and distribution ratio

---

## Use Cases

- Sales teams running cold outreach campaigns
- Marketing agencies managing bulk email sends
- Startups conducting customer discovery outreach
- Business development teams scaling email prospecting

---

## Workflow Overview

The workflow fetches recipient email addresses from a Google Sheet. A code node assigns each recipient a numeric identifier (1-10) using even distribution. A switch node routes emails to the corresponding SMTP account based on the assigned number, ensuring equal distribution across all configured sender accounts. Each account sends its batch using different domain names to maintain sender reputation.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Google Sheets] --> B[Fetch Recipients]
    B --> C[Code: Assign Account 1-10]
    C --> D{Switch Router}
    D -->|Account 1| E[SMTP Send 1]
    D -->|Account 2| F[SMTP Send 2]
    D -->|...| G[SMTP Send N]
    E --> H[Delivery Log]
    F --> H
    G --> H
```

---

## Tech Stack

`n8n` `SMTP` `Google Sheets`

---

## APIs Used

| API | Purpose |
|-----|---------|
| SMTP | Email sending via multiple accounts |
| Google Sheets API | Recipient list management |

---

## Required Credentials

- `SMTP credentials for each sending account (up to 10)`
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

- `Number of sending accounts`
- `SMTP server details per account`
- `Google Sheet ID`
- `Email template`
- `Sending rate limits`

---

## Example Input

```
100 recipients loaded from Google Sheets
10 SMTP accounts configured
```

---

## Example Output

```
📧 Distribution Plan:
   Account 1 (sales@domain1.com): 10 emails
   Account 2 (hello@domain2.com): 10 emails
   ...
   Account 10 (team@domain10.com): 10 emails

✅ Total sent: 100 emails
📊 Distribution: Equal (10 per account)
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add email template personalization with dynamic variables
- Implement bounce tracking and automatic list cleaning
- Support A/B testing of subject lines and body content
- Add sending schedule (time zone-aware delivery windows)
- Integrate with CRM for response tracking

---

## License

This workflow is released under the [MIT License](../../LICENSE).
