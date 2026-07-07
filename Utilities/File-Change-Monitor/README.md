# File Change Monitor

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A file monitoring and alerting system that accepts file uploads through a web form, tracks changes on an hourly schedule, and sends real-time notifications through SIGNL4 when issues are detected. The workflow uses AI to extract structured information from file contents and manages alert lifecycle (create and resolve) based on status fields.

---

## Features

- Web form-based file upload interface
- Hourly scheduled file change monitoring
- AI-powered file content extraction (GPT-4o-Mini)
- SIGNL4 alert creation and resolution
- Status-based alert lifecycle management

---

## Use Cases

- Operations teams monitoring critical configuration files
- Compliance departments tracking document changes
- IT teams receiving alerts on system file modifications
- DevOps teams monitoring deployment manifests

---

## Workflow Overview

A web form captures file uploads, which are saved to disk. A cron scheduler runs hourly to check for changes. The file is read and processed by an AI information extractor (GPT-4o-Mini) that parses the content to extract a Body field, Done status, and EventID. Conditional logic evaluates the Done status: if the issue is active, a SIGNL4 alert is created with the extracted details; if resolved, the corresponding alert is closed using the EventID.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Form Upload] --> B[Save to Disk]
    B --> C[Hourly Cron Check]
    C --> D[Read File]
    D --> E[AI: Extract Fields]
    E --> F{Done Status?}
    F -->|Active| G[SIGNL4: Create Alert]
    F -->|Resolved| H[SIGNL4: Resolve Alert]
```

---

## Tech Stack

`n8n` `OpenAI GPT-4o-Mini` `SIGNL4`

---

## APIs Used

| API | Purpose |
|-----|---------|
| OpenAI API | File content extraction |
| SIGNL4 API | Alert management |

---

## Required Credentials

- `OpenAI API Key`
- `SIGNL4 API Key`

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

- `File storage path`
- `Cron schedule expression`
- `SIGNL4 team configuration`
- `Extraction prompt template`

---

## Example Input

```
Uploaded file: server_status.txt
Content: "Server CPU at 95%. Status: Active. EventID: EVT-001"
```

---

## Example Output

```
🔍 File analyzed:
   Body: Server CPU at 95%
   Status: Active
   EventID: EVT-001

🚨 SIGNL4 Alert created:
   Title: Server CPU at 95%
   Priority: High
   EventID: EVT-001
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add support for monitoring multiple files simultaneously
- Implement file diff comparison for change detection
- Support additional alert channels (PagerDuty, OpsGenie)
- Add file versioning and change history tracking
- Build customizable monitoring schedules per file

---

## License

This workflow is released under the [MIT License](../../LICENSE).
