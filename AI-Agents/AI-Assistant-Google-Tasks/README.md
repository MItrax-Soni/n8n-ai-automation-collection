# AI Assistant with Google Tasks

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A conversational AI assistant accessible via Telegram that interprets natural language instructions to manage Google Tasks — creating, updating, deleting, and listing tasks through intuitive chat commands. The system bridges conversational messaging with structured task management, enabling users to manage their productivity pipeline without leaving their preferred chat interface.

---

## Features

- Natural language task management via Telegram
- Create, update, delete, and list Google Tasks
- Context-aware AI interpretation of user intent
- Support for due dates and task descriptions
- Telegram notification confirmations for actions

---

## Use Cases

- Professionals managing daily task lists through mobile chat
- Teams coordinating task assignments via Telegram groups
- Individuals preferring voice-to-text task creation
- Productivity workflows requiring chat-based interfaces

---

## Workflow Overview

The workflow is triggered by incoming Telegram messages. The AI agent node processes the natural language input, determines the user's intent (create, delete, update, or list tasks), and invokes the corresponding Google Tasks API operation. Results and confirmations are formatted and sent back to the user via Telegram, providing a seamless conversational task management experience.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Telegram Message] --> B[AI Agent]
    B --> C{Intent Detection}
    C -->|Create| D[Google Tasks: Create]
    C -->|Delete| E[Google Tasks: Delete]
    C -->|List| F[Google Tasks: List]
    D --> G[Telegram Confirmation]
    E --> G
    F --> G
```

---

## Tech Stack

`n8n` `OpenAI` `Google Tasks` `Telegram`

---

## APIs Used

| API | Purpose |
|-----|---------|
| Google Tasks API | Task CRUD operations |
| OpenAI API | Natural language understanding |
| Telegram Bot API | User interaction interface |

---

## Required Credentials

- `Google OAuth2`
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

- `Google Tasks list ID`
- `AI system prompt`
- `Telegram bot username`

---

## Example Input

```
User: Create a task for lunch meeting with the design team on Friday at 1pm
```

---

## Example Output

```
✅ Task created successfully!
📋 Title: Lunch meeting with design team
📅 Due: Friday, 1:00 PM
📝 Added to your default task list
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add recurring task support with natural language scheduling
- Implement task priority levels and color coding
- Support Google Calendar integration for time-blocked tasks
- Add task completion streaks and productivity analytics
- Enable multi-list management through conversation

---

## License

This workflow is released under the [MIT License](../../LICENSE).
