# Retell Voice Scheduling Agent

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A voice-powered appointment scheduling system split into two specialized workflows — availability checking and appointment booking — using Retell's conversational voice AI. The separation ensures users explicitly confirm their preferred time slot before the system commits a booking, providing a natural and user-friendly scheduling experience through voice interaction.

---

## Features

- Natural voice-based appointment scheduling via Retell
- Split availability check and booking confirmation workflows
- Google Calendar integration for real-time slot management
- SerpAPI-powered context gathering for intelligent responses
- Webhook-based tool routing for Retell voice agent

---

## Use Cases

- Healthcare clinics offering voice-based appointment booking
- Service businesses automating phone-based scheduling
- Sales teams enabling voice-driven demo scheduling
- Customer service departments reducing scheduling friction

---

## Workflow Overview

**Workflow 1 (Availability Check):** When a user asks about available time slots via the Retell voice agent, a webhook triggers this workflow. The AI agent checks Google Calendar for available slots on the requested date and returns the options to the voice agent for the user to hear.

**Workflow 2 (Booking):** After the user confirms their preferred slot, the Retell voice agent triggers the booking webhook. The AI agent creates the calendar event at the confirmed date and time, and returns a booking confirmation through the voice interface.

---

## Workflow Architecture

```mermaid
flowchart TB
    subgraph Check Availability
        A[Retell Webhook] --> B[AI Agent]
        B --> C[Google Calendar: Check Slots]
        C --> D[Return Available Times]
    end
    subgraph Book Appointment
        E[Retell Webhook] --> F[AI Agent]
        F --> G[Google Calendar: Create Event]
        G --> H[Return Confirmation]
    end
```

---

## Tech Stack

`n8n` `Retell AI` `OpenAI` `Google Calendar` `SerpAPI`

---

## APIs Used

| API | Purpose |
|-----|---------|
| Retell Voice API | Conversational voice interface |
| Google Calendar API | Availability checking and event creation |
| OpenAI API | Intent understanding and response generation |
| SerpAPI | Contextual information retrieval |

---

## Required Credentials

- `Retell API Key`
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

- `Retell webhook URLs (2 endpoints)`
- `Google Calendar ID`
- `Business hours configuration`
- `Appointment duration defaults`
- `Timezone setting`

---

## Example Input

```
Caller: "Hi, I'd like to book an appointment for next Tuesday afternoon."
```

---

## Example Output

```
🗣️ Voice Agent: "I have availability on Tuesday at 2:00 PM,
   3:30 PM, and 4:00 PM. Which time works best for you?"

Caller: "Let's go with 3:30 PM."

🗣️ Voice Agent: "Perfect! I've booked your appointment for
   Tuesday at 3:30 PM. You'll receive a confirmation shortly."

✅ Calendar event created: Tuesday 3:30-4:00 PM
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add SMS/email confirmation after booking
- Implement rescheduling and cancellation via voice
- Support multiple staff calendars for routing
- Add appointment reminder calls before the meeting
- Build analytics dashboard for call volume and booking rates

---

## License

This workflow is released under the [MIT License](../../LICENSE).
