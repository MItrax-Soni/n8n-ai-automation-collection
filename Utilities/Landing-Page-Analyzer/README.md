# Landing Page Analyzer

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?logo=n8n&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

An AI-powered website review tool that analyzes landing pages by scraping their HTML source code and generating a comprehensive critique with actionable optimization recommendations. The system evaluates design, copywriting, UX, and conversion elements — providing data-driven suggestions to improve performance and conversion rates.

---

## Features

- Automated landing page HTML scraping
- AI-powered comprehensive website review
- Optimization technique recommendations
- Google Sheets-based URL input and results storage
- Design, copy, UX, and conversion analysis

---

## Use Cases

- Marketing teams optimizing campaign landing pages
- Agencies reviewing client website performance
- Startups improving their homepage conversion rates
- UX teams conducting automated design audits

---

## Workflow Overview

The workflow reads landing page URLs from a Google Sheet. Each URL's HTML source code is fetched via an HTTP request node. The raw HTML is sent to an AI agent with a specialized prompt that instructs it to 'roast' the landing page — analyzing design quality, copywriting effectiveness, user experience, and conversion optimization opportunities. The detailed review with specific improvement suggestions is stored back in the Google Sheet.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Google Sheets: URLs] --> B[HTTP: Fetch HTML]
    B --> C[AI Agent: Analyze Page]
    C --> D[Generate Critique]
    D --> E[Google Sheets: Store Review]
```

---

## Tech Stack

`n8n` `OpenAI` `Google Sheets`

---

## APIs Used

| API | Purpose |
|-----|---------|
| OpenAI API | Landing page analysis and recommendations |
| Google Sheets API | URL input and results storage |

---

## Required Credentials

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
- `Analysis prompt template`
- `Review criteria weights`
- `Output format preferences`

---

## Example Input

```
URL: https://example-saas.com/pricing
```

---

## Example Output

```
📊 Landing Page Analysis: example-saas.com/pricing

🎨 Design: 6/10
   - Hero section lacks visual hierarchy
   - CTA buttons blend with background

✍️ Copy: 7/10
   - Value proposition is clear but buried below fold
   - Social proof section needs quantifiable metrics

🔄 Conversion: 5/10
   - No urgency elements (countdown, limited offer)
   - Exit intent popup missing

💡 Top 5 Recommendations:
1. Move primary CTA above the fold
2. Add customer testimonials with photos
3. Implement a comparison table for pricing tiers
4. Add trust badges near the payment section
5. Create a sticky header CTA on scroll
```

---

## Status

🟢 Production Ready

---

## Future Improvements

- Add PageSpeed Insights integration for performance metrics
- Implement competitive page comparison analysis
- Support screenshot capture for visual reference
- Add mobile responsiveness evaluation
- Build before/after tracking for optimization results

---

## License

This workflow is released under the [MIT License](../../LICENSE).
