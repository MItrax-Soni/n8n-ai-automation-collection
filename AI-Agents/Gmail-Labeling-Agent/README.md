# Gmail Labeling Agent

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

An AI-powered inbox management system that monitors incoming Gmail messages, analyzes their content using a text classifier, and automatically applies category labels to organize email threads. The workflow transforms a cluttered inbox into a structured, labeled system without manual intervention — enabling faster triage and response prioritization.

---

## Features

- Real-time Gmail inbox monitoring via trigger
- AI text classification into configurable categories
- Automatic Gmail label application
- Support for custom category definitions
- Zero-touch inbox organization

---

## Use Cases

- Professionals managing high-volume email inboxes
- Support teams categorizing incoming tickets by topic
- Sales teams triaging inbound leads vs. marketing emails
- Executives filtering priority communications

---

## Workflow Overview

The workflow activates on each incoming Gmail message via a trigger node. The email content and subject are passed to an OpenAI-powered text classifier that categorizes the message into one of four predefined groups (e.g., Priority, Marketing, Support, Newsletter). Based on the classification result, the corresponding Gmail label is applied to the message automatically.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Gmail Trigger] --> B[Text Classifier]
    B --> C{Category}
    C -->|Priority| D[Apply Priority Label]
    C -->|Marketing| E[Apply Marketing Label]
    C -->|Support| F[Apply Support Label]
    C -->|Newsletter| G[Apply Newsletter Label]
```

---

## Tech Stack

`n8n` `OpenAI` `Gmail`

---

## APIs Used

| API | Purpose |
|-----|---------|
| Gmail API | Email monitoring and label management |
| OpenAI API | Text classification |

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

- `Gmail label names`
- `Classification categories`
- `Classifier prompt template`

---

## Example Input

```
From: promotions@saascompany.com
Subject: 🎉 50% off all plans this week!
Body: Don't miss our biggest sale of the year...
```

---

## Example Output

```
📧 Email received from promotions@saascompany.com
🏷️ Classified as: Marketing (confidence: 0.92)
✅ Label "Marketing" applied to thread
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add multi-label support for emails spanning categories
- Implement priority scoring within each category
- Add auto-archive for low-priority classifications
- Support custom training data for classifier refinement
- Build weekly inbox analytics summary

---

## License

This workflow is released under the [MIT License](../../LICENSE).
