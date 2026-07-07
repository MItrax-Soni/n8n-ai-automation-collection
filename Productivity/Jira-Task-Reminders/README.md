# Jira Task Reminders via Slack

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A scheduled productivity workflow that runs every weekday morning, fetches incomplete tasks from Jira, matches assignees to their Slack accounts, and delivers personalized task reminder direct messages — ensuring team members start each day with a clear view of their priorities and deadlines.

---

## Features

- Weekday scheduling (9:00 AM automated execution)
- Jira task fetching with completion status filtering
- User matching between Jira emails and Slack profiles
- Personalized Slack DMs with task details and due dates
- Automatic filtering of completed tasks

---

## Use Cases

- Engineering teams maintaining daily task awareness
- Project managers ensuring no tasks fall through cracks
- Remote teams needing automated standup preparation
- Agile teams tracking sprint task completion

---

## Workflow Overview

The workflow triggers every weekday at 9:00 AM via a schedule node. It fetches all tasks from a specified Jira project, filters out items marked as 'Done', and retrieves the remaining incomplete tasks. A mapping node matches Jira user emails with Slack user profiles. For each match, a personalized Slack direct message is composed containing the user's assigned tasks, due dates, and priority levels, then delivered via the Slack API.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Schedule: 9 AM Weekdays] --> B[Jira: Fetch Tasks]
    B --> C[Filter: Remove Done]
    C --> D[Match: Jira Email → Slack User]
    D --> E[Compose: Task Summary]
    E --> F[Slack: Send DM]
```

---

## Tech Stack

`n8n` `Jira` `Slack`

---

## APIs Used

| API | Purpose |
|-----|---------|
| Jira API | Task retrieval and status filtering |
| Slack API | User lookup and direct messaging |

---

## Required Credentials

- `Jira API Token`
- `Slack OAuth2`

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

- `Jira project key`
- `Schedule time and timezone`
- `Jira-to-Slack email mapping`
- `Message template`
- `Task priority threshold`

---

## Example Input

```
⏰ Schedule triggered: Monday 9:00 AM
📋 Jira Project: PROJ-ALPHA
```

---

## Example Output

```
📋 Tasks fetched: 24
✅ Completed (filtered): 16
📤 Reminders sent to 5 team members:

@john: 3 tasks (1 overdue)
   - PROJ-42: Update API docs (Due: Today)
   - PROJ-51: Review PR #123 (Due: Wed)
   - PROJ-55: Deploy staging (Due: Fri)

@sarah: 2 tasks
   - PROJ-48: Design mockups (Due: Thu)
   - PROJ-52: Client feedback (Due: Fri)
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add overdue task escalation to managers
- Implement task completion tracking over time
- Support multiple Jira projects in one workflow
- Add Slack interactive buttons for quick task updates
- Build weekly productivity summary reports

---

## License

This workflow is released under the [MIT License](../../LICENSE).
