# MCP Email Discovery Agent

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

An automated email discovery workflow that uses Model Context Protocol (MCP) tools to research company websites and extract contact information. When new URLs are added to a Google Sheet, the system normalizes the domain, deploys a Tavily MCP agent for deep website research, and stores structured contact data — including emails, phone numbers, company name, and owner details — in organized spreadsheets.

---

## Features

- Google Sheets-triggered automated processing
- URL normalization and domain extraction
- Tavily MCP deep website research
- Structured data extraction (emails, phones, names)
- Batch processing with rate limiting
- Separate output sheets for different email types

---

## Use Cases

- Sales teams building verified contact databases
- Marketing agencies researching prospect companies
- Business development teams enriching lead data
- Recruitment firms gathering company contact information

---

## Workflow Overview

The workflow monitors a Google Sheet for new URL entries. Each URL is processed through a batch loop where a code node extracts and normalizes the domain. The domain is sent to an AI agent equipped with Tavily MCP tools for comprehensive website research. The AI extracts structured information — company name, primary and secondary emails, phone numbers, owner name, and business description. Results are stored in a dedicated Google Sheets output tab, with separate tabs for different email types (e.g., .com emails).

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Google Sheets: New URL] --> B[URL Normalizer]
    B --> C[Batch Loop]
    C --> D[AI Agent + Tavily MCP]
    D --> E[Extract Contacts]
    E --> F[Google Sheets: .com Emails]
    E --> G[Google Sheets: Other Contacts]
```

---

## Tech Stack

`n8n` `MCP (Model Context Protocol)` `Tavily` `DeepSeek` `Google Sheets`

---

## APIs Used

| API | Purpose |
|-----|---------|
| Tavily MCP | Deep website research |
| Google Sheets API | Input/output management |
| DeepSeek API | AI agent inference |

---

## Required Credentials

- `DeepSeek API Key`
- `Google Sheets OAuth2`
- `Tavily MCP configuration`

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

- `Input Google Sheet ID`
- `Output sheet tabs`
- `MCP server URL`
- `Batch size`
- `Rate limiting interval`

---

## Example Input

```
URL added to sheet: www.techstartup.com
```

---

## Example Output

```
🔍 Researching: techstartup.com
📧 Emails found:
   Primary: hello@techstartup.com
   Sales: sales@techstartup.com
   Support: help@techstartup.com
📱 Phone: +1-555-0123
👤 Owner: Alex Rivera
📝 Description: B2B SaaS platform for team collaboration
💾 Saved to output sheets
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add email verification before storing results
- Implement LinkedIn profile discovery alongside emails
- Support bulk URL import from CSV files
- Add confidence scoring for extracted contacts
- Build retry logic for failed research attempts

---

## License

This workflow is released under the [MIT License](../../LICENSE).
