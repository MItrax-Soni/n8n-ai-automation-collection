# Instagram Reel Transcriber

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A batch transcript generation system for Instagram Reels that takes an Instagram username, scrapes all associated Reels using Apify, downloads each video, transcribes the audio using OpenAI's Whisper API, and stores the transcripts alongside reel URLs in a Google Sheet — enabling content analysis, repurposing, and archival.

---

## Features

- Username-based bulk Instagram Reel scraping
- Video download and audio extraction
- OpenAI Whisper-powered transcription
- Batch processing with loop-based execution
- Google Sheets output with reel URL mapping

---

## Use Cases

- Content creators analyzing their Reel performance
- Marketing teams repurposing influencer content
- Researchers studying social media content trends
- Brands monitoring competitor Reel content

---

## Workflow Overview

The workflow takes an Instagram username as input, scrapes all associated Reel URLs using an Apify actor, and processes them in batches. For each Reel, the video URL is used to download the media, which is then fed to OpenAI's Whisper API for speech-to-text transcription. The resulting transcript, along with the original Instagram URL and video URL, is stored in a designated Google Sheet.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Instagram Username] --> B[Apify: Scrape Reels]
    B --> C[Loop: Each Reel]
    C --> D[Download Video]
    D --> E[Whisper: Transcribe]
    E --> F[Google Sheets Output]
```

---

## Tech Stack

`n8n` `Apify` `OpenAI Whisper` `Google Sheets` `RapidAPI`

---

## APIs Used

| API | Purpose |
|-----|---------|
| Apify API | Instagram Reel scraping |
| OpenAI Whisper API | Audio transcription |
| Google Sheets API | Transcript storage |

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

- `Target Instagram username`
- `Apify actor ID`
- `Google Sheet ID`
- `Output tab name`
- `Whisper language setting`

---

## Example Input

```
Instagram Username: @techinfluencer
```

---

## Example Output

```
🔍 Scraping Reels for @techinfluencer...
📹 Found 23 Reels

✅ Reel 1: Transcribed (1:24, 312 words)
✅ Reel 2: Transcribed (0:45, 98 words)
...
✅ Reel 23: Transcribed (2:10, 487 words)

📊 Total: 23 Reels transcribed
💾 All transcripts saved to Google Sheets
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add language detection for multilingual content
- Implement sentiment analysis on transcripts
- Support hashtag and mention extraction from captions
- Add content categorization using AI classification
- Build engagement correlation analysis with transcript content

---

## License

This workflow is released under the [MIT License](../../LICENSE).
