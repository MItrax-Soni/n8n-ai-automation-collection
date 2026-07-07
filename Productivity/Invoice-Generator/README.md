# Invoice Generator

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A Telegram-driven invoice automation system that collects billing details through chat, populates predefined Google Docs templates with AI-extracted data, converts the completed document to PDF, and distributes it via email and Telegram for review. The workflow eliminates manual invoice creation while maintaining professional formatting.

---

## Features

- Telegram-based invoice data collection
- AI-powered data extraction from chat messages
- Google Docs template population with dynamic fields
- Automated PDF conversion and Google Drive storage
- Dual delivery via Gmail draft and Telegram notification

---

## Use Cases

- Freelancers generating client invoices on the go
- Small businesses automating recurring billing
- Agencies creating branded invoices for multiple clients
- Consultants sending invoices immediately after sessions

---

## Workflow Overview

The workflow begins with a Telegram message containing invoice details (client name, email, services, amounts). OpenAI parses the unstructured input into discrete fields. These fields populate a Google Docs invoice template, which is then copied, converted to PDF format, and uploaded to Google Drive. The PDF is attached to a Gmail draft for verification and simultaneously sent to the user via Telegram for quick review.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Telegram Message] --> B[OpenAI: Parse Data]
    B --> C[Google Docs: Fill Template]
    C --> D[Copy Document]
    D --> E[Convert to PDF]
    E --> F[Upload to Drive]
    F --> G[Gmail Draft]
    F --> H[Telegram Delivery]
```

---

## Tech Stack

`n8n` `OpenAI` `Google Docs` `Google Drive` `Gmail` `Telegram`

---

## APIs Used

| API | Purpose |
|-----|---------|
| OpenAI API | Invoice data extraction from chat |
| Google Docs API | Template population |
| Google Drive API | File storage and conversion |
| Gmail API | Email delivery |
| Telegram Bot API | Input collection and PDF delivery |

---

## Required Credentials

- `OpenAI API Key`
- `Google OAuth2`
- `Gmail OAuth2`
- `Telegram Bot Token`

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

- `Google Docs template ID`
- `Google Drive folder ID`
- `Invoice number format`
- `Default currency`
- `Telegram chat ID`

---

## Example Input

```
User (Telegram): Create invoice for Acme Corp, email billing@acme.com,
Service: AI Automation Consulting, 20 hours at $150/hour,
Due date: July 30, 2025
```

---

## Example Output

```
📄 Invoice #INV-2025-042 generated
👤 Client: Acme Corp
💰 Total: $3,000.00
📅 Due: July 30, 2025
📁 PDF saved to Google Drive
📧 Gmail draft created for billing@acme.com
📱 PDF sent via Telegram
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add multi-currency support with exchange rate conversion
- Implement invoice number auto-incrementing
- Support recurring invoice scheduling
- Add payment tracking and reminder sequences
- Build a client billing history dashboard

---

## License

This workflow is released under the [MIT License](../../LICENSE).
