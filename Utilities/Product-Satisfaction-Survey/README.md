# Product Satisfaction Survey Bot

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

An interactive survey system powered by Telegram that conducts product satisfaction surveys using dynamically loaded questions from Google Sheets. The bot tracks conversation state via Redis, evaluates responses using AI classification, generates intelligent follow-up questions when deeper insight is needed, and compiles all interactions into structured analytics.

---

## Features

- Telegram-based interactive survey experience
- Dynamic question loading from Google Sheets
- Redis-powered session state management
- AI-classified response evaluation for follow-up triggers
- AI-generated probing follow-up questions
- Structured response logging to Google Sheets

---

## Use Cases

- Product teams conducting user satisfaction surveys
- Customer success departments gathering feedback
- Market researchers running interactive questionnaires
- QA teams collecting user experience reports

---

## Workflow Overview

A Telegram trigger activates on user messages. Bot commands (/start, /next) are detected via a switch node. Redis manages session state, tracking which question is currently active. Questions are dynamically pulled from a Google Sheet. Each user response is evaluated by an AI classifier to determine if a follow-up is warranted. If deeper insight is needed, an AI agent generates probing questions and continues the conversation. All interactions (question, response, follow-ups) are compiled and stored in Google Sheets. The survey concludes with a completion message after all questions are answered.

---

## Workflow Architecture

```mermaid
flowchart TB
    A[Telegram: /start] --> B[Redis: Init Session]
    B --> C[Load Question from Sheet]
    C --> D[Send Question]
    D --> E[User Response]
    E --> F[AI Classifier]
    F -->|Needs Follow-up| G[AI: Probing Question]
    F -->|Sufficient| H[Save Response]
    G --> E
    H --> I{More Questions?}
    I -->|Yes| C
    I -->|No| J[Survey Complete]
```

---

## Tech Stack

`n8n` `OpenAI` `Telegram` `Redis` `Google Sheets`

---

## APIs Used

| API | Purpose |
|-----|---------|
| Telegram Bot API | Survey delivery interface |
| OpenAI API | Response classification and follow-up generation |
| Redis | Session state management |
| Google Sheets API | Question source and response storage |

---

## Required Credentials

- `Telegram Bot Token`
- `OpenAI API Key`
- `Redis connection credentials`
- `Google Sheets OAuth2`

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

- `Telegram bot username`
- `Redis host and port`
- `Questions Google Sheet ID`
- `Response storage Sheet ID`
- `Classification threshold for follow-ups`

---

## Example Input

```
User: /start
Bot: How would you rate our customer support experience?
User: It was okay, nothing special.
```

---

## Example Output

```
🤖 I'd love to understand more. What specific aspects
   of our support could we improve?

User: Response times were slow and I had to repeat my issue.

🤖 Thank you for that feedback! Moving to the next question...

📊 Response logged:
   Q: Customer support rating
   A: Okay, nothing special
   Follow-up: Slow response times, issue repetition
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add survey branching logic based on response sentiment
- Implement multi-language survey support
- Support image and rating scale question types
- Build real-time survey analytics dashboard
- Add automated report generation at survey completion

---

## License

This workflow is released under the [MIT License](../../LICENSE).
