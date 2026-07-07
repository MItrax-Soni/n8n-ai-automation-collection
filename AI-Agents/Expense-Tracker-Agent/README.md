# Expense Tracker Agent

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A conversational expense tracking assistant that interprets natural language spending descriptions, extracts structured financial data (amount, category, date, merchant), and automatically logs entries to a Google Sheets ledger. Users interact through the n8n chat interface to record, query, and manage their expenses without manual data entry.

---

## Features

- Natural language expense logging via chat interface
- AI-powered extraction of amount, category, date, and merchant
- Automatic Google Sheets ledger population
- Conversation memory for contextual follow-ups
- Category-based expense classification

---

## Use Cases

- Freelancers tracking business expenses on the go
- Small teams managing shared expense reporting
- Individuals building personal finance habits
- Accountants collecting expense data from team members

---

## Workflow Overview

The workflow is triggered by chat messages through the n8n interface. An AI agent with buffer memory processes the message, determines whether it's a new expense entry or a query about existing records, and routes accordingly. For new entries, an information extractor parses the natural language into structured fields (date, amount, category, merchant) which are then written to a designated Google Sheet. The agent confirms the entry and maintains conversation context for follow-up interactions.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Chat Message] --> B[AI Agent]
    B --> C{Intent}
    C -->|Log Expense| D[Information Extractor]
    C -->|Query| E[Sheet Lookup]
    D --> F[Google Sheets Write]
    F --> G[Confirmation]
    E --> G
```

---

## Tech Stack

`n8n` `OpenAI` `Google Sheets`

---

## APIs Used

| API | Purpose |
|-----|---------|
| OpenAI API | Natural language processing and data extraction |
| Google Sheets API | Expense ledger management |

---

## Required Credentials

- `OpenAI API Key`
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
- `Expense categories list`
- `Currency format`
- `Date format preference`

---

## Example Input

```
User: Spent $45.50 on lunch with the team at Olive Garden yesterday
```

---

## Example Output

```
✅ Expense logged successfully!
📅 Date: 2025-07-05
💰 Amount: $45.50
🏷️ Category: Food & Dining
🏪 Merchant: Olive Garden
📝 Note: Team lunch
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add receipt image parsing via OCR
- Implement monthly spending summaries and budgets
- Support multi-currency conversion
- Add expense approval workflows for teams
- Build visual spending analytics dashboard

---

## License

This workflow is released under the [MIT License](../../LICENSE).
