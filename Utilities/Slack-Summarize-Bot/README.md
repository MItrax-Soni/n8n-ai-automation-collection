# Slack Summarize Bot

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

An AI-powered Slack assistant that monitors workspace messages for specific mentions (e.g., @mitrax), summarizes the conversation context using OpenAI, and automatically forwards the summary to a designated channel — enabling team members to stay informed without reading through entire message threads.

---

## Features

- Mention-based trigger (configurable @handle detection)
- AI-powered message summarization via OpenAI
- Automatic summary forwarding to designated channels
- Conversation context memory for coherent summaries
- Bot message filtering to prevent loops

---

## Use Cases

- Team leads staying updated on relevant conversations
- Cross-functional teams routing important discussions
- Managers receiving automated briefings from channels
- Teams creating searchable conversation summaries

---

## Workflow Overview

A Slack trigger monitors all messages in the workspace. Incoming messages are checked for specific mentions (e.g., '@mitrax'). If a mention is detected, the message and surrounding context are sent to an OpenAI-powered agent with conversation memory. The agent generates a concise summary which is then posted to a specified Slack channel.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Slack Message Trigger] --> B{Contains @mention?}
    B -->|Yes| C[OpenAI: Summarize]
    B -->|No| D[Skip]
    C --> E[Slack: Post Summary]
```

---

## Tech Stack

`n8n` `OpenAI` `Slack`

---

## APIs Used

| API | Purpose |
|-----|---------|
| Slack API | Message monitoring and posting |
| OpenAI API | Content summarization |

---

## Required Credentials

- `Slack OAuth2 (Bot Token)`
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

- `Monitored mention handle`
- `Summary target channel`
- `Summarization prompt`
- `Message context window size`

---

## Example Input

```
#engineering channel:
@mitrax Can you review the deployment pipeline changes?
We've updated the CI/CD config to support multi-region...
```

---

## Example Output

```
📤 Summary posted to #summaries:
"Team requests review of deployment pipeline changes.
CI/CD config updated for multi-region support.
Action needed: Pipeline review by mitrax."
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add thread-level summarization support
- Implement scheduled daily/weekly channel digests
- Support multiple mention handles
- Add summary archiving to a knowledge base
- Build interactive summary refinement via Slack buttons

---

## License

This workflow is released under the [MIT License](../../LICENSE).
