# Gmail AI Auto-Responder

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

An intelligent email response system that monitors incoming Gmail messages, evaluates whether each email warrants a reply using AI classification, and automatically generates contextually appropriate draft responses. By filtering out marketing and promotional emails while crafting professional replies for actionable messages, the workflow saves hours of daily email management time.

---

## Features

- Automated Gmail inbox monitoring for new messages
- AI-powered reply necessity classification
- Context-aware draft response generation
- Marketing and spam email filtering
- Draft creation for human review before sending

---

## Use Cases

- Executives managing overflowing inboxes efficiently
- Customer-facing roles requiring rapid response turnaround
- Sales professionals handling high-volume inbound inquiries
- Support teams triaging email tickets with AI assistance

---

## Workflow Overview

The workflow triggers on each new Gmail message. The email subject, sender, and body are fed to an OpenAI classifier that determines whether the message requires a response — filtering out marketing, newsletters, and automated notifications. For emails that need replies, a second AI node generates a professional, context-appropriate draft response. The draft is saved in Gmail for manual review, preserving the human-in-the-loop before sending.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Gmail Trigger] --> B[AI Classifier]
    B --> C{Needs Reply?}
    C -->|Yes| D[Generate Draft]
    C -->|No| E[Skip]
    D --> F[Save Gmail Draft]
```

---

## Tech Stack

`n8n` `OpenAI` `Gmail`

---

## APIs Used

| API | Purpose |
|-----|---------|
| Gmail API | Email monitoring and draft management |
| OpenAI API | Classification and response generation |

---

## Required Credentials

- `Gmail OAuth2`
- `OpenAI API Key`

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

- `Email filter criteria`
- `Classification prompt (what to skip)`
- `Response tone and style guide`
- `Draft folder/label`

---

## Example Input

```
From: john@partner-company.com
Subject: Re: Project timeline update
Body: Hi, just wanted to check if the deliverables are on track for next week?
```

---

## Example Output

```
📧 Email analyzed: john@partner-company.com
🤔 Classification: Requires response (confidence: 0.94)
📝 Draft created:
   "Hi John, thanks for checking in. Yes, we're on track..."
💾 Saved to Gmail Drafts
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add sender priority scoring based on contact frequency
- Implement response style learning from sent emails
- Support multi-account Gmail monitoring
- Add weekly email analytics and response metrics
- Integrate with calendar for availability-aware responses

---

## License

This workflow is released under the [MIT License](../../LICENSE).
