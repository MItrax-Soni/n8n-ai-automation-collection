# Flowise Website Chatbot

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A branded website chatbot integration that connects n8n's orchestration layer with Flowise's multi-agent chatflow engine. User messages are routed from n8n to Flowise for LLM-powered processing, enabling businesses to deploy sophisticated AI chatbots on their websites while maintaining centralized workflow management through n8n.

---

## Features

- Seamless n8n-to-Flowise chatbot integration
- Multi-agent chatflow processing via Flowise
- LLM-powered conversational responses
- Customizable for brand-specific interactions
- Centralized workflow management through n8n

---

## Use Cases

- Businesses deploying AI chatbots on marketing websites
- SaaS companies providing interactive product support
- Agencies building branded chat experiences for clients
- Teams experimenting with multi-agent LLM architectures

---

## Workflow Overview

The workflow captures user input through n8n's chat trigger, formats the message payload, and forwards it to a Flowise chatflow endpoint via HTTP request. Flowise processes the message through its configured multi-agent pipeline — leveraging LLMs for response generation — and returns the output to n8n, which delivers the response back to the user. This architecture separates the conversational AI logic (Flowise) from the integration and deployment layer (n8n).

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Chat Trigger] --> B[Format Payload]
    B --> C[Flowise API]
    C --> D[Multi-Agent Processing]
    D --> E[LLM Response]
    E --> F[Return to User]
```

---

## Tech Stack

`n8n` `Flowise` `OpenAI`

---

## APIs Used

| API | Purpose |
|-----|---------|
| Flowise API | Multi-agent chatflow processing |
| OpenAI API | LLM inference via Flowise |

---

## Required Credentials

- `Flowise API Endpoint URL`
- `Flowise API Key (if enabled)`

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

- `Flowise chatflow URL`
- `Chatflow ID`
- `System prompt configuration`

---

## Example Input

```
User: What pricing plans do you offer for small businesses?
```

---

## Example Output

```
🤖 We offer three plans tailored for small businesses:

📋 Starter ($29/mo) — Up to 5 users, basic features
📋 Growth ($79/mo) — Up to 25 users, advanced analytics
📋 Enterprise (Custom) — Unlimited users, dedicated support

Would you like me to help you choose the right plan?
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add conversation logging to a database for analytics
- Implement user session tracking and handoff to human agents
- Support file and image uploads in conversations
- Add proactive engagement triggers based on page behavior
- Integrate CRM for lead capture during conversations

---

## License

This workflow is released under the [MIT License](../../LICENSE).
