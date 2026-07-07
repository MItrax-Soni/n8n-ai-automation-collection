# Error Logger

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A centralized error monitoring utility designed to be attached to any production n8n workflow. When an error occurs, the workflow captures error details — including the error message, originating node, workflow name, and timestamp — logs them to a Google Sheet for tracking, and sends an immediate alert via Telegram for rapid response.

---

## Features

- Universal error trigger compatible with any workflow
- Structured error logging to Google Sheets
- Real-time Telegram alert notifications
- Error context capture (node, workflow, timestamp)
- Reusable across multiple production workflows

---

## Use Cases

- DevOps teams monitoring production n8n instances
- Teams requiring centralized error tracking
- Automated systems needing failure alerting
- Agencies managing multiple client workflows

---

## Workflow Overview

The workflow uses n8n's error trigger node, which activates whenever an attached workflow encounters an error. The error details (message, node name, workflow name, and timestamp) are captured and simultaneously written to a Google Sheets error log and sent as a Telegram alert message. This utility is designed to be connected to any production workflow as a centralized error handler.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Error Trigger] --> B[Capture Error Details]
    B --> C[Google Sheets: Log Error]
    B --> D[Telegram: Send Alert]
```

---

## Tech Stack

`n8n` `Google Sheets` `Telegram`

---

## APIs Used

| API | Purpose |
|-----|---------|
| Google Sheets API | Error log storage |
| Telegram Bot API | Alert notifications |

---

## Required Credentials

- `Google Sheets OAuth2`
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

- `Error log Google Sheet ID`
- `Telegram alert chat ID`
- `Alert message template`

---

## Example Input

```
Workflow "Lead Scraper" encountered an error at node "HTTP Request"
```

---

## Example Output

```
🚨 Error Alert (Telegram):
Workflow: Lead Scraper
Node: HTTP Request
Error: ECONNREFUSED - Connection refused
Time: 2025-07-06 14:32:15 UTC

📊 Logged to Error Sheet (Row 247)
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add error severity classification (critical, warning, info)
- Implement error deduplication and frequency tracking
- Support Slack and email as additional alert channels
- Add automatic retry suggestion based on error type
- Build error analytics dashboard with trend charts

---

## License

This workflow is released under the [MIT License](../../LICENSE).
