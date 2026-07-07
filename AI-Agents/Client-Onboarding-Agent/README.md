# Client Onboarding Agent

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A multi-agent onboarding system that automates the complete client welcome sequence — from initial form submission through personalized welcome emails, automated Terms of Service contract generation, and internal team notifications. The workflow eliminates manual touchpoints in the onboarding pipeline, ensuring every new client receives a consistent and professional first impression.

---

## Features

- Form-triggered automated onboarding pipeline
- Personalized welcome email generation
- AI-powered Terms of Service contract drafting
- Gmail draft creation for review before sending
- Slack notification to internal team with contract details

---

## Use Cases

- Agencies onboarding new clients at scale
- SaaS companies automating trial-to-paid conversions
- Freelancers standardizing client intake processes
- Legal teams automating contract generation

---

## Workflow Overview

When a prospective client submits a form, the workflow immediately dispatches a personalized welcome email. After a configurable delay, the system leverages AI to generate a Terms of Service contract tailored to the client's submission data. The contract is saved as a Gmail draft for manual review, and its contents are simultaneously forwarded to a designated Slack channel for team visibility.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Form Submission] --> B[Welcome Email]
    B --> C[Wait Period]
    C --> D[AI Contract Generation]
    D --> E[Gmail Draft]
    D --> F[Slack Notification]
```

---

## Tech Stack

`n8n` `OpenAI` `Gmail` `Slack`

---

## APIs Used

| API | Purpose |
|-----|---------|
| OpenAI API | Contract content generation |
| Gmail API | Email drafts and sending |
| Slack API | Internal team notifications |

---

## Required Credentials

- `OpenAI API Key`
- `Gmail OAuth2`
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

- `Form field mappings`
- `Welcome email template`
- `TOS contract template`
- `Slack channel ID`
- `Wait period duration`

---

## Example Input

```json
{
  "client_name": "TechStart Inc.",
  "email": "founder@techstart.io",
  "service_type": "AI Automation Consulting",
  "project_scope": "CRM integration and lead automation"
}
```

---

## Example Output

```
📧 Welcome email sent to founder@techstart.io
📄 TOS contract generated (3 sections, 1,200 words)
📝 Gmail draft created — pending review
💬 Slack notification posted to #new-clients
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add e-signature integration (DocuSign / HelloSign)
- Implement multi-step onboarding with progress tracking
- Add CRM record creation upon contract acceptance
- Support custom branding for welcome emails
- Include automated project kickoff scheduling

---

## License

This workflow is released under the [MIT License](../../LICENSE).
