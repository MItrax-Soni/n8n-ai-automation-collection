# IT Operations SlackBot

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A comprehensive IT operations assistant integrated into Slack that combines AI-powered responses with Confluence knowledge base retrieval. The bot handles webhook verification, filters bot messages to prevent loops, provides instant acknowledgments, and generates context-aware replies enhanced with enterprise knowledge base content — all while maintaining clean thread management.

---

## Features

- Slack webhook verification and challenge handling
- Bot message filtering to prevent recursive loops
- Instant acknowledgment responses ("On it!")
- AI agent with conversation memory (Window Buffer)
- Confluence knowledge base integration as a tool
- Clean thread management (delete ack, post final reply)

---

## Use Cases

- IT departments providing first-line automated support
- DevOps teams accessing runbooks through Slack
- Engineering teams querying internal documentation
- Operations centers handling common IT requests

---

## Workflow Overview

The workflow handles Slack webhook events. First, it verifies webhook challenges for Slack API compliance. Incoming messages are filtered to skip bot-generated content. For valid user messages, an instant acknowledgment ("On it!") is sent. The AI agent — equipped with conversation memory and a Confluence knowledge base tool — processes the query, retrieves relevant documentation, and generates a detailed response. The initial acknowledgment is deleted and replaced with the final, comprehensive answer.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Slack Webhook] --> B{Challenge?}
    B -->|Yes| C[Respond to Challenge]
    B -->|No| D{From Bot?}
    D -->|Yes| E[Skip]
    D -->|No| F[Send 'On it!']
    F --> G[AI Agent + Memory]
    G --> H[Confluence KB Tool]
    H --> I[Generate Response]
    I --> J[Delete Ack + Post Reply]
```

---

## Tech Stack

`n8n` `OpenAI` `Slack` `Confluence`

---

## APIs Used

| API | Purpose |
|-----|---------|
| Slack API | Message handling and threading |
| OpenAI API | Intelligent response generation |
| Confluence API | Knowledge base retrieval |

---

## Required Credentials

- `Slack Bot Token`
- `OpenAI API Key`
- `Confluence API Token`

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

- `Slack webhook URL`
- `Confluence space key`
- `Knowledge base page filters`
- `AI system prompt for IT context`

---

## Example Input

```
@it-bot How do I reset my VPN credentials?
```

---

## Example Output

```
⏳ On it!

🤖 Based on our IT documentation:

To reset your VPN credentials:
1. Go to https://vpn.company.com/reset
2. Click "Forgot Password"
3. Enter your corporate email
4. Follow the verification steps
5. Set a new password (min 12 characters)

If you still have issues, contact IT Help Desk at ext. 5555.

📄 Source: Confluence > IT Guides > VPN Setup
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add ticket creation for unresolved queries
- Implement multi-knowledge-base support (Notion, SharePoint)
- Support file attachment responses (screenshots, PDFs)
- Add user satisfaction feedback collection
- Build analytics dashboard for common query topics

---

## License

This workflow is released under the [MIT License](../../LICENSE).
