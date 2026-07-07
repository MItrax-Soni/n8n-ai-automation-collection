# YouTube Channel Automator

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

An automated YouTube channel management workflow that detects newly uploaded videos, generates platform-optimized promotional content using AI, and distributes it across multiple social channels — including Discord, Slack, and Twitter/X. The system eliminates the manual effort of cross-platform promotion after each video upload.

---

## Features

- Automatic detection of new YouTube video uploads
- AI-generated promotional content per platform
- Multi-channel distribution (Discord, Slack, Twitter/X)
- Google Sheets logging of all promotions
- Configurable post length and format per platform

---

## Use Cases

- YouTubers automating video promotion across platforms
- Content teams coordinating multi-channel announcements
- Marketing managers distributing company video content
- Communities staying updated on new channel uploads

---

## Workflow Overview

The workflow runs on a schedule, checking for the latest YouTube video upload. When a new video is detected, the URL and metadata are extracted. OpenAI generates tailored promotional content for each target platform, accounting for character limits and format preferences. The content is then distributed to Discord, Slack, and Twitter/X, while all promotional activities are logged to a Google Sheet for tracking.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Schedule Trigger] --> B[YouTube: Fetch Latest]
    B --> C[AI: Generate Content]
    C --> D[Discord Post]
    C --> E[Slack Message]
    C --> F[Twitter/X Post]
    C --> G[Google Sheets Log]
```

---

## Tech Stack

`n8n` `OpenAI` `YouTube API` `Discord` `Slack` `Google Sheets`

---

## APIs Used

| API | Purpose |
|-----|---------|
| YouTube Data API | Video detection and metadata |
| OpenAI API | Promotional content generation |
| Discord API | Server channel posting |
| Slack API | Workspace messaging |
| Google Sheets API | Activity logging |

---

## Required Credentials

- `YouTube API Key / OAuth2`
- `OpenAI API Key`
- `Discord Bot Token`
- `Slack OAuth2`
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

- `YouTube channel ID`
- `Discord channel ID`
- `Slack channel name`
- `Content style per platform`
- `Posting schedule`

---

## Example Input

```
New video detected:
  Title: "Build AI Agents in 10 Minutes"
  URL: https://youtube.com/watch?v=xyz789
  Duration: 12:34
```

---

## Example Output

```
📺 New video detected!
📤 Distributed to:
   Discord (#announcements): ✅ Posted
   Slack (#content): ✅ Posted
   Twitter/X: ✅ Posted
📋 Logged to Google Sheets
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add Instagram and LinkedIn as distribution channels
- Implement thumbnail customization per platform
- Support video clip extraction for short-form content
- Add engagement tracking across distributed posts
- Build automated comment response for YouTube

---

## License

This workflow is released under the [MIT License](../../LICENSE).
