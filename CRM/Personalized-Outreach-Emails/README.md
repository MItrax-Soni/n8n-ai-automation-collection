# Personalized Outreach Email Generator

![Status](https://img.shields.io/badge/Status-In%20Development-yellow)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

An AI-powered sales email personalization engine that analyzes historical email conversations with prospects, builds detailed customer personas using AI information extraction, and generates hyper-personalized sales emails tailored to each prospect's goals, preferences, and buying behavior. Drafts are saved to Gmail for human review before sending.

---

## Features

- Historical email analysis for customer persona building
- AI-powered behavioral trait and goal extraction
- Hyper-personalized sales email generation
- Gmail draft creation for human-in-the-loop review
- GoHighLevel CRM integration for contact management

---

## Use Cases

- Sales teams crafting personalized follow-up sequences
- Account managers re-engaging dormant prospects
- Business development teams running targeted outreach
- Agencies personalizing client communications at scale

---

## Workflow Overview

The workflow processes contacts one by one using batch splitting. For each contact, it retrieves basic details from GoHighLevel CRM and fetches all past email conversations from Gmail. An AI information extractor analyzes the email history to build a detailed customer persona — covering goals, preferences, and buying behavior. A second AI node then generates a personalized sales email leveraging the persona data and product pitch. The draft is saved to Gmail for manual review.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Contact List] --> B[SplitInBatches]
    B --> C[GoHighLevel: Get Details]
    C --> D[Gmail: Fetch History]
    D --> E[AI: Build Persona]
    E --> F[AI: Generate Email]
    F --> G[Gmail: Save Draft]
```

---

## Tech Stack

`n8n` `OpenAI` `Gmail` `GoHighLevel`

---

## APIs Used

| API | Purpose |
|-----|---------|
| GoHighLevel API | Contact data retrieval |
| Gmail API | Email history and draft management |
| OpenAI API | Persona extraction and email generation |

---

## Required Credentials

- `GoHighLevel API Key`
- `Gmail OAuth2`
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

- `GoHighLevel pipeline/contact list`
- `Product pitch template`
- `Persona extraction prompt`
- `Email generation prompt`
- `Batch size`

---

## Example Input

```json
{
  "contact_name": "Michael Torres",
  "email": "michael@enterprise.co",
  "product_pitch": "AI-powered CRM automation suite"
}
```

---

## Example Output

```
📧 Contact: Michael Torres
🔍 Email history: 8 conversations analyzed
👤 Persona built:
   Goal: Reduce manual data entry
   Pain: Current CRM lacks automation
   Behavior: Researches before buying
✍️ Personalized email generated (312 words)
💾 Draft saved to Gmail
```

---

## Status

🟡 In Development

---

## Future Improvements

- Add send-time optimization based on open rate data
- Implement multi-touch sequence generation
- Support A/B testing of personalization strategies
- Add response tracking and sequence adaptation
- Build persona accuracy scoring and refinement

---

## License

This workflow is released under the [MIT License](../../LICENSE).
