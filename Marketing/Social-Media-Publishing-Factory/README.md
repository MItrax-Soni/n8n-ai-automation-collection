# Social Media Publishing Factory

![Status](https://img.shields.io/badge/Status-In%20Development-yellow)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A fully automated AI-powered content factory that generates platform-specific social media posts for Twitter, Instagram, Facebook, LinkedIn, Threads, and YouTube Shorts. The system uses a Router Agent to select the target platform, generates both text and images, and publishes content across multiple channels — creating a complete content production pipeline from a single chat prompt.

---

## Features

- Multi-platform content generation (6 platforms)
- AI Router Agent for intelligent platform selection
- Dynamic system prompts from Google Docs templates
- AI image generation via Pollinations
- Automated image hosting via imgbb + Google Drive backup
- Platform-specific formatting and JSON schemas

---

## Use Cases

- Social media managers maintaining presence across platforms
- Agencies producing content for multiple client accounts
- Marketing teams running coordinated cross-platform campaigns
- Solopreneurs automating their entire social media workflow

---

## Workflow Overview

A chat trigger receives a content prompt from the user. The Router Agent analyzes the prompt and determines the best target platform(s). Each platform has a dedicated sub-workflow that pulls platform-specific system prompts and JSON schemas from Google Docs. OpenAI generates the post text and an image prompt. The image is created via Pollinations, uploaded to imgbb for hosting, and backed up to Google Drive. The complete post (text + image) is stored, emailed, and optionally published directly via platform APIs.

---

## Workflow Architecture

```mermaid
flowchart TB
    A[Chat Prompt] --> B[Router Agent]
    B --> C{Platform}
    C -->|Twitter| D[Twitter Generator]
    C -->|Instagram| E[Instagram Generator]
    C -->|LinkedIn| F[LinkedIn Generator]
    C -->|Facebook| G[Facebook Generator]
    D --> H[AI: Text + Image Prompt]
    E --> H
    F --> H
    G --> H
    H --> I[Pollinations: Image]
    I --> J[imgbb Upload]
    J --> K[Publish / Store]
```

---

## Tech Stack

`n8n` `OpenAI` `Pollinations` `imgbb` `Google Docs` `Google Drive` `Gmail` `Twitter API` `Facebook Graph API` `LinkedIn API`

---

## APIs Used

| API | Purpose |
|-----|---------|
| OpenAI API | Content and image prompt generation |
| Pollinations API | AI image generation |
| imgbb API | Image hosting |
| Google Docs API | System prompt templates |
| Google Drive API | Image backup storage |
| Gmail API | Content delivery |
| Twitter API | Direct posting (optional) |
| Facebook Graph API | Direct posting (optional) |
| LinkedIn API | Direct posting (optional) |

---

## Required Credentials

- `OpenAI API Key`
- `Google OAuth2`
- `imgbb API Key`
- `Twitter API Keys (optional)`
- `Facebook Page Access Token (optional)`
- `LinkedIn OAuth2 (optional)`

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

- `Google Docs IDs for system prompts`
- `Platform-specific JSON schemas`
- `Default posting platforms`
- `Image style preferences`
- `Brand guidelines document ID`

---

## Example Input

```
User: Create a post about our new AI chatbot feature launch
Target: LinkedIn
```

---

## Example Output

```
🎯 Platform selected: LinkedIn
✍️ Post generated (312 words, professional tone)
🎨 Image prompt: "Futuristic AI chatbot interface..."
🖼️ Image generated and uploaded to imgbb
💾 Backed up to Google Drive
📤 Post ready for LinkedIn publishing
```

---

## Status

🟡 In Development

---

## Future Improvements

- Add Threads and YouTube Shorts API integration
- Implement content calendar with scheduled posting
- Support brand voice customization per client
- Add hashtag research and optimization
- Build engagement analytics dashboard across platforms

---

## License

This workflow is released under the [MIT License](../../LICENSE).
