# ElevenLabs MCP Calendar Manager

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A Model Context Protocol (MCP) server implementation that exposes Google Calendar management capabilities as standardized tools — enabling any MCP-compatible AI agent to create, read, update, and delete calendar events, as well as check availability. This workflow acts as a calendar microservice for the MCP ecosystem.

---

## Features

- Full CRUD operations for Google Calendar events
- Availability checking across date ranges
- MCP-compliant tool interface
- Date/time utility tools for scheduling logic
- Compatible with any MCP client agent

---

## Use Cases

- Building MCP-compatible AI agents with scheduling capabilities
- Centralizing calendar management across multiple AI systems
- Creating reusable calendar microservices for voice agents
- Prototyping MCP tool integrations

---

## Workflow Overview

The workflow exposes an MCP trigger that listens for tool invocation requests from MCP clients. It provides Google Calendar tools (create event, get events, update event, delete event, check availability) and date/time utility tools. When an MCP client agent calls one of these tools, the workflow processes the request, interacts with Google Calendar, and returns the structured result through the MCP protocol.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[MCP Client] --> B[MCP Trigger]
    B --> C{Tool Selection}
    C -->|Create Event| D[Google Calendar: Create]
    C -->|Check Availability| E[Google Calendar: List]
    C -->|Delete Event| F[Google Calendar: Delete]
    D --> G[MCP Response]
    E --> G
    F --> G
```

---

## Tech Stack

`n8n` `MCP (Model Context Protocol)` `Google Calendar`

---

## APIs Used

| API | Purpose |
|-----|---------|
| MCP Protocol | Tool interface standard |
| Google Calendar API | Event management |

---

## Required Credentials

- `Google Calendar OAuth2`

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

- `Google Calendar ID`
- `MCP server configuration`
- `Default event duration`
- `Business hours for availability`

---

## Example Input

```json
{
  "tool": "create_event",
  "params": {
    "title": "Team Standup",
    "date": "2025-07-10",
    "time": "09:00",
    "duration": 30
  }
}
```

---

## Example Output

```json
{
  "status": "success",
  "event_id": "evt_abc123",
  "message": "Event 'Team Standup' created for July 10, 2025 at 9:00 AM (30 min)"
}
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add recurring event support
- Implement multi-calendar management
- Support attendee invitation and RSVP tracking
- Add conflict detection and resolution suggestions
- Build integration with video conferencing (Zoom, Meet) links

---

## License

This workflow is released under the [MIT License](../../LICENSE).
