# Client Consultation CoPilot

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

An end-to-end consultation management system that orchestrates the entire client engagement lifecycle — from payment processing and CRM onboarding through automated research and consultation guide generation, to post-call transcript analysis and follow-up drafting. The workflow replaces hours of manual preparation with intelligent automation, enabling consultants to focus exclusively on delivering value during live sessions.

---

## Features

- Automated Stripe payment verification and CRM record creation
- Pre-consultation client research using AI-powered industry analysis
- Dynamic consultation guide generation from form submissions
- Post-call transcript extraction with quality scoring and critique
- Automated follow-up email drafting with approval workflow via Slack

---

## Use Cases

- Consulting firms streamlining client onboarding and preparation
- Freelance professionals automating pre-call research
- Agencies needing post-meeting summaries and follow-ups
- Sales teams requiring automated consultation workflows

---

## Workflow Overview

The workflow begins when a Stripe payment is confirmed, triggering CRM record creation in Airtable or Notion. A confirmation email is sent to the client containing a Paperform link for data collection. Upon form submission, the system researches the client's industry and company profile, then compiles a custom consultation guide. After the Zoom session concludes, the video is downloaded, transcribed, and analyzed — extracting key questions, generating a performance critique, and drafting a follow-up email that awaits consultant approval before dispatch.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Stripe Payment] --> B[CRM Record]
    B --> C[Client Email]
    C --> D[Paperform]
    D --> E[AI Research]
    E --> F[Consultation Guide]
    F --> G[Zoom Call]
    G --> H[Transcript Analysis]
    H --> I[Follow-up Email]
```

---

## Tech Stack

`n8n` `OpenAI` `Stripe` `Airtable` `Notion` `Paperform` `Calendly` `Zoom` `Gmail` `Slack`

---

## APIs Used

| API | Purpose |
|-----|---------|
| Stripe API | Payment processing and verification |
| Airtable / Notion API | CRM record management |
| Paperform API | Client data collection forms |
| Calendly API | Session scheduling |
| OpenAI API | Research synthesis and content generation |
| Gmail API | Email communication and drafts |
| Slack API | Internal approval notifications |

---

## Required Credentials

- `Stripe API Key`
- `Airtable / Notion API Key`
- `OpenAI API Key`
- `Gmail OAuth2`
- `Slack OAuth2`
- `Calendly API Key`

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

- `CRM database/table ID`
- `Paperform form URL`
- `Calendly event type`
- `Slack approval channel`
- `Email template content`

---

## Example Input

```json
{
  "payment_id": "pi_3abc123",
  "client_name": "Acme Corp",
  "industry": "SaaS",
  "company_url": "https://acme.com",
  "consultation_topic": "AI workflow automation"
}
```

---

## Example Output

```
✅ Payment verified — $250.00
📋 CRM record created in Airtable
📧 Welcome email sent to client@acme.com
📄 Consultation guide generated (12 pages)
🎥 Post-call transcript: 2,340 words analyzed
📊 Call quality score: 8.5/10
📨 Follow-up draft ready for review in #approvals
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add multi-language transcript support via Whisper API
- Integrate calendar availability checking before scheduling
- Build a client portal dashboard for consultation history
- Add sentiment analysis on call transcripts
- Support recurring consultation packages with auto-renewal

---

## License

This workflow is released under the [MIT License](../../LICENSE).
