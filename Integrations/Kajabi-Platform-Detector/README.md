# Kajabi Platform Detector

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A website technology detection workflow that analyzes websites to determine their underlying platform — specifically identifying Kajabi-built sites by scanning for platform-specific scripts and markers. The tool also detects other common platforms (WordPress, Shopify, etc.) and stores the analysis results in Google Sheets.

---

## Features

- Automated website platform detection
- Kajabi-specific script and marker scanning
- Multi-platform identification (WordPress, Shopify, etc.)
- Batch URL processing from Google Sheets
- Structured results with platform confidence indicators

---

## Use Cases

- SaaS competitors identifying Kajabi users for outreach
- Marketing agencies auditing client tech stacks
- Sales teams qualifying leads based on platform usage
- Market researchers analyzing platform market share

---

## Workflow Overview

The workflow reads website URLs from a Google Sheet and processes them in batches. For each URL, an HTTP request fetches the page's source code. A code node analyzes the HTML for platform-specific indicators — Kajabi scripts, WordPress markers, Shopify tags, and other platform signatures. The detection results, including the identified platform and whether Kajabi scripts were found, are stored back in the Google Sheet.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Google Sheets: URLs] --> B[Loop: Each URL]
    B --> C[HTTP: Fetch Page Source]
    C --> D[Code: Detect Platform]
    D --> E[Google Sheets: Store Results]
```

---

## Tech Stack

`n8n` `Google Sheets`

---

## APIs Used

| API | Purpose |
|-----|---------|
| Google Sheets API | URL input and results storage |

---

## Required Credentials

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
- `Platform detection rules`
- `Script patterns to match`

---

## Example Input

```
https://example-course.com
https://myblog.wordpress.com
https://online-store.myshopify.com
```

---

## Example Output

```
🔍 Platform Detection Results:

1. example-course.com
   Platform: Kajabi ✅
   Kajabi Scripts: Yes

2. myblog.wordpress.com
   Platform: WordPress
   Kajabi Scripts: No

3. online-store.myshopify.com
   Platform: Shopify
   Kajabi Scripts: No

💾 Results saved to Google Sheets
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add detection for more platforms (Wix, Squarespace, Webflow)
- Implement theme and plugin detection for WordPress sites
- Support technology stack fingerprinting (analytics, CDN, etc.)
- Add competitor analysis based on detected platforms
- Build a market intelligence dashboard with platform distribution

---

## License

This workflow is released under the [MIT License](../../LICENSE).
