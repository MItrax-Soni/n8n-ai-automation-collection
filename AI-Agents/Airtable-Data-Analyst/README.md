# Airtable Data Analyst

![Status](https://img.shields.io/badge/Status-In%20Development-yellow)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A conversational data analysis agent that enables users to query, filter, aggregate, and visualize Airtable data through natural language prompts via Telegram. The AI interprets user intent, translates requests into Airtable formula syntax, and returns structured insights — including computed metrics and generated charts — directly in the chat interface.

---

## Features

- Natural language querying of Airtable databases
- Automatic translation of queries to Airtable formulas
- Aggregation operations (count, average, sum, min, max)
- Dynamic chart and graph generation from data
- Multi-base and multi-table support

---

## Use Cases

- Business analysts querying operational databases conversationally
- Project managers tracking KPIs without Airtable expertise
- Teams generating quick data reports from Telegram
- Non-technical users accessing structured data insights

---

## Workflow Overview

The workflow activates when a Telegram message is received. An AI agent interprets the query, determines whether it requires schema lookup, record search, or aggregation, and selects the appropriate Airtable tool. For filter-based queries, an OpenAI node translates the request into Airtable formula syntax. Mathematical operations and chart generation are handled by dedicated code nodes. The final result is formatted and delivered back to the user through Telegram.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Telegram Message] --> B[AI Agent]
    B --> C{Query Type}
    C -->|Search| D[Airtable Search]
    C -->|Aggregate| E[Code: Math/Charts]
    C -->|Schema| F[Airtable Schema]
    D --> G[Format Response]
    E --> G
    F --> G
    G --> H[Telegram Reply]
```

---

## Tech Stack

`n8n` `OpenAI` `Airtable` `Telegram`

---

## APIs Used

| API | Purpose |
|-----|---------|
| Airtable API | Database queries, schema, and record operations |
| OpenAI API | Query interpretation and formula generation |
| Telegram Bot API | User interaction interface |

---

## Required Credentials

- `Airtable API Key`
- `OpenAI API Key`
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

- `Airtable base ID`
- `Default table name`
- `AI system prompt`
- `Chart output format`

---

## Example Input

```
User: How many open deals do we have worth more than $10,000?
```

---

## Example Output

```
📊 Query: Open deals > $10,000
🔍 Found 14 matching records
💰 Total value: $287,500
📈 Average deal size: $20,535.71
```

---

## Status

🟡 In Development

---

## Future Improvements

- Add support for cross-table joins and lookups
- Implement data export to CSV/Excel format
- Build scheduled report generation (daily/weekly)
- Add interactive chart selection (bar, pie, line)
- Support multi-user access with Airtable permissions

---

## License

This workflow is released under the [MIT License](../../LICENSE).
