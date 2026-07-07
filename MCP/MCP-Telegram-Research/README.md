# MCP Telegram Research Agent

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A versatile research agent accessible via Telegram that leverages multiple Model Context Protocol (MCP) tool servers to perform specialized tasks — including deep web research via Tavily, trending news discovery via Search1, semantic AI model search via Hugging Face, and property listings via Airbnb. The agent dynamically selects the appropriate MCP tool based on the user's query.

---

## Features

- Multi-MCP client integration in a single agent
- Dynamic tool selection based on query intent
- Tavily deep web research and social media extraction
- Hugging Face model, dataset, and paper search
- Search1 trending news and sitemap discovery
- Telegram-based conversational interface

---

## Use Cases

- Researchers querying multiple data sources from one interface
- Teams conducting competitive intelligence via Telegram
- AI engineers discovering models and datasets conversationally
- Analysts gathering multi-source data for reports

---

## Workflow Overview

A Telegram trigger captures user messages and passes them to an AI agent. The agent evaluates the query and dynamically selects the appropriate MCP client tool. Each MCP client (Tavily, Search1, Hugging Face, Airbnb) has its own sub-workflow containing a list-tools node and an execute-tool node. The selected MCP tool processes the request using its specialized capabilities, and the result is sent back to the user via Telegram.

---

## Workflow Architecture

```mermaid
flowchart TB
    A[Telegram Message] --> B[AI Agent]
    B --> C{Select MCP Tool}
    C -->|Web Research| D[Tavily MCP]
    C -->|Trending News| E[Search1 MCP]
    C -->|AI Models| F[Hugging Face MCP]
    C -->|Listings| G[Airbnb MCP]
    D --> H[Telegram Response]
    E --> H
    F --> H
    G --> H
```

---

## Tech Stack

`n8n` `MCP (Model Context Protocol)` `Tavily` `Search1` `Hugging Face` `Telegram` `DeepSeek`

---

## APIs Used

| API | Purpose |
|-----|---------|
| Tavily MCP | Deep web research |
| Search1 MCP | News and sitemap discovery |
| Hugging Face MCP | AI model and dataset search |
| Telegram Bot API | User interaction |

---

## Required Credentials

- `Telegram Bot Token`
- `DeepSeek API Key`
- `MCP server configurations`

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

- `MCP server URLs and authentication`
- `Telegram bot username`
- `AI system prompt`
- `Tool selection criteria`

---

## Example Input

```
User: Find me the latest trending news about AI regulation
```

---

## Example Output

```
🔍 Tool selected: Search1 MCP (Trending News)
📰 Top 5 trending articles:
1. "EU AI Act Implementation Timeline Announced" - Reuters
2. "US Executive Order on AI Safety Updated" - WSJ
3. "China Releases New AI Governance Framework" - Bloomberg
4. "Big Tech Responds to Global AI Regulation" - TechCrunch
5. "AI Safety Standards: What Developers Need to Know" - Wired
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add more MCP tool servers (GitHub, Wikipedia, Wolfram)
- Implement result caching to reduce API calls
- Support multi-tool queries combining results
- Add user preference learning for tool selection
- Build MCP tool health monitoring and fallbacks

---

## License

This workflow is released under the [MIT License](../../LICENSE).
