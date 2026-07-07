# ElevenLabs Voice Scheduling Agent

![Status](https://img.shields.io/badge/Status-In%20Development-yellow)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

An alternative voice-based scheduling system powered by ElevenLabs' conversational AI technology. Unlike the two-workflow Retell approach, this implementation handles both availability checking and appointment booking within a single unified workflow — streamlining the voice scheduling experience while leveraging ElevenLabs' natural-sounding voice synthesis.

---

## Features

- Unified availability check and booking in one workflow
- ElevenLabs natural voice synthesis
- Google Calendar real-time integration
- AI agent with tool-based action routing
- Webhook-based voice agent interface

---

## Use Cases

- Businesses preferring ElevenLabs voice quality for customer calls
- Companies needing a simplified single-workflow scheduling setup
- Teams evaluating voice AI platforms for appointment systems
- Customer service departments automating inbound call scheduling

---

## Workflow Overview

A webhook receives voice agent data from ElevenLabs. The AI agent processes the user's intent and selects the appropriate tool — either checking available time slots via Google Calendar or booking an appointment at a confirmed time. The agent manages the conversation flow within a single workflow, using Google Sheets for additional data lookups and SerpAPI for context gathering when needed.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[ElevenLabs Webhook] --> B[AI Agent]
    B --> C{Intent}
    C -->|Check Availability| D[Google Calendar: List Events]
    C -->|Book Meeting| E[Google Calendar: Create Event]
    D --> F[Voice Response]
    E --> F
```

---

## Tech Stack

`n8n` `ElevenLabs` `OpenAI` `Google Calendar` `SerpAPI`

---

## APIs Used

| API | Purpose |
|-----|---------|
| ElevenLabs Conversational API | Voice agent interface |
| Google Calendar API | Appointment management |
| OpenAI API | Intent processing |
| SerpAPI | Contextual information |

---

## Required Credentials

- `ElevenLabs API Key`
- `OpenAI API Key`
- `Google Calendar OAuth2`
- `SerpAPI Key`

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

- `ElevenLabs webhook URL`
- `Google Calendar ID`
- `Business hours`
- `Timezone (known issue)`
- `Appointment slot duration`

---

## Example Input

```
Caller: "Do you have any openings this Friday morning?"
```

---

## Example Output

```
🗣️ Voice Agent: "Yes, we have openings on Friday at
   9:00 AM, 10:30 AM, and 11:00 AM.
   Would you like to book one of these?"

✅ Availability checked: 3 slots found
```

---

## Status

🟡 In Development

---

## Future Improvements

- Resolve timezone configuration issues
- Add separate tool endpoints for cleaner architecture
- Implement call recording and transcription logging
- Support custom voice personas per business
- Add multi-language support for international callers

---

## License

This workflow is released under the [MIT License](../../LICENSE).
