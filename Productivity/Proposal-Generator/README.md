# Proposal Generator

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

An AI-powered sales proposal automation system that collects project requirements through a web form, generates professional proposal content using OpenAI, and populates a Google Slides template with the structured output — including problem summaries, solution headings, scope descriptions, and investment details. The workflow produces polished, presentation-ready proposals in minutes.

---

## Features

- Web form-based requirement collection
- AI-generated proposal content (problems, solutions, scope)
- Google Slides template auto-population
- Structured output with multiple content sections
- Presentation-ready professional formatting

---

## Use Cases

- Sales teams generating client proposals rapidly
- Agencies responding to RFPs with professional decks
- Consultants creating custom project proposals
- Freelancers scaling proposal creation for multiple leads

---

## Workflow Overview

A web form trigger captures project details including client problem description and proposed solutions. The data is sent to OpenAI, which generates structured content — proposal title, problem summary, three solution headings with descriptions, scope items, investment details, and a thank-you note. A Google Slides template is then updated by replacing placeholder keywords with the AI-generated content, producing a polished, branded proposal deck.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Form Submission] --> B[OpenAI: Generate Content]
    B --> C[Structure Output]
    C --> D[Google Slides: Replace Placeholders]
    D --> E[Ready Proposal Deck]
```

---

## Tech Stack

`n8n` `OpenAI` `Google Slides`

---

## APIs Used

| API | Purpose |
|-----|---------|
| OpenAI API | Proposal content generation |
| Google Slides API | Template population and formatting |

---

## Required Credentials

- `OpenAI API Key`
- `Google OAuth2`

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

- `Google Slides template ID`
- `Placeholder keyword mappings`
- `Company branding details`
- `Default pricing structure`

---

## Example Input

```json
{
  "client": "TechStart Inc.",
  "problem": "Manual customer onboarding taking 2 weeks",
  "solution": "Automated AI-driven onboarding pipeline",
  "budget_range": "$5,000 - $10,000"
}
```

---

## Example Output

```
📊 Proposal generated for TechStart Inc.
📝 Sections created:
   ✅ Title: AI-Powered Customer Onboarding Automation
   ✅ Problem Summary (1 paragraph)
   ✅ 3 Solution Headings with descriptions
   ✅ Scope of Work (3 items)
   ✅ Investment: $7,500
   ✅ Thank You & Next Steps
📎 Google Slides deck ready for presentation
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add PDF export option alongside Google Slides
- Implement proposal versioning and comparison
- Support multiple proposal templates by industry
- Add client-facing proposal review portal
- Build win/loss tracking with CRM integration

---

## License

This workflow is released under the [MIT License](../../LICENSE).
