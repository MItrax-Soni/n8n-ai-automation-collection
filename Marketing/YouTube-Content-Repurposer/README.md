# YouTube Content Repurposer

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A content repurposing pipeline that transforms YouTube videos into social media-ready posts by extracting video transcripts via Apify, cleaning the raw captions, summarizing the content with AI, and storing the repurposed material in Google Sheets for cross-platform distribution.

---

## Features

- Batch YouTube video transcript extraction via Apify
- Raw caption cleaning and text normalization
- AI-powered content summarization for social media
- Google Sheets-based content queue with video links
- Scheduled or manual batch processing

---

## Use Cases

- Content creators repurposing long-form video into social posts
- Marketing teams extracting key messages from webinars
- Agencies converting client YouTube content into blog posts
- Social media managers maintaining multi-platform presence

---

## Workflow Overview

The workflow reads YouTube video URLs from a Google Sheet and processes them in batches. Each URL is sent to an Apify scraper to extract the video's captions/transcript. The raw caption data is cleaned through a markdown processing node, then passed to an OpenAI chain for summarization into concise, social media-optimized content. The final output is stored back in the Google Sheet alongside the original video link.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Google Sheets URLs] --> B[Loop: Batch Process]
    B --> C[Apify: Scrape Video]
    C --> D[Extract Captions]
    D --> E[Clean Text]
    E --> F[AI Summarize]
    F --> G[Google Sheets Output]
```

---

## Tech Stack

`n8n` `OpenAI` `Apify` `Google Sheets` `Gmail`

---

## APIs Used

| API | Purpose |
|-----|---------|
| Apify API | YouTube video scraping and caption extraction |
| OpenAI API | Content summarization |
| Google Sheets API | Input/output management |

---

## Required Credentials

- `Apify API Token`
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

- `Google Sheet ID with YouTube URLs`
- `Apify actor ID`
- `Summarization prompt template`
- `Output format preferences`

---

## Example Input

```
https://youtube.com/watch?v=abc123
https://youtube.com/watch?v=def456
```

---

## Example Output

```
🎥 Video 1: "10 AI Tools You Need in 2025"
   📝 Transcript: 3,450 words extracted
   ✂️ Summary: 280-word social post generated
   💾 Saved to Sheet Row 12

🎥 Video 2: "Build Your First AI Agent"
   📝 Transcript: 2,100 words extracted
   ✂️ Summary: 245-word social post generated
   💾 Saved to Sheet Row 13
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add multi-format output (Twitter thread, LinkedIn post, blog)
- Implement thumbnail extraction for visual content
- Support playlist-level batch processing
- Add content scheduling with social media APIs
- Build key quote extraction for visual carousels

---

## License

This workflow is released under the [MIT License](../../LICENSE).
