# LinkedIn Content Creator

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

An AI-powered LinkedIn content generation engine that transforms topic prompts into publish-ready LinkedIn posts. The workflow reads prompts from a Google Sheet, conducts web research using Tavily for current information, and leverages OpenAI to craft engaging, platform-optimized content — automatically storing the finished posts for scheduling.

---

## Features

- Prompt-driven LinkedIn content generation
- Web research integration via Tavily for current data
- AI-optimized post formatting for LinkedIn engagement
- Google Sheets-based content queue management
- Status tracking for content pipeline (to-do → completed)

---

## Use Cases

- Thought leaders maintaining consistent LinkedIn presence
- Marketing teams scaling LinkedIn content production
- Agencies managing LinkedIn content for multiple clients
- Professionals building personal brand through regular posting

---

## Workflow Overview

The workflow monitors a Google Sheet for prompts marked as 'to-do'. When found, the prompt is sent to the Tavily API for web research to gather current articles and data points on the topic. The research results and original prompt are then passed to an OpenAI-powered AI agent that crafts a LinkedIn-optimized post. The finished content is stored back in the Google Sheet with updated status.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Google Sheets] --> B[Read Prompts]
    B --> C[Tavily Research]
    C --> D[AI Content Generation]
    D --> E[Google Sheets Output]
```

---

## Tech Stack

`n8n` `OpenAI` `Tavily` `Google Sheets`

---

## APIs Used

| API | Purpose |
|-----|---------|
| Tavily API | Web research and article discovery |
| OpenAI API | Content generation and formatting |
| Google Sheets API | Content queue management |

---

## Required Credentials

- `Tavily API Key`
- `OpenAI API Key`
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

- `Google Sheet ID`
- `Prompt column name`
- `Output column name`
- `Content style/tone prompt`
- `Post length preferences`

---

## Example Input

```
Prompt: Write about the impact of Google's VEO3 model on video content creation
```

---

## Example Output

```
🔍 Research: 5 articles found via Tavily
✍️ Post generated (287 words):

"Google just dropped VEO3 — and the video content landscape
will never be the same.

Here's why every content creator should pay attention:

1️⃣ Text-to-video in seconds...
...

♻️ Repost if this resonated.
💬 What's your take on AI-generated video?"

💾 Saved to Google Sheets (Status: completed)
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add LinkedIn API integration for direct posting
- Implement engagement analytics tracking
- Support image generation for visual posts
- Add multi-format output (carousel, article, poll)
- Build A/B testing for post variations

---

## License

This workflow is released under the [MIT License](../../LICENSE).
